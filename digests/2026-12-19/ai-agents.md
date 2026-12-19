# OpenClaw Ecosystem Digest 2026-12-19

> Issues: 453 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-19 00:19 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-19

## 1. Today's Overview

OpenClaw shows very high activity: **453 issues** and **500 PRs** updated in the last 24 hours, with two releases (v2026.12.18-beta.1 and v2026.12.15). The merged/closed ratio is healthy — 269 of 500 PRs were merged or closed, and 199 of 453 issues were closed — indicating an active maintainer merge pipeline rather than a growing stale backlog. However, the issue tracker is dominated by long-lived P1/P2 regressions around session state, prompt-cache invalidation, message loss, and Gateway resource usage, many open since September–November. Overall health is **strong on throughput, strained on stability**: the project is shipping fast, but a cluster of systemic session/context bugs remains unresolved and is visibly frustrating power users.

## 2. Releases

### v2026.12.18-beta.1
- **Knowledge memory import overhaul** (#223912, #215320, thanks @daniel-lxs): switch to Knowledge and import saved memories for every agent in one pass, or import LanceDB memories for just the selected agent.
- **Guest tool-call approval**: session creators can approve a guest's tool call once, or allow the tool for the rest of the session/turn.
- Beta release — no explicit breaking changes or migration notes provided in the release body.

### v2026.12.15
- **iOS Side Chat** (#220405, related #220404, thanks @vyctorbrzezowski): on iPhone, open Side Chat to ask about a saved conversation without interrupting the agent's work.
- **Mid-turn steering for ACP agents** (#218270): send a correction while an ACP agent is working; it can act on it mid-turn if the harness supports steering.

*No breaking changes or migration steps were documented in either release.*

## 3. Project Progress

Merged/closed PRs today (269 total; notable items):

- **#227543 [CLOSED]** — fix: keep finished helpers from rerunning after a restart (background helper recovery-marker identity fix). [PR #227543](https://github.com/openclaw/openclaw/pull/227543)
- **#227571 [CLOSED]** — fix(codex): preserve queued worker replies across interruptions. [PR #227571](https://github.com/openclaw/openclaw/pull/227571)
- **#227568 [CLOSED]** — perf(workspaces): keep source paths compressed between workers. [PR #227568](https://github.com/openclaw/openclaw/pull/227568)
- **#227487 [CLOSED]** — docs: point CLI, setup and installer links at current docs pages. [PR #227487](https://github.com/openclaw/openclaw/pull/227487)
- **#227569 [CLOSED]** — test: remove duplicate FAL geometry rejection case. [PR #227569](https://github.com/openclaw/openclaw/pull/227569)
- **#227557 [CLOSED]** — fix(doctor): recheck maintenance authority inside its owner scope. [PR #227557](https://github.com/openclaw/openclaw/pull/227557)

Also closed: **#226640** (dependency check failing on test-only internal exports), **#159094** (state-lifecycle lease ownership conflict), **#207674** (Windows update/Doctor task refresh), **#195456** (Android raw model id chip), **#217241** (native iOS push feature request — closed), plus several stale update-failure reports.

**Features advancing:** Knowledge memory provider runtime (#227574), browser sign-in handoff to the agent (#218594), Crabbox lease management in Control UI (#227468), draft-file persistence on goal edit reload (#227550), and honoring conversation communication settings in detached automations (#227418).

## 4. Community Hot Topics

1. **[#185111 — Large-session context reads scan full transcript before applying model-context limits](https://github.com/openclaw/openclaw/issues/185111)** (32 comments, P1, diamond lobster). 231,865-event Telegram session incurs 19–25s context snapshot reads. Underlying need: **scalable long-session performance** — power users run months-long sessions and the read path scales linearly.
2. **[#143017 — Prompt-cache: five ways a persistent session rewrites its prefix](https://github.com/openclaw/openclaw/issues/143017)** (28 comments, P2). 21.3M cache-write tokens measured. Underlying need: **cost predictability** — cache invalidation directly translates to real API spend.
3. **[#203442 — Doctor fails "Plugin deepseek Doctor source must be prepared before loading"](https://github.com/openclaw/openclaw/issues/203442)** (27 comments, CLOSED, P0, ux-release-blocker). Update activation path broken between 2026.11.4 → 2026.11.10-beta.1. Now closed, but a release-blocking update failure.
4. **[#181662 — npm update keeps Gateway stopped ~19 min](https://github.com/openclaw/openclaw/issues/181662)** (25 comments, P2, crash-loop). Downtime grows each release. Underlying need: **zero-downtime upgrades** for always-on assistant deployments.
5. **[#150238 — Context budget / skip policy for Skill Workshop Experience Review](https://github.com/openclaw/openclaw/issues/150238)** (22 comments, P2, needs-product-decision). Underlying need: **guardrails for background learning features** that reuse foreground context.
6. **[#209231 — Show the OpenClaw version each docs page applies to](https://github.com/openclaw/openclaw/issues/209231)** (20 comments, P2). Docs built from `main` describe behavior users' installed releases don't have.

**Signal:** the community's dominant concerns are *long-session performance, prompt-cache/cost efficiency, and upgrade reliability* — not missing features.

## 5. Bugs & Stability

Ranked by severity (open unless noted):

| Severity | Issue | Impact | Fix PR? |
|---|---|---|---|
| **P0** (closed) | [#203442 Doctor source must be prepared before loading](https://github.com/openclaw/openclaw/issues/203442) | Update activation blocked | Closed today |
| **P1** | [#185111 Large-session context reads scan full transcript](https://github.com/openclaw/openclaw/issues/185111) | 19–25s stalls on big sessions | No |
| **P1** | [#211588 Plugin loads recopy every package on Gateway main thread](https://github.com/openclaw/openclaw/issues/211588) | 2.5–11.7s stalls | No (partial: #226472) |
| **P1** | [#169797 Gateway uses ~2.5x memory of 2026.9.4](https://github.com/openclaw/openclaw/issues/169797) | Memory regression, slower start/first reply | No |
| **P1** | [#162811 Native Codex model placeholder rejects valid OAuth](https://github.com/openclaw/openclaw/issues/162811) | Auth-provider failure | No |
| **P1** | [#201592 Inbound chat during running turn kills turn with SqliteTranscriptMutationConflictError](https://github.com/openclaw/openclaw/issues/201592) | Session-state / message loss | No |
| **P1** | [#153354 Private parent completions rotate native Codex threads](https://github.com/openclaw/openclaw/issues/153354) | Session state, message loss | No |
| **P1** | [#164979 GPT-Live outbound calls: callee "hello" precedes opening line](https://github.com/openclaw/openclaw/issues/164979) | Double/invented greetings | No |
| **P1** | [#162087 Scheduled announce fails for pre-9.7 account-mode jobs](https://github.com/openclaw/openclaw/issues/162087) | Message loss | No |
| **P1** | [#213522 WhatsApp channel disconnects every ~10 min (status=500)](https://github.com/openclaw/openclaw/issues/213522) | Message loss, fixed cadence | No |
| **P2** | [#181662 npm update keeps Gateway stopped ~19 min](https://github.com/openclaw/openclaw/issues/181662) | Crash-loop/downtime | No |
| **P2** | [#143017 Prompt-cache prefix rewrites](https://github.com/openclaw/openclaw/issues/143017) | Cost | No |
| **P2** | [#211218 GitHub publication fails: missing verified_email_json column](https://github.com/openclaw/openclaw/issues/211218) | Session-state schema drift | No |
| **P2** | [#207443 memory-core dreaming deep phase can never promote](https://github.com/openclaw/openclaw/issues/207443) | Feature permanently blocked | No |
| **P2** | [#211162 Session observer 300-token budget counts reasoning tokens](https://github.com/openclaw/openclaw/issues/211162) | Self-disables with thinking models | No |

**Pattern:** most P1 bugs are **session-state / message-loss / context-integrity** issues, several with reproduction evidence but **no fix PR yet** — the most important stability risk area. Two related performance fixes are in flight (#226472 plugin install diagnostics off Gateway thread; #227568 workspace path compression).

## 6. Feature Requests & Roadmap Signals

- **[#212013 — Gateway setting for which agent/session forwarded phone notifications go to](https://github.com/openclaw/openclaw/issues/212013)** (P2, needs-product-decision, linked PR open) — operators want to split Gateway upkeep ownership from user-facing traffic ownership.
- **[#195187 — Traverse eligible profiles after subscription exhaustion before model fallback](https://github.com/openclaw/openclaw/issues/195187)** (P2) — multi-account operators want graceful quota failover.
- **[#213426 — Expose host-verified Discord guild and channel type to tool plugins](https://github.com/openclaw/openclaw/issues/213426)** (P2, needs-security-review) — authenticated guild-level channel permissioning.
- **[#195553 — Signal: support sending native polls](https://github.com/openclaw/openclaw/issues/195553)** (P3, linked PR open) — structured agent→user questions on Signal.
- **[#195276 — Addressable Control UI announcement inboxes](https://github.com/openclaw/openclaw/issues/195276)** (P3).
- **[#217125 — OpenAI model discovery uses audio-only API-key profile](https://github.com/openclaw/openclaw/issues/217125)** (P2, bug-shaped feature gap).

**Prediction:** items with linked PRs already open (#212013, #195553, #211007) are the most likely to land next. Multi-account quota rotation (#195187, #195188) and the Discord permissioning request (#213426) are strong candidates for the following cycle given repeated operator demand.

## 7. User Feedback Summary

**Pain points:**
- **Upgrade friction is the loudest theme**: 19-minute Gateway downtime (#181662), Doctor activation failures (#203442, #207674), update-failure reports (#195362, #195281), and removed settings not surfaced in upgrade output (#227377).
- **Long-session degradation**: multi-second to ~25s context reads (#185111), prompt-cache prefix rewrites costing 21.3M write tokens (#143017), and non-append-only provider request arrays (#198634, #209249) show users running production-scale persistent sessions.
- **Message loss / session-state corruption**: subagent completions lost (#155119, #165920), turns killed by transcript conflicts (#201592), and 11 spurious undelivered notices (#195436).
- **Always-on reliability**: macOS LaunchAgent requiring login (#51860), WhatsApp disconnects on a 10-minute cadence (#213522).

**Satisfaction signals:** users clearly rely on OpenClaw for **production, always-on, multi-channel assistant deployments** (Telegram, WhatsApp, Discord, iOS, Slack). Feature requests are sophisticated (quota rotation, CIMD OAuth, guild-scoped permissions), indicating an experienced operator base. Dissatisfaction concentrates on **stability regressions and cost efficiency**, not on capability gaps.

## 8. Backlog Watch

Long-unanswered or high-value items needing maintainer attention:

- **[#51860 — gateway install/status hardcodes ~/Library/LaunchAgents](https://github.com/openclaw/openclaw/issues/51860)** — open since **2026-03-21**, stale, needs-security-review, needs-product-decision, 2 👍. Critical for boot-without-login macOS servers; nearly 9 months old.
- **[#60892 — stale_running tasks remain in ledger, cannot be cleared](https://github.com/openclaw/openclaw/issues/60892)** — opened **2026-04-04**, closed today after ~8 months; worth verifying the resolution generalizes.
- **[#143017 — Prompt-cache prefix rewrites](https://github.com/openclaw/openclaw/issues/143017)** — open since **2026-09-09**, 28 comments, `not-repro-on-main` but production evidence cited; needs a maintainer decision on whether it's still real on `main`.
- **[#150238 — Context budget / skip policy for Skill Workshop](https://github.com/openclaw/openclaw/issues/150238)** — since **2026-09-16**, needs-product-decision.
- **[#162087 — Scheduled announce account-mode regression](https://github.com/openclaw/openclaw/issues/162087)** — since **2026-09-30**, P1, needs-security-review, no fix PR.
- **[#153354 — Codex thread rotation on sender ownership change](https://github.com/openclaw/openclaw/issues/153354)** — since **2026-09-20**, P1, source-repro, no fix PR.
- **[#195187 / #195188 — Quota-aware profile rotation](https://github.com/openclaw/openclaw/issues/195187)** — since **2026-11-08**, needs-product-decision; paired feature requests signal real operator demand.

**Recommendation:** the highest-leverage maintenance action is to triage the cluster of P1 session-state/message-loss issues (#153354, #162087, #201592) and the long-running macOS service issue (#51860), which together represent the largest unaddressed reliability risk relative to their age and impact.

---

## Cross-Ecosystem Comparison

# Cross-Project Ecosystem Report — Personal AI Assistant / Agent Open-Source Landscape
**Date: 2026-12-19** | Projects: OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source ecosystem on 2026-12-19 is in a **post-feature-parity, pre-reliability-maturity** phase: the headline capabilities (multi-channel delivery, persistent memory, tool use, multi-agent delegation, computer-use) are broadly present across projects, and community energy has shifted from "what can it do" to **"does it hold up under production load."** The most active projects are simultaneously shipping fast and grappling with systemic stability debt — long-session performance, prompt-cache cost, upgrade friction, and resource leaks recur independently across codebases, suggesting **shared architectural bottlenecks rather than project-specific bugs.** A distinct split is visible between **operator-grade, always-on multi-channel deployments** (OpenClaw, Hermes, ZeroClaw) and **context-budget-conscious, cost-aware single-user tooling** (QwenPaw), with security hardening emerging as a coordinated theme across all active projects. IronClaw was dormant in this window, illustrating how quickly momentum concentrates among a few leaders.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Merge/Close Rate | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 453 (199 closed) | 500 (269 merged/closed) | ~54% PR, ~44% issue | v2026.12.18-beta.1 + v2026.12.15 | **8.5 / 10** — high throughput, P1 stability strain |
| **Hermes Agent** | 50 (2 closed) | 50 (6 merged/closed) | ~12% PR | v1.0.7 stable + v1.0.6 canary | **7.0 / 10** — active but regression wave |
| **IronClaw** | 0 | 0 | — | None | **N/A — dormant** |
| **QwenPaw** | 25 | 33 (8 merged/closed) | ~24% PR | 2.3.1 / 2.3.2b1 (no new release) | **7.5 / 10** — healthy, upgrade-path risk |
| **ZeroClaw** | 13 (5 closed) | 50 (1 merged/closed) | **2% PR** — review bottleneck | None | **6.5 / 10** — high velocity, low throughput |

\* Health score is a composite of throughput, merge pipeline health, release cadence, open critical bugs, and contributor responsiveness — not an official project metric.

**Key read:** OpenClaw operates at roughly **10x the issue volume** of its nearest peer and maintains a healthy merge ratio, but carries the largest absolute count of unresolved P1 regressions. ZeroClaw's 49:1 open-to-merged PR ratio is the ecosystem's clearest **maintainer-bandwidth bottleneck**. Hermes shows a responsive core maintainer (`teknium1`) but a rising P2/P3 backlog.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of contribution and release cadence** — 500 PRs touched and two releases in 24h is unmatched; no other project in this set approaches that volume.
- **Broadest channel surface** — Telegram, WhatsApp, Discord, Slack, iOS Side Chat, Android, native push, ACP steering. Hermes is the closest peer but skews Desktop/Windows-estate.
- **Mature operator feature set** — guest tool-call approval, per-session steering, Gateway/maintenance-owner separation, multi-account quota rotation requests all signal an **enterprise/ops-oriented** user base.

**Technical approach differences:**
- OpenClaw is **Gateway-centric** — a long-running daemon mediates sessions, plugins, and channel fan-out. This is the architectural root of several P1s (Gateway memory regression #169797, plugin recopy on main thread #211588, 19-min upgrade downtime #181662).
- Hermes is **Desktop-shell-centric** (redesign #163051 is now its largest single pain cluster), QwenPaw is **console/Hub-centric** with a runtime-image model, and ZeroClaw is mid-refactor toward a **modular Rust crate architecture** (#12697).

**Community size comparison:**
- OpenClaw's issue/PR volume implies a user base at least **an order of magnitude larger** than Hermes, QwenPaw, or ZeroClaw. Its feature requests are the most operationally sophisticated in the set (CIMD OAuth, guild-scoped permissions, quota-aware profile rotation), consistent with a base of **professional, multi-account, always-on operators.**
- Trade-off: that size produces the ecosystem's loudest **upgrade-friction and cost-efficiency** complaints.

---

## 4. Shared Technical Focus Areas

Four requirements recur independently across multiple projects — the strongest signal that these are **industry-level gaps**, not local bugs:

1. **Long-session / context-window performance**
   - *OpenClaw* #185111 (19–25s context reads on 231k-event sessions), #143017 (21.3M cache-write tokens).
   - *QwenPaw* #9323 (22.6k chars of skill catalog injected per turn), #9361 (2-char input pulls 14k chars of memory), #6286 (8–10k tokens/turn of tool descriptions).
   - *ZeroClaw* #13486 (150% CPU after ~327-message sessions).
   - **Need:** budgeted, lazy, and gated context assembly across tools, skills, and memory.

2. **Upgrade / migration reliability**
   - *OpenClaw* #181662 (19-min Gateway downtime), #203442 (Doctor activation block, now closed), #207674.
   - *QwenPaw* #9318/#9319/#9283 (Hub/image upgrade wipes plugin deps and GPU passthrough).
   - *Hermes* #172748 (Windows elevated-update ACL repair hangs 30+ min).
   - **Need:** zero-downtime, state-preserving upgrades with surfaced migration output.

3. **Resource leaks in always-on deployments**
   - *Hermes* #46082 (dashboard memory leak → 5.2 GB OOM, **open 6 months**), #83092 (FD/socket leak).
   - *OpenClaw* #169797 (Gateway ~2.5x memory vs. 2026.9.4).
   - **Need:** leak instrumentation and periodic-restart mitigation for long-uptime gateways.

4. **Session-state / message-loss integrity**
   - *OpenClaw* #201592 (turn killed by SqliteTranscriptMutationConflictError), #153354, #162087, #213522 (WhatsApp drops every ~10 min).
   - *Hermes* #164405 (gateway restart strands conversations mid-turn), #160581 (mobile shows finished sessions as running).
   - *QwenPaw* #9335 (Windows PermissionError on session create).
   - **Need:** idempotent, append-only, conflict-tolerant transcript mutation.

5. **Security hardening (newer, coordinated swell)**
   - *Hermes* filed a 7-issue P3 security sweep on Dec 18 alone (MCP trust, `.inetloc` handling, IPv4 octal bypass).
   - *ZeroClaw* has OIDC/DPoP (#13480, #13484), approval-callback hardening (#13482), and scoped secrets (#12373) in active review.
   - *QwenPaw* caught a real credential leak to ACP clients (#9345) and fixed it within a day (#9350).
   - **Need:** consistent trust boundaries for MCP resources, link handling, and credential exposure.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary user** | Always-on multi-channel operators / enterprises | Self-hosted Windows estates, Desktop power users | Cost-conscious single/multi-user console users | Security-conscious contributors / self-hosters |
| **Architecture** | Gateway daemon + plugins, multi-channel | Desktop shell + `hermes serve` gateway | Console + Hub runtime images | Rust, mid-refactor into modular crates |
| **Feature focus** | Channel breadth, session steering, ops controls | Desktop copilot, computer-use, live docs | Context budgeting, i18n, channel formatting | Auth (OIDC/DPoP), sandboxing, secrets |
| **Dominant pain** | Upgrade downtime, prompt-cache cost, session integrity | Desktop redesign regressions, chronic leaks | Fixed per-turn token overhead, upgrade fragility | Review throughput, scheduling honesty |
| **Community character** | Large, professional, operator-heavy | Vocal, technically sophisticated, frustrated-but-committed | Contributor-friendly, i18n/channel contributors | Contributor-led, security RFCs, maintainer-bandwidth-constrained |

**Distinctive bets:**
- OpenClaw bets on **channel ubiquity and operator controls**.
- Hermes bets on a **Desktop copilot experience** (Skydive-style live voice/screen requests in #170370).
- QwenPaw bets on **cost efficiency and context discipline** as a first-class product concern — likely the most differentiated strategic position in the set.
- ZeroClaw bets on **modular Rust architecture and a hardened trust boundary**.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

| Tier | Projects | Characteristics |
|---|---|---|
| **Tier 1 — High-velocity, high-throughput** | **OpenClaw** | 10x volume, healthy merge pipeline, two releases/day capability, but carrying largest P1 debt. |
| **Tier 2 — High-velocity, review-constrained** | **Hermes**, **ZeroClaw** | Strong contributor inflow, but merge throughput (6 and 1 today) lags contribution. Hermes' regression wave and ZeroClaw's 49-open PR pileup both signal **maintainer bandwidth as the binding constraint.** |
| **Tier 3 — Steady stabilization** | **QwenPaw** | Moderate volume, ~24% merge rate, coherent roadmap coalescing around context-budget discipline. |
| **Tier 4 — Dormant** | **IronClaw** | No activity; momentum risk. |

**Rapidly iterating:** OpenClaw, ZeroClaw (architecture refactor), Hermes (Desktop regression fixes).
**Stabilizing:** QwenPaw (focused patch cycle around 2.3.x), Hermes (v1.0.7 roll-up of 148 PRs).

**Maturity signal:** The presence of **trackers** (OpenClaw issue clusters, Hermes #163051 Desktop tracker, ZeroClaw #12697 runtime split) indicates projects large enough to need coordination meta-work — a maturity marker, but also a sign that quality-assurance is straining under growth.

---

## 7. Trend Signals

Extracted from community feedback across all five projects, these are the trends most valuable to **AI agent developers**:

1. **Reliability is the new feature.** Every active project's loudest complaints are stability, not capability. Developers should treat **session-state integrity, upgrade path safety, and leak-free long runs** as primary design constraints, not afterthoughts.

2. **Context cost is a first-class product metric.** QwenPaw users are literally measuring chars-per-turn for skill catalogs, tool descriptions, and memory recall. The ecosystem is converging on **budgeted, lazy, gated context assembly** — expect this to become a shipped feature category across projects, not just a complaint.

3. **Always-on deployments break naive architectures.** Multi-month sessions, multi-channel fan-out, and 19h+ gateway uptimes expose linear read paths, cache-prefix rewrites, and FD/socket leaks. **Append-only, conflict-tolerant transcript storage and leak instrumentation** are becoming table stakes.

4. **Upgrade friction erodes trust faster than missing features.** Documented-but-broken configs (ZeroClaw #11589 `cost.allow_override` read by nothing), silent scheduling failures (#13493), and 19-minute Gateway downtime (#181662) all produce **trust damage disproportionate to their scope.**

5. **Security is going from deferred to coordinated.** The Dec-18 Hermes security sweep, ZeroClaw's OIDC/DPoP work, and QwenPaw's fast ACP-leak fix suggest the ecosystem is entering a **hardening phase** — MCP trust boundaries, link handling, and credential exposure are the emerging battlegrounds.

6. **Maintainer bandwidth is the ecosystem-level bottleneck.** ZeroClaw's 2% merge rate, Hermes' rising P2/P3 backlog, and QwenPaw's stalled PRs (#8626, #8628, #9133 open for weeks) all point to **review capacity, not contributor interest, as the limiting factor** — a signal for anyone evaluating project sustainability.

7. **The multilingual, multi-platform, self-hosted operator is the emerging core persona.** Requests for i18n, Windows ACL repair, exFAT support, Nvidia GPU passthrough, and multi-account quota rotation show the user base is **production operators**, not hobbyists — and tooling must reflect that.

---

*Report compiled 2026-12-19 from project digests covering OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw. Health scores are analyst composites, not official metrics.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-19** | Repository: [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent is in a high-velocity stabilization phase following the rollout of its v1.0.7 stable release and a `v1.0.6` canary build. Activity is intense: **50 issues updated** (48 open, 2 closed) and **50 PRs touched** (44 open, 6 merged/closed) in the last 24 hours. The dominant theme is the **Desktop redesign regression wave** tracked in issue #163051, which continues to generate bug reports across UI, sessions, streaming, and security surfaces. Roughly a third of today's PRs are security/hardening fixes (MCP trust, URL safety, Windows ACL, WebSocket handling), reflecting a maturing project tightening its perimeter. Overall project health is **good but stressed** — maintainer `teknium1` is personally active across multiple P1/P2 fixes, indicating a responsive core team, though a rising backlog of P2/P3 issues suggests triage debt.

---

## 2. Releases

### ✅ v1.0.7 (Stable) — Released Dec 17, 2026
A **patch/roll-up release** consolidating **148 PRs merged since v1.0.6** into stable channels:
- Desktop apps: macOS (.dmg/.zip), Windows installers, Linux AppImages
- Microsoft Store app
- CLI, Docker, and Hermes Cloud

> **Migration notes:** No breaking changes reported; this is a cumulative stability roll-up. Users on 1.0.4–1.0.6 are advised to update to receive the 148 merged fixes, several of which address Desktop streaming and session-state defects.

### 🟡 canary.20261218T064609Z-v1.0.6 (Canary) — Released Dec 18, 2026
A timestamped canary build for v1.0.6 line, with download table (`HERMES_BUILDS_TABLE`) for macOS Apple Silicon and other targets. Canary channel is appropriate for users testing pre-stable fixes.

**Assessment:** The two simultaneous release tracks (stable 1.0.7 + canary on 1.0.6) suggest an active release-engineering practice, though the canary being versioned *below* stable (1.0.6 canary vs 1.0.7 stable) may confuse channel semantics.

---

## 3. Project Progress

**Merged/closed PRs today (6):**

| PR | Title | Impact |
|---|---|---|
| [#159582](https://github.com/NousResearch/hermes-agent/pull/159582) | fix(persistence): keep chat's compression chain off subagent rows | Fixes P1 session/compression corruption |
| [#169717](https://github.com/NousResearch/hermes-agent/pull/169717) | Desktop sidebar re-renders only the row that changed | **Performance win** — eliminates full-tree re-render on every chat turn |
| #172881 (issue, closed) | Auto-decomposer loop on `needs_input` cards | Kanban block-loop escalation resolved |
| #170745 (issue, closed) | Desktop folds away completed answer | Closed via fix path |

**Notable PRs in flight (open, high-signal):**
- [#172887](https://github.com/NousResearch/hermes-agent/pull/172887) — `fix(desktop)`: keep agent output visible when turn folds into "Worked for" *(directly addresses #167353)*
- [#172748](https://github.com/NousResearch/hermes-agent/pull/172748) — Windows elevated-update ACL repair no longer hangs 30+ min
- [#172834](https://github.com/NousResearch/hermes-agent/pull/172834) — Quiet cron ticks no longer leave empty sessions
- [#150437](https://github.com/NousResearch/hermes-agent/pull/150437) — `/` menu selection stability fix

**Pattern:** Fixes heavily concentrate on **Desktop UX regressions** and **session/gateway resource leaks**.

---

## 4. Community Hot Topics

### 🔥 #163051 — [Tracker] Desktop redesign bugs/UX/regressions (20 comments, 👍4)
🔗 [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051)
The single most-discussed item. A **meta-tracker** for regressions introduced when the redesigned Desktop shell became default (#152168, merged Dec 2). This is the community's central coordination point for Desktop quality.

### #171300 — Remote-gateway WebSocket closed every ~30s (10 comments)
🔗 [Issue #171300](https://github.com/NousResearch/hermes-agent/issues/171300)
Affects **both CLI and MS Store builds** in self-hosted multi-client Windows estates. Gateway connection instability — high business impact for enterprise deployments.

### #171166 — Android voice message never sent through STT (10 comments, 👍2)
🔗 [Issue #171166](https://github.com/NousResearch/hermes-agent/issues/171166)
Voice notes arrive as plain `.m4a` file attachments; gateway never runs STT. Related to **#171603** below.

### #46082 — Dashboard memory leak → 5.2GB, OOM-killed (10 comments)
🔗 [Issue #46082](https://github.com/NousResearch/hermes-agent/issues/46082)
**Open since June 14, 2026** — a 6-month-old leak now at 5.2GB. Symptom of a long-dormant stability issue finally getting attention alongside #83092 (gateway FD/socket leak).

### #151619 — Safari webapp hangs on long prompts (9 comments, 👍2)
🔗 [Issue #151619](https://github.com/NousResearch/hermes-agent/issues/151619)
Web Lock name length >1024 chars during prepared-submission journal.

**Underlying needs:** Users are operating Hermes in **real, multi-user, self-hosted environments** (Windows estates, Safari, Android, multi-profile gateways) and are hitting **resource-exhaustion and transport-layer bugs** rather than feature gaps. The community is vocal and technically sophisticated, filing source-level reproductions.

---

## 5. Bugs & Stability

Ranked by severity:

### 🔴 P1 — Critical
| Bug | Link | Fix PR? |
|---|---|---|
| Gateway restart mid-turn pauses conversations indefinitely on messaging platforms (unknown_execution fence) | [#164405](https://github.com/NousResearch/hermes-agent/issues/164405) | No |
| Desktop chat stops auto-following newest reply (regression `a04d75b4a2`; partial fix insufficient) | [#171390](https://github.com/NousResearch/hermes-agent/issues/171390) | Partial (`#4596a3ebbf`) |
| Windows elevated update ACL repair hangs 30+ min, blocks launches | [#172748](https://github.com/NousResearch/hermes-agent/pull/172748) | ✅ PR open |

### 🟠 P2 — High
| Bug | Link |
|---|---|
| Desktop memory leak (5.2GB, OOM) — *open since June* | [#46082](https://github.com/NousResearch/hermes-agent/issues/46082) |
| Gateway FD + zombie-socket leak (16 FDs, 5 sockets / 19h) | [#83092](https://github.com/NousResearch/hermes-agent/issues/83092) |
| Remote-gateway WebSocket closed every ~30s | [#171300](https://github.com/NousResearch/hermes-agent/issues/171300) |
| Android voice message not transcribed | [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) |
| Mobile voice notes never auto-transcribed without ChatGPT sign-in | [#171603](https://github.com/NousResearch/hermes-agent/issues/171603) |
| Gateway re-parses every profile config.yaml on sidebar read (5–60s stalls) | [#166507](https://github.com/NousResearch/hermes-agent/issues/166507) |
| Mobile client keeps finished sessions "running" | [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) |
| Safari webapp covers output (100vh drift) | [#155008](https://github.com/NousResearch/hermes-agent/issues/155008) |
| Safari long-prompt hang (Web Lock >1024 chars) | [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) |

### 🟡 P3 — Security / Hardening (all filed Dec 18 by `Adolanium`)
A coordinated sweep of **desktop/security edge cases**, several with PRs:
- [#172829](https://github.com/NousResearch/hermes-agent/issues/172829) — inline HTML preview can run slash commands via `hermes.send()`
- [#172831](https://github.com/NousResearch/hermes-agent/issues/172831) — Desktop opens `.inetloc`/`.mobileconfig` from chat links (macOS)
- [#172819](https://github.com/NousResearch/hermes-agent/issues/172819) — untrusted MCP resource/prompt tools run without approval
- [#172817](https://github.com/NousResearch/hermes-agent/issues/172817) — URL safety check bypass via octal/hex IPv4 (`0177.0.0.1`)
- [#172833](https://github.com/NousResearch/hermes-agent/issues/172833) — NAT64/Teredo treated as public
- [#172826](https://github.com/NousResearch/hermes-agent/issues/172826) — `request.answer` settles requests owned by compute-host child
- [#172838](https://github.com/NousResearch/hermes-agent/issues/172838) — Google Chat: denied sender changes whose token uploads next file

**Assessment:** No new crash reports today, but **two chronic leaks (#46082, #83092)** remain unfixed for months and are the highest-risk stability debt. The P3 security sweep is excellent hygiene but warrants a coordinated maintainer response.

---

## 6. Feature Requests & Roadmap Signals

| Feature | Link | Signal Strength |
|---|---|---|
| **Live desktop copilot** (voice + real-time screen, Skydive-style) | [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | 👍3 — aligns with Hermes' existing computer-use + live-view |
| **Configurable "Send shortcut"** for desktop composer | [#152136](https://github.com/NousResearch/hermes-agent/issues/152136) | 👍3 — low-effort, high-demand |
| **Live-document plugin contract** for Excel/PowerPoint | [#120324](https://github.com/NousResearch/hermes-agent/issues/120324) | Enterprise signal |
| **Cron deliveries to named persistent chat** (vs transient "Scheduled delivery") | [#172456](https://github.com/NousResearch/hermes-agent/issues/172456) | New (Dec 18) |
| **Project-only recall** (memory isolation per project) | [PR #170154](https://github.com/NousResearch/hermes-agent/pull/170154) | ⚠️ In-flight, but isolation not fully verified |
| **Named image refs** (`@ref:<name>`) | [PR #169790](https://github.com/NousResearch/hermes-agent/pull/169790) | ⚠️ In-flight, security review pending |
| **Rust rewrite** (17-crate pure-Rust port) | [PR #172721](https://github.com/NousResearch/hermes-agent/pull/172721) | Experimental |
| **Decision-model approval pre-screen** for shell commands | [PR #172269](https://github.com/NousResearch/hermes-agent/pull/172269) / [PR #172884](https://github.com/NousResearch/hermes-agent/pull/172884) | Strong — tiered approval system |

**Prediction for v1.0.8/v1.1:** The **approval decision-model (#172269/#172884)** and **project-only recall (#170154)** are furthest along and likely to land. The **live desktop copilot** is a strong candidate for a v1.1 headline feature. The Rust rewrite (#172721) is exploratory and unlikely to merge soon.

---

## 7. User Feedback Summary

**Pain Points (dissatisfaction):**
- **Desktop redesign is the #1 source of friction** — #163051 alone aggregates many regressions; users report lost output (#167353), broken auto-follow (#171390), and fold-away bugs.
- **Resource leaks break long-running deployments** — a reporter running a 19h uptime gateway saw RSS balloon to 1.1GB; dashboard users were OOM-killed at 5.2GB.
- **Voice/STT on mobile is broken** for non-ChatGPT-auth users (#171166, #171603) — configured providers ignored, no fallback.
- **Safari webapp instability** (view drift, long-prompt hangs) frustrates browser-based users.
- **Gateway restarts silently strand conversations** on Discord/Telegram/WeChat/Slack (#164405).

**Use Cases Observed:**
- Self-hosted, multi-client Windows estates connecting to a single `hermes serve` gateway
- Multi-profile gateways (12 profiles) serving Desktop + iOS over Cloudflare tunnels
- Daily digest cron jobs delivering to mobile
- Android voice-note workflows
- Enterprise Excel/PowerPoint document editing

**Satisfaction signals (praise in context):**
- Users describe Hermes as a "strong central cockpit for memory, sources, skills, routing" (#120324)
- Feature requests are constructive and detailed (e.g., Skydive-style copilot), indicating invested power users
- The team's rapid PR turnaround (many fixes filed the same day issues appear) is implicitly valued

**Net sentiment:** Frustrated-but-committed. Users are not abandoning the project; they are stress-testing it and demanding stability.

---

## 8. Backlog Watch

These items are **old and high-impact** but still open, warranting maintainer prioritization:

| Item | Age | Concern |
|---|---|---|
| [#46082](https://github.com/NousResearch/hermes-agent/issues/46082) Dashboard memory leak (5.2GB) | **6 months** (Jun 14) | OOM-kill risk; no linked fix PR |
| [#83092](https://github.com/NousResearch/hermes-agent/issues/83092) Gateway FD/socket leak | **4 months** (Aug 10) | Requires periodic restarts |
| [#137597](https://github.com/NousResearch/hermes-agent/issues/137597) Worker exits rc=0 without kanban_complete/block | **2 months** (Oct 13) | Silent card stalls; protocol violation |
| [#120324](https://github.com/NousResearch/hermes-agent/issues/120324) Live-document plugin contract (Excel/PPT) | **3 months** (Sep 23) | Enterprise roadmap signal, no movement |
| [#151619](https://github.com/NousResearch/hermes-agent/issues/151619) Safari long-prompt hang | 6 weeks (Nov 9) | Has regression tests ready; needs owner |
| [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) Gateway control reads off serial queue | **~2 months** (Oct 25) | P2, stalled review |

**Recommendation to maintainers:**
1. **Close the loop on the two chronic leaks (#46082, #83092)** — assign owners and post ETA, as these undermine trust in long-running deployments.
2. **Consolidate the Desktop regression tracker (#163051)** — publish a burndown so users see progress against the redesign backlash.
3. **Triage the Dec-18 security sweep** (7 issues from `Adolanium`) — several are low-cost, high-credibility fixes.
4. **Address #144701** — a 2-month-stalled P2 gateway PR that affects WebSocket responsiveness.

---

*Digest generated from GitHub activity data for 2026-12-19. Links point to github.com/NousResearch/hermes-agent.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-19

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 25 issues and 33 PRs updated in the last 24 hours, though no new release was cut. The project is in a **stabilization phase around the 2.3.x line**: a cluster of upgrade-path bugs (Hub runtime image recreation, exFAT workspace failures, Windows session race conditions) is drawing significant attention and follow-up PRs. Meanwhile, a coherent theme is emerging around **context-budget discipline** — multiple issues and PRs target reducing fixed prompt overhead (skill catalogs, tool descriptions, memory recall) rather than adding new capabilities. Community contributions remain healthy, with first-time contributors and multi-author PRs landing on i18n, channel, and provider fixes. The overall trajectory is positive but reveals **regression risk in the 2.3.0/2.3.1 upgrade path** that maintainers should prioritize before the next release.

## 2. Releases

**No new releases in the past 24 hours.** The latest published line remains **2.3.1 / 2.3.2b1**, and several open bugs point to upgrade regressions (see Section 5). Maintainers should consider a patch release (2.3.2) once the Hub/runtime and workspace-startup fixes land.

## 3. Project Progress (Merged / Closed PRs Today)

Eight PRs were merged or closed in the last 24h. Highlights:

- **#9348** [CLOSED] `fix(console): add box-sizing: border-box to quoteResponse container` — resolves UI overflow of wide Markdown tables in quoted replies ([PR #9348](https://github.com/agentscope-ai/QwenPaw/pull/9348), fixes [#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330)).
- **#9349** [CLOSED] `fix(acp): hide internal scroll headlines` — an earlier attempt at the ACP secret-leak fix (superseded by [#9350](https://github.com/agentscope-ai/QwenPaw/pull/9350)).
- **#7993 / #7992 / #7986 / #7985** [CLOSED] — a batch of i18n and channel-formatting fixes (missing translation keys, WeCom table mis-detection, custom-endpoint context window). Long-lived small fixes finally closed.
- **#7592** [CLOSED] `feat(telegram): optional cleanup of intermediate messages` — default-off Telegram message cleanup feature from first-time contributor.

**In-flight features advancing (not yet merged):**
- **#9338** `feat(scroll): checkpoint long-running tool chains within a turn` — addresses input-window overflow from large tool-argument accumulations.
- **#9207** `feat(console): complete the background task lifecycle` — turns ephemeral `_bg_tasks` into persistent, owned task objects.
- **#9286** `feat(runtime): unify session messaging, steering and execution control` — large WIP refactor for "what happens when work arrives while the agent is busy."
- **#9355** `feat(hub): support NVIDIA GPU passthrough` — directly fixes the Hub YAML rejection bug #9318.

## 4. Community Hot Topics

The most active discussions cluster around **memory, context cost, and upgrade reliability**:

- **[#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)** (6 comments) — *Reference-counted archival for long-term memory.* Ties together the "Never forgets" README promise with the recurring "agent keeps forgetting" symptom (#7571). Core ask: TTLs, reference tracking, and decay for distilled memory entries. **This is the single most conceptually important issue open right now** — it reframes memory reliability as a lifecycle problem, not a retrieval problem.
- **[#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323)** (2 comments) — Skill catalog (level-1 metadata) budgeting/diagnostics/lazy loading. Real measurement cited: 89 enabled skills → ~22.6k chars injected every turn, exceeding all workspace prompt files combined (~15.2k). Strong signal for **context-budget governance**.
- **[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)** (1 comment) — Gate and budget automatic memory recall. Reports a 2-character confirmation word pulling ~14k chars of irrelevant memory into context. Pairs naturally with #9323.
- **[#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286)** [CLOSED] — disabling/customizing built-in tool descriptions (~8–10k tokens per request). Same cost theme, now closed.

**Underlying need:** users are hitting **fixed per-turn token overhead** from three independent sources (tool descriptions, skill catalog, auto-memory recall). Expect "context budget" to be a roadmap theme.

## 5. Bugs & Stability

Ranked by severity (data integrity / data loss first):

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| 🔴 Critical | [#9363](https://github.com/agentscope-ai/QwenPaw/issues/9363) | Agent deletes a folder during cleanup while README/source/tests still inside; no Git or backup | No |
| 🔴 Critical | [#9345](https://github.com/agentscope-ai/QwenPaw/issues/9345) | Hidden scroll headline leaks a full password to ACP clients after the visible reply masked it | **Yes** — [#9350](https://github.com/agentscope-ai/QwenPaw/pull/9350) |
| 🔴 High | [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | Container rebuild wipes `qwenpaw-creator` plugin deps → plugin permanently `failed` | No |
| 🔴 High | [#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) | Runtime image upgrade recreates `workspace/plugin_runtime` → installed PawApps `failed` | No (related to #9318 fix) |
| 🟠 Med-High | [#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336) | **2.3.1 regression**: workspaces on exFAT drive fail to start ("readonly database") | No |
| 🟠 Med-High | [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | 2.3.0 rejects existing `hub.yaml` (`gpu` extra input) and drops GPU passthrough | **Yes** — [#9355](https://github.com/agentscope-ai/QwenPaw/pull/9355) |
| 🟠 Medium | [#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) | Windows intermittent `PermissionError` on session creation via `ChatManager.get_or_create_chat()` (whole-file `chats.json` rewrite) | No |
| 🟠 Medium | [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | Remote relay WSS handshake returns 503 after auth (Mobile Web App, Desktop 2.3.1) | No |
| 🟡 Low-Med | [#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505) | Mission Mode spawns unbounded sub-sessions — no server-side iteration cap | No |
| 🟡 Low-Med | [#9359](https://github.com/agentscope-ai/QwenPaw/issues/9359) | Mission worker prompt conflicts with fork worktree isolation; `git commit -am` omits new files | No |
| 🟡 Low | [#9357](https://github.com/agentscope-ai/QwenPaw/issues/9357) | Mission controller prompt doesn't document how to pause for user input | No |
| ⚪ Trust | [#9344](https://github.com/agentscope-ai/QwenPaw/issues/9344), [#9352](https://github.com/agentscope-ai/QwenPaw/issues/9352), [#9353](https://github.com/agentscope-ai/QwenPaw/issues/9353), [#9364](https://github.com/agentscope-ai/QwenPaw/issues/9364), [#9365](https://github.com/agentscope-ai/QwenPaw/issues/9365) | A coherent cluster from one reporter: fabricated counts, dropped rest day, unrequested language switch, reading saved chat messages during disk checks, invented volunteer slots | No |

**Notable pattern:** a five-issue cluster from a single tester (YaoAnthony) describes **reliability/faithfulness failures** (agent narrating checks it didn't perform, inventing content, switching language). Individually low-severity, collectively a trust problem. Worth a maintainer read-through.

## 6. Feature Requests & Roadmap Signals

Requests trending toward **cost, configurability, and isolation**:

- **Dedicated model for auto chat titles** — [#9354](https://github.com/agentscope-ai/QwenPaw/issues/9354) / PR [#9358](https://github.com/agentscope-ai/QwenPaw/pull/9358). **Likely next version** (PR open, small, config-only change).
- **Skill catalog budgeting + lazy loading** — [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323). High signal, no PR yet.
- **Gated/budgeted auto-memory recall** — [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361). Overlaps with #8882; a unified "context budget" config could ship together.
- **Per-job `thinking_level` for cron jobs** — [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) (PR open since Nov 8).
- **Per-turn context injected into shell subprocess env** — [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341). Small surface, clear use case.
- **Model fallback metadata in chat responses** — [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) (first-time contributor, open since Nov 8).

**Prediction:** the next minor release will likely bundle the **auto-title model slot (#9358)**, **Hub GPU passthrough (#9355)**, and **ACP headline stripping (#9350)**, with the **context-budget family (#8882/#9323/#9361)** as a larger multi-PR effort thereafter.

## 7. User Feedback Summary

**Pain points (real usage):**
- **Upgrade fragility is the loudest theme** — three separate reporters describe losing plugin dependencies or config on image/upgrade paths (#9283, #9319, #9318). Users expect bind-mounted workspaces to survive upgrades; they don't.
- **Platform portability gaps** — exFAT (macOS) workspace startup regression (#9336) and Windows file-locking races (#9335) show cross-platform hardening is incomplete.
- **Fixed context overhead** — users are measuring and resent paying 8–10k tokens/turn for tool descriptions (#6286, now closed) and 22.6k chars for a skill catalog (#9323).
- **Secret handling via ACP** — the password-leak in a hidden protocol line (#9345) is a serious trust dent; the fast fix PR is a good sign.

**Satisfaction signals:** contributors are engaged — first-time contributors, multi-author review chains, and quick turnaround on ACP/CSS fixes. The maintainer team's responsiveness on security-adjacent issues (#9345 → #9350 within a day) is a positive health indicator.

**Dissatisfaction signals:** a single power user (YaoAnthony) filed five reliability reports (#9344, #9352, #9353, #9364, #9365) in 24h — a sign the agent's *self-reporting fidelity* is a weak point users care about.

## 8. Backlog Watch (Long-Unanswered, Maintainer Attention Needed)

- **[#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505)** (opened 2026-07-27, 2 comments, still OPEN) — Mission Mode unbounded sub-session spawn, no server-side iteration cap; only stops when the LLM account runs out of balance. **Five months old, potential runaway-cost bug.** Deserves triage or explicit design decision.
- **[#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286)** — closed today (good), but the underlying 8–10k token/turn tool-description cost remains unaddressed in code; watch for follow-up.
- **[#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)** — `feat(crons): per-job thinking_level override`, open since Nov 8, no review comments. Low-risk, high-value cron cost control.
- **[#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)** — model fallback metadata, first-time contributor, open since Nov 8. Silence risks contributor drop-off.
- **[#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133)** — `fix(providers): recover interrupted model streams`, open since Dec 8. Reliability-relevant; needs review bandwidth.

**Maintainer priorities suggested by today's data:** (1) a 2.3.2 patch closing the Hub/runtime/upgrade trio (#9318, #9319, #9283); (2) merge the security fix #9350; (3) triage the mission-mode runaway-cost issue #6505; (4) begin a coordinated context-budget effort spanning #8882, #9323, #9361.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-19

## 1. Today's Overview

ZeroClaw shows **very high development velocity** with 50 PRs updated in the last 24 hours, though only 1 was merged/closed — indicating a large review backlog and many in-flight contributions awaiting maintainer attention. Issue activity is moderate (13 updated; 8 open, 5 closed), with a healthy mix of closures (3 bugs/enhancements resolved) and new reports. The project is in an active architectural refactoring phase: multiple trackers (runtime crate splitting, OIDC device sessions, secret management) signal a push toward modularization and hardened security. Notably, **no new releases** shipped today, and several PRs are flagged `needs-author-action` or `risk:high`, suggesting review friction. Overall health is strong on contribution volume but shows signs of maintainer bandwidth strain given the 49:1 open-to-merged PR ratio.

## 2. Releases

No new releases in the last 24 hours.

## 3. Project Progress

Only one PR was merged/closed today, and no release notes accompany it. However, five issues were closed, indicating resolution work landed:

- **#10665** [CLOSED] — ZeroCode per-pane session limit made configurable (was `status:parking-lot`). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10665)
- **#12958** [CLOSED] — Web dashboard Live Logs no longer stays empty after a failed first page. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12958)
- **#13412** [CLOSED] — Memory quota race condition (`max_entries_per_category`/`namespace`) fixed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13412)
- **#13314** [CLOSED] — Dead code removal (`load_skills_with_open_skills_settings`). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13314)
- **#13324** [CLOSED] — Parallel delegate workers no longer run past channel turn timeout (S2). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13324)

The dominant *in-flight* theme is the **runtime crate decomposition** (#12697 tracker) with PR #13488 extracting `zeroclaw-cron`, and a wave of security PRs around OIDC/DPoP auth (#13480, #13484) and channel approval-callback hardening (#13482).

## 4. Community Hot Topics

Most-discussed items by comment count:

1. **#12373** [OPEN] Write-only WebUI credential management and scoped secret references — 8 comments. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)
   *Underlying need:* Users want a secure secret backend with scoped credential grants rather than exposing raw secrets in the WebUI. This is a foundational security concern blocking a broader catalog of consumers (paused for RFC vote).

2. **#12697** [OPEN] Split `zeroclaw-runtime` into smaller crates — 7 comments, 1 👍. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)
   *Underlying need:* Compile-time and maintainability pain from a monolithic runtime. Contributors want clear module ownership and a sequenced PR plan.

3. **#11553** [OPEN] Merge split inbound messages reliably (per-channel debounce, attachment-preserving batches) — 5 comments. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)
   *Underlying need:* Signal (and similar channels) fragment a single user action into multiple messages; the current global debounce drops attachments and is off by default.

4. **#12518** [OPEN] Track retirement of the Python SSH task helper — 4 comments. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)
   *Underlying need:* Migration to the native Rust broker (#12438); contributor blocked by GitHub permission limits on assignee updates.

5. **#12494** [OPEN] RFC: Per-agent isolated development build runner — 3 comments. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12494)
   *Underlying need:* Agents executing untrusted build/test code in a shared process cannot be securely sandboxed at the workspace level — a security-model gap.

**Pattern:** The community's hottest discussions cluster around **security isolation** (secrets, sandboxed builds, auth grants) and **architectural scalability** (crate splitting, message handling). These are maintainer-led and design-heavy rather than end-user feature chatter.

## 5. Bugs & Stability

Reported or resolved today, ranked by severity:

- **#13486** [OPEN] S2 — ZeroCode 0.9.1 sustained ~150% CPU from transcript path-link probing (`zc-path-exists` thread churn). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13486)
  *Fix PR exists:* **#13489** (stop stale path-link checks from forcing redraws) targets exactly this. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13489)

- **#13493** [OPEN] — ZeroClaw claims scheduled reminders will be delivered when no delivery destination is configured; jobs run manually but user gets no message. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13493)
  *No fix PR yet.* Silent failure of a user-facing promise — trust-impacting.

- **#13324** [CLOSED] S2 — Parallel delegate workers continued after channel turn timeout (orphaned provider requests). Fixed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13324)

- **#13412** [CLOSED] S2 — Concurrent memory stores could exceed quota limits. Fixed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13412)

- **#12958** [CLOSED] S3 — Live Logs stayed empty after a failed first page until manual refresh. Fixed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12958)

Security-adjacent fixes in review: **#13482** (reject approval callbacks for actions not on the card — Telegram et al.), **#13483** (sanitize client `session_id` in memory RPC). Both `risk:high`.

## 6. Feature Requests & Roadmap Signals

Active enhancement requests and their likely trajectory:

- **#12373** — Scoped secret references / write-only credential management. Foundational; tied to a pending RFC vote, so likely lands as a **major security milestone**, not the next patch.
- **#12707** [Tracker] Daemon-held OIDC refresh grants (ADR-017). Implementation is actively landing — **#13484** adds `device_refresh` opt-in. Strong candidate for near-term inclusion.
- **#11553** — Per-channel debounce with attachment preservation. Accepted (`status:accepted`), `priority:p2` — good candidate for an upcoming release.
- **#12494** — Per-agent isolated build runner (RFC). Design-stage; security-gated.
- **#13480** — RFC 9449 DPoP + Gemini personal OAuth (`per_user_quota`). Large (`size:XL`), `risk:high`, `needs-author-action` — likely several review cycles out.
- **#13478** — New Hopscotch model provider (OpenAI-compatible router). Small, low-risk; **good candidate for the next release**.

**Prediction:** The next release is most likely to ship the smaller, low-risk items — **#13478** (Hopscotch provider), **#13489** (ZeroCode CPU fix), **#13476/#13474** (docs), and possibly **#13484** (OIDC device_refresh) if review clears.

## 7. User Feedback Summary

Real user-reported pain points this cycle:

- **Silent scheduling failure (#13493):** A user set two daily reminders, was told they were configured, then discovered no delivery destination existed. This is a *trust* failure — the assistant over-promised. High dissatisfaction signal.
- **CPU spin in ZeroCode TUI (#13486):** Sustained 150–160% CPU after long sessions (~327 messages) on Linux ARM64 — a real performance regression degrading usability for power users.
- **Split-message handling (#11553):** Signal users lose attachments/comments when one action arrives as multiple messages — persistent friction.
- **Log visibility (#12958, now fixed):** Dashboard users were confused by empty Live Logs after a transient failure.
- **Positive signal:** The rapid closure of #13412, #13324, and #12958 within days of reporting shows responsive triage on well-scoped bugs.

Overall sentiment skews toward **engaged contributors investing in hardening**, with end-user friction concentrated in *scheduling reliability* and *TUI performance*.

## 8. Backlog Watch

Items needing maintainer attention:

- **#11589** [OPEN, `needs-author-action`] — Operator override for exceeded cost limit. Open since **2026-10-07** (~2.5 months), `risk:high`, `size:XL`. `cost.allow_override` is documented but read by nothing — a documented-but-broken config is a notable gap. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/11589)
- **#12518** — Contributor explicitly requests a formal assignee but **GitHub denies the account permission to update assignees**. Needs a maintainer to unblock. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)
- **#11553** — Accepted `p2` since 2026-10-06 with no linked fix PR; multi-channel messaging reliability remains open.
- **#12373** — 8 comments, foundational, but broader catalog "paused for RFC vote" — the vote may be the real blocker needing a maintainer decision.
- **PR #11589 / #13275 / #13276** — All `size:XL` or long-running (`#13275/#13276` open since 2026-12-11) memory features awaiting review, contributing to the 49-open PR pileup.

**Recommendation:** The open-PR backlog (49 open, 1 merged today) and repeated `needs-author-action` flags suggest maintainer review capacity, not contributor interest, is the binding constraint. Prioritizing merge throughput — especially low-risk items like #13478 and #13489 — would improve project health signals.

---
*Data source: github.com/zeroclaw-labs/zeroclaw. Digest generated 2026-12-19. Comment counts for PRs marked "undefined" in source data were unavailable and omitted from ranking.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*