# OpenClaw Ecosystem Digest 2026-12-09

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-09 05:32 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-09

## 1. Today's Overview

OpenClaw shows very high activity: **500 issues** and **500 PRs** updated in the last 24 hours, with **3 new releases** (v2026.12.5 stable, v2026.12.6-beta.2/beta.3). The project is in an intense release-validation cycle — several P0 release blockers are open around the managed-update/Doctor pipeline, SQLite WAL integrity, and session persistence. Maintainer throughput is strong (215 PRs merged/closed), but the open:closed ratio on issues (348:152) suggests incoming reports are outpacing resolution, especially in session-state, auth-provider, and mobile clients. Overall health is good but the release-blocker backlog and SQLite/state-layer regressions warrant close attention.

---

## 2. Releases

Three releases landed in the window:

**v2026.12.5 (stable)** — [release notes]
- **Gateway certificate renewals keep clients connected.** The Gateway keeps serving its last usable certificate while a replacement chain is not yet valid, expired, or unsuitable for server auth (#212733, #212837, #212941, #213287, #213851, #213953).
- **Migration notes:** No breaking changes called out. Operators using custom/managed TLS chains should verify renewal behavior after upgrade.

**v2026.12.6-beta.2** — [release notes]
- **Keep chats going through a restart.** Preserves acknowledged follow-ups and child-agent results; resumed work stays within the original requester's access (#211352, #212145, #212137; related #211337). Thanks @daniel-lxs, @RomneyDa, @joshavant.

**v2026.12.6-beta.3** — [release notes]
- **More reliable sessions.** Fresh cloud sessions keep their first queued turn; child waits stay closed after the requester finishes; large session lists return complete pages (#214186, #213880, #212095). Authored by @steipete.

> No breaking changes or explicit migration steps are documented in these releases. Beta channel users should note the session-persistence semantics change (restart-safe follow-ups) and validate against their own workflows.

---

## 3. Project Progress

215 PRs were merged/closed today. Notable advances:

- **iOS polish batch** (many by @vyctorbrzezowski): duplicate font work in connection details (#216012), deferred HealthKit setup (#215721), reduced redundant work in Search (#215731, #216357), stopped 100 ms polling while location permission is pending (#215901), preserved reading position when returning to chat (#216062).
- **Error-copy/UX rollout** by @Patrick-Erichsen: clearer Settings/model account notices (#216275), browser & settings errors (#216323), setup/provider checks (#216322), knowledge/memory status (#216321), desktop viewer recovery messages (#216292), toast details removed (#216291).
- **Windows backup reliability**: keep backups working while Codex holds the SQLite maintenance lock (#215985).
- **Skills**: discover `uv` tools after first install (#216489).
- **Exec approvals security**: enforce migrated legacy default-agent policy fields (#215666); use selected profile for approval checks and sockets (#214746).
- **Gateway credentials**: clearer secret-provider failure messages (#214826).
- **Codex**: bundled app-server bumped to 0.175.0 (#216570).
- **Web UI**: keep expanded portal names distinguishable on phones (#216073); preserve scroll position in Systems → Device details (#216368); finish remote Chrome screenshots within deadline (#216555).

---

## 4. Community Hot Topics

Most-commented items (with links):

| Item | Comments | Theme |
|---|---|---|
| [#197083](https://github.com/openclaw/openclaw/issues/197083) — Doctor WAL publication verification leaves 11.3 update partially finalized | 42 | Update/Doctor reliability (P0) |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) — WAL sidecar inode replaced under live Gateway → B-tree corruption + SIGKILL | 26 | SQLite/state integrity (P0, data-loss) |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) — beta update refuses retired `agents.defaults.heartbeat`; removal re-enables heartbeats | 21 | Config migration conflict (P0) |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) — Android notification QoL (session-aware alerts, suppression) | 15 | Mobile UX (proposal only; not pursuing PR) |
| [#187264](https://github.com/openclaw/openclaw/issues/187264) — Caller-scoped, same-conversation scheduling for non-owner channel requests | 13 | Multi-tenant scheduling / security |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) — assistant text before tool call silently dropped on Signal | 13 | Message loss (P1) |
| [#90840](https://github.com/openclaw/openclaw/issues/90840) — subagent raw output delivered to chat instead of parent summary | 10 | Subagent isolation/security |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) — cron rollovers pinned by `usageFamilySessionIds`, disk never reclaimed | 10 | Storage/retention regression |

**Underlying needs:** The community is most exercised about (a) **state-database durability** during updates and under concurrent load, (b) **multi-user / delegated scheduling** where non-owner requesters need scoped persistence, and (c) **message integrity** across channels (Signal, QQBot, Telegram) and subagent boundaries. Several of these are "silent" failures — users only discover them after data or replies are lost, which is driving comment volume.

---

## 5. Bugs & Stability

Ranked by severity (P0 first). Fix PRs noted where linked.

**P0 / Release blockers**
- [#197083](https://github.com/openclaw/openclaw/issues/197083) — Doctor WAL publication verification leaves 11.3 update partially finalized. No fix PR yet.
- [#207162](https://github.com/openclaw/openclaw/issues/207162) — WAL sidecar inode replacement under live Gateway → B-tree corruption + SIGKILL. Needs maintainer review.
- [#200224](https://github.com/openclaw/openclaw/issues/200224) — beta update rejects retired heartbeat config; removing it re-enables heartbeats. Has source repro.
- [#215330](https://github.com/openclaw/openclaw/issues/215330) — Release validation times out on large SQLite inspection copies (fixed 180 s deadline).
- [#213334](https://github.com/openclaw/openclaw/issues/213334) — Update ownership detection fails for npm-global installs migrated to managed releases on Windows (regression).
- [#184773](https://github.com/openclaw/openclaw/issues/184773) — Leftover onboarding gateway holds plugin-lifecycle lease ~4.5 min on first install.
- [#211005](https://github.com/openclaw/openclaw/issues/211005) — Setup accepts local models with context too small for first chat turn.
- [#191010](https://github.com/openclaw/openclaw/issues/191010) — Recovery blocked by malformed shared SQLite state + retained archives.
- [#216472](https://github.com/openclaw/openclaw/issues/216472) — Doctor rejects FTS tables (`SqliteSchemaMismatchError`; hidden FTS5 columns treated as extra). Needs info.

**P1 / High**
- [#101793](https://github.com/openclaw/openclaw/issues/101793) — Signal drops assistant text preceding a tool call (message loss).
- [#90840](https://github.com/openclaw/openclaw/issues/90840) — Subagent raw output leaked to end-user chat (security + message loss).
- [#196219](https://github.com/openclaw/openclaw/issues/196219) — `transcript_events` UNIQUE constraint failure ends finished turns ("couldn't finish this reply") under concurrent writers.
- [#213920](https://github.com/openclaw/openclaw/issues/213920) — acpx native harness hits 360 s reply watchdog; breaks non-ACP fallbacks.
- [#197338](https://github.com/openclaw/openclaw/issues/197338) — Linked Microsoft Teams members lose role authority during `sessions_send` (security).
- [#187972](https://github.com/openclaw/openclaw/issues/187972) — Codex native replay: need preservation-safe pre-relay image budget.
- [#194024](https://github.com/openclaw/openclaw/issues/194024) — Completed `sessions_spawn` children stay pending (`subagent_settle` parent-not-found).
- [#215546](https://github.com/openclaw/openclaw/issues/215546) — (CLOSED) State DB lock never released on Android/Termux.

**Fix PRs already open/merged today:** [#216592](https://github.com/openclaw/openclaw/pull/216592) (Claude CLI replies dropped when a plugin registers `before_agent_run`), [#216555](https://github.com/openclaw/openclaw/pull/216555) (remote Chrome screenshot deadline), [#215985](https://github.com/openclaw/openclaw/pull/215985) (Windows backup vs Codex lock), [#215666](https://github.com/openclaw/openclaw/pull/215666) (exec-approval legacy policy enforcement).

**Pattern:** A disproportionate share of P0s cluster in the **managed-update → Doctor → SQLite** pipeline. This is the project's current stability epicenter.

---

## 6. Feature Requests & Roadmap Signals

- [#214065](https://github.com/openclaw/openclaw/issues/214065) — Offer matching saved secrets when connecting a model/service in Control UI. **Likely near-term** (linked PR open, P0, UX-release-blocker).
- [#216151](https://github.com/openclaw/openclaw/issues/216151) — Let an owner-approved task check browser status on its own follow-up without granting whole-session access. Needs product + security review — **medium-term**.
- [#187264](https://github.com/openclaw/openclaw/issues/187264) — Caller-scoped, same-conversation scheduling for non-owner channel requests. Needs security review — **medium-term**.
- [#143387](https://github.com/openclaw/openclaw/issues/143387) — Android notification QoL. Reporter explicitly **not pursuing implementation** — unlikely soon.
- [#138614](https://github.com/openclaw/openclaw/issues/138614) — iOS hardware keyboard Return/Cmd+Return to send. Low effort, P2 — **plausible** in a polish cycle.
- [#202199](https://github.com/openclaw/openclaw/issues/202199) — Defer remote MCP discovery until a tool is needed in Codex conversations (latency win).
- [#204970](https://github.com/openclaw/openclaw/issues/204970) — `sessions search` cannot reach cold transcripts (retention/search gap).

**Prediction:** The next minor/beta will likely emphasize (1) SecretRef UX in Control UI, (2) session/restart persistence refinements already in 12.6 betas, and (3) scoped-authority fixes for delegated tasks. Larger multi-tenant scheduling changes will need security sign-off and probably ship after 12.6.

---

## 7. User Feedback Summary

**Pain points voiced repeatedly:**
- **Update/Doctor fragility.** Users describe upgrades activating a new core, then failing post-install verification, with `state-migrated-no-rollback` leaving systems in a half-finalized state ([#197083](https://github.com/openclaw/openclaw/issues/197083), [#213334](https://github.com/openclaw/openclaw/issues/213334), [#215330](https://github.com/openclaw/openclaw/issues/215330)).
- **Silent data/message loss.** Signal text before tool calls dropped ([#101793](https://github.com/openclaw/openclaw/issues/101793)); subagent output leaked to end users ([#90840](https://github.com/openclaw/openclaw/issues/90840)); generic "couldn't finish this reply" with no logged cause ([#199411](https://github.com/openclaw/openclaw/issues/199411)).
- **SQLite/state corruption under load.** Production ext4 WAL inode replacement caused B-tree corruption and SIGKILL ([#207162](https://github.com/openclaw/openclaw/issues/207162)); 3 GB agent DBs hold writes 6–12 s ([#208896](https://github.com/openclaw/openclaw/issues/208896)).
- **Mobile friction.** iOS keyboard re-opening on third-party keyboard collapse ([#216520](https://github.com/openclaw/openclaw/issues/216520)); Android model-refresh banner with no Refresh action ([#213419](https://github.com/openclaw/openclaw/issues/213419)).

**Satisfaction signals:** Fast maintainer triage (many items updated same-day), a steady stream of small UX/clarity PRs, and active iOS/web polish show responsiveness. Dissatisfaction concentrates on **reliability of the upgrade path** and **unobservable failures** (drops with no diagnostics).

---

## 8. Backlog Watch

Long-unanswered or high-value items needing maintainer attention:

- [#101793](https://github.com/openclaw/openclaw/issues/101793) (created 2026-07-07) — Signal message loss, P1, diamond-lobster rating, still open with fix-shape-clear but no new fix PR.
- [#90840](https://github.com/openclaw/openclaw/issues/90840) (created 2026-06-06) — Subagent output leak, P1, security + message loss; needs product and security review.
- [#138614](https://github.com/openclaw/openclaw/issues/138614) (created 2026-09-04) — iOS hardware keyboard send; low effort, still open.
- [#184773](https://github.com/openclaw/openclaw/issues/184773) (created 2026-10-26) — First-install lease deadlock; P0 release blocker, no fix PR.
- [#191010](https://github.com/openclaw/openclaw/issues/191010) (created 2026-11-02) — Malformed shared SQLite state blocks recovery; P0, no new fix PR.
- [#215381](https://github.com/openclaw/openclaw/pull/215381) — Large XL refactor removing "Dreaming" from stock OpenClaw; open, cross-cutting (memory, codex, mobile), needs careful review.

**Recommendation:** Prioritize a coordinated "managed-update + SQLite integrity" workstream — it accounts for the majority of P0s and the highest-comment issues. The subagent-isolation and delegated-authority items (#90840, #197338, #216151) form a second cluster that would benefit from a single security review pass.

---

*Digest generated from GitHub activity data for 2026-12-09. Issue/PR counts reflect items updated in the last 24 hours; top-50/top-30 lists are ranked by comment count as provided.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant & Agent Open-Source Ecosystem
**Date:** 2026-12-09
**Projects Analyzed:** OpenClaw, Hermes Agent, QwenPaw, ZeroClaw (IronClaw: inactive)

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source ecosystem is in a **high-velocity hardening phase**, characterized by intense release-validation cycles, data-integrity concerns, and multi-channel/multi-tenant production deployments. Across the four active projects, we observe **150 issues and 150 PRs touched in a single 24-hour window**, with three of four projects shipping or preparing releases (OpenClaw v2026.12.5 stable + two betas, Hermes Agent v1.0.0 "Olympus," ZeroClaw v0.9.1 backport train) and one (QwenPaw) in a pre-release hardening phase. A dominant cross-project theme is **reliability of stateful infrastructure** — SQLite/WAL integrity, session persistence, migration fragility, and queue/observability gaps — rather than raw model capability. Security concerns (credential scoping, subagent isolation, shell policy) and **observability of async agent work** are the second and third strongest signals respectively.

---

## 2. Activity Comparison

| Project | Issues (24h touched) | PRs (24h touched) | Release Status | Health Score | Notes |
|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | ✅ 3 releases (v2026.12.5 stable, 12.6-beta.2/.3) | 🟢 Strong but stressed | P0 release blockers in Doctor/SQLite pipeline; 348 open vs 152 closed issues |
| **Hermes Agent** | 50 | 50 | ✅ v1.0.0 "Olympus" (waived CI) | 🟡 Milestone-launching but flaky | e2e test-harness red; launch-blocker bug cluster |
| **QwenPaw** | 27 | 50 | ⚪ None (pre-release hardening) | 🟡 Active but bug-burdened | 15 open issues / 36 open PRs; no stable cut despite many fixes |
| **ZeroClaw** | 33 | 50 | ⚪ None (v0.9.1 backports in flight) | 🟢 Solid but pre-release | Technical-debt reduction; backport discipline visible |
| **IronClaw** | 0 | 0 | — | ⚫ Inactive | No activity in 24h window |

**Score rationale:** 🟢 = high throughput + active releases + manageable backlog · 🟡 = high activity undermined by unresolved P0/launch blockers or missing release consolidation · ⚫ = no activity.

---

## 3. OpenClaw's Position

**Scale advantage.** OpenClaw operates at an order of magnitude larger volume than peers — **500 issues/PRs touched daily** vs Hermes (50/50), QwenPaw (27/50), and ZeroClaw (33/50). Its 215 PRs merged/closed in 24h exceeds the entire lifetime daily throughput of the other three combined, indicating a mature maintainer pipeline and a much larger contributor base.

**Release cadence advantage.** OpenClaw is the only project running a **dual-track stable + beta channel** with formal release notes, migration notes, and rollback semantics — a level of release engineering the others have not yet reached (Hermes waived its CI, QwenPaw/ZeroClaw have no recent cuts).

**Technical approach differences.**
- **Managed-update + Doctor pipeline** is OpenClaw's signature — and its current epicenter of P0s (#197083, #207162, #216472). No peer has an equivalent self-healing/managed-update layer at this sophistication.
- **Gateway cert-renewal continuity** (v2026.12.5) is unique among the four — the others rely on external TLS termination.
- **Session-restart persistence semantics** (12.6 betas) place OpenClaw ahead of Hermes/QwenPaw on durable-session guarantees.

**Community size comparison.** OpenClaw's issue comment volumes (top topic #197083 at 42 comments) dwarf peers' (Hermes top at 9, ZeroClaw top at 19). Its ecosystem includes a distinct **mobile client track** (iOS polish batch, Android QoL) that none of the others maintain at comparable depth.

**Principal risk.** OpenClaw's **348:152 issue open:closed ratio** and clustering of P0s in the SQLite/update pipeline signal that scale is currently outpacing triage — the same structural weakness peers face, magnified.

---

## 4. Shared Technical Focus Areas

Five requirements emerge across multiple projects, ranked by cross-project frequency:

### 4.1 State-Database & Session Durability
- **OpenClaw:** WAL sidecar inode replacement → B-tree corruption (#207162); Doctor WAL publication failures (#197083); `transcript_events` UNIQUE constraint failures (#196219).
- **Hermes:** Gateway event loop blocked by synchronous SQLite (#166234, closed); persistence handle used after close (#166557).
- **QwenPaw:** Transcript-store handle leak on failed recovery (#9136); discarded history after transient read failure (#9156).
- **ZeroClaw:** `migrate openclaw` strands memory under `default` agent (#13172).

**Need:** Crash-safe, migration-safe, concurrency-safe local state — the single most common cross-project failure class.

### 4.2 Queue / Async-Work Observability
- **Hermes:** Session admission FIFO permanently un-drainable (#166476); queue depth API request (#28555, ~7 months old).
- **QwenPaw:** Failed channel delivery drops queued requests (#9137); cancelled ops strand memory writes (#9138).
- **OpenClaw:** Cron rollovers pinned, disk never reclaimed (#179698).

**Need:** Users are "flying blind" on agent queue state — a status API + deadlock-free admission is requested in three of four projects.

### 4.3 Credential & Authority Scoping
- **OpenClaw:** SecretRef UX in Control UI (#214065, P0); caller-scoped scheduling for non-owner requests (#187264); linked Teams members losing role authority (#197338).
- **ZeroClaw:** RFC on operator-managed service credentials — *19 comments, most active item* (#12422).
- **OpenClaw/QwenPaw:** Subagent output leak (#90840) / per-agent model scope (#8893).

**Need:** Never expose raw credentials to models; enforce caller-scoped, delegated authority in multi-tenant and subagent scenarios.

### 4.4 Config Migration & Inert-Key Trust Gap
- **ZeroClaw:** Inert `context_compression.*` keys (#10781); silent `sop.max_concurrent_total` override (#9902); migration losing channels (#13152).
- **OpenClaw:** Retired `agents.defaults.heartbeat` breaks beta update (#200224).
- **QwenPaw:** Global vs per-agent model scope confusion (#8893).

**Need:** Config values that silently do nothing (or break upgrades) erode trust — a process gap from refactors that ship without cleaning their config surface.

### 4.5 Multi-Channel Message Integrity
- **OpenClaw:** Signal drops pre-tool-call text (#101793); subagent raw output leaks to chat (#90840).
- **QwenPaw:** Feishu 14-minute outage after rotation (#8991); channel errors cancelling turns (#9098).
- **Hermes:** Telegram single-message streaming (#166634), Feishu `::followup` handling.

**Need:** Long-lived enterprise channel connections (Feishu, Signal, Telegram, Teams) require rotation-resilient reconnection and turn-preserving error isolation.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Managed-update reliability, multi-channel/mobile breadth | Desktop 1.0 shell, gateway + plugin catalog | Enterprise Hub, containerized multi-tenant | Security hardening, technical-debt cleanup |
| **Target users** | Broad consumer + power users, mobile-first | Individual desktop users, self-hosters | Enterprises, team-shared runtimes | Security-conscious operators |
| **Architecture signature** | Managed Doctor pipeline, WAL/SQLite, Gateway cert continuity | Desktop shell + gateway + memory providers | Hub-in-container, agent-scoped runtime | SOP/goal-mode engine, plugin verification |
| **Release engineering** | Stable + beta dual-track | Single milestone cut (CI waived) | No recent cut | Backport-stabilizing v0.9.1 |
| **Differentiator** | Scale, release discipline, mobile polish | 1.0 milestone, ACP/streaming | Enterprise Runtime-separation track | S0 security fixes, credential scoping RFC |
| **Weakest area** | Update/SQLite P0 backlog | 1.0 launch-readiness (flaky first-run) | No stable cut; stale PR backlog | Dead-config debt; unpatched security bugs |

**Key divergence:** OpenClaw invests in *infrastructure resilience* (Doctor, WAL); Hermes bets on *1.0 desktop experience*; QwenPaw pushes *enterprise multi-tenancy* (#9143 remote tool execution, #9130 team Runtime); ZeroClaw prioritizes *security posture and debt reduction* (S0 fix, secret-path hardening, Lucid retirement).

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — Hyper-scale iterating (OpenClaw):** 500/500 daily touches, multiple releases, mature mobile/web contributor sub-communities. Iterating fast; risk of triage debt.
- **Tier 2 — Milestone-launching (Hermes, QwenPaw, ZeroClaw):** 27–50 issues, 50 PRs daily. All are in consolidation windows:
  - **Hermes** is *launching* (v1.0.0) but *stabilizing* — flaky first-run and deadlocks undercut the milestone.
  - **QwenPaw** is *hardening* — heavy bug inflow from a single systematic beta-tester (`0204zll`) signals pre-stable QA, but the absence of a cut delays consolidation.
  - **ZeroClaw** is *stabilizing* — backport train (#13157/#13158/#13160) and debt cleanup indicate release-prep discipline.
- **Tier 4 — Inactive (IronClaw):** No activity; ecosystem relevance declining.

**Maturity indicators:**
- **Most mature release process:** OpenClaw (formal migration notes, rollback semantics).
- **Most mature QA signals:** QwenPaw (systematic cancellation/transient-failure probing — 9 open bugs from one reporter) and ZeroClaw (S0 fixes landing same-day, GHSA backports).
- **Least mature release hygiene:** Hermes (CI waived at 1.0 milestone — a notable red flag for a semver-major cut).

---

## 7. Trend Signals

Extracted from community feedback across all four projects, ranked by signal strength:

### 7.1 "Silent Failure" Intolerance Is the Top User Grievance
Users repeatedly report *unobservable* failures — dropped messages, generic "couldn't finish this reply," inert config keys, discarded history. **Actionable for developers:** invest in per-turn diagnostics, structured error budgets, and explicit "config applied / not applied" feedback. Silent failures are the ecosystem's #1 trust-eroder.

### 7.2 Stateful Infrastructure Is Now the Critical Path
SQLite/WAL integrity, session persistence, and migration safety dominate P0 backlogs across every active project. **Implication:** the competitive frontier has shifted from *model quality* to *state-layer reliability*. Developers should treat local state as a first-class subsystem with crash-recovery, concurrency, and migration test suites — not an implementation detail.

### 7.3 Delegated Authority & Secret Isolation Are Rising Security Priorities
ZeroClaw's credential-scoping RFC (19 comments), OpenClaw's caller-scoped scheduling and subagent-leak issues, and QwenPaw's agent-scoped model requests all converge on one principle: **agents must act on behalf of users without ever seeing the raw credential or escalating authority.** Developers should design capability-delegation primitives early — retrofitting isolation is expensive.

### 7.4 Async-Work Observability Is an Unmet, Repeatedly-Requested Need
Queue-status APIs (#28555, ~7 months old), admission-deadlock fixes (#166476), and cancellation-desync bugs (#9135) show the ecosystem lacks standard patterns for exposing agent queue state. **Opportunity:** a reusable, cross-project "agent queue observability" surface (depth, status, cancellation semantics) is a clear white space.

### 7.5 Cost Governance Is Emerging as a First-Class Concern
Cron budget caps (#23419), per-model cron selection (#7762), and cron-burning-credits anxiety reflect that agentic *dispatch volume* is now a material cost driver. Developers should offer per-task model routing and explicit spend/consent controls before self-hosters experience bill shock.

### 7.6 Multi-Tenant & Enterprise Deployment Is the Next Maturity Frontier
QwenPaw's Runtime-separation track (#9143/#9130), OpenClaw's delegated-scheduling and Teams-authority issues, and Hermes' multi-profile gateway bugs all signal a shift from single-user tools to **shared, Hub-managed, multi-agent deployments.** Security review capacity — not feature velocity — is the gating constraint.

### 7.7 Containerization & Platform Parity Remain Practical Blockers
QwenPaw's Docker Hub probe failure (#8359, 7 weeks stale), ZeroClaw's macOS secret-path gap (#12139), and Hermes' recurring Windows WinError 32/5 issues show that **deployment ergonomics on non-default platforms still block adoption.** For developers: container-first, cross-platform defaults are table stakes, not polish.

---

## Bottom Line for Technical Decision-Makers

- **For enterprise pilots:** ZeroClaw and QwenPaw offer the strongest security/enterprise signals (credential scoping, Hub runtime); both need to ship a stable cut before production commitment.
- **For consumer/broad deployment:** OpenClaw offers the most mature release engineering and mobile breadth — but validate the managed-update path against the open SQLite P0 cluster.
- **For desktop/self-hosted individual users:** Hermes 1.0 offers the richest native experience, but the waived-CI launch and first-run deadlocks warrant a staging trial first.
- **For all adopters:** prioritize projects with *landed* state-integrity fixes, not announced ones — the ecosystem's shared weakness is the stateful infrastructure layer, and remediation maturity is the best predictor of long-term reliability.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-09
**Repository:** [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent is shipping its **v1.0.0 "Olympus Release"** today, marking a major milestone for the project. Activity is very high: 50 issues and 50 PRs were touched in the last 24 hours, with a healthy 20% closure rate on issues and 24% on PRs. However, the release was published with a **waived CI test** (the e2e test-harness is red), and the issue tracker shows a cluster of **P2 bugs on Desktop 1.0** — particularly around first-launch failures on restricted networks, session/queue deadlocks, and multi-profile gateway edge cases. Overall project velocity is strong, but the 1.0 launch is exposing integration friction between the newly redesigned Desktop shell, the gateway, and plugin catalog.

---

## 2. Releases

### v1.0.0 — The Olympus Release 🏛️
- **Published with a waived test.** The `Full CI pipeline / Python tests / e2e` job is red; maintainers state the "product path is verified."
- **Known test-harness reds (not product regressions):**
  - Core Gemini e2e expected the provider that moved to the `google` plugin (removed in #166103).
  - One-off meta-ai catalog-refresh egress flake (#166114).
  - Windows x64 in-app update path (message truncated in source data).
- **Migration note:** The Gemini provider relocation to the `google` plugin is a **behavioral/config change** users on the old path should verify. No formal breaking-change notes were published in the truncated release body — treat this release as **semver-major with unverified test coverage** and test in a staging profile before rolling out broadly.

---

## 3. Project Progress

**Merged/Closed PRs today (12 total, selected highlights):**
- [#106280](https://github.com/NousResearch/hermes-agent/pull/106280) — `fix(footguns)`: extend Windows UTF-8 footgun linter to multiline/chained `read_text`/`write_text` (closed).
- [#108898](https://github.com/NousResearch/hermes-agent/pull/108898) — `fix(desktop)`: honour injected path flavor + stop leaking git child handles on Windows (closed).
- [#95406](https://github.com/NousResearch/hermes-agent/pull/95406) — `fix(session_search)`: recover from invalid scroll anchor instead of hard-failing (closed).
- [#95409](https://github.com/NousResearch/hermes-agent/pull/95409) — `fix(desktop)`: namespace colliding tool ids during transcript backfill (closed).
- [#110439](https://github.com/NousResearch/hermes-agent/pull/110439) / [#123603](https://github.com/NousResearch/hermes-agent/pull/123603) — Feishu `::followup` directive handling (strip + render as cards) (closed).
- [#110646](https://github.com/NousResearch/hermes-agent/pull/110646) — `fix(preview)`: open `file:` URL targets on Windows (closed).
- [#99456](https://github.com/NousResearch/hermes-agent/pull/99456) — `test(compression)`: deterministic progress timing (closed).

**Notable open PRs advancing features:**
- [#166633](https://github.com/NousResearch/hermes-agent/pull/166633) (teknium1) — Stop button now actually halts `/goal` runs.
- [#166634](https://github.com/NousResearch/hermes-agent/pull/166634) / [#110611](https://github.com/NousResearch/hermes-agent/pull/110611) — Telegram single-message streaming + Bot API 10.3 extras (opt-in).
- [#160339](https://github.com/NousResearch/hermes-agent/pull/160339) — Mid-turn background notices + `/goal` judge respecting Stop.
- [#24304](https://github.com/NousResearch/hermes-agent/pull/24304) — Diff-aware tool preview truncation.

---

## 4. Community Hot Topics

| Item | Comments | 👍 | Link |
|---|---|---|---|
| #33512 Korean (한국어) Desktop UI support | 9 | 1 | [Issue](https://github.com/NousResearch/hermes-agent/issues/33512) |
| #166476 Session admission FIFO permanently un-drainable | 6 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/166476) |
| #28555 Expose queue depth/status API for `busy_input_mode` | 6 | 1 | [Issue](https://github.com/NousResearch/hermes-agent/issues/28555) |
| #136223 Windows plugin update fails (WinError 32) | 6 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/136223) |
| #118486 Hardcoded `codex_app_server` 600s timeout | 5 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/118486) |
| #88209 Desktop: manage project folders (currently add-only) | 5 | 3 | [Issue](https://github.com/NousResearch/hermes-agent/issues/88209) |

**Underlying needs:**
- **Observability of async work** — #28555 and #166476 both reflect users flying blind on queue state; a queue depth/status API is repeatedly requested.
- **Configurability** — hardcoded timeouts (#118486) and opaque admission limits frustrate power users running long agentic turns.
- **i18n demand** — Korean support (#33512) is the top comment thread, signaling an active non-English user base not yet served.
- **Windows polish** — recurring WinError 32/5 themes suggest Windows remains a second-class platform.

---

## 5. Bugs & Stability

**Severity-ranked (P2 unless noted):**

1. **[#166476](https://github.com/NousResearch/hermes-agent/issues/166476) — Session admission FIFO deadlock (P2).** 32/32 queue permanently full on an idle chat; survives restarts. *No fix PR yet.* **Highest severity today.**
2. **[#166635](https://github.com/NousResearch/hermes-agent/issues/166635) — Desktop 1.0 first launch fails on restricted networks (P2).** Default-plugin git clone times out at 120s, blowing the backend-connect deadline. **Directly affects new 1.0 installs.** *No fix PR yet.*
3. **[#166234](https://github.com/NousResearch/hermes-agent/issues/166234) — Gateway event loop blocks on synchronous SQLite (CLOSED).** Kanban workers die en masse. *Closed — verify fix landed.*
4. **[#166557](https://github.com/NousResearch/hermes-agent/issues/166557) — Persistence handle used after close (P2).** Gateway restart → `RuntimeError` on `session.list`. *No fix PR yet.*
5. **[#161152](https://github.com/NousResearch/hermes-agent/issues/161152) — ACP shows final reply twice with `show_reasoning: true` (P2).**
6. **[#166220](https://github.com/NousResearch/hermes-agent/issues/166220) — Azure Foundry `APIConnectionError` on Windows (P2).** Direct streaming works; Hermes path fails.
7. **[#166448](https://github.com/NousResearch/hermes-agent/issues/166448) — Desktop transcript media black over SSH gateway (P2).** `hermes-media://remote` 401s.
8. **[#166435](https://github.com/NousResearch/hermes-agent/issues/166435) — In-flight replies collapse on background-process re-entry (P2).**
9. **[#147035](https://github.com/NousResearch/hermes-agent/issues/147035) — Memory-provider OAuth 500 on multiplexed gateway (P2).**
10. **[#158652](https://github.com/NousResearch/hermes-agent/issues/158652) — `sessions prune` deletes all rows despite message-count filter (P2).** Potential **data-loss** bug.

*Closed today (fixed):* #166618, #166617, #166615, #166135, #166234, #166576.

---

## 6. Feature Requests & Roadmap Signals

**Likely candidates for the next minor release (1.0.x / 1.1):**
- **Queue observability API** ([#28555](https://github.com/NousResearch/hermes-agent/issues/28555)) — high demand, low-risk surface addition; pairs naturally with the #166476 deadlock fix.
- **Korean i18n** ([#33512](https://github.com/NousResearch/hermes-agent/issues/33512)) — top-engaged request; i18n infrastructure already exists.
- **Project folder management in Desktop** ([#88209](https://github.com/NousResearch/hermes-agent/issues/88209)) — 3 👍, straightforward UX gap.
- **Plugin hook for context usage / compression threshold** ([#166638](https://github.com/NousResearch/hermes-agent/issues/166638)) — new today, aligns with compression work already in-flight.
- **Cron budget caps / consent** ([#23419](https://github.com/NousResearch/hermes-agent/issues/23419)) — cost-governance theme gaining traction as agentic dispatches grow.
- **Telegram single-message streaming** ([#166634](https://github.com/NousResearch/hermes-agent/pull/166634)) — already has an open PR; strong candidate to merge.

**Longer-horizon signals:** Mobile/Android gateway client contribution interest ([#152006](https://github.com/NousResearch/hermes-agent/issues/152006)), and Desktop redesign pane-consistency requests (#166631, #166630).

---

## 7. User Feedback Summary

**Pain points (verbatim themes):**
- *"New chat takes ~20s"* — [#166416](https://github.com/NousResearch/hermes-agent/issues/166416): `commands.catalog` rebuilds the entire slash palette inline per profile+workspace. A **perceived-performance regression** on cold start.
- *"First launch fails… background service didn't answer in time"* — [#166635](https://github.com/NousResearch/hermes-agent/issues/166635): corporate/firewalled users **cannot complete first run at all** on 1.0.
- *"queue_full forever on an idle chat"* — [#166476](https://github.com/NousResearch/hermes-agent/issues/166476): experienced users losing trust in session reliability.
- *"cron jobs burn provider credits without consent"* — [#23419](https://github.com/NousResearch/hermes-agent/issues/23419): cost anxiety from self-hosters.
- *"plugin update fails on Windows"* — [#136223](https://github.com/NousResearch/hermes-agent/issues/136223): plugin ecosystem blocked on Windows.

**Satisfaction signals:** Users are actively filing *well-instrumented* bugs (state.db measurements, code_sha references, repro steps), indicating a technical, committed community. The willingness to contribute (Android client, catalog plugins) shows ecosystem buy-in. Dissatisfaction centers on **1.0 launch readiness** — flaky first-run, deadlocks, and the waived CI test are eroding confidence precisely at the milestone moment.

---

## 8. Backlog Watch

Long-lived or high-impact items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#33512](https://github.com/NousResearch/hermes-agent/issues/33512) Korean UI | ~6.5 months | Top-engagement issue, still open; i18n debt. |
| [#28555](https://github.com/NousResearch/hermes-agent/issues/28555) Queue status API | ~7 months | Blocks #166476 diagnosis and user trust. |
| [#23419](https://github.com/NousResearch/hermes-agent/issues/23419) Cron budget caps | ~7 months | Cost-safety gap with no owner visible. |
| [#136223](https://github.com/NousResearch/hermes-agent/issues/136223) Windows plugin update | ~2 months | Blocks plugin ecosystem on a major OS. |
| [#118486](https://github.com/NousResearch/hermes-agent/issues/118486) Hardcoded 600s timeout | ~2.5 months | Simple config surface, repeated user ask. |
| [#24304](https://github.com/NousResearch/hermes-agent/pull/24304) Diff-aware truncation PR | ~7 months open | Ready-looking fix (rebased), no merge. |
| [#152006](https://github.com/NousResearch/hermes-agent/issues/152006) Mobile/Android contribution | ~1 month | Offers free labor; needs a maintainer response. |

**Maintainer action recommended:** Triage the **1.0 launch-blocker cluster** (#166476, #166635, #166557) first — these directly undermine the milestone — then close the loop on the long-tail config/i18n requests to convert community goodwill into shipped value.

---

*Generated from GitHub activity data for 2026-12-09. Counts and links reflect the provided snapshot; some release-body and PR-comment fields were truncated in source.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-09

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 27 issues and 50 PRs touched in the last 24 hours, but no new release. The issue mix is heavily skewed toward **backend/data-integrity bugs** (many filed by repeat reporter `0204zll` against `2.3.1b3`), suggesting the team is in a hardening phase after a recent beta cut. 12 issues and 14 PRs were closed today, indicating healthy throughput, though 15 issues and 36 PRs remain open — a growing review backlog. Community contributions from first-time contributors (`K-3-LT`, `yan-debuger`) and a large website refactor PR (#9110) signal an engaged external ecosystem. Overall: **stable but bug-burdened**, with no release shipped to consolidate the many pending fixes.

## 2. Releases

No new releases in the last 24 hours.

## 3. Project Progress

**Merged/Closed PRs today — notable fixes landed:**

- **#9109 [CLOSED]** `fix(channels): isolate channel delivery errors from agent runtime` — a size/XXL fix ensuring channel failures (`CHANNEL_NOT_CONNECTED`, `MEDIA_FILE_NOT_FOUND`) no longer cancel agent turns. Addresses #9098. This is a significant stability win. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9109)
- **#9142 [CLOSED]** `fix(chats): close the transcript store when recovery fails` — closes the SQLite handle leaked on failed orphan-turn recovery (fixes #9136). [Link](https://github.com/agentscope-ai/QwenPaw/pull/9142)
- **#9092 / #9155 [CLOSED]** Console tool-card header jitter fixes (two competing PRs for #9063) — UI polish resolved. [#9092](https://github.com/agentscope-ai/QwenPaw/pull/9092) | [#9155](https://github.com/agentscope-ai/QwenPaw/pull/9155)

**Closed Issues resolved:** #8629 (media re-send / misleading "Image loaded" text), #8893 (agent-scoped model settings), #8867 (ReMeLight memory fallback race), #9076 (Linux browser probe misdetection), #8058 (`prompt_cache_key` rejection), #9044 (Windows mypy gate), #9098, #9063.

**In-flight:** The 11-PR `passionworkeer` series (video_memory / creator-plugin JSON and schema robustness) all remain open since late November — a **review bottleneck** worth flagging.

## 4. Community Hot Topics

Ranked by comment count and engagement:

1. **#8629** — Oversized historical image re-sent on every model call (4 comments) — the most-discussed issue; closely tracked, now closed. [Link](https://github.com/agentscope-ai/QwenPaw/issues/8629)
2. **#8359** — Hub-in-container Docker readiness probe hardcodes `127.0.0.1` (3 comments, **still OPEN since Oct 21**) — a deployment blocker for containerized Hub users. [Link](https://github.com/agentscope-ai/QwenPaw/issues/8359)
3. **#8893** — Console model settings have no agent scope (3 comments, closed) — reflects recurring confusion around per-agent vs global config. [Link](https://github.com/agentscope-ai/QwenPaw/issues/8893)
4. **#8867** — Memory backend silent fallback to ReMeLight on startup race (3 comments, closed). [Link](https://github.com/agentscope-ai/QwenPaw/issues/8867)
5. **#8991** — Feishu channel lost connection after server-side rotation, 14-minute outage (2 comments, closed). [Link](https://github.com/agentscope-ai/QwenPaw/issues/8991)

**Underlying needs:** Users are pushing QwenPaw into **production-like, containerized, multi-channel deployments** (Docker Hub, Feishu enterprise, shared team runtimes), and the pain points cluster around **resilience of long-lived connections and startup ordering**. The enterprise-oriented proposals #9143 (remote tool execution) and #9130 (team-shared Runtime) show growing demand for Hub-managed multi-tenant deployments.

## 5. Bugs & Stability

Ranked by severity:

**Critical / data-loss class:**
- **#9156 [OPEN]** — Inbox update can discard existing history after a transient read failure (treats unreadable history as empty). No fix PR. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9156)
- **#9139 [OPEN]** — Transient read error can erase saved token-usage history on shutdown. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9139)
- **#9137 [OPEN]** — Failed channel delivery drops later queued requests for the same session. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9137)

**High:**
- **#9125 [OPEN]** — `StreamIdleTimeoutError` after partial output terminates turn; 30s idle watchdog does not retry. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9125)
- **#9136 [CLOSED]** — Orphan-turn recovery leaves SQLite connection open — **fix PR #9142 merged today**. ✅
- **#8359 [OPEN, stale]** — Docker Hub readiness probe fails in-container (`Errno 111`). No fix PR; open ~7 weeks. [Link](https://github.com/agentscope-ai/QwenPaw/issues/8359)

**Medium:**
- **#9150 / #9148 [OPEN]** — `read_file` off-by-one on trailing newline; re-truncation hint skips line content. **Fix PRs #9151 and #9149 are open** (first-time contributor). [Links: issue](https://github.com/agentscope-ai/QwenPaw/issues/9150) | [PR](https://github.com/agentscope-ai/QwenPaw/pull/9151)
- **#9140 [OPEN]** — Cancelled-before-dispatch call still consumes per-minute quota. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9140)
- **#9138 [OPEN]** — Cancelled backend op strands subsequent auto-memory writes. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9138)
- **#9135 [OPEN]** — Cancelling cron registration desyncs scheduler vs `jobs.json`. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9135)

**Note:** Nine of the open bugs above come from a single reporter (`0204zll`) systematically probing **cancellation and transient-failure paths** against `2.3.1b3`. This is high-quality QA but indicates the beta's error-handling layer needs a focused audit before stable release. Only #9136 has a landed fix so far.

## 6. Feature Requests & Roadmap Signals

- **#9143** — Generic remote tool execution for Runtime (enterprise split-out from #8959). [Link](https://github.com/agentscope-ai/QwenPaw/issues/9143)
- **#9130** — Migrate shared-spaces to a Hub team Runtime. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9130)
- **#9128** — Per-runner model selection for external ACP agents (`session/set_model`). [Link](https://github.com/agentscope-ai/QwenPaw/issues/9128)
- **#9134** — Multiple chat agents in parallel within one request. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9134)
- **#9144** — Documentation gap report (open template). [Link](https://github.com/agentscope-ai/QwenPaw/issues/9144)

**Prediction:** The **enterprise Runtime-separation** track (#9143, #9130) is the strongest roadmap signal — the reporter states they already run a working implementation and want upstream integration. #9128 (per-runner model) aligns with the just-closed #8893 agent-scoped model work and is likely to land in a near-term `2.3.x` if a contributor picks it up.

## 7. User Feedback Summary

**Pain points:**
- **Agent turn fragility:** Channel and stream failures cancel entire turns and lose generated answers (#9098, #9125) — users see bots "stop mid-conversation."
- **Configuration confusion:** Global vs per-agent model scope is unclear (#8893); users cannot set a model for one agent.
- **Infrastructure friction:** Running Hub inside Docker is broken out-of-the-box due to hardcoded loopback probes (#8359); Linux browser detection misidentifies non-browser programs (#9076).
- **UI jitter:** Tool-card height jumps during command batches (#9063) — a cosmetic but frequently-encountered annoyance.
- **Queue unusable:** The steer/message queue is unreachable from the UI under shipped constants (#9127, marked invalid but reveals a real UX dead-end).

**Satisfaction signals:** Fast turnaround on filed bugs (multiple same-day test+fix closures by `0204zll` + `zhaozhuang521`), and active community participation (first-time contributors submitting providers and tool fixes). Dissatisfaction centers on **deployment ergonomics and turn reliability under failure**, not core model capability.

## 8. Backlog Watch

Long-open items needing maintainer attention:

- **#8359** — Docker Hub readiness probe failure. **Open ~7 weeks**, no linked PR, blocks the maintainer-recommended containerized deployment path. *Highest-priority backlog item.* [Link](https://github.com/agentscope-ai/QwenPaw/issues/8359)
- **PR series #8974, #8933, #8932, #8917, #8915, #8911, #8909, #8907, #8905** (`passionworkeer`) — 9 robustness PRs open since Nov 25–29, all uncommented by maintainers. Possible review starvation; consolidation into fewer PRs may help. [Example: #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)
- **#9110 [OPEN, size/XXXL]** — Website Vite→Next.js migration, opened Dec 7, large surface area requiring careful review. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9110)
- **#9143 / #9130** — Enterprise upstream-integration proposals with no maintainer response yet — strategic, worth a roadmap decision.

---

**Health assessment:** 🟡 *Active but pre-release-hardening.* Throughput is strong, but the absence of a release despite many merged beta fixes, combined with a cluster of unreviewed backend-data PRs and a 7-week-old containerization blocker, suggests the maintainers should prioritize a **`2.3.1` stable cut** and a **review sweep** on the stale PR backlog.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-09

## 1. Today's Overview

ZeroClaw shows **high-velocity maintenance activity** today: 33 issues and 50 PRs updated in the last 24h, with a healthy open/closed ratio (10 issues closed, 20 PRs merged/closed). However, **no new releases** were cut, and the activity skews toward backlog hygiene — documentation fixes, dead-config cleanup, and backporting security patches to the pending v0.9.1 line. The dominant theme is **technical debt reduction**: multiple issues (#10781, #12396, #13144) converge on inert config keys and dead code paths introduced by earlier refactors (notably #8196). A secondary thread is the **v0.9.1 backport train** (#13157, #13158, #13160), suggesting maintainers are stabilizing a release branch. Overall project health is **solid but pre-release**: no red-flag regressions, active RFC discussion on credential scoping (#12422), and steady bug triage.

## 2. Releases

**No new releases today.** No version tags published. Notably, several PRs (#13160, #13157, #13158) are explicitly **backports targeting a v0.9.1 preflight branch**, indicating a release is being prepared but is not yet cut.

## 3. Project Progress

**Merged/Closed PRs and Issues today (20 PRs closed, 10 issues closed):**

- **Bug fixes landed:**
  - [#11817](https://github.com/zeroclaw-labs/zeroclaw/issues/11817) — Under `signature_mode = strict`, `plugin info` / `plugin list --verify` falsely reported unsigned packages as not installed. **Closed.**
  - [#11358](https://github.com/zeroclaw-labs/zeroclaw/issues/11358) — `plugin migrate` could move packages without the package lock and merge into a concurrently-created destination. **Closed.**
  - [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) — Channel turns stopped at `max_tool_iterations` persisted a `[turn-context]` preamble and duplicate user row. **Closed.**
  - [#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094) — Tool schema cleaning dropped constraints beside `anyOf`/`oneOf`. **Closed.**
  - [#12139](https://github.com/zeroclaw-labs/zeroclaw/issues/12139) — Default `forbidden_paths` missed macOS secret locations (`~/Library/Keychains`, `~/.netrc`, `~/.docker/config.json`, etc.). **Closed** — significant security hardening.
  - [#12514](https://github.com/zeroclaw-labs/zeroclaw/issues/12514) — **S0 severity**: supervised SOP skipped approval when step 1's `decide` answered no. **Closed.**
  - [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) — `config migrate` kept both `channels` and `channels_config`, producing an unloadable config. **Closed.**
  - [#13153](https://github.com/zeroclaw-labs/zeroclaw/issues/13153) — Yanked Serde 1.0.229 pinned in Cargo.lock; updated to 1.0.230. **Closed.**

- **Enhancements/cleanups:**
  - [#12939](https://github.com/zeroclaw-labs/zeroclaw/issues/12939) — Retired the unused `gateway-voice-duplex` feature, `VoiceEvent` protocol, and `Vad` trait. **Closed.**

- **In-flight PRs advancing major features:**
  - [#12521](https://github.com/zeroclaw-labs/zeroclaw/pull/12521) — `feat(memory)!: retire the Lucid memory backend` (breaking, XL).
  - [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) — Summarize older turns when context window fills (revives inert compression surface).
  - [#11878](https://github.com/zeroclaw-labs/zeroclaw/pull/11878) / [#11879](https://github.com/zeroclaw-labs/zeroclaw/pull/11879) — Goal Mode V1 proposals 1/12 and 2/12 (durable task lifecycle + config grammar).
  - [#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) — Gateway-generated conversation topic titles.
  - [#12882](https://github.com/zeroclaw-labs/zeroclaw/pull/12882) — Provenance rule for `web_fetch` targets (security).

## 4. Community Hot Topics

1. **[#12422 — RFC: Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — *19 comments, most active item.*
   **Underlying need:** Operators want agents to act on external services *without ever exposing the raw credential to the model, chat, or skill text*. This is a fundamental **secret-isolation / capability-delegation** requirement — arguably the single most security-sensitive design conversation in the project right now. The high comment count signals real disagreement or unresolved design surface.

2. **[#10781 — Remove or implement inert context/history config keys](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** — *7 comments.*
   **Underlying need:** Users set `context_compression.*`, `history_pruning.keep_recent`, `collapse_tool_results` expecting token savings; nothing happens. Classic **documentation-vs-reality trust gap**.

3. **[#9644 — Retire the Lucid memory backend in v0.9.1](https://github.com/zeroclaw-labs/zeroclaw/issues/9644)** — *6 comments.*
   **Underlying need:** Lucid shells out to an external `lucid` command on every store/recall — a performance and reliability liability. Users want a clean SQLite-only path.

4. **[#7762 — Cron documentation missing; run cronjobs with a specific model](https://github.com/zeroclaw-labs/zeroclaw/issues/7762)** — *5 comments.*
   **Underlying need:** Cost optimization — users want to run low-priority periodic tasks on cheap models (e.g., gemma) instead of the default agent.

5. **[PR #12038 — Summarize older turns when context fills](https://github.com/zeroclaw-labs/zeroclaw/pull/12038)** & **[PR #12882 — web_fetch provenance rule](https://github.com/zeroclaw-labs/zeroclaw/pull/12882)** — high-risk, XL-size PRs drawing maintainer scrutiny.

## 5. Bugs & Stability

Ranked by severity (S0 highest). Items marked ⚠️ lack a confirmed fix PR.

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| **S0** | [#12514](https://github.com/zeroclaw-labs/zeroclaw/issues/12514) — Supervised SOP skips approval gate; security risk | **CLOSED** | Yes (landed) |
| **S2** | [#13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) — Dashboard lazy assets omit `gateway.path_prefix` ⚠️ | OPEN | [#13176](https://github.com/zeroclaw-labs/zeroclaw/pull/13176) |
| **S2** | [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) — V2 config with `[channels_config]` loses channels on migrate ⚠️ | OPEN | No |
| **S2** | [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) — `migrate openclaw` imports memory under `default` agent, unreadable ⚠️ | OPEN | No |
| **S2** | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) — Channel breadcrumb stuck `true` after trim marker changes ⚠️ | OPEN | No |
| **S2** | [#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114) — `max_tool_result_chars` fixed 50k default, ignores model context window ⚠️ | OPEN | No |
| **S2** | [#11823](https://github.com/zeroclaw-labs/zeroclaw/issues/11823) — Shell scanner skips command substitution in unquoted heredocs ⚠️ | OPEN | No (security) |
| **S2** | [#9902](https://github.com/zeroclaw-labs/zeroclaw/issues/9902) — `sop.max_concurrent_total` silently overrides per-SOP caps, undocumented ⚠️ | OPEN | No |
| **S3** | [#13170](https://github.com/zeroclaw-labs/zeroclaw/issues/13170) — `sop_workshop` reject/quarantine overwrites applied proposal | OPEN | [#13171](https://github.com/zeroclaw-labs/zeroclaw/pull/13171) |
| **S3** | [#13166](https://github.com/zeroclaw-labs/zeroclaw/issues/13166) — SOP approval-timeout cancel reported as completed run | OPEN | No |
| **S3** | [#13168](https://github.com/zeroclaw-labs/zeroclaw/issues/13168) — Paced channel recipient stuck "in flight" after send timeout | OPEN | [#13169](https://github.com/zeroclaw-labs/zeroclaw/pull/13169) |

**Watch items:** Two **config-migration regressions** (#13152, #13172) plus the path-prefix dashboard bug (#13175) all lack fix PRs — these affect onboarding and multi-instance deployments. The shell-heredoc scanner bypass (#11823) is a **latent security gap** worth prioritizing.

## 6. Feature Requests & Roadmap Signals

| Feature | Issue | Backing | Likelihood in next version |
|---|---|---|---|
| Identity-based auth for Azure OpenAI | [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | Accepted, p2 | Medium — enterprise blocker |
| Cron jobs with a specific model | [#7762](https://github.com/zeroclaw-labs/zeroclaw/issues/7762) | Accepted | High — cheap, high-demand |
| Shell policy refusals explain why + operator hint | [#11799](https://github.com/zeroclaw-labs/zeroclaw/issues/11799) | In progress | High |
| Conversation topic summaries in session picker | [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) | New | High — PR [#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) already open |
| Default web search provider + disclosure | [#12480](https://github.com/zeroclaw-labs/zeroclaw/issues/12480) | Open | Low — policy decision pending |
| Feature/support matrix (docs) | [#6810](https://github.com/zeroclaw-labs/zeroclaw/issues/6810) | Accepted, p3 | High — PR [#13173](https://github.com/zeroclaw-labs/zeroclaw/pull/13173) in review |
| VisionOverrideProvider only when vision set | [#12816](https://github.com/zeroclaw-labs/zeroclaw/issues/12816) | Open | Medium — regression cleanup |

**Strongest v0.9.1 signals:** Goal Mode foundation (#11878/#11879), context compression revival (#12038), Lucid retirement (#12521/#13160), and the feature matrix (#6810/#13173). The Azure OpenAI identity auth and cron-model selection are the most-cited *user* asks likely to slip to v0.9.2+.

## 7. User Feedback Summary

**Pain points:**
- **Silent misconfiguration** is the recurring complaint: inert keys (#10781, #12396), undocumented overrides (#9902), false "not installed" reports (#11817). Users lose trust when config values do nothing.
- **Migration fragility** (#13152, #13172, #12944): config and data migrations silently drop channels or strand memory — a *data-loss class* of frustration.
- **Cost control** (#7762): users explicitly want cheaper models for low-priority periodic work.
- **Credential handling wariness** (#12422): operators are uncomfortable with the model ever seeing service credentials — a strong, recurring security theme.

**Satisfaction signals:**
- Rapid triage: today's 10 closed issues include an S0 fix (#12514) and a broad secret-path hardening (#12139).
- Active backport discipline for v0.9.1 (#13157, #13158, #13160) shows maintainers responding to dependency yanks and security advisories (GHSA-c465-588p-7gpc).

**Dissatisfaction signals:**
- Multiple "dead config knob" issues suggest earlier refactors (esp. #8196) shipped without cleaning their config surface — a **process gap** users are absorbing.

## 8. Backlog Watch

Issues needing maintainer attention (high age + high impact + no fix PR):

1. **[#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644)** — Lucid backend retirement (opened 2026-08-01, **128 days old**). In progress and targeted for v0.9.1, but still open. **High leverage** — unblocks the memory model.
2. **[#10114](https://github.com/zeroclaw-labs/zeroclaw/issues/10114)** — `max_tool_result_chars` ignores model context windows (opened 2026-08-19, p1, S2). No fix PR despite priority label. Affects every long-context deployment.
3. **[#9902](https://github.com/zeroclaw-labs/zeroclaw/issues/9902)** — `sop.max_concurrent_total` undocumented silent override (opened 2026-08-10, p1). No fix PR. *Note the recurring pattern: `max_concurrent_total` and `max_tool_result_chars` are both "undocumented silent caps" — a cluster worth a single systemic fix.*
4. **[#7762](https://github.com/zeroclaw-labs/zeroclaw/issues/7762)** — Cron docs + per-model cron (opened 2026-06-16, **176 days old**, accepted-but-iceboxed). Partial relief via docs PR [#13143](https://github.com/zeroclaw-labs/zeroclaw/pull/13143), but the per-model feature remains unstarted.
5. **[#11823](https://github.com/zeroclaw-labs/zeroclaw/issues/11823)** — Shell scanner heredoc security bypass (opened 2026-10-17, S2, security). No fix PR — **security backlog deserves escalation.**
6. **[PR #10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)** — Persistent session prompt attachments (opened 2026-08-27, XL, cross-cutting). Long-running PR with no merge; needs maintainer review capacity.

**Recommendation:** The maintainers' biggest *systemic* wins this week would be (a) a sweep to remove or document **all** inert config keys in one PR, and (b) assigning an owner to the un-patched security/config-migration bugs (#11823, #13152, #13172) before the v0.9.1 cut locks the surface.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*