# OpenClaw Ecosystem Digest 2027-01-01

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2027-01-01 01:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2027-01-01

## 1. Today's Overview

OpenClaw enters 2027 with extremely high activity: **500 issues** and **500 PRs** were touched in the last 24 hours, plus **3 releases** in the trailing window (v2026.12.25, v2026.11.36, v2026.12.24). The open/active issue ratio (301 open vs. 199 closed) and the PR queue (359 open vs. 141 merged/closed) indicate a healthy but strained maintenance pipeline — contributions are landing faster than they can be triaged. Release notes emphasize durability fixes (surviving Gateway restarts mid-delivery, upgrade rollback safety, Codex summary coordination), which matches the dominant theme in the issue tracker: **session-state integrity and message delivery reliability**. The project's most acute risk remains a cluster of P1 message-loss and crash-loop regressions around plugin loading, background workers, and Gateway lifecycle management.

---

## 2. Releases

Three releases appeared in the window. No explicit breaking changes or migration steps were called out, but two items carry upgrade-relevant behavior:

### v2026.12.25 — `openclaw 2026.12.25`
- **Completed answers survive a Gateway restart** during delivery or a failed summary after a CLI reply. (#235422, #235367, related #235316) — Thanks @daniel-lxs, @stealthybear, @obviyus.
- **Codex waits for a summary already in progress** and no longer resends messages it has already delivered.
- *Impact:* Directly addresses the recurring "completed child result re-delivered" and "final answer lost on restart" class of bugs (see §5).

### v2026.11.36 — `extended-stable` (LTS-equivalent)
- Gateway-only `extended-stable` release: OpenClaw from end of November 2026 plus **critical security updates, reliability/performance fixes, and new model support**.
- *Migration note:* This is the recommended track for operators who cannot follow the rapid stable cadence; no breaking config changes documented.

### v2026.12.24
- **Failed upgrades roll back while keeping chats and restoring `HEARTBEAT.md`.** (#230670, #214099, related #230341) — Thanks @RomneyDa, @daniel-lxs, @BObereder, @obviyus.
- **Knowledge page owners can compare saved versions and restore an earlier title/text.**
- *Impact:* Rollback safety reduces risk for operators on the fast channel.

> ⚠️ No release this cycle explicitly declares a breaking change, but PR #238030 (open) flags `merge-risk: 🚨 compatibility` around plugin updates, suggesting the next minor may tighten plugin lifecycle semantics.

---

## 3. Project Progress

141 PRs were merged/closed in the last 24h. Representative closures and advances:

| PR / Issue | Status | What It Delivers |
|---|---|---|
| [#238098](https://github.com/openclaw/openclaw/pull/238098) | **CLOSED** (ready for maintainer look) | Gateway replaces an older chat search even when filters arrive in a different order — stops wasted DB work from stale searches (follow-up to #237780). |
| [#238047](https://github.com/openclaw/openclaw/pull/238047) | **CLOSED** (ready for maintainer look) | Cron run history ignores inherited `Object.prototype` job names — fixes a prototype-pollution-style display bug (#238045). |
| [#238022](https://github.com/openclaw/openclaw/pull/238022) | **CLOSED** | Surfaces the name of a plugin that blocks every chat via synchronous `node:child_process` starts (related #150564). |
| [#237806](https://github.com/openclaw/openclaw/pull/237806) | **CLOSED** | Keeps answers in order after reload in OpenAI Agents API chats; prevents missing finished answers if Gateway stopped mid-turn. |
| [#213066](https://github.com/openclaw/openclaw/issues/213066) | **CLOSED** (P1, crash-loop) | Gateway started inside another Gateway's process tree no longer disables the parent's macOS LaunchAgent. |
| [#174678](https://github.com/openclaw/openclaw/issues/174678) | **CLOSED** | Codex harness no longer starts a fresh transient thread each turn in persistently restricted conversations. |
| [#173453](https://github.com/openclaw/openclaw/issues/173453) | **CLOSED** | Chrome relay no longer reports false access revocation during authorized navigation. |
| [#166271](https://github.com/openclaw/openclaw/issues/166271) | **CLOSED** | `before_prompt_build` prependContext now stored with the turn — fixes prompt-cache restarts on Opus 5.5 / Fable 5.1. |
| [#160383](https://github.com/openclaw/openclaw/issues/160383) | **CLOSED** | Test harness no longer compiles native workers inside a timed Doctor cold-start case. |

**Theme of the day:** ordering/consistency guarantees in async pipelines (chat ordering, search cancellation, transcript hydration) and lifecycle isolation (LaunchAgent, Codex threads, cron history).

---

## 4. Community Hot Topics

Ranked by comment volume among items updated 2026-12-31 → 2027-01-01:

1. **[#181662](https://github.com/openclaw/openclaw/issues/181662) — 34 comments** — `npm update` keeps Gateway stopped ~19 min during activation while host is idle; downtime grows each release. *(P2, crash-loop, gold shrimp)*
   - *Underlying need:* Update/restart orchestration must not serialize on idle hosts; operators need bounded, observable activation windows.

2. **[#211588](https://github.com/openclaw/openclaw/issues/211588) — 27 comments** — Plugin loads during agent runs recopy every package + full dependency closure synchronously on the Gateway main thread (2.5–11.7 s stalls). *(P1, crash-loop, diamond lobster, waiting on maintainer)*
   - *Underlying need:* Plugin generation caching / content-addressed reuse; main-thread offloading.

3. **[#130257](https://github.com/openclaw/openclaw/issues/130257) — 23 comments** — Tasks ledger records **no tokens or cost for delegated ACP runs** (parent turn $0.04 vs. child $14.14). *(P2, diamond lobster)*
   - *Underlying need:* Cost attribution across `sessions_spawn` / ACP boundaries — critical for anyone budgeting multi-agent runs.

4. **[#130247](https://github.com/openclaw/openclaw/issues/130247) — 22 comments** — Cron jobs cannot end: no `--until` / `--max-runs`, no cumulative run counter. *(P3, needs product decision)*
   - *Underlying need:* Scheduler lifecycle primitives (expiry, max-runs) for production automation.

5. **[#160494](https://github.com/openclaw/openclaw/issues/160494) — 20 comments** — Cron run bound to persistent session rejected at admission on session rotation; every retry re-enters same rejection. *(P2, message-loss)*

6. **[#161158](https://github.com/openclaw/openclaw/issues/161158) — 19 comments (CLOSED)** — `gateway restart` reports failure and exits 0 on restarts that succeed; 60 s readiness budget hardcoded.

7. **[#232621](https://github.com/openclaw/openclaw/issues/232621) — 15 comments** — A2A task loses final answer when agent waits for background command via `sessions_yield`. *(P1, message-loss, linked PR open)*

> **Cross-cutting signal:** The top of the community queue is dominated by **operational trust** — predictable restarts, attributable costs, and terminable automation — more than by model or UI features.

---

## 5. Bugs & Stability

Ranked by severity (P1 first), noting fix availability:

| Severity | Issue | Symptom | Fix PR? |
|---|---|---|---|
| **P1** | [#232621](https://github.com/openclaw/openclaw/issues/232621) | A2A final answer lost when agent waits on one background command via `sessions_yield`. Message-loss. | ✅ linked PR open |
| **P1** | [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin registry loads recopy full dependency closure synchronously on Gateway main thread (2.5–11.7 s stalls). Crash-loop risk. | ❌ needs maintainer review |
| **P1** | [#219387](https://github.com/openclaw/openclaw/issues/219387) | 2026.12.10 lean profile: each background usage-refresh failure replaces shared worker host → unrelated turns fail with "database connection was lost." | ❌ needs live repro |
| **P1** | [#162636](https://github.com/openclaw/openclaw/issues/162636) | Every Gateway stop/restart hits ~325 s shutdown deadline; spawn-broker worker never exits (SIGKILL). | ❌ needs info |
| **P2** | [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update leaves Gateway stopped ~19 min during activation; downtime grows per release. | ❌ no new fix PR |
| **P2** | [#209573](https://github.com/openclaw/openclaw/issues/209573) | Long-lived session accumulates 79k+ transcript events; per-turn hydration latency grows; `/new` doesn't reduce it. | ❌ product decision |
| **P2** | [#160494](https://github.com/openclaw/openclaw/issues/160494) | Cron on persistent session rejected at admission after rotation; retries loop on same rejection. | ❌ needs info |
| **P2** | [#184798](https://github.com/openclaw/openclaw/issues/184798) | `notifications.changed` enqueues every update without `replace: true`, filling 20-entry system-event queue. | ❌ product decision |
| **P2** | [#223795](https://github.com/openclaw/openclaw/issues/223795) | Skill discovery SHA-256s multi-GB supporting files, stalling `skills.status` and isolated cron startup >12 min. | ❌ linked PR open |
| **P2** | [#233788](https://github.com/openclaw/openclaw/issues/233788) | Chat search excerpt stops before the searched word. | ✅ linked PR open |
| **P2** | [#214412](https://github.com/openclaw/openclaw/issues/214412) | Active runs appear idle (`hasActiveRun: false`) due to lost execution context. | ❌ no fix PR |
| **P2** | [#210998](https://github.com/openclaw/openclaw/issues/210998) | Anthropic plugin warns "runtime is no longer active" after Gateway start/reload. | ✅ linked PR open |
| **P2** | [#232509](https://github.com/openclaw/openclaw/issues/232509) | Claude Code runtime: mid-work answer stays hidden as "thinking" across Web/Telegram/Discord. | ❌ no fix PR |

**Security-adjacent (P1):** [#238105](https://github.com/openclaw/openclaw/pull/238105) (login-shell startup in command approvals), [#215616](https://github.com/openclaw/openclaw/pull/215616) (shared sandbox workspace isolation), [#235883](https://github.com/openclaw/openclaw/pull/235883) (recheck scripts during one-time approval of redirected commands), [#235939](https://github.com/openclaw/openclaw/pull/235939) (keep approved wrappers in place). These are open PRs, not yet merged — worth watching for the next release.

---

## 6. Feature Requests & Roadmap Signals

User-requested features with traction, ordered by likelihood of near-term inclusion:

1. **Scheduler end conditions** — [#130247](https://github.com/openclaw/openclaw/issues/130247): `--until` / `--max-runs` / cumulative run counter for cron. High demand, needs product decision; likely to appear as a config-level feature rather than new flags first.
2. **Cost/token attribution for delegated runs** — [#130257](https://github.com/openclaw/openclaw/issues/130257): ledger must capture ACP child spend. Strong enterprise signal; likely to land as an extension to `tasks list --json`.
3. **Operator-overridable failure copy** — [#167341](https://github.com/openclaw/openclaw/issues/167341): allow localization/customization of `ASSISTANT_REQUEST_FAILURE_COPY`. Low-risk, likely to be accepted.
4. **Faster `backup create --verify` for large state** — [#183094](https://github.com/openclaw/openclaw/issues/183094): 16 GB archive takes 23–25 min with Gateway down on PostgreSQL installs. Operational blocker for self-hosters.
5. **Guarded previous/next session shortcuts in Control UI** — [#197878](https://github.com/openclaw/openclaw/issues/197878) (closed, 1 👍): likely to be folded into a future UI polish release.
6. **Model provider discovery in one dialog** — PR [#223940](https://github.com/openclaw/openclaw/pull/223940): consolidates Ollama/Llama.app/llama.cpp discovery. Open, XL, waiting on author.

**Prediction for next version:** cron lifecycle primitives (#130247), the search-excerpt fix (#233788), and the plugin release-check compatibility cleanup (#238107) are the most likely to ship. Cost attribution is a larger architectural change and more likely to arrive as an experimental flag.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update/restart trust:** Repeated reports that updates and restarts take too long or misreport success (#181662, #161158, #162636). One operator measured 19 min of downtime growing per release; another saw every restart hit a 325 s deadline.
- **Cost blindness in multi-agent flows:** A user documented a parent turn costing $0.04 while its delegated child spent $14.14 — invisible to the ledger (#130257).
- **Performance decay in long sessions:** 79,127 active transcript events in a 17-day Telegram DM degraded every turn's hydration (#209573).
- **Cross-surface inconsistency:** Answers visible in one surface but not another (Claude Code "thinking" hidden in Web/Telegram/Discord, #232509); Android notifications open the wrong chat (#197221); iOS New Chat defaults to a role-excluded agent (#217270).

**Positive signals (satisfaction):**
- Fast turnaround on release-critical fixes: v2026.12.24's rollback-preserving-chats behavior and v2026.12.25's restart-survival of completed answers directly close top community complaints.
- The `extended-stable` track is being actively maintained with security backports, which operators explicitly value.
- Many P2 UX issues (sidebar title collapse #181583, keyboard accessibility #181210, queue captions #216529) have been closed — indicating polish is keeping pace with feature work.

**Use-case mix:** Self-hosted Kubernetes StatefulSets, systemd user services on Ubuntu, macOS LaunchAgents, Android/iOS assistant integrations, Telegram/Discord/Slack/Teams/Mattermost channels, and ACP/Codex multi-agent runtimes.

---

## 8. Backlog Watch

Important items with **no new fix PR** and/or **waiting on maintainer** that deserve attention:

| Item | Age | Why It Matters |
|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | ~2.3 months | P2 crash-loop; downtime grows every release. `clawsweeper:needs-maintainer-review` + `needs-info`. |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | ~1 month | P1 plugin main-thread stalls; no fix PR, maintainer review pending. |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | ~4 months | Cost attribution gap — long-standing, affects every multi-agent operator. |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | ~4 months | Cron has no end conditions; `needs-product-decision` blocks progress. |
| [#162636](https://github.com/openclaw/openclaw/issues/162636) | ~3 months | P1 shutdown never completes; `needs-info` stalls triage. |
| [#183094](https://github.com/openclaw/openclaw/issues/183094) | ~2.3 months | 25-min backup with Gateway down on PostgreSQL; needs product decision. |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | ~3 weeks | P1 lean-profile worker-host replacement; `needs-live-repro`. |
| [#209573](https://github.com/openclaw/openclaw/issues/209573) | ~1 month | Transcript hydration scaling; `needs-product-decision`. |
| PR [#215616](https://github.com/openclaw/openclaw/pull/215616) | ~3.5 weeks | XL security-sensitive sandbox workspace isolation; `waiting on author`. |
| PR [#238002](https://github.com/openclaw/openclaw/pull/238002) | 1 day | Protects up to 10 maintainer-ready PRs from the active limit — meta-process change that could unblock the queue above. |

**Health assessment:** OpenClaw is in a high-velocity but backlog-burdened state. The release cadence is closing user-visible reliability gaps quickly, but several P1 items have sat for weeks without a fix PR, and multiple high-value issues are blocked on maintainer review or product decisions rather than engineering effort. The most leveraged near-term action would be triaging the `clawsweeper:needs-maintainer-review` queue and resolving the `needs-product-decision` cluster around cron lifecycle and transcript scaling — both of which gate entire feature areas.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: AI Agent & Personal AI Assistant Open-Source Ecosystem
**Date:** 2027-01-01
**Scope:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw
**Audience:** Technical decision-makers and AI agent developers

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape has bifurcated into two clear camps: **high-velocity generalist platforms** (OpenClaw, ZeroClaw, Hermes Agent) racing toward production-grade multi-agent, multi-channel deployments, and **ecosystem-adjacent or vertically-focused projects** (QwenPaw serving enterprise/hosted scenarios, IronClaw in a dormant phase). Across all active projects, a shared hardening agenda has emerged around **session-state integrity, cost attribution, config reliability, and multi-profile/multi-tenant isolation** — signaling that the ecosystem has moved past feature-parity races into reliability engineering. Meanwhile, the most-cited community pain points are no longer missing capabilities but **operational trust**: dead config knobs, silent failures, misreported lifecycle events, and untraceable delegated spend. The continued dominance of cron/scheduler lifecycle gaps, prefix-cache economics, and Windows/sandbox edge cases suggests the field is converging on a common "production assistant" maturity checklist that no single project has yet fully satisfied.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed PRs | Open:Closed Balance | Release Status | Health Score* |
|---|---|---|---|---|---|---|
| **OpenClaw** | 500 (301 open / 199 closed) | 500 (359 open / 141 merged) | 141 | Strained pipeline (1.5:1 open:closed) | 3 releases in window incl. LTS `extended-stable` + v2026.12.25 | **8.0 / 10** — high velocity, backlog-burdened |
| **Hermes Agent** | 50 (43 open / 7 closed) | 50 (31 open / 19 merged) | 19 | Healthy (2.6:1 open:closed) | Canary `v1.1.2` build; no GA promoted | **8.5 / 10** — rapid UX iteration, multi-profile hardening needed |
| **QwenPaw** | 12 (12 open / 0 closed) | 20 (19 open / 1 merged) | 1 | Pre-release congestion (20:1 open:merged) | None; `2.3.2` brewing | **7.5 / 10** — high WIP, reviewer-bandwidth-bound |
| **ZeroClaw** | 50 (44 open / 6 closed) | 50 (44 open / 6 merged) | 6 | Congested (7.3:1 open:closed) | None; v0.9.2 staged in PR #13917 | **6.5 / 10** — trust-debt accumulating, pre-1.0 |
| **IronClaw** | 1 (0 open / 1 closed) | 0 | 0 | Idle | None | **3.5 / 10** — dormant; 5.5-month issue resolution |

*Health score is a composite of activity, throughput, backlog balance, and release cadence, judged relative to project maturity.

**Observations:**
- OpenClaw operates at ~10× the raw activity of any peer, but its 359-open PR queue and 301-open issue count indicate **triage saturation**.
- Hermes Agent shows the healthiest close-rate-to-open-rate ratio among active projects.
- QwenPaw and ZeroClaw are both in **pre-release accumulation**, with far more open than landed work.
- IronClaw is an outlier: effectively paused, with zero open items — either a cleared queue or a data-feed artifact worth verifying.

---

## 3. OpenClaw's Position

### Advantages vs. Peers
- **Scale and cadence:** 500 issues + 500 PRs per day and three releases in a single window — an order of magnitude above peers. OpenClaw is the de facto reference implementation for multi-surface agent deployments (Telegram, Discord, Slack, Teams, Mattermost, ACP/Codex).
- **Release-track maturity:** The `extended-stable` LTS track with security backports is unmatched among peers — only OpenClaw offers operators a stability-vs-cadence choice.
- **Breadth of integration:** ACP/Codex multi-agent runtimes, Chrome relay, macOS LaunchAgent, Kubernetes StatefulSets, and multi-channel messaging all in one codebase.

### Technical Approach Differences
- OpenClaw is **Gateway-centric**: a central process orchestrates sessions, plugins, cron, and delivery. This yields strong consistency guarantees but concentrates failure modes (the 325 s shutdown deadline, plugin main-thread stalls, LaunchAgent lifecycle bugs).
- Hermes and ZeroClaw lean **daemon/RPC + multiplexed profile** architectures; QwenPaw is **session-runtime-first** with enterprise hosting hooks.
- OpenClaw's plugin model is the most powerful but also the most fragile in the ecosystem — synchronous dependency recopy on the main thread (#211588, P1) is a class of bug peers avoid by design.

### Community Size Comparison
| Signal | OpenClaw | Hermes | ZeroClaw | QwenPaw | IronClaw |
|---|---|---|---|---|---|
| Daily issue/PR touches | ~1000 | ~100 | ~100 | ~32 | ~1 |
| Hot-issue comment volume | 34 max | 8 max | 9 max | 2 max | 2 |
| Contributor diversity | Very high | High (teknium1-heavy) | High | High (first-timers) | Minimal |

OpenClaw's community is **roughly 5–10× larger** by engagement volume, but that scale is also its liability: multiple P1 items have sat for weeks awaiting maintainer review, and the `needs-product-decision` cluster (cron lifecycle, transcript scaling) gates entire feature areas.

---

## 4. Shared Technical Focus Areas

The following requirements recur across multiple projects — strong candidates for ecosystem-wide conventions or shared libraries.

### 4.1 Session State Integrity & Message Delivery
- **OpenClaw:** Top theme — completed-answer survival across restarts, A2A final-answer loss (#232621, P1), cron admission rejection (#160494).
- **Hermes:** Failed-turn persistence, prefix-cache divergence, background compaction loading the wrong profile's transcript (#176361).
- **ZeroClaw:** S0 multi-writer transcript data loss (#13620), failed ACP turn persistence on RPC path (#10673).
- **QwenPaw:** `run_tool_batch` returning draft text after final answer (#9592).
- **Need:** A durable, multi-writer-safe turn/transcript abstraction with idempotent delivery — arguably the single highest-value shared primitive the ecosystem lacks.

### 4.2 Cost & Token Attribution for Delegated / Multi-Agent Runs
- **OpenClaw:** Tasks ledger records $0 for delegated ACP runs (parent $0.04 vs. child $14.14) (#130257, 4 months open).
- **Hermes:** Prompt cache treated dead at 30 min despite 90-min provider TTL (#163357).
- **ZeroClaw:** Channel turns re-prefill whole conversation (#13549); prompt-budget not enforced (#11908).
- **QwenPaw:** Prompt-token-reduction proposals (#9578, #9584); WebP screenshot compression (#9587, −67.7% size).
- **Need:** Cross-boundary cost attribution and cache-TTL awareness — critical for enterprise budgeting and multi-agent orchestration.

### 4.3 Trustworthy Configuration ("Config That Doesn't Lie")
- **ZeroClaw:** Most acute — inert security controls (#13331), dead `history_pruning` knobs (#12396), inert context config (#10781). Fix #13906 only adds warnings.
- **Hermes:** `hermes config set` accepts invalid MoA slots then silently falls back (#175315).
- **QwenPaw:** Data-safety regression in 2.3 deletion semantics (#9590).
- **Need:** Validation-at-write-time and loud failure on ignored config — a small change with outsized trust impact.

### 4.4 Scheduler / Cron Lifecycle Primitives
- **OpenClaw:** No `--until`/`--max-runs` (#130247); cron rejection loops on session rotation (#160494).
- **ZeroClaw:** `cron_run` lacks recursion guard (#13522).
- **QwenPaw:** Per-job `thinking_level` override (#8626, unmerged ~2 months).
- **Need:** Expiry, max-runs, recursion guards, and per-job model/thinking configuration — production automation prerequisites.

### 4.5 Performance Under Scale
- **OpenClaw:** 79k-event transcript hydration (#209573); plugin main-thread stalls (#211588).
- **Hermes:** 8–110 s Desktop main-process blocks (#163521); 5–13 s session switches on NFS (#9582, QwenPaw).
- **ZeroClaw:** System-prompt budget silently truncating skills (#13786).
- **Need:** Streaming/lazy transcript hydration and content-addressed caching across all projects.

### 4.6 Windows / Sandbox Edge Cases
- **QwenPaw:** AppContainer SID leaks breaking unrelated Chromium apps (#9579); CP936/UTF-8 decode corruption (#9586).
- **ZeroClaw:** Microsoft MXC sandbox backend request (#11956).
- **Hermes:** `hermes uninstall` broken on Windows (#34185, 7 months).
- **OpenClaw:** Sandbox workspace isolation PR (#215616, XL, waiting on author).

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Primary focus** | Generalist multi-channel agent platform | Desktop-first UX + multiplexed profiles | Enterprise/hosted + console + voice | Provider flexibility + memory + long sessions | Release-pipeline / distribution (dormant) |
| **Target users** | Self-hosters, operators, multi-surface power users | Desktop power users, multi-machine, voice-first | Enterprise teams, hosted-platform users | Channel-first deployments, privacy-conscious | Infrastructure contributors |
| **Architecture** | Central Gateway, plugin-heavy | Daemon/RPC + profile multiplexing | Session-runtime + Hub/team runtimes | Provider-router + memory backends | N/A |
| **Release model** | Fast stable + `extended-stable` LTS | Canary → GA (v1.1.x line) | Patch (`2.3.x`) + console features | Pre-1.0, v0.9.x patches | None active |
| **Distinctive bets** | ACP/Codex multi-agent; Chrome relay | Desktop Inbox; voice workflow; Kanban workers | Full-duplex voice (#9417); team Runtimes | SearXNG, Gemini modernization, Goal Mode V1 | Multi-arch release pipeline |
| **Weakest surface** | Triage backlog; P1 staleness | Multi-profile routing correctness | Reviewer bandwidth; hosted console 404s | Inert security controls; S0 data loss | Cadence / momentum |

**Key insight:** No two projects occupy the same niche. OpenClaw is the "Linux of agents" (breadth, LTS, integration surface); Hermes is the "macOS of agents" (polish, UX, desktop-first); QwenPaw is vying for the enterprise/hosted slot; ZeroClaw differentiates on provider/memory flexibility and privacy (SearXNG); IronClaw is currently a non-competitor regardless of intent.

---

## 6. Community Momentum & Maturity

### Activity Tiers

**Tier 1 — High-velocity, strained (OpenClaw)**
Ships fastest, backlog growing, P1 items aging. Excellent for operators who can absorb rapid change and monitor release notes; risky for conservative deployments without the LTS track.

**Tier 2 — Rapid iteration, healthy (Hermes Agent)**
19 PRs closed per 31 opened, same-day P1/P2 closures, concentrated UX push (Inbox, voice). Maturity is rising fastest here; multi-profile hardening is the gating item for GA confidence.

**Tier 3 — Pre-release accumulation (QwenPaw, ZeroClaw)**
Both have far more open than merged work. QwenPaw is bottlenecked on reviewer bandwidth (XXXL PRs awaiting review); ZeroClaw on trust-debt (S0 data loss, inert security controls). Both are **iterating rapidly but not yet stabilizing**.

**Tier 4 — Dormant (IronClaw)**
Single closure in 24h, no releases, no open PRs. The 5.5-month issue resolution time suggests maintainer throughput is the limiting factor. Not currently viable for production adoption without external contribution.

### Maturity Ranking (production-readiness)
1. **OpenClaw** — Most production-ready *if* on `extended-stable`; fast-track users accept P1 risk.
2. **Hermes Agent** — Approaching GA; canary `v1.1.2` suggests imminent promotion. Multi-profile isolation must be fixed first.
3. **QwenPaw** — Enterprise features exist but platform console reliability (#9596) is a blocker.
4. **ZeroClaw** — Pre-1.0 by stated roadmap; multiple S0/S2 trust gaps.
5. **IronClaw** — Not production-viable in current state.

---

## 7. Trend Signals

The following trends are extractable from cross-project community feedback and are directly actionable for AI agent developers building or integrating assistants:

### 7.1 "Operational Trust" Has Replaced "Features" as the Top Complaint
Across OpenClaw (#181662, 19-min updates; #130257, cost blindness), ZeroClaw (#13331, inert security controls), Hermes (#175315, silent config failures), and QwenPaw (#9590, deletion semantics), users are frustrated less by missing capabilities than by **systems that don't do what they claim**. The winning projects will be those that make configuration, lifecycle, and cost **observable and truthful**.

### 7.2 Multi-Agent Cost Attribution Is a Blocking Enterprise Gap
OpenClaw's $0.04-parent / $14.14-child case (#130257) and Hermes' 30-min-vs-90-min cache TTL (#163357) both point to the same need: **per-delegation, per-provider cost telemetry**. Expect this to become table-stakes for any project targeting enterprise deployment in 2027.

### 7.3 Scheduler Lifecycle Primitives Are a Common Missing Layer
OpenClaw (#130247, #160494), ZeroClaw (#13522), and QwenPaw (#8626) all have open, aging requests for cron end conditions, recursion guards, and per-job overrides. **A shared scheduler-primitives library** is an obvious ecosystem opportunity.

### 7.4 Windows and Sandbox Edge Cases Are Chronically Under-Served
QwenPaw (#9579, #9586), ZeroClaw (#11956), Hermes (#34185), and OpenClaw (#215616) all carry open Windows/sandbox items. The ecosystem's implicit "Linux-first" bias is now a visible adoption tax as assistant deployments spread to consumer Windows machines.

### 7.5 Context Isolation & Least-Privilege Subagents
QwenPaw (#9584: subagents shouldn't inherit personal profile) and Hermes (#176361: cross-profile transcript leakage) both surface a **context-scoping** theme. As agents spawn subagents, inherited-context-by-default is becoming a correctness and privacy hazard.

### 7.6 Prompt Economics Are a First-Class Engineering Concern
WebP screenshot compression (QwenPaw #9587, −67.7%), on-demand tool schemas (#9584), prefix-cache divergence (ZeroClaw #13549), and cache-TTL accuracy (Hermes #163357) all reflect rising sensitivity to **token cost and latency** as agent workloads scale.

### 7.7 Voice Is Emerging as a First-Class Interface
Hermes' voice PRs (`/voice off`, background-only completion sounds, "stop stop") and QwenPaw's full-duplex voice chat (#9417, XXXL) suggest voice is transitioning from novelty to expected surface — with particular demand for **reliability and interrupt semantics**.

### 7.8 Config-as-Contract Is a Latent Standardization Opportunity
The "inert config" pattern (ZeroClaw #10781/#12396/#13331, Hermes #175315) points to an emerging convention: config keys should validate at write time, fail loudly at read time, and be documented with behavior contracts. A cross-project config schema/Ux pattern could be a high-leverage shared contribution.

---

## Summary Table: Strategic Recommendations

| If you need... | Choose | Watch out for |
|---|---|---|
| Broadest integration + LTS stability | **OpenClaw** (`extended-stable`) | Triage backlog; P1 staleness |
| Desktop-first polish + voice | **Hermes Agent** | Multi-profile routing bugs pre-GA |
| Enterprise/hosted, voice, team runtimes | **QwenPaw** | Console 404s (#9596); reviewer bottleneck |
| Provider flexibility + privacy (SearXNG) | **ZeroClaw** | Inert security controls; S0 data loss pre-1.0 |
| Cross-platform release builds | **IronClaw** | Effectively dormant; not production-ready |

**Bottom line for developers:** The ecosystem has consolidated around a shared reliability agenda (state integrity, cost telemetry, config trust, scheduler primitives, context isolation). Projects that solve these — and ship honest, observable operations — will win the next adoption wave. OpenClaw leads on breadth, Hermes on UX velocity, but none has yet delivered the full production-trust package.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2027-01-01
**Repo:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent closes out 2026 with very high activity: **50 issues updated** (43 open, 7 closed) and **50 PRs updated** (31 open, 19 merged/closed) in the last 24 hours, plus a fresh canary build. The project is clearly in a heavy stabilization phase targeting the redesigned Desktop UI (v1.0.x) and the multiplexed gateway/multi-profile architecture — the two areas that dominate both bug reports and fixes. Maintainer **teknium1** alone landed or opened ~10 Desktop/voice PRs today, indicating rapid, UX-focused iteration on the 1.1.x line. Overall health is good — fixes are flowing, several P1/P2 issues were closed as "implemented-on-main" — but a stable cluster of multi-profile routing bugs (session ID collisions, agent duplication, A2A home scoping) suggests the multiplex model still needs architectural hardening. No security-critical advisories today.

**Activity assessment:** 🔥 Very high (well above typical daily cadence).

---

## 2. Releases

**New release: `canary.20261231T064742Z-v1.1.2`** ([release](https://github.com/NousResearch/hermes-agent/releases))
- Canary channel build of **v1.1.2** (released Dec 31, 2026).
- Ships **Hermes Desktop** downloads (macOS Apple Silicon DMG, plus the standard OS/architecture matrix per the builds table).
- The release page content is truncated in the source data, so **detailed changelog, breaking changes, and migration notes cannot be confirmed from this data alone**. No explicit breaking-change markers appear in the visible portion.

**Note:** This is a canary/pre-release build — expect instability. Users on stable should await the promoted v1.1.2 GA before adopting.

---

## 3. Project Progress

**19 PRs merged/closed today.** Notable ships and closures:

| PR | Status | What it advances |
|---|---|---|
| [#181121](https://github.com/NousResearch/hermes-agent/pull/181121) | CLOSED | Desktop Inbox: **All / Unread** tabs — reduces scroll fatigue finding unread results |
| [#181120](https://github.com/NousResearch/hermes-agent/pull/181120) | CLOSED | Desktop Inbox: **"Mark all as read"** one-press action |
| [#181122](https://github.com/NousResearch/hermes-agent/pull/181122) | CLOSED | Desktop Inbox: **preserves scroll position** when opening a result and returning |
| [#181134](https://github.com/NousResearch/hermes-agent/pull/181134) | CLOSED | Failed routine runs now show a **red "Failed" badge** in the Inbox |
| [#181135](https://github.com/NousResearch/hermes-agent/pull/181135) | CLOSED | Inbox layout alignment + i18n cleanups |
| [#128814](https://github.com/NousResearch/hermes-agent/pull/128814) | CLOSED | **Voice fix:** `/voice status` no longer installs audio deps or corrupts the prompt (addresses [#128810](https://github.com/NousResearch/hermes-agent/issues/128810)) |
| [#49364](https://github.com/NousResearch/hermes-agent/pull/49364) | CLOSED | Feishu: `send_message` bypasses streaming-card hook (fixes silent-drop in wrapped adapters) |
| [#40641](https://github.com/NousResearch/hermes-agent/pull/40641) | CLOSED | Feishu: configurable reaction emoji via env vars (`FEISHU_REACTION_IN_PROGRESS/FAILURE`) |

**Also closed as fixed on main (P1/P2 wins):**
- [#131279](https://github.com/NousResearch/hermes-agent/issues/131279) — Multiplex async delegation from raw API sessions no longer dropped.
- [#145920](https://github.com/NousResearch/hermes-agent/issues/145920) — Background memory review no longer cancelled by next user message (chatty messaging users now get memory written).
- [#151220](https://github.com/NousResearch/hermes-agent/issues/151220) — A2A conversation log/audit now lands in correct profile home under multiplex.

**Theme:** A concentrated push to make the **Desktop Inbox** production-grade, plus steady cleanup of multiplex/gateway delivery correctness.

---

## 4. Community Hot Topics

**Most active issues (by comments):**

1. **[#143444](https://github.com/NousResearch/hermes-agent/issues/143444)** — *Paste sanitization corrupts valid time ranges* (`12:00~12:15` → `12:12:15`). 8 comments, code-confirmed in both Python and TS layers. **Underlying need:** users pasting timestamps/schedules into chat lose data silently — a trust-eroding data-integrity bug in a core input path.

2. **[#166375](https://github.com/NousResearch/hermes-agent/issues/166375)** — *Desktop shows 0 local agents and "Same backend" for distinct installs after reboot*. 8 comments, P2, desktop/connection. **Underlying need:** the redesigned connection model mis-identifies distinct local installs as one backend — directly undermines the multi-machine/multi-install UX v1.0 promised.

3. **[#34001](https://github.com/NousResearch/hermes-agent/issues/34001)** — *Named custom provider `stale_timeout_seconds` ignored because runtime provider normalizes to `custom`*. 6 comments, P2. **Underlying need:** power users running named OpenAI-compatible providers (proxies, sub2api) can't tune cache/staleness per provider.

4. **[#84921](https://github.com/NousResearch/hermes-agent/issues/84921)** — *Feature: `display.autolink_urls` setting to disable auto-URL→link conversion*. 5 comments, **4 👍 (most-reacted item today)**. **Underlying need:** when users paste lists of URLs, Hermes fetches page titles and mangles the list — a config escape hatch is wanted.

5. **[#163357](https://github.com/NousResearch/hermes-agent/issues/163357)** — *Prompt cache treated as dead at exactly 30 min despite DeepSeek keeping ~90 min*. 5 comments, P2, needs-decision. **Underlying need:** cache-cost accuracy — the current rigged 30-min TTL wastes money and tokens on providers that hold caches longer.

6. **[#103591](https://github.com/NousResearch/hermes-agent/issues/103591)** — *Real-profile Brave not closed on chat end / `/new` / Desktop — only on process atexit*. 5 comments, risk-session-state. **Underlying need:** resource/state hygiene and privacy — a real user browser profile lingers between sessions.

7. **[#179190](https://github.com/NousResearch/hermes-agent/issues/179190)** — *Kanban workers hard-fail at finalize on long runs (prepare-ahead compaction races the lock)*. 5 comments, P2. **Underlying need:** long-running autonomous runs must not be booked as crashes by a compression/lock race.

**Most active PRs (still open, high visibility):**
- [#91402](https://github.com/NousResearch/hermes-agent/pull/91402) — `curses_single_select` opens with pre-filled editable search (CLI ergonomics).
- [#134935](https://github.com/NousResearch/hermes-agent/pull/134935) — CLI fix: `session.create` no longer mints a dead session when model is named after its provider.
- [#34212](https://github.com/NousResearch/hermes-agent/pull/34212) — "Close low-risk self-improvement loop" (scheduler preflight + auto-complete verified low-risk Kanban tasks). Ambitious, `destination-undecided`.

---

## 5. Bugs & Stability

Ranked by severity. **No new P0/crash-loop regressions were introduced today**, but several long-running P2s persist.

**P2 — High impact:**

- **[#179190](https://github.com/NousResearch/hermes-agent/issues/179190)** — *Kanban workers hard-fail at finalize on long runs; compression_deferred booked as crash (exit 1)*. Deterministic, burns retry budget. **No fix PR yet.**
- **[#163521](https://github.com/NousResearch/hermes-agent/issues/163521)** — *Desktop main process blocks 8–110 s (synchronous SQLite + unreachable-source probes)*. Severe UX freeze on large profiles (508 MB DB). **Needs repro; no fix PR.**
- **[#163357](https://github.com/NousResearch/hermes-agent/issues/163357)** — *Prompt cache treated dead at 30 min; DeepSeek holds ~90 min*. Correctness/cost bug in `prompt_cache_clock.py`. **Needs decision.**
- **[#103591](https://github.com/NousResearch/hermes-agent/issues/103591)** — *Real-profile browser not torn down on chat end/`/new`/Desktop*. Resource + privacy. **No fix PR.**
- **[#166375](https://github.com/NousResearch/hermes-agent/issues/166375)** — *0 local agents / "Same backend" for distinct installs after reboot*. **No fix PR.**
- **[#176361](https://github.com/NousResearch/hermes-agent/issues/176361)** — *Background compaction/startup recovery can load another profile's transcript when two profiles share a session ID*. **Cross-profile data isolation — treat as elevated risk.** No fix PR.
- **[#181216](https://github.com/NousResearch/hermes-agent/issues/181216)** (opened today) — *Repeated lean fallback summaries retain opening instruction but drop its later cancellation*. Deterministic handoff defect with clean repro; likely fast fix.

**P3 — Moderate:**
- [#34171](https://github.com/NousResearch/hermes-agent/issues/34171) — `xai-oauth` auxiliary client uses wrong API → 403 on compression/vision/web_extract.
- [#176542](https://github.com/NousResearch/hermes-agent/issues/176542) — Newest-first session search reads every matching message before paging (perf).
- [#175315](https://github.com/NousResearch/hermes-agent/issues/175315) — `hermes config set` accepts incomplete MoA slot, silently falls back to hardcoded Claude Opus 4.8 aggregator.
- [#34026](https://github.com/NousResearch/hermes-agent/issues/34026) — `docker_run_as_host_user: true` breaks bundled skills (home mounted at `/root/.hermes`, runs as non-root).
- [#171331](https://github.com/NousResearch/hermes-agent/issues/171331) — Desktop Bot Screen stuck "connecting…" after restart (SyntaxError in pane page).

**Fix PRs present today (positive signal):**
- [#181090](https://github.com/NousResearch/hermes-agent/pull/181090) — CDP supervisor attach for configured endpoint (vault fill, frame_id, dialogs).
- [#151001](https://github.com/NousResearch/hermes-agent/pull/151001) — Kanban card no longer costs a retry when the gateway never answered.
- [#128814](https://github.com/NousResearch/hermes-agent/pull/128814) — Voice status probe no longer installs deps (merged/closed).

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Likelihood for next release |
|---|---|---|
| `display.autolink_urls` toggle (most-reacted today) | [#84921](https://github.com/NousResearch/hermes-agent/issues/84921) | **Medium-High** — small, config-only, high 👍; a natural v1.1.x add |
| Smart approval should see session context (risky-but-requested commands) | [#155022](https://github.com/NousResearch/hermes-agent/issues/155022) | Medium — needs security design; `needs-decision`, large effort |
| `register_tool(show_progress=False)` opt-out for tool-progress lines | [#135055](https://github.com/NousResearch/hermes-agent/issues/135055) | Medium — clean plugin-API extension, `value-low` |
| `session_search` should surface a Kanban worker's own card work (un-hide `kanban` source) | [#158373](https://github.com/NousResearch/hermes-agent/issues/158373) | Medium — behavior-change flavor, likely batched |
| Close low-risk self-improvement loop (scheduler preflight + auto-complete) | [PR #34212](https://github.com/NousResearch/hermes-agent/pull/34212) | **Watch** — large, `destination-undecided`; strategic if merged |

**Signal:** recurring asks center on **configurability/escape hatches** (autolink, progress lines, cache TTLs) — users want Hermes to stop doing helpful-but-unwanted things by default — and on **surfacing an agent's own autonomous work** (Kanban sessions in search).

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Data integrity:** paste sanitizer silently rewrites valid input ([#143444](https://github.com/NousResearch/hermes-agent/issues/143444)) — the most-commented issue; trust-damaging.
- **Desktop connection fidelity:** distinct installs collapse to "Same backend," local agents vanish after reboot ([#166375](https://github.com/NousResearch/hermes-agent/issues/166375)); agents list duplicates/mislabels ([#166702](https://github.com/NousResearch/hermes-agent/issues/166702), [#168748](https://github.com/NousResearch/hermes-agent/issues/168748)).
- **Freezes & cost:** 8–110 s UI stalls ([#163521](https://github.com/NousResearch/hermes-agent/issues/163521)); prompt-cache over-expiry wasting spend ([#163357](https://github.com/NousResearch/hermes-agent/issues/163357)).
- **Silent config failures:** `hermes config set` accepts bad MoA slots then silently ignores them ([#175315](https://github.com/NousResearch/hermes-agent/issues/175315)).
- **Platform rough edges:** `hermes uninstall` broken on Windows ([#34185](https://github.com/NousResearch/hermes-agent/issues/34185)); Telegram `/model` shows 9 models first open, 14 after reopen ([#169191](https://github.com/NousResearch/hermes-agent/issues/169191)).

**Positive signals / satisfaction:**
- Fast maintainer response — multiple P1/P2 issues closed same-day as "implemented-on-main" (#145920, #151220, #131279).
- Strong Desktop Inbox UX iteration (unread tabs, mark-all-read, scroll memory, Failed badges) landed in a single day.
- Voice workflow care: "stop stop," `/voice off` truly off, background-only completion sounds ([#181232](https://github.com/NousResearch/hermes-agent/pull/181232), [#181231](https://github.com/NousResearch/hermes-agent/pull/181231), [#181236](https://github.com/NousResearch/hermes-agent/pull/181236)).

**Use cases observed:** multi-machine/multi-profile power users, messaging-gateway users (Telegram/Feishu) running memory-heavy agents, autonomous Kanban workers, and voice-first terminal/Desktop users.

---

## 8. Backlog Watch

Long-lived or high-impact items still open without a clear fix PR — candidates for maintainer triage:

- **[#84921](https://github.com/NousResearch/hermes-agent/issues/84921)** (open since **2026-08-13**, 4 👍) — Autolink toggle. High community interest, low effort, still `needs-decision`. **Good candidate to schedule.**
- **[#103591](https://github.com/NousResearch/hermes-agent/issues/103591)** (open since **2026-09-05**) — Real-profile browser teardown. Privacy-relevant, no PR.
- **[#34001](https://github.com/NousResearch/hermes-agent/issues/34001)** (open since **2026-05-28**) and **[#34026](https://github.com/NousResearch/hermes-agent/issues/34026)** (open since **2026-05-28**) — custom-provider timeout normalization and Docker non-root home breakage; both P2/P3, both aging ~7 months.
- **[#34171](https://github.com/NousResearch/hermes-agent/issues/34171)** (open since **2026-05-28**) — `xai-oauth` auxiliary 403s. Breaking compression/vision for xAI users; `sweeper:reported`.
- **[#34185](https://github.com/NousResearch/hermes-agent/issues/34185)** (open since **2026-05-28**) — `hermes uninstall` broken on Windows; platform-compat, P2.
- **[#91402](https://github.com/NousResearch/hermes-agent/pull/91402)** (open since **2026-08-21**) — CLI pre-filled search PR; small, dormant ~4 months, likely needs review.
- **[#134935](https://github.com/NousResearch/hermes-agent/pull/134935)** (open since **2026-10-08**) — `session.create` dead-session fix; `needs-decision`.

**Recommendation:** The 2026-05-28 cluster (#34001, #34026, #34171, #34185) has been open ~7 months and spans providers, Docker, and Windows uninstall — worth a dedicated triage sprint before v1.1.2 GA.

---

*Digest generated from GitHub activity snapshot (issues/PRs updated in last 24h, 2027-01-01). Comment counts on PRs omitted where `undefined` in source; issue links use `NousResearch/hermes-agent` canonical form.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2027-01-01

## 1. Today's Overview

IronClaw enters 2027 in a state of near-total quiet: only **one issue was updated in the last 24 hours**, and it was a closure rather than new activity. No pull requests were opened, merged, or updated, and no new releases were published. The sole active thread is a long-running release-pipeline verification issue (#6160) that was finally closed after roughly five and a half months of dormancy. With zero open PRs and zero open issues recorded in today's window, the repository's day-to-day development cadence appears effectively paused — a pattern worth watching for a project of this scope.

## 2. Releases

No new releases were published. The project has no releases listed in the current data window.

## 3. Project Progress

No pull requests were merged or closed today, so there is no code-level progress to report. The only advancement is the closure of **Issue #6160**, which tracked verification of the IronClaw Reborn release pipeline's ability to build binaries across multiple CPU architectures and OS targets. Its closure suggests the referenced release workflow audit was resolved, though no accompanying PR or release confirms a shipped fix — maintainers may want to link the resolution artifact publicly.

## 4. Community Hot Topics

Activity is minimal, with only one item to highlight:

- **[Issue #6160](https://github.com/nearai/ironclaw/issues/6160)** — *"Build IronClaw Reborn binaries for multiple CPU architectures in the release pipeline"* — 2 comments, 0 reactions. Opened 2026-07-16 by `think-in-universe`, updated 2026-12-31, closed today.

**Underlying need:** The issue reflects a core distribution requirement for any self-hosted AI agent: users run IronClaw on heterogeneous hardware (ARM servers, Apple Silicon, x86 cloud instances), and a release pipeline that only produces a single-architecture binary limits adoption. The low engagement (2 comments, 0 👍) despite the issue's importance suggests either the discussion happened elsewhere or the project's community is currently small. The near-6-month resolution time is a signal of maintainer bandwidth constraints rather than lack of user interest.

## 5. Bugs & Stability

No bugs, crashes, or regressions were reported in the last 24 hours. Issue #6160, while closed today, was framed as a **release-engineering verification task** rather than a runtime bug — it concerned build reproducibility across architectures, not agent instability. No severity ranking is applicable today.

## 6. Feature Requests & Roadmap Signals

No new feature requests were filed today. Based on the single closed issue, the clearest roadmap signal remains **multi-architecture and multi-OS binary distribution** for IronClaw Reborn. If the pipeline verification succeeded, the natural next step would be an actual release artifact covering ARM64 and x86_64 targets — worth watching for in the coming weeks. Given zero open PRs, no feature is currently in-flight, which makes near-term roadmap predictions low-confidence.

## 7. User Feedback Summary

The data window contains no direct user feedback, complaints, or satisfaction signals. The only implicit signal is from issue #6160's author (`think-in-universe`), whose use case centers on **reliable, reproducible cross-platform release builds** — a maintainer- or power-user-level concern typical of infrastructure-minded contributors rather than end users. With no comments beyond two and zero reactions, there is insufficient data to assess broader user sentiment today.

## 8. Backlog Watch

No open issues or open PRs appear in today's data, so there is **no visible backlog requiring maintainer attention** from this snapshot. However, the absence of any open items is itself notable: it may indicate a healthy cleared queue, or it may reflect reduced community filing activity. Maintainers should verify that older open items are not being silently missed by the data feed, and consider publishing the resolution details for #6160 so the multi-architecture build outcome is transparent to downstream users.

---

**Health Assessment:** Stable but idle. The project shows no regressions or unresolved community friction, yet also no forward momentum — zero open PRs, zero releases, and a single closure dominating the day's activity. The key risk indicator is cadence: a five-month gap to close a release-pipeline issue suggests maintainer throughput may be the limiting factor heading into 2027.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2027-01-01

## 1. Today's Overview

QwenPaw enters 2027 with **very high development velocity**: 20 PRs and 12 issues updated in the last 24h, though activity skews heavily toward maintenance rather than release. **Zero new releases** and **no issues closed today** suggest the project is in an intense pre-release stabilization phase—many fixes are in flight but not yet landed. A notable pattern is the concentration of bug reports on **Windows-specific shell/sandbox behavior** and **AgentScope Platform-hosted deployments**, indicating the user base has expanded beyond local desktop usage into production and enterprise scenarios. Community engagement is healthy (every issue/PR has at least 1 comment), and **first-time contributors are well represented** (5+ PRs tagged `first-time-contributor`), a positive signal for project accessibility. However, a significant portion of today's open PRs are large (size/L–XXXL) and still under review, so throughput is constrained by reviewer bandwidth.

---

## 2. Releases

**None.** No new releases published today. The last visible version references in issues/PRs point to the `2.3.x` line (`2.3.1.post1`, `2.3.2b1`), with fixes accumulating on `main` (e.g., commit `f1489f0d`). Users should not expect an immediate release; the volume of open fix PRs suggests a `2.3.2` patch may be brewing but is not yet tagged.

---

## 3. Project Progress

**Merged/Closed today: 1 PR**

- **#9436 [CLOSED]** `feat(skill-pool): sort skills by name or last updated` ([link](https://github.com/agentscope-ai/QwenPaw/pull/9436)) — Resolves #9373. Adds a sort dropdown to the Skill Pool toolbar (by Name or Last updated, with toggle direction). Small but user-visible UX improvement.

**Notable in-flight work (not yet merged):**
- **#9585 (XXXL)** `feat(runtime): route subscriptions and delegated work through session messaging` — extends the session runtime from #9286 to allow chats to follow multiple event sources and collect results after a turn ends. This is an architectural enabler for long-running/async agent work.
- **#9558 (XXXL)** `refactor(channels): decouple worker startup from platform connectivity` — removes the fixed 10s startup timeout that could kill healthy workers on slow machines.
- **#9417 (XXXL)** `feat(console): add full-duplex voice chat with agent handoffs` — a major console capability addition.
- **#9581 (XL)** `feat(loop): persist mode selection per session and unify active mode switching`.

The project is clearly investing in **runtime architecture, channel robustness, and console interactivity** rather than surface features.

---

## 4. Community Hot Topics

All today's issues have small comment counts (1–2), so "hot" is relative. The most substantively discussed items:

1. **#9143** `[Proposal / Existing Implementation] 为 QwenPaw Runtime 提供通用的远程工具执行能力` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9143)) — Split from #8959. Proposes decoupling Agent Runtime from tool execution environments (files, shell, etc.) so standard and Hub-managed runtimes share the capability. An enterprise team reports having this running internally. **Underlying need:** enterprise deployment flexibility and multi-tenant tool execution.

2. **#9130** `[Proposal] 将现有共享空间能力迁移为 Hub 团队 Runtime` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9130)) — Companion to #9143; proposes team-owned runtimes with per-member identity preservation ("SHARED OwnerSpace"). **Underlying need:** team collaboration with auditability and shared agent/session/project state.

3. **#9596** `[Bug]: QwenPaw Console on AgentScope Platform fails to start — ChunkLoadError / 404 assets` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9596)) — Console cannot start at all despite instance showing `Running`. **Underlying need:** hosted-platform reliability; this blocks all console users on the platform.

4. **#9587** `[Question]: unify screenshots to 85% WebP` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9587)) — Data-backed proposal citing **-67.7% size (3.09×)** on real browser screenshots. **Underlying need:** token/bandwidth cost reduction for vision-enabled agents.

5. **#9582** `[Performance]: Session switch takes 5–13s on network-backed workspaces` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9582)) — Detailed profiling: `TranscriptCatalog` reopens the store per operation, `/messages` resolves fork capability per turn (N+1). **Underlying need:** NFS/hosted workspace performance.

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| **Critical** | [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | Console on AgentScope Platform fails to start (ChunkLoadError, 404 assets) while instance reports `Running`. Totally blocks hosted console users. | None yet |
| **High** | [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) | Read-only ACE mount on `%USERPROFILE%` leaks an orphan AppContainer SID into inherited DACLs, breaking unrelated Chromium/Electron apps. Windows 11, Desktop `2.3.1+post.1`. | **Yes — #9591 (XXL)** `fix(sandbox): prevent inheritable AppContainer grants on sensitive Windows roots` |
| **Medium** | [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586) | `execute_shell_command` mis-decodes mixed UTF-8/CP936 output and preserves ANSI escapes on Chinese Windows. Reproducible on `2.3.1.post1` and `main`. | **Yes — #9594 (S)** |
| **Medium** | [#9592](https://github.com/agentscope-ai/QwenPaw/issues/9592) | `run_tool_batch(last_only=True)` returns intermediate **draft text after the final answer** when an attachment is involved. `2.3.2b1`. | **Yes — #9593 (S)** |
| **Medium** | [#9582](https://github.com/agentscope-ai/QwenPaw/issues/9582) | Session switch 5–13s (up to 28s full history) on NFS-backed workspaces; idle CPU, threads blocked. | **Yes — #9583 (L)** `perf(chats): batch history fork capability lookups` (addresses the N+1) |
| **Low** | (none reported today) | — | — |

**Observations:** Two of the four substantive bug reports are **Windows-specific**, and three bugs were filed with a corresponding fix PR within 24h—fast turnaround for the easy/small ones. The two hardest (#9596 platform console, #9579 Windows DACL) have larger or absent fixes and are the true stability risks going into the new year.

---

## 6. Feature Requests & Roadmap Signals

Active enhancement/feature requests today:

- **#9584** `[Feature] Load tool schemas on demand and offer minimal context for delegated tasks` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9584)) — argues a specialist subagent shouldn't inherit the user's personal profile/birthday etc. Strong signal for **context isolation / least-privilege subagents**.
- **#9578** `[Feature] Reduce run_tool_batch prompt overhead by loading extended examples on demand` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9578)) — compact callable definition + lazy syntax guide. Prompt-efficiency theme.
- **#9590** `[Feature] 删除会话时保留 deleting 文件15天, 恢复 v2.3 之前语义` ([link](https://github.com/agentscope-ai/QwenPaw/issues/9590)) — revert to soft-delete (keep `.deleting-*` 15 days, configurable). A **data-safety regression** complaint about 2.3.x.
- **#9587** (WebP screenshots, above).
- **#8626 (PR)** `feat(crons): per-job thinking_level override` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8626)) — reduce reasoning latency/tokens for scheduled pipeline jobs.

**Predictions for next version (2.3.2 or 2.4):**
1. **Shell/encoding + Windows sandbox fixes** (#9594, #9591) — small and already PR'd.
2. **Tool-batch correctness fix** (#9593).
3. **History/fork performance batching** (#9583).
4. Possible **prompt-token-reduction features** (#9578, #9584) if maintainers prioritize cost.
5. **Per-job cron `thinking_level`** (#8626) is likely if it clears review.

The two largest roadmap signals—**remote tool execution (#9143)** and **team/Hub runtimes (#9130)**—are enterprise-driven and will likely require dedicated design discussions before landing.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Deletion semantics change in 2.3** broke user expectations (#9590) — perceived as data loss.
- **Performance on hosted/NFS workspaces** is a recurring frustration (#9582: 5–13s per switch).
- **Windows shell output corruption** (#9586) and **sandbox DACL breakage of unrelated apps** (#9579) harm desktop experience.
- **Plan-mode + subagent runs are slow** (#9580: a task took **122.3 min across 30 workers**, writing 32.1min, review 38.9min). This is a real workflow-blocking complaint about orchestration efficiency, not just latency.
- **Hosted Console 404s** (#9596) erode trust in the platform offering.

**Use cases (satisfaction signals):**
- Personal-assistant usage with subagents (#9584).
- Scheduled/cron pipelines (#8626).
- Enterprise multi-tenant deployments with shared agent space (#9130, #9143).
- Full-duplex voice interaction demand (#9417).
- Cross-channel control commands in Feishu/QQ/WeChat/DingTalk (#8480).

Overall sentiment is **constructive and demanding**—users are report-driven and PR-with-bug filings show a mature contributor base, but there is clear pressure on **performance, Windows compatibility, and data-safety defaults**.

---

## 8. Backlog Watch

Long-unanswered or stalled important items needing maintainer attention:

- **#8480** `fix(channels): keep control-command routing on the user's own text in quoted replies` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8480)) — Open since **2026-10-28** (≈2 months). Fixes `/stop` and similar commands being ignored when users quote/reply. Broad impact across Feishu, QQ, WeChat, WeCom, DingTalk, OneBot, Yuanbao. **No maintainer merge despite being size/M.**
- **#8626** `feat(crons): per-job thinking_level override` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8626)) — Open since **2026-11-08**. Clear cost/latency win for scheduled jobs; still unmerged.
- **#8020** `feat(providers): add cooldown to model fallback candidates` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8020)) — Open since **2026-09-29** (3 months). Addresses repeated waiting on rate-limited/unavailable models. Significant reliability improvement, apparently stalled.
- **#9011** `fix(console): keep Android keyboard Enter in the chat draft` ([link](https://github.com/agentscope-ai/QwenPaw/pull/9011)) — Open since **2026-12-01**; small fix, mobile UX.
- **#9143 / #9130** (issues, above) — Opened 2026-12-08; proposals with an existing enterprise implementation. They need maintainer design direction; the longer they sit, the more the enterprise fork diverges.
- **#9417** `feat(console): add full-duplex voice chat` (XXXL, since 2026-12-22) — Large feature; monitor for reviewer assignment.

**Recommendation:** The oldest unmerged PRs (#8020, #8480, #8626) are low-risk, well-scoped fixes with clear user value; clearing them would improve both reliability and contributor morale. The two enterprise proposal issues (#9143, #9130) warrant an explicit maintainer response to prevent divergent implementations.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2027-01-01

## 1. Today's Overview

ZeroClaw enters 2027 with high sustained activity: 50 issues and 50 PRs were updated in the last 24 hours, but the day produced **zero new releases** and only 6 merged/closed PRs against 44 still open — a sign that work is accumulating faster than it is landing. The project remains in pre-1.0 development, with the v1.0.0 roadmap tracker (#12712) still open and actively updated, and the workspace is staging a v0.9.2 release bump (#13917) that has not yet merged. A cluster of high-severity security and data-integrity issues (sandbox policy bypasses, transcript data loss, dead security controls) dominates the open backlog, several with fix PRs in flight. Overall health is **active but congested**: strong contributor engagement, visible roadmap discipline (multiple tracker issues), yet a widening gap between accepted work and shipped fixes.

## 2. Releases

**No new releases today.** The latest release remains v0.9.1.

Note: PR #13917 (`chore(release): bump version to v0.9.2`) is open and updated today, preparing the next patch release. If merged, expect a v0.9.2 with the changes accumulated since v0.9.1 — but it has not landed, so no release notes are official yet.
- https://github.com/zeroclaw-labs/zeroclaw/pull/13917

## 3. Project Progress

Only 5 issues and 6 PRs were closed/merged in the last 24h window, so today's shipped surface is small. Notable closures and in-flight advances:

- **Closed — #10891** "Carry channel provenance through runtime admission and steering": a security/architecture slice of the larger #6971/#8583 provenance contract was completed. https://github.com/zeroclaw-labs/zeroclaw/issues/10891
- **Closed — #8766** "Add user-behavior E2E coverage for first-run setup": first-run setup (quickstart, ZeroCode onboarding, config generation, doctor visibility) now has E2E coverage. https://github.com/zeroclaw-labs/zeroclaw/issues/8766
- **Closed — #9511** "Surface diff-aware Semgrep findings as an advisory PR comment": CI security feedback moves out of the rarely-visited Security tab into PR comments. https://github.com/zeroclaw-labs/zeroclaw/issues/9511
- **Closed — #10659** "Budget-exceeded Code turn loses visible progress after session restore": a workflow-blocking (S1) ZeroCode/ACP bug was fixed. https://github.com/zeroclaw-labs/zeroclaw/issues/10659
- **Closed — #13761** "MySQL 8 official support": MariaDB-derived MySQL backend promoted toward official support. https://github.com/zeroclaw-labs/zeroclaw/issues/13761

**In-flight feature work (open PRs, not yet merged):** the 17-slice "Goal Mode V1" stack (#11883–#11889) continues to advance in parallel drafts; session approval/recovery stack integration (#13861); native-language agent aliases (#13052); and cost-limit operator override (#11589).
- Goal Mode slices: https://github.com/zeroclaw-labs/zeroclaw/pull/11889 · https://github.com/zeroclaw-labs/zeroclaw/pull/11888 · https://github.com/zeroclaw-labs/zeroclaw/pull/11887

## 4. Community Hot Topics

Ranked by comment activity in the window:

1. **#12712 [Tracker]: Roadmap to v1.0.0** — 9 comments, updated today. The central coordination artifact for what v1.0.0 means and when. High community interest in release predictability. https://github.com/zeroclaw-labs/zeroclaw/issues/12712
2. **#5316 [Feature]: Complete SearXNG configuration and web-search failure recovery** — 8 comments, open since April 2026 and still in the parking lot. Persistent demand for a privacy-respecting search provider plus CAPTCHA-resilient web search. https://github.com/zeroclaw-labs/zeroclaw/issues/5316
3. **#10891 / #10781** — 7 comments each. Provenance through runtime admission (now closed) and inert context/history config keys (still open). Both reflect a recurring theme: **documented config that doesn't actually do anything.** https://github.com/zeroclaw-labs/zeroclaw/issues/10781
4. **#10673 [Bug]: Persist failed ACP turns on the daemon RPC path** — 5 comments, S1. Failed/cancelled turn persistence on ZeroCode's Code pane RPC path. https://github.com/zeroclaw-labs/zeroclaw/issues/10673
5. **#13549 [Bug]: Channel turns re-prefill the whole conversation** — 5 comments. Prefix-cache divergence caused by an unpersisted `[turn-context]` preamble — a cost/latency problem for channel users. https://github.com/zeroclaw-labs/zeroclaw/issues/13549

**Underlying needs:** the community is voicing three consistent asks — (a) *trustworthy configuration* (keys that are inert or silently ignored), (b) *reliable long-session behavior* (transcript persistence, prefix cache, prompt budgets), and (c) *release clarity* (the v1.0.0 roadmap tracker is the most-commented item).

## 5. Bugs & Stability

Ranked by severity. Fix PRs noted where a corresponding PR exists.

| Severity | Issue | Impact | Fix PR? |
|---|---|---|---|
| **S0** | [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) — session transcript rewrites drop rows appended by another writer (channel trim, WebSocket, RPC Chat) | Data loss / multi-writer corruption | No dedicated PR surfaced |
| **S0** | [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) — shell allowlist misses equivalent argument forms, so allowlisted tools run refused commands | Sandbox/allowlist bypass | Partial — [#13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911) hardens shell approval handling |
| **S2/S1** | [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) — OTP `gated_actions`, emergency `tool-freeze`/`domain-block`, `forbidden_commands` have no effect; shell path check raceable | Documented security controls are inert | No dedicated PR |
| **S1** | [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) — failed ACP turns not persisted on daemon RPC path | Workflow blocked on Code pane | In progress |
| **S2** | [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) — channel turns re-prefill whole conversation; prefix cache diverges | Cost/latency degradation | No PR |
| **S2** | [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) — system prompt size budget not enforced (unlimited default) | Oversized prompts, silent truncation | Related to #13786 |
| **S2** | [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) — skills silently dropped when `max_system_prompt_chars` exceeded (happens with all tools enabled) | Silent capability loss | No PR |
| **S2** | [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) — remote config changes cannot reload daemon; error references nonexistent `zeroclaw reload` | Operator UX / misleading error | No PR |
| **S2** | [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) — WebUI saves `chat_template_kwargs` as string not object | Provider misconfiguration | No PR |
| **S2** | [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) — `cron_run` lacks recursion/self-invocation guard | Runaway scheduler loops | No PR |
| **S2** | [#10673-adjacent]**#12396** — `history_pruning.keep_recent` / `collapse_tool_results` are dead knobs | Config trust | [#13906](https://github.com/zeroclaw-labs/zeroclaw/pull/13906) adds warnings |

Also active: **#13830** (dashboard Sessions tab doesn't refresh after channel/CLI turns), **#10673**, and the recurring **advisory-scan failures** (#13586, #13509) tracking RUSTSEC advisories RUSTSEC-2026-0691 through -0704.
- https://github.com/zeroclaw-labs/zeroclaw/issues/13586 · https://github.com/zeroclaw-labs/zeroclaw/issues/13509

**Takeaway:** the most serious pattern is *documented-but-inert security/config controls* (#13331, #12396, #10781) plus *multi-writer data loss* (#13620). These undermine operator trust more than any single crash.

## 6. Feature Requests & Roadmap Signals

Active feature requests, with a prediction on near-term inclusion:

- **#13577 — Pre-turn decision model layer** for routing/orchestration (opt-in lightweight classifier before the main model). Fits the provider-router direction; plausible in a v0.10.x minor. https://github.com/zeroclaw-labs/zeroclaw/issues/13577
- **#13585 — Vector + hybrid recall for PostgreSQL memory backend** (pgvector cosine search). Small, contained; likely post-1.0 memory work. https://github.com/zeroclaw-labs/zeroclaw/issues/13585
- **#11956 — Microsoft MXC sandbox backend** (native Windows). Strategic for Windows support; medium-term. https://github.com/zeroclaw-labs/zeroclaw/issues/11956
- **#12669 — Gemini provider modernization** (retire Gemini CLI / Code Assist OAuth for API-key/Vertex/Enterprise paths). Google has retired the old OAuth; this is likely **pressing and near-term**. https://github.com/zeroclaw-labs/zeroclaw/issues/12669
- **#13452 — Copy button for code blocks in dashboard chat** (small UX win; could land in v0.9.2/0.10). https://github.com/zeroclaw-labs/zeroclaw/issues/13452
- **#5316 — SearXNG + web-search failure recovery** (long-parked since April 2026, high demand). https://github.com/zeroclaw-labs/zeroclaw/issues/5316

**Prediction for next release:** v0.9.2 (staged in #13917) is a patch bump — expect shell-approval hardening (#13911), config warnings for dead keys (#13906), Windows Qdrant test fixes (#13918), and possibly the PostgreSQL/MySQL memory touch-ups. Larger items (Goal Mode V1, pre-turn decision layer, MXC, Gemini modernization) are more likely targeted at v1.0.0 or a v0.10.x minor.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **"Config that lies."** Multiple issues (#10781, #12396, #13331) report documented keys that do nothing — `history_pruning.*`, `collapse_tool_results`, OTP `gated_actions`, emergency `tool-freeze`. Users set them expecting behavior changes and get silence. Fix #13906 only adds warnings, not behavior.
- **Silent capability loss.** #13786 reports skills are silently dropped whenever all tools are enabled because the default 64,000-char prompt budget can't hold identity files (~20 KB) + all tool schemas. No error — just missing skills.
- **Cost/latency friction.** #13549 (channel turns re-prefill the whole conversation) and #10659 (budget-exceeded turns lose progress) hurt users running long, continuous sessions — exactly ZeroClaw's target use case.
- **Operator confusion.** #13898 reveals a bad UX trap: a remote config change cannot reload the daemon and the error tells users to run a command that doesn't exist.

**Use cases surfacing:** channel-first deployments (Telegram, Mattermost, Matrix, Discord), long-running autonomous agents with memory, budget-capped production runs, and privacy-conscious search (SearXNG). The "Goal Mode" work and #11908/#13786 prompt-budget issues show users pushing agents toward longer, tool-rich, multi-step tasks.

**Satisfaction signals:** strong contributor momentum (the 17-slice Goal Mode stack, multiple trackers, active roadmap), and closing a workflow-blocking S1 (#10659) plus first-run E2E coverage (#8766) are positive. The main dissatisfaction is **trust and predictability** — dead knobs and silent failures, not missing features.

## 8. Backlog Watch

Long-unanswered / needs-maintainer items:

- **#5316** — SearXNG + web-search recovery. Open since **2026-04-05**, 8 comments, tagged `status:parking-lot` · `help wanted` · `risk:high`. Nine months old with clear demand and no landing. https://github.com/zeroclaw-labs/zeroclaw/issues/5316
- **#13331** — Dead security controls (OTP `gated_actions`, `tool-freeze`, `domain-block`, `forbidden_commands`). Marked S2 but security-relevant; no dedicated fix PR. **Highest-priority under-triaged item.** https://github.com/zeroclaw-labs/zeroclaw/issues/13331
- **#13620** — S0 multi-writer transcript data loss. S0 severity with no surfaced fix PR — should be escalated. https://github.com/zeroclaw-labs/zeroclaw/issues/13620
- **#10781 / #12396** — Inert context/history config keys. Open since **2026-09-11 / 2026-11-11**; only a partial warning PR (#13906) addresses them. https://github.com/zeroclaw-labs/zeroclaw/issues/10781
- **#11883–#11889 (Goal Mode V1 stack)** — Draft PRs open since **2026-10-19** (~10 weeks), intentionally stacked. Needs coordinated review/merge to avoid a long-lived mega-branch. https://github.com/zeroclaw-labs/zeroclaw/pull/11889
- **#11589** — Operator cost-limit override. Open since **2026-10-07**, tagged `needs-maintainer-review`. https://github.com/zeroclaw-labs/zeroclaw/pull/11589

**Recommendation for maintainers:** triage the three trust/integrity items first — #13331 (inert security controls), #13620 (S0 data loss), and the inert-config family (#10781/#12396/#13786) — since each erodes operator confidence more than any single missing feature, and two of them are explicitly security-tagged.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*