# OpenClaw Ecosystem Digest 2026-11-29

> Issues: 322 | PRs: 500 | Projects covered: 5 | Generated: 2026-11-29 01:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-11-29

## 1. Today's Overview

OpenClaw remains in a high-velocity, high-contention state. In the last 24 hours, **322 issues** were updated (197 still open/active, 125 closed) and **500 PRs** moved (313 open, 187 merged/closed), plus one new release (**v2026.11.11**). The dominant theme is **update/activation reliability**: a cluster of P0/P1 issues around Doctor verification, WAL publication, plugin preparation, and rollback behavior are generating the most discussion. Maintainer bandwidth appears stretched — many high-rated issues carry `clawsweeper:needs-maintainer-review` / `needs-product-decision`, and several long-lived items (dating to March 2026) are still open. Activity level: **very high**, but the ratio of open to merged PRs (313:187) and the volume of "needs decision" tags suggest a growing review backlog.

---

## 2. Releases

### v2026.11.11 — "openclaw 2026.11.11"
- **Scope:** 134 commits · 100 pull requests · 40 contributors
- **Notes:** The published release/changelog content is duplicated in two formats (release notes + changelog) and the linked release-notes page (`https://docs.openclaw.ai/releases/20…`) is truncated in the data provided. No explicit breaking changes, deprecations, or migration steps are stated in the available excerpt.
- **Notable signal:** This release lands immediately after a wave of update-path bugs (see §5). Given issues such as #197083 (WAL verification leaving an update "partially finalized") and #203442 (plugin Doctor source not prepared during activation), users upgrading *to* this build should watch the post-install Doctor step carefully. **No confirmed migration notes are available in the dataset — treat as informational only.**

---

## 3. Project Progress

**Merged/closed PRs (187) and closed issues (125)** — highlights visible in the sample:

- **#207266 [CLOSED]** — Knowledge learns from Gmail via Composio (feature landed/closed today). This is a meaningful expansion of the Knowledge plugin's ingestion surface (chat, Granola, Memory, Slack → +Mail).
- **#207698 [CLOSED]** — Test hardening: assert SecretRef plaintext is absent from storage (security-relevant test fix).
- **#207671 / #207672 [CLOSED]** — Infra test improvements: group identity roundtrip and live-owner expiry policy.
- **#186190 [CLOSED]** — Fix for Claude subscription 5-hour window being consumed ~1.8× faster than needed (`sdk-cli` identification issue).
- **Issue closures of note:** #200756 (Windows beta update package-swap failure — closed as not reproducible on main), #167622 (Codex SQLite read-only EPERM — closed), #178373 (agent loop budget — closed stale, not fixed), #180978 (Active Memory circuit breaker — closed), #179003 (duplicate reply on reasoning-only retry — closed).

