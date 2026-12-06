# OpenClaw Ecosystem Digest 2026-12-06

> Issues: 443 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-06 02:14 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-06

## 1. Today's Overview

OpenClaw shows **very high activity** with 443 issues and 500 PRs updated in the last 24 hours, plus 3 new releases (one stable, one LTS-equivalent, one beta). The issue mix is healthy but stressed: 257 open/active issues vs. 186 closed, and 211 open PRs vs. 289 merged/closed — a strong merge throughput. However, several **P0/P1 release blockers** persist, including a Control-UI update failure on npm installs (#211931), Google AI Ultra OAuth rejection (#210913), and recurring Gateway memory/crash-loop regressions on ARM64 (#192547, #181432, #169797). The project is clearly in an intense stabilization phase around the new prepared-release update path and multi-surface (WebChat/Telegram/macOS) session delivery.

---

## 2. Releases

Three releases landed:

### v2026.12.3 (stable)
- **Plugin install safety:** A plugin from an interrupted install cannot load until its capabilities are approved (#211376, thanks @obviyus).
- **Messaging access rules:** WhatsApp and Matrix now deny messages when an allowlist has no usable entries, and linked senders are handled more strictly. This is a **security-hardening change** — operators with misconfigured allowlists should expect previously-silent behavior to now be explicitly denied. No migration script is mentioned; review allowlist configs.

### v2026.10.35 (`extended-stable`, LTS-equivalent)
- Gateway-only release: OpenClaw from late October 2026 **plus critical security updates**, reliability/performance fixes, and new model support. This is the recommended channel for conservative deployments.

### v2026.12.6-beta.1
- **Session sharing with role limits:** Invite users to read, suggest, or send within an individual session; manage access via Control UI or iPhone (#204899, #204920, #210195, #210552, #210571).
- **Redesigned iPhone experience** (details truncated in source data).

**Breaking-change risk:** The messaging allowlist behavior change in v2026.12.3 is the most likely to surprise operators; treat it as a soft breaking change.

---

## 3. Project Progress

289 PRs were merged/closed in the last 24h. Notable advances visible in the current PR queue (many just opened/updated today by `roboclaw-bot` and `steipete`, indicating an active automated triage + fix pipeline):

- **Compaction overhaul (large):** PR #213437 (`fix(compaction): keep goals, decisions and your messages across compactions`) targets long-session memory loss — a P1 with broad cross-extension impact.
- **Cloud/snapshot worker startup:** PRs #213671 and #213662 reduce cloud-session startup latency and queue the first prompt while a device starts.
- **Security hardening:** #213651 (keep endpoint details out of remote MCP warnings), #213656 (debug capture redaction consistency), #213670 (patch IMAP `mailauth`/Joi/Undici CVEs), #213643 (remove forgotten session quotes from dreaming reports).
- **Codex tool-policy correctness:** #213658 (project plugin-bundle MCP servers through native tool policy).
- **Feishu identity linking:** #213212 recognizes linked Feishu senders as their Gateway profile (closes #213211).

Closed PRs today include #213544 (plugin context chip), #213604 (Find matches during streaming), and #213643 (dreaming report redaction).

---

## 4. Community Hot Topics

Ranked by comment volume:

1. **#204775 — Prepared-release update design** (111 comments, OPEN, P2) — [link](https://github.com/openclaw/openclaw/issues/204775). The single hottest thread. Tracks state/ownership/plan of the new update path. Signals the updater rework is the project's central coordination risk.
2. **#192547 — Reduce Gateway startup memory on constrained ARM64** (31 comments) — [link](https://github.com/openclaw/openclaw/issues/192547). Crash-loop severity; 1 GiB cgroup OOM before first model response.
3. **#203442 — Update activation Doctor fails: "Plugin deepseek Doctor source must be prepared"** (26 comments, P1) — [link](https://github.com/openclaw/openclaw/issues/203442). Blocks 2026.11.4 → 2026.11.10-beta.1 upgrades.
4. **#196199 — Native Codex helper completions fail to resume parent** (24 comments, P1) — [link](https://github.com/openclaw/openclaw/issues/196199). Regression since 2026.10.10; locks users out of their assistant.
5. **#205007 — Security/account-takeover report** (22 comments) — [link](https://github.com/openclaw/openclaw/issues/205007). Low-quality/confused report referencing Go stdlib license text; flagged `needs-security-review` but likely noise. Maintainers should triage and close to avoid alarm.
6. **#50093 — WhatsApp: backfill missed messages after reconnection** (22 comments, since March 2026, P1) — [link](https://github.com/openclaw/openclaw/issues/50093). Long-standing message-loss gap.

**Underlying need:** The community's dominant concerns are (a) **update reliability** (candidate Doctor failures, no-target errors), (b) **memory/ARM efficiency**, and (c) **guaranteed message delivery** across channel reconnects and subagent completion.

---

## 5. Bugs & Stability

Ranked by severity (P0/P1 first). "Fix PR?" reflects whether a linked/queueable fix is visible in the data.

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **P0** | [#211931](https://github.com/openclaw/openclaw/issues/211931) | Control-UI-initiated update fails with `no-target` on npm installs; CLI works. Release blocker. | No new fix PR |
| **P0** | [#210913](https://github.com/openclaw/openclaw/issues/210913) | Google AI Ultra OAuth blocked (403 access_denied, app unverified/Testing mode). Auth-provider release blocker. | No new fix PR |
| **P1** | [#205566](https://github.com/openclaw/openclaw/issues/205566) | Control UI replies never complete — 360s watchdog aborts pre-flight auto-compaction/memory flush on long sessions. Regression. | No new fix PR |
| **P1** | [#208686](https://github.com/openclaw/openclaw/issues/208686) | Session permanently fails with `AsyncWorkScopeClosedError` after scheduler job drains work scope. Message loss. | No new fix PR |
| **P1** | [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix reload/stop during startup leaves E2EE crypto stores refused (unsafe final state). Data loss. | No new fix PR |
| **P1** | [#196199](https://github.com/openclaw/openclaw/issues/196199) | Codex helper completions fail to resume parent; locks users out. | No new fix PR |
| **P1** | [#181432](https://github.com/openclaw/openclaw/issues/181432) | ~1.9 GB baseline RSS + SQLite transaction timeouts on ARM64 (2026.10.5). Crash-loop. | No new fix PR |
| **P1** | [#169797](https://github.com/openclaw/openclaw/issues/169797) | Gateway uses ~2.5× memory of 2026.9.4 on single-CPU hosts; 3–5× slower start. | No new fix PR |
| **P1** | [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript before applying limits (19–25s ops). | Source repro |
| **P1** | [#157173](https://github.com/openclaw/openclaw/issues/157173) | `sessions.reset` leaves conversation permanently undeliverable; restart doesn't clear. | No new fix PR |
| **P1** | [#156705](https://github.com/openclaw/openclaw/issues/156705) | Cron `agentTurn` jobs fail "user profile not found" when `gateway.roles` configured. | Linked PR open |
| **P2** | [#203442](https://github.com/openclaw/openclaw/issues/203442) | Update activation Doctor failure (deepseek plugin source). | No new fix PR |
| **P2** | [#205456](https://github.com/openclaw/openclaw/issues/205456) | How to re-trust MEMORY.md/USER.md after provenance marked untrusted. | Needs security review |
| **P2** | [#213148](https://github.com/openclaw/openclaw/issues/213148) | Tool surface pin refuses tools after stale/partial checkpoint. | No new fix PR |

**Recently closed bugs:** #213530 (Codex tool-output image duplication), #149239 (session placement settlement abort), #210696 (update skips with unmanaged-package-install), #101188 (Google Vertex → Enterprise AI naming), #147997 (plugin-deferred embedded run GatewayDrainingError), #164425 (plugin force-retire 5s drain budget).

**Observation:** The **memory regression cluster (#181432, #169797, #192547)** and the **update-path cluster (#203442, #205202, #211931, #210696)** are the two largest stability themes. Only #156705 has a linked fix PR, so most P1s remain unfixed — a maintainer-bandwidth concern.

---

## 6. Feature Requests & Roadmap Signals

Active user-requested features:

- **#50093** WhatsApp missed-message backfill after reconnect (P1, since March).
- **#151178** Active Memory escalation provider plugin (opt-in deep-recall delegation).
- **#179685** IMAP durable processing handoff + per-message outcomes.
- **#56349** Unbypassable outbound pre-send policy enforcement (security).
- **#167341** Operator override of user-facing failure copy.
- **#204020** macOS deep link to open/focus a session (`openclaw://session`).
- **#187037** Session-only control to restore automatic account selection.
- **#183966** Workboard "Add to Workboard" restore + session chip opens linked card.
- **#191203** Contextual reaction feedback for agents (RFC).
- **#200344** One-way A2A dispatch suppressing failure receipts (refile of #44309).
- **#209231** Cross-PR documentation drift detection.
- **#130247** Cron jobs need `--until`/`--max-runs` end conditions.

**Prediction for next releases:** The v2026.12.6-beta.1 line already ships session sharing and the redesigned iPhone UI, so expect **session-level access control and mobile UX** to lead the next stable. The **compaction overhaul (#213437)** and **cloud-snapshot startup** work (#213671, #213662) are large in-flight items likely to land within the next 1–2 minor cycles. Security items (#56349 outbound policy, #213670 dependency patches) align with the release notes' security emphasis.

---

## 7. User Feedback Summary

**Pain points (verbatim themes):**
- **Update anxiety:** Users repeatedly hit update blockers (#203442, #205202, #211931, #210696) — the new prepared-release path is not yet trusted. One user notes ~19-minute Gateway downtime per update (#181662).
- **Memory cost on small hosts:** Multiple independent reports (#181432, #169797, #192547) of Gateway OOMing under 1 GiB and consuming 1.9–2.5 GB baseline. This is the most reproducible dissatisfaction signal.
- **Message loss is the top functional complaint:** WhatsApp reconnect gaps (#50093), subagent completion loss (#155119), `sessions.reset` black-holing (#157173), Matrix E2EE unsafe state (#196512), and `AsyncWorkScopeClosedError` (#208686).
- **Tooling correctness:** Tool surface pins refusing allowed tools (#213148), model fallback notices leaking to users (#92473), empty-final group messages posting error text (#192688).
- **Positive signals:** Appreciation for the session-sharing feature (#204899 etc.) and the LTS `extended-stable` channel, which users explicitly value for stability.

**Satisfaction:** Mixed. The feature velocity is high and valued, but trust in updates and memory efficiency is eroded. The volume of P1s without fix PRs suggests users are reporting faster than fixes land.

---

## 8. Backlog Watch

Long-unanswered or stale important items needing maintainer attention:

- **#50093** (open since 2026-03-19) — WhatsApp missed-message backfill. Oldest P1 in the hot list; needs product decision.
- **#56349** (since 2026-03-28) — Unbypassable outbound policy. Security-relevant, `needs-product-decision` + `needs-security-review`.
- **#92473** (since 2026-06-12, marked stale) — Model fallback notice leaks to user channels. 14 comments, no fix PR.
- **#130247** (since 2026-08-26, stale) — Cron `--until`/`--max-runs`. Bulk-filed, repeatedly re-confirmed.
- **#130257** (since 2026-08-26) — Tasks ledger records no tokens/cost for delegated ACP runs (child spend unattributable, $14.14 vs $0.04). `fix-shape-clear` — a good candidate to queue.
- **#155119** (since 2026-09-21) — Subagent completion final answer lost + duplicate settle events. P2 but message-loss.
- **#75225** (PR since 2026-04-30) — `agents_list` descriptions. Waiting on maintainer; `merge-risk: compatibility`.
- **#127770** (PR since 2026-08-22) — OpenAI native PDF opt-in. Waiting on maintainer.
- **#177555** (PR since 2026-10-19) — Slack untagged bot loop fix. `needs proof`.

**Recommendation:** Prioritize triage of the **memory regression cluster** and the **update-path P0s**, and close or clearly label the confused security report #205007 to reduce community noise. The `extended-stable` LTS channel should be highlighted in release communications as the recommended path for users blocked by update issues.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant & Agent Open-Source Ecosystem
**Date: 2026-12-06** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is bifurcating into two clear tiers: **high-velocity flagship runtimes** (OpenClaw, ZeroClaw, Hermes Agent) that are absorbing massive contributor volume and shipping stabilization work, and **low-momentum or narrow-scope projects** (IronClaw, QwenPaw) that are either dormant or consolidating around specific niches. Across the ecosystem, the dominant engineering themes have shifted decisively from *feature novelty* to **trust, safety, and operational reliability** — update paths, memory efficiency, sandboxing, RBAC, and message-delivery guarantees now dominate community discussion. The sector is clearly transitioning from "demo-grade tinkering" toward **production and multi-tenant deployment**, with security architecture (approval enforcement, air-gap modes, granular filesystem policy) emerging as the most active RFC battleground. Meanwhile, desktop UX churn (Hermes Portal shell) and provider/config fragmentation (ZeroClaw, QwenPaw, OpenClaw) are recurring friction points that suggest the ecosystem's abstraction layers are maturing faster than its edge-case handling.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score* | Notes |
|---|---|---|---|---|---|
| **OpenClaw** | 443 updated (257 open / 186 closed) | 500 updated (211 open / 289 merged) | **3 releases** (v2026.12.3 stable, v2026.10.35 LTS, v2026.12.6-beta.1) | **8.5 / 10** | Highest throughput; P0 release blockers (Control-UI update, Google OAuth) but strong merge velocity |
| **ZeroClaw** | 50 updated (46 open) | 50 updated (34 open / 16 merged) | None (v0.9.0 in flight) | **7.5 / 10** | S0 security fix landed; heavy open-ratio, growing review backlog |
| **Hermes Agent** | 50 updated (45 open / 5 closed) | 50 updated (44 open / 6 merged) | None (v0.23.6 canary **RED**, 111 failing CI) | **6.0 / 10** | High velocity but red canary + desktop regression cluster; review backlog acute |
| **QwenPaw** | 3 updated (3 open) | 13 updated (12 open / 1 merged) | None (v2.3.0.post1 latest; v2.3.1-beta.2 in flight) | **5.5 / 10** | Stable but merge-throughput-constrained; critical provider bug (#9077) unfixed |
| **IronClaw** | 0 | 1 closed (6-month-old XL PR) | None | **3.0 / 10** | Dormant; zero open issues/PRs; near-zero community engagement |

*\*Health Score is a composite heuristic weighing merge velocity, open/closed ratio, release cadence, blocker severity, and community engagement. Not an official project metric.*

**Key observations:**
- **OpenClaw operates at ~10× the throughput** of any peer, but its absolute P0/P1 count is also the largest — scale amplifies both velocity and risk.
- **ZeroClaw and Hermes are near-identical in volume** (50/50) but diverge sharply in health: ZeroClaw shipped an S0 security fix; Hermes has a red canary and desktop regression cluster.
- **QwenPaw is the only project with a clear maintainer-review bottleneck** (12 open PRs, 1 merge).
- **IronClaw is effectively inactive** and should be treated as a separate category in any roadmap planning.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Release cadence leadership:** OpenClaw is the only project shipping releases (3 in 24h, including a formal LTS-equivalent `extended-stable` channel). No peer offers a comparable stability channel — a decisive advantage for enterprise/operator adoption.
- **Ecosystem scale:** 443 issues and 500 PRs touched daily dwarfs all peers combined (~103 issues, ~114 PRs). This is a category-defining project, not a peer.
- **Feature breadth:** Session sharing with role limits, redesigned iPhone experience, cloud-snapshot startup, compaction overhaul — the roadmap spans messaging, mobile, cloud, and memory simultaneously.
- **Automated triage pipeline:** `roboclaw-bot` + `steipete` activity indicates a semi-automated triage/fix pipeline — a structural advantage peers lack.

**Technical approach differences:**
- **Multi-surface session delivery** (WebChat / Telegram / macOS / Matrix / WhatsApp) is OpenClaw's signature — peers are narrower (Hermes = Desktop + bot channels; QwenPaw = Console + channels; ZeroClaw = Gateway + webhook).
- **Plugin-centric architecture** with capability approval gates (see v2026.12.3 plugin-install safety) — a more formalized extension model than Hermes' skills or QwenPaw's provider plugins.
- **Prepared-release update path** (the #204775 mega-thread, 111 comments) — OpenClaw is the only project attempting a first-class updater redesign; this is both its biggest risk and a differentiator.

**Community size comparison:**
- OpenClaw's comment volumes (111, 31, 26, 24, 22) are 3–4× the peak threads of ZeroClaw (29, 19, 12) and an order of magnitude above Hermes (9, 8, 6) and QwenPaw (1, 1, 1).
- **However:** OpenClaw's scale also produces the ecosystem's largest unfixed-P1 backlog (10+ P1s with no fix PR). Community size is a double-edged sword — high report volume without proportional maintainer bandwidth.

**Net position:** OpenClaw is the **de facto reference implementation** of the ecosystem. Its risks (update reliability, ARM memory regression) are ecosystem-level concerns because they define user expectations for the entire category.

---

## 4. Shared Technical Focus Areas

The following requirements emerge across **multiple independent projects**, indicating ecosystem-level (not project-specific) gaps:

| Focus Area | Projects Affected | Specific Needs |
|---|---|---|
| **Update / upgrade reliability** | OpenClaw (#203442, #205202, #211931, #210696), Hermes (red canary #163973), ZeroClaw (installer false-success #12847) | Trusted update paths; loud failure on install; canary health gating |
| **Memory / resource efficiency** | OpenClaw (#181432, #169797, #192547), Hermes (#158941 AMD APU), QwenPaw (compression #9080) | ARM64 OOM fixes; accurate hardware probing; asset compression |
| **Message-delivery guarantees** | OpenClaw (#50093 WhatsApp backfill, #208686, #157173), ZeroClaw (#12841 webhook history), Hermes (#126895 TTS ordering) | Reconnect backfill; no silent message loss; durable session history |
| **Provider / config fragmentation** | ZeroClaw (#5937, #8396, #8310), QwenPaw (#9077, #8061), OpenClaw (#213658 Codex policy), Hermes (#161202 dead-ended providers) | Unified provider construction; null-safe usage validation; declared cache capabilities |
| **Security / sandboxing** | ZeroClaw (#6996 sandbox RFC, #5982 RBAC, #6293 air-gap, #10968 approvals), OpenClaw (#56349 outbound policy, #205456 memory trust), QwenPaw (#9076 browser launch) | Granular filesystem policy; per-sender RBAC; unattended-turn approval enforcement; env-robust launch detection |
| **Scheduling correctness** | Hermes (#164744 N+1 cron, #145530 duplicate runs), ZeroClaw (#6105 cron context, #5607 precondition gates), OpenClaw (#130247 cron `--until`) | Accurate interval anchoring; duplicate-run prevention; end conditions |
| **Desktop UX / session state** | Hermes (#148318 tab model, #152798 pin sync, #164816 clarify inbox), QwenPaw (#9082 welcome settings) | Predictable multi-client state; intuitive tab semantics |
| **Observability / cost attribution** | OpenClaw (#130257 token ledger), ZeroClaw (observability crate #13096) | Child-spend attribution; crate-level observability |

**Synthesis:** The convergence on **update reliability + memory efficiency + delivery guarantees** across four independent projects strongly suggests these are *unsolved industry problems*, not project bugs. Developers building on any of these runtimes should treat them as first-class architectural concerns.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | Hermes Agent | QwenPaw | IronClaw |
|---|---|---|---|---|---|
| **Primary feature focus** | Multi-surface sessions, plugin ecosystem, update path | Security architecture, plugin lifecycle, ZeroRelay transport | Desktop client (Portal shell), local inference | Console perf, provider breadth, browser automation | Reborn automation API |
| **Target users** | Broad operators + enterprise (LTS channel) | Security-conscious multi-tenant deployments | Desktop power users, local-model hobbyists | Self-hosters, custom-gateway integrators | Integrators (API-first) |
| **Architecture** | Gateway + multi-channel + plugin approval gates | Gateway + webhook + crate-split runtime | Desktop + bot channels + TUI | Console + provider plugins | Webchat v2 HTTP API |
| **Release discipline** | High (stable + LTS + beta tracks) | Milestone-driven (v0.9.0) | Canary-gated (currently red) | Patch/beta (v2.3.x) | Dormant |
| **Security posture** | Policy + provenance + dependency patches | Most advanced (RBAC, sandbox RFC, air-gap, approvals) | Moderate (event-loop blocking bugs) | Environmental robustness focus | Minimal signal |
| **Mobility / UX** | iPhone redesign, session sharing | Voice (OIDC browser) | Desktop-heavy | Welcome settings | None |
| **Community style** | High-volume bug reporting | RFC-driven, sophisticated | Comment-driven bug reporting | Constructive, self-serving fixes | Silent |

**Key differentiators:**
- **ZeroClaw is the ecosystem's security leader** — its RFC depth (sandbox policy, RBAC, air-gap, capability catalog) exceeds all peers. If the category's future is multi-tenant production, ZeroClaw is best-positioned architecturally.
- **OpenClaw is the ecosystem's breadth leader** — the only project with simultaneous mobile, cloud, messaging, and memory workstreams.
- **Hermes is the desktop-experience specialist** — but its Portal redesign created a regression cluster that peers avoided by not attempting a comparable UX overhaul.
- **QwenPaw is the "environmental robustness" project** — its bugs are all about non-standard deployments (KDE, custom gateways, no-CDN self-hosting), signaling a power-user audience.
- **IronClaw is an API-first outlier** — its Reborn automation endpoint reflects a "programmatic, non-conversational" philosophy distinct from the assistant-centric peers.

---

## 6. Community Momentum & Maturity

**Activity Tiers:**

| Tier | Projects | Characteristics |
|---|---|---|
| **Tier 1 — Flagship (hyperactive)** | **OpenClaw** | 400+ daily issue/PR updates; multi-track releases; semi-automated triage; largest unfixed-P1 backlog |
| **Tier 2 — Rapidly iterating (high-velocity, strained)** | **ZeroClaw, Hermes Agent** | ~50 issues/PRs daily; near-1:1 issue-to-PR ratio; growing review backlogs; both in stabilization/hardening phases |
| **Tier 3 — Consolidating (constrained)** | **QwenPaw** | Moderate PR flow but merge-throughput-constrained; small recurring contributor set (one author = 7/13 PRs); stable but bottlenecked |
| **Tier 4 — Dormant** | **IronClaw** | Zero open issues/PRs; single 6-month-old PR closed; near-zero engagement; contributor-attrition risk |

**Maturity assessment:**
- **ZeroClaw shows the most mature governance signals:** sponsored RFCs (FND-003 Rev. 15), ratified trackers, milestone-driven releases, and willingness to close S0 security holes. It behaves like a project moving toward production-grade.
- **OpenClaw shows the most mature *infrastructure*** (LTS channel, automated triage) but the least mature *stability posture* (10+ unfixed P1s, recurring memory regressions).
- **Hermes is in an acute regression phase** — the Portal shell redesign (merged Dec 2) is generating consolidated fallout (#163051 tracker), a classic post-refactor trough.
- **QwenPaw is contributor-rich but reviewer-poor** — a bottleneck pattern that, if unaddressed, precedes contributor attrition.
- **IronClaw's silence is the ecosystem's clearest attrition warning sign.**

**Momentum verdict:** OpenClaw and ZeroClaw are **iterating fast with governance**; Hermes is **iterating fast without governance** (regression churn); QwenPaw is **stable but bottlenecked**; IronClaw is **stalled**.

---

## 7. Trend Signals

**Extracted from community feedback across all five projects — high value for AI agent developers:**

1. **Update/upgrade reliability is the #1 trust killer.** Four of five projects report update-path blockers. Users explicitly cite ~19-minute Gateway downtime per update (OpenClaw #181662). **Implication:** Treat the updater as a product surface, not an afterthought. LTS channels (OpenClaw's `extended-stable`) are the emerging mitigation pattern.

2. **Memory efficiency on constrained hardware is a universal regression vector.** Independent reports across OpenClaw (ARM64 OOM under 1 GiB), Hermes (AMD APU 1.87× overstatement), and QwenPaw (uncompressed assets) show that **hardware-probing and resource-budgeting abstractions are systematically under-defensive.** **Implication:** Test on integrated GPUs, ARM64, and single-CPU hosts as first-class targets.

3. **Security is moving from "policy" to "enforcement."** ZeroClaw's S0 fix (#10968) closed a hole where unattended turns *silently bypassed* approvals. OpenClaw's allowlist hardening (v2026.12.3) made previously-silent denials explicit. **Implication:** The ecosystem is discovering that *inert* security controls are worse than absent ones — audit for "configured but not enforced" gaps.

4. **Message delivery guarantees are a trust frontier.** WhatsApp backfill (#50093, 9 months old), subagent completion loss, `sessions.reset` black-holing, and TTS ordering bugs all point to the same need: **at-least-once delivery semantics for agent outputs.** **Implication:** Delivery should be idempotent and recoverable; long-lived channels need reconnect reconciliation.

5. **Provider/config fragmentation is the ecosystem's "config sprawl" problem.** ZeroClaw (#5937, #8310), QwenPaw (#9077, #8061), OpenClaw (#213658), and Hermes (#161202) all report inconsistent provider construction or dead config surface. **Implication:** Standardize provider abstraction early; validate usage fields (null `input_tokens` broke QwenPaw's entire `deepseek-web` path).

6. **Multi-tenancy is arriving before multi-tenancy is ready.** ZeroClaw's RBAC (#5982) and shared-access flags (#6729) reveal production/team deployments where per-agent isolation is hardcoded. **Implication:** Per-sender identity, RBAC, and workspace isolation will be table stakes for the next adoption wave.

7. **Desktop UX churn is a cautionary tale.** Hermes' Portal shell redesign created a regression cluster; peers avoided this by not attempting comparables. **Implication:** Desktop overhaul projects should budget for a *consolidated regression tracker* and E2E spec migration from day one.

8. **Cron/scheduling correctness is a silent trust erosion.** N+1 interval drift, duplicate runs, missing context, and absent end conditions across Hermes, ZeroClaw, and OpenClaw. **Implication:** Schedulers need deterministic anchoring, deduplication, and run-condition primitives.

9. **The backlog tells the real story.** The most valuable unfixed items are *platform-class* failures (DingTalk event-loop storms, Google Chat placeholder leaks, proxy support) that silently degrade entire environment categories. **Implication:** Prioritize platform-class fixes over per-feature polish; they have outsized reliability-perception impact.

10. **Governance maturity is becoming a differentiator.** ZeroClaw's RFC/sponsorship model, OpenClaw's LTS channel, and QwenPaw's bottleneck contrast sharply with IronClaw's dormancy. **Implication:** For developers choosing a runtime, *governance signals* (release discipline, security responsiveness, contributor onboarding) are now as important as feature checklists.

---

**Bottom line for technical decision-makers:** OpenClaw is the reference implementation and safest breadth bet — provided you use the `extended-stable` LTS channel and validate the update path. ZeroClaw is the best-positioned for security-critical and multi-tenant deployments. Hermes is high-velocity but currently in a regression trough — defer desktop adoption until the Portal fallout clears. QwenPaw is a solid niche choice for custom-gateway self-hosters, contingent on critical provider fixes. IronClaw should be treated as inactive until contributor activity resumes. Across all projects, **budget for update reliability, memory-constrained hosts, delivery guarantees, and security enforcement** as architectural — not incidental — requirements.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-06** | Source: `github.com/nousresearch/hermes-agent`

---

## 1. Today's Overview

Hermes Agent remains in a high-velocity, bug-heavy development phase with **50 issues** and **50 PRs** touched in the last 24 hours, but no new releases. Activity skews strongly toward stability work rather than feature delivery: only **5 issues closed** against **45 still active**, and just **6 PRs merged/closed** versus **44 open**, indicating a growing review and triage backlog. The **v0.23.6 canary is red** (111 failing CI jobs, Issue #163973), and a **Desktop "Portal shell" redesign merged Dec 2** (#152168) is generating a cluster of regressions tracked in #163051. Recurring themes: local-model context budgeting (#158941, #155853), cron scheduling correctness (#164744, #164749), and Desktop/session UX issues (#148318, #152798). Overall health is **active but strained** — strong contributor engagement, acute regression pressure on the desktop client.

---

## 2. Releases

**None.** No new versions published in the last 24h. Note: `v0.23.6` exists as a **red canary** (`canary.20261205T064525Z-v0.23.6`) and should be treated as unstable pending Issue #163973.

---

## 3. Project Progress

Only **6 PRs merged/closed** in the window; representatively:

- **[#164081](https://github.com/NousResearch/hermes-agent/pull/164081) [CLOSED]** — `fix(ts)`: typechecks all 224 TUI test files and wires website typecheck into CI; resolves 307 pre-existing type errors with no `@ts-ignore`/`as any`. Solid engineering hygiene win.
- **[#163649](https://github.com/NousResearch/hermes-agent/issues/163649)** — tracking fix for 11 Desktop E2E specs still targeting classic-shell selectors post-Portal; discovery splash had masked the failures.
- **[#162912](https://github.com/NousResearch/hermes-agent/issues/162912) [CLOSED]** — Portal shell ignoring desktop skins / appearance plugin keys failing with no consumer.
- **[#164003](https://github.com/NousResearch/hermes-agent/issues/164003) [CLOSED]** — message bubble transparency slider no-op in Portal shell.
- **[#81700](https://github.com/NousResearch/hermes-agent/issues/81700) [CLOSED]** — false-positive "stale systemd unit" warning (user vs. system manager probe).
- **[#80146](https://github.com/NousResearch/hermes-agent/issues/80146) [CLOSED]** — sticky pinned user message made configurable.

Progress is **largely corrective** (Portal shell fallout + CI/test infrastructure) rather than forward feature velocity.

---

## 4. Community Hot Topics

Ranked by comment activity:

1. **[#158941](https://github.com/NousResearch/hermes-agent/issues/158941) — Local runtime overstates AMD APU iGPU memory (1.87×), causes `ErrorDeviceLost` (9 comments).** Linux AMD APU users get an iGPU budgeted from *all* system RAM because a discrete-only type gate discards the correct Vulkan probe. **Need:** correct unified-memory budgeting for integrated GPUs; this is a hard failure at model load.
2. **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973) — Canary v0.23.6 red, 111 failing jobs (8 comments).** Auto-rewritten tracking issue; release health signal for maintainers.
3. **[#152798](https://github.com/NousResearch/hermes-agent/issues/152798) — Desktop unpinned sessions re-pin when another client starts (6 comments, 2 👍).** Stale local pin list pushed to server; multi-client sync bug.
4. **[#148318](https://github.com/NousResearch/hermes-agent/issues/148318) — Plain session click replaces "main" tab instead of opening in focused tab (6 comments, 1 👍).** Desktop tab-model confusion; "main" is invisible and moves.
5. **[#80146](https://github.com/NousResearch/hermes-agent/issues/80146) [CLOSED] — Sticky pinned user message opt-out (5 comments).** Config-toggle feature now resolved.

**Underlying needs:** (a) accurate hardware probing for local inference on non-discrete GPUs; (b) predictable multi-client session state; (c) intuitive Desktop tab semantics. Reaction counts are low overall (max 👍: 3 on #17978), suggesting engagement is comment-driven (bug reporting) rather than enthusiasm-driven.

---

## 5. Bugs & Stability

Ranked by severity/impact:

**Critical (functional failure / data correctness):**
- **[#158941](https://github.com/NousResearch/hermes-agent/issues/158941)** — AMD APU iGPU memory overstatement → `ErrorDeviceLost` at load. **No fix PR linked.**
- **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)** — v0.23.6 canary **red, 111 jobs**. Release blocker.
- **[#164744](https://github.com/NousResearch/hermes-agent/issues/164744)** — Interval cron jobs fire every **N+1 minutes** (1m→2m, 5m→6m); next run anchored on dispatch time. Scheduling correctness bug.
- **[#145530](https://github.com/NousResearch/hermes-agent/issues/145530)** — Manual `cron run` spawns a **concurrent duplicate** of a running job.
- **[#155853](https://github.com/NousResearch/hermes-agent/issues/155853)** — llama.cpp router reports *capability* context (262144) as the served window (128000) → compression/context miscalculation.
- **[#144992](https://github.com/NousResearch/hermes-agent/issues/144992)** — DingTalk stream handshake runs as **timeout-less sync `requests.post()` on the event loop** → watchdog exit-75 restart storm (measured).

**High (UX / correctness):**
- **[#152798](https://github.com/NousResearch/hermes-agent/issues/152798)** — Session re-pin / stale pin push (multi-client).
- **[#148318](https://github.com/NousResearch/hermes-agent/issues/148318)** — Session click replaces main tab.
- **[#152114](https://github.com/NousResearch/hermes-agent/issues/152114)** — Bot group chat typing stutter: full transcript re-render per keystroke (no memoization).
- **[#156343](https://github.com/NousResearch/hermes-agent/issues/156343)** — `computer_use` same-turn dedup drops second identical keypress (Tab, Tab).
- **[#161202](https://github.com/NousResearch/hermes-agent/issues/161202)** — Deleted/renamed custom provider dead-ends CLI sessions; `/model` can't recover.
- **[#164760](https://github.com/NousResearch/hermes-agent/issues/164760)** — Stale absolute CLI override hard-fails every external-process turn instead of falling back to PATH.

**Medium:**
- **[#164787](https://github.com/NousResearch/hermes-agent/issues/164787)** — faster-whisper returns silent-capture as empty success (no `no_speech`).
- **[#24567](https://github.com/NousResearch/hermes-agent/issues/24567)** — Google Chat placeholders (`GC0`…) leak into output.
- **[#164749](https://github.com/NousResearch/hermes-agent/issues/164749)** — Closed empty fire-driven sessions linger for full retention window.
- **[#164494](https://github.com/NousResearch/hermes-agent/issues/164494)** — Post-merge regressions from #164247 (dashboard chats in gateway by default).

**Fix PRs present:** [#164775](https://github.com/NousResearch/hermes-agent/pull/164775) (MCP streamable HTTP crash-reconnect races), [#164325](https://github.com/NousResearch/hermes-agent/pull/164325) (webhook reply destination off event loop), [#126895](https://github.com/NousResearch/hermes-agent/pull/126895) (TTS voice-reply delivery ordering), [#164814](https://github.com/NousResearch/hermes-agent/pull/164814) (Windows CI hang). Most critical bugs above **lack an explicit fix PR** in this window.

---

## 6. Feature Requests & Roadmap Signals

- **[#157558](https://github.com/NousResearch/hermes-agent/issues/157558)** — Allow `cron_mode`/`unattended_mode` to invoke the **smart approver** instead of only deny/approve. *Likely near-term: small surface, safety-relevant.*
- **[#164816](https://github.com/NousResearch/hermes-agent/issues/164816)** — Desktop **"Waiting on you" inbox** for pending `clarify` questions, avoiding short timeout. *High user value for multi-bot users; plausibly next Desktop cycle.*
- **[#146845](https://github.com/NousResearch/hermes-agent/issues/146845)** — Desktop setting to **open sidebar sessions in new tabs by default** (2 👍). *Complements #148318 tab model fix.*
- **[#17978](https://github.com/NousResearch/hermes-agent/issues/17978)** — **Unified proxy support** for all internal tools (3 👍, top-reacted). *Persistent network-environment gap; strong candidate.*
- **[#163365](https://github.com/NousResearch/hermes-agent/issues/163365)** — SOCKS5H-only install/proxy support for locked-down servers.
- **[#164726](https://github.com/NousResearch/hermes-agent/pull/164726)** — Opt-in **native macOS screen** for local profiles (PR open).
- **[#157971](https://github.com/NousResearch/hermes-agent/pull/157971)** — Edit local members of hosted group chats (PR open).
- **[#164796](https://github.com/NousResearch/hermes-agent/pull/164796)** / **[#164561](https://github.com/NousResearch/hermes-agent/pull/164561)** — Desktop custom personalities editing; read-only PTY status endpoint.

**Prediction:** Given the Portal redesign focus, expect **#148318/#146845 (tab model)**, **#164816 (clarify inbox)**, and **#17978/#163365 (proxy)** to be prioritized. The smart-approver toggle (#157558) is low-cost and safety-aligned.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Local inference on AMD APUs is broken** at load (#158941) — a hard-stop for that hardware class.
- **Cron timing drift (#164744)** and **duplicate cron runs (#145530)** undermine trust in scheduled automation.
- **Multi-client Desktop session state is unreliable** — pins resync wrongly (#152798), tabs behave unexpectedly (#148318).
- **Group chat performance degrades with history** (#152114) — typing becomes laggy; reported as worse than 1:1.
- **Provide-the-binary-or-fail**: stale absolute paths hard-fail turns (#164760), and providers deleted from config dead-end sessions (#161202).
- **Proxied/restricted environments** are second-class citizens (#17978, #163365) — many tools silently fail.
- **Desktop redesign regressions** dominate recent Desktop complaints (skins, sliders, plugin keys — now partially closed).

**Positive signals:** Bugs are being **reproduced with measurements and DB evidence** (e.g., `executions.db` medians, 1.87× overstatement), and a dedicated "Tracker" issue (#163051) shows maintainers are consolidating redesign regressions. Closed items (#80146, #81700, #162912, #164003) show responsiveness on smaller, well-scoped fixes.

**Net sentiment:** Frustration concentrated on **Desktop UX churn and local/hardware edge cases**; confidence in core agent capabilities appears intact.

---

## 8. Backlog Watch

Long-lived or high-importance items needing maintainer attention:

- **[#24567](https://github.com/NousResearch/hermes-agent/issues/24567) (opened 2026-05-12)** — Google Chat placeholders leaking into output. **~7 months old**, P2, only 3 comments.
- **[#17978](https://github.com/NousResearch/hermes-agent/issues/17978) (opened 2026-04-30)** — Unified proxy support; **top-reacted open item (3 👍)**, ~7 months old, P2.
- **[#126895](https://github.com/NousResearch/hermes-agent/pull/126895) (opened 2026-09-28)** — TTS voice-reply delivery fix; long-open PR in `sweeper:risk-message-delivery`.
- **[#109514](https://github.com/NousResearch/hermes-agent/pull/109514) (opened 2026-09-13)** — Skills Guard cache identity; ~3 months open with no comments.
- **[#140085](https://github.com/NousResearch/hermes-agent/pull/140085) (opened 2026-10-16)** — models.dev vs. plugin profile env var regression; provider-space correctness, ~7 weeks open.
- **[#81700](https://github.com/NousResearch/hermes-agent/issues/81700) / [#80146](https://github.com/NousResearch/hermes-agent/issues/80146)** — *closed today* after **4 months**; signals backlog is moving but slowly for older tickets.
- **[#144992](https://github.com/NousResearch/hermes-agent/issues/144992) (opened 2026-10-26)** — DingTalk event-loop blocking restart storm; P2, no fix PR, ~6 weeks.

**Watch assessment:** The three highest-leverage backlog items are **#17978 (proxy)**, **#24567 (Google Chat)**, and **#144992 (DingTalk)** — all P2, multi-week/month old, and all represent entire platform/environment classes failing silently or storming. Maintainer attention here would broadly improve reliability perception.

---

*Digest compiled from GitHub activity on 2026-12-06. Comment/reaction counts reflect the sampled top-30 issues and top-20 PRs by activity; PR comment counts were unavailable in source data (`undefined`).*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-06

## 1. Today's Overview

IronClaw is in a very low-activity phase today, with zero issue updates and zero new releases over the last 24 hours. The only recorded activity is a single PR (#4264) that was closed after a long review cycle — opened 2026-05-31 and updated 2026-12-05, roughly six months from creation to closure. The project shows no open pull requests or active issues, which could indicate either a stable maintenance lull or a decline in contributor engagement. Overall activity is minimal; the project appears to be in a quiet, possibly dormant state heading into the end of 2026.

## 2. Releases

No new releases in the last 24 hours. Nothing to report.

## 3. Project Progress

**Merged/Closed today:**
- **[PR #4264](https://github.com/nearai/ironclaw/pull/4264) — `feat(reborn): add direct automation creation endpoint`** [CLOSED]
  - **Author:** ccw10 (new contributor)
  - **Labels:** `size: XL`, `risk: low`, `scope: channel/web`, `scope: docs`, `scope: dependencies`
  - **Created:** 2026-05-31 · **Updated:** 2026-12-05 · **👍:** 0
  - **Summary:** Adds an authenticated `POST /api/webchat/v2/automations` endpoint for direct Reborn automation creation. The implementation routes HTTP creation through the typed `RebornServicesApi` and `AutomationProductFacade`, and importantly, the handler does **not** dispatch the model-facing capability — a deliberate architectural separation. It also introduces a shared trigger creation path.

This PR is the standout item of the day: an XL-sized feature delivery from a new contributor, eventually closed. The long open-to-close window (six months) suggests a heavy review cycle or stalled contributor momentum, though the `risk: low` label implies the final change was assessed as safe.

## 4. Community Hot Topics

There are no issues or PRs with recorded comments or reactions today (comment count is `undefined` on the sole PR). With only one closed PR and zero issues, there are **no hot community topics** to surface. This absence of discussion is itself a signal — community engagement on the repository is currently near zero.

## 5. Bugs & Stability

No bugs, crashes, or regressions were reported today. There are no open issues of any severity. Stability signals are neutral-to-positive purely by absence of reported problems, but this should be read cautiously given the low overall activity.

## 6. Feature Requests & Roadmap Signals

No feature requests were filed or updated in the last 24 hours. However, PR #4264 provides a roadmap signal: the direction of work centers on **Reborn automation** — specifically direct, authenticated API-based automation creation separate from model-facing capability dispatch. This suggests the project's near-term trajectory is toward:

- A stable, typed HTTP API surface (`/api/webchat/v2/automations`) for external/automation clients.
- Decoupling product-facing facades (`AutomationProductFacade`) from model-driven tool invocation — a cleaner separation of concerns.
- Shared trigger creation infrastructure reusable across entry points.

If this pattern continues after a quiet period, expect follow-up work on trigger management, webchat v2 endpoints, and documentation for the new endpoint.

## 7. User Feedback Summary

No user feedback, pain points, or satisfaction signals were captured in the last 24 hours via issues or comments. The only indirect signal is the merged endpoint work, which implies a need for **programmatic automation creation** by users or integrators — likely developers wanting to script webchat automations without going through a conversational model. No dissatisfaction data is available.

## 8. Backlog Watch

- **No open issues** exist to watch — the issue tracker is empty.
- **No open PRs** remain; PR #4264 was the last outstanding item and is now closed.
- **Watch item:** [PR #4264](https://github.com/nearai/ironclaw/pull/4264) itself deserves a retrospective glance. It was an XL feature from a **new contributor** that took ~6 months to close. Maintainers may want to review why the cycle was so long — whether due to review latency, design churn, or contributor availability — since onboarding friction for new contributors is a key health metric.

---

**Health Assessment:** The project is currently quiet — zero open issues, zero open PRs, and a single long-pending PR finally closed. This is stable but low-momentum. The lack of community discussion and new reports makes it difficult to gauge real user sentiment. Maintainers should watch for an extended silence, which can precede contributor attrition, and may want to proactively seed roadmap issues or acknowledge the new contributor's merged work to sustain engagement.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-06

## 1. Today's Overview

QwenPaw shows **moderate-to-high development activity** over the last 24 hours, with 13 PRs updated and 3 issues touched, though no new releases were cut. All three issues updated are open and unresolved, spanning a performance optimization request, a provider-level validation bug, and a Linux browser-launch failure. The PR queue is dominated by maintenance and test-infrastructure work from a small set of recurring contributors (notably `xiaoyesoso`, who authored 7 of the 13 PRs), suggesting the project is in a stabilization and hardening phase rather than a feature-release push. Only one PR was closed/merged in this window, which is a low merge velocity relative to the number of open PRs. Overall project health appears **stable but merge-throughput-constrained**, with a healthy contributor base but a growing backlog of open PRs awaiting review.

## 2. Releases

No new releases in the last 24 hours. The most recent reference version cited in the data is **QwenPaw 2.3.0.post1** (agentscope 2.0.10), and PR #9081 mentions measurement against **v2.3.1-beta.2**, indicating a beta line is in flight but not yet published.

## 3. Project Progress

- **#9079 [CLOSED] feat(app): gzip text-based Console assets in ResponseCompressionMiddleware** — Author: Marlin-Phone. This PR was closed (likely superseded/rebased into #9081), extending compression to `text/javascript`, `text/css`, `image/svg+xml`, and web manifest assets. This is the only closed PR today and represents a meaningful front-end delivery performance improvement (the linked issue cites a 69.5% first-load bundle reduction).
  - Link: https://github.com/agentscope-ai/QwenPaw/pull/9079

No other PRs were merged in this window. The remaining 12 open PRs remain in review.

## 4. Community Hot Topics

Activity is thin on reactions/comments (all items show 0 👍), so "hot" here is defined by comment count and cross-referencing:

- **Issue #9080 — Compress built Console assets (JS/CSS)** (1 comment, 👍 0)
  Author: Marlin-Phone. Requests extending `ResponseCompressionMiddleware` beyond `application/json`/`text/plain`. Directly addressed by PR #9081 and the now-closed #9079.
  - Link: https://github.com/agentscope-ai/QwenPaw/issues/9080

- **Issue #9077 — ValidationError on null usage fields** (1 comment, 👍 0)
  Author: kellanfan. Every model turn fails via the `agent2api` provider (`deepseek-web`), even trivial prompts. This is the highest-impact issue in the batch because it renders a provider path completely unusable.
  - Link: https://github.com/agentscope-ai/QwenPaw/issues/9077

- **Issue #9076 — Linux browser detection misidentifies non-browser as Chromium** (1 comment, 👍 0)
  Author: uternet. Playwright passes browser flags to `kfmclient` (a KDE URL dispatcher), breaking the browser tool entirely on Debian/KDE.
  - Link: https://github.com/agentscope-ai/QwenPaw/issues/9076

**Underlying need:** All three issues point to the same theme — **environmental robustness**. The project is being used in real, non-standard deployments (custom OpenAI-compatible gateways, KDE desktops, self-hosted without CDN/reverse proxy), and the abstraction layers (usage validation, browser launch detection, compression middleware) are not defensive enough about edge cases.

## 5. Bugs & Stability

Ranked by severity:

1. **CRITICAL — #9077: All model turns fail with `ValidationError` when `input_tokens`/`output_tokens` are null.**
   Affects `agent2api:deepseek-web` / `deepseek-web-flash`. Because `ModelCallEndEvent` validation rejects null usage fields, the provider is effectively unusable. No fix PR exists yet. This is the most severe open defect.
   - Link: https://github.com/agentscope-ai/QwenPaw/issues/9077

2. **HIGH — #9076: Browser tool completely unusable on Linux/KDE.**
   Default-browser probing misclassifies `kfmclient` as Chromium, causing startup failure (`Target page, context or browser has been closed`). **Fix PR exists: #9078** (`fix(browser): ignore non-browser Linux URL handlers during launch detection`), currently open.
   - Issue: https://github.com/agentscope-ai/QwenPaw/issues/9076
   - Fix PR: https://github.com/agentscope-ai/QwenPaw/pull/9078

3. **MEDIUM (latent) — PR #9073: Statusless stream overload errors not retried.**
   An OpenAI-compatible gateway returning HTTP 200 followed by an SSE "servers overloaded" error is classified as "unknown" and not retried, degrading reliability under load. Open PR proposes a fix.
   - Link: https://github.com/agentscope-ai/QwenPaw/pull/9073

No crashes or regressions were newly reported beyond these; no release-blocking regression was introduced today.

## 6. Feature Requests & Roadmap Signals

- **Console asset compression (#9080 / PR #9081)** — Queue-friendly, low-risk perf win; likely to land in the next patch/beta.
- **Welcome Appearance settings page (PR #9082, closes #8732)** — Custom welcome greeting/description with restore-to-defaults. First slice of a broader Settings Center customization effort; a likely candidate for the next minor release.
- **Per-job `thinking_level` override for cron jobs (PR #8626)** — Long-running (opened 2026-11-08); enables pipeline crons to skip expensive reasoning. Signals demand for cost/latency control in scheduling.
- **Configurable removal of Playwright default launch args (PR #8029)** — Opened 2026-09-29; needed to load extensions in persistent `user_data_dir`. Indicates real power-user needs around browser identity/extension workflows.
- **Custom gateway OpenAI prompt-cache params (PR #8061)** — Opened 2026-09-30; lets self-hosted gateways declare cache capabilities.

**Prediction:** The next release will likely include #9081 (compression) and #9082 (welcome settings) as low-risk wins, while #8029/#8061/#8626 remain longer-tail items dependent on maintainer review bandwidth.

## 7. User Feedback Summary

- **Pain points:**
  - Provider integration friction: `agent2api`/`deepseek-web` users are fully blocked (#9077).
  - Linux desktop users on KDE cannot use the browser tool at all (#9076) — a first-run, hard failure.
  - Self-hosters without a CDN or reverse proxy bear uncompressed asset weight and bandwidth costs (#9080).
- **Use cases observed:** Custom OpenAI-compatible gateways, KDE Plasma desktops, pip-installed deployments on Debian 13 / Python 3.13, cron-driven pipelines, persistent-profile browser automation with extensions.
- **Satisfaction/dissatisfaction:** No explicit praise in this snapshot; the tone is constructive bug-reporting. Dissatisfaction is concentrated on **environmental fragility** rather than core functionality — a positive signal that the fundamental architecture is sound but needs better edge-case handling. Contributors are actively self-serving fixes (e.g., Marlin-Phone filed and PR'd #9080/#9081), indicating an engaged community.

## 8. Backlog Watch

Long-unanswered PRs needing maintainer attention (all open, awaiting review):

- **#8029** — `feat(browser): let config drop Playwright default launch arguments` (open since 2026-09-29, ~68 days). Blocks extension loading in persistent profiles; overlaps thematically with today's browser-launch bug (#9076), suggesting the browser subsystem deserves consolidated maintainer focus.
  - Link: https://github.com/agentscope-ai/QwenPaw/pull/8029

- **#8061** — `feat(providers): let custom gateways declare OpenAI prompt cache params` (open since 2026-09-30, ~67 days). Closes #8058; relevant to the same custom-gateway users hitting #9077.
  - Link: https://github.com/agentscope-ai/QwenPaw/pull/8061

- **#8626** — `feat(crons): per-job thinking_level override` (open since 2026-11-08, ~28 days). Requests cost/latency control for scheduled jobs.
  - Link: https://github.com/agentscope-ai/QwenPaw/pull/8626

- **#8834** — `fix(channels): reclaim stale response routes at capacity` (open since 2026-11-20, ~16 days). Fixes permanent channel saturation; tagged `first-time-contributor, size/M`, so a maintainer review would also support contributor retention.
  - Link: https://github.com/agentscope-ai/QwenPaw/pull/8834

**Recommendation:** With 12 open PRs and only 1 merge in 24h, maintainer review bandwidth is the primary bottleneck. Prioritizing the browser-cluster PRs (#9078, #8029) and the provider-reliability fixes (#9077/#9073) would yield the highest user-impact per review hour.

---
*Data source: github.com/agentscope-ai/QwenPaw — snapshot for 2026-12-06. All counts and links reflect the provided dataset.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-06

## 1. Today's Overview

ZeroClaw shows **healthy, sustained high-volume activity**: 50 issues and 50 PRs were touched in the last 24h, with a rough 1:1 issue-to-PR flow suggesting contributors are actively shipping fixes against reported problems. However, the *open* ratio is heavy — 46/50 issues and 34/50 PRs remain open — and **zero releases** shipped today, so the throughput is concentrated in review/in-flight work rather than delivery. The most substantive progress is in the **session/durable-history stack** (PRs #13083, #13084) and the **runtime crate-splitting effort** (#13096, tracker #12697), both driven by core contributors. Notably, **security/sandboxing dominates the hot-topic list** (RFC #6996, RBAC #5982, air-gap #6293, skill permissions #5775), signaling the project is in a hardening phase rather than a feature-land-grab. Overall assessment: **high engagement, strong maintainer responsiveness, but a growing review backlog that may be slowing merges.**

---

## 2. Releases

**None.** No new releases were published in the last 24h. The most recent milestone referenced is **v0.9.0** (tracker #8358, ZeroRelay readiness). No breaking changes or migration notes to report today.

---

## 3. Project Progress (Merged/Closed Today)

16 PRs were merged or closed. Highlights:

| PR | Status | Significance |
|---|---|---|
| [#13093](https://github.com/zeroclaw-labs/zeroclaw/pull/13093) | CLOSED | `zeroclaw-observability` crate extraction (superseded by #13096) — Phase 1 of runtime split |
| [#12847](https://github.com/zeroclaw-labs/zeroclaw/pull/12847) | CLOSED | Installer now **fails loudly** when a prebuilt release can't be installed (prevents false success) |
| [#12841](https://github.com/zeroclaw-labs/zeroclaw/pull/12841) | CLOSED | Gateway persists **conversation history for webhook channels** |
| [Issue #10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) | CLOSED | **S0 security fix**: unattended agent turns (cron/heartbeat/SOP/spawn) now enforce `ApprovalManager` — risk-profile approvals are no longer silently inert |
| [Issue #11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) | CLOSED | ACP session store no longer re-stamps `created_at` on transcript replacement |

**Features advanced (in review, not yet merged):** Goal Mode edits/pause (#12995), durable session history across entrances (#13084), execution-scope composition (#13083), browser voice for OIDC (#12459), Qwen MP4 video input (#12578).

The **S0 approval-inertness fix (#10968)** is the single most important closed item — it closed a real security hole where unattended automation bypassed policy enforcement.

---

## 4. Community Hot Topics

Ranked by comment activity. The pattern is clear: **security architecture and provider/config integrity are where the community spends its energy.**

1. **[#6996 — RFC: Granular sandbox policy (filesystem restrictions)](https://github.com/zeroclaw-labs/zeroclaw/issues/6996)** — 29 comments, open since May. The problem: app-layer path admission and OS sandbox backends (Bubblewrap, Landlock, Seatbelt) have **drifted**. *Underlying need:* operators want one coherent, auditable filesystem-policy source. High risk, still in progress after 6+ months → a genuine architectural hard problem.

2. **[#8396 — RFC: Make wire protocol first-class in provider construction/onboarding](https://github.com/zeroclaw-labs/zeroclaw/issues/8396)** — 19 comments. AI-drafted, sponsored, ratified under FND-003 Rev. 15. *Need:* provider config is fragmented; onboarding is inconsistent. Risk:high.

3. **[#5937 — Unify providers + reqwest client management](https://github.com/zeroclaw-labs/zeroclaw/issues/5937)** — 12 comments. Code duplication and inconsistent `reqwest`/model construction. *Need:* reduce maintenance burden and config fragmentation.

4. **[#5982 — Per-sender RBAC for multi-tenant deployments](https://github.com/zeroclaw-labs/zeroclaw/issues/5982)** — 12 comments. Scope narrowed to build on existing agent/risk-profile model. *Need:* multi-tenant / team deployments are real user scenarios.

5. **[#6489 — Unified capability catalog & plugin migration roadmap](https://github.com/zeroclaw-labs/zeroclaw/issues/6489)** — 9 comments. "Everything is a plugin" north-star. *Need:* users can't tell builtins vs. installed vs. configured capabilities.

**Analysis:** The community's center of gravity is **trust and configuration correctness** — sandboxing, RBAC, protocol consistency, and capability truth. This is the behavior of a maturing agent runtime whose adopters are moving from tinkering to production/multi-tenant use.

---

## 5. Bugs & Stability

Ranked by severity (today's reports + outstanding):

| Severity | Item | Status | Fix PR? |
|---|---|---|---|
| **S0** | ~~[#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) Unattended turns run with no ApprovalManager (approvals silently inert)~~ | **CLOSED** | ✅ fixed today |
| **S2** | [#6105](https://github.com/zeroclaw-labs/zeroclaw/issues/6105) Agent lacks context of the cron job it ran (scheduled reminder references nothing) | Open, accepted, in-progress | No |
| **S2** | [#9198](https://github.com/zeroclaw-labs/zeroclaw/issues/9198) Discord "typing…" indicator stuck after dashboard daemon reload | Open, in-progress | No |
| **S3** | [#11360](https://github.com/zeroclaw-labs/zeroclaw/issues/11360) Package lock file world-readable → other local accounts can block install/remove | Open, accepted | No |
| **S3** | [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) `plugin migrate` moves packages without the lock; can merge into concurrent destination | Open, follow-up | No |
| **S3** | [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) `signature_mode=strict` reports installed unsigned packages as "not installed" | Open | No |
| **S3** | [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) ACP `created_at` re-stamped on transcript replacement | **CLOSED** | ✅ fixed today |

**One defensible stability fix landed** (#13097, TOKEN_OWNER in Windows ACL guard — though still OPEN). The recurring theme is the **plugin subsystem's locking/signature edge cases** (#11358, #11360, #11817) — a cluster that suggests the plugin package lifecycle needs a dedicated hardening pass. No crashes or data-loss regressions were newly reported today.

---

## 6. Feature Requests & Roadmap Signals

**Likely next-version candidates (accepted + in-progress + active PRs near merge):**

- **Goal Mode V1/V2** — tracker [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341); PRs #12995, #13092 in review. *Strong signal for v0.9.x.*
- **Durable session history across all entrances** — PRs #13084, #13083. Large cross-cutting change, likely a headline feature.
- **Runtime crate split** — tracker [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697); PR #13096 (observability extracted). *This is refactor velocity, not user-facing, but enables faster future releases.*
- **ZeroRelay native transport / v0.9.0 readiness** — tracker [#8358](https://github.com/zeroclaw-labs/zeroclaw/issues/8358).

**User-requested, not yet scheduled:**
- [#7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) Pre-turn tool elicitation hints (natural-language routing)
- [#8226](https://github.com/zeroclaw-labs/zeroclaw/issues/8226) Typed per-agent git identity
- [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) Deterministic precondition gates for cron jobs
- [#8409](https://github.com/zeroclaw-labs/zeroclaw/issues/8409) Raw stdout for cron shell jobs
- [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) Workspace file & memory change history
- [#5601](https://github.com/zeroclaw-labs/zeroclaw/issues/5601) Subscription-native auth for Ollama Cloud, Z.AI, Kimi Code, MiniMax
- [#8310](https://github.com/zeroclaw-labs/zeroclaw/issues/8310) **Schema V4 breaking cut** — remove dead/inert config surface (watch this for a future breaking release)

**Prediction:** The **0.9.0 release** will center on **ZeroRelay transport + Goal Mode + durable sessions**, with the plugin-lock/signature fixes as stability ballast.

---

## 7. User Feedback Summary

**Pain points (recurring, real-world):**
- **Automation is untrustworthy without approvals** — #10968 (now fixed) and #6105 show users running cron/SOP automations that either silently bypassed policy or lost conversational context. This is the classic "agent did something I didn't sanction" fear.
- **Multi-tenancy is painful** — #5982 (RBAC) and #6729 (shared/access & workspace-escape flags) reflect team/production deployments where per-agent isolation is hardcoded, not configurable.
- **Plugin lifecycle is fragile** — three separate S3 bugs around the package lock and signature modes indicate admins managing plugins hit coordination/visibility issues.
- **Config sprawl** — #5937, #8310, and #8396 all describe inconsistent or dead configuration surface, a top source of user confusion.

**Satisfaction signals:** High comment volume on RFC threads + willingness to draft AI-assisted, sponsored proposals (#8396) suggests a **committed, sophisticated user base** that stays engaged over months (many threads active since April–May). **Dissatisfaction signals:** the long tail of "accepted / in-progress / no-stale" security issues suggests users perceive progress as slower than the surface activity implies.

---

## 8. Backlog Watch (Needs Maintainer Attention)

Long-lived, high-risk, high-value items at risk of stalling:

| Item | Age | Risk | Why it matters |
|---|---|---|---|
| [#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996) Granular sandbox policy RFC | ~6 months | High | 29 comments, still in-progress; foundational for security trust |
| [#5937](https://github.com/zeroclaw-labs/zeroclaw/issues/5937) Unify providers/reqwest | ~7.5 months | High | Blocks config consistency; 12 comments |
| [#6293](https://github.com/zeroclaw-labs/zeroclaw/issues/6293) Air-gapped mode (unix-socket enclave) | ~7 months | High | **status:blocked** — needs a decision on process split |
| [#5601](https://github.com/zeroclaw-labs/zeroclaw/issues/5601) Subscription-native provider auth (tracker) | ~8 months | High | 4 providers requested; only 1 👍 — may need scoping |
| [#7130](https://github.com/zeroclaw-labs/zeroclaw/issues/7130) Workspace-wide `forbid(unsafe_code)` | ~6 months | Medium | Security hygiene; narrowly scoped, should be easy win |
| [PR #11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) / [#11320](https://github.com/zeroclaw-labs/zeroclaw/pull/11320) Plugin-webhook-over-RPC stack | ~2 months | High | **needs-author-action**, long dependency chain (≥4 PRs) — risk of bit-rot |

**Recommendation to maintainers:** The **blocked air-gap RFC (#6293)** and the **long plugin-webhook dependency chain (#11320/#11322)** are the two items most likely to silently die. Both are security-relevant and both have been open for months with the author flagged for action. A maintainer decision (defer, re-scope, or unblock) would prevent wasted contributor effort. The **sandbox RFC (#6996)** deserves a milestone assignment — it is the highest-comment, highest-risk thread and a natural gate for the next security-focused release.

---

*Digest generated 2026-12-06 from GitHub activity on zeroclaw-labs/zeroclaw. Data-driven; all figures reflect the 24h window provided.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*