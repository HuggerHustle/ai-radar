# OpenClaw Ecosystem Digest 2026-12-05

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-05 02:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-05

## 1. Today's Overview

OpenClaw shows **very high activity** on 2026-12-05: 500 issues and 500 PRs updated in the last 24h, with a healthy close rate (224 issues closed, 326 PRs merged/closed) indicating an active triage and merge pipeline. A patch release, **v2026.12.3**, shipped with plugin-install safety hardening and stricter messaging allowlist semantics. However, the project is carrying significant **stability debt**: multiple P0/P1 issues around SQLite WAL corruption, session-state wedging, and gateway OOM/crash-loops remain open, several with high comment counts and no fix PR. Security and sandbox-boundary fixes dominate the current PR queue (e.g., host-command escape via workspace git config), suggesting maintainers are prioritizing hardening over net-new features. Overall project health is **active but strained** — strong contributor throughput, offset by recurring data-loss and crash-loop reports concentrated in the SQLite/session subsystem.

## 2. Releases

### v2026.12.3 (openclaw 2026.12.3)
**Highlights:**
- **Plugin install safety** — A plugin from an interrupted install cannot load until its capabilities have been approved (#211376, thanks @obviyus). This closes a potential supply-chain/consent gap where partially installed plugins could execute before capability review.
- **Messaging access rules** — WhatsApp and Matrix now deny messages when an allowlist has no usable entries, and linked senders are handled per updated semantics. This is a **security-relevant behavior change**: operators relying on "empty allowlist = allow all" semantics must re-verify their config, as empty allowlists now fail closed.

**Breaking changes / migration notes:** No explicit breaking-change callouts in the release notes, but the allowlist "deny on empty" change can silently stop message delivery for misconfigured channels. Operators should audit WhatsApp/Matrix allowlists before upgrading.

> Note: Issue #207930 flags that the **2026.12.1 release line is missing startup fixes #207500 and #207502**, and that `main`'s version is behind published releases — a release-management inconsistency worth watching.

## 3. Project Progress

Today's merged/closed activity (326 PRs closed/merged, 224 issues closed) advanced several areas:

- **Release validation:** #204816 (CLOSED) — update rollback with doctor-failed/Invalid config after candidate validation passed, a diamond-lobster rated fix-shape-clear issue, resolved.
- **Channel correctness:** #146311 (CLOSED) — transcript echo firing per bot account in shared multi-agent group chats.
- **Cloud workers:** #192442 (CLOSED) — cloud worker turns failing with unprepared runtime config (not-repro-on-main).
- **Auth/provider:** #208464 (CLOSED) — Groq immediate failures (P0 ux-release-blocker).
- **Auth loop:** #160120 (CLOSED) — perpetual prepared-model-catalog refresh loop from uncredentialed/expired auth profiles.

Active PRs likely to land soon (rated "ready for maintainer look"):
- **#212610** (P1, security) — stops sandboxed agents from running host commands through workspace `.git/config` (host-side Git execution escape). *Security-sensitive, high priority.*
- **#212796 / #212816** — sandbox grant preservation for queued delivery and voice-call caller sandbox enforcement.
- **#212766** — fixes Control UI size check missing dependency growth.
- **#212789** — unblocks Windows repairs after older Gateway exits (stale DB lease).
- **#212695 / #212729 / #212773** — UI polish: skill toggles per chat, image-description model attribution, chat Find deep-match scrolling.

## 4. Community Hot Topics

Most-commented items (highest community engagement):

1. **#207162** [OPEN, P0, 23 comments] — `state/openclaw.sqlite` WAL sidecar inode replaced under live Gateway on ext4 → **B-tree corruption and SIGKILL**. [Link](https://github.com/openclaw/openclaw/issues/207162)
   - *Underlying need:* Durable SQLite concurrency safety under live gateway workloads; this is the single most-discussed issue and a data-loss/crash-loop P0.

2. **#205007** [OPEN, P2, security-review, 20 comments] — User claims device overtaken, references Go BSD-licensed `lookpath.go` / Windows exec code. [Link](https://github.com/openclaw/openclaw/issues/205007)
   - *Underlying need:* Confusing/low-signal security report; highlights need for clearer security intake and triage (currently flagged needs-security-review).

3. **#205456** [OPEN, diamond lobster, 19 comments, 1 👍] — How to re-trust `MEMORY.md` / `USER.md` after memory provenance marks them untrusted post-2026.11.10. [Link](https://github.com/openclaw/openclaw/issues/205456)
   - *Underlying need:* Memory provenance UX — users need a supported way to re-establish trust in memory files excluded from context.

4. **#200224** [OPEN, P0, ux-release-blocker, 19 comments] — Beta refuses retired `agents.defaults.heartbeat`, but removing it on stable re-enables heartbeats. [Link](https://github.com/openclaw/openclaw/issues/200224)
   - *Underlying need:* Config migration path for retired keys without side effects.

5. **#140010** [OPEN, P1, 18 comments] — Windows sleep/resume: UI/WebSocket reconnects fail 30–60s+ after wake. [Link](https://github.com/openclaw/openclaw/issues/140010)
   - *Underlying need:* Reliable reconnect/thaw recovery on Windows laptops.

## 5. Bugs & Stability

Ranked by severity (fix PR status noted):

**P0 (critical):**
- **#207162** — SQLite WAL inode replacement → B-tree corruption + SIGKILL (data-loss, crash-loop). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/207162)
- **#200224** — Heartbeat config migration dead-end on stable/beta (ux-release-blocker). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/200224)
- **#210913** — Google AI Ultra OAuth blocked by Google (403 access_denied, app unverified/Testing mode). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/210913)
- **#211931** — Control-UI-initiated update fails with no-target on npm installs (CLI works). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/211931)
- **#203134** — Session wedged on "SQLite session entry changed before lifecycle upsert"; only restart clears (P0). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/203134)
- **#140085** — `ask_user` never delivers to Telegram; session hangs (P0). **No fix PR.** [Link](https://github.com/openclaw/openclaw/issues/140085)

**P1 (high):**
- **#196820** — Control UI 100% CPU in `Element.getAnimations()` loop (macOS/Edge). [Link](https://github.com/openclaw/openclaw/issues/196820)
- **#140161** — Windows scheduled-task cold boot hangs 5–7+ min or silent exit. [Link](https://github.com/openclaw/openclaw/issues/140161)
- **#193028** — Gateway OOM-killed (~5.5 GiB RSS) after slow session reads. [Link](https://github.com/openclaw/openclaw/issues/193028)
- **#203121** — Startup schema upgrade byte-copies ~33 GB / 138k files before Gateway listens. [Link](https://github.com/openclaw/openclaw/issues/203121)
- **#139082** — Post-restart health check false-negative leaves gateway stopped. [Link](https://github.com/openclaw/openclaw/issues/139082)
- **#207930** — 2026.12.1 release line missing startup fixes #207500/#207502. [Link](https://github.com/openclaw/openclaw/issues/207930)
- **#142116** — Restart recovery wedges Telegram lane ingress. [Link](https://github.com/openclaw/openclaw/issues/142116)
- **#206032** — Invalid background result placement marker blocks replies in existing session. [Link](https://github.com/openclaw/openclaw/issues/206032)

**Themes:** SQLite/session-state integrity, Windows lifecycle (sleep/boot/repair), update/rollback reliability, and sandbox/security boundary fixes (addressed by open PRs #212610, #212796, #212816).

## 6. Feature Requests & Roadmap Signals

Active feature requests suggest near-term roadmap themes:

- **Channel parity:** WhatsApp progress drafts (#189815), Telegram `sendDice` (#137110), Android notification QoL (#143387) — a push toward feature parity across messaging channels.
- **Memory & sessions:** Escalation provider for Active Memory (#151178), German recall-intent patterns (#151766), centralize chat-session naming (#103067), sessions search reaching cold transcripts (#204970).
- **Agent orchestration:** One-way A2A dispatch suppressing failure receipts (#200344), Codex MCP startup readiness (#202323), multiple policy aliases → one model (#140213).
- **Model/UX:** Pull local models from Settings > Models via llmman/Ollama (#212713), Codex native replay image budget (#187972).

**Prediction:** The next release likely emphasizes **messaging-channel polish** (WhatsApp/Telegram) and **sandbox/security hardening** (given the current PR queue), with memory-provenance trust UX (driven by #205456) as a strong candidate if maintainers prioritize the diamond-lobster rating.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Data integrity fear:** The WAL corruption P0 (#207162) and session-wedge (#203134) create distrust in SQLite-backed state.
- **Windows reliability:** Multiple long-running Windows issues (sleep/resume #140010, scheduled-task boot #140161, Norton/ACL #139468, repair blocking #212636) indicate the Windows lifecycle is a persistent weak spot.
- **Update friction:** Repeated "update failure" reports (#210520, #212040, #211931) and rollback failures (#204816) erode upgrade confidence.
- **Auth/provider friction:** Google AI Ultra OAuth block (#210913), Groq failures (#208464), expired-auth catalog loops (#160120).

**Satisfaction signals:**
- Fast close velocity (224 issues, 326 PRs in 24h) and frequent patch releases show responsiveness.
- Community PRs with proof/screenshots (many "platinum hermit"/"diamond lobster" ratings) reflect engaged, quality-conscious contributors.

**Use cases observed:** Multi-agent group chats, Telegram/WhatsApp/Matrix channel ops, local-model (llmman/Ollama/lmstudio) workflows, scheduled automations with web push, voice calls, and cloud/AWS workers.

## 8. Backlog Watch

Long-unanswered or stale important items needing maintainer attention:

- **#140010** (P1, since 2026-09-06, 18 comments) — Windows sleep/resume reconnect. Stale, high impact. [Link](https://github.com/openclaw/openclaw/issues/140010)
- **#140161** (P1, since 2026-09-06) — Windows scheduled-task cold-boot hang. Stale. [Link](https://github.com/openclaw/openclaw/issues/140161)
- **#139082** (P1, since 2026-09-05) — Post-restart health-check false-negative. Stale, no fix PR. [Link](https://github.com/openclaw/openclaw/issues/139082)
- **#140085** (P0, since 2026-09-06) — `ask_user` never delivers to Telegram. Stale P0 with no fix PR. [Link](https://github.com/openclaw/openclaw/issues/140085)
- **#101793** (P1, since 2026-07-07, 11 comments) — Signal drops assistant text preceding tool calls. Long-lived, no fix PR. [Link](https://github.com/openclaw/openclaw/issues/101793)
- **#142116** (P1, since 2026-09-08) — Restart recovery wedges Telegram lane. Stale. [Link](https://github.com/openclaw/openclaw/issues/142116)
- **#195478** (P2, since 2026-11-09) — Running turns pin every plugin, blocking unrelated config writes. [Link](https://github.com/openclaw/openclaw/issues/195478)
- **#204970** (P2, since 2026-11-24) — `sessions_search` cannot reach cold transcripts. [Link](https://github.com/openclaw/openclaw/issues/204970)

**Recommendation:** Prioritize the P0 backlog (#140085, #207162, #200224) and the aging P1 Windows/Telegram cluster, several of which have remained stale for ~3 months despite sustained community engagement. The security-sensitive PR #212610 (sandbox → host command escape) also warrants urgent maintainer review.

---
*Digest generated from GitHub activity data for 2026-12-05. All links point to github.com/openclaw/openclaw.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant / Agent Open-Source Ecosystem
**Date:** 2026-12-05 | **Scope:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape is consolidating around a common architectural pattern—local or self-hosted agent runtimes with multi-channel messaging adapters (Telegram, WhatsApp, Signal, Matrix, Feishu), tool/MCP execution, plugin systems, and SQLite-backed session state. Activity is concentrated in a **small number of high-velocity projects** (OpenClaw, ZeroClaw) that are pushing hard on sandbox/credential boundaries, while secondary projects (Hermes, QwenPaw) are mid-cycle on release stabilization and runtime refactors. Across all projects, the community's dominant concern has shifted from raw capability to **trust and operational durability**: credential scoping, data-integrity guarantees, session-state correctness, and cross-platform lifecycle reliability. No project in this cohort has shipped a stable major release today; the field is in a hardening phase rather than a feature-expansion phase.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Release Status | Health Score | Primary Phase |
|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | v2026.12.3 (patch) shipped | **Strained-active** (8/10) — high throughput, unresolved P0 debt | High-velocity, hardening |
| **Hermes Agent** | 50 | 50 | Canary v0.23.6 (2026-12-04) | **Strong** (9/10) — healthy churn, active triage | Stabilization / debt reduction |
| **IronClaw** | 0 | 0 | — | **Dormant** (N/A) | No activity |
| **QwenPaw** | 18 | 40 | None (mid-cycle v2.3.1-beta.2) | **Concerning** (6/10) — beta regressions, triage backlog | Beta stabilization |
| **ZeroClaw** | 20 | 50 | None | **Merge-constrained** (7/10) — review bottleneck, security-heavy | Refactor / review-bound |

**Notes on Health Score:** Composite of throughput, close/merge ratio, unresolved severity of open bugs, and release cadence. OpenClaw scores lower than its raw volume suggests due to multiple stale P0 data-loss issues; ZeroClaw is penalized for only 3 merges against 50 PRs touched; QwenPaw's score reflects critical transcript-store regressions in `2.3.1-beta.2`.

**Key observation:** OpenClaw operates at **10×** the issue/PR velocity of any peer, but its ratio of *unresolved critical bugs* is also highest. ZeroClaw and QwenPaw show healthy contribution volume undermined by review/triage bottlenecks.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale:** 500 issues / 500 PRs and 326 merged/closed PRs in 24h is an order of magnitude beyond any peer. This affords faster triage velocity and a larger contributor funnel.
- **Release discipline:** Only project shipping patch releases on a rolling cadence (v2026.12.3 today), with security-relevant behavior changes (fail-closed allowlists, plugin-install consent gates) documented.
- **Breadth of channels:** WhatsApp, Matrix, Telegram, Signal, voice calls, cloud/AWS workers — the widest surface in the cohort.

**Weaknesses vs. peers:**
- **Stability debt:** The SQLite WAL inode corruption P0 (#207162) and session-wedge (#203134) are data-loss class and have **no fix PR** — a category of risk peers like Hermes are actively refactoring away from.
- **Windows lifecycle** is a persistent weak spot (sleep/resume, scheduled-task boots, repair) with stale P1 issues aging ~3 months.

**Technical approach differences:**
- OpenClaw favors a **monolithic gateway + SQLite state** model, which its P0s suggest is reaching concurrency limits. In contrast, **ZeroClaw is explicitly splitting `zeroclaw-runtime` into smaller crates** (#12697), and **Hermes is refactoring an 858 KB `gateway/run.py` god-file** (#55138). OpenClaw's architecture is the most battle-tested but also the least decomposed.

**Community size comparison:**
- OpenClaw's engagement (e.g., 23 comments on a single P0, 326 PR closures/day) reflects the **largest community by an order of magnitude**. Hermes concentrates its energy in one RFC (#143379, 129 comments); ZeroClaw in a cluster of credential RFCs; QwenPaw in enterprise-integration threads. OpenClaw's community is broader but more fragmented across stability complaints.

---

## 4. Shared Technical Focus Areas

Four cross-cutting requirements emerge across the cohort:

**A. Credential Scoping & Sandbox Boundaries** *(ZeroClaw, OpenClaw, Hermes)*
- **ZeroClaw:** RFC #12422 (operator-managed service credentials without exposing raw secrets), #12373 (write-only WebUI credential management) — explicitly gating downstream tool work.
- **OpenClaw:** PR #212610 (sandboxed agents escaping to host commands via workspace `.git/config`), sandbox grant preservation (#212796, #212816).
- **Hermes:** PR #163848 (delegated MCP turn leases, authorized session adapters, Linux UDS stdio bridge).
- **Shared need:** Agents must act on services *without* the model, chat, or skills ever seeing raw credentials — a production-adoption blocker across all three.

**B. Session/State Integrity** *(OpenClaw, QwenPaw, Hermes, ZeroClaw)*
- **OpenClaw:** SQLite WAL corruption (#207162), session wedging (#203134).
- **QwenPaw:** Transcript store bloat ~30× (#9061: 203 MB → 6.0 GB), history-cursor 400s (#9060, #9071).
- **Hermes:** Child-runtime/session-state conflicts (#70258), profile/project path design flaw (#75308).
- **ZeroClaw:** Failed session-state write leaves session `running` until restart (#12619).
- **Shared need:** Durable, migration-safe session state with correct lifecycle recovery — currently the #1 destabilizer ecosystem-wide.

**C. MCP / Tool-Execution Correctness** *(QwenPaw, ZeroClaw, Hermes)*
- **QwenPaw:** Tool-call-only replies sent as plain text and never executed (#9004); plugin hot-reload invalidating tools mid-turn (#9005).
- **ZeroClaw:** Incomplete terminal responses reported as successful (#9421); MCP tool-description fencing (#12950).
- **Hermes:** MCP `args` YAML parsing breaking all connections (#75093); MCP keepalive RPC-lock bypass (#70218).
- **Shared need:** Reliable tool invocation semantics and MCP config robustness — a silent failure mode that erodes automation trust.

**D. Multi-Channel / Cross-Platform Reliability** *(all active projects)*
- Signal (Hermes #71636), Feishu (#70598), Telegram (#72838, OpenClaw #140085), WhatsApp/Matrix allowlist semantics (OpenClaw v2026.12.3), QQ streaming (QwenPaw #8409).
- **Shared need:** Feature parity and non-silent failure across messaging adapters.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Broadest runtime + channel ops | Memory/compaction provenance | Multi-tenant cloud + creator tooling | Security/identity + runtime crate split |
| **Target users** | Power users, multi-agent ops, cloud workers | Desktop-first power users | Enterprise + Chinese-market channels (Feishu, QQ) | Security-conscious operators, production deploys |
| **Architecture** | Monolithic gateway + SQLite | Desktop canary + gateway lifecycle | Per-chat transcript DB + creator toolkit | Crate-split runtime, daemon-owned state |
| **Standout bet** | Channel breadth (WhatsApp/Matrix/voice/cloud) | Doc-chain substrate RFC (#143379) | Enterprise upstream (#8959), cloud multi-tenancy | Scoped secrets as primary security primitive |
| **Release posture** | Rolling patches | Frequent canary | Beta-gated stabilization | Review-bound, no release today |
| **Governance signal** | Maintainer-driven triage at scale | RFC-led, community co-design | Awaiting maintainer response to enterprise fork | Maintainer decision blockers (#12319) |

**Key differentiator:** **ZeroClaw** is alone in treating *credential scoping as the foundational primitive* that gates all other tool work — a deliberate security-first sequencing. **OpenClaw** differentiates on *breadth of reach*. **Hermes** on *memory/compaction provenance*. **QwenPaw** on *enterprise/cloud multi-tenancy and regional channel support*.

---

## 6. Community Momentum & Maturity

**Activity tiers:**
- **Tier 1 (Hyperactive):** OpenClaw — 500/500, orders of magnitude beyond peers.
- **Tier 2 (High-velocity):** Hermes (50/50), ZeroClaw (20/50 PRs).
- **Tier 3 (Moderate):** QwenPaw (18/40).
- **Tier 4 (Dormant):** IronClaw (0).

**Rapidly iterating:**
- **OpenClaw** — shipping patches and merging 326 PRs/day, but iterating *reactively* on stability.
- **ZeroClaw** — coordinated XL refactor by a single prolific contributor (NiuBlibing, #13063–#13070), high momentum but review-constrained.

**Stabilizing:**
- **Hermes** — explicitly in a *debt-reduction phase*: refactors, duplicate closures, bot-driven auto-fixes, canary cadence. Close/merge ratio (~32%) is healthy and triage is effective.
- **QwenPaw** — mid-beta, triaging regressions rather than closing them out (15 of 18 issues still open).

**Maturity signals:**
- **Hermes** shows the highest *process maturity*: RFC culture, deduplication, auto-fix tooling, and users co-designing conventions (#75909).
- **OpenClaw** shows *operational maturity at scale* but *architectural strain*.
- **ZeroClaw** shows *strategic maturity* (security-first roadmap) but *review-bandwidth immaturity*.
- **QwenPaw** shows *emerging enterprise traction* (#8959 downstream fork awaiting maintainer guidance) but beta-grade stability.

---

## 7. Trend Signals

**For AI agent developers, five actionable trends:**

1. **Credential scoping is the new moat.** ZeroClaw's explicit statement that *downstream tool development is paused until the scoped-secret backend lands* (#12373) signals that the ecosystem now treats "never expose raw credentials to the model" as table-stakes. Developers building integrations should design for secret-reference indirection, not direct credential injection.

2. **Session/state integrity is the #1 destabilizer.** SQLite WAL corruption (OpenClaw), 30× transcript bloat (QwenPaw), and session wedging (multiple projects) collectively indicate that **naive SQLite-backed session stores do not survive production concurrency**. Expect migration toward crate-split runtimes (ZeroClaw #12697) and delta-based state (QwenPaw #9067).

3. **MCP is both the standard and the fragility point.** Across Hermes (#75093, #70218), ZeroClaw (#12950), and QwenPaw (#9004, #9005), MCP/tool-execution correctness bugs are recurring and high-impact. Developers should budget for **MCP config validation, RPC-lock discipline, and tool-description fencing** as first-class concerns.

4. **Multi-channel parity is expected, not optional.** Every active project is investing in channel adapters (WhatsApp, Telegram, Signal, Feishu, QQ, Matrix), and silent adapter failures (Hermes #71636, OpenClaw #140085) are treated as high-severity. **Fail-closed allowlist semantics** (OpenClaw v2026.12.3) are becoming the norm.

5. **Memory provenance/compaction is the next frontier.** Hermes' dominant RFC (#143379, 129 comments) and OpenClaw's memory-provenance UX gap (#205456) both point to an unsolved problem: **how durable agent memory survives compression with provenance intact**. This is the highest-energy unresolved design question in the cohort and a likely source of the next architectural wave.

**Bottom line for decision-makers:** The ecosystem is healthy but in a *trust-hardening trough*. The projects that solve credential scoping, session durability, and MCP reliability first will be positioned to capture production deployments; those carrying unresolved data-loss P0s (notably OpenClaw) risk ceding ground to security-first competitors like ZeroClaw despite superior community scale.

---
*Report compiled from 2026-12-05 community digests. Health scores are comparative analyst judgments, not published project metrics.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-05
**Repository:** [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **high-velocity, healthy maintenance activity** today: 50 issues and 50 PRs were touched in the last 24h, split nearly evenly between open/active and closed/merged (34 open vs. 16 closed on both tracks). A new canary release (`v0.23.6`) shipped on December 4, continuing the project's frequent canary cadence for the Desktop client. The composition of activity is notably maintenance-heavy — refactors, duplicate closures, formatting auto-fixes, and targeted bug fixes — rather than a large feature push, which suggests the team is in a **stabilization and debt-reduction phase** ahead of the next stable cut. One long-running RFC (#143379, 129 comments) continues to dominate community discussion, indicating ongoing architectural debate around agent memory/compression. Overall project health reads as **strong**: high throughput, active bot-assisted triage, and rapid turnaround on regressions.

---

## 2. Releases

**New release: `canary.20261204T064749Z-v0.23.6`** ([release notes](https://github.com/NousResearch/hermes-agent/releases))

- **Channel:** Canary (pre-stable). Not recommended for production users.
- **Release date:** December 04, 2026
- **Contents visible in the digest:** Primarily a **build/artifact release** for Hermes Desktop, with downloadable DMG assets for macOS (Apple Silicon / M-series). The build table (`HERMES_BUILDS_TABLE`) indicates multi-platform desktop artifacts.
- **Breaking changes:** None documented in the provided excerpt.
- **Migration notes:** None required; canary users are expected to update via the standard canary channel.

> ⚠️ Note: The digest data does not include a full changelog body for this release. Treat it as a rolling canary build rather than a feature milestone. No stable-channel release occurred today.

---

## 3. Project Progress

**Merged/Closed PRs (16 total, highlights):**

| PR | Title | Impact |
|---|---|---|
| [#164331](https://github.com/NousResearch/hermes-agent/pull/164331) | Scratch folders holding a future-dated file are pruned again | **Fixed a pruning bug** where future-dated files made scratch folders immortal. Cleanup now works correctly. |
| [#164246](https://github.com/NousResearch/hermes-agent/pull/164246) | Idle chats compact before prompt cache ends | **Compression fix** — gateway now checks cache expiry more frequently than every 5 min, so idle chats compact in time. |
| [#164332](https://github.com/NousResearch/hermes-agent/pull/164332) | Keep on-demand gateways on-demand | **Update-path fix** — on-demand gateways no longer flip to service mode after `hermes update`, and idle gateways no longer report as "down." |
| [#164316](https://github.com/NousResearch/hermes-agent/pull/164316) | Idle on-demand gateway no longer stops backend move | **Migration fix** — resolves a blocker in `gateway migrate --backends --apply`. |
| [#164328](https://github.com/NousResearch/hermes-agent/pull/164328) | `pnpm run fix` auto-fix | Bot-driven JS formatting/lint auto-merge. |

**Theme:** Today's merged work is dominated by **gateway lifecycle correctness** (on-demand vs. service mode, migration, idle handling) and **session/compression hygiene**. Several duplicate bugs were closed (e.g., #64131, #71636, #65949, #72408, #60997), indicating effective deduplication and triage rather than new fixes.

---

## 4. Community Hot Topics

**🔥 #143379 — RFC: The Doc-Chain Substrate's Network — the read, the governance, the compaction** ([link](https://github.com/NousResearch/hermes-agent/issues/143379))
- **129 comments** · Open since 2026-10-23 · Labels: `type/security`, `comp/agent`, `comp/tools`, `tool/file`, `tool/memory`, `P4`, `area/compression`
- **Underlying need:** This is the community's central architectural debate. It concerns how the agent's **durable record survives session compression with provenance intact** — i.e., the agent should re-read its own memory rather than force users to repeat context. The high comment count and long lifespan suggest unresolved design tension between *compaction efficiency* and *provenance/governance*. This is the single most important open design thread in the project.

**#64131 — Background curator `skill_manage` loop reports repeated guard/schema failures** ([link](https://github.com/NousResearch/hermes-agent/issues/64131)) — 9 comments · now **CLOSED**
- Tooling regression in background curator sessions; relevant to skill-authoring reliability.

**#71636 — Signal adapter SSE endpoint doesn't exist in signal-cli-rest-api 0.100** ([link](https://github.com/NousResearch/hermes-agent/issues/71636)) — 7 comments · **CLOSED**
- Upstream breakage in the Signal gateway adapter; incoming messages were never delivered.

**#55138 — Extract Gateway Platform Routing from `gateway/run.py`** ([link](https://github.com/NousResearch/hermes-agent/issues/55138)) — 7 comments · **CLOSED**
- Asks to refactor an **858KB god-file**; emblematic of the project's scaling pains.

**#75909 — `hermes-agent-skill-authoring` lacks classification guidance** ([link](https://github.com/NousResearch/hermes-agent/issues/75909)) — 6 comments · Open
- Skills accumulate "flow logs" (PR numbers, timestamps). Now has **two open PRs addressing it** ([#164368](https://github.com/NousResearch/hermes-agent/pull/164368), [#164370](https://github.com/NousResearch/hermes-agent/pull/164370) — see §6).

**PR #164371 — Codex subscription: -900k large-context choice** ([link](https://github.com/NousResearch/hermes-agent/pull/164371)) — opened today
- Addresses a model-picker gap for GPT-6.2 Sol/Astra and GPT-6.1 Terra on ChatGPT subscriptions.

---

## 5. Bugs & Stability

Ranked by severity (P2 = high, P3 = medium, P4 = low per project labels):

**P2 — High:**
- **#70258** ([link](https://github.com/NousResearch/hermes-agent/issues/70258)) — Completed async delegations leave **real child/blank live TUI runtimes and conflicting session state**. Session-state corruption risk. Open.
- **#75093** ([link](https://github.com/NousResearch/hermes-agent/issues/75093)) — MCP `args` stored as JSON-quoted YAML scalar **breaks all MCP connections**. Config-parsing fragility. Open.
- **#70218** ([link](https://github.com/NousResearch/hermes-agent/issues/70218)) — MCP keepalive probe **bypasses per-server RPC lock**, can interleave with active tool calls. Concurrency hazard. Open.
- **#75308** ([link](https://github.com/NousResearch/hermes-agent/issues/75308)) — `projects_db_path()` returns per-profile path, **breaking `project_list` and `projects.tree`** for non-default profiles. Needs decision. Open.
- **#72838** ([link](https://github.com/NousResearch/hermes-agent/issues/72838)) — Telegram `/new` and `/model` display **global default instead of channel_overrides** (display-only). Open.
- **#72492** ([link](https://github.com/NousResearch/hermes-agent/issues/72492)) — Legacy sidebar "Load more" never appears for multi-profile users. Open.
- **#126748** ([link](https://github.com/NousResearch/hermes-agent/issues/126748)) — **"Operation interrupted: waiting for model response"** hard-interrupts long, actively-working turns on Desktop. `needs-repro`. Open.
- **#16264** ([link](https://github.com/NousResearch/hermes-agent/issues/16264)) — `hermes gateway status` **falsely reports "Running manually"** for systemd user services. Open since April 2026.

**P3 — Medium:**
- **#72270** ([link](https://github.com/NousResearch/hermes-agent/issues/72270)) — SearXNG returns HTTP 400 ~1/3 of the time. `needs-repro`.
- **#70598** ([link](https://github.com/NousResearch/hermes-agent/issues/70598)) — Feishu adapter fails in v0.19.0 (`extra_ua_tags` unsupported by current `lark-oapi`). Upstream cause.
- **#73335** ([link](https://github.com/NousResearch/hermes-agent/issues/73335)) — Kimi runtime not detected on third-party providers (Fireworks AI); fix proposed.
- **#74681** ([link](https://github.com/NousResearch/hermes-agent/issues/74681)) — Teams captions never enabled; `status.json` falsely reports success. Needs decision.

**Closed today (fixes landed):** #64131, #71636, #65949, #72408, #60997, #61981, #51476, #54861, #57809, #57787, #38933, #81543.

> **Fix-PR status:** Several open P2 bugs (#75093, #70218, #75308) do **not yet have linked fix PRs** in this digest — these are the highest-priority follow-ups.

---

## 6. Feature Requests & Roadmap Signals

**Active feature PRs opened/updated today:**

- **#164371 — Codex subscription large-context (-900k) picker entries** ([link](https://github.com/NousResearch/hermes-agent/pull/164371)) — Supports newest GPT-6.x models at full context. *Likely to land next canary.*
- **#164370 — Advisory dated-narration skill-linter rule** ([link](https://github.com/NousResearch/hermes-agent/pull/164370)) & **#164368 — Skill content classification docs** ([link](https://github.com/NousResearch/hermes-agent/pull/164368)) — Directly implement the ask in #75909. *Strong candidate for next release.*
- **#163848 — Delegated MCP: turn leases, authorized session adapters, Linux UDS stdio bridge** ([link](https://github.com/NousResearch/hermes-agent/pull/163848)) — Security/authorization hardening for delegated MCP turns. Larger change; likely staged.
- **#164195 — Desktop compact composer, pin-prompt toggle, prompt-height grip** ([link](https://github.com/NousResearch/hermes-agent/pull/164195)) — UX polish for the redesigned portal shell.
- **#164299 — Inbox empty-state copy clarifies scheduled-result routing** ([link](https://github.com/NousResearch/hermes-agent/pull/164299)).

**Roadmap prediction:** The clearest near-term signals are **(a) skill-authoring governance/content rules**, **(b) desktop composer/UX refinement**, and **(c) MCP authorization hardening**. The long-running doc-chain substrate RFC (#143379) is the most likely source of a *larger architectural* change in a future minor version, though no implementation PR is visible yet.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Session/profile state confusion** is the dominant theme: multi-profile sidebar (#72492), per-profile project paths (#75308), and cross-profile search silently returning zero results (#54861, now closed).
- **Long-turn interruptions on Desktop** (#126748) frustrate users running genuine multi-step agent tasks.
- **Gateway lifecycle ambiguity** — users can't tell if their gateway is running as a service or manually (#16264, #61981).
- **Platform adapter fragility** — Signal (#71636), Feishu (#70598), WeCom (#57787), Telegram (#72838). Cross-platform reliability remains a recurring complaint.
- **Billing/subscription transparency** — #38933 flagged paid users hitting undocumented "upstream quota limits" (now closed).

**Satisfaction / constructive engagement:**
- Users are **actively filing high-quality, detailed bug reports** with reproductions and root-cause analysis (e.g., #60997's env-var leak analysis, #70218's lock analysis), indicating a technically sophisticated and invested community.
- The skill-authoring conversation (#75909) shows users **shaping project conventions**, not just reporting bugs — a maturity signal.

**Net sentiment:** Constructive but with **real friction around profile/session/multi-platform state management**. Fix velocity is high, which mitigates frustration.

---

## 8. Backlog Watch

Long-lived or high-value items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| **#143379** ([link](https://github.com/NousResearch/hermes-agent/issues/143379)) | ~6 weeks, 129 comments | Core architecture RFC on memory/compaction. **Needs a decision or implementation plan** — community energy is concentrated here. |
| **#16264** ([link](https://github.com/NousResearch/hermes-agent/issues/16264)) | **~7 months** (since 2026-04-27) | Gateway status misreports systemd services. Simple fix, long stale. |
| **#55138 / #55136** ([gateway](https://github.com/NousResearch/hermes-agent/issues/55138) / [cli](https://github.com/NousResearch/hermes-agent/issues/55136)) | ~5 months | God-file refactors (858KB `run.py`, 15k-LOC `cli.py`). Closed but recurring debt theme — watch for regression. |
| **#70218 / #75093** ([link](https://github.com/NousResearch/hermes-agent/issues/70218) / [#75093](https://github.com/NousResearch/hermes-agent/issues/75093)) | ~4–5 months | MCP concurrency & config-parsing bugs, **no fix PR yet**. High user impact. |
| **#75308** ([link](https://github.com/NousResearch/hermes-agent/issues/75308)) | ~4 months | Profile/project DB path design flaw; labeled `needs-decision`. |
| **#75909** ([link](https://github.com/NousResearch/hermes-agent/issues/75909)) | ~4 months | Skill-authoring guidance; **now has PRs**, so trending toward resolution. |

---

### Health Snapshot
| Metric | Value | Assessment |
|---|---|---|
| Issues touched (24h) | 50 | Very high |
| PRs touched (24h) | 50 | Very high |
| Close/merge ratio | 16/50 (~32%) | Healthy churn |
| New releases | 1 (canary) | On cadence |
| Dominant risk | Session/profile state, MCP concurrency | Needs maintainer focus |
| Community energy | Concentrated in RFC #143379 | Strategic decision pending |

*Digest generated from GitHub activity data for 2026-12-05. Links point to the public repository.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-05

## 1. Today's Overview

QwenPaw shows **high-velocity development activity**, with 18 issues and 40 PRs updated in the last 24 hours. The project is currently in a **stabilization phase** around the `v2.3.1-beta.2` release cycle, evidenced by a significant cluster of regression reports tied to the new per-chat transcript store and pagination system. Notably, **15 of 18 updated issues remain open**, and several are critical data-integrity and stability bugs (transcript bloat, history cursor 400 errors, tool-call execution failures). The contributor base is active—`xiaoyesoso` and `passionworkeer` dominate PR submissions—but the ratio of new bug reports to merged fixes suggests the team is still triaging rather than closing out the beta. Overall health is **good on throughput, concerning on beta stability**.

---

## 2. Releases

**No new releases in the last 24 hours.**

However, the project is mid-cycle on **v2.3.1-beta.2**, with an active release-duty verification issue ([#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)) tracking platform pass/fail criteria. No breaking-change or migration notes are published today. Users are advised that multiple regressions are being filed against `2.3.1b2`—see Section 5.

---

## 3. Project Progress

**Merged/Closed PRs (10 total today):**

- **[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) [CLOSED]** — `feat(channels): add QQ C2C streaming message support`. Adds streaming replies to the QQ channel plugin via the official stream messages API, mirroring the Feishu plugin. This is a **notable feature completion** for multi-channel parity.
- **[#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066) [CLOSED]** — `docs: refresh the README console chat screenshot`, updating the Quick Start image to v2.3.1b3 across five localized READMEs.

**Open PRs advancing features/fixes:**

- **[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)** — `fix(chats): store agent revisions as shared fields and deltas`. Directly targets the transcript storage bloat reported in [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061). **High-priority fix.**
- **[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)** — `fix(channels): reclaim stale response routes at capacity`, preventing channels from becoming permanently full.
- **[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)** — `fix(providers): retry statusless stream overload errors`, improving resilience against OpenAI-compatible gateways returning 200 + SSE error.
- **[#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)** — `feat(feishu): parse location messages into readable text`, fixing silent drops of Feishu location cards.
- **[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) [Under Review, size/XXL]** — `fix(media): clarify omitted media and preserve tall screenshots`, closing residual gaps from #8785.

A **large batch of small fixes** from `passionworkeer` (PRs [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905), [#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907), [#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909), [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911), [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915), [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917), [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932), [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933), [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)) hardens the `qwenpaw-creator` media toolkit, JSON parsing, and schema coercion paths.

---

## 4. Community Hot Topics

**Most active discussions (by comments and reactions):**

1. **[[#8959] 企业版 Platform-Worker 实现及上游整合建议](https://github.com/agentscope-ai/QwenPaw/issues/8959)** — 5 comments, 👍 2
   - An enterprise team has built a **fully working downstream fork** based on `v2.2.2.post1` and is requesting maintainer review on which changes to upstream. Maintainers need to respond on **extension interfaces** and PR-splitting strategy—this is a strategic conversation about how QwenPaw scales into enterprise deployments.

2. **[[#8521] [CLOSED] [Bug]: 对话中经常出现没有答复内容 + Ctrl+C 复制需多次 + 新版 UI 低效](https://github.com/agentscope-ai/QwenPaw/issues/8521)** — 5 comments
   - A **composite UX complaint** covering empty assistant replies, clipboard friction, and regression in the v2 UI (model switching, responsiveness). Closed, but the underlying UX regressions deserve follow-up.

3. **[[#9004] Tool call with no accompanying text sent as plain text instead of executed](https://github.com/agentscope-ai/QwenPaw/issues/9004)** — 4 comments
   - A **core agent-loop correctness bug**: tool-call-only replies are delivered as raw markup to the channel and never executed. High severity for anyone relying on tool invocation.

4. **[[#9005] Plugin hot-reload makes plugin tools unusable for the rest of the turn](https://github.com/agentscope-ai/QwenPaw/issues/9005)** — 3 comments
   - A **lifecycle correctness bug** ("generation N is no longer active") that breaks plugin tool calls mid-turn after hot-reload.

**Underlying needs:** The community is pushing on three fronts — (a) **enterprise/upstream governance**, (b) **core agent-loop reliability** (tool execution, plugin lifecycle), and (c) **UI/UX parity between old and new console**.

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| 🔴 **Critical** | [[#9061] Transcript store bloats legacy history ~30x](https://github.com/agentscope-ai/QwenPaw/issues/9061) | 203 MB `history.db` → **6.0 GB** across per-chat DBs (single chat 5.7 GB). Data-integrity/migration risk. | ✅ [#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) |
| 🔴 **Critical** | [[#9004] Tool-call-only replies not executed](https://github.com/agentscope-ai/QwenPaw/issues/9004) | Agent tool calls sent as plain text; tool never runs. Breaks agent autonomy. | ❌ |
| 🟠 **High** | [[#9071] 400 "Invalid history cursor" + unbounded FE retry blanks chat pane](https://github.com/agentscope-ai/QwenPaw/issues/9071) | Intermittent blanking of desktop console after send. | ❌ |
| 🟠 **High** | [[#9060] Pagination 400 for legacy message ids; Platform Web App session load failed](https://github.com/agentscope-ai/QwenPaw/issues/9060) | Mobile web app can't open older chats on `2.3.1-beta.2`. | ❌ |
| 🟠 **High** | [[#9005] Plugin hot-reload invalidates tools for current turn](https://github.com/agentscope-ai/QwenPaw/issues/9005) | "generation N is no longer active" — breaks mid-turn tool calls. | ❌ |
| 🟡 **Medium** | [[#9076] Linux default-browser detection misclassifies `kfmclient` as Chromium](https://github.com/agentscope-ai/QwenPaw/issues/9076) | `browser` tool completely unusable on Debian 13/KDE. | ❌ |
| 🟡 **Medium** | [[#9063] Tool card height jumps during execution](https://github.com/agentscope-ai/QwenPaw/issues/9063) | Layout thrash on parallel shell commands; UX regression. | ❌ |
| 🟡 **Medium** | [[#8987] Install script hangs silently on PyPI mirror check](https://github.com/agentscope-ai/QwenPaw/issues/8987) | Blocks first-time installs on some clouds (Tencent CVM). | ❌ |
| 🟢 **Low** | [[#9044] pre-commit mypy fails on Windows (10 arg-type errors)](https://github.com/agentscope-ai/QwenPaw/issues/9044) | Breaks documented Windows contributor workflow. | ❌ |
| 🟢 **Low** | [[#8993] Legacy plugin lifecycle test exceeds subprocess deadline on Windows](https://github.com/agentscope-ai/QwenPaw/issues/8993) | CI flake on Windows. | ✅ [#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) |
| 🟢 **Low** | [[#9002] CLOSED — decision-model slot accepts any provider but resolver hard-whitelists](https://github.com/agentscope-ai/QwenPaw/issues/9002) | Silent fail-closed degradation of JEV approvals. | ❌ (closed) |

**Pattern:** The `2.3.1-beta.2` transcript/pagination rewrite introduced **two critical data/consistency bugs (#9061, #9071/#9060)** that should gate the beta → GA promotion. Tool-execution and plugin-lifecycle bugs (#9004, #9005) predate the beta but remain unpatched.

---

## 6. Feature Requests & Roadmap Signals

1. **[[#9059] 云端方式，多用户云端 QwenPaw](https://github.com/agentscope-ai/QwenPaw/issues/9059)** — Request for a **multi-tenant cloud QwenPaw**. Aligns with the enterprise interest in #8959; likely a roadmap-level question rather than a near-term feature.
2. **[[#9070] Isolate harness-generated files into `.qwenpaw/`](https://github.com/agentscope-ai/QwenPaw/issues/9070)** — Usability: stop polluting project roots with harness artifacts. Low-effort, high-satisfaction candidate for next minor release.
3. **[[#9075] [Docs] Explain avatar/guest identities when attaching to existing CDP browser](https://github.com/agentscope-ai/QwenPaw/issues/9075)** — Documentation gap for `connect_cdp` / `cdp_url`.
4. **[[#6283] CLOSED — Auto-attach current real time to LLM context](https://github.com/agentscope-ai/QwenPaw/issues/6283)** — Long-standing (opened 2026-07) enhancement to prevent date confusion across sessions. Now closed—worth confirming the resolution path.

**Prediction for next version:** Expect `.qwenpaw/` isolation ([#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)), Feishu location parsing ([#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)), and the transcript-store fix ([#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)) to land in `v2.3.1` GA or `v2.3.2`.

---

## 7. User Feedback Summary

**Pain points (verbatim sentiment):**

- **"现在的版本感觉整体反应迟缓"** and **"新版的 UI 显示没有旧版 UI 显示方式高效"** ([#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)) — Users miss the old console; model switching is described as cumbersome and space-wasting. A **UI-toggle request** was explicitly made.
- **"ctrl+C 复制需要按多次才成功"** ([#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)) — Clipboard friction on both Chrome and Edge.
- **"看着很难受"** ([#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)) — Layout jumping during tool execution is explicitly called out as unpleasant.
- **"Installer produces no output and appears to hang indefinitely"** ([#8987](https://github.com/agentscope-ai/QwenPaw/issues/8987)) — Onboarding friction on Tencent CVM.
- **Positive signal:** [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) opens with *"I really enjoy using the QwenPaw harness and am very happy with how it works overall"* — the core value proposition is landing, but surface UX is eroding satisfaction.

**Overall:** Users value the agent harness but are **frustrated by the v2 UI regression and beta-grade stability** in chat history/transcript handling.

---

## 8. Backlog Watch

Items needing maintainer attention:

1. **[[#8959] Enterprise Platform-Worker upstream integration](https://github.com/agentscope-ai/QwenPaw/issues/8959)** — Open since 2026-11-27, 👍 2, 5 comments, **no maintainer response evident**. This is a **high-leverage strategic thread**; a downstream enterprise team is waiting on guidance about extension interfaces and PR splitting. Delay risks forking/divergence.
2. **[[#6283] Auto-attach real time to context](https://github.com/agentscope-ai/QwenPaw/issues/6283)** — Opened **2026-07-20**, closed only on 2026-12-04 after ~4.5 months. Worth verifying the fix shipped and documenting the behavior.
3. **[[#9004] Tool-call-only replies not executed](https://github.com/agentscope-ai/QwenPaw/issues/9004)** — No linked fix PR as of this digest. Core agent-loop correctness; should be triaged into the `v2.3.1` GA gate.
4. **[[#8993] / [#9044] Windows test & mypy backlogs** — Multiple Windows-specific CI/dev-experience issues are accumulating ([#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993), [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044), [#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)). A consolidated **Windows-contributor-experience** pass is advisable.
5. **[[#8934] Under Review, size/XXL — media clarity & tall screenshots](https://github.com/agentscope-ai/QwenPaw/pull/8934)** — Large PR open since 2026-11-26; needs reviewer bandwidth.

---

*Digest generated from GitHub activity data for agentscope-ai/QwenPaw on 2026-12-05. All links point to github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-05

## 1. Today's Overview

ZeroClaw is in a high-velocity development phase: **20 issues and 50 PRs** were updated in the last 24 hours, with only 3 PRs merged/closed and 1 issue closed, indicating a reviewer/bottleneck-heavy period rather than a shipping one. The dominant theme is a **multi-PR refactor effort by NiuBlibing** (#13063–#13070) to unify "native session source" propagation across channels, gateway, RPC, and daemon composition — a coordinated series of XL PRs that shows strong momentum but also carries review risk. Security and identity-access remain the largest cross-cutting workstream (RFC #12422, #12373, #12690, #12447, plus PR #12797 enforcing emergency stop). No releases were cut today.

## 2. Releases

**None.** No new versions were published. Users tracking stability fixes have no upgrade path yet.

## 3. Project Progress

Only **3 PRs/1 issue** closed or merged in the last 24h, so progress is mostly *in-flight* rather than landed:

- **PR #12688 [CLOSED]** — *fix(ci): standardize nextest installation across workflows.* Pins `taiki-e/install-action` v2.90.8 across eight CI jobs, replacing manual download/extraction. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12688)
- **Issue #12802 [CLOSED]** — Status/dashboard reported per-agent memory selector instead of effective backend (sqlite vs PostgreSQL mismatch). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)
- **PR #12797 (open, high-impact)** — Emergency stop (`zeroclaw estop`) is now daemon-owned with state file, OTP-gated `resume`, and gating in cron/SOP/tool dispatch. Phase 1 of #9390. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12797)
- **Refactor series advancing:** #13063 (session execution scoping), #13064 (host session binding), #13065 (shared native session hub), #13067–#13070 (daemon/RPC/gateway/channel propagation). These collectively advance the runtime architecture and interlock with tracker #12697 (splitting `zeroclaw-runtime` into smaller crates).

## 4. Community Hot Topics

| Item | Comments | Why it matters |
|---|---|---|
| **#12422** RFC: Scoped use of operator-managed service credentials | 17 | Highest-engagement RFC. Operators want agents to act on services **without exposing the raw credential** to model, chat, skills, or generic tools. This is the security primitive the whole identity-access roadmap depends on. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) |
| **#11332** Skill review/creation never runs for channel/webhook/gateway turns | 8 | Learning loop only fires for CLI/cron; agent self-improvement is silently disabled for most real deployments. Labeled `risk:high`, `priority:p2`, `status:accepted`. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) |
| **#12373** Write-only WebUI credential management + scoped secret refs | 6 | Includes a maintainer development-dependency map: secret backend/catalog, scoped grants, and tool-permissions UI are the shared foundation, and **downstream tool development is paused** until these land. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) |
| **#9421** Incomplete terminal responses reported as successful | 5 | S1 workflow-blocking bug affecting Anthropic + compatible providers and delegation. In-progress. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) |
| **#12697** Tracker: Split `zeroclaw-runtime` into smaller crates | 4 (1 👍) | Architectural epic; PR #13031 (decouple `external_content` from `sop::types`) already lands a piece of it. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) |

**Analysis:** The community's center of gravity is **credential scoping and agent trust boundaries** — five of the top items revolve around not leaking secrets and not letting agents exceed granted authority. The second cluster is **runtime architecture** (crate splitting, session propagation), driven mainly by one prolific contributor.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status |
|---|---|---|
| **S1 — workflow blocked** | **#9421** Incomplete terminal responses reported as successful (provider/runtime/delegate). [#L](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | `status:in-progress`, `priority:p1`, risk:high — **no fix PR yet** |
| **S2** | **#11332** Skill review/creation skipped on channel/webhook/gateway turns. | `accepted`, no fix PR |
| **S2** | **#12944** `config migrate` keeps both `channels` and `channels_config`; result fails to load. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | New, no fix PR |
| **S2** | **#12619** Failed session-state write leaves session `running` until restart; Stop can't clear it. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | No fix PR |
| **S2** | **#12802** Status/dashboard reports wrong memory backend. | **CLOSED today** ✅ |
| **S3** | **#12746** Chat box doesn't refocus after turn ends post-reconnect. | No fix PR |
| **S3** | **#12958** Live Logs stays empty after failed first page until manual refresh. | No fix PR |
| **S3** | **#12956** Empty skill dir from stopped attempt permanently blocks that skill name (regression from #12845). | No fix PR |

**Notable:** Several open PRs include `risk:high` security hardening (#12950 MCP tool-description fencing, #12986 OIDC refresh hand-off), suggesting proactive defense rather than purely reactive fixes. The **wasmtime security bump (#13066)** addresses 17 RUSTSEC advisories published 2026-12-04, including a critical 9.8 — this should be prioritized for merge.

## 6. Feature Requests & Roadmap Signals

In-flight feature/design proposals, clustered by theme:

- **Credential & integration tooling:** #12690 Remote Files tool with scoped grants; #12447 Wazuh investigation tool with sanitized evidence; #13061 Perplexity as opt-in web search provider (PR).
- **Agent safety/execution:** #12494 RFC per-agent isolated development build runner; #11677 SOP resume tool-authority semantics; #12797 emergency stop enforcement.
- **UX/session management:** #12968 topic summary in session picker; #10285 rename sessions from ZeroCode; #12960 test for reserved plugin names.

**Prediction:** The **credential/secret foundation (#12373, #12422)** is explicitly gating further tool work, so the next shipping wave will most likely be the scoped-secret backend + tool-permissions UI. Integration tools (Remote Files, Wazuh, Perplexity) will follow once that lands. The emergency-stop PR (#12797) is separate and well-scoped — a strong candidate for the next release.

## 7. User Feedback Summary

**Pain points:**
- **Secret exposure fear is the #1 concern.** Operators repeatedly ask for ways to let agents use service credentials without the model/chat/skills ever seeing them (#12422, #12373, #12690, #12447). This is a trust-blocker for production adoption.
- **Broken self-improvement loops** in multi-channel deployments (#11332) — a capability gap, not a crash, but it erodes the value proposition of skill learning.
- **Silent false-success** (#9421) undermines confidence in automation pipelines.
- **Config/session-state fragility** (#12944, #12619, #12956) — small but compounding operational annoyances.

**Satisfaction signals:** High-engagement RFC discussion (17 comments) shows a thoughtful, invested user base willing to co-design. The proactive security PRs and dependency bumps suggest maintainers are responsive to ecosystem risk.

## 8. Backlog Watch

Items needing maintainer attention (aging or high-impact, low recent movement):

- **#9421** (created 2026-07-27, ~4 months old) — S1 blocking bug, `in-progress` but no linked fix PR after 5 comments. Highest-priority stability gap. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9421)
- **#12319** — Maintainer decision required *before* #11847 (native XMPP) merges: accept local `xmpp-parsers` maintenance and 8 duplicate-crate allowances, or request a split. Explicitly blocking. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12319)
- **#11119** — Tracker to implement receiver-discretionary session messaging from RFC #11027; open since 2026-09-25 with only 2 comments. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11119)
- **#10285** — Rename sessions from ZeroCode; open since 2026-08-23, low comment count. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10285)
- **PR #12727** — Docs link percent-decode fix; open since 2026-11-26, awaiting review. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12727)

**Health assessment:** The project is *active but merge-constrained*. A large coordinated refactor (NiuBlibing's session-source series) and a dense security/identity roadmap mean review bandwidth is the limiter, not contribution volume. The main risk is that long-open high-severity items (#9421) and explicit maintainer decision requests (#12319) stall while low-risk PRs accumulate. Recommended focus: clear the #13063–#13070 review queue, land the wasmtime security bump (#13066), and resolve the #12319 merge decision.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*