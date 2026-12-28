# OpenClaw Ecosystem Digest 2026-12-28

> Issues: 388 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-28 00:54 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-28

## 1. Today's Overview

OpenClaw remains a **high-velocity, high-friction** project: 388 issues and 500 PRs were touched in the last 24 hours, but **zero releases** shipped, so the community is effectively stress-testing a codebase that is not being cut into stable artifacts. The open/active issue count (214) is roughly balanced against closures (174), and PRs are similarly split (338 open vs. 162 merged/closed), indicating an active maintainer triage cadence but a growing queue of unreviewed work. The most-commented threads are dominated by **long-lived P0/P1 stability defects** — WAL/SQLite corruption, gateway RSS growth, session-state loss, and multi-second main-thread stalls — several of which have been open since September and now carry `clawsweeper:no-new-fix-pr` and `clawsweeper:needs-maintainer-review` labels. Feature work today is largely incremental polish (Android UI, Web UI, CLI diagnostics, sandbox hardening) rather than architectural change. Net health signal: **active and responsive, but accumulating unresolved correctness debt on the state/persistence layer.**

---

## 2. Releases

**None.** No new releases were published on 2026-12-28. There is no changelog, breaking-change, or migration guidance to report today.

Notable implication: many of the top-voted bugs below are reported against **2026.9.x through 2026.12.1**, and at least one (#181662) explicitly complains that *"downtime grows each release"* — the absence of a fresh release means users on older builds have no remediation path today.

---

## 3. Project Progress

No PRs are confirmed as merged in the provided snapshot (all 30 listed PRs are `OPEN`, most created or updated 2026-12-27/28). However, several **closed issues** signal landings or resolutions:

| Item | Type | Signal |
|---|---|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | CLOSED | WAL sidecar inode replacement → B-tree corruption / SIGKILL (P0 data-loss) — closed with `fix-shape-clear` + `needs-maintainer-review` |
| [#196505](https://github.com/openclaw/openclaw/issues/196505) | CLOSED | Memory index `worker task capacity reached` on ~864 MiB corpus |
| [#198388](https://github.com/openclaw/openclaw/issues/198388) | CLOSED | WebChat progress `message.send` inheriting Telegram threadId |
| [#195256](https://github.com/openclaw/openclaw/issues/195256) | CLOSED | Usage footer sent as standalone message after dedupe |
| [#198826](https://github.com/openclaw/openclaw/issues/198826) | CLOSED | `automations` tool rejecting its own `outputSchema` |
| [#199613](https://github.com/openclaw/openclaw/issues/199613) | CLOSED | `waitid __WALL` EINVAL on Linux 4.4 (Synology) |
| [#213148](https://github.com/openclaw/openclaw/issues/213148) | CLOSED | Stale tool-surface checkpoint refusing tools |

**Feature areas advancing in open PRs:** Codex sandbox read-policy hardening ([#233652](https://github.com/openclaw/openclaw/pull/233652), [#233655](https://github.com/openclaw/openclaw/pull/233655)), persisted queued channel messages ([#234356](https://github.com/openclaw/openclaw/pull/234356)), Remote Access device/people/invite management ([#234323](https://github.com/openclaw/openclaw/pull/234323)), SSH credential sign-in ([#233914](https://github.com/openclaw/openclaw/pull/233914)), and security-audit coverage for npm/linked plugins ([#233840](https://github.com/openclaw/openclaw/pull/233840)).

---

## 4. Community Hot Topics

Ranked by comment count (the strongest proxy for sustained community engagement here):

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111) — 46 comments.** Large-session context reads scan the full transcript before applying model-context limits; a 231,865-event Telegram session incurs 19–25 s `session context snapshot read` operations. *(P1, `🦞 diamond lobster`, `clawsweeper:source-repro`)*
2. **[#181662](https://github.com/openclaw/openclaw/issues/181662) — 31 comments.** `npm update` leaves the Gateway **stopped ~19 minutes** during `activating` while the host is idle; downtime reportedly grows each release. *(P2, `impact:crash-loop`)*
3. **[#207162](https://github.com/openclaw/openclaw/issues/207162) — 29 comments (CLOSED).** WAL sidecar inode replaced under a live Gateway on ext4 → B-tree corruption and SIGKILL. *(P0, `impact:data-loss`)*
4. **[#211588](https://github.com/openclaw/openclaw/issues/211588) — 24 comments.** Plugin loads during agent runs recopy every package and dependency on the Gateway main thread (**2.5–11.7 s stalls**). *(P1)*
5. **[#157325](https://github.com/openclaw/openclaw/issues/157325) — 22 comments.** A stuck agent-DB resource makes **every** agent's replies fail with generic failure copy until gateway restart. *(P0, `impact:message-loss`)*
6. **[#155119](https://github.com/openclaw/openclaw/issues/155119) — 21 comments.** Subagent completion: final answer lost (`truncated-by-retention`) + duplicate settle events + `deliveryStatus` stuck `pending`.
7. **[#182369](https://github.com/openclaw/openclaw/issues/182369) — 21 comments.** Gateway RSS grows ~0.1 GiB/h off-heap until restart; internal `rss_threshold` monitor never fires.

**Underlying needs:** The community is asking for **predictable, bounded resource behavior** (memory, CPU, session scans), **non-destructive updates**, and **durable state semantics** (no silent message loss, no corrupted SQLite). The recurrence of WAL/inode and main-thread-stall themes across many threads suggests these are systemic, not isolated, defects. Notably, no single PR currently addresses #185111, #211588, or #157325 directly.

---

## 5. Bugs & Stability

Ranked by severity, with fix-PR status noted:

### P0 — Critical
- **[#207162](https://github.com/openclaw/openclaw/issues/207162)** — WAL sidecar inode replaced under live Gateway → B-tree corruption + SIGKILL. **CLOSED** (`fix-shape-clear`), but see still-open sibling **[#214616](https://github.com/openclaw/openclaw/issues/214616)** (same class, P0, no fix PR).
- **[#214616](https://github.com/openclaw/openclaw/issues/214616)** — Gateway self-kills on WAL sidecar identity mismatch; checkpoint zeroes three pages. **OPEN, no fix PR.**
- **[#157325](https://github.com/openclaw/openclaw/issues/157325)** — Stuck agent-DB resource blocks all agent replies. **OPEN, no fix PR.**
- **[#146791](https://github.com/openclaw/openclaw/issues/146791)** — iOS App Store build connects but never publishes APNs relay registration. **OPEN, no fix PR.**
- **[#162194](https://github.com/openclaw/openclaw/issues/162194)** — Gateway shutdown hangs on `PluginRuntimeCloseRetainedError`, blocking Mac app updates. **OPEN, no fix PR.**
- **[#126315](https://github.com/openclaw/openclaw/issues/126315)** — Apple native chats fail routing guard with explicit unowned sessions. **OPEN, no fix PR.**
- **[#167078](https://github.com/openclaw/openclaw/issues/167078)** — Concurrent turns on same session key → "timed out draining work before reply session rollover". **OPEN, no fix PR.**

### P1 — High
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — 19–25 s context snapshot reads. **OPEN, no fix PR.**
- **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — 2.5–11.7 s plugin-load stalls on main thread. **OPEN, no fix PR.**
- **[#182369](https://github.com/openclaw/openclaw/issues/182369)** — Unbounded off-heap RSS growth. **OPEN, no fix PR.**
- **[#154812](https://github.com/openclaw/openclaw/issues/154812)** — Runaway RSS outside V8 heap → host OOM. **OPEN, no fix PR.**
- **[#203979](https://github.com/openclaw/openclaw/issues/203979)** — Telegram DM lane blocked up to 24 h by cancelled pending input. **OPEN, no fix PR.**
- **[#157605](https://github.com/openclaw/openclaw/issues/157605)** — Sustained 240–276% CPU from stuck `sessions.list` materialization. **OPEN, no fix PR.**
- **[#195478](https://github.com/openclaw/openclaw/issues/195478)** — Running turns pin every plugin in their generation; config writes time out. **OPEN, no fix PR.**

### P2 — Medium (selected)
- **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — 19-min update downtime. **OPEN, no fix PR.**
- **[#161379](https://github.com/openclaw/openclaw/issues/161379)** — CPU-core-pinning model-catalog refresh loop (regression). **OPEN, no fix PR.**
- **[#223431](https://github.com/openclaw/openclaw/issues/223431)** — Owner cannot edit own cron prompt from Discord (security-adjacent). **OPEN.**
- **[#203398](https://github.com/openclaw/openclaw/issues/203398)** — Browser tabs never capped/swept for subagents. **OPEN, linked PR open.**

**Pattern:** The most severe issues are concentrated in **persistence (WAL/SQLite), memory, and session lifecycle**, and most carry `clawsweeper:no-new-fix-pr`. That label appearing repeatedly on P0/P1 items is the single strongest health warning in today's data.

---

## 6. Feature Requests & Roadmap Signals

High-signal requests, ranked by plausibility of near-term inclusion:

| Request | Issue | Likelihood / Rationale |
|---|---|---|
| Semantic search for Knowledge (`knowledge_grep`) reusing memory embeddings | [#206611](https://github.com/openclaw/openclaw/issues/206611) | **High** — reuses existing embedding infra, opt-in, security-reviewed. |
| Durable recovery for async embedding batches | [#165208](https://github.com/openclaw/openclaw/issues/165208) | **High** — directly complements the memory-index reliability fixes closed today. |
| Native audio/video understanding for GPT-6.3 Astra | [#223970](https://github.com/openclaw/openclaw/issues/223970) | **Medium-High** — builds on documented transcription (#218622/#218629). |
| Least-privilege native node exec auto-review for headless runs | [#233548](https://github.com/openclaw/openclaw/issues/233548) | **Medium** — security-sensitive, needs maintainer clarification. |
| Multiple policy aliases resolving to one model | [#140213](https://github.com/openclaw/openclaw/issues/140213) | **Medium** — decision packet already exists, awaiting product call. |
| Traverse eligible profiles after subscription exhaustion before model fallback | [#195187](https://github.com/openclaw/openclaw/issues/195187) | **Medium** — well-scoped, auth-provider area is active. |
| Cron end conditions (`--until` / `--max-runs`) | [#130247](https://github.com/openclaw/openclaw/issues/130247) | **Low-Medium** — long-stale, `needs-product-decision`. |
| Active Memory escalation provider | [#151178](https://github.com/openclaw/openclaw/issues/151178) | **Low-Medium** — linked PR open but stale. |
| Doctor recovery for stranded requester settle wake | [#170562](https://github.com/openclaw/openclaw/issues/170562) | **Medium** — operator-recovery counterpart to #154252. |
| Control UI: browse/fork prior channel-chat segments after `/new` | [#158800](https://github.com/openclaw/openclaw/issues/158800) | **Medium** — UX-friction, recurring theme. |

**Prediction:** The next release is most likely to bundle **memory/knowledge search + embedding-batch durability**, **Codex sandbox read-policy hardening** (PRs #233652, #233655 are already in review), and **Remote Access / device management UX** (#234323). Larger architectural asks (cron end conditions, Active Memory escalation) are unlikely to land soon given the unresolved P0/P1 backlog.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update/restart reliability is the loudest complaint.** #181662 (19-min downtime) and #162194 (shutdown hangs blocking Mac updates) describe updates as risky, not routine.
- **Silent data/state loss** — #155119 (subagent answer truncated), #157325 (all replies fail), #203979 (24 h Telegram block), #216716 (unbounded main-session transcript). Users are losing work and trust.
- **Performance cliffs at scale** — #185111 (19–25 s reads), #211588 (11.7 s stalls), #182369/#154812 (RSS growth → OOM), #157605 (276% CPU). The system degrades materially with long-lived sessions and many plugins.
- **Operator ergonomics** — #223431 (owner can't edit own cron from Discord), #170562 (no supported recovery for stranded wake), #183966 (Workboard entry removed).

**Satisfaction signals:**
- Users are deeply invested: multi-month threads, precise reproductions, and detailed field reports (e.g., #198634's measured 25–38% divergence rate). The `clawsweeper:source-repro` label appears frequently — a sign of a disciplined reporting community.
- Positive reception for incremental polish PRs: Android UI fixes (#233422, #233430, #233448), Web UI stability (#234325, #234226), and diagnostics improvements (#231627, #234342) show maintainers are responsive to smaller UX complaints.

**Net sentiment:** *Frustrated but loyal.* Users are not abandoning OpenClaw — they are investing in detailed reports — but the unresolved P0/P1 set is eroding confidence in production use.

---

## 8. Backlog Watch

Long-unanswered or high-severity items needing maintainer attention, ranked by risk:

| Issue | Age | Why it needs attention |
|---|---|---|
| [#157325](https://github.com/openclaw/openclaw/issues/157325) | Since 2026-09-24 | P0: all agent replies fail until restart. No fix PR after 3 months. |
| [#154812](https://github.com/openclaw/openclaw/issues/154812) | Since 2026-09-21 | P1: host OOM / shutdown timeout. No fix PR. |
| [#162194](https://github.com/openclaw/openclaw/issues/162194) | Since 2026-09-30 | P0: shutdown hang blocks Mac app updates. No fix PR. |
| [#126315](https://github.com/openclaw/openclaw/issues/126315) | Since 2026-08-19 | P0: Apple routing guard failure, maintainer-filed. No fix PR. |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Since 2026-10-26 | P1: 46 comments, 19–25 s reads. No fix PR. |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Since 2026-12-03 | P1: main-thread plugin stalls. No fix PR. |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Since 2026-10-24 | P1: unbounded RSS, monitor never fires. No fix PR. |
| [#167078](https://github.com/openclaw/openclaw/issues/167078) | Since 2026-10-08 | P0: concurrent-turn session rollover failure. No fix PR. |
| [#214616](https://github.com/openclaw/openclaw/issues/214616) | Since 2026-12-07 | P0: WAL sidecar identity mismatch, self-SIGKILL. Sibling of just-closed #207162 — fix may generalize. |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Since 2026-08-26 | P2 but `diamond lobster`: delegated ACP runs unattributable ($0.04 parent vs $14.14 child). Stale, `needs-product-decision`. |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Since 2026-08-26 | P3: cron jobs cannot end. Stale, `needs-product-decision`. |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | Since 2026-09-06 | P3: multiple policy aliases → one model. Decision packet exists; awaiting product call. |

**Recommendation for maintainers:** Prioritize a **WAL/SQLite durability audit** (linking #207162, #214616, #157325) and a **main-thread/plugin-load profiling sprint** (linking #185111, #211588, #195478, #

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## AI Agent & Personal AI Assistant Open-Source Ecosystem
**Data window:** 2026-12-28 | **Projects analyzed:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is characterized by **four actively iterating projects plus one dormant** (IronClaw), each converging on a similar core architecture — gateway + plugin runtime + multi-channel adapters + persistent memory — while diverging sharply in maturity and stability. The dominant theme across all active projects is **the gap between feature velocity and production reliability**: every project shows high PR throughput but is simultaneously carrying unresolved P0/P1 defects in persistence, memory, and session lifecycle. Community feedback is remarkably consistent — users are not asking for more capabilities, they are asking for **predictable resource behavior, durable state semantics, and non-destructive updates**. The ecosystem has clearly entered a **post-hype consolidation phase**, where teams that solve correctness debt will win production deployments while those that don't will remain stuck in enthusiast-tier adoption.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | Open/Active | PRs Updated (24h) | Merged/Closed | Open | Release Status | Health Score* |
|---|---|---|---|---|---|---|---|
| **OpenClaw** | 388 | 214 | 500 | 162 | 338 | None (no release) | ⚠️ **5.5/10** — high velocity, severe unresolved P0/P1 debt |
| **Hermes Agent** | 50 | 27 | 50 | 8 | 42 | Canary `1.1.1+canary.20261227` | 🟡 **7.0/10** — responsive triage, Desktop regression debt |
| **IronClaw** | 0 | 0 | 0 | 0 | 0 | None | ⚫ **N/A** — no activity |
| **QwenPaw** | 5 | 5 | 26 | 0 merged (3 closed as "review later") | 23 | None (latest `2.3.1.post1`) | 🟡 **6.0/10** — high PR velocity, review bottleneck, single-contributor risk |
| **ZeroClaw** | 22 | 18 | 50 | 29 | 21 | None (roadmap to v1.0.0) | 🟢 **7.5/10** — strong merge cadence, review bottleneck on high-risk PRs |

\*Health score is a composite heuristic based on: closure-to-open ratio, P0/P1 fix-PR presence, maintainer responsiveness, and release cadence. Not an official metric.

**Observations:**
- **OpenClaw operates at 8–16× the raw activity of peers** but with the highest absolute P0 count and pervasive `clawsweeper:no-new-fix-pr` labels — a warning sign that issue filing outpaces remediation.
- **ZeroClaw has the best closure ratio (29/50 PRs closed)** — the strongest merge discipline in the cohort.
- **QwenPaw shows the clearest review bottleneck** — 3 PRs closed as "review later" rather than merged, and 11 of 20 top PRs from a single author.
- **IronClaw is effectively dormant** — excluded from further comparison.

---

## 3. OpenClaw's Position

### Advantages vs Peers
- **Scale of community**: 388 issues + 500 PRs touched in 24h is roughly **8× Hermes Agent, ~16× QwenPaw, ~18× ZeroClaw**. OpenClaw has the largest contributor and reporter base by an order of magnitude.
- **Multi-channel maturity**: Telegram, WebChat, Apple native, Android, Remote Access, CLI — the broadest integration surface in the cohort.
- **Institutionalized triage**: Labels like `clawsweeper:source-repro`, `diamond lobster`, and `needs-maintainer-review` indicate a mature triage taxonomy unmatched by peers.
- **Feature depth**: Sandbox read-policy hardening, persisted queued channel messages, SSH credential sign-in, security audits for linked plugins — architectural scope no peer matches.

### Technical Approach Differences
- **OpenClaw** leans toward **configuration-rich, plugin-generation-scoped architecture** (see #195478: "running turns pin every plugin in their generation") — powerful but the source of main-thread stalls and RSS growth.
- **Hermes Agent** emphasizes **Desktop-first UX** with a recently-defaulted redesigned shell — a product-led, not infrastructure-led, approach.
- **ZeroClaw** is the most **safety/sandbox-oriented** (bubblewrap sandbox PR, shell process-group reaping, operator-scoped credential RFC) — closest to a security-first stance.
- **QwenPaw** is the most **local-inference-forward** (llama.cpp/MLX engine dependency chain) and enterprise-Hub-oriented.

### Community Size Comparison
| Dimension | OpenClaw | Hermes | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| 24h issue volume | 388 | 50 | 22 | 5 |
| Top-thread comments | 46 | 27 | 31 | 5 |
| Maintainer visibility | Distributed triage | Single (`teknium1`) heavily active | Maintainer-review-bound | Single-contributor risk |
| Net sentiment | Frustrated but loyal | Engaged, regression-focused | Constructive, security-debate | Sophisticated, enterprise-leaning |

**Bottom line:** OpenClaw is the **ecosystem reference implementation** but is paying the cost of scale — it is the only project where unresolved P0 data-loss bugs (#214616, #157325) coexist with the ecosystem's largest user base.

---

## 4. Shared Technical Focus Areas

The following requirements emerge **independently across multiple projects**, indicating genuine ecosystem-wide pain points rather than project-specific bugs.

| Focus Area | Projects | Specific Needs |
|---|---|---|
| **Persistence & state durability** | OpenClaw (#207162, #214616, #157325 WAL/SQLite corruption; subagent answer truncation #155119), Hermes (#168067, #174880 pin persistence), QwenPaw (#9494 cron state lost on restart), ZeroClaw (#10755 memory provenance) | Durable state semantics; no silent loss; SQLite/WAL correctness; backfill state from history |
| **Memory / retrieval reliability** | OpenClaw (#196505 index capacity, #206611 semantic search), QwenPaw (embedding batches #165208), ZeroClaw (#13274 rerank min-score, #13585 pgvector hybrid recall) | Bounded memory index growth; durable embedding batches; hybrid (dense+sparse) recall |
| **Main-thread / performance cliffs** | OpenClaw (#185111 19–25s reads, #211588 11.7s plugin stalls, #182369 RSS growth), Hermes (#175771 compaction aborts), ZeroClaw (#13549 channel turn re-prefill) | Non-blocking context scans; bounded resource use; prefix-cache preservation |
| **Provider diversity & fallback** | OpenClaw (#195187 profile traversal), Hermes (#176659 fallback chain no memory), ZeroClaw (#12361 `reasoning_content`, #12478 Anthropic accounting), QwenPaw (#9515 Maritaca, #9517 Keenable) | Predictable fallback; provider-compat structs; memory of dead rungs |
| **MCP / tool integration hardening** | OpenClaw (#195478 plugin pinning), Hermes (#174541/#166304 editor MCP bricking, ACP capabilities), ZeroClaw (deferred MCP search ranking #13715), QwenPaw (#9518 argument identity binding, #9360 stdio retry) | Resilience to dead MCP servers; anti-prompt-injection; capability advertisement |
| **Channel robustness** | OpenClaw (#203979 Telegram 24h block), Hermes (#171300 WebSocket 30s drops), QwenPaw (#9514 Telegram STARTUP_TIMEOUT), ZeroClaw (WhatsApp/iMessage/Matrix fixes) | Startup timing tolerance; reconnect logic; attachment persistence |
| **Non-destructive updates** | OpenClaw (#181662 19-min downtime, #162194 shutdown hang), Hermes (#174565 rollback to v1.0.8), ZeroClaw (hot-reload #13356) | Zero-downtime updates; safe rollback; live-reload without restart |
| **Sandbox / security defaults** | OpenClaw (#233652/233655 read policy), Hermes (#172264 device-exec bypass, just closed), ZeroClaw (#13358 bubblewrap, #12422 credential RFC) | Least-privilege defaults; operator-managed credentials without model exposure |

**Key insight:** The **top three areas — persistence, memory, performance — appear in every active project**. These are not individual project bugs; they are **structural weaknesses of the current agent gateway architecture** that the entire ecosystem is struggling to solve simultaneously.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary feature focus** | Breadth: multi-channel, Remote Access, plugin ecosystem | Desktop UX depth; editor integration (Zed/JetBrains/Orca) | Local inference + enterprise Hub + i18n | Safety/sandbox + operator credential scoping |
| **Target users** | Power users, self-hosters, multi-platform operators | Desktop-first individual + editor-centric developers | Enterprise (~100 seats), Portuguese/Brazilian market, local-model users | Security-conscious operators, multi-provider deployments |
| **Technical architecture** | Generation-scoped plugin runtime; heavy config surface | Desktop shell + remote `hermes serve`; ACP protocol | Console + Hub + channel adapters; MLX/llama.cpp engine chain | Daemon + gateway + channels; bubblewrap sandbox; provider abstraction |
| **Channel strategy** | Widest (Telegram, WebChat, Apple, Android, Remote) | Desktop + Mobile + webapp + Telegram/Discord | WeChat, Feishu, Telegram | WhatsApp, iMessage, Matrix, Mattermost, Telegram |
| **Release discipline** | No releases (accumulating debt) | Canary cadence (v1.1.1 line) | No new releases | Roadmap tracker toward v1.0.0 |
| **Bus factor** | Distributed (low risk) | Concentrated (`teknium1`) | High concentration (`ykakade`, 11/20 PRs) | Distributed (low risk) |
| **Signature risk** | Scale outpacing remediation | Desktop regression surface | Review throughput / single-contributor | High-risk PR review bottleneck |

**Strategic read:**
- **OpenClaw** is the "everything platform" — competing on surface area, vulnerable on reliability.
- **Hermes** is the "polished desktop experience" — competing on UX, vulnerable to redesign regressions.
- **QwenPaw** is the "sovereign/enterprise" play — competing on local models and org governance, vulnerable to contributor concentration.
- **ZeroClaw** is the "trustworthy agent runtime" — competing on safety and provider correctness, vulnerable to review throughput on high-risk changes.

These are **complementary rather than directly competing** positions — no two projects occupy the same strategic niche.

---

## 6. Community Momentum & Maturity

### Activity Tiers

**Tier 1 — High-velocity, high-debt:** 
- **OpenClaw** — Largest community, fastest iteration, but accumulating correctness debt faster than it can be retired. *Rapidly iterating, not stabilizing.*

**Tier 2 — Active, stabilizing:**
- **Hermes Agent** — 23 issues closed in 24h, canary releases flowing, hot bugs fixed within days. *Rapidly iterating with active stabilization.*
- **ZeroClaw** — 29 PRs closed, strong merge discipline, clear v1.0.0 roadmap. *Stabilizing toward a release milestone.*

**Tier 3 — Active with bottleneck:**
- **QwenPaw** — High PR input (26), low merge output (0 net), single-contributor dependency. *Iterating but not converging; review-bound.*

**Tier 4 — Dormant:**
- **IronClaw** — No activity. *Status unknown; likely paused or archived.*

### Maturity Assessment

| Project | Community Size | Code Maturity | Release Maturity | Production Readiness |
|---|---|---|---|---|
| OpenClaw | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⚠️ Not yet — P0 data-loss bugs open |
| Hermes | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 🟡 Approaching — mobile/Desktop regressions |
| QwenPaw | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ | 🟡 Approaching — cron/state trust gaps |
| ZeroClaw | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | 🟢 Closest — clear v1.0.0 path |

**Notable pattern:** Projects with **higher contributor concentration (Hermes, QwenPaw) show faster individual responsiveness but slower structural progress**, while projects with **distributed triage (OpenClaw, ZeroClaw) show more systematic progress but face review bottlenecks on high-risk changes.** Both models have visible failure modes in this snapshot.

---

## 7. Trend Signals

The following industry trends are extracted from cross-project community feedback and are directly actionable for AI agent developers.

### Trend 1: Reliability is now the primary competitive axis
Across all projects, the most-commented threads are **not feature requests** — they are stability defects (OpenClaw #157325/#211588/#182369; QwenPaw #9494/#9514; ZeroClaw #13786). **Users have stopped asking "what can it do?" and started asking "will it still be running tomorrow?"** Projects that publish a credible reliability story in 2027 will take production deployments.

### Trend 2: Persistence layer is the ecosystem's weakest link
WAL/SQLite corruption (OpenClaw #207162/#214616), cron state loss (QwenPaw #9494), and memory provenance bugs (ZeroClaw #10755) all coexist. **The agent gateway stack has no settled persistence pattern.** Developers building on this space should expect to define their own WAL/checkpoint/backfill discipline — and should treat any claim of "durable state" from upstream as unverified.

### Trend 3: Context/session scalability is unsolved at scale
OpenClaw's 19–25s context reads on a 231,865-event session (#185111) and Hermes's compaction deferral regressions (#175771) show that **the transcript-as-context model breaks down beyond a few thousand turns.** Expect to see growing demand for tiered summarization, semantic session retrieval, and checkpoint-based context reconstruction — areas currently underdeveloped across all projects.

### Trend 4: MCP integration is maturing but fragile
Every project has MCP-related hardening in flight (OpenClaw plugin pinning #195478; Hermes editor MCP #166304; ZeroClaw deferred search #13715; QwenPaw argument binding #9518). **MCP is becoming the standard tool protocol, but resilience semantics (dead server, timeout, capability negotiation) remain inconsistent** — a gap ripe for standardization.

### Trend 5: Security is shifting from "sandbox" to "credential scoping"
ZeroClaw's 31-comment credential RFC (#12422), Hermes's device-execution-default fix (#172264), and OpenClaw's Codex read-policy PRs (#233652/#233655) all point to the same evolution: **the question is no longer "can the agent run code?" but "can the agent act on my accounts without seeing my secrets?"** This is the next major architectural battleground.

### Trend 6: Local/on-device inference is entering the roadmap
QwenPaw's llama.cpp/MLX dependency chain (#8649 → #8647 → #8648) and ZeroClaw's non-Ollama local provider issues (#13779) indicate **local inference is moving from experiment to supported tier**. Expect this to become table-stakes in 2027, especially for enterprise deployments.

### Trend 7: Update/restart reliability is a first-class UX requirement
OpenClaw's 19-minute update downtime (#181662) and Hermes's v1.0.8 rollback pattern (#174565) show that **agent deployments are long-running services whose operators cannot afford disruptive updates.** Hot-reload (ZeroClaw #13356) and background-safe upgrades will become differentiators.

### Trend 8: Single-contributor concentration is a systemic fragility
QwenPaw (`ykakade`, 11/20 PRs) and Hermes (`teknium1` visible on most fixes) show that **several key projects depend on a small number of individuals.** For downstream adopters, this is a supply-chain risk to weigh alongside licensing and stability.

---

## Strategic Takeaways for Decision-Makers

1. **None of the four active projects is production-ready without qualification.** Each has open P0/P1 defects in state, persistence, or session lifecycle.
2. **OpenClaw is the reference but the riskiest to adopt raw** — best for experimentation, requires active monitoring for production.
3. **ZeroClaw shows the healthiest release discipline** and the clearest v1.0.0 path — the best candidate for teams needing a stable runtime.
4. **Hermes is the strongest desktop UX play** but carries redesign-regression debt on the current default shell.
5. **QwenPaw is the sovereign/enterprise option**, best suited to teams prioritizing local inference and org governance over multi-channel breadth.
6. **Every project is converging on the same unmet needs** (durable state, bounded resources, MCP resilience, credential scoping) — meaning a cross-project solution pattern, not a per-project fix, is what the ecosystem actually needs next.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-28 | **Repository:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows high, sustained development activity on 2026-12-28: 50 issues and 50 PRs were updated in the last 24 hours, with 23 issues closed against 27 still active and 8 PRs merged/closed against 42 open. A new canary build (`v1.1.1+canary.20261227T064431Z`) shipped, indicating the 1.1.x line is in active stabilization. The issue mix is heavily weighted toward Desktop redesign regressions (#163051 tracker), Windows-specific bugs, and session/connection-scope persistence problems, suggesting the recently-defaulted redesigned Desktop shell (#152168) remains the dominant source of user friction. Maintainer `teknium1` is visibly triaging and authoring fixes in real time (PRs #177600, #177589, #177592), which is a healthy signal for responsiveness. Overall project health: **active and responsive, but carrying meaningful Desktop stability debt.**

---

## 2. Releases

**New release:** `canary.20261227T064431Z-v1.1.1` — *Hermes Agent v1.1.1+canary.20261227T064431Z* (released December 27, 2026).

- Canary/pre-release channel build of the v1.1.1 line, with Hermes Desktop binaries distributed (macOS Apple Silicon DMG listed; build table truncated in source data).
- **Breaking changes / migration notes:** None stated in the available release excerpt. As a canary tag, it should be treated as pre-stable; the issue stream shows users on v1.1.1 backends (e.g., #176926) and users rolling back to v1.0.8 to work around regressions (#174565), so production users are advised to pin stable tags.

---

## 3. Project Progress

**Merged/closed PRs today (8 total):**
- [#168536](https://github.com/NousResearch/hermes-agent/pull/168536) — *Desktop Voice Chat: what the voice says shows in the chat (display-only)* — closed; improves voice/chat coherence in Voice Chat.
- Remaining 7 merged/closed PRs are not itemized in the provided data.

**Notable closed issues indicating fixes landed or resolution reached (23 closed):**
- [#171300](https://github.com/NousResearch/hermes-agent/issues/171300) — Remote-gateway WebSocket dropped every ~30s (`client_disconnect code=1000`) on CLI and MS Store builds — **closed** (13 comments; high-impact connectivity fix).
- [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) — Android Mobile rejecting `login_id` after self-hosted Nous sign-in — **closed**.
- [#161023](https://github.com/NousResearch/hermes-agent/issues/161023) — Windows Ctrl+C/V/X/A/Z broken in chat composer — **closed**.
- [#166869](https://github.com/NousResearch/hermes-agent/issues/166869) — Session row actions silently suppressed with duplicate gateway registrations — **closed**.
- [#168067](https://github.com/NousResearch/hermes-agent/issues/168067), [#174880](https://github.com/NousResearch/hermes-agent/issues/174880) — Stale pin-list / re-pin after reload on SSH/WSL and webapp — **closed** (session pinning persistence cluster largely resolved).
- [#169825](https://github.com/NousResearch/hermes-agent/issues/169825) — Render-layer reply swap (data intact) — **closed**.
- [#170386](https://github.com/NousResearch/hermes-agent/issues/170386) — STT settings re-asking for configured OpenAI key — **closed**.
- [#172264](https://github.com/NousResearch/hermes-agent/issues/172264) — Security: default-on "Execution on this computer" bypassing terminal-backend isolation — **closed** (security-relevant).
- [#173926](https://github.com/NousResearch/hermes-agent/issues/173926) — Desktop not live-rendering Mobile-sent messages — **closed**.
- [#171915](https://github.com/NousResearch/hermes-agent/issues/171915) — Subagent roster reviving completed children — **closed**.
- [#169003](https://github.com/NousResearch/hermes-agent/issues/169003) — Default profile dropped on shared gateway — **closed**.
- [#163703](https://github.com/NousResearch/hermes-agent/issues/163703), [#163737](https://github.com/NousResearch/hermes-agent/issues/163737), [#176608](https://github.com/NousResearch/hermes-agent/issues/176608) — Desktop/webapp UX fixes — **closed**.

**Feature work advancing in open PRs:**
- [#177599](https://github.com/NousResearch/hermes-agent/pull/177599) — Keyboard pane navigation and rebindable shortcuts for Desktop.
- [#177589](https://github.com/NousResearch/hermes-agent/pull/177589) — File version preview, compare, and restore in Desktop.
- [#177600](https://github.com/NousResearch/hermes-agent/pull/177600) — Editor (Zed/JetBrains/Orca) remote MCP tool support + resilience to one dead tool server.
- [#177592](https://github.com/NousResearch/hermes-agent/pull/177592) — Restore `hermes version` (unblocks Harbor benchmark installs).
- [#177596](https://github.com/NousResearch/hermes-agent/pull/177596) — Desktop startup uses the saved gateway session token.

---

## 4. Community Hot Topics

| Rank | Item | Comments / 👍 | Link |
|---|---|---|---|
| 1 | **Tracker: Desktop redesign — bugs, UX problems and regressions since #152168** (OPEN) | 27 / 4 | [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) |
| 2 | Remote-gateway WebSocket closed every ~30s on CLI + MS Store (CLOSED) | 13 / 0 | [#171300](https://github.com/NousResearch/hermes-agent/issues/171300) |
| 3 | Prepared-compaction deferral ends fitting turn as `compression lock held` (OPEN) | 11 / 1 | [#175771](https://github.com/NousResearch/hermes-agent/issues/175771) |
| 4 | Android Mobile rejects `login_id` after self-hosted sign-in (CLOSED) | 8 / 2 | [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) |
| 5 | Desktop spellcheck suggestions never reach custom context menu (OPEN) | 7 / 0 | [#150871](https://github.com/NousResearch/hermes-agent/issues/150871) |
| 6 | Shopify connector initiation fails before OAuth; Desktop stuck "Waiting" (OPEN, P1, blocked) | 7 / 0 | [#166190](https://github.com/NousResearch/hermes-agent/issues/166190) |

**Underlying needs:** (1) The master tracker's dominance shows users want a single accountable place to report and track Desktop redesign fallout — a sign the redesign shipped faster than its regression surface could be absorbed. (2) Connectivity/auth issues (#171300, #174565) draw heavy engagement because they hard-block self-hosted and mobile users — reliability of the gateway handshake is the top trust factor. (3) Compaction behavior (#175771) reflects power users running long tool-heavy sessions where context management must degrade gracefully, not abort turns.

---

## 5. Bugs & Stability

**Ranked by severity (open items unless noted):**

**P1 / Blocking**
- [#166190](https://github.com/NousResearch/hermes-agent/issues/166190) — Shopify hosted connector fails before OAuth URL creation; Desktop stuck in "Waiting" state, Reopen inert. Tagged `blocked`; no fix PR identified in today's data.
- [#174565](https://github.com/NousResearch/hermes-agent/issues/174565) — **Closed today**: Android `login_id` rejection breaking self-hosted sign-in (v1.0.8 worked → v1.0.8 regression).

**P2 / High**
- [#175771](https://github.com/NousResearch/hermes-agent/issues/175771) — Regression from 2026-12-23 update (#175249): prepared-compaction deferral aborts fitting turns with spurious `compression_deferred`. **No fix PR visible yet** — high priority given it's a fresh regression.
- [#176659](https://github.com/NousResearch/hermes-agent/issues/176659) — Fallback chain has no memory; dead rung retried first every turn (wasted spend/latency).
- [#176926](https://github.com/NousResearch/hermes-agent/issues/176926) — Desktop: clicking image in user message opens message editor.
- [#174541](https://github.com/NousResearch/hermes-agent/issues/174541) — ACP: one persistently broken editor MCP server bricks the entire session. **Fix PR exists:** [#166304](https://github.com/NousResearch/hermes-agent/pull/166304) (open, since Dec 8).
- [#177578](https://github.com/NousResearch/hermes-agent/issues/177578) — `web_search` silently caps Keenable results at 20 despite schema max 100 (silent data truncation).
- [#150871](https://github.com/NousResearch/hermes-agent/issues/150871) — Desktop spellcheck suggestions never reach context menu (spellcheck off by design in composer; long-standing).
- [#145383](https://github.com/NousResearch/hermes-agent/issues/145383) — Desktop archived view leaks non-archived pinned sessions.

**Closed today with fixes (stability wins):** WebSocket 30s disconnect (#171300), Windows clipboard shortcuts (#161023), reply render-swap (#169825), pin persistence cluster (#168067, #174880, #166869), subagent roster revival (#171915), STT key prompt (#170386), device-bridge security default (#172264), default-profile drop (#169003), Mobile→Desktop live render (#173926).

**P3**
- [#177408](https://github.com/NousResearch/hermes-agent/issues/177408) — Windows Desktop shows completed chat as "Working" after Live Voice ends (stale status).
- [#176708](https://github.com/NousResearch/hermes-agent/issues/176708) — Japanese text renders with Simplified Chinese glyph variants (webapp font stack lacks JP fallback).

**On the PR side, today's incoming fixes:** [#177596](https://github.com/NousResearch/hermes-agent/pull/177596) (gateway token at startup), [#177592](https://github.com/NousResearch/hermes-agent/pull/177592) (`hermes version` regression breaking Harbor benchmark harnesses), [#177593](https://github.com/NousResearch/hermes-agent/pull/177593) (notice labels lost on replay), [#164597](https://github.com/NousResearch/hermes-agent/pull/164597) (compression attempt budget never re-armed with plugin engines), [#177568](https://github.com/NousResearch/hermes-agent/pull/177568) (corrupt deferred-pick slot leaks raw JSONDecodeError).

---

## 6. Feature Requests & Roadmap Signals

- **Desktop keyboard navigation** — [#177599](https://github.com/NousResearch/hermes-agent/pull/177599): rebindable pane/item shortcuts (accessibility and power-user demand).
- **File version history UI** — [#177589](https://github.com/NousResearch/hermes-agent/pull/177589): preview/compare/restore earlier file versions in Desktop (extends existing CLI rollback).
- **Editor-ecosystem integration** — [#177600](https://github.com/NousResearch/hermes-agent/pull/177600) and long-pending ACP capability advertisement PRs ([#66252](https://github.com/NousResearch/hermes-agent/pull/66252), issue [#137500](https://github.com/NousResearch/hermes-agent/issues/137500), [#124910](https://github.com/NousResearch/hermes-agent/issues/124910)): HTTP/SSE MCP server support in `hermes acp` so Zed/JetBrains/Orca and external runtimes (e.g., qwen-audio-agent) can attach tool servers.
- **Cross-platform shared sessions** — [#135404](https://github.com/NousResearch/hermes-agent/pull/135404) (adapter side): Telegram + Discord sharing one conversation key safely; marked `needs-decision`.
- **Queued-message visibility in Web UI** — referenced in #176608 (closed): users want queue state and a "unwedge session" control.
- **Plugin catalog churn** — theme and tool plugin version bumps ([#177594](https://github.com/NousResearch/hermes-agent/pull/177594), [#177597](https://github.com/NousResearch/hermes-agent/pull/177597), [#177598](https://github.com/NousResearch/hermes-agent/pull/177598)) show an actively maintained plugin ecosystem.

**Prediction for next release:** Desktop keyboard shortcuts, file-version restore, `hermes version` restoration, and the ACP MCP-capability advertisement are the most likely to land in the next v1.1.x cut; the cross-platform session-sharing work remains a maintainer decision point.

---

## 7. User Feedback Summary

**Pain points:**
- **Desktop redesign fallout dominates feedback** — the #163051 tracker with 27 comments and the steady stream of Desktop bugs (spellcheck, clipboard, image-click, status indicators) indicate the redesigned shell, now default since Dec 2, still has rough edges users encounter daily.
- **Connection/auth reliability** — self-hosted estate users (multi-client Windows → remote `hermes serve`) suffer WebSocket drops and profile/scope mismatches (#171300, #169003, #168067); mobile users hit auth regressions (#174565). These are trust-critical for self-hosting.
- **Persistence and state leaks** — pin/archive state resurrecting (#168067, #174880, #145383) erodes confidence in session management.
- **Long-session robustness** — #175771 and #176659 show power users running extended tool-heavy turns hit spurious compaction aborts and wasteful fallback retries.
- **Silent behavior** — web_search cap (#177578) and hidden default-on device execution (#172264) reflect demand for explicit, predictable behavior.

**Satisfaction signals:** Despite the bug volume, 23 issues closed in 24h, rapid triage by maintainers, several hot bugs resolved within days (WebSocket drops, Android login), and active positive engagement (👍 on tracker #163051, #174565, #168067, #173926) suggest users are engaged and see responsiveness — frustration is targeted at regressions, not project direction.

---

## 8. Backlog Watch

| Item | Age | Status | Why it needs attention |
|---|---|---|---|
| [#66252](https://github.com/NousResearch/hermes-agent/pull/66252) — fix(acp): advertise mcpCapabilities | **~5.5 months** (since 2026-07-17) | OPEN, P4, sweeper:blast-moderate | Duplicate-effort notices: issues [#137500](https://github.com/NousResearch/hermes-agent/issues/137500) and [#124910](https://github.com/NousResearch/hermes-agent/issues/124910) (since Sep) mark ecosystem integration blocked; today's PR [#177600](https://github.com/NousResearch/hermes-agent/pull/177600) directly depends on this capability. Maintainers should consolidate and merge one canonical fix. |
| [#124910](https://github.com/NousResearch/hermes-agent/issues/124910) / [#137500](https://github.com/NousResearch/hermes-agent/issues/137500) — ACP omits mcpCapabilities | ~3 months | OPEN, P4, marked duplicate | External runtimes (qwen-audio-agent) still blocked; stale-tagged despite concentrated demand. |
| [#116401](https://github.com/NousResearch/hermes-agent/pull/116401) — BlueBubbles dedup without losing late attachments | ~3.3 months (since 2026-09-19) | OPEN, P2, needs-decision | Fixes three issues (#30708, #34372, #38339); durable duplicate-turn bug in a messaging adapter, awaiting decision. |
| [#156648](https://github.com/NousResearch/hermes-agent/pull/156648) — name remote session workspace / load project context | ~6 weeks | OPEN, P2 | Remote backend (ssh/docker/modal) sessions are "blind about their own project" — significant usability gap for remote users. |
| [#127214](https://github.com/NousResearch/hermes-agent/pull/127214) — update refreshes dashboards for all profiles | ~3 months (since 2026-09-29) | OPEN, P2, sweeper:risk-compatibility | Multi-profile users get stale dashboards after updates; compatibility-tagged and aging. |
| [#163889](https://github.com/NousResearch/hermes-agent/pull/163889) — kanban receipt recovery window via agent.deadline | ~3.5 weeks | OPEN, P2 | Hard-coded 180s `RECEIPT_RECOVERY_S` breaks operators with longer gateway stalls. |
| [#166304](https://github.com/NousResearch/hermes-agent/pull/166304) — editor MCP discovery failure no longer refuses turn | ~3 weeks | OPEN, P2 | Direct fix for the bricked-session P2 [#174541](https://github.com/NousResearch/hermes-agent/issues/174541); ready for maintainer review. |
| [#135404](https://github.com/NousResearch/hermes-agent/pull/135404) — origin-safe shared sessions across platforms | ~2.5 months (since 2026-10-09) | OPEN, P3, needs-decision, dual risk tags | Long-flagged design decision (~#79198 adapter work); risk tags suggest care but staleness risks rework. |

---

*Generated from GitHub activity data for 2026-12-28. Counts reflect the sampled top items (30 of 50 issues, 20 of 50 PRs) provided.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-28

## 1. Today's Overview

QwenPaw shows **high-velocity development activity** with 26 PRs and 5 issues updated in the last 24 hours, though no new releases were cut. The PR pipeline is dominated by a single prolific contributor (`ykakade`), who authored 11 of the top 20 PRs — a concentration worth noting for project bus-factor risk. Activity skews heavily toward **polish, reliability, and platform breadth**: provider integrations (Maritaca, Keenable), MCP security hardening, Console UX fixes (history scrolling, reply timing), and local-model engine work. Three PRs were closed today, but all were marked "Close-and-review-later" rather than merged, suggesting the maintainers are triaging aggressively but not landing changes. No new releases, and all 5 active issues remain open — including two fresh bugs against the current `2.3.1.post1` build.

---

## 2. Releases

**None.** No new releases in the last 24 hours. The latest stable line referenced across issues remains `2.3.1.post1`, which now has at least three open regressions reported against it (see §5).

---

## 3. Project Progress

**Closed/merged today (3 PRs — all closed, none merged):**

- **[#9524](https://github.com/agentscope-ai/QwenPaw/pull/9524)** `[CLOSED]` — `feat(feishu): merge the text messages of one reply`. Would have reused the existing `channel.text_merge.v1` policy (already used by WeChat) to collapse multi-step Feishu replies into one notification. Closed for later review.
- **[#9523](https://github.com/agentscope-ai/QwenPaw/pull/9523)** `[CLOSED]` — `feat(console): show how long each reply took`. Would have surfaced per-reply timing (`12.4s · 3 model calls · 2 tool calls`) with hover step breakdown. Closed for later review.
- **[#9520](https://github.com/agentscope-ai/QwenPaw/pull/9520)** `[CLOSED]` — `feat(governance): allow built-in ASK rules to be disabled`. Would have added `security.gover...` setting so built-in rules like `Bash(sudo *)` could be overridden. Closed for later review.

**Notable advancement signals:** A dependency chain for local-model support is progressing — [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) (llama.cpp GPU controls) is already merged, and the next two stages ([#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) managed MLX engine, [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) Console engine/GPU UI) are actively updated today. This suggests local/on-device inference is a strategic direction for the next release.

---

## 4. Community Hot Topics

The most-discussed items in the last 24h (by comment count):

| Item | Type | Comments | Link |
|------|------|----------|------|
| #9494 — Cron state lost on restart | Issue | 5 | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) |
| #9510 — `cron update` crash on text→agent conversion | Issue | 3 | [#9510](https://github.com/agentscope-ai/QwenPaw/issues/9510) |
| #9514 — Telegram channel STARTUP_TIMEOUT | Issue | 2 | [#9514](https://github.com/agentscope-ai/QwenPaw/issues/9514) |
| #9300 — Hub org-level catalog/templates | Issue | 2 | [#9300](https://github.com/agentscope-ai/QwenPaw/issues/9300) |
| #9505 — Console scroll jumps to history boundary | Issue | 2 | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) |

**Underlying needs analysis:**

- **Persistence & durability** is the top theme. #9494 (cron state not surviving restarts) reflects a real operational gap: users running scheduled automations expect state continuity. This is a reliability trust issue — if a user can't trust that a scheduled job "ran," the scheduler feature feels unreliable.
- **Channel robustness** (#9514) points to a growing multi-platform integration surface (Telegram, Feishu, WeChat) where startup timing assumptions break on slower/mobile-class hardware.
- **Enterprise/organizational adoption** (#9300) signals QwenPaw is being evaluated for ~100-seat deployments with existing business systems — a maturity inflection point.
- **Console UX at scale** (#9505) reflects users running long, multi-day conversations where viewport handling matters.

---

## 5. Bugs & Stability

Ranked by severity:

**High:**
- **[#9510](https://github.com/agentscope-ai/QwenPaw/issues/9510)** — `cron update --type agent --text ...` **crashes** before the CLI sends the update; the existing job stays unchanged (safe failure, but a hard block on a documented workflow). Reported against `2.3.1.post1`. Related PR #62xx referenced but not identified as a fix.
- **[#9514](https://github.com/agentscope-ai/QwenPaw/issues/9514)** — Telegram channel **never starts** on `2.3.1.post1` on Windows; `STARTUP_TIMEOUT` with empty cause, and a console plugin update to `0.1.4` never applies. The worker "misses launch deadline, never retried" — a persistent failure with no recovery path.
- **[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)** — `CronJobState` (`last_run_at`/`last_status`/`last_error`) is **not backfilled from persisted history on restart**; every job reads as "never ran" until next execution. Silent data-correctness issue affecting trust in automation.

**Medium:**
- **[#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505)** — Console **regression** in `2.3.1.post1`: scrolling up in long multi-day sessions jumps to the previous history-window boundary. A fix PR exists: [#9522](https://github.com/agentscope-ai/QwenPaw/pull/9522) (`fix(console): keep loading older history after a message is sent`).

**Fix-PR presence:** Only #9505 has a directly linked fix PR (#9522) open today. #9494, #9510, and #9514 have no linked fix PRs yet.

**Adjacent stability work in flight:** [#9525](https://github.com/agentscope-ai/QwenPaw/pull/9525) (recover sessions exceeding provider video limits), [#9360](https://github.com/agentscope-ai/QwenPaw/pull/9360) (retry stdio MCP connections after timeout), [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) (publish bound port before startup).

---

## 6. Feature Requests & Roadmap Signals

**User-requested features today:**

- **[#9300](https://github.com/agentscope-ai/QwenPaw/issues/9300)** — *Hub: organization-level catalog and templates for Agent, Skill, and Tool/MCP shared with business frontends.* A deployed Hub 2.2.0 user preparing ~100-user production rollout wants admin-managed, org-scoped sharing of agents/skills/tools across 10+ internal systems. **Strong enterprise roadmap signal.**

**Feature PRs in flight that may land next:**

- **Provider breadth:** [#9515](https://github.com/agentscope-ai/QwenPaw/pull/9515) adds **Maritaca AI** (Brazilian Portuguese ecosystem); [#9517](https://github.com/agentscope-ai/QwenPaw/pull/9517) adds **Keenable** as an optional web-search provider.
- **Local/on-device inference:** [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) + [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) — managed MLX engine + Console GPU/engine controls (depends on merged #8649).
- **Security hardening:** [#9518](https://github.com/agentscope-ai/QwenPaw/pull/9518) binds MCP tool arguments to trusted request identity (anti-prompt-injection); [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) flags obfuscated text and remote payloads in skills.
- **Operational tooling:** [#9519](https://github.com/agentscope-ai/QwenPaw/pull/9519) adds `qwenpaw storage report` and a compaction command to reclaim bloated `history.db` (a reported 239 MB file held only ~9 MB of live data).
- **Governance:** [#9520](https://github.com/agentscope-ai/QwenPaw/pull/9520, closed) — disable built-in ASK rules.
- **i18n:** [#9513](https://github.com/agentscope-ai/QwenPaw/pull/9513) improves Brazilian Portuguese translations and adds pt-BR to the agent language selector.

**Prediction:** Given the local-model dependency chain and the security/MCP hardening cluster, the next minor release likely emphasizes **local inference support + MCP security** rather than new channels.

---

## 7. User Feedback Summary

**Pain points:**

- **Trust in automation:** Cron state loss (#9494) and the `cron update` crash (#9510) undermine confidence in scheduling features — users can't reliably build unattended workflows.
- **Multi-channel reliability on modest hardware:** The Telegram startup failure (#9514) on a Windows desktop shows channel integrations are fragile to timing on consumer hardware.
- **Disk bloat is a real operational cost:** The storage PR (#9519) citation of a 239 MB DB holding 9 MB of live data indicates long-running users silently accumulate garbage.
- **Console ergonomics for power users:** Viewport jumping (#9505) and (previously closed) reply-timing visibility (#9523) show users conducting long, heavy sessions want better observability and navigation.
- **UX friction in configuration:** The closed governance PR (#9520) reflects a user hitting a wall where disabling a built-in rule had no effect — a "why won't my setting work" frustration.

**Use cases observed:** scheduled reminders/automations, agent tasks with heavy tool-calling, multi-day conversations, multi-platform chat delivery (WeChat, Feishu, Telegram), enterprise deployment with business-system integration (~100 users), and Brazilian Portuguese localization.

**Satisfaction signals:** High feature-request quality and detailed bug reports (with version, source revision, environment, and repro steps) suggest an engaged, technically sophisticated user base. The volume of contributor PRs — including first-time contributors ([#9513](https://github.com/agentscope-ai/QwenPaw/pull/9513)) — indicates a healthy onboarding funnel.

---

## 8. Backlog Watch

**Long-open items needing maintainer attention:**

- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** — *Managed MLX engine + runtime auto-update* (`size/XXL`, open since **2026-11-09**, ~7 weeks). Explicitly marked as a **required backend dependency** that must merge before #8648. Stalled XXL PRs at the head of a dependency chain are a roadmap bottleneck.
- **[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)** — *Console engine/GPU/MLX UI* (`size/XL`, open since **2026-11-09**). Blocked on #8647; both are the visible tip of the local-model initiative.
- **[#9300](https://github.com/agentscope-ai/QwenPaw/issues/9300)** — *Hub org-level catalog* (open since **2026-12-16**, only 2 comments). A production-deployment feature request from a user scaling to ~100 seats with no visible maintainer triage response yet.
- **[#9360](https://github.com/agentscope-ai/QwenPaw/pull/9360)** — *Retry stdio MCP drivers after first connection timeout* (`Under Review`, open since **2026-12-18**). Directly adjacent to the live Telegram/startup-timeout class of bugs; worth accelerating.
- **[#9238](https://github.com/agentscope-ai/QwenPaw/pull/9238)** — *Configure the Scroll summary model* (open since **2026-12-13**). Enables using a cheaper model for context compaction — a cost-control feature likely valuable to heavy users.

**Triage observation:** All three PRs closed today were labeled "Close-and-review-later" rather than merged or rejected — a pattern that may indicate maintainer bandwidth constraints. Combined with the large single-contributor footprint (`ykakade`), the project would benefit from faster review throughput and broader reviewer distribution to keep the pipeline healthy.

---

*Data source: github.com/agentscope-ai/QwenPaw, window 2026-12-27 → 2026-12-28. Comment counts shown as "undefined" for PRs reflect unavailable/missing reaction metadata in the source data.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-28

## 1. Today's Overview

ZeroClaw shows **high sustained activity**: 22 issues updated in 24h (18 open, 4 closed) and 50 PRs updated (29 merged/closed, 21 open), with zero new releases. The merged/closed PR batch is notably strong — at least 15 closed PRs appear in the top-20-by-comments list alone, spanning channel fixes (WhatsApp, iMessage, Matrix), tool correctness (http_request headers, web_fetch byte limits, tool_search ranking), gateway/daemon reliability, and memory rerank scoring. However, the backlog signals health concerns: several high-risk (`risk:high`) XL PRs have been open for weeks with `needs-author-action` or `needs-maintainer-review` labels, and long-running issues (#10755 since September, #9940/#9198 since July-August) remain active. Activity assessment: **healthy velocity with a growing review bottleneck** — closure rate is good, but a substantial queue of large, high-risk PRs awaits maintainer attention.

---

## 2. Releases

No new releases in the last 24h. (Roadmap context: [Tracker #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) tracks the v1.0.0 roadmap; issue #13258 references v0.9.2 features merged into master.)

---

## 3. Project Progress

**Merged/closed PRs (highlights from the 29 closed):**

- **[PR #13736](https://github.com/zeroclaw-labs/zeroclaw/pull/13736)** (closed) — WhatsApp Web: persist inbound document attachments to workspace and inject `[Document:]`/`[FILE:]` markers; resolves [Issue #13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738).
- **[PR #13728-related fix](https://github.com/zeroclaw-labs/zeroclaw/issues/13728)** (issue closed) — Bedrock provider no longer repeats user text when an `[IMAGE:` marker is unclosed.
- **[PR #13704](https://github.com/zeroclaw-labs/zeroclaw/pull/13704)** (closed) — `http_request` tool now prints actual response header **values** instead of repeating header names — a real correctness bug affecting agent visibility into HTTP responses.
- **[PR #13274](https://github.com/zeroclaw-labs/zeroclaw/pull/13274)** (closed) — Memory: external rerank now filters candidates below `memory.external_rerank.min_score`, improving recall quality.
- **[PR #13386](https://github.com/zeroclaw-labs/zeroclaw/pull/13386)** (closed) — Gateway: safe handoff of a running loopback port (XL, risk:high, 13 days to merge).
- **[PR #13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356)** (closed) — Daemon: apply bounded numeric file edits without reload (hot-reload of pacing/scheduler limits).
- **[PR #13347](https://github.com/zeroclaw-labs/zeroclaw/pull/13347)** (closed) — Agent: refresh prompt cap and tool iteration limits between turns.
- **[PR #13703](https://github.com/zeroclaw-labs/zeroclaw/pull/13703)** (closed) — iMessage: skip tapback rows when polling `chat.db`.
- **[PR #13716](https://github.com/zeroclaw-labs/zeroclaw/pull/13716)** (closed) — `web_fetch`/`text_browser`: `max_response_size` correctly counted in bytes, not chars.
- **[PR #13715](https://github.com/zeroclaw-labs/zeroclaw/pull/13715)** (closed) — `tool_search`: keyword ranking improved in deferred MCP search.
- **[PR #13748](https://github.com/zeroclaw-labs/zeroclaw/pull/13748)** (closed) — macOS test build fixed (libc `TIOCSCTTY` type mismatch since #12890).
- **[PR #13741](https://github.com/zeroclaw-labs/zeroclaw/pull/13741)** (closed) — Web dashboard: single refresh button in chat usage panel.
- **Issue [#9198](https://github.com/zeroclaw-labs/zeroclaw/issues/9198)** (closed) — Discord stuck typing indicator after dashboard daemon reload.
- **Issue [#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632)** (closed, needs-repro) — Bot ignoring DMs with reply pacing enabled.

**Trend:** Today's closures concentrate on *correctness and polish* across channels (WhatsApp, iMessage, Discord, Matrix) and tools (web, HTTP, MCP search) — consistent with pre-1.0 stabilization toward the roadmap tracker.

---

## 4. Community Hot Topics

Ranked by comment activity:

1. **[Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — RFC: Scoped use of operator-managed outbound credentials (31 comments, open since Nov 14). *Need:* Operators want to authorize agents to act against services **without exposing credentials** to the model/chat/skills. This is the security-model centerpiece of the cycle and the most-discussed item by far.

2. **[Issue #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — Roadmap to v1.0.0 tracker (9 comments, 1 👍). *Need:* Community coordination on release order and dates; a focal point for contributors planning work.

3. **[Issue #10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)** — Memory: preserve preference provenance when consolidation merges into typed rows (7 comments, risk:high, open since Sep 10). *Need:* Memory consolidation correctness — typed `Preference` rows currently bypass classification of incoming updates, a subtle data-integrity issue.

4. **PR [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881)** (open, XL, stacked) and **PR [#12478](https://github.com/zeroclaw-labs/zeroclaw/pull/12478)** (open, XL, needs-maintainer-review) — Goal Mode slice 4/17 and Anthropic fallback attempt accounting. *Need:* Accurate provider-attempt/usage accounting for long-running goal execution; these interlock and represent substantial pending infrastructure.

5. **PR [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)** (open, XL) — Session execution scopes and approval reply capture across RPC/WebSocket/channels. *Need:* Unified approval flow — a large, cross-cutting feature touching nearly every subsystem.

6. **[PR #10687](https://github.com/zeroclaw-labs/zeroclaw/pull/10687)** (open since Sep 7, `needs-author-action`) — Custom OpenAI-compatible endpoints default to native tool calling. *Need:* Consistent tool-calling behavior for user-supplied endpoints; stalled awaiting author action for ~3.5 months.

---

## 5. Bugs & Stability

Ranked by severity:

**S1 — Workflow blocked:**
- **[Issue #13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722)** (updated 12-27, open) — Web dashboard: deleting a middle SOP step then adding one creates duplicate step numbers, edits the wrong row, and blocks saving. **No fix PR visible** — needs prompt attention.

**S2 — Degraded behavior:**
- **[Issue #13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)** (new 12-27) — Skills silently dropped when the 64k `max_system_prompt_chars` budget is exceeded, which happens **whenever all tools are enabled** by default. High-impact default-config bug. No fix PR yet.
- **[Issue #13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779)** (new 12-27) — llama.cpp/vLLM/LM Studio/custom providers still cut local models off at 120s when `timeout_secs` unset (Ollama was fixed to 600s in #13545; the fix wasn't generalized). No fix PR yet.
- **[Issue #13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)** — Channel turns re-prefill the entire conversation on every message (unpersisted `[turn-context]` preamble breaks prefix-cache replay on all channel sessions). Cost/latency regression affecting Mattermost, Telegram, etc.
- **Issue [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940)** (open since Aug 12, priority:p1) — Turn-context instructs agents to use a cron delivery channel that cannot resolve; default delivery repeats the mistake. Long-standing, still unfixed.
- **Issue [#12361](https://github.com/zeroclaw-labs/zeroclaw/issues/12361)** — Multi-turn fails with providers requiring `reasoning_content` (Reflection AI/Beam); `ChatMessage` struct lacks the field.
- **[Issue #13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791)** (new 12-27) — Matrix replies strip legitimate leading Markdown blockquotes. **Fix PR exists:** [PR #13792](https://github.com/zeroclaw-labs/zeroclaw/pull/13792) (open).

**S3 — Minor:**
- **[Issue #11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917)** — Web chat receives no cron results/pushed messages until first reply. **Fix PR exists:** [PR #13795](https://github.com/zeroclaw-labs/zeroclaw/pull/13795) (open, forwards events before first client frame).
- **Issue [#12421](https://github.com/zeroclaw-labs/zeroclaw/issues/12421)** — Cron jobs run outside session-key scope → no prompt-cache affinity (perf).

**Resolved today:** #9198 (Discord typing indicator), #13632 (DM ignored with pacing, needs-repro), #13728 (Bedrock marker repeat), plus PRs #13704 (http_request headers), #13716 (byte limits), #13715 (tool_search ranking), #13703 (iMessage tapbacks).

---

## 6. Feature Requests & Roadmap Signals

- **MySQL 8 official support** — [Issue #13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761): promote the MariaDB-protocol backend to first-class MySQL 8.4 LTS support. Paired with:
- **pgvector/hybrid recall for PostgreSQL memory** — [Issue #13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585): the `embedding` column exists but recall is FTS-only. *Signal:* memory backends are maturing; likely v0.9.x→v1.0 candidates alongside the closed rerank-min-score PR #13274.
- **Live model switching / live settings on V4** — [Issue #13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258): switch an agent's model between turns without daemon restart; prerequisite PR #13336 merged, and #13347/#13356 (also closed today) are the infrastructure pieces. **Strongly suggests this ships in v0.9.2/v1.0.**
- **Unbound cron_result dashboard notifications** — [Issue #13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794) (new 12-27).
- **Docs: model-specific output budgets for GreenPT endpoint** — [Issue #13788](https://github.com/zeroclaw-labs/zeroclaw/issues/13788) (docs-only; community contributor, no patch — low cost to accept).
- Large open feature PRs signaling direction: Goal Mode v1 slices ([#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881)), unified session scopes/approvals ([#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)), native tool calling by default for custom endpoints ([#10687](https://github.com/zeroclaw-labs/zeroclaw/pull/10687)).

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Default configuration surprises:** #13786 (skills dropped under default prompt budget when all tools enabled) and #13779 (non-Ollama local providers still 120s timeout) both surface as "defaults that break real setups" — the Ollama fix not generalizing suggests inconsistency complaints will continue.
- **Dashboard UX blocking workflows:** #13722 (SOP editor) is an S1 workflow blocker; #13794 (cron results spammed into every open chat instead of a notification) suggests the dashboard's event routing is noisy.
- **Provider quirks:** #12361 (providers requiring `reasoning_content`), #13728 (Bedrock marker parsing), and the Anthropic fallback accounting PR #12478 all reflect pressure from diverse provider ecosystems.
- **Long-lived bugs erode trust:** #9940 (p1, open since August), #10755 (memory provenance, since September), #9198 (Discord typing, since July, just closed).

**Use cases expressed:** operator-scoped credential delegation for agent tasks (#12422); local model hosting via llama.cpp/vLLM/LM Studio (#13779); PostgreSQL/MySQL memory backends (#13585, #13761); live model switching in multi-agent deployments (#13258); WhatsApp document workflows (#13738/#13736).

**Positive signal:** quick turnaround on community-reported issues — several bugs filed 12-25/26 (WhatsApp docs, iMessage tapbacks, web_fetch bytes, Matrix quotes) had fixes merged or PRed within 1–3 days.

---

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Why watched |
|---|---|---|
| [Issue #9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) (p1 cron delivery) | Aug 12 (~4.5 mo) | Priority:p1, accepted, no fix in sight |
| [Issue #10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) (memory provenance) | Sep 10 | risk:high, accepted, 7 comments, stalled |
| [PR #10687](https://github.com/zeroclaw-labs/zeroclaw/pull/10687) (custom endpoint tool calling) | Sep 7 | `needs-author-action` for 3+ months; XL |
| [PR #12220](https://github.com/zeroclaw-labs/zeroclaw/pull/12220) (reap shell process groups) | Nov 4 | `needs-author-action`, risk:high, shell safety |
| [PR #12478](https://github.com/zeroclaw-labs/zeroclaw/pull/12478) (Anthropic fallback accounting) | Nov 15 | `needs-maintainer-review`, blocks stacked Goal Mode slice #11881 |
| [Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) (credential RFC) | Nov 14 | `needs-maintainer-review`, 31 comments — security model decision pending |
| [Issue #12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | Nov 17 | `status:blocked` — contributor explicitly requests maintainer assignee action |
| [Issue #12361](https://github.com/zeroclaw-labs/zeroclaw/issues/12361) (reasoning_content) | Nov 10 | Provider-compat gap, no PR linked |
| [PR #13358](https://github.com/zeroclaw-labs/zeroclaw/pull/13358) (bubblewrap sandbox) | Dec 14 | risk:high, security:sandbox, unreviewed |

**Bottom line:** The project's throughput is commendable, but the highest-value pending items are *review-bound, not code-bound* — Goal Mode infrastructure (#12478/#11881), the credential-scoping RFC (#12422), and shell/sandbox hardening (#12220/#13358) all require maintainer decisions or author follow-up. Prioritizing these unlocks the v1.0.0 roadmap tracker (#12712) and the S2 default-config bugs (#13786, #13779) are the most urgent fresh fixes.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*