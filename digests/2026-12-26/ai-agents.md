# OpenClaw Ecosystem Digest 2026-12-26

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-26 01:03 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-26

## 1. Today's Overview

OpenClaw remains exceptionally high-velocity: **500 issues** and **500 PRs** were updated in the last 24 hours, with 402 active issues and 332 open PRs signaling a large, engaged contributor and user base. Two releases landed in the window (a stable `v2026.12.21` and a beta `v2026.12.24-beta.1`), but the beta highlights — rollback preserving chats and the `HEARTBEAT.md` restore — directly respond to ongoing upgrade-instability complaints. The dominant theme in today's traffic is **Gateway main-thread blocking and lifecycle reliability**: plugin capture stalls, startup event-loop blocks, npm-update downtime, and SQLite state corruption all recur in top-commented threads. Health is strong on throughput and contributor count (157 contributors in the 2026.12.21 cut), but stability debt is accumulating in the Gateway/plugin/update paths, and several P0/P1 issues (#160959, #162211, #211588) remain open with maintainer review pending.

## 2. Releases

### v2026.12.24-beta.1
- **Rollback safety**: If an upgrade fails, rolling back now **preserves chats and restores `HEARTBEAT.md`** (#230670, #214099; related #230341). Thanks @RomneyDa, @daniel-lxs, @BObereder, @obviyus.
- **Chat delivery**: Chat now delivers the **full answer after a partial send**, including files (release note truncated).
- No breaking changes or migration steps are declared in the visible notes. Given the open update-path issues (#181662, #203897, #204266), users on systemd/npm-global installs should test rollback behavior explicitly before promoting this beta to stable.

### v2026.12.21 (stable)
- Large consolidation release: **3,361 commits · 1,894 pull requests · 157 contributors**.
- Full changelog/release notes at the docs site: https://docs.openclaw.ai/releases
- No breaking changes listed in the excerpt; treat as a rollup of the beta stream through mid-December.

## 3. Project Progress

- **168 PRs merged/closed** in the last 24h (332 remain open), indicating strong merge throughput alongside a growing review queue.
- Active fix PRs advancing today include:
  - #233114 — GitHub publishing retries start fresh after a timeout (closes #217935).
  - #233121 — macOS `/var/tmp` restore state now starts again (credential receipt fix).
  - #233130 — faster saved tool-ranking reads in very long chats.
  - #233120 — keeps long chats responsive after Code Mode saves large values (related #228008, #232503).
  - #233107 — prevents chat saves from stalling ~18s behind a busy agent DB writer (closes #233100).
  - #233084 — Android code-block long-press now opens a single menu (fixes #232997).
  - #233043 — worktree GC now reports retired worktrees on custom storage (closes #233023).
  - #233068 — Android archived chats can load beyond 200 entries (closes #193828).
- **Platform work in flight**: iOS chat dictation through the Gateway (#233056), Talk caption/speech presentation series (#231475, #232238, #232239), and WhatsApp poll-vote delivery to opted-in plugins (#218606).

## 4. Community Hot Topics

| Item | Title | Comments | Signal |
|---|---|---|---|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) | 96 | P0 crash-loop; the single loudest thread; root cause of several downstream stalls |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript before applying limits | 42 | 231k-event session incurs 19–25s snapshot reads |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min during activating | 30 | Downtime grows release over release |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL sidecar inode replaced under live Gateway → B-tree corruption + SIGKILL | 28 (CLOSED) | Data-loss incident on ext4; now closed |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads during agent runs recopy every package on the Gateway main thread | 22 | 2.5–11.7s stalls on 2026.12.1 |

**Underlying needs**: the community is converging on a single architectural complaint — *the Gateway event loop is the bottleneck for plugin capture, startup, context reads, and updates*. Users are asking for incremental/off-thread processing, progress reporting, and non-disruptive updates rather than individual patches.

Additionally, the new high-urgency A2A bug #232621 ("A2A task loses the final answer when the agent waits for `sessions_yield`", 15 comments, opened 2026-12-25) has an immediate companion fix PR #233122 — a fast turnaround worth noting.

## 5. Bugs & Stability

Ranked by severity:

1. **P0 — #160959**: Gateway blocks for minutes capturing large external plugins (2026.9.6 regression). Open, no fix PR, needs maintainer review. [link](https://github.com/openclaw/openclaw/issues/160959)
2. **P0 — #162211**: Startup blocks event loop 40–200s; health monitor misreads stall as disconnect and escalates into a restart loop. Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/162211)
3. **P1 — #211588**: Plugin registry loads recopy every package synchronously on the main thread (2.5–11.7s stalls). Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/211588)
4. **P1 — #182369**: Gateway RSS grows ~0.1 GiB/h off-heap; internal `rss_threshold` monitor never fires. Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/182369)
5. **P1 — #185111**: Large-session context snapshot reads take 19–25s. Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/185111)
6. **P1 — #232621** (new today): A2A task drops final answer when agent yields for a background command. **Fix PR #233122 exists.** [link](https://github.com/openclaw/openclaw/issues/232621)
7. **P2 — #203897**: Gateway restarts into half-written npm global tree during `npm i -g openclaw@latest` (`ERR_MODULE_NOT_FOUND` ×5). Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/203897)
8. **P2 — #181662**: npm update keeps Gateway stopped ~19 min (growing). Open, no fix PR. [link](https://github.com/openclaw/openclaw/issues/181662)

**Closed today**: #207162 (SQLite WAL inode replacement → B-tree corruption) — a significant data-loss incident now resolved, though a standalone repro was never isolated. #143973 (view_image base64 bloating transcripts to 80% of store bytes) also closed.

## 6. Feature Requests & Roadmap Signals

Highest-signal requests, with roadmap predictions:

- **Gateway-owned incremental memory reindex without service stop** (#192040, closed) — likely folded into a future maintenance-mode design given its closure.
- **Cloud placement for the `claude-cli` runtime** (#212070) — parallel to existing cloud workers for OpenClaw/Codex runtimes; plausible for a 2027 Q1 release.
- **Defer remote MCP discovery until a tool is needed** (#202199) — directly reduces fresh-conversation latency; strong candidate for the next release given the performance focus.
- **LiteLLM audio transcription provider** (#211988) and **WhatsApp poll-vote hooks** (#218606) — ecosystem/plugin expansion; PR #218606 is already open.
- **Configurable model + reasoning effort for background "learning" subsystems** (#111943, closed) — may return as a consolidated config convention.
- **Notification/QoL cluster**: Android session-aware alerts (#143387), browser notification auto-dismiss (#202178), Slack thread final-answer delivery (#210670) — UX polish likely to land incrementally.

**Prediction**: the next 1–2 releases will prioritize *performance and lifecycle* fixes (plugin capture off the main thread, deferred MCP discovery, incremental memory/context reads) over net-new features, given the P0/P1 weight of the current backlog.

## 7. User Feedback Summary

**Pain points**:
- **Update downtime is the top operational grievance** — 19-minute Gateway stalls (#181662), half-written npm trees causing module-not-found crashes (#203897), and updates reporting success without restarting the node service (#204266).
- **Small-host users feel underserved** — Raspberry Pi 4/5 reports of onboarding timeouts (#200672), 378s `doctor --lint` runs with no progress output (#203471, #213752), and heavy `claude-cli` turns on 4-core hosts (#212070).
- **Long-session degradation** — context reads, compaction timeouts (#197374), and search failing to reach cold transcripts (#204970) frustrate heavy users.
- **Cross-platform identity/UI friction** — linked Telegram/WebUI accounts rendering as different people (#197730), Android notifications opening the wrong screen (#197221).

**Satisfaction signals**: contributors are responsive — new A2A bug #232621 got 15 comments and a fix PR within 24 hours; the v2026.12.24-beta.1 rollback improvements explicitly address recurring upgrade pain. Dissatisfaction concentrates on *reliability regressions in the Gateway/update path* rather than missing features.

## 8. Backlog Watch

Long-unanswered or stale items needing maintainer attention:

- **[#160959](https://github.com/openclaw/openclaw/issues/160959)** — P0, 96 comments, open since 2026-09-29, no fix PR, awaiting maintainer review. The most consequential unowned issue.
- **[#162211](https://github.com/openclaw/openclaw/issues/162211)** — P0 startup restart loop, open since 2026-09-30, no fix PR.
- **[#143387](https://github.com/openclaw/openclaw/issues/143387)** — Android notification QoL, explicitly abandoned by author ("proposal only, no longer pursuing implementation"), 21 comments; needs a product decision or closure.
- **[#197374](https://github.com/openclaw/openclaw/issues/197374)** — Compaction silently degrades on long sessions; needs live repro.
- **[#148676](https://github.com/openclaw/openclaw/ PR/148676)** — PR open since 2026-09-15 (Claude multi-call turn usage coverage), stale, P3, rated diamond lobster; a small regression-coverage PR that has sat for 3+ months.
- **[#215058](https://github.com/openclaw/openclaw/pull/215058)** and **[#215266](https://github.com/openclaw/openclaw/pull/215266)** — open since 2026-12-07, awaiting proof; both touch session-state/compatibility and would benefit from maintainer triage.
- **[#192597](https://github.com/openclaw/openclaw/pull/192597)** — fix for false `show_widget` warnings, open since 2026-11-04, security-review-required, still waiting on maintainer.

---

*Data source: github.com/openclaw/openclaw, activity window 2026-12-25 → 2026-12-26. Metrics based on 500 issues and 500 PRs updated in the last 24h.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: AI Agent & Personal AI Assistant Open-Source Ecosystem
**Date:** 2026-12-26 | **Projects Analyzed:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is characterized by **intense activity concentrated in a handful of mature cores**, with OpenClaw, Hermes Agent, and ZeroClaw driving the majority of throughput while IronClaw and QwenPaw occupy narrower niches (provider-compatibility and post-release stabilization respectively). Across all five projects, the dominant engineering concern has shifted decisively from **net-new capability** to **reliability, session-state correctness, and lifecycle management** — plugin capture blocking, compression/compaction bugs, update-path downtime, and provider-protocol fidelity recur as top-severity themes. Community feedback is technically sophisticated and diagnostic-rich, with users filing precise root-cause analyses and same-day fix PRs — a signal of a maturing contributor base rather than a growth-phase churn. The ecosystem-wide architectural bottleneck is consistent: **event-loop / main-thread contention** in gateway and compression paths, with community demand converging on incremental, off-thread, and non-disruptive processing.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 500 updated (402 active) | 500 updated (332 open) | 168 merged/closed | ✅ Stable `v2026.12.21` + Beta `v2026.12.24-beta.1` | **8.5/10** — very high throughput, accumulating P0/P1 stability debt |
| **Hermes Agent** | 50 updated (**0 closed**) | 50 updated | 3 merged/closed | ⚠️ Canary only (`v1.1.1+canary.20261225`) | **7/10** — strong intake, triage throughput lagging |
| **QwenPaw** | 15 updated (5 closed) | 32 updated | 7 merged/closed | ✅ Post-release `v2.3.1.post1` | **8/10** — healthy stabilization, Console regression cluster |
| **ZeroClaw** | 40 updated (3 closed) | 50 updated (49 open) | 1 merged/closed | ❌ No release; release-gate blocker at `v0.9.1` | **6.5/10** — active but review-bandwidth bottlenecked |
| **IronClaw** | 1 updated | 0 | 0 | — | **4/10** — quiet, single critical unacknowledged outage |

*\*Health score is a composite of throughput, merge/review balance, release cadence, and open P0/P1 exposure.*

**Key observation:** OpenClaw operates at roughly **10× the throughput** of any peer on issues/PRs. ZeroClaw and Hermes exhibit the most concerning **intake-vs-triage gaps** (49 open PRs and 0 closed issues respectively). QwenPaw shows the healthiest merge/close ratio relative to intake — a model of disciplined stabilization.

---

## 3. OpenClaw's Position

**Advantages vs peers:**
- **Scale:** 157 contributors in a single release cut, 3,361 commits consolidated in `v2026.12.21` — a contributor base an order of magnitude larger than peers (QwenPaw and IronClaw show single-digit active contributors per window).
- **Release discipline:** Only project shipping both a stable and a beta in the same window, with explicit rollback-safety tooling (`HEARTBEAT.md` restore, chat preservation).
- **Ecosystem breadth:** Convergence point for iOS, Android, macOS, WhatsApp, Telegram, Slack, A2A protocol, cloud workers, and a plugin catalog — the widest surface area in the cohort.

**Technical approach differences:**
- OpenClaw centers on a **Gateway-centric architecture** where a single event loop owns plugin capture, startup, context reads, and updates. This is the *root of its stability debt* — every peer faces smaller versions of the same pattern (Hermes' NeMo Relay crash-on-load, ZeroClaw's prefix-cache replay), but OpenClaw's scale amplifies it.
- Emphasizes **A2A inter-agent protocol** (see emergent bug #232621) — a differentiator none of the four peers currently emphasize at this depth.

**Community size comparison:**
- Roughly **5–10× the active contributor volume** of Hermes/ZeroClaw, and **>20×** of IronClaw/QwenPaw in the observed window. The tradeoff: maintainer review bandwidth is visibly the bottleneck, with P0 issues open since September (#160959).

---

## 4. Shared Technical Focus Areas

| Theme | Projects Affected | Specific Requirement |
|---|---|---|
| **Session/compression correctness** | Hermes (**dominant theme**, 5 of top-15 issues), OpenClaw (compaction timeouts #197374), ZeroClaw (context-compaction regression #10780) | Correct lock-holder attribution, non-blocking compaction, intent detection robust to quoted tool-result steer markers |
| **Provider-protocol fidelity** | ZeroClaw (#5600 Kimi reasoning_content → 400), IronClaw (#8183 Anthropic OAuth gating), Hermes (#176318 NVIDIA auto-title), QwenPaw (#9377 stale provider pins) | Graceful degradation on provider-specific edge cases; version/marker management as providers tighten client detection |
| **Update-path reliability** | OpenClaw (19-min npm stalls #181662, half-written trees #203897), Hermes (AppImage 203/EXEC loop #176104, slow-machine timeouts), QwenPaw (2.3.0→2.3.1 regressions) | Non-disruptive, resumable, progress-reporting updates; rollback preserving user state |
| **Main-thread / event-loop contention** | OpenClaw (**P0**, #160959, #162211), Hermes (gateway perf PRs #176583–#176585), ZeroClaw (prefix-cache re-prefill #13549) | Off-thread plugin capture, deferred MCP discovery, incremental context reads, cached `/api/status` |
| **State persistence across restarts** | OpenClaw (npm tree corruption #207162, now closed), QwenPaw (#9494 CronJobState not backfilled, #9485 ACP sessions invisible), ZeroClaw (#10673 failed turns not persisted) | Durable, observable, restart-safe session/job state |
| **Cost/quota-aware scheduling** | Hermes (#143109, #127495, #149706 rate-limit cluster), ZeroClaw (#6916 process-memory caps), QwenPaw (#9480 quota blocker) | Reset-aware parking, honor provider-known reset times, hard resource limits |

**Meta-pattern:** all five projects independently surface the same architectural complaint — **the gateway/agent main path is the bottleneck** — with users requesting incremental, off-thread, and resumable processing rather than point patches.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Feature focus** | Full personal-assistant platform (multi-channel, A2A, plugin ecosystem) | Session/compression correctness + desktop polish | Provider compatibility (Anthropic OAuth) | Console UX, model catalog, plugin search | Provider/channel adapters, runtime hardening |
| **Target users** | Power users, multi-device operators, self-hosters | Daily-driver desktop users, multi-provider users | Claude Pro/Max subscribers | IM-channel + Console users (Feishu/DingTalk) | Operator/CLI users, security-conscious deployers |
| **Architecture** | Gateway-centric, single event loop, SQLite state | Desktop (Electron) + gateway, NeMo Relay, TTS/wake | Lean provider adapter layer | Console (React/markdown) + agent runtime | Rust binary, WASM runtime, channel doctor |
| **Release cadence** | Fast stable + beta stream | Canary-heavy, no stable cut today | Dormant | Post-release patches (`v2.3.1.post1`) | None today; gated on binary size |
| **Distinctive trait** | Scale + A2A protocol | Compression risk concentration | Single-provider focus | Healthiest merge discipline | Security/supply-chain rigor (RUSTSEC gating) |
| **Primary risk** | Stability debt at scale | P1 triage lag | Single unacknowledged outage | Console regression cluster | Review-queue stagnation |

**Notable:** ZeroClaw is the only project with a **hard release gate tied to binary size (<64 MiB)** — an unusual production-discipline signal absent from peers. QwenPaw is the only project where **first-time contributors landed multiple same-day fix PRs**, indicating an open on-ramp.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — High-velocity, high-throughput:** **OpenClaw**. Rapid iteration, but stability debt accumulating faster than P0s clear. Risk: scaling pain.
- **Tier 2 — High-velocity, stabilizing:** **Hermes Agent**, **ZeroClaw**. Both exhibit strong intake with lagging triage — a *maturity inflection point*. Hermes looks like it is *stabilizing after a feature push*; ZeroClaw looks like it is *hardening before a 0.9.2 release*.
- **Tier 3 — Steady, post-release:** **QwenPaw**. Best merge/close throughput relative to intake; focused regression-fixing after v2.3.1.
- **Tier 4 — Quiet/dormant:** **IronClaw**. Single-issue window; project health hinges entirely on maintaining a critical external-integration fix.

**Rapidly iterating:** OpenClaw, Hermes, ZeroClaw (all shipping multiple in-flight fix PRs daily).
**Stabilizing:** QwenPaw (post-release cleanup), OpenClaw's *rollback tooling* (beta clearly targets upgrade pain).
**At risk of stagnation:** IronClaw (no maintainer response to #8183 within 24h), ZeroClaw's 49-deep PR queue.

**Momentum signal:** Same-day community fix PRs for A2A bug (OpenClaw #232621→#233122), Latex currency bug (QwenPaw #9487/#9488), and P1 compression fixes (Hermes #176507) indicate **responsive, technically deep contributors** across the ecosystem — a strong leading indicator that these projects are not at risk of abandonment.

---

## 7. Trend Signals (Industry Implications)

1. **The gateway event loop is the ecosystem's shared architectural debt.** Every project independently hits main-thread blocking on plugin capture, startup, or session replay. **Value for developers:** *incremental, off-thread, resumable gateway designs are the highest-leverage architectural investment* — a design that ships here benefits every downstream feature (updates, context reads, plugin loads).

2. **Update reliability is the top *operational* grievance — not missing features.** 19-minute Gateway stalls, half-written npm trees, AppImage 203/EXEC loops, and slow-machine update lockouts recur across OpenClaw and Hermes. **Value:** *atomic, resumable, rollback-safe update pipelines with preserved user state* (OpenClaw's `v2026.12.24-beta.1` rollback is the template) are becoming table stakes.

3. **Compression/session-state correctness is the highest-risk subsystem.** Hermes' top-5 issues, ZeroClaw's #10780, and OpenClaw's #197374 all touch compaction. **Value:** *compaction must be non-blocking, lock-attributed, and intent-safe* (the steer-marker promotion in Hermes #161043 is security-adjacent). Treat compaction like a transaction log, not best-effort cleanup.

4. **Provider-protocol fidelity is a moving target requiring a strategy, not a patch.** Anthropic's Agent SDK marker gating (IronClaw #8183), Kimi reasoning_content (ZeroClaw #5600), and NVIDIA reasoning-off rejection (Hermes #176318) show providers actively gating clients. **Value:** *build a provider-compatibility layer with version detection and config flags* so future gating changes don't require full releases — a maintenance-fix pattern that will repeat.

5. **Cost/quota-aware scheduling is emerging as a first-class feature.** Three independent Hermes reports (#143109, #127495, #149706) plus ZeroClaw's memory caps (#6916) and QwenPaw's quota blocker (#9480) converge on **unattended resilience**: reset-aware parking, opt-in fallback on 402, hard resource limits. **Value:** *quota/resource awareness in the scheduler* is a candidate for a coherent v1.2-class feature across providers.

6. **Small-host and cross-platform users are underserved.** Raspberry Pi onboarding timeouts, Bazzite/Silverblue symlink lockouts, Windows 11 misdetection, and Android notification routing appear repeatedly. **Value:** *first-run E2E coverage across platforms* (ZeroClaw explicitly flags this gap, #8766) is an under-invested area with direct retention impact.

7. **State persistence across restarts is a trust prerequisite.** CronJobState non-backfill (QwenPaw #9494), lost failed ACP turns (ZeroClaw #10673), vanished persisted messages (Hermes #176571), and SQLite WAL corruption (OpenClaw #207162) show users lose work in ways that erode confidence. **Value:** *durable, observable, restart-safe state with explicit recovery paths* is the foundation for long-session reliability — the trust differentiator of 2027.

8. **Security/supply-chain hygiene is becoming a release gate, not a postscript.** ZeroClaw's RUSTSEC advisory failures (#13586, #13509), OpenClaw's security-review-required PRs, and QwenPaw's `shlex` bypass fix (#9492) signal that **automated advisory scanning + `rm` wrapper coverage** are now reviewed as release blockers. **Value:** *integrate advisory scans into CI gates early* — projects that defer this accrue compounding debt.

---

**Bottom line for technical decision-makers:** the ecosystem is past the "can it work" phase and deep into the "does it work reliably at scale" phase. The winners over the next two quarters will be projects that treat **gateway lifecycle, compaction correctness, and update reliability** as first-class architectural concerns — and that invest in **triage bandwidth** to match their contributor intake. OpenClaw leads on scale but carries the largest stability debt; QwenPaw leads on disciplined stabilization; IronClaw is the fragility outlier warranting immediate attention.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-26 | **Repo:** [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** with 50 issues and 50 PRs updated in the last 24 hours, though the issue side is entirely still open (0 closed) — a signal that triage throughput is lagging behind intake. The project shipped a new canary build (`v1.1.1+canary.20261225T064627Z`) and merged/closed 3 PRs, one of which (`#158551`) was a long-running fix. Activity is dominated by **quality-of-life and stability work**: two P1 fixes are in flight (`#176507` compression reset, `#176510` gateway crash-on-module-load, `#176579` wake-word crash loop), suggesting a focused push on crash resilience and session preservation. Community attention is heavily concentrated on **compression/session-state correctness** and **desktop UI polish**, with a notable number of AI-authored bug reports signaling a technically engaged user base. Overall health is strong on contribution volume, but the growing open-issue backlog (with several issues dating back to September/October) warrants maintainer attention.

---

## 2. Releases

**New release:** `canary.20261225T064627Z-v1.1.1` ([release page](https://github.com/NousResearch/hermes-agent/releases))

- **Type:** Canary pre-release (not stable) — built on the v1.1.1 line.
- **Highlights (from release body):** Hermes Desktop downloads now published across OS/architecture matrix, including macOS Apple Silicon (M-series) DMG.
- **Breaking changes:** None documented in the release notes.
- **Migration notes:** None documented; canary channel users should expect churn between canaries.

> Note: The release body is truncated in the source data, so full changelog details are not available. No stable-channel release was cut today.

---

## 3. Project Progress

**Merged / closed PRs today (3 total):**

| PR | Status | Area | Summary |
|---|---|---|---|
| [#158551](https://github.com/NousResearch/hermes-agent/pull/158551) | CLOSED | Skills / Tools (P2) | **fix(skills): a rolled-back skill batch keeps symlinks as links** — previously a multi-step skill edit failure restored linked files as frozen copies, cutting them off from shared reference folders. Now symlinks survive rollback. |
| [#176576](https://github.com/NousResearch/hermes-agent/pull/176576) | CLOSED | Desktop (P2) | **fix(desktop): open after an AppImage update on a slow Linux computer** — raises the post-update "Check chats" timeout from 15 s to 5 min and adds a "Try again" path instead of only "Quit". Addresses a class of slow-machine update lockouts. |
| *(third item not visible in the top-20 excerpt)* | — | — | — |

**Notable in-flight fixes (open, P1/P2, ci-reviewed):**
- [#176507](https://github.com/NousResearch/hermes-agent/pull/176507) — short model outage no longer resets a long chat (compression/session loss).
- [#176510](https://github.com/NousResearch/hermes-agent/pull/176510) — gateway keeps running when the bundled NeMo Relay module crashes on load (regression since v1.1.0).
- [#176579](https://github.com/NousResearch/hermes-agent/pull/176579) — missing/broken wake-word file no longer crash-loops Hermes on Desktop connect.
- [#176575](https://github.com/NousResearch/hermes-agent/pull/176575) — removes hidden "Continue now" auto-answer when the agent asks the user for approval (salvage of #128989).
- [#176574](https://github.com/NousResearch/hermes-agent/pull/176574) — ACP streamed reply no longer duplicated when settled text carries the runtime footer.

**Performance track:** A batch of P3 gateway perf PRs from `mxraw` ([#176583](https://github.com/NousResearch/hermes-agent/pull/176583), [#176584](https://github.com/NousResearch/hermes-agent/pull/176584), [#176585](https://github.com/NousResearch/hermes-agent/pull/176585)) and [#176083](https://github.com/NousResearch/hermes-agent/pull/176083) target idle-watcher scans, uvloop adoption, fsync skipping on regenerable writes, and `/api/status` probe caching — a coherent efficiency push.

---

## 4. Community Hot Topics

**Most active issues (by comment count):**

1. **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894) — 17 comments** | P1 | CLI / profiles / plugins
   *Secondary profile plugin host cannot import dependencies* — `PluginHost._env()` drops PM runtime site-packages from child `PYTHONPATH`, causing HTTP 502 on every dashboard request for a non-launch profile. **Underlying need:** reliable multi-profile isolation; profile-scoped dependency resolution is a recurring theme.

2. **[#143109](https://github.com/NousResearch/hermes-agent/issues/143109) — 7 comments** | P2 | Kanban / cron / rate limits
   *Rate-limited kanban tasks retry every 5 minutes instead of waiting for known reset time.* **Underlying need:** cost/quota-aware scheduling — the dispatcher ignores the reset the worker already knows.

3. **[#176318](https://github.com/NousResearch/hermes-agent/issues/176318) — 6 comments** | P3 | Agent / NVIDIA provider
   *Auto-title fails 100% on NVIDIA integrate API* — reasoning-off param rejected as misleading 422 "content safety screening"; no retry without reasoning. **Underlying need:** provider-specific graceful degradation for auxiliary calls.

4. **[#175771](https://github.com/NousResearch/hermes-agent/issues/175771) — 5 comments** | P2 | Compression
   *Prepared-compaction deferral ends a fitting turn as "compression lock held by another path (holder=unconfirmed)."* Introduced by #175249. **Underlying need:** correct lock-holder attribution and non-blocking compaction coordination.

5. **[#161043](https://github.com/NousResearch/hermes-agent/issues/161043) — 4 comments, 1 👍** | P2 | Compression / security
   *Compaction promotes a steer marker quoted in a tool result to the latest user request* — a `role=tool` row can be miscounted as intent-bearing. **Underlying need:** robust intent detection during compaction (safety-relevant).

**Analysis:** The community's dominant concern is **session/compression correctness** — five of the top ~15 issues touch compaction, context windows, or transcript persistence. This aligns with the P1 fix in flight ([#176507](https://github.com/NousResearch/hermes-agent/pull/176507)), indicating maintainers are responsive to the highest-signal topic.

---

## 5. Bugs & Stability

Ranked by severity (fix PR status noted):

| Severity | Issue | Area | Fix PR? |
|---|---|---|---|
| **P1** | [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) — Secondary profile plugin host 502 (ModuleNotFoundError) | CLI/profiles | No — needs maintainer attention (17 comments) |
| **P1** | [#176104](https://github.com/NousResearch/hermes-agent/issues/176104) — Linux AppImage update leaves gateway in 203/EXEC loop when `/home` is a symlink (Bazzite/Silverblue) | Install/update | No |
| **P2** | [#176507](https://github.com/NousResearch/hermes-agent/pull/176507) — Short model outage resets a long chat (regression) | Compression | **Yes (P1 fix PR open)** |
| **P2** | [#176510](https://github.com/NousResearch/hermes-agent/pull/176510) — Gateway dies if NeMo Relay crashes on load (regression since v1.1.0) | Gateway | **Yes (open)** |
| **P2** | [#176579](https://github.com/NousResearch/hermes-agent/pull/176579) — Missing wake-word file crash-loops Hermes | TTS/wake | **Yes (open)** |
| **P2** | [#176571](https://github.com/NousResearch/hermes-agent/issues/176571) — Desktop transcript loses persisted messages after repeated compression (`active=0` rows, not restored on restart) | Desktop/sessions | No |
| **P2** | [#175771](https://github.com/NousResearch/hermes-agent/issues/175771) — Compression deferral misreports "lock held by another path" | Compression | No |
| **P2** | [#161043](https://github.com/NousResearch/hermes-agent/issues/161043) — Compaction promotes quoted steer marker to user request | Compression/security | No |
| **P2** | [#175598](https://github.com/NousResearch/hermes-agent/issues/175598) — Desktop shows 900K vs saved 872K context window for idle Codex chat | Sessions | No |
| **P2** | [#176318](https://github.com/NousResearch/hermes-agent/issues/176318) — Auto-title fails 100% on NVIDIA provider | Agent/provider | No |
| **P2** | [#175770](https://github.com/NousResearch/hermes-agent/issues/175770) — Desktop preview browser tab returns empty after bot chat leaves front (v1.1.0) | Desktop browser | No |
| **P2** | [#175841](https://github.com/NousResearch/hermes-agent/issues/175841) — Group Chat workspace picker silently changes a private Bot Chat's working dir | Desktop | No |
| **P3** | [#176385](https://github.com/NousResearch/hermes-agent/issues/176385) — Window buttons cover panel buttons when right column minimized (Windows redesign) | Desktop shell | No |

**Regression watch:** Two clear regressions are traced to recent releases — #176571/#175771 (post-2026-12-23 update including #175249) and #176510 (since v1.1.0). Both have or are adjacent to fix PRs. The **compression/session cluster is the most concerning stability area** in aggregate.

---

## 6. Feature Requests & Roadmap Signals

**Top user-requested features (all P3, desktop-heavy):**

- [#149706](https://github.com/NousResearch/hermes-agent/issues/149706) — **Opt-in fallback on Nous usage-window 402 for cron/one-shot runs, incl. reset-aware parking.** Strong roadmap candidate; directly complements the recurring rate-limit/reset issues (#143109, #127495) and could ship as a coherent "unattended resilience" feature.
- [#176088](https://github.com/NousResearch/hermes-agent/issues/176088) — **Separate "Computer use" bridge from the Electron app** so CLI/webapp can use it too. Architecturally significant; likely a v1.2+ item.
- [#175815](https://github.com/NousResearch/hermes-agent/issues/175815) — **Obsidian-style inline editing for `@url:` chips** (currently non-editable, blocks intranet URLs). Small but high-texture UX win; plausible near-term.
- [#175751](https://github.com/NousResearch/hermes-agent/issues/175751) — **Per-chat notification mute** in Desktop.
- [#175804](https://github.com/NousResearch/hermes-agent/issues/175804) — **Background prefetch of git update objects** to shorten blocking update windows.
- [#176068](https://github.com/NousResearch/hermes-agent/issues/176068) — **Portal layout: persistent chat tab strip.**
- [#175776](https://github.com/NousResearch/hermes-agent/issues/175776) — **Upgrade Electron to 45** to fix Wayland touchpad scrolling.
- [#176090](https://github.com/NousResearch/hermes-agent/issues/176090) — **Plugin SDK: `host.openSession` should focus a pending approval card.**
- [#176068](https://github.com/NousResearch/hermes-agent/issues/176068), [#175849](https://github.com/NousResearch/hermes-agent/issues/175849), [#175902](https://github.com/NousResearch/hermes-agent/issues/175902) — additional Desktop settings/a11y toggles (voice-ack mute, background opacity slider, tab visibility).

**Prediction:** The rate-limit/reset-aware fallback cluster (#149706, #143109, #127495) is the most likely candidate for the **next minor (v1.2)** milestone given three independent reports and clear cross-provider value. Desktop UX toggles will likely land incrementally in canary.

**Plugin ecosystem momentum:** Multiple plugin-catalog PRs today ([#176587](https://github.com/NousResearch/hermes-agent/pull/176587) now-running, [#176577](https://github.com/NousResearch/hermes-agent/pull/176577) gpu-dictation, [#176555](https://github.com/NousResearch/hermes-agent/pull/176555) argos 1.3.0) — the third-party catalog is actively growing.

---

## 7. User Feedback Summary

**Pain points (verbatim themes):**

- **Data loss / session reset is the loudest complaint.** Users report entire work histories vanishing (#176571, ~2h of heavy tool use), chats becoming empty sessions during model outages (#176507), and context-window denominators changing unexpectedly (#175598). *"The titled chat vanished from the list."*
- **Multi-profile and update reliability friction.** Secondary profiles break on macOS after `hermes update` (#174894); AppImage updates loop on symlinked `/home` (#176104) and time out on slow machines (#176576, now fixed).
- **Compaction misbehavior erodes trust.** "Compression lock held by another path" mid-turn (#175771) and a security-adjacent steer-marker promotion (#161043) suggest compaction is the highest-risk subsystem.
- **Desktop polish requests dominate feature asks** — notifications, tabs, headings color, background opacity, preview browser behavior — indicating a maturing, daily-driver user base focused on ergonomics rather than core capability.
- **Provider edge cases:** NVIDIA auto-title failure (#176318) and Codex approval-continuation semantics (#128987, [#176575](https://github.com/NousResearch/hermes-agent/pull/176575)) show users pushing Hermes across many providers and hitting provider-specific gaps.

**Satisfaction signals:** High willingness to file detailed, diagnostic-rich reports (several include logs, diagnostics bundles, and even AI-authored root-cause analyses). The community is engaged and technically sophisticated — a strong health indicator.

**Dissatisfaction signals:** Repeated compression/session bugs and slow triage on P1s (#174894 open since 2026-12-22) risk eroding confidence in long-session reliability.

---

## 8. Backlog Watch

Long-unanswered or high-importance items needing maintainer attention:

| Age | Item | Severity | Concern |
|---|---|---|---|
| ~3 months (2026-09-03) | [#101868](https://github.com/NousResearch/hermes-agent/issues/101868) — intent-ack substring matching discards complete gateway replies | P2 | Silent reply loss; `read` as a bare action marker is fragile |
| ~3 months (2026-09-29) | [#127495](https://github.com/NousResearch/hermes-agent/issues/127495) — kanban fixed 300s cooldown ignores provider reset (4-day wall re-spawns every ~6 min) | P3 | Cost/quota waste; `needs-decision` tag |
| ~3 months (2026-09-30) | [#128987](https://github.com/NousResearch/hermes-agent/issues/128987) — Codex continuation treats approval request as permission to run tools | P3 | Session-state/consent correctness; partially addressed by PR [#176575](https://github.com/NousResearch/hermes-agent/pull/176575) |
| ~2 months (2026-10-01) | [#129819](https://github.com/NousResearch/hermes-agent/issues/129819) — wake word always starts voice in leftmost chat | P3 | Clear repro, low effort |
| ~2 months (2026-10-22) | [#143109](https://github.com/NousResearch/hermes-agent/issues/143109) — rate-limited retry ignores reset | P2 | Duplicate of #127495; consolidate |
| ~7 weeks (2026-11-05) | [#149706](https://github.com/NousResearch/hermes-agent/issues/149706) — opt-in fallback on Nous 402 + reset-aware parking | P2 | High-value feature tied to the rate-limit cluster |
| **P1, 4 days** | [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) — secondary profile plugin 502 | **P1** | 17 comments, no fix PR — **priority escalation recommended** |
| **P1, 1 day** | [#176104](https://github.com/NousResearch/hermes-agent/issues/176104) — AppImage update 203/EXEC loop | **P1** | No fix PR; affects Bazzite/Silverblue users |
| ~9 weeks (2026-10-05) | PR [#133260](https://github.com/NousResearch/hermes-agent/pull/133260) — test-only TypeScript launcher reproducer | P3, `needs-decision` | Draft test reproducer stalled; may need decision to merge or close |

**Recommendation:** Consolidate the three rate-limit issues (#143109, #127495, #149706) into a single tracking epic, and escalate the two open **P1** issues (#174894, #176104) which currently have no attached fix PRs.

---

*Digest generated from GitHub activity data for 2026-12-26. Issue/PR counts reflect items updated in the preceding 24 hours; the top-30/top-20 excerpts may omit lower-comment items.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-26

## 1. Today's Overview

IronClaw's activity over the past 24 hours is minimal: a single open issue was updated, with no pull requests, merges, or releases. The one active item is a **high-severity integration break** where Anthropic appears to have started gating OAuth-token-based subscription requests (Claude Pro/Max) behind an Agent SDK marker block, causing all requests from IronClaw's `anthropic_oauth` path to fail with a misleading 429. No maintainer response or fix PR has been posted yet, and the issue has zero comments or reactions. Overall project health is **stable but quiet**, with the immediate risk concentrated in a single external-dependency regression rather than internal instability.

## 2. Releases

No new releases in the last 24 hours.

## 3. Project Progress

No pull requests were merged, closed, or updated today. There is no measurable code-level progress to report for this window.

## 4. Community Hot Topics

Only one item saw activity in the last 24h:

- **[Issue #8183](https://github.com/nearai/ironclaw/issues/8183)** — *anthropic_oauth: all subscription requests now 429 — Anthropic gates OAuth tokens behind the Agent SDK marker system block* (OPEN, 0 comments, 0 👍, created & updated 2026-12-25 by `digit1024`)

Although it has no comments or reactions yet, it is effectively the community's sole hot topic by default. **Underlying need:** users relying on Claude Pro/Max OAuth subscriptions (rather than API keys) need IronClaw to remain a compliant, unrecognized-as-non-SDK client. The reporter has already identified the likely fix — prepending the Agent SDK marker as the first `system` block — which lowers the barrier for a quick maintainer patch but also raises questions about long-term API-compatibility strategy and whether IronClaw should track Anthropic's client-detection conventions.

## 5. Bugs & Stability

| Severity | Item | Status | Fix PR? |
|---|---|---|---|
| **Critical** | [#8183](https://github.com/nearai/ironclaw/issues/8183) — All `anthropic_oauth` subscription requests return a fake 429; Anthropic rejects OAuth-token Messages calls unless the first `system` block carries the Agent SDK marker. Reported to have started ~Dec 23, 2026. | OPEN, no comments | No |

This is a **complete functional outage for OAuth/subscription-based Anthropic users** — not an intermittent failure — and the 429 status is misleading, which will likely generate confusion and duplicate reports if not triaged quickly. No regressions were reported in any other provider or code path today.

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed today. However, #8183 implies a roadmap-relevant need: **provider-compatibility hardening**. If the reported cause is accurate, the next patch release will likely need (a) the Agent SDK marker block prepended to the `system` payload, and (b) possibly a version-detection or config flag so future Anthropic gating changes can be handled without a full release. This is a maintenance fix rather than a new capability.

## 7. User Feedback Summary

- **Pain point:** OAuth-based Anthropic subscription users are fully blocked from using IronClaw for Messages requests as of ~Dec 23, 2026.
- **User competence/satisfaction signal:** The reporter (`digit1024`) provided a precise root-cause analysis and a concrete fix direction, suggesting an experienced user rather than a casual one — a positive sign for issue quality, but also a signal that sophisticated users are hitting provider-side policy friction.
- **Dissatisfaction driver:** The failure mode is a **fake 429** (rate-limit lookalike), which misattributes the cause and could waste user time on retry/backoff logic. No expressions of broader dissatisfaction with IronClaw itself were recorded today.

## 8. Backlog Watch

With only one issue touched in the last 24 hours and no PRs, there are no long-unanswered items visible in today's data. The item to watch is:

- **[#8183](https://github.com/nearai/ironclaw/issues/8183)** — currently <24h old, but with **zero maintainer acknowledgment** despite being a critical, fully-blocking regression. If it remains unanswered beyond 24–48 hours, it should be escalated, as affected users have no workaround other than switching auth methods.

---

**Health assessment:** Quiet day, low throughput, but the single active item is a critical external-integration break with a known fix path. The project's near-term health depends on how fast maintainers acknowledge and patch #8183; no internal stability or backlog concerns are visible in this window.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-26

---

## 1. Today's Overview

QwenPaw is in a **steady post-release stabilization phase** following the publication of **v2.3.1.post1** on 2026-12-25. Activity is **high but healthy**: 15 issues and 32 PRs were touched in the last 24 h, with 5 issues closed and 7 PRs merged/closed — a strong throughput signal. However, the *type* of activity is notable: the overwhelming majority of issues and PRs are **bug fixes and regression patches**, with very few new feature landing this period. A significant share of today's reports trace back to the **Console markdown rendering pipeline** (currency/LaTeX misparse, single-tilde strikethrough) and **model/session management** (stale overrides, `/model` scope), both of which now have community fix PRs in flight. One open issue (`MODEL_QUOTA_EXCEEDED`) flags a possible quota enforcement problem that blocks a user outright and warrants triage. Overall project health is **good** — a responsive community, first-time contributors active, and same-day fix PRs being opened — but the concentration of Console regressions suggests the recent UI refresh needs a harden pass.

---

## 2. Releases

### v2.3.1.post1 (Post-release, published 2026-12-25)

A **post-release** patch following v2.3.1, containing a small set of collected changes:

- **feat(creator):** release 2.1.0 with video replica and gateway media — [PR #9192](https://github.com/agentscope-ai/QwenPaw/pull/9192) (by @xuanrui-L)
- **fix(crons):** compare repeat deadlines across timezones — [PR #9245](https://github.com/agentscope-ai/QwenPaw/pull/9245) (by @zhaozhuang521), addressing issue [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188)
- Additional `fix(e…` entries truncated in the visible changelog.

**Breaking changes:** None identified in the visible changelog for a `.post1` patch.  
**Migration notes:** The post-release is drop-in over v2.3.1; no migration steps noted. A **Release Duty installation verification ticket is open** — [#9483](https://github.com/agentscope-ai/QwenPaw/issues/9483) (deadline 2026-12-25 09:00 UTC) — but note the verification was opened *today* with the deadline already past, so post-release install verification status should be confirmed.

---

## 3. Project Progress

### Merged / Closed PRs (7 total; notable ones visible)

| PR | Type | Summary | Link |
|---|---|---|---|
| #9487 | fix(console) | Stop parsing currency amounts as LaTeX math (`$5 a month, or $50 a year` was rendered as a KaTeX formula). Root cause: `@ant-design/x-markdown` 2.9.0 inline math tokenizer. | [PR #9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) |
| #9488 | fix(console) | Alternative/duplicate fix for the same dollar-amount LaTeX issue. | [PR #9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) |
| #9389 | fix(models) | `[Under Review]` — **let blocked conversations inherit the agent default**; adds `/model inherit` as an explicit recovery command for conversations pinned to a disabled provider. Addresses #9377. | [PR #9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) |
| #9158 | feat(providers) | Add `qwen4-max` to the packaged DashScope catalog with thinking-intensity control. Closed as **superseded by #9398**. | [PR #9158](https://github.com/agentscope-ai/QwenPaw/pull/9158) |

### Issues closed today (5)

- **[#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484)** — Console shows text between two dollar amounts as math formula (fixed by #9487/#9488).
- **[#8891](https://github.com/agentscope-ai/QwenPaw/issues/8891)** — Built-in providers' context table lacks `glm-5.3`/`5.4`; `catalog_only` providers never fetch context metadata → fall back to 128k default.
- **[#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481)** — Console web UI randomly auto-refreshes on send/stream.
- **[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100)** — `send_file_to_user` fails on Windows (`\\?\` prefix corrupted to `/?/`; staging directory passed instead of file, error reported to model as success).
- **[#8949](https://github.com/agentscope-ai/QwenPaw/issues/8949)** — After 2.3.0-post1 upgrade, frontend doesn't continuously show latest task execution status (spinner hangs; must refresh to see result).

**Net assessment:** Today favored **fixing regressions** more than landing new capability. Two large PRs are still open and clearly progressing toward merge (see §8): **#9286** (unified session messaging/steering) and **#9444** (plugin web-search providers).

---

## 4. Community Hot Topics

Ranked by comment activity / visibility within the 24h window:

1. **[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) (5 comments, OPEN)** — *Stale session-level model override (disabled provider) bricks the conversation.* A conversation's saved `meta.runtime_context.model` is treated as a strict override; if that provider is disabled/removed or the model deleted, the conversation cannot proceed without manual reselection in Console. **Underlying need:** users want *graceful degradation / auto-fallback* and a recovery path, especially in IM channels where Console isn't available. A fix PR (**#9389**, `/model inherit`) is tied to this.

2. **[#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484) (4 comments, CLOSED)** — Currency amounts parsed as LaTeX math. High-impact visual bug in chat replies; two parallel fix PRs (#9487, #9488) were submitted within hours. **Underlying need:** correct markdown escaping for currency in agent output.

3. **[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) (3 comments, OPEN)** — *`CronJobState` (`last_run_at/last_status/last_error`) lives only in memory and is not backfilled on startup*, so after restart every job reads "never ran." **Underlying need:** persistence and observability of scheduled-job state across restarts.

4. **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) (3 comments, OPEN)** — OS version detection logic: Windows 11 keeps NT `10.0` and is distinguished by `build >= 22000`, but Python 3.11's `platform.release()` maps `(10,0)` to `"10"`. A **matching fix PR is open**: [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482).

5. **[#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481) (3 comments, CLOSED)** — Console auto-refresh during streaming.

6. **[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) (3 comments, CLOSED)** — Windows `send_file_to_user` extended-length path corruption.

**Interpretation:** The community's attention is concentrated on **reliability of state and rendering** — session model pins, job state, markdown/LaTeX correctness — rather than new features. Comment volumes are modest (1–5 per issue), indicating a **small but engaged contributor base** responding quickly rather than a mass-report flood.

---

## 5. Bugs & Stability

Ranked by severity (recency + user impact):

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| **Critical** | **[#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480)** `MODEL_QUOTA_EXCEEDED` — user reports it happens *every time* and blocks all QwenPaw usage. Minimal report detail; needs triage. | OPEN | None |
| **High** | **[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — Stale session-level model override bricks conversation; requires Console model reselect to recover. | OPEN | **[#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389)** (open, Under Review) |
| **High** | **[#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)** — `/model` in channels cannot switch a pinned session-level model (only mutates agent default); when the pinned model fails, users *cannot self-recover through the channel*. | OPEN (since 2026-11-13) | **[#8939](https://github.com/agentscope-ai/QwenPaw/pull/8939)** (open) |
| **Medium** | **[#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489)** — Console composer clears late (~0.5–1 s) after send; a second click hits **Stop** → accidental interruption. Regression vs 2.3.0. | OPEN | **[#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490)** (open) |
| **Medium** | **[#9465](https://github.com/agentscope-ai/QwenPaw/issues/9465)** — Single `~` treated as strikethrough delimiter; numeric ranges (`600~1500 t/s`) struck through and tildes swallowed. Reproduces on latest 2.3.1. | OPEN | **[#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495)** (open, first-time contributor) |
| **Medium** | **[#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485)** — ACP server sessions not registered in `chats.json` → invisible in Web Console chat list | OPEN | **[#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491)** (open, first-time contributor) |
| **Medium** | **[#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)** — `decision_compact_config` never folds: ReMe question phrasing causes decision model to answer `keep` for all evidence, so `changed=False` every time | OPEN | None |
| **Low-Med** | **[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)** — CronJobState not backfilled on restart | OPEN | None |
| **Low** | **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)** — Windows 11 misdetection on Python 3.11 | OPEN | **[#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482)** (open) |

**Notable security-adjacent fixes proposed today:**
- **[#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492)** (first-time contributor) — `shlex`-based `rm` target extraction misses **`bash -c "rm -rf …"` wrappers** and quoted/multiline targets — a safety-check bypass worth prioritizing.
- **[#9493](https://github.com/agentscope-ai/QwenPaw/pull/9493)** — `exempt_file_extensions` pruning doesn't work on real AgentScope 2.0 `ToolCallBlock` objects (serialized `input` vs attribute access).

**Pattern:** The Console UI refresh (2.3.0 → 2.3.1) introduced a **cluster of regressions** — Latex currency parsing, single-tilde `del`, late composer clear, auto-refresh, and a prior stale-status bug (#8949) — all now closed/fixed or with fix PRs. This is the main stability debt to track.

---

## 6. Feature Requests & Roadmap Signals

| Signal | Source | Likely next-version relevance |
|---|---|---|
| **Plugin-based Web Search providers** — third-party search backends via public SDK, preserving `web_search` tool interface; discover/configure/switch built-in vs plugin | **[PR #9444](https://github.com/agentscope-ai/QwenPaw/pull/9444)** (size/XXXL) | High — large architectural feature, likely a headline of next minor |
| **Unified session messaging, steering & execution control** across Console, channels, background tasks | **[PR #9286](https://github.com/agentscope-ai/QwenPaw/pull/9286)** (size/XXXL) | High — cross-cutting UX feature |
| **Switch between QwenPaw and Codex in the same chat** (per-chat, self-contained draft) | **[PR #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)** (size/XXXL) | Medium-High — multi-agent interop, draft |
| **Opt-in unified chat with run recovery and per-chat tool isolation** in Console (legacy remains default) | **[PR #9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)** (size/XXXL) | Medium-High |
| **Theme tokens: shape, depth, focus** for plugins (extends #8787's 31 colour roles) | **[PR #9474](https://github.com/agentscope-ai/QwenPaw/pull/9474)** | Medium — plugin ecosystem maturity |
| **Declare live-verified thinking controls for Aliyun catalog models** (`qwen4-max`) | **[PR #9486](https://github.com/agentscope-ai/QwenPaw/pull/9486)** | Medium — model catalog upkeep |
| **Skill pool sorting** (name or last update, remembered, filter-aware) | **[PR #9429](https://github.com/agentscope-ai/QwenPaw/pull/9429)** | Low-Med |
| **Persist rotated MCP OAuth refresh tokens** | **[PR #8828](https://github.com/agentscope-ai/QwenPaw/pull/8828)** (since 2026-11-20) | Medium — MCP reliability |

**Prediction:** The **most likely to land in the next minor** are the model-catalog/thinking-control declarations (#9486), skill sorting (#9429), and the model-recovery chain (#9389 + #8939). The XXXL features (#9286, #9444, #9425, #9165) are longer-horizon and probably target a **2.4.x** series.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**

- **Unrecoverable states** — The dominant theme across #9377, #8725, #9489 is *being trapped*: a pinned model that becomes invalid cannot be switched from IM channels; a late-clearing composer risks accidental Stop; stale overrides "brick" conversations. Users explicitly describe needing to go to Console or refresh manually to recover.
- **Console rendering correctness** — Two independent markdown bugs (#9484 currency-as-LaTeX, #9465 tilde-strikethrough) broke ordinary chat replies (pricing comparisons, numeric ranges). Users re-verified on the latest release and reported "still reproduces," signaling frustration with post-release fix velocity.
- **Trust in tool results** — #9100 describes a file-send error **reported to the model as success** while the turn dies — a correctness/safety concern, not just a crash.
- **Hard blocker** — #9480 (`MODEL_QUOTA_EXCEEDED`) is a blunt "can't use QwenPaw at all" report with no detail; reflects a user who hit a wall and had nowhere to turn.

**Satisfaction / positive signals:**

- Same-day **parallel community PRs** for the Latex bug (#9487, #9488) and rapid first-time-contributor PRs (#9491, #9492, #9495) show a community willing to fix what they report.
- Detailed, high-quality bug reports with version numbers, reproduction steps, and even live probe data (e.g., #9496's three-round evidence table, #9160's Windows build-number explanation) indicate **technically sophisticated users** invested in the project's success.
- Feature PRs like #9165 (QwenPaw ↔ Codex switching) and #9444 (plugin search) come from users pushing the product toward **extensibility and multi-agent workflows** — a sign of ambition rather than churn.

**Overall:** Satisfaction is **moderately positive but strained by regressions** introduced in the 2.3.x Console refresh. The recovery promise is strong (fast fix PRs); the risk is user fatigue if the Console bugs keep recurring in point releases.

---

## 8. Backlog Watch

Important items with **no fix PR or long dwell time** needing maintainer attention:

1. **[#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)** — *Channel `/model` cannot switch session-pinned model; recovery impossible when pinned model fails.* **Open since 2026-11-13 (43 days)**, only 1 comment. Fix PR **#8939** is also open since 2026-11-26. **Highest-priority stale item** — it's a self-recovery failure in production (Feishu/DingTalk) that compounds with #9377.

2. **[#9160](https://

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-26

## 1. Today's Overview

ZeroClaw shows **very high maintenance activity** with 40 issues and 50 PRs touched in the last 24 hours, but only **1 PR merged/closed** and **3 issues closed**, indicating a large backlog of in-flight work relative to throughput. The project is in a **stabilization and hardening phase**: the bulk of activity centers on bug fixes for provider adapters (OpenAI, OpenRouter, Kimi), channel correctness (Bluesky, Slack, Reddit, iMessage, Email), and runtime/test hardening rather than new feature landings. Notably, **no releases were cut today**, and the release-gate issue [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) flags that the x86_64 Linux binary is only ~0.7 MB under the 64 MiB hard size cap — a looming release blocker. Two unresolved CI advisory-scan failures ([#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586), [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509)) with RUSTSEC advisories add supply-chain risk pressure. Overall health is **active but strained**: strong contributor engagement, but a widening open-PR queue (49 open) and several P1 blockers suggest review bandwidth is the bottleneck.

## 2. Releases

**None.** No new releases in the last 24h.

However, release readiness is at risk:
- [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — x86_64 Linux binary is ~0.7 MB under the 64 MiB hard cap; a decision is needed on raising the limit vs. trimming features. Tagged `release:v0.9.1`.
- [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) — live model switching / settings update on V4 targeted for **v0.9.2** (foundation PR [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) already merged).

## 3. Project Progress

Only **1 PR merged/closed** and **3 issues closed** in the window, so forward progress today was limited:

- **Closed Issue [#10573](https://github.com/zeroclaw-labs/zeroclaw/issues/10573)** — "Bind gateway pairing tokens to roster users for scoped remote principals." Foundation dependencies (#10248, #10259) had landed; the v1 decision (binding pairing tokens to roster users) is now recorded as complete.
- **PR [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)** (referenced in [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)) merged earlier into `master` at `72c6cde54c`, enabling per-turn model switching — a prerequisite for v0.9.2 live-settings work.

The dominant *in-flight* themes (not yet merged) are provider usage-accounting correctness ([#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711), [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710)), channel reply-target correctness ([#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713), [#13702](https://github.com/zeroclaw-labs/zeroclaw/pull/13702)), and memory/config fixes ([#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708), [#13706](https://github.com/zeroclaw-labs/zeroclaw/pull/13706)).

## 4. Community Hot Topics

Ranked by comment count:

1. **[#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) — 16 comments** — Harden runtime-written executable test fixtures under the parallel runtime gate. `priority:p1`, `status:in-progress`. Underlying need: **flaky-test reliability** in multithreaded runtime paths.
2. **[#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) — 13 comments, 👍1** — Preserve Kimi Code `reasoning_content` across streamed tool-call history. `priority:p1`, `risk:high`. Underlying need: **provider-protocol fidelity** for reasoning-capable models; users blocked (S1).
3. **[#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) — 9 comments** — Publish optional `channels-full` prebuilts alongside lean defaults. `status:icebox`. Underlying need: **packaging ergonomics** for channel-heavy users.
4. **[#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — 8 comments** — Release binary size gate. Underlying need: **predictable release policy**.
5. **[#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) — 8 comments** — Reconcile `cargo-audit`/`deny.toml` drift and remediate wasmtime-wasi CVEs. Underlying need: **security hygiene** in the WASM runtime.

The pattern: the community is most engaged on **correctness and supply-chain hardening** rather than net-new features — a sign of a maturing codebase.

## 5. Bugs & Stability

Ranked by severity (S1 = workflow blocked):

| Issue | Severity | Summary | Fix PR? |
|---|---|---|---|
| [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) | S1 | Kimi `reasoning_content` missing in streamed tool-call history → 400 Bad Request | No open PR found |
| [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) | S1 | Telegram channel cannot be configured; `channels doctor` false-negative | No |
| [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) | S1 | Failed ACP turns not persisted on daemon RPC path (ZeroCode Code pane) | No |
| [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) | S1 | Budget-exceeded Code turn loses visible progress after session restore | No |
| [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | S2 | Channel turns re-prefill whole conversation; `[turn-context]` preamble not persisted → prefix-cache divergence | No |
| [#11059](https://github.com/zeroclaw-labs/zeroclaw/issues/11059) | S2 | WhatsApp Web ignores `force_voice` | No |
| [#10626](https://github.com/zeroclaw-labs/zeroclaw/issues/10626) | S2 | TTS reads Markdown/emoji verbatim | No |

**Newest regression today:** [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) (filed 2026-12-21, updated today) — prefix-cache replay divergence on channel sessions, which degrades latency and cost on all channel backends.

**Encouragingly**, several fix PRs landed today targeting adjacent provider/channel bugs: [#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711) and [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710) (OpenAI reasoning-token accounting), [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) (OpenRouter error sanitization), [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) (Bluesky thread root), [#13703](https://github.com/zeroclaw-labs/zeroclaw/pull/13703) (iMessage tapback rows), [#13702](https://github.com/zeroclaw-labs/zeroclaw/pull/13702) (Reddit reply target). This suggests the **channel/provider adapter layer is the current bug hotspot**.

**Security:** Two open CI advisory failures — [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) (9 RUSTSEC advisories) and [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) (3 advisories) — remain unresolved.

## 6. Feature Requests & Roadmap Signals

High-signal feature requests:

- **[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) — Switch agent models and update live settings on V4 (v0.9.2)** — Strong candidate for the next release; foundation already merged.
- **[#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) — Tracker: receiver-discretionary session messaging (RFC #11027)** — Agent-to-agent messaging contract; multi-PR implementation batch.
- **[#9597](https://github.com/zeroclaw-labs/zeroclaw/issues/9597) — Durable, attributable peer-agent turns** — Architecture follow-up; feeds [#12287](https://github.com/zeroclaw-labs/zeroclaw/issues/12287) (bounded relay chains).
- **[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) — Carry channel provenance through runtime admission/steering** — Security/architecture slice of #6971.
- **[#10893](https://github.com/zeroclaw-labs/zeroclaw/issues/10893) — Steer in-flight turn on mid-generation message** — Steering pipeline exists but has no producer; `status:blocked`.
- **[#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) — Process-memory limits on shell/skill subprocess execution** — Real production OOM observed.
- **[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) — Restore proactive token-budget context compaction** — Regression from v0.8.5; `keep_recent`/`collapse_tool_results` are inert.

**Prediction:** v0.9.2 will most likely ship **live model switching ([#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258))** plus accumulated provider/channel fixes. Larger architecture items ([#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119), [#9597](https://github.com/zeroclaw-labs/zeroclaw/issues/9597)) are v0.10+ material. **Goal-mode proposals 4/12 and 5/12** ([#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881), [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)) are long-running stacked drafts to watch.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Onboarding friction:** [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) — Telegram setup produces a config that "looks plausible" but the bot never answers. Root cause traced into first-run E2E coverage gap [#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766).
- **Provider breakage:** [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) — Kimi Code users blocked entirely by reasoning-content mismatch.
- **Cost/latency regression:** [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) — prefix-cache misses re-prefill entire conversations on channels.
- **Resource safety:** [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) — an LLM fallback to `wkhtmltopdf` OOM'd a container; users want hard memory caps.
- **Lost work:** [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) — budget-exceeded turns discard streamed output.

**Satisfaction signals:** Contributors are actively submitting targeted, well-scoped fix PRs (many `size:S`/`size:XS`), indicating the community finds the codebase approachable and maintainers responsive to small fixes. The `quickstart` and `topic:operator-ux` labels show deliberate investment in first-run experience.

## 8. Backlog Watch

Long-open, important items needing maintainer attention:

- **[#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600)** — Open since **2026-04-10** (~8.5 months), S1 blocker, no fix PR. **Highest priority for triage.**
- **[#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505)** — Open since **2026-06-29**, S1, blocks basic Telegram onboarding.
- **[#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519)** — Open since **2026-06-30**, security/CVE remediation, `risk:high`.
- **[#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916)** — Open since **2026-05-25**, production OOM, `status:in-progress` but slow.
- **[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** — Open since **2026-09-11**, context-compaction regression, `status:in-progress`, `risk:high`.
- **[#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) / [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509)** — Automated advisory-scan failures; recurring and unattended.
- **[#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881) / [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)** — Large stacked Goal-mode drafts (`size:XL`) open since **2026-10-19**; risk of bit-rot if not rebased/landed.
- **[#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420)** — Anthropic stored OAuth profiles (`size:XL`, `trusted contributor`), open since **2026-07-26**.

**Maintainer action recommended:** prioritize review of the 49 open PRs (many are small, mergeable fixes) to prevent queue stagnation, and assign owners to the four S1 issues that have lingered for months.

---
*Generated from GitHub activity data for 2026-12-26. All links point to `github.com/zeroclaw-labs/zeroclaw`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*