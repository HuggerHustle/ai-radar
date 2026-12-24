# OpenClaw Ecosystem Digest 2026-12-24

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-24 01:20 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-24

## 1. Today's Overview

OpenClaw remains in a high-velocity maintenance and feature phase: 500 issues and 500 PRs were updated in the last 24 hours, with 393 open/active issues, 311 open PRs, and 189 PRs merged or closed. Two releases shipped (v2026.12.19 stable and v2026.12.21-beta.2), both focused on upgrade rollback safety and update cleanup. Activity is heavily skewed toward bug triage and stability hardening rather than new feature landings — several P0/P1 crash-loop, message-loss, and session-state issues remain open with maintainer review pending. The ratio of open issues (393) to closed (107) suggests the backlog is growing faster than it is being burned down, and long-lived "diamond lobster"–rated issues from September–November are still unresolved in December. Overall: healthy contributor engagement, but accumulating reliability debt in core areas (plugin runtime, gateway startup, session/memory handling).

## 2. Releases

### v2026.12.21-beta.2
- **Highlights:** Failed upgrades that roll back after importing older chats no longer lose those chats — users can read them on the previous version and retain them on retry (related #230341, thanks @daniel-lxs and @RomneyDa).
- Automatic update cleanup and `openclaw update cleanup` now preserve [more state — release note truncated].
- No breaking changes or migration steps stated in the provided notes.

### v2026.12.19 (stable)
- 295 commits · 273 pull requests · 98 contributors.
- Release notes and changelog published at docs.openclaw.ai/releases; content is duplicated across both formats.
- No breaking changes or migration notes surfaced in the digest data.

**Assessment:** Both releases are incremental/stability-oriented. The beta specifically targets the upgrade/rollback path — a recurring pain theme in the issue tracker (see §5 and §7).

## 3. Project Progress

- **189 PRs merged/closed** in the last 24h (out of 500 updated), indicating steady merge throughput.
- Notable closed/fixed items:
  - #185578 (CLOSED) — Gateway heap floor ratchet / system prompt reachability leak (~25 MiB/h).
  - #138260 (CLOSED) — `doctor runtime-tool-schemas` self-check failure.
  - #148559 (CLOSED) — `gpt-5.4-nano` indeterminate OpenAI route.
  - #163956 (CLOSED) — Image drafts failing after temp image removal.
  - #164811 (CLOSED) — ClawHub community plugin false "provenance-invalid".
  - #217125 (CLOSED) — OpenAI model discovery using audio-only key profile.
  - #227114 (CLOSED) — Exec approvals docs vs. behavior mismatch.
  - #227686 (CLOSED) — Google docs default model mismatch (`gemini-4-carbon` vs `gemini-4-argon`).
- Release-doc PR #230849 (add OpenClaw 2026.12.19 patch notes) was closed after being folded into the release process.

**Progress signal:** Bug-fix velocity is real, but most closures are on medium-severity issues; the highest-severity P0/P1 items remain open (see §5).

## 4. Community Hot Topics

Most-commented items in the last 24h (all with links):

| Rank | Item | Type | Comments | Notes |
|---|---|---|---|---|
| 1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) | Issue (OPEN, P1) | 39 | Large-session context reads scan full transcript before applying model-context limits; 19–25s `session context snapshot read` on a 231,865-event Telegram session. |
| 2 | [#192547](https://github.com/openclaw/openclaw/issues/192547) | Issue (OPEN, P2) | 36 | Gateway OOM on constrained ARM64 hosts under 1 GiB memory limit. |
| 3 | [#143017](https://github.com/openclaw/openclaw/issues/143017) | Issue (OPEN, P2) | 29 | Prompt-cache prefix rewrites measured at 21.3M cache-write tokens; persistent session churn. |
| 4 | [#181662](https://github.com/openclaw/openclaw/issues/181662) | Issue (OPEN, P2) | 28 | `npm update` keeps Gateway stopped ~19 min during activating; downtime grows each release. |
| 5 | [#157989](https://github.com/openclaw/openclaw/issues/157989) | Issue (OPEN, P1) | 26 | Plugin source capture rewrites ~1.1–1.4 GB per CLI command, ~6.5 GB per Gateway start; SSD wear. |
| 6 | [#211588](https://github.com/openclaw/openclaw/issues/211588) | Issue (OPEN, P1) | 19 | Plugin loads recopy dependencies on Gateway main thread (2.5–11.7s stalls). |
| 7 | [#125764](https://github.com/openclaw/openclaw/issues/125764) | Issue (OPEN, P1) | 17 | Telegram outbound sends dead-lettered after one network failure; silent message loss. |

**Underlying needs analysis:**
- **Performance & resource discipline at scale** (#185111, #143017, #211588): users running long-lived, high-volume sessions are hitting CPU, memory, token-cost, and SSD-wear ceilings. There is a clear demand for incremental context reads, plugin capture reuse, and prompt-prefix stability.
- **Upgrade reliability** (#181662, #203897, #167072): installs and updates that leave the Gateway stopped, restart-looping, or on a half-written tree are the single most recurring class of complaints.
- **Message delivery guarantees** (#125764, #173650, #216628, #225869): silent drops, unretried sends, and lost subagent updates erode trust for production/messaging use cases.

No PRs in the top list had comment counts exposed (showing `undefined`), but several high-visibility PRs are in flight: #215616 (shared sandbox workspace isolation, XL, P1, security), #231488 (API key scoping), #231478 (removed-user automation cleanup, P1), #222786 (background chat while a request runs).

## 5. Bugs & Stability

Ranked by severity (P0 → P1 → P2), noting fix-PR status:

### P0
- [#229458](https://github.com/openclaw/openclaw/issues/229458) — **Onboarding cancellation leaves partial config; installer never re-offers onboarding.** `impact:ux-release-blocker`, `maturity:stable`. No new-fix PR flagged; needs maintainer + product decision.
- [#214616](https://github.com/openclaw/openclaw/issues/214616) — **Gateway self-kills on WAL sidecar identity mismatch; checkpoint zeroes three pages.** Data-loss + crash-loop. No fix PR flagged; needs live repro.
- [#167072](https://github.com/openclaw/openclaw/issues/167072) — **Logged-out Tailscale node (NeedsLogin) aborts Gateway startup and restart-loops the unit.** No fix PR flagged; needs product/security review.

### P1
- [#185111](https://github.com/openclaw/openclaw/issues/185111) — 19–25s context snapshot reads on large sessions (top-commented).
- [#157989](https://github.com/openclaw/openclaw/issues/157989) — Massive plugin capture writes/SSD wear.
- [#211588](https://github.com/openclaw/openclaw/issues/211588) — Plugin load stalls on Gateway main thread.
- [#125764](https://github.com/openclaw/openclaw/issues/125764) — Telegram dead-lettering after single attempt.
- [#95506](https://github.com/openclaw/openclaw/issues/95506) — MCP stdio session duplication for identical workspace/config (maintainer-tagged).
- [#228360](https://github.com/openclaw/openclaw/issues/228360) — Claude CLI HTTP 400 third-party usage regression on 2026.12.15/16.
- [#194285](https://github.com/openclaw/openclaw/issues/194285) — Control UI session list 4–10s (sessions.list materializes 10k rows).

### P2 (selected, high-activity)
- [#192547](https://github.com/openclaw/openclaw/issues/192547) — Gateway OOM on ARM64 under 1 GiB.
- [#143017](https://github.com/openclaw/openclaw/issues/143017) — Prompt-cache prefix rewrites.
- [#181662](https://github.com/openclaw/openclaw/issues/181662) — 19-min Gateway downtime during npm update.
- [#203897](https://github.com/openclaw/openclaw/issues/203897) — Gateway restarts into half-written npm tree (`ERR_MODULE_NOT_FOUND` ×5).
- [#211007](https://github.com/openclaw/openclaw/issues/211007) — `session.reset` never rolls sessions whose turns arrive via `sessions_send` (linked PR open).
- [#210960](https://github.com/openclaw/openclaw/issues/210960) — Active Memory injects recall helper reasoning as memory (linked PR open).
- [#205354](https://github.com/openclaw/openclaw/issues/205354) — Session corpus written `.txt` but index reads only `.md`; `recallCount` stays 0.
- [#210995](https://github.com/openclaw/openclaw/issues/210995) — Postgres config hot-reload fails ("connections must run in a worker").

**Fix-PR signals:** #211007 and #210960 show `clawsweeper:linked-pr-open`; several P1s are tagged `clawsweeper:no-new-fix-pr` and `needs-maintainer-review`, meaning fixes are blocked on triage/decision rather than code.

## 6. Feature Requests & Roadmap Signals

Active feature requests in the last 24h:

- [#223244](https://github.com/openclaw/openclaw/issues/223244) — Show managed node runtime precedence in `--dry-run` update previews (P3).
- [#216628](https://github.com/openclaw/openclaw/issues/216628) — A2A outbound message tool returns only a task id; peer replies never reach sender (P2, security review pending).
- [#171201](https://github.com/openclaw/openclaw/issues/171201) — Pass resolver identity to plugin `onResolution` (P2, security review pending).
- [#202488](https://github.com/openclaw/openclaw/issues/202488) — Agent asks for browser take-over from chat and resumes when control is released (P2).
- [#215404](https://github.com/openclaw/openclaw/issues/215404) — Identify which timer fired when a local model request times out (P2).
- [#217068](https://github.com/openclaw/openclaw/issues/217068) — `/usage cost` should retry on partial first result like the Usage page (P3).

**Roadmap prediction:** The strongest candidates for the next stable window are (a) **A2A request/reply completion** (#216628) given multi-gateway agent use is rising, (b) **browser take-over handoff** (#202488) as a UX bridge for auth/2FA flows, and (c) **approval resolver identity** (#171201) as a security-audit enabler. Update-preview transparency (#223244) is low-risk and likely to land opportunistically.

## 7. User Feedback Summary

**Pain points (real, recurring):**
- **Upgrades are fragile and slow.** #181662 (19-min stop), #203897 (half-written tree), #167072 (Tailscale boot loop), plus the beta release explicitly targeting rollback safety. Users upgrading via npm global installs on Ubuntu/systemd are most affected.
- **Resource consumption is surprising and costly.** #143017 (21.3M cache-write tokens), #157989 (6.5 GB per Gateway start), #211588 (main-thread stalls) — users measure and report production traffic, indicating serious/self-hosting operators.
- **Silent message loss breaks trust.** #125764 (Telegram), #173650 (subagent update), #225869 (WebChat truncation), #199411 ("couldn't finish this request" after a delivered turn).
- **Docs drift from behavior.** #227686 (gemini default), #227114 (exec approvals), #217125 (audio key profile), #230849/#231617 (plugin missing-dependency remedy names a command the running Gateway refuses).

**Satisfaction signals:** The volume of precise, wire-captured bug reports (e.g., #143017 with 949 captured requests) and rapid contributor turnaround on docs PRs indicate an engaged, technically sophisticated community. Dissatisfaction clusters around **update reliability and observability** — users can see problems but often lack clear causes (e.g., #215404, #199411 "no cause is logged").

## 8. Backlog Watch

Long-unanswered or repeatedly-stale important items needing maintainer attention:

| Item | Age | Status | Why it matters |
|---|---|---|---|
| [#95506](https://github.com/openclaw/openclaw/issues/95506) — MCP stdio duplication | Since 2026-06-21 | maintainer, P1, needs product decision | Multi-session MCP workloads waste processes; open ~6 months. |
| [#125764](https://github.com/openclaw/openclaw/issues/125764) — Telegram dead-lettering | Since 2026-08-18 | P1, needs product decision | Silent message loss on a top channel; open ~4 months. |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) — Prompt-cache rewrites | Since 2026-09-09 | P2, not-repro-on-main | 21.3M cache-write tokens measured; cost impact. |
| [#141156](https://github.com/openclaw/openclaw/issues/141156) — Workboard expired claims block mutations | Since 2026-09-07 | P2, needs security review | Multi-agent board lockout; security angle. |
| [#157989](https://github.com/openclaw/openclaw/issues/157989) — Plugin capture SSD wear | Since 2026-09-25 | P1, needs maintainer review | Hardware wear on every CLI/Gateway start. |
| [#167072](https://github.com/openclaw/openclaw/issues/167072) — Tailscale boot loop | Since 2026-10-08 | P0, needs product/security review | Restart-looping unit; open ~2.5 months. |
| [#173650](https://github.com/openclaw/openclaw/issues/173650) — Unsent subagent update | Since 2026-10-16 | P2, stale, needs product decision | Completion recorded as delivered but never sent. |
| [#194285](https://github.com/openclaw/openclaw/issues/194285) — 4–10s Control UI session list | Since 2026-11-06 | P1, needs live repro | Regression from 2026.10.7 → 2026.11.1. |

**Backlog health verdict:** The presence of P0/P1 items open for 2–6 months with `needs-product-decision` or `needs-security-review` tags suggests maintainer bandwidth — not contributor supply — is the bottleneck. Prioritizing decisions on #95506, #125764, and #167072 would unblock fixes and reduce the "diamond lobster" accumulation.

---

*Data source: github.com/openclaw/openclaw, snapshot 2026-12-24. Comment counts for PRs were not exposed in the source data (`undefined`).*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot Date: 2026-12-24** · Scope: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape is consolidating around a shared architecture — a **gateway/daemon coordinating sessions, memory, plugins, and multi-channel messaging** — while differentiating sharply on target user, release cadence, and extensibility depth. OpenClaw and Hermes Agent operate at the largest scale (500 and 100 items updated/24h respectively), functioning as the ecosystem's de facto reference implementations, while ZeroClaw, QwenPaw, and IronClaw occupy more specialized niches (Rust-native orchestration, multi-model subagent routing, and dormant activity respectively). A clear **post-launch stabilization pattern** is visible: Hermes just shipped a ~1M-line major release and is absorbing regressions; OpenClaw is deep in reliability-debt triage; ZeroClaw and QwenPaw are in disciplined pre-release maintenance. Across all active projects, the dominant near-term pressure is **not net-new capability but hardening** — update reliability, resource discipline, session/memory correctness, and silent-failure elimination — signaling a market that has moved from "does it work?" to "does it work at production scale, safely?"

---

## 2. Activity Comparison

| Project | Issues Updated/24h | PRs Updated/24h | Releases (recent) | Open vs. Closed Ratio | Health Score¹ |
|---|---|---|---|---|---|
| **OpenClaw** | 500 (393 open / 107 closed) | 500 (311 open / 189 merged) | v2026.12.19 stable · v2026.12.21-beta.2 | 3.7 : 1 | **B– / C+** — high throughput, growing backlog, unresolved P0s |
| **Hermes Agent** | 50 (42 open / 8 closed) | 50 (22 merged/closed) | v1.1.0 "Marquee" + canary | 5.3 : 1 | **B** — strong momentum, elevated regression pressure |
| **QwenPaw** | 20 (14 open / 6 closed) | 46 (18 merged / 28 open) | None (2.3.1 latest) | 2.3 : 1 | **B+** — rapid bug turnaround, healthy review pipeline |
| **ZeroClaw** | 28 (24 open / 4 closed) | 50 (12 merged / 38 open) | None (v0.9.1; v0.9.2 candidate) | 6.0 : 1 | **B–** — clear direction, but security advisory backlog unresolved |
| **IronClaw** | 0 | 0 | None | — | **D** — inactive / dormant |

¹ *Composite of merge velocity, fix-to-bug ratio, unresolved high-severity items, and release-blocking blockers. Not an official metric — analyst judgment from digest data.*

**Reading the table:** OpenClaw leads raw volume by ~10× over its nearest peers but carries the worst open:closed ratio among high-activity projects, with P0 items open 2–6 months. QwenPaw shows the **healthiest fix-to-bug ratio** (6 of 9 tracked bugs have candidate PRs). ZeroClaw's strong PR pipeline is offset by two red security scans and a release-size gate. IronClaw's zero activity represents either dormancy or a reporting gap.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of ecosystem**: 500 issues + 500 PRs updated daily, 189 PRs merged/closed in 24h — a throughput no peer approaches. The 98-contributor stable release and sustained community bug-report quality (e.g., #143017 with 949 captured network requests) mark it as the ecosystem's largest user base and reference implementation.
- **Channel & integration breadth**: multi-channel messaging (Telegram, WebChat, subagent A2A) matured enough that users report production-grade silent-loss bugs — a sign of real deployment at scale.

**Technical approach differences:**
- OpenClaw's architecture leans on a **gateway + plugin runtime with ClawHub community plugins**, a `doctor` self-check subsystem, and WAL-backed session state. This depth creates the very surfaces where its reliability debt concentrates (plugin capture writing 6.5 GB per Gateway start, main-thread plugin load stalls, prompt-cache prefix rewrites at 21.3M tokens).
- Compared to ZeroClaw's **Rust-native, pre-turn orchestration** model or QwenPaw's **multi-model subagent routing**, OpenClaw is a **generalist heavy platform** — broadest capability, highest operational footprint.

**Community size comparison:**
- OpenClaw is in a class of its own among the five projects on raw activity. Hermes matches it on *brand momentum* (850+ contributors in v1.1.0) but at one-tenth the daily traffic. ZeroClaw and QwenPaw are mid-size, high-signal, contributor-driven communities. IronClaw is negligible on current data.

**Caveat:** OpenClaw's position is **volume-strong but decision-constrained** — P0/P1 items tagged `needs-product-decision` or `needs-security-review` suggest maintainer bandwidth, not contributor supply, is the bottleneck.

---

## 4. Shared Technical Focus Areas

Recurring requirements emerging across **two or more** projects:

| Shared Need | OpenClaw | Hermes | QwenPaw | ZeroClaw | Evidence |
|---|---|---|---|---|---|
| **Update/install reliability** | ✅ (#181662 19-min stop, #203897 half-written tree) | ✅ (#174125/#175476 pre-AVX SIGILL) | — | ✅ (release-size gate #11580) | Fragile upgrades are the #1 trust complaint ecosystem-wide |
| **Session/memory correctness** | ✅ (#210960, #205354 corpus/index mismatch) | ✅ (#161043 steer marker promoted, #175441 dup rows) | ✅ (#9215 orphan row blocks workspace) | ✅ (#13620 concurrent-write data loss) | Silent state corruption across all four active projects |
| **Silent failure elimination** | ✅ (#125764 Telegram dead-letter) | ✅ (#175467 Matrix key-share, #170509 wrong model billed) | ✅ (#9447 cron false success) | ✅ (#9786 SOP.toml silent drop) | "Reports success, does nothing/wrong thing" is a cross-project pattern |
| **Resource / cost discipline** | ✅ (#143017 cache tokens, #157989 SSD wear) | ✅ (#169850 latency cut) | ✅ (#9361 14K-char memory injection, #9256 model-picker loop) | ✅ (#13549 prefix-cache invalidation) | Token-cost and I/O-wear anxiety among self-hosters |
| **Security hardening** | ✅ (#215616 sandbox isolation) | ✅ (#161043 prompt-injection vector) | ✅ (#9435 plaintext API keys, #9179 skill-scanner bypass) | ✅ (RUSTSEC-2026-0691–0704) | Sandboxing, secret storage, and advisory hygiene |
| **Multi-model / provider flexibility** | ✅ (model discovery, dry-run precedence) | ✅ (xAI migration, FAL catalog) | ✅ (#4901 per-subagent models, qwen4-max) | ✅ (#7951 local/cloud routing) | Provider churn demands graceful model routing/migration |

**Emergent consensus:** The community is collectively demanding **graceful degradation, loud failures, and operator-tunable guardrails** rather than more features.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Feature focus** | Broadest platform: plugins, multi-channel, A2A | Multi-surface (Desktop/mobile/web) + voice, Discord/TTS | Multi-model subagent routing, skill scanning, Console/Desktop | Rust-native orchestration, live-settings daemon routing, SOP engine | Unknown (inactive) |
| **Target users** | Production/self-hosting operators running high-volume sessions | Power users + mobile-first fleet operators | Multi-model power users, plugin ecosystem builders | Rust/enterprise-leaning, deterministic-orchestration seekers | — |
| **Architecture** | Gateway + plugin runtime + WAL session store (JS/Node surface) | Native mobile + Electron desktop + gateway | Plugin host + Console/Desktop + skill-scanner | Rust workspace (crate decomposition epic #12697), daemon + live-delivery | — |
| **Extensibility model** | ClawHub community plugins; sandbox workspace isolation | SDK/plugins, licensed FAL/vision tools | Plugin theme extension (#8071), skill-bound models | Provider plugins (e.g., Exa search #13608), SOPs | — |
| **Distinctive bet** | Ecosystem breadth & channel coverage | Multi-surface parity & voice | Subagent model selection & security | Live config + pre-turn decision layer | — |

**Key insight:** All four active projects are converging on the **same functional envelope** (multi-channel agent with memory + plugins) but differentiating on **architecture philosophy** — OpenClaw/Node breadth vs. ZeroClaw/Rust determinism vs. Hermes multi-surface UX vs. QwenPaw model-routing flexibility.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — High-velocity at scale:** **OpenClaw** (500/500), **Hermes Agent** (50/50). Both are in intense operating tempo; OpenClaw in *sustained maintenance triage*, Hermes in *post-launch stabilization*.
- **Tier 2 — Disciplined mid-scale iteration:** **QwenPaw** (20/46, 18 merged) and **ZeroClaw** (28/50, 12 merged). Both show the healthiest **fix-to-bug ratios** and clear pre-release discipline.
- **Tier 3 — Dormant:** **IronClaw** (zero activity).

**Rapidly iterating:**
- **Hermes Agent** — one day past a ~1M-line major release, absorbing regressions with `ci-reviewed` merges landing same-day; highest "landing velocity" per item.
- **QwenPaw** — 18 PRs merged in 24h against 28 in review; contributors filing PRs alongside bug reports (#4901→#9454; #9179→#9453).

**Stabilizing:**
- **OpenClaw** — no net-new feature landings; both releases explicitly stability/rollback-oriented; backlog growing faster than burned down.
- **ZeroClaw** — pre-v0.9.2 deck-clearing; 12 merged PRs, 4 closed issues, but gated on a release-policy decision.

**Maturity signals:** Precise, reproduction-rich bug reports across all active projects (versions, commit hashes, `message_uid`, wire captures) indicate a **technically literate, non-hostile, contributor-supplying** community — mature enough to file actionable defects, not just complaints.

---

## 7. Trend Signals

Industry trends extracted from cross-project community feedback, ranked by signal strength:

1. **"Silent failure" is the new top trust-killer.** Across all four active projects, the highest-anxiety bugs are those that *report success while failing* (Telegram dead-lettering, Matrix key-share, wrong-model billing, cron false-success, SOP silent drops). **Value for developers:** invest in loud-failure guarantees, delivery receipts, and self-identifying diagnostics (ZeroClaw's #9786 closure and Hermes' same-day fixes are the template).

2. **Upgrade/install reliability is a competitive differentiator.** Fragile npm/Electron upgrades (OpenClaw 19-min stops, Hermes pre-AVX SIGILL, ZeroClaw release-size gate) are the ecosystem's most recurring complaint class. **Value:** atomic updates, rollback safety (OpenClaw's beta explicitly targets this), and broad-hardware compatibility are now table stakes.

3. **Resource discipline at scale = production readiness.** Users measure token costs (21.3M cache-writes), SSD wear (6.5 GB/boot), and per-message re-prefill. **Value:** incremental context reads, prefix-cache stability, and plugin-capture reuse separate hobby tools from deployable ones.

4. **Explicit, inspectable orchestration is the leading architectural demand.** ZeroClaw's pre-turn decision layer (#7431/#13577/#7951) and QwenPaw's per-subagent model routing (#4901) both push toward **configurable routing before the main LLM call**. **Value:** deterministic, auditable agent behavior beats emergent routing for enterprise adoption.

5. **Multi-surface parity is an unsolved product frontier.** Hermes' top two issues are mobile↔desktop parity failures (voice STT, sidebar/notifications). **Value:** as native mobile apps diverge from plugin-capable desktop/web, parity maintenance becomes a first-class engineering line item.

6. **Memory correctness is trust-critical.** Wrong recall, ignored query options, and concurrent-write data loss (ZeroClaw #13620/#12607/#13612, OpenClaw #210960/#205354) show memory is *not yet reliable enough* for personal-assistant use cases. **Value:** memory backend parity, per-query search-mode honoring, and locking on transcript writes are open opportunities.

7. **Security/financial safety is shifting left.** Plaintext secret storage, skill-scanner bypasses, advisory-scan backlogs (RUSTSEC 0691–0704), and billing-safety fixes (Hermes #170509) signal users expect **secure-by-default** operation. **Value:** secret encryption, sandbox isolation, and prompt-injection resistance (steer-marker promotion) are emerging requirements, not add-ons.

8. **Extensibility depth gates ecosystem growth.** Plugin theme override (QwenPaw #8071, 24 comments, 2.5 months open), provider plugins (ZeroClaw Exa), and SDK stability (Hermes #174783) show the **plugin/extension surface is where ecosystems live or stall**. **Value:** well-designed, versioned extension points compound; underinvested ones become backlog anchors.

**Bottom line for developers:** The winning projects will be those that treat **reliability, observability, and security as features** — not overhead — while the ecosystem's collective backlog converges on the same handful of hardening priorities. Capability differentials are narrowing; trust differentials are not.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-24** · Source: github.com/nousresearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent is in an intense post-launch stabilization window. One day after shipping **v1.1.0 "The Marquee Release"** (the first major version since v1.0.0, spanning ~9,880 commits and 850+ contributors), the project is processing a high volume of activity: **50 issues** and **50 PRs** updated in the last 24 hours. The issue mix is heavily weighted toward open items (42 active vs. 8 closed), and the bug reports cluster around **mobile/desktop parity, gateway session state, and install/update reliability on older hardware**—classic symptoms of a large surface area expanding faster than it can be hardened. Positively, **22 PRs were merged/closed today**, including multiple `ci-reviewed` fixes touching performance, Windows portability, and Desktop rendering robustness, indicating the maintainer pipeline is clearing backlog effectively. Overall health: **strong momentum, elevated but manageable regression pressure**, with the canary channel already tracking v1.1.0.

---

## 2. Releases

Two releases were published on **2026-12-23**, one stable and one canary.

### v1.1.0 — "The Marquee Release" (stable)
- Cumulative scope since v1.0.0: **~9,880 commits · ~2,250 merged PRs · ~12,850 files changed · ~993,000 insertions · ~435,000 deletions · ~810 issues closed · 850+ contributors**.
- The release notes emphasize "The Marquee Release" branding, following v1.0 ("put Hermes on Olympus").
- **Downloads:** Desktop builds distributed via `hermes-assets.nousresearch.com`, with a macOS Apple Silicon (M-series) DMG listed first.
- **Breaking changes / migration notes:** Not itemized in the provided excerpt. Given the scale of changes (~1M insertions), users should expect config and provider-surface migrations—one merged PR today (`#174542`) specifically adds warnings and migration for retired xAI models, suggesting migration tooling is active. **Readers should consult the full v1.1.0 release page for a definitive changelog.**

### canary.20261223T203905Z-v1.1.0
- Canary build of v1.1.0 published the same day, indicating the release branch and canary channel are in lockstep.

**Assessment:** The headline number—**850+ contributors**—is a strong signal of ecosystem health, but the huge insert/delete volume also correlates with the regression reports surfacing today (see §5).

---

## 3. Project Progress

**22 PRs merged/closed today.** Notable landings (all merged/closed, several `ci-reviewed`):

| PR | Area | What it advances |
|---|---|---|
| [#169850](https://github.com/NousResearch/hermes-agent/pull/169850) | Provider/Nous | **Latency:** cuts ~50–80 ms per-turn bookkeeping roughly in half and keeps a warm Nous connection, with identical request bytes. Direct "faster first token" win. |
| [#174542](https://github.com/NousResearch/hermes-agent/pull/174542) | Provider/xAI | Warns and migrates configs pinned to **xAI models retired May 15, 2026**; `hermes doctor` and `hermes migrate xai` now detect them. |
| [#169747](https://github.com/NousResearch/hermes-agent/pull/169747) | Sessions/Streaming | **Robustness:** a malformed message no longer crashes the entire Desktop workspace—degrades gracefully. |
| [#175138](https://github.com/NousResearch/hermes-agent/pull/175138) | Desktop UX | Chat switching now renders once, in final layout (removes spinner → empty pane → jump sequence). |
| [#168530](https://github.com/NousResearch/hermes-agent/pull/168530) | Discord/TTS | Voice-channel speakers' **first words** are no longer dropped while the DAVE key handshake completes. |
| [#170887](https://github.com/NousResearch/hermes-agent/pull/170887) | tool/vision | Managed FAL image models now advertise correct limits/upscale capability. |
| [#170509](https://github.com/NousResearch/hermes-agent/pull/170509) | tool/vision/billing | Unknown FAL video model names now **error instead of silently rendering and billing a different model**. |
| [#120785](https://github.com/NousResearch/hermes-agent/pull/120785) | Windows/security | Planted repo binaries can no longer hijack bare program names (`git`, `node`, `powershell`)—ports `cline#14171`. |
| [#166317](https://github.com/NousResearch/hermes-agent/pull/166317) | tool/vision | Adds **Nano Banana 3** (`google/nano-banana-3`) to the FAL image catalog. |
| [#174783](https://github.com/NousResearch/hermes-agent/pull/174783) | SDK/plugins | Fixes five post-merge regressions (plugin host rename, delegation context, validate, error type, provider update). |

**Open but actively updated (pending):** [#154188](https://github.com/NousResearch/hermes-agent/pull/154188) (Telegram/Discord/Slack file answers now carry the file, not just caption), [#175407](https://github.com/NousResearch/hermes-agent/pull/175407) (atomic same-file batch patch edits), [#175513](https://github.com/NousResearch/hermes-agent/pull/175513)/[#175519](https://github.com/NousResearch/hermes-agent/pull/175519) (Hermes Evolution R&D Factory: skill/file-ledger durability).

**Pattern:** Today's merges skew toward **correctness, billing safety, and performance** rather than net-new surface—appropriate for day-one-after-major-release.

---

## 4. Community Hot Topics

Ranked by comment activity:

1. **[#171166](https://github.com/NousResearch/hermes-agent/issues/171166) — 17 comments, 👍5** *(Android voice messages arrive as plain attachments, never STT'd).* The single most-discussed item. Underlying need: **cross-platform voice parity**—mobile voice is a first-class expectation, and the gateway not running STT breaks the core "talk to your agent" loop.
2. **[#171199](https://github.com/NousResearch/hermes-agent/issues/171199) — 10 comments, 👍3** *(iOS sidebar/notifications/Inbox don't match Desktop).* Underlying need: **feature and UX parity between native mobile and Desktop/web.** The mobile app being native (and unable to load plugins) compounds this.
3. **[#89853](https://github.com/NousResearch/hermes-agent/issues/89853) — 7 comments** *(broker-verifiable durable approval receipt).* Tagged `needs-decision` + multiple `sweeper:risk-*` labels. Underlying need: **enterprise/host-owned authorization**—teams want `/approve` decisions to be independently auditable by an external broker.
4. **[#174125](https://github.com/NousResearch/hermes-agent/issues/174125) — 7 comments** *(desktop build SIGILLs on pre-AVX CPUs via `@electron-internal/extract-zip` ≥1.0.9).* Underlying need: **install/update must not brick older hardware**—see §5.
5. **[#156989](https://github.com/NousResearch/hermes-agent/issues/156989) — 5 comments, 👍1** *(repetition_guard is hardcoded always-on; no config/env to disable).* Underlying need: **operator control over agent heuristics**—power users want tunable guardrails.

**PR-side:** [#175513](https://github.com/NousResearch/hermes-agent/pull/175513) and [#175519](https://github.com/NousResearch/hermes-agent/pull/175519) are the most recently active (Hermes Evolution R&D Factory durability work, both updated 2026-12-24).

**Takeaway:** The hottest conversations are about **mobile↔desktop parity and voice**, not core agent reasoning—signaling a product maturing into multi-surface territory faster than parity is delivered.

---

## 5. Bugs & Stability

Ranked by severity. *Note: "P1/P2" labels below reflect issue tags; fix-PR existence is noted where a matching closed/merged PR appears in the data.*

**Critical / High (P1–P2, regressions & breakage):**

- **[#174809](https://github.com/NousResearch/hermes-agent/issues/174809) — P1/P2 — Data-loss risk.** Desktop Review hides changes in `build/`, `env/`, `vendor/`, `dist/`, etc., but **"Revert all" destroys hidden changes** and "Commit" commits them. *No evident fix PR.* ⚠️ Highest-impact today.
- **[#174125](https://github.com/NousResearch/hermes-agent/issues/174125) & [#175476](https://github.com/NousResearch/hermes-agent/issues/175476) — P2 — Install/update broken on pre-AVX / no-AVX2 x86-64 CPUs** (SIGILL from `@electron-internal/extract-zip` ≥1.0.9). Two separate reports = systemic. Tagged `cause/upstream`. **No fix PR yet.**
- **[#161043](https://github.com/NousResearch/hermes-agent/issues/161043) — P2 — Compaction promotes a steer marker quoted in a tool result to the latest user request.** Tagged `type/security` + `area/compression`. Semantic/security-adjacent prompt-injection vector. No fix PR visible.
- **[#174565](https://github.com/NousResearch/hermes-agent/issues/174565) — P2 — Android rejects `login_id` after self-hosted Nous sign-in; v1.0.8 works.** A **regression** vs. prior release. No fix PR visible.
- **[#175467](https://github.com/NousResearch/hermes-agent/issues/175467) — P2 — Matrix outbound key-share silently fails on Megolm rotation; peers permanently can't decrypt bot messages.** E2EE correctness. No fix PR visible.
- **[#175045](https://github.com/NousResearch/hermes-agent/issues/175045) — P2 — `read_file` fails "not a regular file" on directories over non-host backends** (SSH/Docker/device="user"). No fix PR visible.
- **[#171166](https://github.com/NousResearch/hermes-agent/issues/171166) — P2 — Android voice→STT path broken** (top-voted issue; see §4). No fix PR visible.

**Medium / Moderate:**

- **[#150207](https://github.com/NousResearch/hermes-agent/issues/150207) — P2 — Multiplexed gateway runs MCP discovery serially per profile; boot time is the sum of all profiles' MCP connects.** Scalability/perf.
- **[#174485](https://github.com/NousResearch/hermes-agent/issues/174485) — P2 — Computer Use device="user" bridge handshake never completes** (Hostinger Docker v1.0.6 + Desktop v1.0.7/1.0.8 mismatch).
- **[#175253](https://github.com/NousResearch/hermes-agent/issues/175253) — P2 — Native OIDC leaves `redirect_uri` unencoded → 403 behind Nginx Proxy Manager/WAF.**
- **[#175441](https://github.com/NousResearch/hermes-agent/issues/175441) — P2 — Session resume re-persists interrupted turn's user message** as duplicate `state.db` row (same `message_uid`).
- **[#153705](https://github.com/NousResearch/hermes-agent/issues/153705) — P2 — Homebrew startup falsely reports missing PM tools.**

**Low / P3 (UX nits):** [#147719](https://github.com/NousResearch/hermes-agent/issues/147719) (Windows device-path ValueError), [#167465](https://github.com/NousResearch/hermes-agent/issues/167465) (avatar halo), [#139015](https://github.com/NousResearch/hermes-agent/issues/139015) (model picker checkmark loss), [#169899](https://github.com/NousResearch/hermes-agent/issues/169899) (can't unpin archived session).

**Stability verdict:** The regression cluster is concentrated in **install/update (AVX), session state persistence, and mobile auth**—the three surfaces most sensitive to a 1M-line release. Positive counterweight: today's merges (#169747, #175138, #174783, #170509) closed several crash/billing/rendering failures. **Fix coverage is partial**—the highest-severity items (#174809, #174125/#175476, #174565) currently lack linked fix PRs.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Signal |
|---|---|---|
| Configurable/disableable `repetition_guard` | [#156989](https://github.com/NousResearch/hermes-agent/issues/156989) | Config surface gap; likely a small, low-risk add. |
| Broker-verifiable durable approval receipt | [#89853](https://github.com/NousResearch/hermes-agent/issues/89853) | Tagged `needs-decision`; enterprise-grade auth. Could anchor a v1.2 "governance" theme. |
| Mobile suggested follow-up reply chips | [#171816](https://github.com/NousResearch/hermes-agent/issues/171816) | Mobile↔Desktop parity; explicitly blocked on native plugin loading. |
| Configurable/disableable voice acknowledgement phrases | [#175494](https://github.com/NousResearch/hermes-agent/issues/175494) *(closed same day)* | Quick UX win; may land in a patch. |
| Settings/API-keys/skills sync across machines | [#175489](https://github.com/NousResearch/hermes-agent/issues/175489) *(closed same day)* | Fleet-management need; "sync through nous, encrypted with initial password" proposed. |
| `doctor` check for retired-session residue | [#174889](https://github.com/NousResearch/hermes-agent/issues/174889) | Ties directly to the 5s recovery loop; diagnostics hardening. |
| Desktop: hide Overview tab / choose default right-panel tab | [#169506](https://github.com/NousResearch/hermes-agent/issues/169506) | Post-redesign customization. |
| Auto-use latest provider model | [#16173](https://github.com/NousResearch/hermes-agent/issues/16173) | Long-standing (since April 2026). |
| Desktop: Tab accepts composer suggestion chips | [#164999](https://github.com/NousResearch/hermes-agent/issues/164999) *(closed)* | Landed/closed today. |
| iOS: skip agent picker when only one agent | [#175474](https://github.com/NousResearch/hermes-agent/issues/175474) *(closed)* | Landed/closed today. |

**Prediction for next point release (v1.1.x):** High-probability inclusions are the *closed-same-day* quick wins (**#175494** voice phrases, **#175474** iOS single-agent skip) plus **repetition_guard configurability (#156989)**. **#174889** (doctor residue check) is a strong candidate given it targets an active 5s recovery loop. Larger items (#89853 broker receipts, cross-machine sync #175489) likely defer to v1.2.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Mobile is a second-class surface.** The two most-commented issues (#171166 voice/STT, #171199 iOS/Desktop mismatch) are both parity failures. Native mobile cannot load plugins, so Desktop/web plugin UX (e.g., suggestion chips) is unreachable.
- **Install/update fragility on older/edge hardware.** AVX/AVX2 SIGILL reports (#174125, #175476) strand users mid-update on otherwise-capable machines.
- **Silent failures erode trust.** #175467 (Matrix key-share "silently fails"), #170509 (billed a *different* model while reporting success—now fixed), and #161043 (steer marker promoted to user request) all describe failures that give no warning.
- **Regressions after upgrade:** #174565 (Android `login_id` breaks where v1.0.8 worked) is a clear forward-compatibility complaint.
- **Distrust of destructive bulk actions:** #174809 (Revert all destroys hidden changes) directly threatens user data.

**Positive signals (satisfaction):**
- One user ran a **fleet** of Hermes machines and requested encrypted cross-machine sync (#175489)—indicating power users are investing heavily in the tool.
- The `ci-reviewed` tag on many merged PRs, plus the detailed, reproduction-rich bug reports (many with `message_uid`, stack traces, exact versions), reflect a **technically literate, engaged community** willing to help.
- The **850+ contributor** base and rapid same-day closure of several feature requests suggests a responsive maintainer team.

**Net:** Satisfaction is high on core capability and velocity; friction concentrates on **multi-surface parity, update resilience, and loud-failure guarantees**.

---

## 8. Backlog Watch

Long-unanswered or high-importance items warranting maintainer attention:

- **[#16173](https://github.com/NousResearch/hermes-agent/issues/16173) — "Auto-use latest provider model."** Open since **2026-04-26** (~8 months), only 1 comment. Relevant now given the xAI retirement migration (#174542) just merged—this request would *prevent* that class of breakage. **Strong candidate for triage.**
- **[#89853](https://github.com/NousResearch/hermes-agent/issues/89853) — Broker-verifiable approval receipt.** Open since **2026-08-19** (~4 months), tagged `needs-decision` + risk labels, 7 comments. Stalled on a decision; enterprise users are waiting.
- **[#124597](https://github.com/NousResearch/hermes-agent/issues/124597) — "Agent-driven maintenance session that broke a working install."** Open since **2026-09-27** (~3 months); a self-reported agent failure with multiple `sweeper:risk-*` tags.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-24

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 20 issues and 46 PRs updated in the last 24 hours, though no new releases shipped. The maintainer team is actively closing bugs (6 issues, 18 PRs merged/closed) while simultaneously reviewing a large queue of contributions (28 open PRs), indicating a healthy review pipeline. Notable themes today include **security hardening** (skill scanner, MCP connectivity), **multi-model/subagent flexibility**, and **Console/Desktop stability fixes**. Several long-standing feature discussions (#4901, #8071) received fresh attention, suggesting the community is pushing for deeper extensibility. Overall project health is **strong**, with rapid bug turnaround and clear maintainer responsiveness.

---

## 2. Releases

**No new releases in the last 24 hours.** The most recent shipping line remains 2.3.1 / 2.3.0.post1. Related PR #9398 (refresh built-in model catalogs) and #9452 (plugin version bumps: `local-llamacpp` → 1.1.1, `qq` → 0.1.5) signal groundwork for a future patch release.

---

## 3. Project Progress

Merged/closed PRs today delivered concrete fixes across core subsystems:

- **[#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224)** — IPv6 host bracketing in agent API base URLs (fixes #9218). Standalone servers bound to `::1` no longer crash HTTPX client construction.
- **[#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210)** — STRATA prompt-only context-overflow 400s now correctly classified, enabling Scroll recovery (fixes #9209).
- **[#9278](https://github.com/agentscope-ai/QwenPaw/pull/9278)** — Backup no longer reports success when workspace staging writes fail (fixes #9184).
- **[#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325)** — Thinking-visibility policy now honored for raw completed replies in non-streaming channel workers.
- **[#9415](https://github.com/agentscope-ai/QwenPaw/pull/9415)** — Goal mode no longer reports a false empty-answer error when completion coincides with a Scroll headline.
- **[#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305)** — Console now loads plugins as they become ready during startup (fixes #7841).

**In-flight high-value PRs:** #9454 (per-subagent model selection), #9453 (skill scanner hardening), #9420 (skill-bound models), #9425 (unified chat UI with run recovery), #9451 (chat history reading-position preservation), #9398 (model catalog refresh).

---

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)** — Plugin-facing theme extension point | 24 | Highest-engagement issue. Plugin authors want a semantic token override layer, not just a single `colorPrimary` knob. Strong indication of a maturing plugin ecosystem. |
| **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — MCP GitHub connection fails (503 inactive) | 6 | Core MCP reliability concern; user reports community forum also unhelpful. |
| **[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)** — Gate and budget automatic memory recall | 5 | Token-cost and prompt-injection surface concerns around `auto_memory_search`. Practical, well-scoped proposal. |
| **[#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)** (CLOSED) — Relay WSS 503 after auth | 5 (👍3) | Remote-access blocker resolved; highest reaction count of the day. |
| **[#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901)** — Per-task model selection for `spawn_subagent` | 4 | Long-running request now matched by PR #9454. |

**Underlying need:** Users are demanding **deeper extensibility** (themes, subagent model routing) and **cost/prompt-safety guardrails** on autonomous features (memory recall, skill scanning).

---

## 5. Bugs & Stability

Ranked by severity:

1. **🔴 [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215)** — *(OPEN)* A single orphan row in `transcript_catalog.db` makes the **entire workspace fail to start** (HTTP 500 on every request). *Fix PR exists:* [#9450](https://github.com/agentscope-ai/QwenPaw/pull/9450) preserves catalog bindings when a transcript DB is missing.
2. **🔴 [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — *(OPEN)* MCP GitHub connections all fail with 503 "inactive" status; no fix PR yet.
3. **🟠 [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)** — *(OPEN)* Background task notifications can target the wrong session, spawn a new chat, and force approval off. *Fix PR:* [#9413](https://github.com/agentscope-ai/QwenPaw/pull/9413).
4. **🟠 [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)** — *(OPEN)* WeChat channel plugin tight-loops at ~25 req/s on `errcode=-14`. *Fix PR:* [#9449](https://github.com/agentscope-ai/QwenPaw/pull/9449).
5. **🟠 [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)** — *(OPEN)* ReMeLight memory-model picker loops `/api/models` every ~100ms.
6. **🟡 [#9447](https://github.com/agentscope-ai/QwenPaw/issues/9447)** — *(OPEN)* Console cron reports `delivery_status=success` but messages never reach the target chat.
7. **🟡 [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316)** — *(OPEN)* Hub 2.3.0 + older runtime breaks `/api/agents/backends`. *Fix PR:* [#9324](https://github.com/agentscope-ai/QwenPaw/pull/9324).
8. **🟡 [#9317](https://github.com/agentscope-ai/QwenPaw/issues/9317)** — *(OPEN)* PawApp loader evaluates plugin before `window.QwenPaw` host API ready. *Fix PR:* [#9351](https://github.com/agentscope-ai/QwenPaw/pull/9351).
9. **🟡 [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435)** — *(OPEN)* **Security:** sensitive tool-config fields (e.g. `api_key`) stored in plaintext.

**Stability assessment:** Good fix-to-bug ratio — 6 of the 9 tracked bugs already have candidate PRs. The workspace-startup bug (#9215) is the highest-impact and is being addressed.

---

## 6. Feature Requests & Roadmap Signals

| Request | Likelihood of next release |
|---|---|
| **Per-subagent model selection** [#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901) → PR [#9454](https://github.com/agentscope-ai/QwenPaw/pull/9454) | **High** — PR open, explicit selection scoped. |
| **Skill scanner hardening** [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) → PR [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | **High** — security, agreed scope. |
| **Skill-bound models** (PR [#9420](https://github.com/agentscope-ai/QwenPaw/pull/9420)) | **Medium** — relates to #1129. |
| **`/history compact` explanation** (PR [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421)) | **Medium** — debuggability of Scroll. |
| **Unified chat UI** (PR [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425), opt-in) | **Medium** — large XXXL PR, likely staged rollout. |
| **Memory-recall gating/budget** [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | **Medium** — no PR yet, but well-argued. |
| **Smooth streaming reveal** [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | **Low–Medium** — polish item. |
| **Plugin theme override layer** [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | **Low** — architectural, 2+ months open. |
| **`qwen4-max` in DashScope catalog** (PR [#9158](https://github.com/agentscope-ai/QwenPaw/pull/9158)) | **High** — model catalog update. |

**Prediction:** Next version likely emphasizes **model routing flexibility** (subagent/skill models, qwen4-max), **security hardening** (skill scanner, secret storage), and **catalog refresh** (#9398). Theme extensibility and memory-recall budgeting are more likely v2.4+.

---

## 7. User Feedback Summary

**Pain points:**
- **Remote access reliability** — Relay WSS 503s (#9362) blocked Mobile Web App users on Desktop 2.3.1, though now closed.
- **MCP friction** — GitHub MCP connections uniformly failing (#9410) frustrates integration users; the community forum was described as unhelpful.
- **Token-cost anxiety** — Users are wary of unconditional memory retrieval injecting ~14K characters per message (#9361).
- **Plugin/startup fragility** — Desktop Console loads before backend ready (#7841), PawApp host-API race (#9317), and Windows plugin startup stalls (#9272) erode trust in the desktop experience.
- **Security concerns** — Plaintext API-key storage (#9435) and skill-scanner bypasses (#9179) show a security-conscious user base.

**Positive signals:**
- Users are contributing **diagnostic-quality bug reports** with reproduction steps, versions, and commit hashes — a mature community.
- Feature requests are well-scoped and often accompanied by PRs (#4901 → #9454; #9179 → #9453), indicating active contributors, not just consumers.

**Satisfaction:** Mixed-to-positive. Rapid maintainer response and clear roadmap signals offset frustration from recurring startup/connectivity bugs.

---

## 8. Backlog Watch

Issues/PRs needing maintainer attention:

| Item | Age | Concern |
|---|---|---|
| **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)** — Plugin theme extension point | ~2.5 months (created 2026-10-01) | 24 comments, still OPEN, no PR. Highest-engagement unresolved issue; plugin ecosystem is stalling on theme depth. |
| **[#4901](https://github.com/agentscope-ai/QwenPaw/issues/4901)** — `spawn_subagent` per-task model | ~7 months (created 2026-06-02) | Finally matched by PR #9454 today — long overdue, monitor merge. |
| **[#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398)** — Model catalog refresh | 3 days | "Under Review", XXXL size, 31 provider shards — needs careful review before next release. |
| **[#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)** — Unified chat UI | 2 days | XXXL opt-in feature; risk of scope creep. Watch for design sign-off. |
| **[#9272](https://github.com/agentscope-ai/QwenPaw/pull/9272)** — Desktop Windows startup stalls | 9 days | XL PR, no recent comments — could be silent blocker for Windows users. |

**Recommendation:** Prioritize a decision on #8071 (theme extension architecture) to unblock the plugin community, and ensure #9398/#9425 receive senior review before the next release cut.

---
*Digest generated from QwenPaw GitHub activity for 2026-12-24. All links point to github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-24

## 1. Today's Overview

ZeroClaw shows **high-velocity maintenance activity** heading into the holiday period: 28 issues and 50 PRs were touched in the last 24h, with 4 issues closed and 12 PRs merged/closed. The dominant workstream is a coordinated set of live-settings/daemon-routing PRs from JordanTheJet (roughly a dozen interlinked PRs sharing base branches, refs #13258 and #13258-live-delivery), indicating a major push to make runtime configuration changes take effect without daemon restarts. On the risk side, the project carries **two failing advisory scans** (RUSTSEC-2026-0691 through -0704) still unresolved, and several S0/S1-severity data-loss and startup bugs remain open. **No new release** was cut today, and the release-size gate question for v0.9.1/v0.9.2 (issue #11580) remains a pending decision.

---

## 2. Releases

No new releases today. ZeroClaw v0.9.1 remains the latest published artifact, and PR #13337 references a **v0.9.2 candidate**. The release pipeline is currently constrained by issue #11580 (`release:v0.9.1`), where the x86_64 Linux binary ships ~0.7 MB (≈1%) under the 64 MiB hard cap, requiring a headroom-policy decision before the next gate can pass.

---

## 3. Project Progress

**Closed issues today (4):**
- **#9786 [CLOSED]** — Malformed `SOP.toml` silently dropped by loader; `sop list` omitted it and `sop validate` falsely reported success. A significant diagnostics/digestibility fix for the SOP subsystem. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)
- **#10757 [CLOSED]** — Agent-browser availability probe timeouts now distinguished from missing-CLI errors (follow-up to #9946/#10210). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10757)
- **#10821 [CLOSED]** — `zeroclaw service logs` no longer presents stale stderr as current; daemon log-file naming clarified. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10821)
- **#9915 [CLOSED]** — Incompatible coding CLI sandbox selection now surfaced *before* invocation (security/sandbox correctness follow-up to #9607). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9915)

**Merged/closed PRs (12 total, representative):**
- **#13598 [CLOSED]** — `fix(daemon)`: names the log file in captured stderr at startup, closing the loop on #10821 by making stale stderr entries self-identifying. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13598)

**In-flight feature advance (open PRs with active review):**
The live-delivery initiative (#13258 family) is the largest coherent workstream: PRs #13337 (history/pacing/cost limits), #13347 (prompt/tool/recall limits between turns), #13351 (profile/plugin/service edits), #13352 (cron/heartbeat retiming), #13353 (log retention), #13354 (channel listeners), #13385 (knowledge tool rebuild), #13386 (gateway port hand-off), #13404 (SQLite store pause/resume), #13406/#13432 (CLI resource edits to running daemon), #13348 (memory node limits), #13356 (bounded numeric file edits). Collectively these implement "config set succeeds AND daemon honors it without reload" — the project's most impactful architectural change in this window.

---

## 4. Community Hot Topics

| Rank | Item | Comments | Why it matters |
|---|---|---|---|
| 1 | [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) — Tracker: Split `zeroclaw-runtime` into smaller crates | 8 | Highest-traffic item; architectural epic coordinating module ownership and PR sequencing. Signals maintainer bandwidth going into crate decomposition. |
| 2 | [#7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) — Pre-turn tool elicitation hints for NL routing | 7 | Long-running (created June 2026) enhancement finally `in-progress`. Reflects a recurring theme: agents don't reliably call `send_via` unless nudged. |
| 3 | [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — Release binary 0.7 MB under 64 MiB cap | 6 | Release-gate blocking; the debate is policy (raise cap vs. trim features) rather than a bug. |
| 4 | [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) — SOP.toml silent drop (now CLOSED) | 6 | Silent-failure class of bug; strong precedent for the project's diagnostic-quality push. |
| 5 | [#8858](https://github.com/zeroclaw-labs/zeroclaw/issues/8858) — Tracker: Audit drift surfaces | 4 | Cleanup/audit tracker; `status:parking-lot` but persistent comments suggest latent demand for doc/code consistency tooling. |

**Underlying needs analysis:** The most-commented issues cluster into two needs — (a) *architecture/ownership clarity* for a growing Rust workspace (#12697, #8858), and (b) *deterministic agent behavior* — routing intent (#7431, #13577), model escalation (#7951), and provider-turn recovery (#10634). Users are essentially asking ZeroClaw to make orchestration decisions predictable and inspectable rather than emergent from the main LLM call.

---

## 5. Bugs & Stability

Ranked by severity and data-loss potential:

- **S0 — Data loss: session transcript rewrites drop concurrently appended rows** — [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) (channel trim, WebSocket, RPC Chat). Read-modify-write without locking; a row from another writer (`sessions_send`, RPC `session/append`) is lost. **No fix PR yet.** Related older bug [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) (startup transcript cap overwriting appended message) remains open — same class, suggesting a systemic transcript-write locking gap.
- **S1 — Workflow blocked: AppImage fails on Wayland** — [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591). WebKitGTK EGL display creation aborts (`EGL_BAD_PARAMETER`); Linux x86_64 v0.9.1 AppImage unusable on Wayland sessions. No fix PR yet. Desktop/Tauri packaging gap.
- **S2 — Memory incorrectness (two independent reports):** [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) — recall misses a saved fact, saves the wrong answer, and retains both versions after correction; [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) — `memory_recall` ignores per-query `search_mode` overrides on SQLite (with `search_mode = "embedding"`, a `bm25` override still hits the embedding service).
- **S2 — Prefix-cache invalidation:** [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) — `[turn-context]` preamble sent but not persisted, so prefix-cache replay diverges at the first user message, forcing full re-prefill every channel message. Cost/latency regression.
- **Provider transport bug:** [#10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617) — `thinking.display = "updates"` returns HTTP 400 on Claude Fable 5.1; wire enum narrowed to `summarized`/`omitted` in live probing. `risk:high`.
- **Security CI red:** [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) and [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) — advisory scans failing on RUSTSEC-2026-0691…0704 (growing set; 3 advisories on 12-19, 9 by 12-22). **No remediation PR visible.** This is the single largest unresolved stability/security signal.
- **Security-adjacent UX:** [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) — approval prompts on Slack/Discord/Lark render model-written arguments as markup; requires attacker-controlled content in context to exploit, but flagged S0 by reporter.

**Fix PRs present:** #13598 (merged) closes the service-log subset; #13625 and #13624 (both vadelma-agent, opened today) address provider reliability and Gemini schema validation respectively.

---

## 6. Feature Requests & Roadmap Signals

**New today (strong next-version candidates):**
- [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) — Vector/hybrid recall for PostgreSQL memory backend (currently creates an unused `embedding` column; recall is FTS-only). Complements #13612's SQLite issues → **memory backend parity is a clear theme.**
- [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) + [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) — Validate `transcription.default_provider` against configured providers, and honor the deployment-wide fallback in `VoiceWakeChannel::new`. Follow-ups to #12198; small, well-scoped, likely to ship quickly.

**Active/likely signals:**
- **Pre-turn decision model layer** — [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) (new, opened 12-22) and its older sibling [#7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) both propose a lightweight classifier before the main model to emit structured routing decisions. Together with [#7951](https://github.com/zeroclaw-labs/zeroclaw/issues/7951) (effort-based local/cloud routing), this is the **most-requested architectural direction**: explicit, configurable orchestration in front of the conversational model.
- [#10634](https://github.com/zeroclaw-labs/zeroclaw/issues/10634) — Network-interrupted provider turn recovery without replaying tool side effects (bounded retries, safe Continue/Retry). Ties to today's PR #13584 (safe recovery guidance after interrupted model output) — **likely landing in v0.9.2.**
- [#11891](https://github.com/zeroclaw-labs/zeroclaw/issues/11891) — RFC: inbound A2A streaming and task lifecycle (currently synchronous-only). Long-range, spec-compliance-driven.
- ZeroCode UX bundle: [#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285) (rename sessions), [#9020](https://github.com/zeroclaw-labs/zeroclaw/issues/9020) (rewind / fork-from-message), and [#13477](https://github.com/zeroclaw-labs/zeroclaw/pull/13477) (per-session provider selection) — session lifecycle control is coalescing.

**Prediction:** The #13258 live-delivery daemon-routing set plus safe-interruption recovery (#13584/#10634) and transcription-fallback validation (#13603/#13604) are the most likely v0.9.2 contents. The pre-turn decision layer and Postgres hybrid recall are the leading v0.10 candidates.

---

## 7. User Feedback Summary

- **Pain point — memory trustworthiness:** Two independent reports in 48h (#12607, #13612) describe memory producing *wrong* answers or ignoring explicit query options. For a personal-AI assistant, memory correctness is trust-critical; both reports are detailed and reproducible, indicating engaged users.
- **Pain point — silent failures:** #9786 (closed today) captured a sentiment echoed across the SOP/diagnostics surface: operations "succeed" while doing nothing. The project's responsive closure is a positive signal, but the *class* of bug (no diagnostic on malformed input) recurs in the backlog.
- **Pain point — cost/latency of channel sessions:** #13549 shows users noticing whole-conversation re-prefill per message; this is the kind of feedback that converts into infrastructure work.
- **Satisfaction indicators:** PR authors include external contributors (vadelma-agent, shaojunying, winsphinx, arturict) shipping focused fixes — PR #13608 adds an **Exa web-search provider** (Closes an issue, encrypted secret + env override), a concrete community contribution indicating an extendable provider ecosystem. Issue reporter jamesdwilson ("thanks for your work on ZeroClaw!") reflects generally constructive, non-hostile engagement.
- **Dissatisfaction clusters:** desktop packaging (Wayland/AppImage), security advisory backlog, and concurrent-write data loss — all infrastructure concerns rather than core-agent-logic complaints.

---

## 8. Backlog Watch

Items needing maintainer attention (age, risk, or stalling):

| Item | Age | Status | Risk |
|---|---|---|---|
| [#10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617) — Claude Fable 5.1 `thinking.display` 400 error | ~3.5 months (Sep 4) | OPEN, `priority:p1`, no fix PR | `risk:high` — provider-transport correctness; blocks a documented config value |
| [#10634](https://github.com/zeroclaw-labs/zeroclaw/issues/10634) — Provider-turn recovery without side-effect replay | ~3.5 months (Sep 5) | OPEN, `accepted` | `risk:high` — partial mitigation in PR #13584; full Continue/Retry path still unscheduled |
| [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — Release binary size gate (v0.9.1) | ~2.5 months (Oct 6) | OPEN, `needs-maintainer-review` | `priority:p1` — **actively gates release**; needs a recorded headroom-policy decision |
| [#9687](https://github.com/zeroclaw-labs/zeroclaw/issues/9687) — SOP engine: operator-initiated pause | ~4.5 months (Aug 2) | OPEN, `accepted`, deferred from #9682 | `risk:high` — no PR activity; durable-park semantics are nontrivial |
| [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) / [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) — Advisory scans failing | 5+ days | OPEN, `security`, `risk:high` | RUSTSEC set growing (0691 → 0704); **no visible remediation PR** — highest-priority security item |
| [#9020](https://github.com/zeroclaw-labs/zeroclaw/issues/9020) — ZeroCode session rewind / fork-from-message | ~5.5 months (Jul 12) | OPEN, `accepted`, `parking-lot` | `risk:high` — repeatedly cited alongside #10285; session-recovery UX gap |
| [#8858](https://github.com/zeroclaw-labs/zeroclaw/issues/8858) — Drift-surface audit tracker | ~5.5 months (Jul 8) | OPEN, `parking-lot` | `risk:low` — not urgent, but stalls documentation/code-consistency work |

**Overall health assessment:** ZeroClaw is in a **healthy, high-engagement maintenance phase** with a clear architectural direction (live settings, provider reliability, orchestration layers) and strong contributor diversity. The two watch-items most likely to cause downstream pain are (1) the **unaddressed RUSTSEC advisory backlog** on a security-labeled CI failure, and (2) the **concurrent transcript-write data-loss class** (#13620/#12279), which lacks any fix PR and affects multiple channels. The 12 merged/closed PRs and 4 closed issues indicate maintainers are clearing the deck before v0.9.2, but the release-size gate (#11580) remains the single explicit blocker to shipping.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*