**Direction:** Momentum is concentrated in **Knowledge plugin expansion** (email, calendar — see #207849) and **test/CI hygiene**, while a large share of product-facing fixes remain in the review queue rather than merged.

---

## 4. Community Hot Topics

Ranked by comment count (the strongest proxy for contention):

1. **#204775 [OPEN, P2, 🦞 diamond lobster] — Design: prepared-release updates (state, ownership and plan)** — 75 comments. [Link](https://github.com/openclaw/openclaw/issues/204775)
   *Underlying need:* The community wants a **coherent, documented update model** — who owns the update, what state is persisted, and how failure is surfaced. This is a design hub issue absorbing many update-path complaints.
2. **#197083 [OPEN, P0, ux-release-blocker] — Post-install Doctor WAL publication verification leaves 11.3 update partially finalized** — 41 comments. [Link](https://github.com/openclaw/openclaw/issues/197083)
   *Need:* Safe, atomic updates with reliable rollback. The `state-migrated-no-rollback` state is a trust-eroding failure mode.
3. **#178359 [OPEN, P1, crash-loop] — `doctor --fix --non-interactive` idles 15+ min with no output** — 33 comments. [Link](https://github.com/openclaw/openclaw/issues/178359)
   *Need:* Observability and progress reporting during long repair operations.
4. **#192547 [OPEN, P2, crash-loop] — Reduce Gateway startup memory on constrained ARM64 hosts** — 30 comments. [Link](https://github.com/openclaw/openclaw/issues/192547)
   *Need:* Lower resource footprint for self-hosted/edge deployments (1 GiB cgroup OOM before first model response).
5. **#50093 [OPEN, P1, message-loss, 🐚 platinum hermit] — WhatsApp: backfill missed messages after reconnection** — 21 comments, first filed 2026-03-19. [Link](https://github.com/openclaw/openclaw/issues/50093)
   *Need:* Durability guarantees for messaging channels; silent message loss during outages is a serious correctness gap.
6. **#181432 [OPEN, P1] — ~1.9 GB baseline RSS + SQLite transaction timeouts in 2026.10.5** — 16 comments. [Link](https://github.com/openclaw/openclaw/issues/181432)

**PR-side hot topics:** #207617 (Codex final-reply recovery after Gateway restart, XL, `merge-risk: compatibility` + `message-delivery`), #201281 (automation editor failure-alert summary, explicitly marked *"Do not land — still under discussion"*), and the Knowledge email/calendar stack (#207266 closed, #207849 open, #207881 open).

---

## 5. Bugs & Stability

Ranked by severity. *"Fix PR exists?" reflects linked/visible PRs in the dataset.*

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **P0** | [#197083](https://github.com/openclaw/openclaw/issues/197083) | Doctor WAL verification fails; update partially finalized, rollback refused | No new fix PR (`no-new-fix-pr`) |
| **P0** | [#190563](https://github.com/openclaw/openclaw/issues/190563) | Cannot resume paused Codex chat — provider review/native thread mismatch (regression, session-state) | No new fix PR |
| **P0** | [#201468](https://github.com/openclaw/openclaw/issues/201468) | macOS launch alert gives generic credential recovery when CLI refuses schema migration | No new fix PR |
| **P0** | [#201472](https://github.com/openclaw/openclaw/issues/201472) | Dead Gateway lock (no `processNamespace`) blocks maintenance and rolls back 11.5 update | No new fix PR |
| **P1** | [#178359](https://github.com/openclaw/openclaw/issues/178359) | `doctor --fix --non-interactive` hangs 15+ min, no output | No new fix PR |
| **P1** | [#50093](https://github.com/openclaw/openclaw/issues/50093) | WhatsApp messages silently lost during reconnection | No new fix PR |
| **P1** | [#181432](https://github.com/openclaw/openclaw/issues/181432) | ~1.9 GB baseline RSS, SQLite timeouts (ARM64) | Needs info |
| **P1** | [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min during activation | No new fix PR |
| **P1** | [#203442](https://github.com/openclaw/openclaw/issues/203442) | Activation Doctor: "Plugin deepseek Doctor source must be prepared" | No new fix PR |
| **P1** | [#65624](https://github.com/openclaw/openclaw/issues/65624) | Mattermost slash commands default to cleartext callbacks exposing reusable tokens (CVSS 7.6/8.6) | Linked PR open |
| **P2** | [#192547](https://github.com/openclaw/openclaw/issues/192547) | ARM64 Gateway OOM before first model response | No new fix PR |
| **P2** | [#181084](https://github.com/openclaw/openclaw/issues/181084) | 35k-event / 228 MB session → multi-second SQLite reads; compaction fails "admission is closed" | No new fix PR |
| **P2** | [#182143](https://github.com/openclaw/openclaw/issues/182143) | sqlite-vec KNN recomputes distance per candidate (~1 s/query) | No new fix PR |

**Also notable today:** PR [#207876](https://github.com/openclaw/openclaw/pull/207876) (P1, gateway) — whole-millisecond session activity times so fractional Talk timestamps persist (iPhone Talk transcripts dropped from history). PR [#207617](https://github.com/openclaw/openclaw/pull/207617) addresses Codex final-reply loss after Gateway crash/restart.

**Assessment:** Stability risk is **concentrated in the update/activation pipeline** — four separate P0s all touch Doctor, locks, or rollback. This is the project's most urgent theme.

---

## 6. Feature Requests & Roadmap Signals

High-signal requests (with 👍 where present):

- **Context/loop governance:** #150238 (context budget/skip policy for Skill Workshop, 👍1), #138990 (enforceable checkpoints & bounded yields for foreground runs), #178373 (run-level turn/token budget — *closed stale, not fixed*).
- **Cost control:** #179292 (opt-in usage budget with per-surface cost attribution: agent/channel/cron/subagent).
- **Memory:** #170997 (CJK bigram tokenizer — trigram yields 0 matches for 2-char Chinese queries), #179954 (per-entry chunking paths), #181362 (per-source weighting — *closed stale*).
- **Security/secrets:** #76493 (allow SecretRef objects in `mcp.servers[].env`, 👍6 — the most-upvoted item in the sample), #107433 (manifest-backed intentional omissions for backups).
- **Channel/UX polish:** #184803 (turn off spoken task receipt on Talk consult), #170261 (Matrix final reply as new message), #137110 (Telegram `sendDice`), #167341 (operator-overridable failure copy).
- **Operational recovery:** #170562 (Doctor recovery for stranded requester settle wake), #181791 (durable execution provenance for safe interruption recovery).

**Prediction for next release (v2026.11.x):** Knowledge-plugin ingestion expansion (Mail/Calendar) is actively landing and most likely to ship. The **update-path redesign (#204775)** is the highest-priority architectural item but is design-stage; expect incremental Doctor/lock fixes rather than the full model. Cost/budget features and CJK tokenizer are plausible mid-term, not next-version.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update downtime and fragility** — repeated reports of ~19-minute stops (#181662), false EACCES on writable prefixes (#191855), partial finalization (#197083), and dead-lock blocking (#201472). Trust in `openclaw update` is the top concern.
- **Silent data/message loss** — WhatsApp outage gaps (#50093), duplicate replies on reasoning-only retries (#179003, closed), phantom replies from stale echoed context (#177210), composer text loss with voice input (#183592, closed).
- **Resource footprint** — memory regressions on ARM64 and constrained hosts (#181432, #192547) undermine self-hosting.
- **Doctor opacity** — long silent hangs (#178359) and unhelpful generic alerts (#201468) make recovery hard for operators.

**Positive signals:** Users are investing real engineering effort — filing precise, measured reports (e.g., #181084 explicitly notes measurements vs. hypotheses), and some issues are being filed *by OpenClaw agents on behalf of owners*, indicating deep adoption. Security-conscious requests (SecretRef, backup omissions) show a maturing operator base.

**Satisfaction drivers:** Rapid feature expansion (Knowledge from Mail/Slack/Granola/Calendar), responsive closures of reproducible bugs (#200756, #167622), and a very active contributor pool (40 contributors in one release).

---

## 8. Backlog Watch

Long-lived, high-value items needing maintainer attention:

- **[#50093](https://github.com/openclaw/openclaw/issues/50093)** — WhatsApp backfill (P1, message-loss). Open since **2026-03-19** (~8 months). Needs live repro + product decision. Highest-impact unanswered channel-correctness issue.
- **[#65624](https://github.com/openclaw/openclaw/issues/65624)** — Mattermost cleartext callback token exposure (P1 security, CVSS high). Open since **2026-04-13**; linked PR open but not landed.
- **[#76493](https://github.com/openclaw/openclaw/issues/76493)** — SecretRef in `mcp.servers[].env` (👍6, most-upvoted). Open since **2026-05-03**; needs maintainer + security review.
- **[#107433](https://github.com/openclaw/openclaw/issues/107433)** — `openclaw backup` intentional omissions. Open since **2026-07-14**.
- **[#181084](https://github.com/openclaw/openclaw/issues/181084)** — Very large session SQLite slowdown / compaction failure. Since **2026-10-22**; needs live repro.
- **[#201281](https://github.com/openclaw/openclaw/pull/201281)** — Automation editor failure alerts. Explicitly marked **"Do not land"**, awaiting maintainer discussion with @vyctorbrzezowski.
- **[#150238](https://github.com/openclaw/openclaw/issues/150238)** — Skill Workshop context budget (🦞 diamond lobster, linked PR open). Since **2026-09-16**.

**Recommendation:** The clearest maintainer-actionable wins are **#65624** (security, PR exists) and **#76493** (top-voted, security-relevant). The **#204775** design thread should be converted into a concrete decision to unblock the P0 update-path cluster.

---

*Data source: github.com/openclaw/openclaw. Digest generated 2026-11-29. Comment/reaction counts reflect the provided sample (top 50 issues, top 30 PRs by comment count).*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot date:** 2026-11-29 · **Projects:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is **fragmented but converging on a common architectural spine**: a gateway-owned runtime, plugin-extensible channel/tool adapters, multi-provider model routing, and a hardening security/consent model. Activity is highly uneven — OpenClaw and ZeroClaw are in high-velocity, high-contention states (322 and 50 issues touched; 500 and 50 PRs moved respectively), Hermes Agent is in a post-merge stabilization phase, QwenPaw is in steady maintenance, and IronClaw is effectively idle. Across all projects, the dominant engineering themes are **update/activation reliability, sandbox/consent correctness, provider-compatibility edge cases, and platform-adapter modularization** (Feishu/DingTalk, IRC/Twitch, MCP). The ecosystem is maturing from "feature race" toward "trust race" — users are now filing precise, measured reliability and security reports rather than feature wishlists.

---

## 2. Activity Comparison

| Project | Issues (updated / open / closed) | PRs (updated / open / merged-closed) | Release Status | Health Score |
|---|---|---|---|---|
| **OpenClaw** | 322 updated · 197 open · 125 closed | 500 moved · 313 open · 187 merged/closed | **v2026.11.11** shipped (134 commits, 100 PRs, 40 contributors) | 🟡 High velocity, **review backlog growing** (313:187 open:merged) |
| **Hermes Agent** | 50 updated · 12 closed | 50 updated · 18 merged/closed (~36% closure) | **v0.23.5** (rolls up ~338 PRs) + canary `20261128T064458Z` | 🟢 Active & responsive; 🟡 P2 backlog in Desktop/gateway |
| **IronClaw** | 1 updated · 1 open · 0 closed | **0 updated** · 0 merged | No release; latest `ironclaw-v1.4.1` | ⚪ **Idle / zero velocity** today |
| **QwenPaw** | 7 updated · 1 closed | 6 updated · 1 merged/closed | No release; stabilizing on **v2.3.x beta** | 🟢/🟡 Moderate; Windows regressions cluster |
| **ZeroClaw** | 8 touched · 7 open · 1 closed | 50 updated · **49 open** · 1 merged/closed | No release; `master` at **0.9.0** (stable `0.8.7`) | 🟡 Very high velocity, **49:1 open:merged bottleneck** |

**Reading the data:** Only Hermes Agent shows a healthy closure ratio today. OpenClaw and ZeroClaw are generating far more work than they are merging — a classic sign of contributor supply outpacing maintainer review bandwidth. IronClaw is the outlier with no forward movement at all.

---

## 3. OpenClaw's Position

**Advantages vs. peers**
- **Scale of community:** OpenClaw dwarfs the field — 322 issues and 500 PRs touched in 24h, with **40 contributors in a single release**. No peer approaches this contributor breadth (Hermes/ZeroClaw activity is concentrated in one or two prolific authors, e.g. `tidux`, `teknium1`).
- **Feature surface:** Broadest ingestion and channel coverage — Knowledge plugin now spanning chat, Granola, Memory, Slack, **Gmail (#207266), and Calendar (#207849)**. Peers are narrower (Hermes: profile/multi-tenant; ZeroClaw: provider compatibility + plugins).
- **Ecosystem gravity:** Hermes Agent explicitly builds **cross-framework A2A interoperability with OpenClaw (#42747)** — OpenClaw is treated as a reference peer, not a competitor.

**Technical approach differences**
- OpenClaw carries the **heaviest runtime surface** (Gateway, Doctor verification, WAL publication, activation pipeline) — and correspondingly the heaviest reliability burden. Its P0 cluster is *self-inflicted by architectural complexity*: four separate P0s all touch Doctor, locks, or rollback.
- Peers are lighter-weight and modularizing faster: ZeroClaw is moving IRC/Twitch **out of the binary into WASM plugins (#12443)**; Hermes is extracting **Feishu/DingTalk to plugins**; OpenClaw is still expanding built-in surface.

**Community size comparison**
- OpenClaw ≈ **order of magnitude larger** in raw activity than any peer.
- Hermes Agent is the closest "second tier" (50/50 issues/PRs, strong maintainer presence).
- QwenPaw and ZeroClaw are mid-size and focused; IronClaw is dormant.

**Caveat:** OpenClaw's size is a double-edged sword — its **review backlog (313 open PRs) and "needs-decision" tag volume** are now a structural risk that smaller, faster-merging peers avoid.

---

## 4. Shared Technical Focus Areas

| Cross-cutting need | OpenClaw | Hermes | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Update / activation reliability** | 🔴 P0 cluster (Doctor WAL, locks, rollback) | 🔴 P1 `hermes update` musl/glibc misdetect (#145469) | — | — | — |
| **Sandbox / workspace boundary correctness** | — | — | 🔴 `shell` escapes workspace vs `write_file` (#8175) | — | 🔴 browser credential/TOTP scoping (#12596) |
| **Provider-compatibility edge cases** | Codex session-state, final-reply loss | Anthropic OAuth tool naming (#149710) | — | — | 🔴 Groq/OpenAI tool envelopes, image drops (#12104, #12187) |
| **Channel/platform adapter modularization** | Knowledge ingestion expansion | Feishu/DingTalk → plugins (#161300) | — | Windows/WeChat channel (#8627) | IRC/Twitch → WASM plugins (#12443) |
| **Consent / approval correctness** | SecretRef, backup omissions | 🔴 "Always Approve" root-config bug (#142157), peer-bot approvals (#145473) | — | — | RPC denial reasons (#11005) |
| **Resource footprint / self-hosting** | ARM64 OOM, 1.9 GB RSS (#192547, #181432) | 417K-token compaction floor (#160991) | — | — | K8s liveness/MCP startup (#12766) |
| **Tool-name / tool-call safety** | — | 🔴 mistyped tool → wrong tool (#161315, #94506) | — | — | parser edge cases (#12787) |
| **Health/observability honesty** | Doctor opacity (#178359, #201468) | provider probe unnamed route (#160402) | — | — | 🔴 `/health` green while MCP tools absent (#12767) |

**Emerging cross-project requirement:** *"The sandbox, consent, and health model must be **provably consistent** across tools, channels, and providers."* Every project has at least one open bug where a documented guarantee (workspace limit, approval stickiness, liveness truth) is silently weaker than users believe. This is the ecosystem's shared trust frontier.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Feature focus** | Broadest: Knowledge ingestion, multi-channel, update pipeline | Profile lifecycle, Workflows graph editor, prompt-cache visibility | Minimal built-in toolset (write_file, shell) | Windows Desktop UX, MCP config, local models | Provider compat, security audit, plugins, computer-use |
| **Target users** | Power users, self-hosters, broad operator base | Multi-profile / multi-tenant operators, Docker/SSH | QA / sandbox-focused, minimal deployments | Windows desktop users, WeChat/MCP users | K8s/container operators, security-conscious devs |
| **Architecture** | Monolithic gateway + Doctor + WAL, expanding built-ins | Gateway + plugin adapters, profile-routed channels | Small built-in tool surface | Tauri/WebView2 desktop + console | Plugin-first (WASM), feature-flagged risky tools |
| **Modularization posture** | Expanding built-in surface | Extracting platform adapters | N/A (small) | Adding MCP/local-model layers | **Most aggressive** (channels → plugins) |
| **Security posture** | Maturing (SecretRef, backup omissions) | Consent/profile scoping is the live issue | Sandbox-boundary consistency | Dependency diagnostics clarity | **Most active hardening** (P0/P1 audit #12785) |

**Key takeaway:** OpenClaw competes on **breadth and ecosystem gravity**; Hermes on **multi-tenant correctness**; ZeroClaw on **hardened, plugin-extensible architecture**; QwenPaw on **desktop UX**; IronClaw on **minimal, auditable tool surface**. They are largely **complementary rather than head-to-head** — which is why cross-framework A2A (Hermes ↔ OpenClaw) is a live request.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — High velocity, high contention:** **OpenClaw** (322/500), **ZeroClaw** (50/50). Both are generating far more than they merge; both have single-author concentration risk (ZeroClaw especially).
- **Tier 2 — Active & responsive:** **Hermes Agent** (50/50, ~36% closure, strong maintainer presence, canary cadence). The healthiest balance of throughput and closure.
- **Tier 3 — Steady maintenance:** **QwenPaw** (7/6, focused Windows triage, first-time contributors onboarding).
- **Tier 4 — Dormant:** **IronClaw** (1 issue, 0 PRs, 0 releases).

**Iterating rapidly:** OpenClaw (feature expansion), ZeroClaw (security + modularization), Hermes (Workflows editor, prompt-cache).
**Stabilizing:** Hermes (post-338-PR merge window), QwenPaw (v2.3.x beta line).
**Stalled:** IronClaw; also OpenClaw's **long-lived backlog** (#50093 since March, #65624 since April, #76493 since May) and ZeroClaw's #11005 (since September).

**Maturity signal:** The most mature behaviors — precise measured bug reports, security-conscious requests, agent-filed issues — appear in **OpenClaw and Hermes**. ZeroClaw shows engaged security contributors but **low external engagement** (many `undefined`/0 👍 counts). IronClaw's single well-scoped QA bug is a maturity signal in miniature, but with no maintainer response yet.

---

## 7. Trend Signals

**For AI agent developers, the community feedback points to seven industry trends:**

1. **Reliability is the new feature.** Update/activation fragility (OpenClaw P0 cluster, Hermes `hermes update` failure) and silent data/message loss (WhatsApp backfill, config hot-reload divergence) are now the top trust-eroders. *Build atomic, observable, rollback-safe update paths from day one.*

2. **Sandbox and consent guarantees must be uniform.** IronClaw's `shell`-escapes-workspace bug, Hermes' "Always Approve" scoping bug, and ZeroClaw's credential scoping all show users expect **one consistent boundary across all tools and channels** — not per-tool exceptions.

3. **Health checks must not lie.** ZeroClaw's `/health`-green-while-MCP-absent (#12767) and liveness-restart loops (#12766) are a direct warning: **observability that reports false-positive health is worse than none.**

4. **Provider compatibility is a maintenance tax.** Groq/OpenAI tool envelopes, image attachments, Codex session state, Anthropic OAuth tool naming — multi-provider support requires **strict, tested normalization layers**, not ad-hoc handling.

5. **Modularization via plugins is the consensus direction.** Feishu/DingTalk (Hermes), IRC/Twitch (ZeroClaw), and Knowledge ingestion (OpenClaw) all point to **moving platform adapters out of the core binary** to reduce blast radius and enable third-party extension.

6. **Cost, context, and resource governance are rising.** Per-surface cost attribution (OpenClaw #179292), context budgets (Skill Workshop), 417K-token compaction floors (Hermes), and ARM64 OOM (OpenClaw) show **efficiency and bounded resource use are becoming first-class requirements** for self-hosted deployments.

7. **Interoperability is the next frontier.** Cross-framework A2A (Hermes ↔ OpenClaw, #42747) and shared tool/MCP conventions signal demand for **agents that talk to each other across vendors** — an opportunity for standards, not just features.

**Bottom line for decision-makers:** The ecosystem is past the feature-parity phase. The differentiators that will win adoption in 2027 are **update safety, uniform sandbox/consent guarantees, honest observability, provider-normalization robustness, and plugin-extensibility** — with OpenClaw leading on breadth, Hermes on multi-tenant correctness, and ZeroClaw on hardened modular architecture.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-11-29
**Repo:** [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent remains in a high-throughput stabilization phase following the vast v0.23.x merge window (~338 PRs rolled into v0.23.5). Activity is heavy and balanced: **50 issues** and **50 PRs** updated in the last 24h, with 12 issues closed and 18 PRs merged/closed — a healthy ~36% closure rate on PRs. A fresh canary build (`canary.20261128T064458Z-v0.23.5`) was cut on Nov 28, indicating active release-candidate cadence ahead of v0.24.0. The issue mix skews toward **profile lifecycle, gateway/session settlement, plugin isolation, and cross-platform Desktop reliability** — mostly P2/P3, with no new P0/P1 regressions introduced today beyond pre-existing P1 trackers. Maintainer `teknium1` is highly visible across both issues and PRs (tool-name salvage, config contracts, catalog gating), signaling strong core-team responsiveness.

**Health assessment:** 🟢 Active and responsive; 🟡 carrying a growing P2 backlog in Desktop and gateway subsystems.

---

## 2. Releases

Two releases surfaced in the last 24h window:

### v0.23.5 (GitHub release, Nov 27, 2026)
- **Type:** Patch release rolling up ~338 PRs merged since v0.23.4.
- **Scope:** Ships to the GitHub release (CLI + installers), Microsoft Store app, Docker, and Hermes Cloud.
- **Breaking changes / migration notes:** None explicitly documented — full curated notes are deferred to **v0.24.0**.
- ⚠️ **Forward-looking compatibility note (not a current break):** PR [#161300](https://github.com/NousResearch/hermes-agent/pull/161300) caps `hermes-tag` below `0.23.6` because the **next release removes built-in Feishu/DingTalk from core**. Users relying on `hermes-tag` + built-in Feishu/DingTalk should watch for the plugin’s fix before upgrading past v0.23.5. ([related #161073](https://github.com/NousResearch/hermes-agent/pull/161073))

### canary.20261128T064458Z-v0.23.5 (Nov 28, 2026)
- Canary build with Desktop downloads (macOS Apple Silicon DMG shown in truncated table). Standard canary channel; no migration action required for stable users.

---

## 3. Project Progress (Merged / Closed PRs Today)

Notable closures and merges:

| PR / Issue | Status | Impact |
|---|---|---|
| [#161310](https://github.com/NousResearch/hermes-agent/pull/161310) | ✅ Closed | **Perf win:** default plugin install across 80 profiles cut from ~11.6 min → **3.6 min** (one PM worker per pass). |
| [#161123](https://github.com/NousResearch/hermes-agent/pull/161123) | ✅ Closed | Fix: `config.get daybreak` contract now admits boolean; unblocks strict test isolation. |
| [#161300](https://github.com/NousResearch/hermes-agent/pull/161300) | ✅ Closed | Catalog guard: `hermes-tag` capped `<0.23.6` to prevent breakage when Feishu/DingTalk leave core. |
| [#161277](https://github.com/NousResearch/hermes-agent/issues/161277) | ✅ Closed | Feature: `HERMES_MOBILE_PUSH_MUTE_PLATFORMS` denylist to stop duplicate push notifications. |
| [#161306](https://github.com/NousResearch/hermes-agent/issues/161306) | ✅ Closed | Bug: gateway leaked plugin `uv-env PYTHONPATH` into all children (broke unrelated venvs). |
| [#157330](https://github.com/NousResearch/hermes-agent/issues/157330) | ✅ Closed | Bug: `GET /v1/skills` 500 fixed (orphaned `include_editorial` kwarg from incomplete revert). |
| [#92059](https://github.com/NousResearch/hermes-agent/issues/92059) | ✅ Closed (dup) | Profile export→import symlink mismatch. |

**Feature advancement:** Prompt-cache visibility work continues ([#161324](https://github.com/NousResearch/hermes-agent/pull/161324) extends it to messaging/Telegram), and a new **Workflows graph editor** landed as a PR ([#161313](https://github.com/NousResearch/hermes-agent/pull/161313)) for Desktop/webhooks/schedules. `teknium1`’s tool-name-safety salvage ([#161315](https://github.com/NousResearch/hermes-agent/pull/161315)) is a significant reliability improvement (see §5).

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[#155595 — Tracking: profile creation and lifecycle](https://github.com/NousResearch/hermes-agent/issues/155595)** (23 comments, OPEN)
   The single hottest thread — a formal handoff tracker for provisioning, gateway ownership/recovery, credentials, model inheritance, clone safety, and Honcho extraction. **Underlying need:** users and maintainers want a single source of truth for a sprawling, high-risk subsystem (profile isolation touches security and multi-tenancy).

2. **[#142157 — "Always Approve" saved to root config in profile-routed channels](https://github.com/NousResearch/hermes-agent/issues/142157)** (8 comments, OPEN)
   `/new`, `/reset`, `/undo` re-prompt forever in profile-routed Discord channels. **Need:** correct scoping of per-profile settings vs. root config — a recurring theme in the profile campaign.

3. **[#145469 — PM picks musl target on glibc hosts](https://github.com/NousResearch/hermes-agent/issues/145469)** (5 comments, P1, OPEN)
   ELF interpreter probe (`_elf_loader_is_musl`) misreads beyond 8 KiB on Fedora 44 with `musl-libc` present → `hermes update` fails. **High impact for install/update reliability on mixed-toolchain Linux.**

4. **[#157439 — Footed reply breaks `deepcopy`](https://github.com/NousResearch/hermes-agent/issues/157439)** (5 comments, P2, OPEN)
   Runtime footer enabled → every turn’s settlement fails with `TypeError`. **Need:** serialization-safe footer representation.

5. **[#142670 — Discord reconnect watcher hangs forever](https://github.com/NousResearch/hermes-agent/issues/142670)** (5 comments, P1, OPEN)
   Un-timed `_cancel_bot_task()` await leaves the watcher permanently stuck → `RuntimeStoreError: not_found` on every message.

6. **[#42747 — Cross-framework agent communication (Hermes + OpenClaw)](https://github.com/NousResearch/hermes-agent/issues/42747)** (4 comments, OPEN, since Jun 09)
   Long-running request for direct agent-to-agent messaging on the same machine. **Need:** interoperable A2A beyond platform limitations.

**Analysis:** The dominant "underlying need" is **profile/multi-tenant correctness** — approvals, config scoping, and lifecycle. This is clearly the project’s current architectural frontier.

---

## 5. Bugs & Stability

Ranked by severity (newly surfaced or actively updated today):

### 🔴 High Severity
- **[#145469](https://github.com/NousResearch/hermes-agent/issues/145469) (P1)** — glibc hosts misdetected as musl → **`hermes update` fails**. *Fix PR?* Not yet; related duplicate [#150951](https://github.com/NousResearch/hermes-agent/issues/150951) closed. Still needs a real fix.
- **[#142670](https://github.com/NousResearch/hermes-agent/issues/142670) (P1)** — Discord reconnect watcher **hangs forever**; every subsequent message fails. No fix PR linked.

### 🟠 Medium Severity (P2)
- **[#157439](https://github.com/NousResearch/hermes-agent/issues/157439)** — Footed reply `deepcopy` `TypeError`, every turn's settlement fails (footer feature).
- **[#148238](https://github.com/NousResearch/hermes-agent/issues/148238)** — `session.resume` refuses chats whose stored `cwd` no longer exists (bare `invalid_params`).
- **[#161278](https://github.com/NousResearch/hermes-agent/issues/161278)** — Dashboard **reload-loops ~2–5×/sec** when opened on the gateway listener port (SPA lacks session token; 2xx re-arms 401 guard).
- **[#160991](https://github.com/NousResearch/hermes-agent/issues/160991)** — Desktop Bot Chat forces `/compact`, trapping long-lived bots at ~417K-token compaction floor.
- **[#132177](https://github.com/NousResearch/hermes-agent/issues/132177)** — `skill_view` dedup stub references pruned context → deterministic stalls.
- **[#149710](https://github.com/NousResearch/hermes-agent/issues/149710)** — Anthropic OAuth short-name tool (`mcp__notes`) "does not exist".
- **[#160402](https://github.com/NousResearch/hermes-agent/issues/160402)** — Provider probe exits 0 without naming the route used (diagnostic gap).
- **[#161299](https://github.com/NousResearch/hermes-agent/issues/161299) / [#161290](https://github.com/NousResearch/hermes-agent/issues/161290)** — Live Bot Screen blank on SSH-backed profiles (no desktop frames). *(#161290 closed; #161299 re-filed open)*
- **[#157780](https://github.com/NousResearch/hermes-agent/issues/157780)** — Bot Mode `message_agent` unavailable for preinstalled default bot.

### 🟡 Lower Severity (P3)
- **[#147404](https://github.com/NousResearch/hermes-agent/issues/147404)** — Korean IME jamo decomposition in Desktop composer (macOS 27).
- **[#161007](https://github.com/NousResearch/hermes-agent/issues/161007)** — Intermittent TTS buzz on Linux streamed Read Aloud.
- **[#161207](https://github.com/NousResearch/hermes-agent/issues/161207)** — Windows Desktop displays blank + audio stops; forced restart required.
- **[#94506](https://github.com/NousResearch/hermes-agent/issues/94506)** — Fuzzy tool-call repair remaps read intents onto write tools (`kanban_list` → `kanban_link`).

### ✅ Safety Fix Underway
- **[#161315](https://github.com/NousResearch/hermes-agent/pull/161315) (PR, P2)** — **Mistyped tool names no longer run as a different tool.** Previously `read_terminal`→`terminal` (shell!), `kanban_block`→`kanban_unblock`, `image_generate`→`video_generate`. Salvages #142374 & #150897. **This directly mitigates a security boundary risk** (see [#94506](https://github.com/NousResearch/hermes-agent/issues/94506)).

**Security-relevant closures today:** [#161306](https://github.com/NousResearch/hermes-agent/issues/161306) (PYTHONPATH leak), [#145473](https://github.com/NousResearch/hermes-agent/issues/145473) (Matrix peer-bot approvals need a separate approver list).

---

## 6. Feature Requests & Roadmap Signals

Active feature threads and what they signal for **v0.24.0**:

- **[#42747](https://github.com/NousResearch/hermes-agent/issues/42747)** — Cross-framework agent-to-agent (Hermes ↔ OpenClaw). Sustained interest; aligns with A2A tool work in [#161320](https://github.com/NousResearch/hermes-agent/pull/161320).
- **[#70713](https://github.com/NousResearch/hermes-agent/issues/70713)** — Desktop SSH mode for **Docker-based** installs (native-SSH assumption breaks Docker deployment pattern).
- **[#161295](https://github.com/NousResearch/hermes-agent/issues/161295)** — Scheduled run requesting a **masked Bitwarden unlock** in Desktop (secrets + automation).
- **[#161313](https://github.com/NousResearch/hermes-agent/pull/161313)** — **Visual Workflow graphs** for Desktop/webhooks/schedules (Python/JS steps, If/Switch routing, Agent steps). Strong v0.24 candidate.
- **[#161323](https://github.com/NousResearch/hermes-agent/pull/161323)** — `/reload mcp` and `/reload skills` subcommands replacing `/reload-mcp`/`/reload-skills` (UX consolidation).
- **[#161324](https://github.com/NousResearch/hermes-agent/pull/161324)** — Prompt-cache notifications for messaging + Telegram pin.
- **[#93180](https://github.com/NousResearch/hermes-agent/pull/93180)** & **[#160182](https://github.com/NousResearch/hermes-agent/pull/160182)** — Dashboard auth extensions (reverse-proxy `X-Remote-User`, Cloudflare Access SSO). Enterprise/self-host signal.
- **[#155929](https://github.com/NousResearch/hermes-agent/pull/155929)** — Plugin catalog: ApplySent (job-application MCP).

**Prediction:** v0.24.0 is likely to headline **(a) profile lifecycle hardening, (b) tool-name safety, (c) Workflows graph editor, (d) prompt-cache visibility, and (e) Feishu/DingTalk → plugins migration**. The plugin-extraction of platform adapters is the clearest "next breaking-ish" direction.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction drivers):**
- **Install/update fragility on Linux** — musl/glibc misdetection ([#145469](https://github.com/NousResearch/hermes-agent/issues/145469)) repeatedly breaks `hermes update`; two reporters on the same root cause suggests a systemic probe bug.
- **Approval/consent trust erosion** — [#142157](https://github.com/NousResearch/hermes-agent/issues/142157) ("Always Approve" doesn’t stick per-profile) and [#145473](https://github.com/NousResearch/hermes-agent/issues/145473) (peer bot approving gated commands) both undermine user trust in the security model.
- **Desktop reliability** — reload loops ([#161278](https://github.com/NousResearch/hermes-agent/issues/161278)), blank Live Bot Screen on SSH ([#161299](https://github.com/NousResearch/hermes-agent/issues/161299)), Windows hard-crashes ([#161207](https://github.com/NousResearch/hermes-agent/issues/161207)), IME breakage ([#147404](https://github.com/NousResearch/hermes-agent/issues/147404)).
- **Long-lived bot degradation** — [#160991](https://github.com/NousResearch/hermes-agent/issues/160991) documents a **417K-token compaction floor** and an 807K-char summary in v0.23.4 — a real usability cliff for power users.

**Use cases observed:** multi-profile gateway routing (Discord/Matrix), Docker/SSH remote deployments, scheduled webhook-driven workflows, secrets-gated browser automation, mobile push via ACP, and cross-agent orchestration.

**Satisfaction signals:** rapid maintainer turnaround, prompt perf fix ([#161310](https://github.com/NousResearch/hermes-agent/pull/161310)), and the safety-focused tool-name fix ([#161315](https://github.com/NousResearch/hermes-agent/pull/161315)) should meaningfully improve sentiment. Net: **engaged, technically sophisticated user base reporting detailed, reproducible issues.**

---

## 8. Backlog Watch

Long-lived or frequently-updated items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| **[#42747](https://github.com/NousResearch/hermes-agent/issues/42747)** Cross-framework A2A | Since 2026-06-09 | 5+ months open, no owner; blocks interoperability roadmap. |
| **[#93180](https://github.com/NousResearch/hermes-agent/pull/93180)** Reverse-proxy dashboard auth | Since 2026-08-23 | Tagged `needs-decision`; staleness risks contributor churn. |
| **[#94506](https://github.com/NousResearch/hermes-agent/issues/94506)** Fuzzy tool remap to write tools | Since 2026-08-25 | Security-adjacent; partially addressed by [#161315](https://github.com/NousResearch/hermes-agent/pull/161315) — confirm coverage. |
| **[#92059](https://github.com/NousResearch/hermes-agent/issues/92059)** Profile export/import symlinks | Since 2026-08-22 | Closed as duplicate today — verify the canonical fix ships. |
| **[#124850](https://github.com/NousResearch/hermes-agent/pull/124850)** ACP launcher orphan processes | Since 2026-09-27 | Leaked native workers in long-lived gateways (16+ observed). No recent movement. |
| **[#142157](https://github.com/NousResearch/hermes-agent/issues/142157)** "Always Approve" root-config bug | Since 2026-10-20 | High-comment, unresolved; core to the profile campaign (#155595). |
| **[#145469](https://github.com/NousResearch/hermes-agent/issues/145469)** musl misdetection (P1) | Since 2026-10-27 | Install/update blocker; needs a fix PR. |
| **[#142670](https://github.com/NousResearch/hermes-agent/issues/142670)** Discord watcher hang (P1) | Since 2026-10-21 | Platform adapter fully wedges after failed reconnect. |

**Recommendation:** Prioritize the two open **P1 install/gateway bugs** ([#145469](https://github.com/NousResearch/hermes-agent/issues/145469), [#142670](https://github.com/NousResearch/hermes-agent/issues/142670)) and the long-stalled A2A feature discussion ([#42747](https://github

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-11-29

## 1. Today's Overview

IronClaw is in a **quiet, low-activity state** on 2026-11-29: zero pull requests were updated, no releases were cut, and only a single issue saw activity in the last 24 hours. That lone issue is a newly filed QA bug (#8175) reporting a **workspace-boundary inconsistency** between the `write_file` and `shell` built-in tools — a security-relevant behavioral gap rather than a crash. With no merges or closures, there is **no forward code movement** to report today. Overall project health reads as **stable but idle**, with the main signal being a documentation/behavior mismatch that touches sandboxing guarantees.

## 2. Releases

No new releases in the last 24 hours. (Latest referenced in-repo version is **ironclaw-v1.4.1**, commit `b011eb3`.)

## 3. Project Progress

- **Merged/closed PRs today:** 0
- **Closed issues today:** 0
- **Features advanced or fixed:** None recorded in the last 24 hours.

No development throughput was observed today; the repository's code state is effectively unchanged from the prior day.

## 4. Community Hot Topics

Only one item had any activity, and it had **0 comments and 0 reactions**, so there is no genuine "hot topic" today. For completeness:

- **[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)** — `[OPEN] [qa-bug] Shell tool writes outside the workspace where write_file refuses (docs don't say the limit is file-tools only)` — filed and updated 2026-11-29 by `Android-Login-Analysis`. No discussion yet.

**Underlying need:** The reporter is probing the **consistency of workspace sandboxing** across built-in tools. The core ask is not just a bug fix but *clarified, authoritative documentation* on which tools enforce the workspace path limit — i.e., users need to know exactly what the sandbox boundary guarantees before they can trust it.

## 5. Bugs & Stability

One bug was reported today:

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **Medium–High** (security/behavioral consistency; no crash) | [#8175](https://github.com/nearai/ironclaw/issues/8175) | `builtin__shell` can write **outside the workspace**, while `builtin__write_file` refuses to; docs imply the workspace limit applies more broadly than it actually does (file-tools only). | No fix PR exists. |

**Assessment:** This is a **boundary-enforcement inconsistency**, not a crash or data-loss regression. Its severity derives from the fact that a workspace path limit is a *sandboxing* expectation — if `shell` bypasses it, the documented containment model is weaker than users believe. The absence of any linked fix PR means this is currently unaddressed.

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed today. However, #8175 carries an **implicit roadmap signal**:

- **Documentation clarification** on the scope of the workspace path limit (file-tools-only vs. all tools), and
- Potentially **aligning `shell` with the same workspace enforcement** as `write_file`, or explicitly documenting why it cannot be.

If maintainers treat the sandbox boundary as a first-class guarantee, a fix or doc update is a plausible candidate for the **next patch release (post-1.4.1)**.

## 7. User Feedback Summary

- **Pain point:** Uncertainty about what the workspace limit actually protects. The reporter expected the workspace path restriction to be a general safety property, but found `shell` writes can escape it.
- **Use case:** Local, cloned IronClaw instance; QA testing of built-in tools (`builtin__write_file` vs `builtin__shell`).
- **Satisfaction/dissatisfaction:** Dissatisfaction is **mild and specific** — directed at a documentation/behavior mismatch rather than at instability. No praise or broader sentiment was expressed (0 reactions/comments).

## 8. Backlog Watch

- **[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)** — Newly opened, **0 comments, no maintainer response yet**. While only one day old (so not yet "long-unanswered"), it is the **only open item with activity** and touches a security-adjacent guarantee. It warrants prompt maintainer triage to confirm whether the behavior is intended and whether docs need correcting.

---

**Bottom line:** IronClaw shows **zero development velocity today** (no PRs, no releases, no closures) and a **single, well-scoped QA bug** concerning workspace-boundary consistency between `shell` and `write_file`. The project is not unstable, but the open item raises a legitimate sandboxing-expectation question that is currently unanswered and unfixed.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-11-29

## 1. Today's Overview
QwenPaw shows **moderate, healthy maintenance activity** with 7 issues and 6 PRs updated in the last 24h, but **no new releases** — the project appears to be stabilizing around the v2.3.x beta line. Windows-specific desktop bugs dominate today's issue flow (long-path/Git prefix handling, Tauri/WebView2 rendering, PowerShell shell-integration tests), suggesting the Windows desktop surface is the current risk frontier. Progress on the PR side is thinner: only 1 PR was closed/merged (a small console accessibility fix), while two large local-model PRs remain open and under review, and two first-time-contributor fixes address cron and code-mode regressions. Overall health is **amber-green**: responsive maintainers and active triage, but a clustering of platform regressions and a slow-merge backlog for sizeable features.

## 2. Releases
None in the last 24h. No migration or breaking-change notices to report.

## 3. Project Progress
- **Closed/merged PR:** #8854 `fix(console): make conversation history keyboard focusable` (size/S) — improves keyboard accessibility of the reverse message scroller; fixes #8844. Low risk, user-facing quality-of-life fix.
- **Closed issue:** #8627 — Windows checkpoint service failing on Git long-path prefix + WeChat channel stuck at `DEPENDENCY_ENVIRONMENT_AMBIGUOUS` was resolved (4 comments, CLOSED), relieving a notable Windows 2.3.0-beta.2 blocker.
- **In flight:** The local-models sequence (#8649 llama.cpp GPU + auto-update → #8647 MLX → #8648 console) remains open and unchanged in status; #8928 (custom decision model endpoints) and #8965/#8966 (cron workspace + code-mode context isolation) are first-time-contributor PRs in review—good sign of community onboarding.

## 4. Community Hot Topics
- **#8627 [CLOSED] Windows checkpoint/Git long-path + WeChat dependency ambiguity** — https://github.com/agentscope-ai/QwenPaw/issues/8627 — 4 comments; the most-discussed item today. Underlying need: robust cross-platform path handling and clearer dependency diagnostics in channel setup.
- **#8732 [OPEN] Appearance page for welcome screen/background customization** — https://github.com/agentscope-ai/QwenPaw/issues/8732 — 2 comments. Underlying need: personalization/branding of the empty-state chat, leveraging existing code paths.
- **#8929 [OPEN] MCP config page: add header form** — https://github.com/agentscope-ai/QwenPaw/issues/8929 — 2 comments. Underlying need: many MCP servers require header auth; raw JSON editing is unfriendly. Strong signal for MCP usability.
- **PR #8649 / #8647]** — the largest open effort (three-PR local-models feature stack); no comment data exposed, but XXL/L size makes it a strategic watch item: https://github.com/agentscope-ai/QwenPaw/pull/8649 and https://github.com/agentscope-ai/QwenPaw/pull/8647

## 5. Bugs & Stability (ranked by severity)
1. **#8969 [OPEN] Channel config save returns HTTP 200 but Scroll workspace fails to hot-reload (regression after #8532)** — https://github.com/agentscope-ai/QwenPaw/issues/8969 — **High**: silent config divergence (user believes saved; runtime uses old config). No fix PR yet.
2. **#8627 [CLOSED] Checkpoint service failure on Git long-path prefix; WeChat channel stuck at `DEPENDENCY_ENVIRONMENT_AMBIGUOUS` (Windows 2.3.0-beta.2)** — **High but resolved**: blocks checkpointing and WeChat on Windows; closed today.
3. **#8968 [OPEN] Windows ACP stdin-close integration test hangs during full pytest** — https://github.com/agentscope-ai/QwenPaw/issues/8968 — **Medium (CI/dev velocity)**: test-suite stall hurts contributor throughput.
4. **#8970 [OPEN] Windows shell integration tests use POSIX `printf`/`true` for success paths** — https://github.com/agentscope-ai/QwenPaw/issues/8970 — **Medium (test correctness)**: false coverage on PowerShell-backed subprocess.
5. **#8967 [OPEN] Windows Desktop (Tauri/WebView2): hardcoded Chinese date format, pasted images truncated to `C:\`, wide markdown tables clipped without scrollbar** — https://github.com/agentscope-ai/QwenPaw/issues/8967 — **Medium-High (UX regression)**: three distinct desktop rendering/attachment bugs, reproduced with non-English UI locale.

**Fix-PR coverage:** only #8627 has a closed resolution; #8969, #8968, #8970, and #8967 currently have no linked fix PRs.

## 6. Feature Requests & Roadmap Signals
- **#8732 Appearance/Settings Center customization** (welcome avatar, greeting text, layout, background) — likely candidate for a near-term console release; mostly wiring existing components.
- **#8929 MCP header form UI** — strong, small-scoped, high-demand; plausible for next minor version.
- **#8928 Custom decision model endpoints** (PR open) — enables custom providers as default decision models; likely to land pending review.
- **Local models omnibus (#8649/#8647/#8648)** — llama.cpp GPU controls, MLX engine, runtime auto-update; a larger feature likely slated for a 2.4/3.x milestone given XXL size and stacked dependencies.

Prediction: next release will most likely bundle MCP header UI, appearance settings, and the cron/code-mode fixes; local-models stack is the marquee multi-release feature.

## 7. User Feedback Summary
- **Windows desktop is the dominant pain point**: path/encoding edge cases, Tauri/WebView2 rendering, locale-dependent formatting, and test-suite instability all trace to Windows. Users on v2.3.x beta are doing real work (WeChat channel, pasted images, ACP) and hitting friction.
- **Pain points:** dependency errors are opaque (`DEPENDENCY_ENVIRONMENT_AMBIGUOUS`), channel config "saves" without effect, MCP setup requires raw JSON, desktop dates are not locale-aware.
- **Satisfaction signals:** rapid closure of #8627, accessibility fix #8854, and first-time contributors (#8965, #8966) suggest a welcoming project; customization and MCP-form requests are framed constructively with existing-code pointers.

## 8. Backlog Watch
- **#8649 / #8647 (local-models stack)** — open since 2026-11-09, size L/XXL, three-PR dependency chain; needs maintainer review sequencing to avoid bit-rot: https://github.com/agentscope-ai/QwenPaw/pull/8649 · https://github.com/agentscope-ai/QwenPaw/pull/8647
- **#8732 Appearance page** — open since 2026-11-14 with only 2 comments; a low-risk feature quietly aging: https://github.com/agentscope-ai/QwenPaw/issues/8732
- **#8928 Custom decision model endpoints** — first-time-contributor PR under review since 2026-11-26; ensure timely feedback to retain contributor: https://github.com/agentscope-ai/QwenPaw/pull/8928
- **#8969 hot-reload regression** — newest untriaged high-severity bug; recommend assignee within 48h.

*Data note: comment counts for PRs were unavailable (undefined); activity assessment is based on issue/PR volume and status transitions.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-11-29

## 1. Today's Overview

ZeroClaw shows **very high development velocity** today, with 50 PRs updated and 8 issues touched in the last 24 hours. However, the ratio is lopsided: only **1 PR was merged/closed** against **49 open PRs**, and only **1 issue was closed** against 7 still open — suggesting a large review backlog is accumulating. The bulk of activity is concentrated in a small number of prolific contributors (notably `tidux`, who authored the majority of today's 20 most-commented PRs), which raises a bus-factor and review-throughput concern. No new releases shipped. Several high-severity (S1) bugs around MCP startup and channel turn normalization surfaced or were resolved, indicating the project is actively hardening runtime and provider integration paths.

## 2. Releases

**None.** No new releases in the last 24 hours, and the "Latest Releases" section is empty. The most recent referenced stable line is `0.8.7`, with `master` at `0.9.0` (commit `d4a5d2afd`). No migration or breaking-change notes apply today.

## 3. Project Progress

Merged/closed activity today is minimal but meaningful:

- **PR #12188 [CLOSED]** — `fix(channels): keep a tool-result envelope intact when a follow-up turn follows it` by SwenChan. This directly addresses the root cause behind Issue #12187, preventing user turns from being merged into `role=tool` envelopes. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12188)
- **Issue #12187 [CLOSED]** — The paired S1 bug ("permanently poisoning the conversation on strict providers") was closed, confirming the fix landed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12187)

**Features advancing (still open, not yet merged):**
- `#12776` feature-flagged macOS `computer_use` tool + OpenRouter image delivery — [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12776)
- `#12784` native local Turso memory backend preview (draft for design feedback) — [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)
- `#12440` host-mediated agent wake dispatch (`dispatch.wake`) — [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12440)
- `#12443` **breaking change**: IRC and Twitch channels moved out of the binary into registry plugins — [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12443)
- OIDC refresh-grant work progressing in stacked PRs `#12716` → `#12717` — [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12717)

## 4. Community Hot Topics

Comment counts are sparse across most items (many show `undefined`), so "hotness" is best inferred from update frequency, label weight, and cross-references rather than raw engagement.

| Item | Signal | Link |
|---|---|---|
| **Issue #12187** (CLOSED) | 3 comments, S1, cross-linked to a fix PR | [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) |
| **Issue #12104** | 2 comments, OpenAI Responses drops tool-result images | [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) |
| **Issue #11005** | 2 comments, security/observability RPC denials, long-lived (since Sep) | [#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005) |
| **PR #12785** | fix(security): remediate P0/P1 audit findings across the stack — highest-impact open PR | [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785) |
| **PR #12596** | browser credential/TOTP scoping, XL, multi-PR dependency chain | [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) |

**Underlying needs analysis:** The dominant themes are (a) **provider-compatibility correctness** (tool envelopes, image attachments, `name` fields on Groq/OpenAI), (b) **security hardening** (P0/P1 audit remediation, RPC denial reasons, browser credential scoping), and (c) **modularity** (moving channels to WASM plugins, feature-flagging risky tools like `computer_use`). Contributors are clearly pushing ZeroClaw toward a hardened, plugin-extensible, multi-provider architecture.

## 5. Bugs & Stability

Ranked by reported severity:

| Severity | Issue | Component | Status | Fix PR? |
|---|---|---|---|---|
| **S1** | [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) — gateway does not answer `/health` during startup while MCP tool listings connect, so **liveness probes restart the daemon during an MCP outage** | gateway/api | OPEN | None yet |
| **S1** | [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187) — cached-turn normalization poisons conversation on strict providers | channel | CLOSED | ✅ #12188 |
| **S2** | [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) — transient MCP failure at startup (429/503/refused) leaves agent without MCP tools until restart, `/health` stays green | tools | OPEN | None yet |
| **S2** | [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) — OpenAI Responses drops tool-result image attachments | provider:openai | OPEN | Related #12776 adds image delivery |
| **Unrated** | [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) — `PairingDialog` caps at 6 digits while `PairingCodePolicy` defaults to 32, breaking dashboard pairing | web/gateway | OPEN | Maybe #12788 touches pairing |

**Regression note:** #12767 and #12766 both state *"Regression? Unknown"* but were **first observed on v0.8.7** — the MCP startup/LB interaction looks like a persistent, possibly under-triaged class of production failure. #12766 is the most concerning open item: a Kubernetes liveness-probe loop that can restart the daemon during any MCP dependency outage.

**Recent PR fixes relevant to stability:** #12787 (parser: quoted close tags inert), #12786 (memory forget scoping), #12782 (owner-scoped supersession), #12778 (allowed_commands parsing), #12704 (carry paired tool name for Groq).

## 6. Feature Requests & Roadmap Signals

Signals point toward the following likely next-version themes:

- **Desktop computer-use** — Tracker [#11015](https://github.com/zeroclaw-labs/zeroclaw/issues/11015) coordinates the accepted `#6909` implementation; PR [#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) already lands a feature-flagged macOS `computer_use` tool. **Strong candidate for next minor.**
- **Plugin/channel modularization** — PR [#12443](https://github.com/zeroclaw-labs/zeroclaw/pull/12443) (breaking) moves IRC/Twitch to WASM plugins; the `dispatch.wake` host-mediated waking (#12440) extends the plugin model. Expect more built-ins to migrate.
- **OIDC / identity hardening** — Stacked OIDC refresh-grant PRs (#12716/#12717) plus browser voice for OIDC sessions (#12459, currently blocked).
- **Goal V1 RPC surface** — PR [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) ("Goal commands to RPC and ZeroCode clients", proposal 7/12) signals a multi-part feature series.
- **Hardware cleanup** — [#12662](https://github.com/zeroclaw-labs/zeroclaw/issues/12662) requests removal of unreachable Raspberry Pi LED tools (dead-code pruning rather than new capability).
- **Local Turso memory backend** — Draft PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) is explicitly seeking design feedback; may or may not land.

**Prediction:** The next release is most likely to include the computer-use tool (feature-flagged), the IRC/Twitch plugin migration (breaking), and a batch of security/parser fixes — with OIDC and Goal V1 landing in a subsequent cycle given their stacked-PR maturity state.

## 7. User Feedback Summary

- **Provider-compatibility friction is the loudest pain point.** Users run ZeroClaw against strict providers (Groq, OpenAI Responses, OpenAI-compatible) where malformed tool envelopes cause hard failures. #12104, #12187, and #12704 all stem from this — agents become unusable when a tool result is mangled.
- **Production deployment reliability is a real concern.** The pair of MCP-startup bugs (#12766, #12767) come from a real Kubernetes/container operator (`tw-360vier`), revealing that health checks and MCP connection handling interact badly during dependency outages. `/health` reporting green while tools are silently absent is especially damaging for trust in observability.
- **Security posture matters to contributors.** The P0/P1 audit remediation (#12785), RPC denial reasons (#11005), and browser credential scoping (#12596) show an active, security-conscious user base willing to invest in hardening.
- **Onboarding papercuts exist.** #12783 (6-digit vs 32-digit pairing code mismatch) is a simple but blocking UX bug for new users deploying containers.
- **Satisfaction signal:** The volume of polish PRs (parser edge cases, docker pairing defaults, test flakiness fix #12721) suggests engaged maintainers/contributors, but the 49:1 open-to-merged PR ratio and comments showing `undefined`/0 👍 indicate **low external engagement and possible review bottleneck**.

## 8. Backlog Watch

Important items needing maintainer attention:

- **[#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) (S1, OPEN, no fix PR)** — Kubernetes liveness restart loop during MCP outage. Highest-priority unaddressed bug.
- **[#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) (S2, OPEN, no fix PR)** — Silent MCP tool loss at startup with green `/health`. Directly undermines observability guarantees.
- **[#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005)** — Open since **2026-09-20** (~2 months), still `status:in-progress`; stable RPC denial identifiers. Acknowledged as remainder of a prior review.
- **[#11015](https://github.com/zeroclaw-labs/zeroclaw/issues/11015)** — Desktop computer-use tracker, open since **2026-09-20**; carrying the first implementation slice.
- **[#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)** — Goal V1 RPC PR open since **2026-10-19**, explicitly a draft "no passing whole-PR verdict"; needs review bandwidth.
- **[#12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459)** — `status:blocked` + `do-not-merge`; browser voice for OIDC sessions is stuck awaiting dependency work.
- **Review bottleneck overall** — With 49 open PRs vs 1 merged, and heavy concentration under a single author (`tidux`), the project would benefit from broadening the reviewer pool to avoid stalling the strong pipeline of features and fixes described above.

---
*Data source: github.com/zeroclaw-labs/zeroclaw, snapshot 2026-11-29. Comment/reaction counts were partially unavailable in the source data and are noted where missing.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*