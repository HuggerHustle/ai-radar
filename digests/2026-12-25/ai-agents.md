# OpenClaw Ecosystem Digest 2026-12-25

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-25 01:13 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-25

## 1. Today's Overview

OpenClaw shows **very high sustained activity** heading into the holidays: 500 issues and 500 PRs updated in the last 24 hours, with 90 issues closed and 180 PRs merged/closed. The project shipped **two releases** in the current window (v2026.12.21-beta.3 and v2026.12.20, the latter with 171 commits from 67 contributors), indicating a rapid release cadence. However, the issue tracker reveals **growing stability debt**: multiple P0/P1 regressions tied to the 2026.9.x–2026.12.x cycle (plugin capture stalls, memory sawtooth, transcript cache busting) remain open with dozens of comments and no merged fixes. Maintainer review bandwidth appears to be the bottleneck — a large share of high-impact issues carry `clawsweeper:needs-maintainer-review` and `stale` labels. Overall health is **strong on throughput, strained on regression resolution**.

## 2. Releases

### v2026.12.20 (stable)
- 171 commits · 156 PRs · 67 contributors.
- Full release notes: https://docs.claw.ai/releases/2026.12.20
- No breaking changes or migration notes were surfaced in the provided excerpt.

### v2026.12.21-beta.3
- **Shell approvals** now stay bound to the program *and* script that actually run, and coverage was extended to standalone assignments and arithmetic loops (#230695, #230699, #230900 — thanks @joshavant, @eleqtrizit).
- **Read-only requests now stay read-only across Gateway restarts.**
- This is a security-hardening beta; no migration steps indicated, but operators relying on shell approval scoping should review the expanded coverage.

*Note: no `BREAKING CHANGE` markers appeared in the supplied release text; treat beta.3 as opt-in.*

## 3. Project Progress

PR flow is heavy on **bug-fix and hardening PRs** rather than net-new features:

- **Security/approval scoping**: PR #232405 (cron honors the scheduling conversation's read-only setting), PR #232394 (Gemini Live reachable through secret egress proxy).
- **Reliability / message delivery**: PR #232337 (replies survive internet outages and self-resume), PR #218181 (keep speech + attachments in final-text-preferring announcements), PR #232389 (delayed Slack replies stay in their original thread).
- **Performance / storage**: PR #232379 (reduce DB writes for lease renewals/meeting transcripts), PR #232408 (auto-purge saved command output after 7 days), PR #232281 (stop long Claude chats resending the full conversation when memory changes).
- **Testing/refactor**: PR #227654 (installed workspace upgrade benchmarks), PR #232338 (Gemini CLI test simplification).
- **CLI ergonomics**: PR #232403 (`--json` support for `mcp unset`), PR #232400 (MCP doctor resolves symlinked paths).

A visible cluster of small `--json`/CLI consistency PRs (#232317, #232333, #232403) suggests the team is systematically polishing scriptability.

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) — Gateway blocks for minutes capturing large external plugins (2026.9.6 regression), **P0** | 94 | Highest-traffic issue; event-loop blocking at startup |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) — Short-term recall evicts entries nightly; dreaming deep phase never promotes | 37 | Memory architecture flaw, data-loss flavor |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update keeps Gateway stopped ~19 min during activation, growing per release | 29 | Update-path downtime regression |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) — Plugin loads during agent runs recopy every package on the main thread (2.5–11.7 s stalls), **P1** | 20 | Same root theme as #160959: plugin capture on main thread |
| [#143387](https://github.com/openclaw/openclaw/issues/143387) — Android notification QoL: session-aware alerts, source labels | 20 | Mobile UX proposal (author has withdrawn implementation) |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) — `session.maintenance` enforce mode doesn't bound the store | 19 | Unbounded disk growth |

**Underlying need**: the community's dominant concern is **predictable performance of the Gateway under real plugin/session loads**. Issues #160959 and #211588 point at the same architectural hotspot — prepared-model/plugin capture done synchronously on the main thread — which is now the single most credible threat to OpenClaw's stability reputation.

## 5. Bugs & Stability

Ranked by severity:

**P0 / Critical**
- [#160959](https://github.com/openclaw/openclaw/issues/160959) — Gateway event loop blocked for *minutes* by large external plugin capture (2026.9.6 regression). No fix PR linked. **Longest-running high-severity issue.**

**P1 / High**
- [#211588](https://github.com/openclaw/openclaw/issues/211588) — Plugin registry loads during agent runs cause 2.5–11.7 s main-thread stalls (2026.12.1). No fix PR.
- [#159799](https://github.com/openclaw/openclaw/issues/159799) — Byte-capped history hydration slides transcript window per turn, busting prefix caches and silently dropping context. No fix PR.
- [#167280](https://github.com/openclaw/openclaw/issues/167280) — Stop on a Codex turn stalls the next turn ~6 minutes ("codex app-server startup aborted"). No fix PR.

**P2 / Notable regressions & resource issues**
- [#181662](https://github.com/openclaw/openclaw/issues/181662) — ~19 min Gateway downtime during `npm update` activation, worsening each release.
- [#159596](https://github.com/openclaw/openclaw/issues/159596) — Gateway memory sawtooth; ~200 critical memory-pressure events/day.
- [#185452](https://github.com/openclaw/openclaw/issues/185452) — `session-sqlite` worker open blocks 5+ s.
- [#231110](https://github.com/openclaw/openclaw/issues/231110) — Android Tailscale gateway stays disconnected for hours after brief restart (filed 2026-12-23, still unfixed).
- [#223154](https://github.com/openclaw/openclaw/issues/223154) — Mattermost automation delivered to archived channel session (**CLOSED**, fix-shape clear — good news).
- [#177210](https://github.com/openclaw/openclaw/issues/177210) — Webchat phantom duplicate answer from stale runtime context (**CLOSED**).

**Fix-PR status**: Most high-severity items have **no linked fix PR**; several do have `clawsweeper:linked-pr-open` (#182143, #190485, #191786, #210960), indicating partial progress. Maintainer review — not authoring — is the chokepoint.

## 6. Feature Requests & Roadmap Signals

- **Operator configurability**: [#167341](https://github.com/openclaw/openclaw/issues/167341) (override user-facing copy for classified model-request failures), [#140213](https://github.com/openclaw/openclaw/issues/140213) (multiple policy aliases → one model). Both need product decisions — plausible for a 2027.1 minor.
- **Session lifecycle clarity**: [#103067](https://github.com/openclaw/openclaw/issues/103067) (centralize chat-session naming; define subagent lifetime) — **now CLOSED**, a strong signal it may land soon.
- **A2A request/reply**: [#216628](https://github.com/openclaw/openclaw/issues/216628) — native message tool returns only a task id; peer replies never reach sender. This is a foundational gap for multi-agent deployments.
- **Reliability handoffs**: [#179685](https://github.com/openclaw/openclaw/issues/179685) (IMAP durable processing — **CLOSED**), [#165208](https://github.com/openclaw/openclaw/issues/165208) (durable async embedding batch recovery).
- **Control UI workflow**: [#158800](https://github.com/openclaw/openclaw/issues/158800) (browse/fork prior channel-chat segments), [#183966](https://github.com/openclaw/openclaw/issues/183966) (restore "Add to Workboard").

**Prediction**: Given the active PRs, expect the next minor release to emphasize *outage resilience and resumability* (cf. #232337, #218181) plus *storage hygiene* (#232408, #232379). Operator-facing model/policy overrides are more likely 2027.1.

## 7. User Feedback Summary

**Pain points (verbatim themes):**
- *"Gateway blocks for minutes"* / *"2.5–11.7 s stalls"* — users on plugin-heavy or dependency-heavy installs are effectively locked out at startup and during agent runs.
- *"keeps Gateway stopped ~19 min during activating"* — updates are the most disruptive recurring event, and it's worsening per release.
- *"prefix caches busted every turn"* — self-hosted vLLM users (Qwen3.x-27B) report silent context loss *and* inflated token/compute cost.
- *"my Claude usage was much higher than the work explained"* (#232281) — memory changes invalidating prompt caches translate directly into real money for Claude CLI users.
- *"I can't reach a video I already paid for"* (#232411) — Vydra 16 MB cap drops completed renders.

**Satisfaction signals**: Users repeatedly praise upstream improvements (approval classification, IMAP trigger) and file constructive, well-evidenced reports — the community is engaged and technically sophisticated. Dissatisfaction concentrates on **perceived ignored high-severity regressions** (`stale` label on diamond-lobster issues) and on **CLI/JSON consistency**.

**Use cases observed**: WhatsApp/Baileys automation, Telegram DMs, Mattermost/Slack channel routing, macOS/Android nodes via Tailscale, self-hosted vLLM/Codex harnesses, Kubernetes StatefulSet gateways.

## 8. Backlog Watch

Issues with diamond-lobster ratings, high impact, and no fix PR — needing maintainer attention:

1. [#160959](https://github.com/openclaw/openclaw/issues/160959) — P0, 94 comments, open since 2026-09-29. **The single most important open issue.**
2. [#211588](https://github.com/openclaw/openclaw/issues/211588) — P1 main-thread stalls, open since 2026-12-03.
3. [#159799](https://github.com/openclaw/openclaw/issues/159799) — P1 transcript window slide / cache busting, open since 2026-09-27.
4. [#112638](https://github.com/openclaw/openclaw/issues/112638) — session store unbounded in enforce mode, open since **2026-07-22** (5 months).
5. [#150635](https://github.com/openclaw/openclaw/issues/150635) — Dreaming deep-phase promotion never fires, open since 2026-09-17, needs product decision.
6. [#182143](https://github.com/openclaw/openclaw/issues/182143) — sqlite-vec KNN ~1 s/query on 650-vector index (linked PR open) — small index, large latency; likely a one-line fix.
7. [#161158](https://github.com/openclaw/openclaw/issues/161158) — `gateway restart` exits 0 on failure; 60 s readiness budget hardcoded — trivial-seeming but trust-eroding.
8. [PR #110561](https://github.com/openclaw/openclaw/pull/110561) — **P0** SQLite BLOB→STRICT migration fix, open since 2026-07-18, `waiting on author`. A rare P0 *fix* stuck in review.

**Maintainer focus recommendation**: cluster #160959 + #211588 + #159799 under one "main-thread/gateway responsiveness" workstream, and unblock #110561 and #161158 — these are low-cost, high-trust wins that would meaningfully change community sentiment.

---

*Data source: github.com/openclaw/openclaw — 500 issues and 500 PRs updated 2026-12-24/25; 2 releases in window. Comment counts reflect the top-50/top-30 samples provided.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant & Agent Open-Source Ecosystem
**Data window:** 2026-12-24/25 · **Projects compared:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape entering 2027 is **high-velocity but stability-constrained**: the flagship projects (OpenClaw, Hermes, QwenPaw, ZeroClaw) all report "high" to "very high" daily activity, yet every one of them carries a cluster of *long-open, high-severity regressions* that outpaces maintainer review bandwidth. The dominant architectural battleground has shifted from *capability* (does the agent have tools, memory, channels, MCP?) to *operational trust* — main-thread/gateway responsiveness, auth/identity reliability, sandbox correctness, and data-loss-free concurrency. A second-order theme is **modularization and plugin/extension maturity**: every active project is pushing non-core features into plugins, and every one is paying the ecosystem debt of that decision (dependency isolation, theme/API parity, plugin lifecycle fragility). Release cadence remains aggressive (OpenClaw shipped 2 releases in-window; Hermes 3), but chokepoints are consistently *review and merge throughput*, not authoring — a structural signal that these projects have outgrown their maintainer models.

---

## 2. Activity Comparison

| Project | Issues (24h touched) | PRs (24h touched) | Releases (in window) | Activity Level | Health Score |
|---|---|---|---|---|---|
| **OpenClaw** | 500 (90 closed) | 500 (180 merged/closed) | 2 (v2026.12.21-beta.3, v2026.12.20) | Very High | **Strong throughput / strained regressions** (5/10 stability, 9/10 velocity) |
| **Hermes Agent** | 50 (0 closed) | 50 (2 merged/closed) | 3 (v1.1.1 + 2 canaries) | Very High | **Strong shipping / strained triage** (6/10, 0-close day) |
| **IronClaw** | 0 | 0 | 0 | **Dormant** | N/A (no signal) |
| **QwenPaw** | 30 (15 closed) | 50 (18 merged/closed) | 0 | High | **Strong but strained** (balanced closure, plugin-lifecycle friction) |
| **ZeroClaw** | 18 (4 closed) | 50 (8 merged/closed) | 0 (targeting v0.9.2) | High | **Stable, review-constrained** (multiple `needs-author-action`).

*Health score is a qualitative composite of throughput, closure ratio, regression backlog, and reviewer responsiveness — not a project-published metric.*

**Reading the table:** OpenClaw operates at ~10× the raw volume of Hermes/ZeroClaw and ~17× QwenPaw's issue touch rate. Hermes's 0-close / 50-open ratio is the single most imbalanced closure statistic in the set. ZeroClaw's high merge-window count (50 PRs touched) against only 8 merged reflects a *review-gated* rather than *authoring-gated* pipeline.

---

## 3. OpenClaw's Position

**Advantages vs. peers**
- **Scale of ecosystem**: 500 issues + 500 PRs/day and a 67-contributor release (171 commits) is an order of magnitude beyond every peer. This is the only project in the set with a *network-effect* contributor base.
- **Breadth of channel coverage**: WhatsApp/Baileys, Telegram, Mattermost, Slack, Webchat, Android/macOS nodes, Kubernetes StatefulSet gateways — no peer matches this surface area.
- **Release discipline**: two releases in a 24h window, one a security-hardening beta (shell-approval scoping, read-only persistence across Gateway restarts).

**Technical approach differences**
- OpenClaw is the most **Gateway-centric** architecture — a long-lived coordination process that mediates plugins, sessions, and channels. Peers lean more heavily on per-request or per-agent pathways.
- Its signature risk is *consequently* architectural: the prepared-model/plugin **capture-on-main-thread** pattern (#160959, #211588) is a direct consequence of centralizing coordination, and it is now the project's most credible stability threat.
- Contrast with ZeroClaw, which has explicitly chosen **crate-splitting** (#12697) to avoid monolithic runtime coupling, and Hermes, which runs a **single-flight auth/rotation** model.

**Community size comparison**
- OpenClaw (500+ daily touch) ≫ Hermes (50) ≈ ZeroClaw (50 PRs) > QwenPaw (30/50) ≫ IronClaw (0).
- OpenClaw's community is also the most **technically adversarial** — evidenced by self-hosted vLLM, Codex harness, and Kubernetes users filing high-quality, money-quantified bugs (e.g., cache-busting → inflated Claude spend, #232281).

**Risk**: OpenClaw's advantage is also its exposure. Its stability debt is *proportionally larger* because its install base stresses the architecture harder — plugin-heavy installs are precisely the workloads that trip #160959/#211588.

---

## 4. Shared Technical Focus Areas

Cross-cutting requirements emerging in **three or more** projects:

| Theme | Projects | Specific Need |
|---|---|---|
| **Main-thread / process responsiveness under load** | OpenClaw (#160959 P0, #211588 P1, #185452), Hermes (#157984 17.5 GB RSS, #157248 37–88 s housekeeping), ZeroClaw (#13620 concurrency data-loss) | Blocking work must move off the hot path; startup and long-running stability is the #1 credibility issue. |
| **Sandbox / isolation correctness** | ZeroClaw (#12302 S0 delegation bypass, #9872 wrong workspace, PR #10391 stalled), QwenPaw (#9478 process/memory caps never applied, PR #9453 disguised-text), Hermes (#172507 `rm -rf` approval bypass) | Isolation features are *advertised but not enforced*; security boundaries are porous in edge cases. |
| **Credential / secret hygiene** | Hermes (#176097–176099 coordinated cluster, #159459, #159392), QwenPaw (#9435 plaintext API keys, #9406 redact_url leaks), OpenClaw (shell approval scoping, secret egress proxy) | Secrets leak into child env, logs, and redirects; providers are being onboarded faster than they are secured. |
| **Auth / identity reliability** | Hermes (#176079 iOS WS churn, #176023 OAuth refresh storm), OpenClaw (read-only across restarts, session lifecycle #103067), QwenPaw (MCP `status=inactive`) | Token refresh and transport re-establishment are not single-flight or durable — the loudest end-user pain cluster. |
| **Data-loss-free concurrency** | ZeroClaw (#13620, #12279 transcript row loss), OpenClaw (#159799 silent context drop), QwenPaw (#8814 WeChat silent channel death) | Multi-writer / channel / cron scenarios silently drop data — users demand *loud* failures. |
| **Plugin/extension lifecycle maturity** | OpenClaw (plugin capture stalls), QwenPaw (#8071 theme tokens, #9283 venv wipe, PR #9474), ZeroClaw (per-skill permissions #5775), Hermes (plugin host 502 #174894) | Third-party authors need API/token parity, dependency persistence, and permission scoping — plugin ecosystems are being treated as second-class. |
| **Scriptability / CLI consistency** | OpenClaw (systematic `--json` PRs #232317/#232403), QwenPaw (MCP config friction), Hermes (slash-command output) | Operators want machine-readable surfaces and consistent CLI contracts. |

**Cross-project insight:** These are not independent bugs — they are the same *architectural pressure* appearing in five different codebases: features were shipped faster than the operational substrate (isolation, concurrency, secrets, review) could support.

---

## 5. Differentiation Analysis

| Dimension | **OpenClaw** | **Hermes Agent** | **QwenPaw** | **ZeroClaw** |
|---|---|---|---|---|
| **Feature focus** | Maximal channel + node breadth; Gateway-coordinated sessions | Mobile/desktop + provider matrix; auth & delegation | Console/UI polish + MCP + multi-agent orchestration | Sandbox/skills security + runtime modularization |
| **Target users** | Power users, plugin-heavy self-hosters, Kubernetes operators | Cross-platform end users + desktop/mobile; provider-agnostic | Multi-agent production deployments (WeChat/Feishu, cron, ReMe) | Security-conscious self-hosters; Rust-native minimalists |
| **Architecture** | Long-lived Gateway process; plugin capture on main thread | Single-flight auth; per-agent + gateway split; provider adapters | Console + agent runtime; plugin host; memory-model pickers | Crate-split Rust runtime; sandbox-first (Seatbelt/bubblewrap) |
| **Language/stack** | Mixed (Plugin registry + SQLite/`session-sqlite` workers) | Python (gateway) + TUI/desktop + mobile | Python/TS console + plugin host | **Rust** (single binary, 64 MiB cap governance) |
| **Distinctive bet** | Breadth + network-effect ecosystem | Desktop/mobile parity + provider coverage | Multi-agent field feedback (#9401 21-issue report) | Security-boundary correctness as the product |
| **Signature vulnerability** | Main-thread stalls at scale | Auth refresh + memory leak | Plugin lifecycle fragility | Security PRs aging out (`needs-author-action`) |

**Notable contrasts:**
- **OpenClaw vs ZeroClaw**: both face scale/orchestration, but OpenClaw optimizes for *integration breadth* while ZeroClaw optimizes for *containment correctness*. ZeroClaw's decision to *drop native Matrix from standard builds* (PR #13664, ~12 MB saved) to preserve its release-gate cap is a philosophy statement: minimalism as security.
- **Hermes vs QwenPaw**: both are console/desktop-heavy, but Hermes fights *auth/transport* while QwenPaw fights *UI rendering and plugin lifecycle*. Hermes's 0-close day suggests triage debt; QwenPaw's even 15/15 closure suggests more active deduplication — QwenPaw closed a 9-month-old SCNet bug (#2312) the same day Hermes left 50 issues untouched.
- **IronClaw** is the only **dormant** entry — zero activity — making it non-comparable on all axes and a candidate for archival/abandonment assessment.

---

## 6. Community Momentum & Maturity

**Activity tiers (24h touch volume):**

| Tier | Projects | Characteristics |
|---|---|---|
| **Tier 1 — Hyperscale** | OpenClaw | 500+ items/day; 67-contributor releases; network-effect ecosystem; review is the bottleneck, not authoring. |
| **Tier 2 — Active ship** | Hermes, ZeroClaw | ~50 PRs/day; rapid releases; strong authoring, constrained review; heavy security-sensitive PR backlog. |
| **Tier 3 — Balanced maintenance** | QwenPaw | ~30 issues / 50 PRs; balanced closure; clearing backlog (old bugs closing daily) while new arrive. |
| **Tier 4 — Dormant** | IronClaw | Zero activity. |

**Rapidly iterating:** OpenClaw (release cadence + security betas), Hermes (3 releases incl. canaries), ZeroClaw (coordinated tool-arg validation cluster — 6 fix PRs in one day).
**Stabilizing / consolidating:** QwenPaw (backlog-clearing, catalog refresh #9398), ZeroClaw (explicit "consolidation and hardening phase"), OpenClaw (fix-heavy PR mix, storage hygiene).
**Stalling:** Hermes triage (0 closes), ZeroClaw review (`needs-author-action` on critical fixes since August), OpenClaw regressions (`stale` tags on P0/P1).

**Maturity verdict:**
- **Most mature community processes**: OpenClaw (labeled, sized, contributor-attributed releases) — but with the largest unaddressed-regression debt.
- **Most mature security posture**: ZeroClaw (S0/S1 severity taxonomy, security-reviewed PRs) — undermined by *review latency*.
- **Least mature triage throughput**: Hermes (0-close day, 50 active).
- **Most balanced health**: QwenPaw (even closures, active dedup, but plugin-lifecycle drag).

---

## 7. Trend Signals (for AI Agent Developers)

Extracted cross-project signals with direct implications for builders:

1. **"Silent failure" is the new critical bug class.** Users across ZeroClaw (dropped transcript rows, discarded SOP bullets, ignored DMs #13632), QwenPaw (#8814 silent WeChat death), and OpenClaw (#159799 silent context drop) tolerate *errors* but not *silence*. **Actionable:** design explicit rejection and deferred-failure semantics — do not drop malformed/blocked work without a surfaced event.

2. **Review bandwidth, not authoring, is the ecosystem's binding constraint.** ZeroClaw's S0 security fix (#10391) has aged since August; Hermes merged 2 of 50 PRs; OpenClaw's P0 #160959 has 94 comments and no fix PR. **Actionable:** adopt review SLAs and a dedicated security-review rotation; treat merge latency as a first-class health metric.

3. **Isolation features ship faster than they are enforced.** "Sandbox" and "approval guard" are increasingly *marketing surfaces* with porous edges (`rm -rf` bypass, delegation dropping sandbox config, uncapped process/memory). **Actionable:** test security boundaries with adversarial inputs as part of CI, not as post-release findings.

4. **Auth/transport reliability is the top end-user pain, and it is a concurrency problem.** Refresh-rotation storms, WS reconnect churn, and token redirects all share a root cause: non-single-flight, non-durable session/transport state. **Actionable:** treat auth refresh as a distributed-systems problem (idempotent, single-flight, resumable).

5. **Plugin ecosystems are the differentiator *and* the fragility.** Every active project is pushing non-core → plugins (QwenPaw #8808 "leaner core"; OpenClaw registry; ZeroClaw skills). Every one is now fighting dependency persistence, token/theme parity, and permission scoping. **Actionable:** define a plugin contract (state persistence, permissions, theme tokens, upgrade survival) *before* mass migration.

6. **Cost observability is becoming a user-facing feature.** OpenClaw users quantify cache-busting in real Claude spend (#232281); token/cache efficiency is now a *retention* lever. **Actionable:** expose prompt-cache hit-rate and per-turn cost in operator dashboards.

7. **Modularization is the emerging architectural response to scale.** ZeroClaw's crate split and OpenClaw's storage-sqlite workers are early moves to break monolithic runtime coupling and regain compile-time/operational clarity. **Actionable:** for projects approaching hyperscale, invest in structural decomposition *before* the main-thread bottleneck forces it.

8. **Non-English / CJK quality is an underinvested frontier.** Hermes's Japanese `session_search` failure (#157307) and QwenPaw's China-centric provider/channel mix signal that multilingual and regional infrastructure is underserved. **Actionable:** include CJK/multilingual test cases; treat localization quality as a roadmap line item.

---

*Report compiled from 2026-12-25 community digests. Health scores are analyst composites; activity counts reflect the top-N samples reported per project and are directionally, not absolutely, comparable.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-25 · **Repository:** [github.com/nousresearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** heading into the holiday period: 50 issues and 50 PRs were touched in the last 24 hours, alongside **3 new releases** (v1.1.1 stable + two canaries). Notably, **zero issues were closed today** against 50 active ones — a sign that the maintainer/triage queue is falling behind the inbound volume while the team focuses on shipping (the v1.1.1 patch rolled up 45 PRs merged since v1.1.0). Only 2 of 50 updated PRs were merged/closed, indicating a large backlog of open, review-pending changes. The dominant themes are **mobile/gateway auth instability** (iOS WebSocket drop-and-resume storms, OAuth refresh loops on both dashboard and mobile), and a cluster of **security/credential-hygiene fixes** from one contributor (`c2h5oh`) landing in a single day. Overall project health is strong on shipping cadence but strained on triage throughput and auth-related reliability.

---

## 2. Releases

### v1.1.1 (stable) — Release Date: 2026-12-24
- **Type:** Patch release.
- **Changes:**
  - Fixes sign-in for **Hermes Mobile apps against a v1.1.0 gateway** (the headline mobile auth fix).
  - Rolls up the **45 PRs merged since v1.1.0** across all channels: desktop apps (macOS `.dmg`/`.zip`, Windows installers, Linux AppImages) and Microsoft Store.
- **Breaking changes:** None indicated.
- **Migration notes:** Mobile users on a v1.1.0 gateway should update to restore sign-in; desktop users receive updated channel artifacts.

### v1.1.1+canary.20261224T205128Z
- Canary cut of v1.1.1 with full download matrix (macOS Apple Silicon DMG, etc.) via `hermes-assets.nousresearch.com`. **Adoption caution:** canary builds carry all in-flight changes; do not run on production gateways.

### v1.1.0+canary.20261224T064601Z
- Earlier canary snapshot (v1.1.0 line) with the same download table format, superseded by the later v1.1.1 canary.

> **⚠️ Release tension to flag:** v1.1.1 was cut on Dec 24, yet multiple Dec 24–25 mobile auth bugs (#176079, #176023) were reported *against v1.1.0* — see Bugs & Stability. The fix may or may not cover the reported scenarios; verification against the v1.1.1 build is warranted.

---

## 3. Project Progress

Only **2 of 50 updated PRs were merged/closed today** — a slow merge day relative to release-day activity. The visible forward progress is concentrated in **open PRs awaiting review**, with several substantive features and fixes queued:

**Security / credential hygiene (a coordinated 1-day cluster by `c2h5oh`):**
- [#176097](https://github.com/NousResearch/hermes-agent/pull/176097) — `fix(terminal)`: stop leaking the profile-suffixed spelling of credentials (`<NAME>_<PROFILE>` alias) to child environments.
- [#176098](https://github.com/NousResearch/hermes-agent/pull/176098) — `fix(local-models)`: llama-server env filtering missed credential names without known markers (e.g. `AZURE_ANTHROPIC_KEY`, `FAL_KEY`, `CORP_GATEWAY_KEY`).
- [#176099](https://github.com/NousResearch/hermes-agent/pull/176099) — `fix(gateway)`: host owner probe / backend activation now avoid following redirects, so the session token can't be redirected to an attacker-controlled host.

**Bug fixes advancing:**
- [#176093](https://github.com/NousResearch/hermes-agent/pull/176093) — `fix(dashboard-auth)`: coalesce overlapping refresh-rotation chains (`RT0 → RT1 → RT2`) to harden single-flight rotation.
- [#176089](https://github.com/NousResearch/hermes-agent/pull/176089) — `fix(agent)`: avoid context compression when a relay quotes an earlier credit refusal (preserve conversation).
- [#175796](https://github.com/NousResearch/hermes-agent/pull/175796) — `fix(desktop)`: keep project context on first chat message.
- [#176095](https://github.com/NousResearch/hermes-agent/pull/176095) — `fix(backup)`: skip live chrome-debug profiles during full backups.
- [#160617](https://github.com/NousResearch/hermes-agent/pull/160617) — Z.AI (GLM) safety stops / full context / broken streams no longer shown as finished answers.
- [#121154](https://github.com/NousResearch/hermes-agent/pull/121154) — avoid double-starting macOS gateway after launchd plist refresh.

**Features advancing:**
- [#176096](https://github.com/NousResearch/hermes-agent/pull/176096) — Desktop interactive review dialog + before/after diff UX for `/memory pending`.
- [#175365](https://github.com/NousResearch/hermes-agent/pull/175365) — Named provider accounts and delegation routing.
- [#176035](https://github.com/NousResearch/hermes-agent/pull/176035) — Computer Use: capture an approved app window on a **locked remote Mac**.

---

## 4. Community Hot Topics

Ranked by comment count; these reveal where users are investing attention and where friction concentrates.

| Rank | Item | Comments | Underlying need |
|---|---|---|---|
| 1 | [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) — secondary profile plugin host can't import deps (502) | **11** | **Multi-profile / plugin isolation** is the top concern. Cross-profile plugin resolution (resolving models/providers installed in the root profile) is a systemic architectural gap. `ModuleNotFoundError: ruamel` for a secondary profile is a hard 502 blocker. |
| 2 | [#176079](https://github.com/NousResearch/hermes-agent/issues/176079) — iOS drops & re-resumes WebSocket on long sessions | 4 | **Mobile reliability over long sessions** — mobile long-session stability is not production-grade. WebSocket reconnect churn. |
| 3 | [#157307](https://github.com/NousResearch/hermes-agent/issues/157307) — `session_search` fails on natural Japanese query | 4 | **Multilingual / CJK search quality** — a trailing particle or request phrase breaks session search. Non-English deployments are undersupported. (Filed with AI-agent authorship disclosure — valuable. Maintainers should test with JP users.) |
| 4 | [#156915](https://github.com/NousResearch/hermes-agent/issues/156915) — cron→Bot Chat delivery dropped when writer is held | 4 | **Cron durability & concurrent-writer semantics** — results silently dropped instead of deferred. |

**Hot PRs:**
- [#176096](https://github.com/NousResearch/hermes-agent/pull/176096) — `/memory pending` review UX (addresses a real "raw CLI dump" pain point).
- [#160617](https://github.com/NousResearch/hermes-agent/pull/160617) — provider safety/content-stop handling (community expects these to be maintained across providers, not just OpenAI/Anthropic).

**Verdict:** The dominant aggregate pain is **auth/identity** (mobility + gateway OAuth), **multi-profile isolation**, and **provider-specific edge cases**.

---

## 5. Bugs & Stability

Ranked by severity. Several are **auth-related and potentially security-relevant**.

### 🔴 Critical
- **[#176079](https://github.com/NousResearch/hermes-agent/issues/176079)** — iOS mobile app repeatedly drops & re-resumes WebSocket during long sessions (P3 tagged but high user impact for mobile).
- **[#176023](https://github.com/NousResearch/hermes-agent/issues/176023)** — Unrecoverable `/auth/native/refresh` storm at the 15-min Nous OAuth token expiry (399 refresh_success but **no WS reconnect**) behind Tailscale Serve on v1.1.0. → Auth refresh is not re-establishing the transport. Directly tied to the v1.1.1 mobile fix scope.

### 🟠 High (P1/P2)
- **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894) [P1]** — Secondary profile plugin host fails → HTTP 502 for any dashboard request to a non-launch profile's plugin. **11 comments** — most active.
- **[#157984](https://github.com/NousResearch/hermes-agent/issues/157984)** — Gateway Python process grows to **~17.5 GB virtual memory** during Telegram reconnect storms on Windows → OS-wide low-memory stalls. **Memory leak, resource exhaustion.**
- **[#157248](https://github.com/NousResearch/hermes-agent/issues/157248)** — `malloc_trim(0)` housekeeping blocks **37–88 s** on a swap-heavy host, dropping every connected kanban worker turn.
- **[#156915](https://github.com/NousResearch/hermes-agent/issues/156915)** — Cron→Bot Chat delivery **dropped** (not deferred) when a target writer is held; deferred failure notices admitted after their incident closed.
- **[#153204](https://github.com/NousResearch/hermes-agent/issues/153204)** — macOS update panel busy-polls at display refresh rate (~68% CPU) while pretending to "download updates."
- **[#155759](https://github.com/NousResearch/hermes-agent/issues/155759)** — Webapp status row stuck on "inference unavailable" / perpetual "Waking up" beside a live stream.
- **[#155977](https://github.com/NousResearch/hermes-agent/issues/155977)** — Desktop queued turn can be permanently stuck & undeletable (Local Storage row; `prompt.cancel` RPC not served by tui backend).
- **[#159970](https://github.com/NousResearch/hermes-agent/issues/159970)** — `/title` after compression sticks on DB head row, TUI status bar snaps back to untitled.
- **[#158371](https://github.com/NousResearch/hermes-agent/issues/158371)** — kanban live comment injection skips comments signed with the worker's own profile name (self-steer deadlock).
- **[#156806](https://github.com/NousResearch/hermes-agent/issues/156806)** — OpenRouter provider sends **no reasoning effort** when `base_url` points at a gateway/proxy.
- **[#155866](https://github.com/NousResearch/hermes-agent/issues/155866)** — `delegate_task` children ignore `agent.reasoning_overrides`; `delegation.reasoning_effort` always wins.
- **[#157984](https://github.com/NousResearch/hermes-agent/issues/157984)** / **[#158165](https://github.com/NousResearch/hermes-agent/issues/158165)** — macOS chat path crashes with raw `plistlib` traceback on the #150424 control-char env bug (only `gateway ensure` maps it).
- **[#156013](https://github.com/NousResearch/hermes-agent/issues/156013)** — Gemini/Gemma via Google Antigravity/Cloud Code → **HTTP 429 on every request** (prompt header issue).

### 🔒 Security
- **[#172507](https://github.com/NousResearch/hermes-agent/issues/172507)** — Approval-guard bypass: `rm "<path>" -rf` (quoted operand, flags after) runs with **no approval prompt**. Dangerous-command regex misses this form.
- **[#159459](https://github.com/NousResearch/hermes-agent/issues/159459)** — Discord progress cleanup can **delete messages without complete final delivery**.
- **[#159392](https://github.com/NousResearch/hermes-agent/issues/159392)** — Replacing a Telegram bot token → inbound messages randomly fail with `admission_conflict` (request_id is bare per-bot `message_id`).

### 🟡 Medium / regression watch
- **[#158405](https://github.com/NousResearch/hermes-agent/issues/158405)** — `desktop:all` + HUD toolchain test assume x64 Linux; fail on arm64.
- **[#153310](https://github.com/NousResearch/hermes-agent/issues/153310)** — Bot Desktop idle-stop can fire during a long `browser_exec` call.
- **[#154576](https://github.com/NousResearch/hermes-agent/issues/154576)** — opencode-go `supports_vision_tool_messages` veto too broad for codex_responses models.
- **[#155650](https://github.com/NousResearch/hermes-agent/issues/155650)** — Desktop Docker backend ignores profile `terminal.cwd` for new sessions (Windows).
- **[#154904](https://github.com/NousResearch/hermes-agent/issues/154904)** — Aux client cache can resend a refreshed (→401) or cooled-down (→429) pooled credential.
- **[#155761](https://github.com/NousResearch/hermes-agent/issues/155761)** — `@`-completion popup never appears on gateway-served surfaces (non-LOCAL platforms).
- **[#157647](https://github.com/NousResearch/hermes-agent/issues/157647)** — Profile pinned to a plugin-provided provider it cannot load → "Unknown provider".
- **[#159392](https://github.com/NousResearch/hermes-agent/issues/159392)**, **[#175915](https://github.com/NousResearch/hermes-agent/issues/175915)**, **[#175993](https://github.com/NousResearch/hermes-agent/issues/175993)** — **New Dec 24–25 reports:** black panel in Desktop chat after upgrade; Desktop slash-command output shows raw Markdown (`**`/`_`); both are regressions likely recent.

**Fix PR status:** Auth-related fixes exist in flight (#176093, plus v1.1.1 release). Security-related PRs #176097/#176098/#176099 (credential/redirect hygiene) open. The `rm -rf` approval-guard bypass (#172507) currently has **no linked fix PR** — should be prioritized.

---

## 6. Feature Requests & Roadmap Signals

**Requested today:**
- **[#176090](https://github.com/NousResearch/hermes-agent/issues/176090)** — Desktop plugin SDK: let `host.openSession` focus a pending approval card (approval UX completion).

**Requested / in-flight:**
- **[#176096](https://github.com/NousResearch/hermes-agent/pull/176096)** — `/memory pending` interactive review + diff UX.
- **[#175365](https://github.com/NousResearch/hermes-agent/pull/175365)** — Named provider accounts + delegation routing.
- **[#176035](https://github.com/NousResearch/hermes-agent/pull/176035)** — Computer Use on locked remote Mac.
- **[#84374](https://github.com/NousResearch/hermes-agent/pull/84374)** — `memory-extension` skill (index + detail files).
- **[#172971](https://github.com/NousResearch/hermes-agent/pull/172971)** — Extended tool-call JSON repair suite.
- **[#175951](https://github.com/NousResearch/hermes-agent/pull/175951)** — Plugin catalog: SleuthXBT (onchain data via MCP).
- **[#173437](https://github.com/NousResearch/hermes-agent/pull/173437)** — Catalog: storm re-pin.

**Prediction for next version (v1.2.x / v1.1.2):**
1. **Credential-isolation hardening** — the three `c2h5oh` security PRs (#176097–176099) are small, focused, likely fast-tracked.
2. **Auth refresh single-flight** (#176093) — directly complements the v1.1.1 mobile sign-in fix; if v1.1.1 was insufficient for #176023/#176079, a follow-up is likely.
3. **`/memory pending` UX** (#176096) — polished desktop feature, ready for a minor.
4. **Named provider accounts / delegation routing** (#175365) — larger config-surface feature; likely mid-cycle.
5. **Tool-call JSON repair** (#172971) — cross-wire reliability; plausible in-point release.

---

## 7. User Feedback Summary

**Pain points (by frequency):**
1. **Auth/identity reliability** — the single loudest cluster. iOS WebSocket churn (#176079), OAuth refresh storms (#176023), dashboard auth rotation (#176093). Users on self-hosted gateways behind Tailscale Serve are hit hardest.
2. **Multi-profile isolation** — plugin/model-provider resolution across profiles is fragile (#174894 with 11 comments; #157647; #155650). "New bot" via dashboard creating a profile that can't load its pinned provider.
3. **Resource exhaustion** — 17.5 GB RSS on Windows (#157984) and 37–88 s housekeeping stalls (#157248) make long-running gateways feel unsafe.
4. **Cron/kanban concurrency** — results silently dropped when a writer is held (#156915, #158371) erodes trust in agent orchestration.
5. **Non-English UX** — Japanese `session_search` failures (#157307) signal limited LFG.
6. **Desktop polish regressions** — black panels (#175915), raw Markdown in slash outputs (#175993), stuck queued turns (#155977).

**Sentiment:** Users are *engaged and technical* (AI-agent-authored bug reports, detailed repros, version pinning). Frustration centers on **reliability of auth and long-running process stability**, not on missing features. The Dec 24–25 wave of Desktop regressions (#175915, #175993, #175977 class) after an upgrade suggests **upgrade-path QA** deserves attention.

---

## 8. Backlog Watch

Long-open items that still get daily touches (updated 2026-12-25) but show **no merge/close progress** — candidates for maintainer triage or a decision (fix/won't-fix/needs-info):

| Item | Type | Created | Age | Why it matters |
|---|---|---|---|---|


</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-25

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** heading into the holiday period: 30 issues and 50 PRs were touched in the last 24h, with an even 15/15 split on issue closures and 18 PRs merged/closed against 32 still open. No new releases shipped today. The issue mix is dominated by **Console frontend polish and regression fixes** (MCP tab styling, streaming/replay bugs, memory-model picker loops) alongside a growing cluster of **multi-agent and plugin-ecosystem feedback** from long-running deployments. Notably, several older bugs (#8948, #9378, #9331, #9368) were closed today, suggesting maintainers are clearing backlog, while new reports (#9464, #9465, #9457, #9459) continue to arrive — indicating an active, engaged user base on 2.3.1. Overall project health looks **strong but strained**: contributor throughput is high, but plugin lifecycle and MCP/theme extensibility gaps are recurring themes.

---

## 2. Releases

**None.** No new releases in the last 24h. The latest stable line remains **2.3.1** (with 2.3.1-beta.2/beta.3 referenced in several issue reports), and multiple open issues are explicitly reproduced against `main` (e.g., #9457 at commit `5d034e93`, #9256 at `daf4fbc`), so users on released builds may still encounter unfixed regressions.

---

## 3. Project Progress

**Merged/closed PRs today (18 total), highlights:**

- **#9398 [CLOSED, size/XXXL]** — `fix(providers)`: Refreshed built-in model catalog (`catalog_version: 2026.12.21.2`, 31 provider shards, 252 default models), removed retired models, tightened official metadata. This is a substantial data-layer refresh.
  [agentscope-ai/QwenPaw PR #9398](https://github.com/agentscope-ai/QwenPaw/pull/9398)
- **#9213 [CLOSED, first-time-contributor]** — `docs(agents)`: Added guidance for parallel foreground delegation (`chat_with_agent` per target in one response). Improves multi-agent orchestration ergonomics.
  [agentscope-ai/QwenPaw PR #9213](https://github.com/agentscope-ai/QwenPaw/pull/9213)
- **#9468 [CLOSED, size/M]** — `fix(mail)`: Scoped F1 approval to incoming mail requests (security-adjacent).
  [agentscope-ai/QwenPaw PR #9468](https://github.com/agentscope-ai/QwenPaw/pull/9468)
- **#9473 [CLOSED, size/XS]** — `test(integration)`: Drop silent connections in mock LLM server to prevent 90s test hangs.
  [agentscope-ai/QwenPaw PR #9473](https://github.com/agentscope-ai/QwenPaw/pull/9473)

**Advanced feature work still in review (not yet merged):**
- **#9474 [OPEN, size/XL]** — `feat(plugins)`: Adds shape, depth and focus theme tokens (follows #8787, refs #8071). Directly addresses the plugin theme extensibility gap.
  [agentscope-ai/QwenPaw PR #9474](https://github.com/agentscope-ai/QwenPaw/pull/9474)
- **#9453 [OPEN, Under Review]** — `feat(security)`: Flags disguised text (zero-width/look-alike) and remote payloads in skills.
  [agentscope-ai/QwenPaw PR #9453](https://github.com/agentscope-ai/QwenPaw/pull/9453)
- **#9478 [OPEN, size/L]** — `feat(sandbox)`: Enforces process and memory caps on Linux (bubblewrap + Landlock). Fixes a real safety gap where `SandboxConfig` limits were accepted but never applied.
  [agentscope-ai/QwenPaw PR #9478](https://github.com/agentscope-ai/QwenPaw/pull/9478)

Closed issues of note today include the tilde/strikethrough rendering bug (#8948), the MCP tab UI polish items (#9332, #9290, #9426), the memory-model picker flashing loop (#9378, #9331, #9256), and the WeChat channel tight-loop (#9368).

---

## 4. Community Hot Topics

**#8071 [OPEN] — Plugin-facing theme extension point (semantic token override layer)** — 26 comments, the most-discussed item.
Author: BeiMu-new. Plugins currently only get `colorPrimary`; authors want deeper theming. PR #9474 is the follow-up.
[agentscope-ai/QwenPaw Issue #8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)
*Underlying need:* Plugin ecosystem maturity — third-party authors need API surface parity with core UI.

**#9401 [OPEN] — Multi-agent deployment feedback: 21 platform issues + 5 doc questions** — 8 comments.
Author: zsea2000. A consolidated, de-identified field report from months of multi-agent QwenPaw use (base64 image persistence, `/compact` behavior, audio attachments, etc.; refs #9295).
[agentscope-ai/QwenPaw Issue #9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)
*Underlying need:* Production multi-agent users need context/memory lifecycle control and clearer triage ownership; they're explicitly asking maintainers to split into sub-issues.

**#2312 [CLOSED] — Cannot use 国家超算互联网 (SCNet) API** — 8 comments.
Author: zhuzhuppx. A long-lived provider-integration bug (opened March, closed Dec 24). Its closure suggests provider onboarding improved.
[agentscope-ai/QwenPaw Issue #2312](https://github.com/agentscope-ai/QwenPaw/issues/2312)

**#9410 [OPEN] — Creating GitHub-repo MCP service always errors (503, `status=inactive`)** — 7 comments.
Author: perm2580.
[agentscope-ai/QwenPaw Issue #9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)

**#9283 [OPEN] — Container rebuild wipes qwenpaw-creator plugin dependencies** — 6 comments.
Author: hxx0611. Plugin `failed` permanently because `/app/venv` resets to image state.
[agentscope-ai/QwenPaw Issue #9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)

**#8808 [OPEN, 👍2] — "QwenPaw Is Getting Lighter and Easier to Extend"** — 2 comments but the only item with positive reactions.
Author: Luohh5 (maintainer-style roadmap post). Signals official direction: non-core features → plugins, leaner core.
[agentscope-ai/QwenPaw Issue #8808](https://github.com/agentscope-ai/QwenPaw/issues/8808)

---

## 5. Bugs & Stability

Ranked by severity:

1. **🔴 #9215 [CLOSED] — Workspace startup fails completely** from an orphan row in `transcript_catalog.db` (`sqlite3.OperationalError: unable to open database file`); every agent request returns HTTP 500. *Fixed today.*
   [agentscope-ai/QwenPaw Issue #9215](https://github.com/agentscope-ai/QwenPaw/issues/9215)
2. **🔴 #8814 [OPEN] — WeChat channel silently dies at 128 responses** (`RESPONSE_SCOPE_LIMIT`; active routes never evicted). Long-running deployments lose the channel with no user-visible error. No fix PR linked.
   [agentscope-ai/QwenPaw Issue #8814](https://github.com/agentscope-ai/QwenPaw/issues/8814)
3. **🟠 #9283 [OPEN] — Container rebuild permanently breaks `qwenpaw-creator` plugin** (venv dependency loss). Arch-recurring for container users.
   [agentscope-ai/QwenPaw Issue #9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)
4. **🟠 #9464 [OPEN] — Desktop may miss frontend plugins loading after initial scan** (`openui-lang` renders as plain code block in Desktop but works in browser). Reported today.
   [agentscope-ai/QwenPaw Issue #9464](https://github.com/agentscope-ai/QwenPaw/issues/9464)
5. **🟠 #9457 [OPEN] — Count-limited repeat schedules lose the last run across spring DST.** Reproduced on `main`. Reported today.
   [agentscope-ai/QwenPaw Issue #9457](https://github.com/agentscope-ai/QwenPaw/issues/9457)
6. **🟠 #9256 [CLOSED] — Memory-writing model picker loops `/api/models` every ~100ms** and never finishes loading. *Closed today.*
   [agentscope-ai/QwenPaw Issue #9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)
7. **🟡 #9465 [OPEN] — Console single `~` parsed as strikethrough** — numeric ranges (`600~1500 t/s`) get struck through and `~` swallowed. Re-surfaced today despite earlier #8948 closing; **still reproduces on 2.3.1**.
   [agentscope-ai/QwenPaw Issue #9465](https://github.com/agentscope-ai/QwenPaw/issues/9465) / [agentscope-ai/QwenPaw Issue #8948](https://github.com/agentscope-ai/QwenPaw/issues/8948)
8. **🟡 #9470 [CLOSED] — Console renders finished assistant reply twice** (paged snapshot card + live card). *Closed today.*
   [agentscope-ai/QwenPaw Issue #9470](https://github.com/agentscope-ai/QwenPaw/issues/9470)
9. **🟡 #9447 [CLOSED] — Cron reminder reports `delivery_status=success` but never appears in chat** (only in Inbox).
   [agentscope-ai/QwenPaw Issue #9447](https://github.com/agentscope-ai/QwenPaw/issues/9447)
10. **🟡 #9302 [CLOSED] — Legacy migration appends pre-retention history after recent turns** (console chat appears to end weeks in the past; no data loss).
    [agentscope-ai/QwenPaw Issue #9302](https://github.com/agentscope-ai/QwenPaw/issues/9302)

**Security-related:** #9435 [OPEN] reports sensitive tool-config fields (e.g., `creator_image_model.config.api_key`) stored in plaintext. #9406 [OPEN] flags remaining `redact_url` leak paths (cloud signed-URL params).

---

## 6. Feature Requests & Roadmap Signals

- **Plugin theme/token extensibility** (#8071, PR #9474) — deepest demand; likely to land incrementally.
- **Feishu message merging** (#9459) — expose `channel.text_merge.v1` (`message_merge_enabled`/`message_merge_delay_ms`) matching WeChat's #3863.
- **Skills list sorting buttons** (#9373) — large skill libraries need reordering.
- **MCP MRTR support** (#9440) — implement 2026-07-28 MRTR (`input_required`/`inputResponses`) in the modern HTTP client.
- **Checkpoint `git gc` throttling** (#9411, closed) — a performance hardening already addressed.
- **Leaner core / plugin migration** (#8808) — official roadmap signal.

**Prediction for next version:** plugin theme tokens (#9474), Feishu text merging (#9459), and MCP legacy/MRTR compatibility (#9440, #8445) are the most likely near-term additions given active PRs and contributor momentum.

---

## 7. User Feedback Summary

- **Satisfaction:** Users are running sophisticated multi-agent deployments and providing detailed, de-identified feedback (#9401), indicating trust and investment. The closure of the 9-month-old SCNet provider bug (#2312) and multiple UI polish items shows responsiveness.
- **Frustration points:**
  - **Plugin lifecycle fragility** — container rebuilds wipe dependencies (#9283); desktop misses late-loading plugins (#9464). Plugin authors feel like second-class citizens (#8071).
  - **Console frontend instability** — streaming doesn't update, flashes, duplicates, and renders doubled replies (#8949, #9378, #9331, #9470). Several users note the bug-report form itself is burdensome ("说真的反馈个问题还要填一大堆内容，还都得是英文" — #9378).
  - **Provider/MCP configuration friction** — GitHub MCP always errors (#9410); community forum feedback described as "奇葩" (bizarre).
  - **Security hygiene** — plaintext API keys in tool config (#9435).
- **Use cases:** Long-running multi-agent orchestration, scheduled/cron reminders, WeChat/Feishu channels, memory/recall (ReMeLight, OpenViking, PowerContext).

---

## 8. Backlog Watch

Items needing maintainer attention (long-open, high-impact, or thin response):

- **#8814 [OPEN since 2026-11-19]** — `RESPONSE_SCOPE_LIMIT` silently kills WeChat channels at 128. Only 3 comments, no linked fix PR. **High severity, low attention.**
  [agentscope-ai/QwenPaw Issue #8814](https://github.com/agentscope-ai/QwenPaw/issues/8814)
- **#7211 [OPEN since 2026-08-21, ready-for-human-review]** — Injected plugin context (`HookContext.inject_context()`) persists to durable storage as user messages. Months old, awaiting human review.
  [agentscope-ai/QwenPaw PR #7211](https://github.com/agentscope-ai/QwenPaw/pull/7211)
- **#8384 [OPEN since 2026-10-22, size/XL]** — Hub can't reach Docker runtimes when running in a container (loopback publishing issue). Large PR, 2 months open.
  [agentscope-ai/QwenPaw PR #8384](https://github.com/agentscope-ai/QwenPaw/pull/8384)
- **#8445 [OPEN since 2026-10-27]** — Explicit legacy Streamable HTTP mode for handshake-era MCP servers. Needed for #8424.
  [agentscope-ai/QwenPaw PR #8445](https://github.com/agentscope-ai/QwenPaw/pull/8445)
- **#9401 [OPEN]** — The consolidated 21-issue multi-agent feedback report explicitly asks maintainers to triage/split; without action it risks being lost.
  [agentscope-ai/QwenPaw Issue #9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)
- **#8995 [OPEN since 2026-11-30]** — Bound the silent PyPI connectivity check that makes the installer appear hung.
  [agentscope-ai/QwenPaw PR #8995](https://github.com/agentscope-ai/QwenPaw/pull/8995)

---

*Digest compiled from GitHub activity on agentscope-ai/QwenPaw for 2026-12-25. Activity level: high. Release cadence: paused. Community engagement: strong, with recurring plugin-lifecycle and Console-stability concerns warranting focused maintainer attention.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-25

## 1. Today's Overview

ZeroClaw shows **high-velocity maintenance activity** heading into the holiday period: 18 issues and 50 PRs were updated in the last 24 hours, though only 8 PRs were merged/closed and 4 issues resolved. The project is in a **consolidation and hardening phase** — the majority of open work centers on bug fixes for type-validation in tool arguments, sandbox/security boundary correctness, and release-build size gating rather than new feature delivery. No new releases were cut. Notably, the issue tracker surfaces a cluster of **data-loss and security-boundary bugs** (S0/S1 severity), several of which have open fix PRs that have been pending for weeks due to high risk and manual review requirements. Overall health is **stable but attention-constrained**: contributor throughput is strong, but a growing backlog of `risk:high` / `needs-author-action` PRs suggests maintainer review bandwidth is the current bottleneck.

---

## 2. Releases

**No new releases in the last 24 hours.** The last release line referenced in active issues is `v0.9.1`, with `v0.9.2` targeted for upcoming work (see Issue #13258).

---

## 3. Project Progress

**Merged/closed PRs (8 total, notable):**

- **[PR #13455](https://github.com/zeroclaw-labs/zeroclaw/pull/13455)** `test(release): check Stable publishing rules without hashing the workflow` — CLOSED. Simplifies release-gate testing by removing brittle workflow-text checksums while retaining target-matrix and promotion-ordering validation. Reduces release-pipeline flakiness.
- **[PR #11764](https://github.com/zeroclaw-labs/zeroclaw/issues/11764)** (Issue) — CLOSED: WhatsApp Web voice-note drop is resolved.
- **[PR #11760](https://github.com/zeroclaw-labs/zeroclaw/issues/11760)** (Issue) — CLOSED: Email channel re-answering live mail after restart (missing `\Seen` flag) fixed.
- **[PR #12137](https://github.com/zeroclaw-labs/zeroclaw/issues/12137)** (Issue) — CLOSED: macOS Seatbelt profile mis-escaping (`\\.`) blocking `~/.cargo`, `~/.nvm`, `~/.pyenv` reads under sandbox.

**Features advancing (open PRs with active work):**
- **Exa web_search provider** — [PR #13608](https://github.com/zeroclaw-labs/zeroclaw/pull/13608) opened, addresses long-standing [Issue #13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558).
- **ACP webchat transport cutover** — [PR #12654](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) wires `/acp` as a dashboard transport alternative.
- **Skills shell-free `argv` execution** — [PR #12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) (XL, security-sensitive).
- **Runtime crate split** — tracked in [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697), coordination ongoing.

---

## 4. Community Hot Topics

Ranked by comment activity:

| Item | Comments | Link | Underlying Need |
|---|---|---|---|
| **#12697** — Split `zeroclaw-runtime` into smaller crates | 9 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | Architectural decomposition for compile-time and ownership clarity; tracker coordinating PR ordering. |
| **#11580** — x86_64 Linux binary 0.7 MB under 64 MiB cap | 7 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) | Release-gate headroom policy; directly tied to [PR #13664](https://github.com/zeroclaw-labs/zeroclaw/pull/13664) proposing to drop native Matrix from standard builds (saves ~12 MB). |
| **#9872** — Bounded delegate resolves filesystem to delegator's workspace | 6 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/9872) | Sandbox isolation correctness for multi-agent delegation; fix in [PR #10391](https://github.com/zeroclaw-labs/zeroclaw/pull/10391) (XL, awaiting author action). |
| **#5775** — Per-skill scoped `allow_scripts`/`allowed_commands` | 5 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) | Principle-of-least-privilege for skill permissions; global flags currently over-grant. |

**Analysis:** The most-engaged threads reveal three recurring needs: (1) **security isolation for delegation and skills**, (2) **release-artifact size governance**, and (3) **modularization of the runtime**. These are structural concerns rather than surface features — the community is investing in foundation hardening.

---

## 5. Bugs & Stability

**Ranked by severity (new or updated today):**

**S0 — Data loss / security risk**
- **[#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)** — Session transcript rewrites drop rows appended by another writer (channel trim, WebSocket, RPC Chat). *No fix PR yet.*
- **[#12302](https://github.com/zeroclaw-labs/zeroclaw/issues/12302)** — Bounded cross-profile delegation drops caller's `forbidden_paths`, `allowed_roots`, `workspace_only`, and OS sandbox. *Fix in [PR #10391](https://github.com/zeroclaw-labs/zeroclaw/pull/10391), needs-author-action.*

**S1 — Workflow blocked**
- **[#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901)** — CLOSED: Unknown SOP step bullets silently treated as prose; `validate` falsely reports valid.
- **[#12137](https://github.com/zeroclaw-labs/zeroclaw/issues/12137)** — CLOSED: macOS Seatbelt dotfile read rule mis-escaped.

**S2 — Degraded behavior**
- **[#9872](https://github.com/zeroclaw-labs/zeroclaw/issues/9872)** — Bounded delegate writes to wrong workspace (fix pending).
- **[#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279)** — Channel startup caps long transcript, overwriting a message appended in between (data loss in narrow boot window).
- **[#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632)** — NEW: Bot ignores direct messages when `reply_min_interval_secs` pacing is on. *No fix PR.*
- **[#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683)** — NEW: WebUI saves `chat_template_kwargs` as TOML string instead of object.
- **[#11760](https://github.com/zeroclaw-labs/zeroclaw/issues/11760)** — CLOSED: Email channel re-answers mail after restart.

**S3 — Minor**
- **[#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673)** — NEW: `tool_search` counts stopwords ("the", "a") equally, returning wrong tools.
- **[#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663)** — Dashboard accumulates blank sessions since #10412.

**Tool-argument validation cluster (fix PRs opened today):** [PR #13684](https://github.com/zeroclaw-labs/zeroclaw/pull/13684), [#13682](https://github.com/zeroclaw-labs/zeroclaw/pull/13682), [#13681](https://github.com/zeroclaw-labs/zeroclaw/pull/13681), [#13680](https://github.com/zeroclaw-labs/zeroclaw/pull/13680), [#13679](https://github.com/zeroclaw-labs/zeroclaw/pull/13679), [#13678](https://github.com/zeroclaw-labs/zeroclaw/pull/13678) — a coordinated effort to reject malformed LLM-supplied argument types (non-bool `draft`, non-array `labels`, non-int `priority`/`index`, non-string `body`/paths) rather than silently dropping them.

---

## 6. Feature Requests & Roadmap Signals

| Feature | Issue/PR | Likelihood of Next Version |
|---|---|---|
| **Switch agent models live (schema V4)** | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) — explicitly targeted at **v0.9.2** | High — milestone-assigned; builds on [PR #13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336). |
| **Exa search provider** | [#13558](https://github.com/zeroclaw-labs/zeroclaw/issues/13558) / [PR #13608](https://github.com/zeroclaw-labs/zeroclaw/pull/13608) | Medium-High — PR open, small surface. |
| **Per-skill security permissions** | [#5775](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) | Medium — accepted, risk:high, no PR yet. |
| **Memory system disambiguation + custom prompt injection** | [#13686](https://github.com/zeroclaw-labs/zeroclaw/issues/13686) (NEW, opened today) | Low-Medium — fresh request, no milestone. |
| **Runtime crate split** | [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | Incremental across releases. |

**Prediction:** v0.9.2 will likely center on the **live agent-model switching** feature and the accumulating **tool-argument validation hardening**, with Exa possibly landing if review clears.

---

## 7. User Feedback Summary

**Pain points expressed:**
- **Silent failure modes** dominate feedback: malformed tool arguments silently dropped instead of rejected (multiple PRs), SOP bullets silently discarded, voice notes silently dropped, `tool_search` silently returning wrong results. Users want **loud, explicit errors** rather than silent degradation.
- **Data loss on concurrency** — [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) and [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) both describe transcript rows lost during concurrent writes; a user explicitly flags the boot-window issue as potentially S0.
- **Sandbox friction** — the macOS Seatbelt bug blocked legitimate toolchain access; users need sandbox rules that don't over-restrict legitimate developer workflows while still excluding `~/.ssh`.
- **Configuration ergonomics** — WebUI saving `chat_template_kwargs` as a string ([#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683)) and blank-session accumulation ([#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663)) frustrate dashboard users.

**Satisfaction signals:** Rapid turnaround on several long-standing bugs (email restart, WhatsApp voice notes, Seatbelt) shows responsiveness. The volume of small, focused fix PRs (many `size:XS`/`size:S`) indicates an active, engaged contributor base.

**Dissatisfaction signals:** Multiple `needs-author-action` and `needs-maintainer-review` tags suggest PRs are stalling in review — a friction point for contributors.

---

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Blocker | Link |
|---|---|---|---|
| **#5775** — Per-skill security permissions | ~8 months (Apr 2026) | `accepted`, `risk:high`, no implementation PR | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5775) |
| **#11580** — Release size-gate policy | ~2.5 months (Oct 2026) | `needs-maintainer-review`, decision pending | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) |
| **#10391** — Bounded delegate isolation fix | ~4 months (Aug 2026) | `needs-author-action`, XL, `risk:high`; fix for S0 #12302 | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/10391) |
| **#12744** — Shell-free skill `argv` | ~1 month (Nov 2026) | `needs-author-action`, XL, security-sensitive | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) |
| **#12654** — ACP webchat cutover | ~1 month (Nov 2026) | XL, `risk:high`, no maintainer review | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/12654) |
| **#12478** — Anthropic fallback usage accounting | ~1.5 months (Nov 2026) | `risk:manual`, XL | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/12478) |

**Assessment:** The most concerning backlog item is **[PR #10391](https://github.com/zeroclaw-labs/zeroclaw/pull/10391)**, which fixes an **S0 security-boundary bug (#12302)** yet has sat with `needs-author-action` since August. Given that a security review already flagged the delegation sandbox bypass, expediting this review should be a priority. The pattern of large, high-risk PRs awaiting author action (#10391, #12744, #12654, #12478) suggests ZeroClaw would benefit from a **structured review SLA or dedicated security-review rotation** to prevent critical isolation fixes from aging out.

---

*Digest generated from GitHub activity snapshot for 2026-12-25. All links reference `github.com/zeroclaw-labs/zeroclaw`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*