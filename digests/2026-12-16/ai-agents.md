# OpenClaw Ecosystem Digest 2026-12-16

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-16 09:28 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-16

## 1. Today's Overview

OpenClaw shows sustained high-velocity activity: **500 issues** and **500 PRs** updated in the last 24 hours, with a healthy balance between open (257 issues / 258 PRs) and closed/merged (243 issues / 242 PRs) items — indicating maintainers are keeping pace with the influx. Three releases landed in the last four days (v2026.12.12 stable, plus two v2026.12.15 betas), though the beta notes are notably light on breaking changes and heavier on UX polish. The issue tracker, however, reveals a **concerning concentration of P0/P1 stability defects** — session-state wedging, message loss, crash loops, and memory pressure — several of which have been open for weeks or months. The project's hallmark "clawsweeper" triage bot is doing heavy lifting, but many high-rated bugs (🦞 diamond lobster tier) remain stuck in `clawsweeper:no-new-fix-pr` status, suggesting a fix-capacity bottleneck relative to report volume.

---

## 2. Releases

Three releases are highlighted in the data window:

### v2026.12.15-beta.2
- **Delivery-check retry deduplication**: If a delivery check is still retrying, OpenClaw now waits for the result instead of sending a duplicate reply copy (#201525, thanks @etzelm).
- **Scheduled job result routing**: Named-session scheduled jobs now send results and failure alerts back to the originating chat.

### v2026.12.15-beta.1
- **iOS Side Chat**: On iPhone, users can open Side Chat from a saved chat to ask questions about the conversation without interrupting the agent's work (#220405, related #220404, thanks @vyctorbrzezowski).
- **Mid-flight ACP corrections**: ACP agents can now act on user corrections sent while work is in progress.

### v2026.12.12 (stable)
- Large release: **2,017 commits, 1,278 PRs, 200 contributors**. Release notes and changelog are published at docs.openclaw.ai/releases.

**Migration/breaking-change notes**: None explicitly flagged in the provided release excerpts. However, given the volume of session-state and schema-migration bugs in the tracker (e.g., #224480 foreign-key migration failure, #211218 missing `verified_email_json` column after 2026.12.1 upgrade), **operators upgrading from pre-2026.12.x should treat schema migration as a risk area** and back up SQLite state before upgrading.

---

## 3. Project Progress

The project closed or merged **242 PRs** and **243 issues** in the last 24h. Notable closed items and active merge candidates:

| Item | Status | Summary |
|---|---|---|
| [#224453](https://github.com/openclaw/openclaw/pull/224453) | CLOSED | Release disconnected chats waiting on startup preparation — prevents stuck WebSocket sends |
| [#224512](https://github.com/openclaw/openclaw/pull/224512) | CLOSED | Release turn memory while transcript refreshes are pending — fixes async-context retention leak |
| [#224504](https://github.com/openclaw/openclaw/pull/224504) | CLOSED | Stop native Talk test fixtures leaking deferred work |
| [#224458](https://github.com/openclaw/openclaw/pull/224458) | CLOSED | Docs: direct inbound plugins to host context builder (removes deprecated builder guidance) |
| [#223752](https://github.com/openclaw/openclaw/pull/223752) | CLOSED | Refactor Google realtime voice profile sharing |

**Features advancing (open, ready for maintainer review):**
- [#222533](https://github.com/openclaw/openclaw/pull/222533) — Per-account model sign-in reconnection from Notifications (XL, 🦐 gold shrimp)
- [#224142](https://github.com/openclaw/openclaw/pull/224142) — Keep chats working while awaited commands run
- [#218986](https://github.com/openclaw/openclaw/pull/218986) — Literal tool-name matching when selecting catalogs (🐚 platinum hermit)

**Security-relevant fixes in flight:**
- [#224532](https://github.com/openclaw/openclaw/pull/224532) — Preserve requester sender identity on restart-resumed turns (per-sender tool policy)
- [#224531](https://github.com/openclaw/openclaw/pull/224531) — Recheck sandbox bind sources before restarting stopped containers
- [#223668](https://github.com/openclaw/openclaw/pull/223668) — Run scheduled turns in forked rooms under the room's tool policy

---

## 4. Community Hot Topics

Ranked by comment volume:

1. **[#153257](https://github.com/openclaw/openclaw/issues/153257) — 43 comments** (CLOSED). "2026.9.5 turned a stable environment into an 8-hour failure recovery session." A crash-loop bug report that became a long thread. Underlying need: **release-quality assurance for upgrades** — users want rollback safety and better upgrade diagnostics.

2. **[#150635](https://github.com/openclaw/openclaw/issues/150635) — 36 comments** (OPEN, 🦞 diamond lobster). Short-term recall evicts recalled entries nightly, so the "dreaming" deep phase never promotes. Underlying need: **memory subsystem correctness** — the two-tier recall architecture has an eviction-vs-promotion race.

3. **[#44925](https://github.com/openclaw/openclaw/issues/44925) — 33 comments** (OPEN, 🐚 platinum hermit). Subagent completion silently lost — no retry, no notification, no auto-restart. Underlying need: **reliable orchestration semantics** for multi-agent workflows.

4. **[#192547](https://github.com/openclaw/openclaw/issues/192547) — 32 comments** (OPEN, 🦪 silver). Reduce Gateway startup memory on constrained ARM64 hosts. Underlying need: **support for low-resource / edge deployments**.

5. **[#185111](https://github.com/openclaw/openclaw/issues/185111) — 29 comments** (OPEN, P1). Large-session context reads scan full transcript (19–25s per snapshot on a 231k-event session). Underlying need: **scalability of long-lived sessions**.

**Analysis**: The hottest threads cluster around three themes — **upgrade/migration reliability**, **session-state durability**, and **memory/context scalability**. These are not isolated bugs; they reflect architectural pressure from users running OpenClaw at scale (hundreds of thousands of transcript events, multi-agent gateways, constrained hardware).

---

## 5. Bugs & Stability

Ranked by severity (P0 → P2), with fix-PR status:

### P0 — Release Blockers / Message Loss / Crash Loop
- **[#157325](https://github.com/openclaw/openclaw/issues/157325)** — Stuck agent-DB resource makes every agent's replies fail with generic failure copy until gateway restart. *No fix PR.*
- **[#152275](https://github.com/openclaw/openclaw/issues/152275)** — Post-commit plugin activation failure leaves model catalog and reply dispatch unavailable until restart. *No fix PR.*
- **[#203134](https://github.com/openclaw/openclaw/issues/203134)** — Session wedged on "SQLite session entry changed before lifecycle upsert" for minutes after a normal run; only Gateway restart clears it. *No fix PR.*

### P1 — High Impact
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — Large-session context snapshot reads take 19–25s before applying model-context limits.
- **[#219387](https://github.com/openclaw/openclaw/issues/219387)** — 2026.12.10 lean profile: background usage-refresh failure replaces shared worker host, failing unrelated turns ("database connection was lost"). *Recent regression.*
- **[#224531](https://github.com/openclaw/openclaw/pull/224531)** — Sandbox bind-source recheck (fix PR open, P1 security).

### P2 — Notable Regressions & Data Loss
- **[#40001](https://github.com/openclaw/openclaw/issues/40001)** — `write` tool lacks append mode; isolated cron sessions destroy shared files (silent data loss). Open since March.
- **[#112638](https://github.com/openclaw/openclaw/issues/112638)** — `session.maintenance enforce` does not bound the store; thread/channel entries exempt from reclaim.
- **[#154104](https://github.com/openclaw/openclaw/issues/154104)** — Idle Gateway with 4 Matrix E2EE accounts uses ~50% CPU and writes ~52 MB/min.
- **[#211218](https://github.com/openclaw/openclaw/issues/211218)** — GitHub publication fails after 2026.12.1 upgrade: missing `verified_email_json` column (migration defect).
- **[#171831](https://github.com/openclaw/openclaw/issues/171831)** — Windows 2026.10.2 performance regression: startup 320s vs 55s, event loop blocked 112s/turn.
- **[#137781](https://github.com/openclaw/openclaw/issues/137781)** — WhatsApp group session gets duplicate `direct` conversation row, causing UNIQUE constraint failures.

**Assessment**: There is a **notable fix-capacity gap** — many high-rated (🦞/🐚) bugs carry `clawsweeper:no-new-fix-pr`. Migration bugs (#211218, #224480) are particularly worrying because they block upgrades, which the community is actively doing. Security-adjacent fixes (#224531, #224532, #223668) are progressing.

---

## 6. Feature Requests & Roadmap Signals

Clustered by theme, with likelihood of near-term inclusion:

| Feature | Issue | Signal |
|---|---|---|
| **Exec-approvals denylist** (allow-all-except-X policies) | [#6615](https://github.com/openclaw/openclaw/issues/6615) (CLOSED, 👍8) | Security review requested — likely staged for a 2026.12.x/2027.1 release |
| **Filesystem sandboxing config** (`tools.fileAccess`) | [#7722](https://github.com/openclaw/openclaw/issues/7722) (CLOSED, 👍4) | High-reaction, security-review tagged |
| **Agent-triggered self-compaction** | [#6757](https://github.com/openclaw/openclaw/issues/6757) (CLOSED, 👍2) | Addresses context-window pressure directly |
| **Private Mode for demos/content creation** | [#7403](https://github.com/openclaw/openclaw/issues/7403) (CLOSED, 👍3) | Privacy-sensitive use case |
| **Enforceable checkpoints / bounded yields** for foreground WebChat | [#138990](https://github.com/openclaw/openclaw/issues/138990) | UX-friction, product-decision pending |
| **Cron end conditions** (`--until` / `--max-runs`) | [#130247](https://github.com/openclaw/openclaw/issues/130247) | Scheduler completeness |
| **Multi-policy-alias → one model** | [#140213](https://github.com/openclaw/openclaw/issues/140213) | Model routing flexibility |
| **Linux aarch64 companion builds** (deb + AppImage) | [#138279](https://github.com/openclaw/openclaw/issues/138279) | ARM desktop demand |

**Prediction**: The **security/approval trio** (#6615 denylist, #7722 fileAccess, #7403 Private Mode) has crossed into CLOSED + security-review status, strongly suggesting these will ship in the next stable minor. The **self-compaction** and **checkpoint** features align with the scalability pain (large-session reads) and are plausible candidates for a "performance & control" release theme.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction signals):**
- **Upgrade anxiety**: Multiple reports of upgrades converting "stable environments" into multi-hour recovery sessions (#153257: 8-hour recovery, 43 comments). Users explicitly regret upgrading.
- **Silent failures**: Message loss, completion loss, and data loss (#44925, #40001, #155119) without notification erode trust in autonomous operation.
- **Resource exhaustion**: Memory pressure on ARM64 (#192547), CPU/disk churn on Matrix E2EE (#154104), and 19–25s context reads (#185111) make always-on deployments costly.
- **Diagnosability**: Identical error strings with no reason codes (#127195, #160494) make production triage nearly impossible — a recurring complaint from power users.

**Positive signals:**
- Rapid release cadence and responsive changelogs (contributor @vincentkoc appears across dozens of fix PRs).
- The clawsweeper triage system is rated by community members (🦐→🦞→🐚 tier ratings), indicating engaged, structured feedback.
- UX polish is landing (iOS Side Chat, mid-flight ACP corrections, notification improvements), suggesting the team is investing in everyday usability alongside stability.

**Net sentiment**: **Cautiously frustrated** — users are invested and reporting in detail, but stability and upgrade reliability are the top blockers to satisfaction.

---

## 8. Backlog Watch

Long-open, high-impact items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#40001](https://github.com/openclaw/openclaw/issues/40001) — `write` tool lacks append mode | ~9 months | Silent data loss in cron sessions; trivial fix surface |
| [#44925](https://github.com/openclaw/openclaw/issues/44925) — Subagent completion silently lost | ~9 months | 🐚 platinum hermit; core orchestration reliability |
| [#6615](https://github.com/openclaw/openclaw/issues/6615) — Exec-approvals denylist | ~10 months | 👍8; security-review tagged but stalled |
| [#7722](https://github.com/openclaw/openclaw/issues/7722) — Filesystem sandboxing | ~10 months | 👍4; security-review tagged |
| [#74586](https://github.com/openclaw/openclaw/issues/74586) — AM aborts memory_search, misclassifies as timeout | ~7 months | 👍3; embedded-run correctness |
| [#103067](https://github.com/openclaw/openclaw/issues/103067) — Centralize chat-session naming / subagent lifetime | ~5 months | Architectural cleanup blocking consistency |
| [#126360](https://github.com/openclaw/openclaw/issues/126360) — AgentSelectionRequiredError log flood | ~4 months | Multi-agent operational noise |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) — 16 call sites emit identical error, no reason code | ~4 months | Diagnosability blocker across the codebase |

**Recommendation**: The **security/approval items (#6615, #7722)** and **data-loss items (#40001, #44925)** represent the highest-value, lowest-risk backlog targets — several have community upvotes and clear fix shapes. The **diagnosability cluster (#127195, #160494)** suggests a small, high-leverage refactor (add reason codes to shared errors) that would improve operator experience system-wide.

---

*Digest compiled from GitHub activity on 2026-12-16. Data source: github.com/openclaw/openclaw. Star/fork metrics not provided in source data.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Open-Source AI Agent & Personal Assistant Ecosystem

**Date:** 2026-12-16
**Projects Covered:** OpenClaw, Hermes Agent, QwenPaw, ZeroClaw (IronClaw — no activity)
**Audience:** Technical decision-makers, agent platform developers

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is characterized by **intense development velocity paired with systemic stability debt**. All four active projects show 50–500 daily issue/PR updates, yet most exhibit merge/review bottlenecks and a growing backlog of P0/P1 correctness and security defects. A clear convergence is emerging around **multi-agent orchestration, session-state durability, memory scalability, and governance/approval controls** — features once considered differentiating are now baseline expectations. Meanwhile, projects are diverging on **architectural philosophy**: reference-grade monoliths (OpenClaw) vs. desktop-first UX shells (Hermes), enterprise/hub deployments (QwenPaw), and security-hardened runtimes (ZeroClaw). The competitive frontier has shifted from "can it reason?" to **"can it be trusted to run unattended, at scale, across platforms, without silent failures?"**

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Merge/Close Ratio | Health Score |
|---|---|---|---|---|---|
| **OpenClaw** | 500 updated (257 open / 243 closed) | 500 updated (258 open / 242 merged) | ✅ v2026.12.12 stable + 2 betas | ~1:1 (healthy) | 🟢 High velocity, 🟡 fix-capacity gap on P0/P1 |
| **Hermes Agent** | 50 (41 open / 9 closed) | 50 (49 open / 1 merged) | 🟡 Canary only (v1.0.4+canary) | ~1:49 (severe bottleneck) | 🟡 Active but strained by regression triage |
| **QwenPaw** | 38 (20 open / 18 closed) | 50 (23 open / 27 merged) | ⏸ No release (latest 2.3.1) | ~1:1 (healthy) | 🟢 Well-maintained, carrying security/context debt |
| **ZeroClaw** | 50 (48 open / 2 closed) | 50 (49 open / 1 merged) | ⏸ No release (v0.9.0, Nov 12) | ~1:49 (severe bottleneck) | 🟡 Strong contributors, slow merge throughput |
| **IronClaw** | 0 | 0 | — | — | ⚫ Dormant |

**Key observations:**
- **OpenClaw** is the only project with a **sustained release cadence** (3 releases in 4 days) and a balanced open/closed ratio.
- **QwenPaw** demonstrates the best **triage discipline** (18 issues closed, 27 PRs merged — highest closure rate relative to inflow).
- **Hermes Agent** and **ZeroClaw** both suffer from **review-queue inflation** (~49:1 open-to-merged), signaling maintainer bandwidth constraints.
- **IronClaw** is inactive — worth flagging for consolidation/deprecation review.

---

## 3. OpenClaw's Position

### Advantages vs. Peers
1. **Scale of community**: 500 issue/PR updates/day at ~10× the volume of Hermes, QwenPaw, or ZeroClaw. The v2026.12.12 stable release logged **2,017 commits, 1,278 PRs, and 200 contributors** in a single cycle — orders of magnitude beyond peers.
2. **Release discipline**: Only project shipping stable + beta channels concurrently. Peers are on canary-only (Hermes) or stalled between point releases (ZeroClaw v0.9.0 → v0.9.1 in limbo).
3. **Triage infrastructure**: The proprietary **"clawsweeper" bot** with tiered severity ratings (🦐→🦞→🐚) is a differentiated operational asset — no peer has comparable automated triage transparency.
4. **Ecosystem gravity**: Release notes reference `docs.openclaw.ai/releases`, iOS Side Chat, ACP agent integrations, Matrix E2EE, WhatsApp, and native Talk fixtures — a breadth of platform integrations unmatched by peers.

### Technical Approach Differences
- **Architecture**: OpenClaw operates as a **gateway-centric, multi-platform monolith** with SQLite session state, ACP (Agent Communication Protocol) support, and native plugin activation. This contrasts with ZeroClaw's Rust-based distroless runtime and QwenPaw's Python/uvicorn stack.
- **Memory model**: OpenClaw's two-tier "short-term recall / dreaming" architecture is unique but currently exhibiting eviction-vs-promotion races (#150635). Peers use simpler or pluggable backends (QwenPaw #9154, ZeroClaw's Qdrant edits).
- **Security posture**: OpenClaw's security fixes (#224531, #224532, #223668) focus on **per-sender tool policy and sandbox bind validation** — while ZeroClaw is ahead on **per-agent ownership isolation** (a more fundamental primitive).

### Community Size Comparison
| Dimension | OpenClaw | Hermes | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| Daily issue/PR updates | ~1,000 | ~100 | ~88 | ~100 |
| Contributors (latest release) | 200 | n/a | n/a | n/a |
| Hot thread comment volume | 43 | 18 | 4 | 19 |
| Backlog age (oldest high-impact) | 10 mo | 9.5 mo | 7 mo | 9 mo |

OpenClaw is the **de facto reference implementation** — but its lead is measured in *volume*, not necessarily *stability*, as the fix-capacity gap on P0 defects shows.

---

## 4. Shared Technical Focus Areas

Cross-project requirements (with issue/PR references) reveal **five convergent needs**:

### 4.1 Session-State Durability & Recovery
- **OpenClaw**: #157325 (stuck agent-DB resource), #203134 (SQLite session wedge), #185111 (19–25s context reads on 231k-event sessions)
- **Hermes**: #9333-equivalent (#169825 reply swap), #147756 (relay-stranded replies)
- **ZeroClaw**: #8794 (stopping agent erases tool calls/thinking), #9333 (failed ACP turns vanish)
- **QwenPaw**: #9257 (session permanently unusable after ReAct cap)
- **Need**: Sessions must survive mid-turn interruption, process restart, and schema migration without loss.

### 4.2 Memory & Context Scalability
- **OpenClaw**: #150635 (recall eviction race), #6757 (self-compaction, closed)
- **Hermes**: #170975 (compression lockup, `attempts_exhausted:3`)
- **QwenPaw**: #9295 (CJK undercount 5–7×, 3.49M-token session failure)
- **ZeroClaw**: #9647 (knowledge graph isolation), #9644 (retire Lucid backend)
- **Need**: Token accounting correctness (esp. CJK), compression that actually reclaims, and per-agent memory attribution.

### 4.3 Silent Failure → Observability
- **OpenClaw**: #127195 (16 sites emit identical error, no reason code), #160494
- **Hermes**: #170590 (Discord reply silently dropped), #170826 (plugins silently unavailable)
- **QwenPaw**: #9172 (QQ attachment drops with no log), #9243/#9244 (security rules silently bypassed)
- **ZeroClaw**: #9421 (incomplete responses reported as success)
- **Need**: Reason codes, delivery receipts, and observable pipeline stages — universal complaint.

### 4.4 Security & Governance Enforcement
- **OpenClaw**: #6615 (exec-approvals denylist), #7722 (fileAccess sandboxing), #7403 (Private Mode)
- **ZeroClaw**: #8279 (delegate bypasses allowlist), #9390/#9802 (emergency-stop unenforced), #3767 (TOTP approval), #8289 (OIDC)
- **QwenPaw**: #9243/#9244 (HIGH findings overridden, cron skips governance)
- **Need**: Policies that are *actually enforced at runtime*, not just documented — this is the single largest cross-project trust gap.

### 4.5 Multi-Agent Orchestration Reliability
- **OpenClaw**: #44925 (subagent completion silently lost), #103067 (subagent lifetime)
- **ZeroClaw**: #9646 (session tools lack per-agent scoping), #8279 (parent allowlist bypass)
- **Hermes**: #491 (webhook-triggered sessions, strategic)
- **Need**: Deterministic, isolated, observable multi-agent execution with enforceable boundaries.

---

## 5. Differentiation Analysis

| Axis | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Reference platform breadth | Desktop UX shell | Enterprise Hub / deployment | Security-hardened runtime |
| **Target users** | Power users, integrators, multi-platform | Knowledge workers, orgs rolling out desktop | Production Hub operators (~100 users) | Multi-agent power users, security-sensitive |
| **Architecture** | Gateway monolith, SQLite, ACP | Electron-style desktop + gateway | Python/uvicorn, pluggable storage | Rust, distroless, RPC/MCP |
| **Platform breadth** | iOS, Matrix, WhatsApp, Talk, WebChat | macOS, Windows, Discord, Feishu, Telegram | QQ, Console, Hub, DeepSeek | Telegram, Slack, Discord, web chat (in-flight), macOS notarized |
| **Release cadence** | Stable + beta, 3 in 4 days | Canary-only, no stable today | Periodic point releases (2.3.1) | v0.9.x, stalled on 0.9.1/0.9.2 |
| **Security posture** | Sandbox + sender policy fixes | Composer credential leak (closed) | Governance unification gap | OIDC, emergency-stop, TOTP in flight |
| **Distinctive feature** | Clawsweeper triage, dreaming memory | Free-form desktop redesign, Side Chat | Organization-level catalogs (#9300) | Live listener/model switching (v0.9.2) |

**Notable divergences:**
- **Hermes** is the only project prioritizing **desktop-native UX** (Office preview, native decorations, message context menus) — a consumer/prosumer bet.
- **QwenPaw** is the only project with **explicit enterprise Hub signals** (#9300, 100-user rollout) — pointing at B2B deployments.
- **ZeroClaw** is the only project whose security issues are *architectural* (per-agent ownership) rather than *patchwork*.
- **OpenClaw** is the only project with a **self-service triage bot** and public release documentation site.

---

## 6. Community Momentum & Maturity

### Activity Tiers

**Tier 1 — High velocity, scaling (OpenClaw)**
500+ daily updates, stable releases, 200 contributors. **Momentum: 🚀 accelerating.** Risk: fix-capacity gap on P0 backlog.

**Tier 2 — Engaged, regression-strained (Hermes, ZeroClaw)**
~100 daily updates with 49:1 open-to-merged ratios. Both are **iterating rapidly on features** (Hermes: web chat, voices; ZeroClaw: OIDC, live switching) while **struggling to stabilize**. Momentum: ⚡ high but bottlenecked.

**Tier 3 — Disciplined maintenance (QwenPaw)**
~88 daily updates with healthy 1:1 close ratio. **Stabilizing** rather than rapidly iterating — focused on hardening (backup perf, session storage, security governance). Momentum: 🧱 steady, production-grade.

**Tier 4 — Dormant (IronClaw)**
Zero activity. Candidate for archival or absorption.

### Maturity Signals
| Signal | OpenClaw | Hermes | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| Stable release channel | ✅ | ❌ | ✅ | ✅ (aging) |
| Public changelog site | ✅ | ❌ | ❌ | ❌ |
| Automated triage | ✅ | ❌ | ❌ | Partial (labels) |
| Enterprise adoption signals | Partial | ✅ (#170976) | ✅ (#9300) | ❌ |
| Cross-platform CI | Unknown | ❌ (Windows missing) | Partial | ❌ (Windows: 74 failures) |
| Security audit activity | ✅ (in-flight) | Ad-hoc | ⚠️ Governance gap | ✅ (OIDC, CVEs) |

---

## 7. Trend Signals (for AI Agent Developers)

Synthesizing community feedback across all four projects:

### 7.1 "Unattended Operation" Is the New Bar
Users run agents as **daemons, cron jobs, and multi-hour sessions** — not chat toys. Complaints about cron livelocks (#169556), zero-secret latching (#166299), and subagent completion loss (#44925) all stem from this. **Design implication:** Every async path needs a durable job record, wall-clock timeout, and observable terminal state.

### 7.2 Silent Failure Is the #1 Trust Killer
Across projects, the loudest frustrations are **"runs but never renders"**, **"no ERROR in logs"**, and **"identical error strings"**. The diagnosability refactor (#127195) is the highest-leverage small change in the ecosystem. **Design implication:** Mandate reason codes on every shared error; emit pipeline-stage events.

### 7.3 CJK / Non-English Token Accounting Is Broken
QwenPaw #9295 (5–7× undercount) is a canary. As agents globalize, **tokenizer-agnostic context budgeting** becomes a correctness requirement, not a nicety. **Design implication:** Validate compaction against multi-byte scripts before shipping.

### 7.4 Security Governance Must Be Enforced, Not Documented
Three of four projects have **documented policies that don't fire at runtime** (ZeroClaw #9390/#9802, QwenPaw #9243/#9244, OpenClaw sandbox fixes). **Design implication:** Policies need integration tests that assert *enforcement*, not just configuration.

### 7.5 Multi-Agent Isolation Is a Missing Primitive
ZeroClaw's per-agent ownership issues (#9646/#9647/#8279) are the most architecturally significant in the dataset. As users run 5–50 agents per instance, **cross-agent leakage** (knowledge, sessions, tools) is a fundamental trust breach. **Design implication:** Build ownership scoping into the data layer, not as a decorator.

### 7.6 Cross-Platform CI Is Table Stakes
ZeroClaw's 74 Windows failures (#7462) and Hermes' MSIX startup failure (#169145) show **Linux-only CI accumulates silent regressions**. **Design implication:** If you claim Windows/macOS support, test it in CI or don't claim it.

### 7.7 The Frontend Is Now a Differentiator
Hermes' desktop redesign fallout (#163051, 18 comments) and QwenPaw's composer-text retention (#9259) show **UI state hygiene drives retention as much as backend reliability**. **Design implication:** Treat localStorage lifecycle, render-layer keying, and component state as first-class correctness concerns.

### 7.8 Consolidation Signal
With IronClaw dormant and four projects converging on identical needs (session durability, security enforcement, observability), the ecosystem is ripe for **shared substrate libraries** — a common session-state contract, a common reason-code taxonomy, a common ownership-scoping primitive. Projects that publish such primitives will shape the next generation of agents.

---

**Bottom line for decision-makers:** OpenClaw leads on breadth and velocity but must close its P0 fix gap; QwenPaw is the most production-ready for Hub deployments; ZeroClaw is the most security-ambitious but merge-constrained; Hermes owns the desktop-UX niche but is burning goodwill on regressions. The winning project in 2027 will be the one that **enforces its security contracts at runtime and eliminates silent failure** — not the one with the most features.

*Report compiled 2026-12-16 from per-project GitHub digests. All figures reflect a 24-hour activity window unless otherwise noted.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest

**Date:** 2026-12-16
**Repository:** [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high development velocity** today, with 50 issues updated in the last 24 hours (41 open/active, 9 closed) and 50 PRs updated (49 open, 1 merged/closed), plus a new canary release (`v1.0.4+canary.20261216T064443Z`). The activity is heavily concentrated on **desktop shell regressions and stability issues**, with an active tracker issue ([#163051](https://github.com/NousResearch/hermes-agent/issues/163051)) logging bugs introduced by the December 2 desktop redesign. Community engagement is strong — multiple new bug reports were filed and triaged within hours of reporting — but the **open-to-merged PR ratio is very skewed (49:1)**, suggesting a large review backlog and possible merge bottleneck. Overall project health is **active but strained by regression management** from the recent UI overhaul.

---

## 2. Releases

### New Canary: `canary.20261216T064443Z-v1.0.4`

- **Channel:** Canary (pre-release)
- **Release date:** December 16, 2026
- **Version:** Hermes Agent v1.0.4+canary.20261216T064443Z
- **Downloads:** Hermes Desktop — macOS Apple Silicon (DMG) via `hermes-assets.nousresearch.com`

**Notes:** The release notes are truncated at the build-table stage; no explicit changelog body was included in the provided data. This is a canary build, so **breaking changes and migration steps are not enumerated** — users on stable channels should not expect this to be promoted automatically. Non-macOS architectures were not shown in the provided payload.

*No stable release was published today.*

---

## 3. Project Progress

Given only **1 PR was merged/closed** in the last 24 hours, today's "landed" progress is thin compared to the inflow of new work. Highlights from the merge/close column:

- **[PR #170621 — CLOSED]** Desktop `TranscriptRowKeys.resolve()` duplicate React-key bug ([issue #170621](https://github.com/NousResearch/hermes-agent/issues/170621)) — orphaned message DOM nodes across session switches. Issue closed, indicating a fix landed.
- **[Issue #147756 — CLOSED]** Desktop Bot relay stranding settled replies without an outbox push ([issue #147756](https://github.com/NousResearch/hermes-agent/issues/147756)) — 15 comments, substantial investigation; resolved after ~6 weeks.
- **[Issue #167531 — CLOSED]** Desktop Bot Mode cross-gateway request settling with only a timeout on the sender side.
- **[Issue #170210 — CLOSED]** Security-adjacent: Desktop composer suggested/stored prompts containing credentials.

**Advancing features (open PRs, not yet merged):** See §6 for detailed feature forecasts.

**Assessment:** The project is generating fixes faster than it is merging them. The closed count of 9 issues vs. 1 merged PR suggests many closures are duplicate/invalid stamps or issue-level resolutions without corresponding merged PRs visible in this window.

---

## 4. Community Hot Topics

Ranked by comment count and reactions:

### 🔥 [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) — *Desktop redesign tracker* (18 comments, 4 👍)
**Type:** Bug / P2 / Desktop · **Author:** teknium1 · **Opened:** 2026-12-02
The single most active thread. Tracks regressions from the December 2 desktop redesign (`#152168`, merged `b62d59b`). Every row checked against `main`. This is the **canonical clearinghouse** for post-redesign fallout.

> **Underlying need:** Users want a **stable, predictable desktop shell**. The redesign introduced a wave of UX regressions, and the community is using this single issue as an accountability ledger. There is implicit demand for a **rollback option** to the classic shell.

### 💬 [Issue #147756](https://github.com/NousResearch/hermes-agent/issues/147756) — *Desktop Bot relay stranded replies* (15 comments, CLOSED)
Detailed forensic work on relay/outbox behavior. Demonstrates the community is capable of **deep state-db forensics** to isolate delivery gaps.

### 🔖 [Issue #81159](https://github.com/NousResearch/hermes-agent/issues/81159) — *Office doc preview pane* (9 comments, 5 👍 — highest reaction count)
Long-standing feature request (since August) with sustained demand. Users want `.xlsx/.docx/.pptx` preview.

> **Underlying need:** Hermes Desktop is expected to function as a **general-purpose file workspace**, not just a chat client. The binary-guard rejection ("binary file") is a friction point for knowledge workers.

### Other notable threads
- [#169825](https://github.com/NousResearch/hermes-agent/issues/169825) — Assistant reply visually swapped with a later turn's content (render-layer bug, data intact) — *alarming for trust*.
- [#24922](https://github.com/NousResearch/hermes-agent/issues/24922) — Email audio attachments fail silently (since May; still open).
- [#491](https://github.com/NousResearch/hermes-agent/issues/491) — Event-driven webhook-triggered sessions (Gobii-inspired) — a strategic roadmap item.

---

## 5. Bugs & Stability

Ranked by severity and user impact:

| Severity | Issue | Component | Impact | Fix PR? |
|---|---|---|---|---|
| **P2 — Data integrity** | [#169825](https://github.com/NousResearch/hermes-agent/issues/169825) | Desktop chat | Assistant reply bubble content **visually swapped** with a later unrelated turn. Data intact on disk, but users may believe output is corrupted. | None yet |
| **P2 — Silent drop** | [#170590](https://github.com/NousResearch/hermes-agent/issues/170590) | Gateway/Discord | Platform reconcile tears down adapter mid-turn → **final response silently dropped** (no retry, no error). | None yet |
| **P2 — Plugin failure** | [#170826](https://github.com/NousResearch/hermes-agent/issues/170826) | Gateway | `discover_plugins()` never called on startup → **user plugins silently unavailable**. | [PR #168847](https://github.com/NousResearch/hermes-agent/pull/168847) addresses related ordering |
| **P2 — Compression lockup** | [#170975](https://github.com/NousResearch/hermes-agent/issues/170975) | Agent/Compression | `prepare_ahead` (default-on since `f0c5acbde9`) splices undersized summaries → compression reclaims only 1–5%, hits `attempts_exhausted:3`. | [PR #170716](https://github.com/NousResearch/hermes-agent/pull/170716) related (defer over-window requests) |
| **P2 — Webhook dedupe** | [#170925](https://github.com/NousResearch/hermes-agent/issues/170925) | Gateway/Webhook | Signed webhooks without delivery-id header dedupe on **body hash forever** — identical wakes dropped as duplicates. | None yet |
| **P2 — Voice isolation** | [#170929](https://github.com/NousResearch/hermes-agent/issues/170929) | Desktop/TTS | Voice input updates **multiple previously-listening chats** after switching conversations. | None yet |
| **P2 — Process latch** | [#166299](https://github.com/NousResearch/hermes-agent/issues/166299) | CLI/Auth | Zero-secret helper run latched as applied → never retried in long-lived process. | None yet |
| **P2 — Cron livelock** | [#169556](https://github.com/NousResearch/hermes-agent/issues/169556) | Gateway/Sessions | Kanban notifier wake-retry **rewinds event cursor every 5s, forever**. | None yet |
| **P2 — Windows startup** | [#169145](https://github.com/NousResearch/hermes-agent/issues/169145) | Desktop/Windows | v1.0.3 MSIX missing `icudtl.dat` → **fails to start** ("Invalid file descriptor to ICU data"). | None yet |
| **P2 — Skills perf** | [#170952](https://github.com/NousResearch/hermes-agent/issues/170952) | Tools/Skills | `skill_view` re-parses **every SKILL.md** when >2,048 skills installed (memo eviction bug). | **[PR #170953](https://github.com/NousResearch/hermes-agent/pull/170953)** ✅ |

**Fix PRs existing for:** Skills memo (#170952 → #170953), video_gen rediscovery ([#170974](https://github.com/NousResearch/hermes-agent/pull/170974)), Telegram turn-claim race ([#170638](https://github.com/NousResearch/hermes-agent/pull/170638)), Feishu cron double-send ([#154339](https://github.com/NousResearch/hermes-agent/pull/154339)).

**Stability verdict:** High bug inflow, particularly **desktop shell and gateway delivery paths**. Several P2 issues have *no fix PR yet*, most notably the Discord mid-turn drop and the webhook dedupe issue — both of which can cause **silent data loss**.

---

## 6. Feature Requests & Roadmap Signals

### Likely near-term (have active PRs or maintainer authorship)

1. **[PR #170891](https://github.com/NousResearch/hermes-agent/pull/170891) — Desktop plugin folder-access transparency** (teknium1, on review hold). Shows excluded paths in plugin folder access.
2. **[PR #170878](https://github.com/NousResearch/hermes-agent/pull/170878) — Usage spending spike inspection** (teknium1, hold). Minute-level spend attribution.
3. **[PR #170941](https://github.com/NousResearch/hermes-agent/pull/170941) — Learning proposal review/revise in CLI** (teknium1, partial impl, hold).
4. **[PR #170958](https://github.com/NousResearch/hermes-agent/pull/170958) — Worktree setup status in CLI** (stacked on #170315).
5. **[PR #170962](https://github.com/NousResearch/hermes-agent/pull/170962) — Fish Audio Realtime live voice chat** (Desktop).
6. **[PR #170747](https://github.com/NousResearch/hermes-agent/pull/170747) — Bearer auth for webhook platform**.

> **Signal:** `teknium1` (maintainer) is personally authoring multiple UX/observability features, indicating the roadmap is tilted toward **transparency, cost control, and trust-building** after the redesign fallout. Several are on **review hold**, gating merge.

### Community-requested (no PR yet)

- **[#81159](https://github.com/NousResearch/hermes-agent/issues/81159)** — Office document preview (9 comments, 5 👍 — top demand).
- **[#168202](https://github.com/NousResearch/hermes-agent/issues/168202)** — Native message context menu: reactions, quote-reply, copy, share.
- **[#158579](https://github.com/NousResearch/hermes-agent/issues/158579)** — Opt-in native window decorations (frameless bar is currently the only option).
- **[#160967](https://github.com/NousResearch/hermes-agent/issues/160967)** — Built-in per-turn CLI footer (tokens, model).
- **[#491](https://github.com/NousResearch/hermes-agent/issues/491)** — Webhook-triggered sessions (strategic, since March).
- **[#170976](https://github.com/NousResearch/hermes-agent/issues/170976)** — Opt-in chat deep links with confirmation step (org rollout use case).

### Prediction for next canary/stable

Given author concentration, expect **usage/spend observability, plugin folder-access transparency, and voice-chat integrations** to ship first. Office preview and native window decorations likely remain backlogged absent maintainer assignment.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction drivers):**

1. **Desktop redesign churn** — The dominant theme. Users are filing regressions daily against the redesigned shell ([#163051](https://github.com/NousResearch/hermes-agent/issues/163051)). Composer not clearing ([#153550](https://github.com/NousResearch/hermes-agent/issues/153550)), silent context-menu no-op ([#170923](https://github.com/NousResearch/hermes-agent/issues/170923)), and reply-swap rendering ([#169825](https://github.com/NousResearch/hermes-agent/issues/169825)) all erode confidence.
2. **Silent failures** — Multiple reports of *nothing happening*: dropped Discord replies, stalled relay claims, deduped webhooks, dropped TUI renders ([#157309](https://github.com/NousResearch/hermes-agent/issues/157309)). Users repeatedly emphasize **"runs and persists but never renders"** — a debugging nightmare.
3. **Platform-specific breakage** — Windows MSIX startup failure ([#169145](https://github.com/NousResearch/hermes-agent/issues/169145)), Chrome Android TTS autoplay ([#170924](https://github.com/NousResearch/hermes-agent/issues/170924)), Feishu double-send ([#153500](https://github.com/NousResearch/hermes-agent/issues/153500)), Email audio attach silent drop ([#24922](https://github.com/NousResearch/hermes-agent/issues/24922)).
4. **Long-lived process issues** — Secret latching ([#166299](https://github.com/NousResearch/hermes-agent/issues/166299)) and compression lockups ([#170975](https://github.com/NousResearch/hermes-agent/issues/170975)) hit *power users running gateway daemons* hardest.

**Satisfaction signals:**
- Users are filing **high-quality, forensically detailed reports** (state-db citations, commit hashes, reproduction steps) — hallmark of an engaged, technically invested community.
- Organizational adoption interest ([#170976](https://github.com/NousResearch/hermes-agent/issues/170976)) — "rolling out Hermes Desktop inside an organization."
- Constructive framing: "[thanks for Hermes]… We agree with the reasoning in #153333."

**Net sentiment:** **Frustrated but loyal.** The community believes in the product but is actively burning goodwill on regression triage.

---

## 8. Backlog Watch

Long-unanswered or aging items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#491](https://github.com/NousResearch/hermes-agent/issues/491) — Webhook-triggered sessions | **Since 2026-03-06 (~9.5 months)** | Strategic, teknium1-authored, still open with only 2 comments. Defines event-driven roadmap. |
| [#24922](https://github.com/NousResearch/hermes-agent/issues/24922) — Email audio attach fails | **Since 2026-05-13 (~7 months)** | Silent media failure on stable platform; only 2 comments. |
| [#74321](https://github.com/NousResearch/hermes-agent/issues/74321) — Email sends attachment as separate email | **Since 2026-07-29 (~4.5 months)** | Broken email UX; 2 comments. |
| [#81159](https://github.com/NousResearch/hermes-agent/issues/81159) — Office preview | **Since 2026-08-07 (~4 months)** | Highest reaction count (5 👍); no PR. |
| [PR #147546](https://github.com/NousResearch/hermes-agent/pull/147546) — Borrowing root symlink fix | **Since 2026-11-01 (~6 weeks)** | Orchestrator layout fix; no comments/activity — **silent PR at risk of bit-rot**. |
| [PR #166226](https://github.com/NousResearch/hermes-agent/pull/166226) — 0g-provider re-pin | **Since 2026-12-08** | Maintenance chore; stalled. |

**Recommendation:** The **email platform** is a neglected subsystem with two open bugs untouched for months. The **webhook-triggered sessions** epic (#491) deserves a scoping decision. The `hold`-flagged maintainer PRs (#170891, #170878, #170941, #170958) should be unblocked or explicitly deferred to avoid inflating an already-large review queue.

---

### Health Scorecard

| Dimension | Assessment |
|---|---|
| **Activity** | 🟢 Very high (100 issue/PR updates/day) |
| **Merge throughput** | 🔴 Bottleneck (1 merged vs. 49 open PRs) |
| **Release cadence** | 🟡 Canary only; no stable today |
| **Bug pressure** | 🔴 Elevated P2 regressions, mostly desktop/gateway |
| **Community quality** | 🟢 Excellent, forensic-level reports |
| **Backlog hygiene** | 🟡 Aging email bugs + strategic items idle |

**Overall:** A **high-velocity, engaged project under regression strain**. The immediate priority should be **clearing the PR review queue** and **stabilizing the desktop shell** to convert community goodwill into retention.

---
*Digest generated from GitHub activity data for 2026-12-16. All links point to `github.com/NousResearch/hermes-agent`.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-16

## 1. Today's Overview

QwenPaw remains in a high-velocity maintenance phase with no new release in the last 24 hours, but strong triage throughput: 38 issues and 50 PRs were touched, with 18 issues closed and 27 PRs merged/closed. Activity is heavily weighted toward bug-fixing and stability hardening rather than new feature delivery, and the issue queue shows a notable cluster of **security/governance**, **context-management**, and **channel/outbound-routing** defects—some with corresponding fix PRs already open (#9306, #9309, #9308, #9305). The project appears healthy in terms of responsiveness (many same-day closures), but the recurrence of security-related reports (#9244, #9243) and long-lived startup/migration problems (#7841, #9302) suggests latent architectural debt. Overall assessment: **active and well-maintained, but carrying meaningful correctness and security backlog**.

## 2. Releases

No new releases in the last 24 hours. The latest observed versions in circulation are **2.3.1**, **2.3.1-beta.3**, and **2.3.0.post1**. No breaking changes or migration notes to report today.

## 3. Project Progress (Merged/Closed PRs Today)

- **[#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) [CLOSED]** — `fix(plugins)`: prevents `register()` from mutating the parsed plugin manifest, resolving `DEPENDENCY_ORIGIN_INVALID` on plugin reinstall/update (fixes #9265).
- **[#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294) [CLOSED]** — `perf(backup)`: eliminates double-compression during backup signing, directly addressing the slow full-backup complaint in #4678.
- **[#9282](https://github.com/agentscope-ai/QwenPaw/pull/9282) [CLOSED]** — `fix(cli)`: resolves mypy `arg-type` errors in `shutdown_cmd.py`, unblocking `pre-commit run --all-files` (#9279).
- **[#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) [CLOSED]** — `fix(channels)`: scopes channel config reloads and relaxes runtime SHA checks, fixing graceful-reload failures in #9099.
- **[#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) [CLOSED]** — `feat(memory)`: explains unhealthy tag index state and offers Console-side rebuild without an embedding model.
- **[#5417](https://github.com/agentscope-ai/QwenPaw/pull/5417) [CLOSED]** — `fix(server)`: patches uvicorn address resolution for Windows `ProactorEventLoop`, fixing per-request 500s on Python 3.12+.
- **[#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795)** and **[#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794) [CLOSED]** — skill trigger expansion for multi-agent collaboration and DeepSeek V4 Flash capability additions.

**Feature work in flight:** #9154 (pluggable session storage, size/XXXL, under review), #9307 (llama.cpp v1.1.1 upgrade for Flash/Piccolo), #9305 (incremental plugin loading in Console).

## 4. Community Hot Topics

| Rank | Item | Comments | Underlying Need |
|---|---|---|---|
| 1 | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ channel silently drops inbound attachments | 4 | Users need **observability into channel media pipelines**; silent `return None` paths make failures undiagnosable. |
| 2 | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) Desktop composer retains submitted text | 4 | **UI state hygiene / localStorage lifecycle**; a regression erodes trust in Desktop releases. |
| 3 | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) SiliconFlow `pk-` keys rejected by hard-coded `sk-` prefix | 3 | **Provider config must be schema-driven, not hard-coded**; ecosystem keys evolve independently. |
| 4 | [#9285](https://github.com/agentscope-ai/QwenPaw/issues/9285) Lost links to updated files | 3 | **In-session artifact traceability** for iterative spec/design work. |
| 5 | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) Compact trigger undercounts CJK 5–7× | 2 | **Token accounting correctness for CJK**; a 3.49M-token session caused 68 consecutive failures. |

The dominant signal: contributors are pushing on **operational correctness at the boundaries** (channel media, provider auth, token estimation) rather than core agent reasoning.

## 5. Bugs & Stability (Ranked by Severity)

**Critical**
- **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — Compact trigger undercounts CJK-heavy context 5–7×; observed 3.49M-token session caused 68 consecutive request failures (120s first-token timeouts). No fix PR yet.
- **[#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)** — Session **permanently unusable** after the 100-iteration ReAct cap; persisted hint block fails Msg validation (`UNKNOWN_AGENT_ERROR`). No fix PR yet.
- **[#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)** / **[#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)** — **Security governance failures**: HIGH findings overridden, cron jobs skip governance, `denied_tools`/`agent.json security`/`policy.yaml` ineffective. A security-sensitive cluster with no linked fix PR.

**High**
- **[#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216)** — `OUTBOUND_TARGET_UNKNOWN` downgraded to `INTERNAL_ERROR`; permanent delivery failures retried forever. **Fix PRs open: [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306), [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309).**
- **[#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302)** — Legacy migration appends pre-retention history after recent turns. **Fix PR: [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308).**
- **[#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841)** — Console loads before backend ready; blank panels until manual refresh. **Fix PR: [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305).**

**Medium**
- **[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)** — Desktop composer text retention regression (also reported as #9293, now closed).
- **[#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)** — Model picker polls `/api/models` every ~100ms and never settles.
- **[#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249)** — Same chunk loaded under two URLs causes full-page crash (`Cannot destructure 'v'`).
- **[#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303)** — `no_active_turn` raw toast with no fallback to normal send.

**Low**
- **[#9290](https://github.com/agentscope-ai/QwenPaw/issues/9290)** — MCP page header styling inconsistencies; **[#9270](https://github.com/agentscope-ai/QwenPaw/issues/9270)** — task rename auto-canceled.

## 6. Feature Requests & Roadmap Signals

- **[#9300](https://github.com/agentscope-ai/QwenPaw/issues/9300)** — Organization-level catalog and templates for Agent/Skill/Tool-MCP shared with business frontends. A production Hub user with ~100 users is requesting this; strong enterprise-adoption signal, likely to inform Hub roadmap.
- **[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)** — Pluggable session storage (SQLite default, provider-selectable). Already in review; a likely candidate for the next release.
- **[#8714](https://github.com/agentscope-ai/QwenPaw/issues/8714) [CLOSED]** — Mounting Console/API under a configurable runtime base path; closed today, likely shipping soon as deployment flexibility.
- **[#9307](https://github.com/agentscope-ai/QwenPaw/pull/9307)** — llama.cpp v1.1.1 upgrade; performance/local-model quality improvement.

**Prediction:** The next version will likely include pluggable session storage, runtime base-path mounting, and the backup performance fix. Security-governance unification (#9243/#9244) may appear as a dedicated hardening release.

## 7. User Feedback Summary

- **Pain points:** Silent failure modes are the loudest complaint theme — QQ attachment drops (#9172), backup hangs (#4678), and invisible security-rule bypasses (#9243, #9244). Users repeatedly note *"no ERROR/WARNING in logs"*, indicating systematic observability gaps.
- **Regression fatigue:** Two independent composer-text-retention reports (#9259 Desktop, #9293 Console) on 2.3.1 suggest a shared localStorage/UI-state root cause and user frustration with point-release regressions.
- **Production scale stress:** #9295 (3.49M-token session) and #9300 (100-user Hub rollout) are real deployment reports, indicating QwenPaw is now used beyond hobbyist scale.
- **Satisfaction signals:** Issues are generally detailed, reproducible, and promptly closed — evidence of an engaged, technical user base and responsive maintainers.

## 8. Backlog Watch

- **[#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841)** — Open since **2026-09-17** (three months); Console-races-backend at desktop startup. Fix PR #9305 is open but unmerged — **needs maintainer review.**
- **[#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678)** — Open since **2026-05-26** (~7 months) on backup performance; closed today via #9294, closing a long-standing thread.
- **[#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)** — macOS Whisper `ffmpeg: disabled` due to PATH excluding `/opt/homebrew/bin`; open since **2026-08-08**, closed today without a linked fix PR — worth verifying the resolution.
- **[#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216)** — Two-part fix (#9306, #9309) is in review; needs prompt review and merge to cap a nasty "retry-forever" failure mode.

**Verdict:** QwenPaw shows strong maintenance discipline and a maturing production user base, but the security-governance cluster (#9243/#9244) and unbounded-context bug (#9295) represent the highest-risk items and should be prioritized for the next patch release.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-16

## 1. Today's Overview

ZeroClaw shows **high sustained activity** with 50 issues and 50 PRs updated in the last 24 hours, but a stark **merge/close bottleneck**: only 2 issues closed and 1 PR merged/closed against 48 active issues and 49 open PRs. No new releases shipped, and the project remains in the v0.9.1/v0.9.2 stabilization cycle following the v0.9.0 release on 2026-11-12. The activity is dominated by **security and data-integrity work** (per-agent ownership scoping, emergency-stop enforcement, memory backend correctness) and a **large web-dashboard/chat feature push** from a small number of prolific contributors. Overall health is mixed: strong contributor engagement and disciplined triage labeling (priority/risk/status tags on nearly every item), but a growing review backlog that risks delaying the v0.9.1 close-out trackers.

## 2. Releases

**None.** No new releases in the last 24 hours. The most recent release remains v0.9.0 (2026-11-12). Two open trackers reference the upcoming **v0.9.1** release: the OIDC milestone close-out (#8289) and the runtime/gateway delivery tracker (#7432). A v0.9.2 target is signaled by #13258 (live model/settings switching on schema V4).

## 3. Project Progress

Only **1 PR was merged/closed** in the last 24h, so concrete forward progress is limited. However, several high-value PRs are actively being pushed and are close to review:

- **Web chat channel maturation** — a cluster of PRs from @nicois (#13313 webapp chat MVP, #13315 markdown rendering, #13316 history retention, #13330 PWA support) advances a self-hosted, first-party chat channel. This is a significant architectural direction: reducing dependence on third-party messaging platforms.
- **Live listener reconfiguration (v0.9.2 / schema V4)** — a stacked PR chain from @JordanTheJet (#13431, #13435, #13432) enables enabling/disabling Telegram and Slack listeners and starting the first listener without restarting the RPC daemon.
- **Memory backend correctness fixes** — a batch of small PRs from @yakumo-hx and others (#13449, #13445, #13444, #13443, #13442, #13376) correct backend labeling, Markdown category reads, SOP validation, and consolidation merge scoping.
- **RPC/MCP robustness** — #13450 skips JSON-RPC notifications when reading HTTP responses, fixing MCP Streamable HTTP/SSE transports.
- **Docker shell cleanup** — #12714 removes orphaned Docker shell containers on timeout (fixes workspace/persistence leak).

No features reached "merged and shipped" status today; most progress is in active review.

## 4. Community Hot Topics

Ranked by comment activity:

| Rank | Item | Comments | Link |
|------|------|----------|------|
| 1 | #7462 — 74 Windows test failures | 19 | [Issue #7462](https://github.com/zeroclaw-labs/zeroclaw/issues/7462) |
| 2 | #7432 — Runtime/dashboard/gateway delivery tracker | 17 | [Issue #7432](https://github.com/zeroclaw-labs/zeroclaw/issues/7432) |
| 3 | #8794 — Stopping agent erases tool calls/thinking from context | 9 | [Issue #8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) |

**Underlying needs analysis:**
- **Cross-platform parity (#7462):** The single hottest thread is a Windows CI gap — 74 failures caused by Unix-only test assumptions and console encoding (Chinese codepage 936). This reflects a real user base beyond Linux server deployments, and a systemic weakness: CI only runs on Linux.
- **Release coordination (#7432, #8289):** Tracker-style issues dominate discussion volume. This signals a project in **release-management mode** rather than pure feature velocity — contributors want clear sequencing and acceptance evidence for v0.9.1.
- **Context durability (#8794):** Users expect mid-work interruption to preserve reasoning/tool context. This is a recurring theme (see #9333 failed-turn persistence) pointing to a **session-context integrity** gap in the runtime.

## 5. Bugs & Stability

Ranked by severity (S0 = data loss/security, S1 = workflow blocked, S2 = degraded):

**S0 — Security / Data Loss**
- **#8279** — `delegate` bypasses parent's tool allowlist; sub-agent can invoke excluded tools. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8279)
- **#9647** — Knowledge graph has no per-agent attribution; any agent can read/mutate another's knowledge. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9647)
- **#9646** — Session/channel tools (sessions_list/history/send, discord_search) lack per-agent ownership scoping. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9646)
- **#13377** — Qdrant memory update deletes old note before writing new one; failed write loses data. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) — *related fix PR #13376 likely mitigates merge path.*

**S1 — Workflow Blocked**
- **#8794** — Stopping agent mid-work erases tool calls/thinking from context. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)
- **#9816** — Anthropic provider reports $0.00 spend, so budget caps never fire (financial risk). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9816)
- **#9421** — Incomplete terminal responses reported as successful. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9421)
- **#9191** — Cron agent jobs have no wall-clock timeout; locks only cleared at start. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9191)
- **#9333** — Failed ACP turns disappear after switching sessions. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9333)
- **#9859** — Distroless release image missing `sh` breaks webhook (runtime.shell). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9859)
- **#9390** — Emergency stop is a CLI-only state file no runtime path reads. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)
- **#9644** — Retire Lucid memory backend (external-command dependency). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9644)

**S2 — Degraded**
- **#7462** — Windows test suite (74 failures). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/7462)
- **#9284** — Config flush can overwrite concurrent writes. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9284)
- **#8800** — Windows: killed process leaves port bound (zombie LISTENING). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8800)
- **#9572** — Debug gateway WebSocket turns overflow Tokio worker stack. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9572)
- **#13259** — `zeroclaw` shell commands use `~/.zeroclaw` instead of `--config-dir`. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13259)

**Dependency security:** #8519 (wasmtime-wasi CVEs), #5869 (rumqttc rustls-webpki RUSTSEC cluster, status:blocked).

**Fix PRs exist** for several: #13376 (memory consolidation ownership), #13449 (Markdown category read), #13450 (MCP notifications). Most S0/S1 security issues have **in-progress** but no merged fixes.

## 6. Feature Requests & Roadmap Signals

Signals pointing to the next version (v0.9.1 / v0.9.2):

- **#13217** — OpenAI-compatible images endpoint for `image_gen` (generation + edits), incl. self-hosted servers. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) — *newly active, likely roadmap candidate.*
- **#13258** — Switch agent models and update live settings on schema V4 in v0.9.2. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) — *explicitly v0.9.2; PR chain #13431/#13435/#13432 in flight.*
- **#3767** — Require TOTP for cross-channel approval of critical tools (security 2FA). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/3767)
- **#6916** — Process-memory limits on shell/skill subprocess execution. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/6916)
- **#8289** — OIDC milestone (canonical principals / inbound auth), v0.9.1 close-out. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8289)
- **#11829** — Confirm plugins work in notarized macOS app (JIT entitlement). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11829)
- **Web chat channel** (#13313 et al.) — strong bet for landing in v0.9.2.

**Prediction:** v0.9.1 will likely focus on **security close-out (OIDC, emergency-stop #9802)** and memory-backend cleanup (#9644); v0.9.2 will center on **live listener/model switching (#13258)** and the **web chat channel**.

## 7. User Feedback Summary

**Pain points (dissatisfaction signals):**
- **Context loss is the loudest complaint** — #8794 (stopping agent erases work), #9333 (failed turns vanish). Users treat mid-session state as precious; loss feels like "the step never happened."
- **Cost/budget trust (#9816):** Anthropic spend reported as $0.00 undermines budget safety — a financial-risk complaint that erodes confidence in cost controls.
- **Cross-platform friction:** Windows users (#7462, #8800) hit test failures, port-zombie issues, and encoding problems — the project reads as Linux-first, frustrating a meaningful Windows segment.
- **Multi-agent isolation fears (#9647, #9646, #8279):** Users running multiple agents discover they are *not* isolated — a fundamental trust issue for a personal-assistant/agent platform.

**Positives:** Rich, well-tagged issue reports (many include line-number citations), active maintainer response, and strong feature contributions (web chat, PWA, Mission Control multi-chat) indicate an engaged, capable community.

## 8. Backlog Watch

Long-lived or blocked items needing maintainer attention:

- **#5869** — `status:blocked`, RUSTSEC TLS advisory cluster via `rumqttc v0.25.1`. Open since 2026-04-18. **8-month-old dependency security blocker.** [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/5869)
- **#3767** — TOTP for cross-channel approval; accepted since 2026-03-17. **9-month-old security-critical feature** with no fix PR. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/3767)
- **#7462** — Windows test failures (#1 hot topic, 19 comments) but no merged fix; **CI never runs on Windows**, so regressions accumulate silently. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/7462)
- **#9390 / #9802** — Emergency-stop is documented-but-unenforced; #9802 (RFC) is `status:blocked`, waiting on #9440's enforcement slice. **Safety-contract gap.** [Link #9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) · [Link #9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)
- **#8519** — cargo-audit/deny ignore-list drift reconciling wasmtime-wasi CVEs. Open since 2026-06-30. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8519)
- **#12230** — Native Zulip channel PR, `needs-author-action`, `risk:high`; open since 2026-11-04, no merge movement. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12230)
- **#6916** — Subprocess memory limits, accepted since 2026-05-25, in-progress but slow. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/6916)

---

**Health snapshot:** Healthy contributor ecosystem and disciplined labeling, but **merge velocity is the primary concern** — a 49:1 open-to-merged PR ratio and multiple S0 security issues lingering for months without merged fixes. The v0.9.1 close-out should prioritize the OIDC/emergency-stop security contract and the per-agent ownership isolation issues (#9646/#9647/#8279), which represent the highest-trust-risk cluster for a multi-agent personal assistant.

*Data source: github.com/zeroclaw-labs/zeroclaw, digest generated for 2026-12-16.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*