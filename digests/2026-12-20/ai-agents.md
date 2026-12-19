# OpenClaw Ecosystem Digest 2026-12-20

> Issues: 395 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-19 23:49 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-20

## 1. Today's Overview

OpenClaw remains a very high-velocity project, with 395 issues and 500 PRs updated in the last 24 hours, plus two fresh releases. Activity is heavily skewed toward maintenance: 269 issues remain open/active against 126 closed, and PRs split nearly evenly (269 open vs. 231 merged/closed), suggesting maintainers are keeping pace but a growing review queue. The dominant themes are **session-state correctness**, **update/upgrade reliability**, **prompt-cache stability**, and **provider/auth regressions**, several carrying release-blocker or crash-loop labels. Overall health is good on contribution volume, but the number of P0/P1 items touching upgrades, security boundaries, and context budgets indicates stability debt is accumulating around the update and session subsystems.

## 2. Releases

**v2026.12.18-beta.2** (openclaw 2026.12.18-beta.2)
- Highlights: Gemini Helium selectable via `google/gemini-helium` (Google API key or Google AI Ultra plan) with thinking levels `minimal` → `xhigh` (#227424, thanks @obviyus).
- Recognition of NemoChonk Nano and Flash previews and Mistral 5 models.
- No explicit breaking changes or migration notes stated in the provided excerpt.

**v2026.12.16** (openclaw 2026.12.16)
- Scope: 288 commits · 239 PRs · 66 contributors.
- Full release notes/changelog published at docs.openclaw.ai/releases (two equivalent formats).
- No breaking changes or migration steps listed in the digest data.

> Note: The 2026.12.16 release is the one referenced by several same-day upgrade bug reports (e.g., #228040, #228218), so users upgrading from 2026.12.15 should watch for the issues below.

## 3. Project Progress

Merged/closed items today (231 PRs closed) cluster around these areas:

- **Session/diff reliability**: PR #228387 (typed `unavailable` error for removed worktrees instead of generic `INTERNAL`), #228412 (dead-code cleanup after session-diff migration), #228411 (test cleanup).
- **Update/startup correctness**: #228379 (fast `update.status` checks when idle — closes #228377), #228390 (shorter startup checks during multi-agent upgrades), #228096 (surface startup config repairs in update history — closes #227561).
- **WhatsApp channel hardening**: #228406 (avoid false retry-exhaustion warnings), #228403 (keep latest QR on overlapping sign-ins), #228409 (stop false allowlist warnings), #228401 (mixed-case account updates in place).
- **Provider/model behavior**: #228402 (stable tool-call IDs on OpenAI-compatible providers — closes #228354), #226793 (honor model backup settings for chats/workers), #228382 (send recordings to Gemini; dictate on text-only models).
- **Tooling/security gating**: #228414 (gate `/tools` via `defineAuthorizedTextCommand` — closes #228413).

Today's merge mix shows the team prioritizing **upgrade-path bugs and channel onboarding polish** while landing incremental provider-compatibility fixes.

## 4. Community Hot Topics

Most-discussed items (by comment count):

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — Large-session context reads scan the full transcript before applying model-context limits (33 comments, P1, diamond lobster). A 231k-event Telegram session incurs 19–25s snapshot reads. Root theme: **context-budget scaling**.
2. **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — npm update leaves the Gateway stopped ~19 min during activation (26 comments, crash-loop).
3. **[#209231](https://github.com/openclaw/openclaw/issues/209231)** — Docs site built from `main` shows no version; readers on `latest`/`extended-stable` can't tell what applies (24 comments). Theme: **docs/versioning trust**.
4. **[#225703](https://github.com/openclaw/openclaw/issues/225703)** — Recover source dependency evidence for compiled CI workers (24 comments).
5. **[#150238](https://github.com/openclaw/openclaw/issues/150238)** — Add context-budget/skip policy for Skill Workshop Experience Review on oversized sessions (22 comments, +1 like).
6. **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — Plugin loads during agent runs recopy every package/dependency on the Gateway main thread (2.5–11.7s stalls) (14 comments, P1).

**Underlying needs**: Comment density concentrates on (a) large-session performance/context economics, (b) update downtime, and (c) docs accuracy. These are the issues where users feel the product most.

## 5. Bugs & Stability

Ranked by severity (today's activity):

**P0 / release-blocking**
- **[#213783](https://github.com/openclaw/openclaw/issues/213783)** — Windows: reauthorization via "Sign in with ChatGPT" fails with `invalid_authorize_client` (P0, ux-release-blocker, needs-info). No fix PR referenced.
- **[#228040](https://github.com/openclaw/openclaw/issues/228040)** — macOS app "Reload" does not clear stale WKWebView cache after Gateway 2026.12.16 update (`Importing a module script failed`) (P0). No fix PR referenced.
- **[#159660](https://github.com/openclaw/openclaw/issues/159660)** — Self-service browser bootstrap/pairing from authenticated Control UI (P0, security review needed).

**P1**
- **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — Plugin loads stall Gateway main thread (P1, crash-loop).
- **[#227551](https://github.com/openclaw/openclaw/issues/227551)** — **Regression in 2026.12.15**: per-agent `tools.deny` no longer removes MCP tools (worked in 2026.12.14). Security-relevant; no fix PR referenced.
- **[#133296](https://github.com/openclaw/openclaw/issues/133296)** — Secrets apply routes shared auth-profile refs to agent store (P1, auth-provider).
- **[#214687](https://github.com/openclaw/openclaw/issues/214687)** — Codex harness thread stays locked ("already has an active writer") after `openclaw update` restarts gateway (P1, session-state, message-loss).
- **[#227608](https://github.com/openclaw/openclaw/issues/227608)** — **Closed today**: `update recover` rejected updater-created macOS symlinked immutable install (P1).

**P2 (notable)**
- **[#211218](https://github.com/openclaw/openclaw/issues/211218)** — GitHub publication fails post-2026.12.1: missing `verified_email_json` column (session-state/data-loss).
- **[#216984](https://github.com/openclaw/openclaw/issues/216984)** — 2026.12.3→2026.12.6 update rollback: "SQLite read-only worker file is not a database" (exit 78).
- **[#228218](https://github.com/openclaw/openclaw/issues/228218)** — Update restart exhausts 325s shutdown deadline waiting on `prepared-models`.
- **[#210964](https://github.com/openclaw/openclaw/issues/210964)** — Windows node host scheduled task can't verify Gateway ownership (Session 0).

**Fix PRs present**: #228242 (closed — plugin convergence after 60s drain budget), #227608 (closed). Most P0/P1 items still lack a linked fix PR.

## 6. Feature Requests & Roadmap Signals

High-signal requests active today:

- **[#209231](https://github.com/openclaw/openclaw/issues/209231)** — Version-stamp docs pages. Low-cost, high-trust; strong candidate for near-term docs work.
- **[#150238](https://github.com/openclaw/openclaw/issues/150238)** — Supported context-budget/skip policy for Skill Workshop Review on oversized sessions. Aligns with the #185111 performance thread — likely to influence next release's context-management work.
- **[#91676](https://github.com/openclaw/openclaw/issues/91676)** — Opt-in `skills.workshop.allowSandboxedAgents` (security-reviewed, +2 👍).
- **[#212013](https://github.com/openclaw/openclaw/issues/212013)** — Gateway setting to route forwarded phone notifications to a chosen agent/session.
- **[#164965](https://github.com/openclaw/openclaw/issues/164965)** — voice-call language setting (currently hard-coded en-US).
- **[#195187](https://github.com/openclaw/openclaw/issues/195187)** — Traverse eligible profiles after subscription exhaustion before model fallback.
- **[#209246](https://github.com/openclaw/openclaw/issues/209246)** — Let audio-capable reply models hear inbound voice notes (+1 👍).

**Prediction**: Expect near-term movement on context-budget controls and docs versioning (both have maintainer/product labels and cross-link to hot perf issues). Voice/Talk and voice-call language features are plausible for an upcoming minor release given the native iOS Talk thread (#196006) and #164965.

## 7. User Feedback Summary

**Pain points (dissatisfaction)**
- **Update/upgrade fragility is the loudest theme**: 19-minute downtime (#181662), 325s shutdown exhaustion (#228218), macOS symlink recovery failure (#227608), SQLite "not a database" rollback (#216984), stale WKWebView after update (#228040). Users upgrading across 2026.12.x are hitting repeated obstacles.
- **Large-session performance ceiling**: 19–25s context snapshot reads (#185111), full re-serialization invalidating prompt caches (#209249), mid-turn maintenance cache busting, and repeated plugin recopy stalls (#211588) are directly eroding perceived responsiveness.
- **Docs/version mismatch** (#209231) undermines trust when behavior differs from the published latest docs.
- **Security/permission regressions**: `tools.deny` failing to remove MCP tools in 2026.12.15 (#227551) is a sharp regression users noticed immediately; secrets routing (#133296) and the sandbox tool gate (#91676) are noted security sensitivities.

**Satisfaction signals**
- The cadence of targeted fix PRs (WhatsApp onboarding, update-status speed, session-diff errors, tool-call ID stability) shows the team is resolving friction quickly.
- Gemini Helium support and broader provider/model recognition (NemoChonk, Mistral 5) are positive capability expansions users request.

**Net**: Power users on self-hosted/Windows/npm installs are the most affected cohort; channel-level (WhatsApp) polish is trending positive.

## 8. Backlog Watch

Long-open, high-impact items still needing maintainer/product decisions (many aged 6–14 weeks):

- **[#91676](https://github.com/openclaw/openclaw/issues/91676)** (Jun 9) — Sandboxed-agent skill_workshop opt-in; needs security + product decision.
- **[#90299](https://github.com/openclaw/openclaw/issues/90299)** (Jun 4) — Agent Teams subagent completion reports "lost active execution context" despite delivering output; +2 👍, no fix PR.
- **[#133296](https://github.com/openclaw/openclaw/issues/133296)** (Aug 30) — Secrets apply misroutes shared auth-profile refs (P1 security); needs security review.
- **[#150238](https://github.com/openclaw/openclaw/issues/150238)** (Sep 16) — Context budget for Skill Workshop on oversized sessions; linked PR open but stale.
- **[#159660](https://github.com/openclaw/openclaw/issues/159660)** (Sep 27) — Self-service browser pairing (P0 ux-release-blocker); needs product + security decision.
- **[#164241](https://github.com/openclaw/openclaw/issues/164241)** (Oct 3) — Yielded subagent completion handoff stuck pending (message-loss).
- **[#196210](https://github.com/openclaw/openclaw/issues/196210)** (Nov 9) — `openclaw doctor --fix --non-interactive` reports failure then never exits.
- **[#204970](https://github.com/openclaw/openclaw/issues/204970)** (Nov 24) — `sessions_search` cannot reach cold transcripts (excluded three ways).

These items carry maintainer/product/security labels but no merged fix, and several interact with today's hot performance and update threads — good candidates for a maintainer triage pass.

---
*Data source: github.com/openclaw/openclaw, activity window 2026-12-19 → 2026-12-20. Severity labels (P0–P3) and ratings (issue-rating/rating) as assigned by the project's own triage tooling.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Date:** 2026-12-20 · **Window:** 2026-12-19 → 2026-12-20 · **Projects:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape is **crowded but non-uniformly mature**: five comparable projects split into distinct velocity tiers, from OpenClaw's ~900 daily touched items down to IronClaw's complete dormancy. Across projects, the shared thrust has shifted from *capability expansion* (new providers, new channels) to *reliability and trust engineering* — session-state correctness, credential scoping, context-budget economics, and update-path stability dominate community attention. Security is the emerging differentiator: credential brokering (ZeroClaw), argument-bound approvals (Hermes), tool-deny regressions (OpenClaw), and agent destructive-operation guardrails (QwenPaw) all surfaced in a single 24h window. Meanwhile, **release cadence is the ecosystem's weakest signal** — only one project shipped anything (a canary), and three of five have unpatched critical bugs with no fix PR.

---

## 2. Activity Comparison

| Project | Issues (touched) | PRs (touched) | Open/Closed Split | Releases (24h) | Health Score | Notes |
|---|---|---|---|---|---|---|
| **OpenClaw** | 395 | 500 | 269 open / 126 closed (issues); 269 open / 231 closed (PRs) | 2 (v2026.12.18-beta.2, v2026.12.16) | **Strong volume, moderate stability debt** | 3× next-largest project; release-blocker cluster around update/session |
| **Hermes Agent** | 50 | 50 | 42 open / 8 closed (issues); 39 open / 11 closed (PRs) | 1 canary (v1.0.7+canary) | **Strong throughput, redesign regression debt** | Curated tracker discipline; Desktop resume cluster acute |
| **IronClaw** | 0 | 0 | — | 0 | **Dormant** | No activity in window |
| **QwenPaw** | 14 | 15 | High open ratio; 7 PRs merged/closed | 0 | **Mixed — engagement high, cadence stalled** | 2 critical unbounded-resource bugs, no fix PRs |
| **ZeroClaw** | 50 | 50 | 18 open / 32 closed (issues); 14 PRs merged/closed | 0 | **Strong — security/correctness skewed** | Active RFC stack gating feature backlog |

> *Health score is qualitative, derived from merge throughput, ratio of unpatched critical bugs, release cadence, and decision latency on flagged items.*

**Reading the table:** OpenClaw is an order of magnitude larger in raw activity but carries proportionally more P0/P1 debt. Hermes and ZeroClaw are mid-tier with healthy close ratios. QwenPaw is the outlier *risk* — small volume masking production-breaking unpatched bugs. IronClaw is effectively out of the comparison as a live project.

---

## 3. OpenClaw's Position

**Scale advantage.** OpenClaw's 395 issues / 500 PRs in 24h is roughly **8–10× the next-active projects** (Hermes and ZeroClaw at 50/50 each). It ships releases on a multi-week cadence (2026.12.16 spanned 288 commits, 239 PRs, 66 contributors) where peers either ship canaries only or nothing at all. This is the only project in the set operating at genuine platform scale.

**Technical approach differences.**
- **Breadth over specialization:** OpenClaw spans Gateway/CLI, native iOS/desktop, WhatsApp/Telegram channels, plugin/skill workshop, and a multi-provider model matrix (Gemini Helium, Mistral 5, NemoChonk). Peers specialize — Hermes in Desktop UX and multiplexed gateways, QwenPaw in CJK/Asia channels (WeChat, DingTalk, WeCom), ZeroClaw in security/RFC-driven credential architecture.
- **Release engineering as a first-class subsystem:** OpenClaw's dominant bug class is *its own update path* (npm downtime, symlink recovery, WKWebView staleness, SQLite rollback). Peers have less mature update machinery but correspondingly fewer update-class failures — an artifact of scope, not superiority.
- **Context-budget architecture under load:** #185111 (19–25s snapshot reads on a 231k-event session) and #209249 (prompt-cache invalidation) place OpenClaw at the leading edge of the same context-scaling problem QwenPaw hit catastrophically (#9295, 3.49M tokens).

**Community size comparison.** OpenClaw's contributor base (66 in a single release) and PR volume imply a community roughly **5–10× larger** than Hermes/ZeroClaw and **far larger** than QwenPaw. This confers both a review-queue problem (growing 269-open PR backlog) and genuine resilience — no single contributor's absence stalls a subsystem.

**Position summary:** OpenClaw is the ecosystem's **de facto reference implementation**, setting the scope bar peers measure against. Its risks are scaling risks (review queue, stability debt on update/session), not relevance risks.

---

## 4. Shared Technical Focus Areas

Four cross-cutting requirements emerged independently in multiple projects — strong signals of ecosystem-level need:

**(a) Context-budget correctness and economics**
- **OpenClaw:** #185111 (full-transcript scans before limits), #150238 (context-budget policy for Skill Workshop), #209249 (cache invalidation).
- **QwenPaw:** #9295 (CJK undercount 5–7×, 3.49M tokens, 68 failures), #9376 (compaction never drops).
- **ZeroClaw:** #11420 (session transcript integrity), #10407 (persistent prompt attachments, XL/blocked).
- *Need:* accurate token accounting (especially CJK), compaction that triggers before media reclamation, and cache-stable session serialization.

**(b) Credential scoping and secret non-exposure**
- **ZeroClaw:** #12422 (scoped outbound credentials RFC, 27 comments), #12373 (write-only WebUI secrets), #12690 (Remote Files with scoped grants), #12143 (MCP env leakage — fixed).
- **OpenClaw:** #133296 (secrets misrouted to agent store), #227551 (tools.deny regression, security-relevant).
- **Hermes:** #173053 (argument-bound one-shot approvals + operation preview).
- *Need:* a delegated, scoped, auditable credential model where secrets never enter model context or chat logs. **This is the ecosystem's strongest converging architectural theme.**

**(c) Session/resume state integrity**
- **OpenClaw:** #214687 (locked Codex harness thread, message-loss), session-diff error typing (#228387).
- **Hermes:** #173399/#173398/#173395 (Desktop resume cluster), #173289 (salvaged resume fix).
- **ZeroClaw:** #13472, #12492 (profile settings ignored).
- *Need:* replay-safe session state across corrections, reconnects, and restarts — with message-loss treated as a first-class severity.

**(d) Update/upgrade reliability and observability**
- **OpenClaw:** the densest cluster — #181662 (19-min downtime), #228218 (325s shutdown exhaustion), #228040 (stale WKWebView), #216984 (SQLite rollback), #209231 (docs version trust).
- **Hermes:** #131425 (macOS matrix dropped every update), #173005 (Windows carry defeats itself).
- **ZeroClaw:** #12005 (Windows PowerShell grammar regression, fixed).
- *Need:* atomic, observable, reversible updates; docs that match the installed version.

**(e) Cross-platform parity** — Hermes (#148341, mobile i18n; #171166, Android STT), OpenClaw (Windows/macOS install matrix), ZeroClaw (#12005 Windows).

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Full-stack platform (Gateway, native apps, channels, plugins, skills) | Desktop UX + multiplexed multi-profile gateways | Console UI + Asia-region messaging channels | Security/correctness architecture; RFC-driven |
| **Target user** | Power users, self-hosters, multi-provider operators | Desktop-centric users, small-scale multi-profile operators | Asia-region operators (WeChat/DingTalk/WeCom), production Docker | Security-conscious self-hosters, privacy-first setups |
| **Architecture signal** | Monolithic-but-modular Gateway; heavy plugin/skill surface; provider matrix | Desktop + CLI/gateway split; profile multiplexing as core concern | Console + channel-plugin model; ReMe memory backend | Crate-extraction path (zeroclaw-cron), eval harness, secret-backend/catalog |
| **Distinctive risk** | Update/session stability debt at scale | Desktop redesign regression debt; fork-storm DoS (#173356) | Unpatched critical resource bugs; agent safety gaps (#9363–9365) | Decision latency on RFC #12422 gating features |
| **Community signature** | Volume + breadth (66 contributors/release) | Curated trackers, salvaged community PRs, plugin-catalog authors | Production operators filing high-quality repros; English-only forms friction | RFC writers, dependency maps, third-party contributors |

**Architecture direction contrast:** ZeroClaw is the only project actively **decomposing into crates** and building an **evaluation harness (#7065)** — a testability-forward posture peers lack. OpenClaw is **consolidating breadth** (skills, tooling, channels) atop one runtime. Hermes optimizes the **Desktop/multi-profile operator experience**. QwenPaw optimizes **regional channel fit** but has the weakest safety posture (agent deleted a non-empty project folder with no backup, #9363).

---

## 6. Community Momentum & Maturity

**Activity tiers (24h):**

| Tier | Projects | Character |
|---|---|---|
| **T1 — Platform scale** | OpenClaw | ~900 touched items; release train active; review queue growing; iterating *fast* while paying stability debt |
| **T2 — Healthy mid-scale** | Hermes, ZeroClaw | ~100 touched items each; healthy close ratios (Hermes 8/50 issues, ZeroClaw 32/50); **both actively iterating**, ZeroClaw skewed to security, Hermes to Desktop redesign |
| **T3 — Small but engaged** | QwenPaw | ~29 touched items; 7 merged PRs incl. backlog-clearing; **iterating slowly, releasing never** — highest risk-to-engagement ratio |
| **T4 — Dormant** | IronClaw | Zero activity — **stabilizing ≠ stabilizing; this is stalled** |

**Maturity read:**
- **Rapidly iterating:** OpenClaw (release train), ZeroClaw (security hardening + merges).
- **Iterating with regression drag:** Hermes (Desktop redesign debt being systematically retired via #163051).
- **Stuck between engagement and cadence:** QwenPaw — the community ships nothing while two critical bugs sit unfixed for 5 and 1 days respectively.
- **Stalled:** IronClaw.

**Momentum asymmetry:** The two healthiest mid-tier projects (Hermes, ZeroClaw) share a trait OpenClaw lacks — **disciplined tracker/triage hygiene** (Hermes' curated redesign tracker moving items only on landed fixes; ZeroClaw's RFC dependency maps). OpenClaw's scale makes this harder and is where its review-queue risk originates.

---

## 7. Trend Signals

**Trend 1 — Reliability is the new feature race.** Every project's hottest threads are correctness bugs, not new capabilities: update downtime (OpenClaw), chat message-loss (Hermes), context blowup (QwenPaw), credential leakage (ZeroClaw). **Value for developers:** shipping a *boring, observable, reversible* update path and session model is now a competitive advantage, not plumbing.

**Trend 2 — Credential scoping is becoming an architectural mandate.** ZeroClaw's RFC stack (#12422/#12373/#12690), Hermes' argument-bound approvals (#173053), and OpenClaw's secret-routing bug (#133296) point to a shared conclusion: *models must never see raw secrets.* Expect "delegated credential broker + one-shot argument-bound approval" to become a baseline expectation.

**Trend 3 — Context economics as a survival constraint.** From OpenClaw's 231k-event sessions to QwenPaw's 3.49M-token CJK blowup, naive context accounting is breaking at production scale. **Developers:** correct CJK/multimodal token estimation and compaction that fires *before* auxiliary logic (media reclamation) are table stakes for production deployments.

**Trend 4 — Agent safety/guardrails are under-scoped everywhere.** QwenPaw's same-day trio (#9363 destructive delete, #9364 out-of-scope reads, #9365 fabrication) and OpenClaw's security-review-flagged items (#159660, #91676) show destructive-operation confirmation and scope enforcement are immature across the board. **This is the ecosystem's largest unaddressed liability.**

**Trend 5 — Cross-platform parity and regional fit are real adoption gates.** Hermes' mobile i18n (#148341) and QwenPaw's Asia-channel plugin bugs (#9368 WeChat tight-loop) demonstrate that platform/channel gaps directly cost users. **Developers:** treat parity as a roadmap line item, not polish.

**Trend 6 — Release cadence is decoupling from activity.** High engagement no longer implies shipping (QwenPaw: 7 merges, 0 releases; ZeroClaw: 14 merges, 0 releases). The projects that ship patches fastest will win operator trust. **Developers:** a stalled patch cadence in the presence of known critical bugs is the clearest churn predictor in this data.

**Bottom line for decision-makers:** OpenClaw is the ecosystem's platform anchor and the safest bet for breadth, but its stability debt on updates/sessions is the watch item. ZeroClaw and Hermes are the healthiest mid-tier options with disciplined triage. QwenPaw offers regional-channel fit but carries unacceptable unpatched critical-bug risk today. IronClaw is not a live option.

---
*Source: 2026-12-20 community digests (activity window 2026-12-19 → 2026-12-20). Severity labels reflect each project's own triage tooling.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-20 · **Source:** github.com/nousresearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent shows **high-velocity, maintenance-heavy activity**: 50 issues and 50 PRs updated in the last 24h, with a near-even split between open work (42 issues / 39 PRs) and closed items (8 issues / 11 PRs). A canary build (`v1.0.7+canary.20261219T064340Z`) shipped alongside the usual desktop download matrix. The dominant theme is **Desktop stability**: the redesign tracker (#163051) plus a cluster of resume/streaming/rendering regressions filed by maintainer `teknium1` and others, with several matching fix PRs already in flight. Plugin-catalog chores continue at a steady clip (6+ catalog PRs today), signaling a healthy community ecosystem, while long-lived profile/multiplexing and Matrix-extra bugs remain unresolved. Overall health is **strong on throughput, but the Desktop redesign is clearly still paying down a regression debt** — most P2 bugs today trace back to rendering/session-resume state, not core agent logic.

---

## 2. Releases

**New release: `canary.20261219T064340Z-v1.0.7`** (dated December 19, 2026)

- **Channel:** Canary (pre-stable), version line `v1.0.7`.
- **Contents:** The release note in the provided data is truncated at the build table / download section; only the Desktop download matrix (macOS Apple Silicon DMG and others) is visible. **No changelog, breaking-change, or migration notes are available in the provided data.**
- **Downloads:** Hermes Desktop builds published per-OS/arch (macOS M-series DMG confirmed in snippet).
- **Recommended action:** Treat as a canary — no migration guidance can be inferred from the data supplied. Validate against the Desktop regression cluster below (#173399, #173398, #173395) before promoting.

---

## 3. Project Progress

**Merged/closed PRs (11 total updated as closed/merged today):**

| PR | Title | Significance |
|---|---|---|
| [#173289](https://github.com/NousResearch/hermes-agent/pull/173289) | fix(desktop): repeated corrections and partial replies survive resume (salvage #170928) | **Key Desktop resume fix** — repeated corrections no longer drop the partial reply. Supersedes community PR #170928. |
| [#170928](https://github.com/NousResearch/hermes-agent/pull/170928) | fix(desktop): keep recovered replies after repeated corrections | Original community fix; salvaged into #173289. |
| [#173235](https://github.com/NousResearch/hermes-agent/pull/173235) | fix(desktop): reserve splash bottom space above persistent toasts | UX fix for splash button blocked by alerts. |
| [#173234](https://github.com/NousResearch/hermes-agent/pull/173234) | test(desktop): update core E2E selectors for remote default machine labels | E2E alignment for machine-label rename. |
| [#173220](https://github.com/NousResearch/hermes-agent/pull/173220) | fix(ci): install libxtst6 in Linux desktop build userland | Unblocks Linux desktop build probes (x64 + arm64). |

**Closed issues of note:** #155563 and #173178 (both `admission_conflict` Bot Chat delivery outages) were closed — indicating the session-reset/door-pin class of bot-chat failures is being actively retired. #172641 (multiplexed gateway `permission_denied` after restart) also closed.

**In-flight highlights:** #173204 (bound post-agent delivery tail with timeout — addresses stalled TTS/upload wedging sessions), #173397 (kanban empty aux reply treated as failure), #173374 (WAL on gVisor 9p mounts), and #173291 (isolated Linux Webapp acceptor + fail-closed pause guard).

---

## 4. Community Hot Topics

**Most active by comments:**

1. **[#163051 — Tracker: Desktop redesign — bugs, UX problems and regressions since #152168](https://github.com/NousResearch/hermes-agent/issues/163051)** · 21 comments · 4 👍 · OPEN
   Maintainer-owned rollup tracker. Every listed row is verified against `main`; rows move to Resolved only when the fix lands. Signals the maintainers are managing the redesign debt systematically rather than ad hoc.

2. **[#148341 — Mobile beta has no i18n; ship the same 17-language UI](https://github.com/NousResearch/hermes-agent/issues/148341)** · 19 comments · 3 👍 · OPEN
   Clear **platform-parity demand**: Desktop and web dashboard support 17 languages, mobile is English-only with no language setting. Strong candidate for a roadmap slot.

3. **[#171166 — Android "Send Voice Message" never goes through STT](https://github.com/NousResearch/hermes-agent/issues/171166)** · 11 comments · 3 👍 · OPEN
   Voice arrives as a plain `audio/mp4` attachment; gateway never runs STT. High-impact for mobile UX credibility.

4. **[#145705 — Sidebar cache invalidated by every WAL write](https://github.com/NousResearch/hermes-agent/issues/145705)** · 9 comments · 1 👍 · OPEN
   Performance: sidebar endpoints rebuild on nearly every poll (0.6–60s) on busy installs because the cache fingerprint is the `state.db-wal` stat. **Architectural** — points to a cache-key design flaw, not a one-line fix.

5. **[#155563 — Bot Chat title orphaned by /new rotation → permanent `admission_conflict`](https://github.com/NousResearch/hermes-agent/issues/155563)** · 7 comments · **CLOSED**
   Now closed — the highest-severity bot-chat delivery bug of the batch has a resolution path.

**Underlying needs reading:** (a) users want **cross-platform feature parity** (mobile vs desktop/web), (b) **profile multiplexing correctness** is a recurring sore spot (many open bugs involve named profiles on shared gateways), and (c) **observability of delivery failures** — several issues explicitly complain about silent, receiptless refusals.

---

## 5. Bugs & Stability

**Severity P2 (ranked):**

| Issue | Area | Symptom | Fix PR? |
|---|---|---|---|
| [#173399](https://github.com/NousResearch/hermes-agent/issues/173399) | desktop/chat, streaming | Completed tool call **disappears** when chat resumed after a correction | Related #173289 merged (resume class) |
| [#173398](https://github.com/NousResearch/hermes-agent/issues/173398) | desktop/chat, streaming | Earlier reply shows **twice**; final answer above *and* below correction after resume | Yes — same resume cluster |
| [#173395](https://github.com/NousResearch/hermes-agent/issues/173395) | desktop/chat | **Auto-scroll breaks** with any non-100% zoom (Windows, 1.0.7) | No |
| [#173356](https://github.com/NousResearch/hermes-agent/issues/173356) | cli/gateway | `gateway attach --start --json` emits nothing; desktop retries → **fork storm** takes down host | No |
| [#173345](https://github.com/NousResearch/hermes-agent/issues/173345) | gateway/files | `/api/files/download` resolves path in **gateway's own profile**, not session owner's | No |
| [#173342](https://github.com/NousResearch/hermes-agent/issues/173342) | webapp | No pagination beyond `limit=500`; chats split at compaction | No |
| [#170860](https://github.com/NousResearch/hermes-agent/issues/170860) | desktop/chat | Rendered messages **silently vanish** mid-session after WS reconnect | Partial — resume fixes target this |
| [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) | mobile | Finished sessions show **unstopping elapsed timer** (no client reconcile) | No |
| [#167510](https://github.com/NousResearch/hermes-agent/issues/167510) | gateway/profiles | `bot_relay.*` refuse `profile` param on shared sockets (`invalid_params`) | No |
| [#161347](https://github.com/NousResearch/hermes-agent/issues/161347) | agent/delegate | Compression mid-delegation **re-activates stale task** | No |

**Security:** [#173053](https://github.com/NousResearch/hermes-agent/issues/173053) requests **argument-bound, one-shot approvals** with full operation preview for sensitive tools (google-workspace plugin). No fix PR; security-relevant.

**P3 / long-tail stability:** #145145 (`<(...)` process-substitution scanned as executed script; `/dev/null`), #158372 (non-host backend: full read counted as partial → write_file refuses overwrite), #136818 (duplicate model IDs in provider catalog hide all models), #131425 (macOS Matrix extra Linux-gated → dropped every update), #173005 (Windows matrix extra carry forces `importable=False`).

**Assessment:** The **Desktop resume/streaming cluster** (P2 ×3 filed today) is the most acute — but two of three touch the class that #173289 just fixed, so expect rapid follow-ups. #173356's **fork storm** is the most operationally dangerous (host-level DoS under load).

---

## 6. Feature Requests & Roadmap Signals

| Issue | Request | Likelihood for next release |
|---|---|---|
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | **Mobile i18n — 17 languages** (parity with Desktop/web) | **High** — high comments, clear scope, existing translations reusable |
| [#173053](https://github.com/NousResearch/hermes-agent/issues/173053) | **Argument-bound one-shot approvals + operation preview** | **Medium-High** — security, cross-platform, affects plugin trust model |
| [#140975](https://github.com/NousResearch/hermes-agent/issues/140975) | Plugin can offer **Desktop/CLI approvals on a messaging channel** | Medium — unblocks "walk-away" workflows; touches approval architecture |
| [#173357](https://github.com/NousResearch/hermes-agent/issues/173357) | **Configurable `ty` subprocess timeout** (`HERMES_*` env) | High (low effort) — hardcoded `timeout=300` fails on 4-core machines |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | **Android voice → STT** pipeline | Medium — clearly a bug/gap hybrid; demands gateway-side STT routing |

**Signal:** A cluster of requests is converging on **approvals-as-a-contract** (argument binding, previews, remote-channel approvals). This is the most likely architectural theme for the next minor line.

---

## 7. User Feedback Summary

**Pain points (real-user voice):**
- **Silent data-loss in Desktop chat** — messages "briefly flash and then silently disappear"; tool results never return after resume. Backend `state.db` is intact, so users lose *trust in the UI*, not data. This is the single most repeated complaint today.
- **Mobile feels like a second-class platform** — English-only, no STT on Android voice, phantom running timers on finished sessions.
- **Small-scale operators hit scaling walls** — #145705 (11-profile busy install: sidebar rebuilds every poll), #173356 (19 profiles from one ticker → fork storm). Multiplexed, multi-profile installs are a growing and under-served segment.
- **Observability gaps hurt** — "receiptless admission_conflict hid a 7.5-hour permanent delivery outage" (#149563); users want failures logged with receipts.
- **Update fragility** — #131425 (macOS Matrix dropped on *every* update) and #173005 (Windows carry mechanism defeats itself) erode confidence in `hermes update`.

**Satisfaction signals:**
- Maintainers are **responsive and systematic**: the redesign tracker is actively curated; two Bot Chat `admission_conflict` issues closed same-day-ish; resume fixes salvaged within 24h (#170928 → #173289).
- Community contribution is healthy: multiple plugin-catalog PRs filed by third-party plugin authors (GiljoAI ×2, BigBossRabbit ×2, anpicasso, leosgarza, 3L0935), plus a community-authored fix and even a **17-crate pure-Rust rewrite** proposal (#172721).

**Net read:** Users are engaged and the project is trusted, but **Desktop redesign + multi-profile reliability** are the two areas where frustration is currently concentrated.

---

## 8. Backlog Watch

Long-open, high-value items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#85366](https://github.com/NousResearch/hermes-agent/issues/85366) — Dashboard xterm shows only last few messages | Created **2026-08-13** (~4 months) | Scrollback history empty despite `scrollback: 5000`; long-standing dashboard usability gap. Only 2 comments — under-triaged. |
| [#131425](https://github.com/NousResearch/hermes-agent/issues/131425) — macOS `matrix` extra Linux-gated; dropped every update | Created **2026-10-02** (~2.5 months) | `sweeper:risk-compatibility`; regression on *every* update for macOS Matrix users. Paired with #173005 (Windows) — cross-platform packaging flaw. |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) — Sidebar cache invalidated by every WAL write | Created **2026-10-27** | Architectural perf bug on busy installs; 9 comments but no linked fix PR. |
| [#145145](https://github.com/NousResearch/hermes-agent/issues/145145) — lifecycle guard misfires on `<(...)` substitutions | Created **2026-10-26** | Blocks read-only commands (`/dev/null` treated as executed script); niche but correctness-critical. |
| [#136818](https://github.com/NousResearch/hermes-agent/issues/136818) — duplicate model IDs from large provider catalogs | Created **2026-10-11** | 17 of 482 Azure Foundry IDs duplicated → clients reject list → **user can't switch models at all**. Worth a defensive dedupe. |
| [#140975](https://github.com/NousResearch/hermes-agent/issues/140975) — plugin approvals on messaging channels | Created **2026-10-18** | Feature request with roadmap potential; no maintainer response visible. |
| [#172721](https://github.com/NousResearch/hermes-agent/pull/172721) — pure-Rust rewrite (17 crates) | PR, updated 2026-12-19 | Ambitious community infra PR; needs an explicit maintainer position (adopt / decline / spike) to avoid stalling indefinitely. |

**Recommendation:** The **macOS/Windows `matrix` extra packaging pair (#131425 + #173005)** and the **model-catalog dedupe (#136818)** are low-effort, high-trust wins that appear repeatedly in user reports. The **dashboard scrollback (#85366)** has been open four months and deserves either a scoping comment or a close-with-reason.

---

*Data source: GitHub activity for NousResearch/hermes-agent, window 2026-12-19 → 2026-12-20. Issue/PR counts reflect "updated in last 24h". Some release-note content was truncated in the source data and is marked as unavailable above.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-20

## 1. Today's Overview

QwenPaw shows **high-velocity community activity** with 14 issues and 15 PRs updated in the last 24 hours, though **zero new releases** shipped. The project is in a **stabilization-heavy phase**: a cluster of regressions and long-standing bugs (context accounting, console model picker loops, channel plugins) dominate the tracker, while several UX polish PRs and a few large architectural PRs (background task lifecycle, reranker model center) continue under review. Notably, **7 PRs were merged/closed today**, including a batch of five first-time-contributor PRs from May (#4177–#4180) that were finally cleared — suggesting a backlog-clearing push by maintainers. However, the volume of **critical, unbounded-context and tight-loop bugs** reported by production users indicates the 2.3.x line carries meaningful stability risk that has not yet been addressed by a patch release.

---

## 2. Releases

**None.** No new releases in the last 24 hours. The latest deployed version referenced across issues remains **v2.3.0.post1 / v2.3.1 / v2.3.1b3**, and several reporters note that fixes merged to `master` (e.g., #7965 media reclamation) are *already present in installs but insufficient* — reinforcing that a 2.3.2 patch release is likely overdue.

---

## 3. Project Progress

**Merged / Closed PRs (7 total):**

| PR | Type | Summary |
|---|---|---|
| [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) | fix | Stabilize model selection in ReMeLight memory picker (fixes #9256, #9331) — **the primary fix** for the infinite model-list reload loop |
| [#9296](https://github.com/agentscope-ai/QwenPaw/pull/9296) | fix | Clear Console input immediately after send + consume persisted draft (#9293) |
| [#8846](https://github.com/agentscope-ai/QwenPaw/pull/8846) | docs | Document `/envs` merge vs. replace vs. reset semantics — closes a misleading docs gap |
| [#4180](https://github.com/agentscope-ai/QwenPaw/pull/4180) | security | Replace MD5 with SHA-256 for data hashing (iMessage, WeCom, DingTalk, file utils) |
| [#4179](https://github.com/agentscope-ai/QwenPaw/pull/4179) | perf | Replace blocking file I/O with async I/O |
| [#4178](https://github.com/agentscope-ai/QwenPaw/pull/4178) | feat | Support local audio files in Console channel |
| [#4177](https://github.com/agentscope-ai/QwenPaw/pull/4177) | test | Add unit tests for `tag_parser.py` (JSONDecodeError path) |

**What advanced:** The memory-picker rendering bug (#9256) has a merged fix. Console input UX improved. The five May-era PRs (#4177–#4180) were resolved, reducing contributor backlog. Security posture improved (SHA-256 migration).

**Still open / under review:** Background task lifecycle ([#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207), size/XXXL), reranker model center ([#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472), size/XXXL), startup-race rejection ([#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770)).

---

## 4. Community Hot Topics

1. **[#9295 — Compact trigger undercounts CJK-heavy context 5-7×](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — 4 comments, most-discussed issue. A production deployment hit **3.49M prompt tokens on a 42-message session** (13× the 262K window), causing 68 consecutive request failures with 120s first-token timeouts. This is the single most alarming report: it exposes compounding context-accounting defects that make compaction effectively dead for CJK workloads.
   - *Underlying need:* Correct token estimation for CJK, and compaction that triggers *before* media reclamation logic (currently the reclamation is gated behind a broken trigger).

2. **[#9373 — Sorting button for large skill pools](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — 2 comments. Users with large skill libraries need reorder controls.
   - *Underlying need:* Scalability of the Console UI as agent skill sets grow.

3. **[#9256 — Memory model picker tight-loops `/api/models`](https://github.com/agentscope-ai/QwenPaw/issues/9256)** — 2 comments, and the subject of two competing fix PRs (#9343, #9372). Polls every ~100ms and never finishes loading.
   - *Underlying need:* React effect stability in shared provider-catalog hooks; a systemic rendering bug affecting settings pages.

4. **[#9367 — Request for three-column layout (OCTOP-style)](https://github.com/agentscope-ai/QwenPaw/issues/9367)** — 2 comments, closed same day. User says the web UI is "太难用了" (too hard to use).
   - *Underlying need:* Information architecture overhaul for the Console.

**Pattern:** The hottest topics converge on **two themes** — (a) production-scale reliability failures (context/memory), and (b) Console UX friction (layout, sorting, streaming feel).

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| 🔴 **Critical** | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) — CJK context undercount → 3.49M tokens, 68 failed requests, unbounded growth despite #7965 fix | OPEN | ❌ No fix PR |
| 🔴 **Critical** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) — WeChat channel plugin 0.1.2: `getupdates` errcode -14 causes ~25 req/s tight-loop, log flood, never re-auths | OPEN | ❌ No fix PR |
| 🟠 **High** | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) — Memory model picker loops `/api/models` every 100ms, never loads | OPEN | ✅ [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) merged; [#9343](https://github.com/agentscope-ai/QwenPaw/pull/9343) open alt |
| 🟠 **High** | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) — Same picker "列表狂闪" (list flickers violently), Docker 2.3.1, Chrome 158 | OPEN | ✅ Covered by #9372/#9343 |
| 🟠 **High** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) — Stale session model override (disabled provider) bricks conversation; must reselect manually | OPEN | ❌ No fix PR |
| 🟠 **High** | [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) — "Add to phone" QR flow 403 "Invalid request origin" (2.3.1 regression) + relay WS 503 loop | OPEN | ❌ No fix PR |
| 🟡 **Medium** | [#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367) — Web UI usability (closed, tracked as enhancement) | CLOSED | — |
| 🟡 **Medium** | [#9376](https://github.com/agentscope-ai/QwenPaw/issues/9376) — Decision model compaction never drops (ReMe phrasing makes model answer "keep") | CLOSED | — |
| 🔵 **Safety/Trust** | [#9363](https://github.com/agentscope-ai/QwenPaw/issues/9363), [#9364](https://github.com/agentscope-ai/QwenPaw/issues/9364), [#9365](https://github.com/agentscope-ai/QwenPaw/issues/9365) — Agent deleted a non-empty project folder; read saved chat messages during disk check; hallucinated volunteer slots in 9 letters | OPEN | ❌ No fix PR |

**Assessment:** Two **critical unbounded-resource bugs** (#9295 context growth, #9368 request tight-loop) are production-breaking and have **no fix PRs**. The #9256 picker loop has a merged fix. The #9363–#9365 trio from a single tester (YaoAnthony) points to **agent safety/guardrail gaps** — destructive file operations without confirmation, out-of-scope file reads, and factual fabrication in generated content — which is a distinct and serious class of issue.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Likelihood for next version |
|---|---|---|
| Skill-pool sorting buttons | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | Medium — small frontend change, clear demand |
| Smooth (eased) bottom-follow scroll while streaming | [#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375) | Medium-High — low-effort UX polish, paired request with #9374 |
| Optional paced/smooth text reveal for streaming | [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | Medium-High — same author/theme as #9375 |
| Three-column Console layout (OCTOP-style) | [#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367) | Low — closed same day; large architectural change |
| Per-job `thinking_level` reasoning control | [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) (PR) | Medium — PR open since Oct |
| Model fallback metadata in chat response | [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) (PR) | Medium — improves observability |
| Reranker model center | [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) (PR) | Medium — large, under review |

**Prediction:** The next minor release is most likely to ship **Console streaming/scroll polish (#9374, #9375)** and **model-fallback metadata (#8628)**, while the memory/reranker center (#8472) and background-task lifecycle (#9207) are bigger bets targeting a later release.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **"反馈个问题还要填一大堆内容，还都得是英文，真烦"** — Issue #9378. A user explicitly complains that filing a bug report requires extensive *English-only* forms. This is a **contributor-experience friction signal** worth acting on.
- **Web UI is "太难用了"** — #9367. Users compare QwenPaw unfavorably to OCTOP's layout.
- **Streaming feels "jerky"** — #9374/#9375. Model-chunk-sized bursts degrade perceived responsiveness.
- **Production reliability** — #9295 reports 68 consecutive failures; #9368 reports 25 req/s log floods. These are **trust-damaging** for operators running QwenPaw in production.
- **Agent safety** — #9363–#9365: an agent deleted a folder with source/tests/README and no backup; read private chat history during an unrelated disk task; and fabricated facts in 9 reminder letters. The tester (YaoAnthony) filed three separate reports the same day — indicating a **deliberate safety-testing pass that found systemic gaps**.

**Positive signals:**
- Multiple users are running **production/docker deployments** and file detailed, reproduction-quality reports (zsea2000, Marlin-Phone, Mason-dev-git) — an engaged, technical user base.
- First-time contributors (cosolar, soliman10, AdityaxDeore) remain active, and their PRs are being reviewed/merged.

**Net satisfaction:** Mixed-to-cautious. The community is **highly engaged but increasingly frustrated by 2.3.x stability regressions** and Console UX debt.

---

## 8. Backlog Watch

Long-unanswered or high-impact items needing maintainer attention:

1. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — Critical CJK context-accounting bug, open since 2026-12-15, **no fix PR, no release fix**. Highest-priority stability item. *(5 days old)*
2. **[#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)** — WeChat channel tight-loop, open, **no fix PR**. Affects an official plugin. *(1 day old but severe)*
3. **[#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472)** — Reranker model center, **open since 2026-10-28** (53 days), size/XXXL, under review. Large feature at risk of bit-rot.
4. **[#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770)** — Reject chats until background startup completes, **open since 2026-11-16** (34 days), size/XL. Fixes a silent-hang race (#8746) — important for reliability.
5. **[#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)** — Model fallback metadata, **open since 2026-11-08** (42 days), first-time contributor. Small (size/M) but stalled — risks losing the contributor.
6. **[#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476)** — Per-job `thinking_level`, **open since 2026-10-28** (53 days), size/L. Stalled feature.

**Maintainer action recommended:** Prioritize a **2.3.2 patch release** bundling the #9256/#9378 picker fix, and assign owners to the two critical unbounded-resource bugs (#9295, #9368). The four long-open PRs (#8472, #8770, #8628, #8476) collectively represent ~180 days of contributor effort at risk — a triage pass is warranted.

---

*Generated from GitHub data as of 2026-12-20. Activity level: **High**. Release cadence: **Stalled** (0 releases). Health signal: **Mixed** — strong community engagement offset by unpatched critical stability bugs and UX debt.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-20

## 1. Today's Overview

ZeroClaw shows **very high activity**: 50 issues and 50 PRs were touched in the last 24 hours, with a healthy close ratio on issues (32 closed vs. 18 still open). No new releases shipped, but the merge pipeline is active (14 PRs merged/closed). The dominant thematic cluster is **identity, secrets, and scoped credentials**, driven largely by contributor `CastelloBrancoTecnologia` (RFC #12422, #12373, #12690), alongside a steady stream of P1/P2 bug fixes around channels, memory, and runtime. Overall health looks strong but **stressed by security-sensitive design work** and a large backlog of long-running RFCs and refactors.

---

## 2. Releases

**None.** No new versions were published in the last 24h. The most recent tagged context referenced in the data is v0.9.1-related work (e.g., #9644, #12320). Users on 0.8.6 are still affected by several regressions noted below.

---

## 3. Project Progress

**Closed / merged items today (14 PRs, 32 issues):**

- **#12485** — `fix(security): accept a mid-argument @ in the PowerShell command grammar` (merged). Resolves the regression where allowlisted commands with emails (e.g., `himalaya`) were rejected. Closes #12005.
- **#13310** — `fix(memory): prevent SQLite from silently overwriting superseded memories` (merged). Fixes shared-memory data loss.
- **#12994** — `feat(tools): add SpecStream as an opt-in web search provider` (merged).
- **#12578** — `feat(providers): support Qwen MP4 video-file input` (merged).
- **#13156** — `docs(tools): clarify Keenable logging/training disclosure` (merged).
- **#12320** — Security CI failure (RUSTSEC-2026-0459, libsqlite3-sys) closed — unblocks the merge queue.
- **#9644** — Retire Lucid memory backend in v0.9.1 — closed.
- **#12143** — MCP stdio servers inheriting the daemon environment (credential disclosure) — closed.
- **#13259, #13253, #13305, #13172, #13119, #12288, #12773, #13249, #12773** — various S2/S3 bug fixes closed across tools, channels, memory migration, and web UI.

**Net direction:** Security hardening (env inheritance, PowerShell grammar), memory correctness, and provider polish all advanced. The "Lucid retirement" unblocks v0.9.1 scope.

---

## 4. Community Hot Topics

| Item | Comments | Theme |
|---|---|---|
| [#12422 RFC: Scoped use of operator-managed outbound credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 27 | Secret brokering without exposing creds to the model |
| [#11420 SQLite session backend rewrites `created_at`](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | 10 | Session transcript integrity (closed) |
| [#12373 Write-only WebUI credential management](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 8 | UI for scoped secrets |
| [#12690 RFC: Remote Files tool with scoped credential grants](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | 7 | Host-integrated file tool |
| [#5607 Deterministic precondition gates for cron](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | 7 | Cron safety hooks |
| [#7065 Agent evaluation harness (`zeroclaw eval`)](https://github.com/zeroclaw-labs/zeroclaw/issues/7065) | 6 | Eval / replay + live modes |

**Underlying need:** The community is converging on a single architectural theme — **delegated, scoped, auditable credentials**. RFC #12422 is the anchor; #12373 (WebUI) and #12690 (Remote Files) are explicit consumers of the same secret-backend/catalog foundation. Cron preconditions (#5607) and the eval harness (#7065) represent a second cluster: **determinism and testability** for autonomous runs.

---

## 5. Bugs & Stability

Ranked by severity (S1 = workflow blocked, S2 = degraded):

**S1**
- [#11608 Telegram listener can wedge forever on blackholed request](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) — **OPEN**, no request timeout; `listener_health` detects but cannot recover. No fix PR linked.
- [#9940 Turn-context tells agents to use an unresolvable cron delivery channel](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) — **OPEN**, accepted, high risk.

**S2**
- [#12492 Dashboard chats ignore runtime-profile thinking settings](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) — **OPEN** (note: related PR #13125 open).
- [#13472 `piper` TTS uses OpenAI-style requests against Piper's HTTP server](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) — **OPEN**, minor but breaks a self-hosted provider.
- [#11866 Loop detector executes blocked repeats — **CLOSED** today.
- [#11420 SQLite `created_at` rewrite — **CLOSED** today.
- [#13119 Channel breadcrumb flag stuck `true` — **CLOSED** today.
- [#13259 Shell tool ignores `--config-dir` — **CLOSED** today.
- [#13305 Forgejo Git channel drops PR mentions — **CLOSED** today.
- [#13172 `zeroclaw migrate openclaw` imports under wrong agent — **CLOSED** today.

**S3**
- [#12021 WebUI banner save state lingering — **CLOSED**.

**Security bugs (all closed today):**
- [#12143 MCP stdio env leakage (provider keys, channel tokens, audit key)](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) — high impact, now closed.
- [#11913 Telegram command menu exposed to all users](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) — **OPEN**, 👍1.

---

## 6. Feature Requests & Roadmap Signals

**Likely candidates for the next release (v0.9.1 / v0.10):**
- **Scoped operator-managed credentials** (#12422, #12373, #12690) — active RFCs with an explicit dependency map (#12373 mentions a 2026-12-10 dev map). This is the flagship feature track.
- **Retirement of the Lucid memory backend** — landed in planning (#9644 closed).
- **Extraction of `zeroclaw-cron` crate** (#10546) — refactor, high risk, ADR-016 grounded.
- **Per-agent `auto_recall` switch** (#12891) — small, well-scoped, closed today as feature request → likely in next minor.
- **Thinking-level routing / auto difficulty** (#13124, #13125) — two open PRs by the same author, likely to land together.
- **`zeroclaw eval` harness** (#7065) — status: parking-lot, but steady interest.

**Longer-horizon:** Remote Files tool (#12690), deterministic cron preconditions (#5607), NIP-17 gift-wrap ack (#11843).

---

## 7. User Feedback Summary

**Pain points repeatedly expressed:**
1. **Credential handling is unsafe by default.** Operators want to grant an agent access to a service (mail, files, remote hosts) without leaking secrets to model context, chat logs, or skill text. This is the single most-requested theme.
2. **Session/memory integrity bugs are visible to users.** #11420 (per-message timestamps lost), #13172 (migration lands in wrong agent), and #13119 (breadcrumb flag stuck) suggest users exercise memory heavily and notice correctness issues.
3. **Channel reliability matters.** Telegram (#11608 wedge, #11913 command exposure) and Forgejo (#13305 missed mentions) show real operational deployments, including self-hosted CI bots.
4. **Self-hosted / privacy-first setup is common.** The `piper` TTS bug (#13472) and SpecStream/Parallel search provider discussions (#12994, #13156) indicate users care about which third parties see their queries and audio.
5. **Windows users still hit dialect regressions** (#12005 fixed today, v0.8.6 affected).

**Satisfaction signal:** The community is engaged enough to write RFCs, dependency maps, and follow-up tracking issues (#12518), which typically indicates a healthy, invested contributor base.

---

## 8. Backlog Watch

Items needing maintainer attention or at risk of stalling:

- [#12422 RFC: Scoped outbound credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) — 27 comments, security-model RFC; needs a decision to unblock #12373 and #12690.
- [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) — explicitly notes "consumers remain paused for the RFC decision." Blocked on #12422.
- [#12518 Track retirement of Python SSH helper](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) — author requests a formal assignee; GitHub currently denies the contributor permission to self-assign. **Maintainer action needed.**
- [#11577 PR: run a subagent on an operator-declared model route](https://github.com/zeroclaw-labs/zeroclaw/pull/11577) — open since 2026-10-06, XL, trusted contributor, security domain. Slow-moving.
- [#10407 PR: persistent session prompt attachments](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) — open since 2026-08-27, XL, ~30 labels, still rebasing. High merge cost.
- [#11911 PR: preserve completed tool results and bounded recovery](https://github.com/zeroclaw-labs/zeroclaw/pull/11911) — open since 2026-10-20, XL, blocked.
- [#12459 PR: enable browser voice for OIDC sessions](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) — marked **do-not-merge**, blocked; needs a clear path forward or close.
- [#5607 Cron precondition gates](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) — accepted but no implementation PR after 8 months.
- [#7065 Eval harness](https://github.com/zeroclaw-labs/zeroclaw/issues/7065) — parking-lot, but repeatedly referenced; consider scoping an MVP.

---

**Health assessment:** Activity is strong and skewed toward security and correctness — a good sign for a maturing agent runtime. The main risk is **decision latency on the credential-scoping RFC stack**, which is currently gating several high-value features and a large PR backlog. Maintainer triage on #12518 and the blocked XL PRs would materially improve throughput.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*