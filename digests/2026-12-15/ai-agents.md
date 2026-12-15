# OpenClaw Ecosystem Digest 2026-12-15

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-15 15:21 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-15

## 1. Today's Overview

OpenClaw is in a high-throughput maintenance phase, with **500 issues and 500 PRs updated in the last 24 hours** (300 open/active issues, 323 open PRs) — activity that signals a mature, heavily-used project under continuous load. Two releases shipped, including a beta (`v2026.12.15-beta.1`) introducing a Side Chat feature for iPhone and mid-turn ACP corrections. The issue tracker is dominated by **performance and resource-pressure reports on large multi-agent installs** (memory growth, event-loop stalls, SQLite worker exhaustion), several of which are P1/P0 and tied to recent 2026.12.x regressions. Maintainer throughput is healthy — 177 PRs merged/closed and multiple closed bug issues today — but a substantial backlog of P1 bugs still awaits review or product decisions. Overall health: **strong velocity, but stability debt is accumulating around scaling, plugin lifecycle, and update/restart paths.**

---

## 2. Releases

### v2026.12.15-beta.1 (latest)
- **Side Chat on iPhone**: Reply to a saved conversation with a side question without interrupting the running agent (#220405, contributed by @vyctorbrzezowski; related #220404).
- **Mid-turn correction for ACP agents**: A correction sent while an ACP agent is working can now be acted upon mid-run (release note truncated).
- Tags: beta; no migration notes stated in the provided excerpt.

### v2026.12.12 (stable, rolled in this window)
- Large release: **2,017 commits, 1,278 PRs, 200 contributors**.
- Full notes: [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases)

**Caveat for upgraders:** Several open P1s specifically cite 2026.12.10–12.12 behavior (e.g., #219387 lean-profile worker-host replacement, #222853 startup exit at 2026.12.10/12.11, #195298 usage-refresh bursts). Operators on large fleets should treat 2026.12.x as *monitor-before-fleet-rollout* until those are resolved. No explicit breaking changes were declared in the provided data.

---

## 3. Project Progress

Merged/closed in the last 24h include a broad mix of bug fixes and hardening:

- **#193736 (closed)** — File-descriptor warning storm during plugin source materialization.
- **#143752 (closed, P0)** — Interrupted package activation could strand the canonical CLI (crash-loop class).
- **#212259 (closed)** — AgentSelectionRequiredError WARN storm in `agents.ownership: "explicit"` fleets.
- **#222495 (closed)** — CLI `update.run` mis-recorded as `trigger: "api"` + spurious `notice:ack`.
- **#210718 (closed)** — Silent skip of failing `tools.media.models` entries.
- **#119333 (closed)** — Codex `request_user_input` exposed in Default mode but rejected at runtime.
- **#144830 (closed)** — Secret egress proxy TLS trust for self-signed/private upstreams.
- **#188953 (closed)** — `openclaw wiki` ignoring `agents.defaults.systemAgent`.

Notable open PRs advancing today: auth-failure visibility (#223060, #222533), transcript-update backpressure (#220571), memory backfill correctness after Dreaming scans (#223035), scheduled-write idempotency (#223283), update-time install overlap (#223315), and NixOS/no-`/usr/bin` Git wrapper support (#217375).

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|---|---|---|---|
| 1 | [#192547](https://github.com/openclaw/openclaw/issues/192547) — Reduce Gateway startup memory on constrained ARM64 hosts | 32 | Memory ceiling pain on 1 GiB ARM64; reproducible cgroup/V8-limit evidence |
| 2 | [#185111](https://github.com/openclaw/openclaw/issues/185111) — Large-session context reads scan full transcript before limits | 28 | 19–25 s snapshot reads on a 231k-event session |
| 3 | [#161158](https://github.com/openclaw/openclaw/issues/161158) — `gateway restart` reports failure, exits 0; hardcoded 60 s budget | 17 | CLI correctness + configurability |
| 4 | [#152275](https://github.com/openclaw/openclaw/issues/152275) (P0) — Post-commit plugin activation failure strands catalog & replies | 14 | Plugin lifecycle atomicity |
| 5 | [#169797](https://github.com/openclaw/openclaw/issues/169797) — 2.5× memory, 3–5× slower start on single-CPU vs 2026.9.4 | 13 | Regression with precise A/B data |
| 6 | [#91676](https://github.com/openclaw/openclaw/issues/91676) — Opt-in `skills.workshop.allowSandboxedAgents` (2 👍) | 12 | Sandboxing vs. capability trade-off |

**Underlying needs:** Operators running *always-on, multi-agent fleets* need predictable memory ceilings, restart reliability, and hot plugin replacement without service interruption. The concentration of comments in resource-pressure and lifecycle issues — not features — shows the user base has shifted from “what can agents do?” to “can the Gateway stay up under real load?”

---

## 5. Bugs & Stability

Ranked by severity (P0 first), with fix-PR status:

**P0**
- [#152275](https://github.com/openclaw/openclaw/issues/152275) — Post-commit plugin activation failure leaves model catalog + reply dispatch dead until restart. *No new fix PR; needs maintainer review.*

**P1 (crash-loop / message-loss / data-loss)**
- [#222853](https://github.com/openclaw/openclaw/issues/222853) — 2026.12.10/12.11: Gateway exits at startup, “SQLite worker store capacity reached” on a 69-agent install; upgrade rolls back. **New today.**
- [#219387](https://github.com/openclaw/openclaw/issues/219387) — 2026.12.10 lean profile: background usage-refresh failure replaces shared worker host, failing unrelated turns (“database connection was lost”).
- [#217697](https://github.com/openclaw/openclaw/issues/217697) — Repeated `models.list` RPCs + session-row projection stall main thread (1,048 s of stall across 1,094 events).
- [#176067](https://github.com/openclaw/openclaw/issues/176067) — Windows: event-loop stalls 76–163 s; replies fail with worker-task timeout.
- [#152846](https://github.com/openclaw/openclaw/issues/152846) — Windows: 60–68 s stalls in synchronous FS syscall, with external probe + perf evidence.
- [#167280](https://github.com/openclaw/openclaw/issues/167280) — Stop on a Codex turn stalls next turn ~6 min (app-server startup aborted).
- [#161190](https://github.com/openclaw/openclaw/issues/161190) — Codex bridge truncates large dynamic tool results → invalid JSON (data-loss class).
- [#216397](https://github.com/openclaw/openclaw/issues/216397) — claude-cli turns rejected: “Terminal accounting session changed.”
- [#135704](https://github.com/openclaw/openclaw/issues/135704) — iMessage reflections with `reply_to_guid` bypass echo cache (message loss, linked PR open).
- [#212504](https://github.com/openclaw/openclaw/issues/212504) — `system event` turns in channel-bound sessions lose send authority; refused sends can still duplicate.
- [#206954](https://github.com/openclaw/openclaw/issues/206954) — acpx form elicitation deadlocks chat-bound ACP threads.
- [#223144](https://github.com/openclaw/openclaw/issues/223144) — **New today:** plugin install/reload mid-turn aborts retry and all fallbacks. *Fix-shape clear, queueable.*
- [#159373](https://github.com/openclaw/openclaw/issues/159373) — Main-thread heap grows ~0.35 GiB/h; gateway needs restart every 12–15 h.

**P2 highlights**
- [#211218](https://github.com/openclaw/openclaw/issues/211218) — 2026.12.1 upgrade breaks GitHub publication: missing `verified_email_json` column (**schema migration gap**).
- [#210705](https://github.com/openclaw/openclaw/issues/210705) — Skill Workshop fork prep: `ERR_WORKER_OUT_OF_MEMORY` ×4 today.
- [#213522](https://github.com/openclaw/openclaw/issues/213522) — WhatsApp disconnects on an exact 600/1200/1800 s cadence (status 500).
- [#204657](https://github.com/openclaw/openclaw/issues/204657) — Codex harness attaches inspected-only images to visible replies (security/leak).

**Assessment:** The P1 set clusters into four themes — **(1)** worker-isolate/memory scaling, **(2)** plugin lifecycle atomicity, **(3)** session/transcript accounting, and **(4)** Windows I/O stalls. Several have clear fix shapes and open PRs; a few (e.g., #152275, #222853) have none yet.

---

## 6. Feature Requests & Roadmap Signals

Likely candidates for near-term releases (strong operator demand, maintainer engagement, or active PRs):

1. **`/private` ephemeral DM conversations never saved to memory** — [#218361 (PR)](https://github.com/openclaw/openclaw/pull/218361), related to #218360/#200420. Privacy-first; XL PR flagged security-review-required.
2. **Keep Gateway listener alive across update/restart** — [#222195](https://github.com/openclaw/openclaw/issues/222195) (turn refusals into short waits) + PR [#223315](https://github.com/openclaw/openclaw/pull/223315) (pre-install updates ahead of apply).
3. **Scoped, expiring `allow-always` grants** — [#130251](https://github.com/openclaw/openclaw/issues/130251): current approvals are argv+file-snapshot bound, causing re-prompts on every script edit.
4. **Sandboxed-agent Skill Workshop** — [#91676](https://github.com/openclaw/openclaw/issues/91676) (opt-in flag, 2 👍).
5. **Unified person identity across Telegram/WebUI** — [#197730](https://github.com/openclaw/openclaw/issues/197730).
6. **“Uncle Jim mode” for family/non-technical agents** — [#77567](https://github.com/openclaw/openclaw/issues/77567) (closed as stale today; likely needs a maintainer product stance).
7. **OpenClaw ID post-quantum browser enrollment** — [PR #223291](https://github.com/openclaw/openclaw/pull/223291).

---

## 7. User Feedback Summary

**Pain points (dissatisfaction drivers):**
- **Scaling cost:** Large fleets (30–69 agents) hit worker-store capacity, multi-second DB write holds (#208896), and memory regressions versus 2026.9.4 (#169797).
- **Update/restart friction:** Requests refused during the 6–7 s restart window (#222195); upgrade rollbacks on large installs (#222853); schema drift breaking GitHub publishing post-upgrade (#211218).
- **Always-on reliability:** macOS `~/Library/LaunchAgents` hardcoding prevents boot-without-login — a “critical failure” for home-server setups ([#51860](https://github.com/openclaw/openclaw/issues/51860)).
- **Multi-agent config ergonomics:** `agents.ownership: "explicit"` repeatedly surfaces as a source of confusing failures (#188953, #212259).
- **CLI honesty:** `gateway restart` reporting failure while exiting 0 (#161158) erodes trust in automation.

**Satisfaction/positivity signals:** Users are contributing high-quality reproductions (cgroup/V8 limits, perf profiles, native stacks), and the Side Chat + mid-turn ACP correction features shipped today directly address mobile and long-running-workflow ergonomics.

**Archetypes:** Self-hosters on constrained ARM64/Windows laptops, Kubernetes/StatefulSet always-on deployments, and multi-agent IT/field-work fleets.

---

## 8. Backlog Watch (needs maintainer attention)

Long-lived or decision-blocked items with real impact:

- [#161158](https://github.com/openclaw/openclaw/issues/161158) (created 2026-09-29) — `gateway restart` false-failure + hardcoded 60 s budget. Stale, awaiting maintainer/product decision.
- [#165663](https://github.com/openclaw/openclaw/issues/165663) (2026-10-05) — Gateway-spawned workers not cleaned up → high CPU/RSS, SQLite lock contention. No fix PR.
- [#144830](https://github.com/openclaw/openclaw/issues/144830) and [#152275](https://github.com/openclaw/openclaw/issues/152275) — both carry security/lifecycle weight; #152275 (P0) still lacks a fix PR.
- [#124987](https://github.com/openclaw/openclaw/issues/124987) (2026-08-17, maintainer-authored) — Standing intents cannot be created from CLI/gateway turns; needs owner-principal scoping + security review.
- [#51860](https://github.com/openclaw/openclaw/issues/51860) (2026-03-21) — macOS boot-without-login; stale with 1 👍 but real always-on impact.
- [#130251](https://github.com/openclaw/openclaw/issues/130251) — approval-grant scoping; needs security + product decision.
- [#169797](https://github.com/openclaw/openclaw/issues/169797) — 2.5× memory regression; high-quality evidence but awaiting maintainer review.

**Recommendation:** Prioritize (a) a scaling/worker-isolate workstream covering #169797/#208896/#217697/#222853, (b) plugin-lifecycle atomicity (#152275, #223144), and (c) restart/update continuity (#222195, #161158) — these three clusters account for most of the open P1/P0 severity and the loudest operator feedback.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: AI Agent & Personal Assistant Open-Source Ecosystem
**Date: 2026-12-15** | Analysis window: last 24 hours

---

## 1. Ecosystem Overview

The personal AI assistant open-source landscape is bifurcating into **mature, load-bearing infrastructure** and **rapidly expanding feature platforms**. OpenClaw dominates in raw scale and operational complexity, now functioning as an always-on gateway substrate for multi-agent fleets, with its tracker overwhelmingly driven by *performance and lifecycle reliability* rather than features. Hermes Agent and QwenPaw are both in **aggressive post-redesign expansion**, accumulating more issues than they resolve — a hallmark of fast-moving products digesting recent UI/architecture changes. ZeroClaw is a **smaller, focused player** grappling with a concentrated memory-backend quality problem, while IronClaw is dormant. Across the board, the community conversation has shifted from *"what can agents do?"* to *"can they stay up, persist memory, and not fail silently?"*

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score |
|---|---|---|---|---|
| **OpenClaw** | 500 updated (300 open / 200 active) | 500 updated (323 open, 177 merged/closed) | **v2026.12.15-beta.1** + v2026.12.12 stable (2,017 commits) | **8/10** — strong velocity, accumulating stability debt |
| **Hermes Agent** | 50 (48 open, 2 closed) | 50 (44 open, 6 merged) | **v1.0.4 canaries** (no stable) | **6/10** — high throughput, low closure ratio |
| **QwenPaw** | 50 (≈60/40 open/resolved) | 50 (≈17 merged/closed) | **v2.3.1** (Mobile Web App) + 2.3.2b1 bump | **7/10** — responsive, in stabilization phase |
| **ZeroClaw** | 25 (24 open, 1 closed) | 50 (45 open, 5 merged) | **No release** (v0.9.2 V4 cluster in flight) | **6/10** — good triage, memory quality strained |
| **IronClaw** | 0 | 0 | None | **N/A — dormant** |

**Interpretation:** OpenClaw operates at ~10× the issue throughput of every peer, confirming its role as the ecosystem's reference implementation. Hermes and ZeroClaw both show the *unhealthy* ratio of many-open/few-closed, signaling they are absorbing more than they can resolve. QwenPaw has the most balanced merge behavior among the mid-tier projects.

---

## 3. OpenClaw's Position

**Advantages over peers:**
- **Scale of validation:** 300+ open issues on a single day, with reproducible cgroup/V8/perf evidence from operators. No peer has this depth of real-world fleet telemetry.
- **Release cadence:** Shipped a 2,017-commit, 1,278-PR stable release plus a beta in the same window — a component of Hermes' entire *yearly* trajectory.
- **Ecosystem gravity:** 200 contributors on the stable release dwarfs peers (Hermes and ZeroClaw each show ~10–15 distinct authors in a day).

**Technical approach differences:**
- OpenClaw is a **Gateway-centric architecture** with worker-isolate separation, SQLite-backed worker stores, plugin lifecycle atomicity, and an explicit update/restart path — its bug classes (worker-store capacity, plugin activation, restart continuity) are *consequences of running a real distributed system*.
- Hermes and QwenPaw are **harness-first** (agent + provider + desktop), and ZeroClaw is **runtime-crate-first** (splitting `zeroclaw-runtime`). OpenClaw is the only one where the primary pain is *operational* rather than *product-feature*.

**Community size comparison:**
- OpenClaw: **2 orders of magnitude larger** in daily issue/PR volume than Hermes/QwenPaw/ZeroClaw.
- Consequence: OpenClaw's P0/P1 bugs (#152275, #222853) sit unreviewed because maintainer bandwidth is the constraint, not community engagement — a distinctly different failure mode from the smaller projects.

---

## 4. Shared Technical Focus Areas

| Cross-cutting Requirement | OpenClaw | Hermes | QwenPaw | ZeroClaw | Specific Need |
|---|---|---|---|---|---|
| **Memory/context persistence integrity** | #169797 heap growth | #169875/#170499/#170504 compaction silent failures | #9184 backup data-loss; #9215 orphan row | #13377/#13308/#13379/#13395 memory corruption | **Silent, unauditable data loss across all backends** is the #1 cross-project trust risk. |
| **Provider/credential routing correctness** | #223060, #222533 auth-failure visibility | #62076 Z.AI pool (4 competing PRs); #170166 goal_judge | #9253 SiliconFlow key-prefix rejection | #13361 provider alias probing | **All four projects** have multi-provider/credential-pool bugs where the *wrong backend is silently chosen*. |
| **Silent failures / observability** | #161158 CLI exit-0 on failure | #170499 no compaction logging | #9172 QQ silent drops; #9184 backup success-without-write | #13305 Forgejo silent mention drop | Users universally rank *"no error in logs"* as a top complaint. |
| **Restart / update continuity** | #222195, #161158, #223315 | — | #9283 container-wipe plugin deps | #13332 release CI publishes empty | Hot-reload and update paths are fragile. |
| **Cross-platform (Windows/macOS) correctness** | #176067, #152846 Windows stalls | #159687 macOS perms | #9160, #9289, #9287 | #13408 macOS signing | OS-specific friction is a recurring tax across the ecosystem. |
| **Streaming/SSE reliability** | (ACP mid-turn) | #165723–#165681 keepalive cluster | #9219 WS upgrade | #10884 hardcoded 300s timeout | Keepalive/timeout handling is a shared, largely unsolved concern. |

**Key insight:** The same four requirement themes appear independently in every project — **memory integrity, credential routing, silent-failure observability, and update continuity**. This is a strong signal that these are *ecosystem-level* problems worth shared infrastructure, not project-specific bugs.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Gateway/orchestration for multi-agent fleets | Desktop-first agent + plugin catalog | Cross-platform assistant (mobile/desktop/cloud) | Rust runtime + tooling (ZeroCode) |
| **Target users** | Self-hosters, K8s/StatefulSet fleets, IT/field ops | Power users, multi-subscription operators | Self-hosted Docker + enterprise proxy deployments | Rust-native, podman/rootless, CI/CD-oriented |
| **Architecture** | Gateway-centric, worker isolates, plugin atomicity | Harness + gateway + desktop; provider-agnostic | Harness-switchable (Codex/Claude Code), channel-unified | Runtime-crate split, memory backends (SQLite/Markdown/Qdrant) |
| **Differentiating feature** | Scale & fleet reliability | Desktop redesign, FAL video, Memory Manager UX | **Mobile Web App** (v2.3.1) | V4 live-config, goal mode, durable session history |
| **Weakest area** | Operational scaling debt | Redesign regression backlog | Platform abstraction bugs | Memory backend correctness |
| **Language/stack** | TypeScript/Node (broad) | Python (harness/gateway) | Python + desktop shell | Rust |

**Bottom line:** OpenClaw competes on *operational trust at scale*; Hermes on *breadth of provider/video/plugin ecosystem*; QwenPaw on *cross-device UX and harness agility*; ZeroClaw on *Rust-native rigor and runtime modularity*. There is **no direct head-to-head** — they occupy different layers of the same stack, which is why several operators may combine them.

---

## 6. Community Momentum & Maturity

**Activity / maturity tiers:**

- **Tier 1 — Mature, load-bearing (OpenClaw):** High velocity, high merge rate, but stability debt concentrated in P1/P0. *On a "monitor-before-fleet-rollout" regime.*
- **Tier 2 — Rapidly expanding, mid-maturity (Hermes, QwenPaw):** Both are post-redesign and absorbing more issues than they resolve; **QwenPaw is closer to stabilization** (balanced merges, fast turnaround on long-standing bugs), while **Hermes is still in expansion** (2/50 issues closed, 6/50 PRs merged).
- **Tier 3 — Focused, quality-strained (ZeroClaw):** Small active contributor base, responsive triage (fix PRs filed same day for #13379, #13310), but a **concentrated memory-backend bug cluster** from a single reporter indicates a test-coverage gap rather than a lack of responsiveness.
- **Tier 4 — Dormant (IronClaw):** No activity.

**Directional signal:**
- **Rapidly iterating:** Hermes (Desktop redesign, FAL video, Memory Manager) and QwenPaw (harness switching, session unification, mobile).
- **Stabilizing:** OpenClaw (bug-fix dominated, though size makes it look "in progress") and QwenPaw (fix-forward cycle).
- **Structurally refactoring:** ZeroClaw (runtime split, V4 live-config).

---

## 7. Trend Signals

Extracted from cross-project community feedback, ranked by signal strength:

1. **Memory reliability is the emerging make-or-break requirement.** Every project with memory (Hermes, QwenPaw, ZeroClaw) has silent data-loss bugs. *Implication for developers:* treat memory as a **systems problem with failure-injection tests**, not a feature. The project that solves memory persistence + auditability first will win operator trust.

2. **Silent failure is the top UX complaint in 2026.** Across QQ attachments (#9172), Forgejo mentions (#13305), compaction (#170499), and backup (#9184), the recurring theme is *"nothing in the logs."* *Implication:* observability is now a competitive feature, not a nice-to-have.

3. **Multi-provider credential routing is a hidden correctness hazard.** Four independent projects show the "wrong backend silently chosen" failure mode (#62076, #170166, #9253, #13361). *Implication:* provider/credential routing needs explicit, testable semantics and consolidated fixes — not four competing PRs (as in Hermes).

4. **Update/restart continuity is a first-class architectural concern.** Horizon operators (OpenClaw #222195, QwenPaw #9283, ZeroClaw #13332) all hit upgrade/restart paths that break. *Implication:* hot-reload and update atomicity should be designed in, not bolted on.

5. **Desktop/UI redesigns carry a long regression tail.** Hermes' #163051 (15 comments) and QwenPaw's composer regressions (#9259, #9293) show design refreshes generate sustained quality debt. *Implication:* budget for a dedicated post-redesign stabilization release.

6. **Windows and macOS are still second-class citizens.** Path handling, ffmpeg discovery, symlink privileges, boot-without-login, and version detection recur across all platforms. *Implication:* CI must include cross-platform integration tests (as QwenPaw's #9074 begins to do).

7. **The ecosystem is ripe for shared infrastructure.** Given the *identical* cross-cutting themes (§4), the highest-leverage move for developers is a **common memory/observability/credential-routing module** rather than each project re-solving the same problems.

---

**Summary for decision-makers:** The ecosystem is healthy but converging on the same hard problems — **memory integrity, credential correctness, observability, and update continuity**. OpenClaw leads on scale but must pay down stability debt; Hermes and QwenPaw are iterating fastest and will need to close the gap between report and merge rates; ZeroClaw offers the most interesting Rust-native architecture but needs memory-backend test investment. The strategic opportunity is to address the shared pain points *once*, at the ecosystem level, rather than five times over.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-15** · Source: [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** today: 50 issues touched in the last 24h (48 still open, only 2 closed) and 50 PRs updated (44 open, 6 merged/closed). Two canary releases (v1.0.4 canaries) shipped, indicating a fast-moving pre-release cadence. The issue mix is dominated by P2 bugs across `comp/agent`, `comp/gateway`, and `comp/desktop`, with a notable cluster of streaming/SSE reliability reports from a single prolific reporter (quietorbyte). While throughput is impressive, the low closure ratio (2/50 issues, 6/50 PRs) suggests the project is currently accumulating more work than it is resolving — a classic symptom of a project in rapid expansion (the recent Desktop redesign) rather than one in stabilization.

---

## 2. Releases

Two canary builds were published (no stable release today):

**`canary.20261215T065603Z-v1.0.4`** — [release page](https://github.com/NousResearch/hermes-agent/releases)
- Release Date: December 15, 2026
- Hermes Desktop builds (macOS Apple Silicon DMG and others via the `HERMES_BUILDS_TABLE`).
- No breaking changes or migration notes were included in the release body — these are automated build artifacts.

**`canary.20261214T150348Z-v1.0.4`** — prior day's canary, still listed.

> **Note:** These are canary builds of the v1.0.4 line, not tagged stable releases. Users on v1.0.3 (stable) should not treat these as upgrade targets unless opted into canary. No changelog, breaking-change, or migration content is present.

---

## 3. Project Progress

Only **6 PRs were merged/closed** in the last 24h (vs. 44 open), so forward progress on the merge queue was limited today. Notable closures:

- **[PR #152322 — `feat(compression): reuse the main Responses prefix for summaries`](https://github.com/NousResearch/hermes-agent/pull/152322)** (CLOSED) — Would let compression reuse the main conversation's warm prefix instead of flattening turns into a fresh auxiliary message, potentially cutting summarization cost/latency. Closed today (author: fs-lx).
- **[PR #170123 — `plugin-catalog: restore the openshell disclosure line`](https://github.com/NousResearch/hermes-agent/pull/170123)** (CLOSED) — Security/UX follow-up to #163682 regarding a hidden key-custody install prompt (author: c2h5oh).
- **[Issue #170443](https://github.com/NousResearch/hermes-agent/issues/170443)** and **[Issue #157260](https://github.com/NousResearch/hermes-agent/issues/157260)** (both CLOSED) — The latter fixed a real regression: the remote preview pane stripped `<script>` tags (via DOMPurify `FORBID_TAGS`), so live dashboards rendered blank.

The bulk of today's PR activity is **plugin-catalog maintenance** (version bumps: Upstash 0.4.0, AgentMemory 0.9.36, plan-usage 0.5.0, clawcall 2.0.0 MCP-native, prompt-pocket v0.2.1) and **new FAL video tier entries** — incremental, low-risk ecosystem work.

**Advanced/new capabilities appearing in review:**
- Keyword filtering in the Desktop Library ([PR #170444](https://github.com/NousResearch/hermes-agent/pull/170444)).
- 21 additional FAL video tiers exposed to `video_generate` ([PR #170510](https://github.com/NousResearch/hermes-agent/pull/170510)) and Kling 4.5 Preview support ([PR #170287](https://github.com/NousResearch/hermes-agent/pull/170287)).

---

## 4. Community Hot Topics

Ranked by comment count / engagement:

| Rank | Item | Comments | 👍 | Link |
|---|---|---|---|---|
| 1 | **#163051** — Tracker: Desktop redesign bugs/UX/regressions since #152168 | 15 | 4 | [Issue](https://github.com/NousResearch/hermes-agent/issues/163051) |
| 2 | **#152673** — Imported local sessions with stale `session_key`/`chat_id` unresumable (`storage_unavailable`) | 8 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/152673) |
| 3 | **#170166** — `goal_judge` on `auto` ignores session provider, uses config default | 4 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/170166) |
| 4 | **#120655** — Vault fill scrubber substring-masks short field values (security boundary) | 4 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/120655) |
| 5 | **#148392** — Desktop: failed unpin swallowed; session re-lists from server flag | 4 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/148392) |

**Underlying needs:**
- **#163051** is the clearest signal: the Desktop redesign (merged 2026-12-02) is generating a steady stream of UX regressions, and the community is using it as a central tracker. This is the single most important quality topic right now.
- **#152673** (open since Nov 10, updated today) reflects a **session portability/migration** pain point — users moving Windows→Linux lose the ability to resume sessions.
- **#170166** points at a **credential/routing correctness gap**: auxiliary models (`goal_judge`) don't inherit the session's provider, so users with multiple subscriptions get the wrong backend silently.
- **#120655** is a **security-adjacent** concern (short secret values like CVCs masking as substrings) — it has a `sweeper:risk-security-boundary` tag and deserves fast triage.

---

## 5. Bugs & Stability

**Severity-ranked (P2 unless noted), with fix-PR status:**

### High-severity / user-visible data or session impact
1. **#170504 — Auto-compaction silently stops firing over threshold; correlated with session-state reloads** ([link](https://github.com/NousResearch/hermes-agent/issues/170504)) — Sessions blew past 196K token threshold with no compaction. *No fix PR identified.*
2. **#170499 — Auto-compaction completion never logged; provider connection evicted mid-compaction** ([link](https://github.com/NousResearch/hermes-agent/issues/170499)) — Silent, unauditable compaction failure. *No fix PR identified.*
3. **#169875 — Iterative compaction summary snowballs (up to 160K chars re-injected), no telemetry, first user message cut to 4K** ([link](https://github.com/NousResearch/hermes-agent/issues/169875)) — Cost + context-loss risk. *No fix PR identified.*
4. **#170447 — Busy copy of already-admitted message interrupts/steers running turn, then is refused; user's turn lost** ([link](https://github.com/NousResearch/hermes-agent/issues/170447)) — Admission/preempt ordering bug in `gateway/run_inbound.py`. *No fix PR identified.*

### Streaming / provider reliability cluster (all from quietorbyte, all P2)
5. **#165723 — Anthropic SSE `ping` keepalives don't refresh liveness → false stale-stream aborts** ([link](https://github.com/NousResearch/hermes-agent/issues/165723))
6. **#165738 — OpenAI-compatible event-only keepalive frame (`event: ping\n\n`) aborts turn** ([link](https://github.com/NousResearch/hermes-agent/issues/165738))
7. **#165776 — Gemini native stream ignores sibling-part `thoughtSignature` for `functionCall`; replays skip sentinel** ([link](https://github.com/NousResearch/hermes-agent/issues/165776))
8. **#165694 — Terminal Anthropic `thinking_signature` 400 resubmits identical stripped requests; omits `/new` guidance** ([link](https://github.com/NousResearch/hermes-agent/issues/165694))
9. **#165681 — Codex app-server ignores mid-turn `usageLimitExceeded`, hangs 600s until timeout** ([link](https://github.com/NousResearch/hermes-agent/issues/165681))

### Billing / credential routing
10. **#62076 — Z.AI Coding Plan credential pool: 5 interrelated routing bugs cascade-mark all keys exhausted** ([link](https://github.com/NousResearch/hermes-agent/issues/62076)) — **Multiple fix PRs exist**: [#46902](https://github.com/NousResearch/hermes-agent/pull/46902), [#136366](https://github.com/NousResearch/hermes-agent/pull/136366), [#103038](https://github.com/NousResearch/hermes-agent/pull/103038), [#161375](https://github.com/NousResearch/hermes-agent/pull/161375). Duplicated effort — consolidation needed.
11. **#170166 — `goal_judge` ignores session provider** ([link](https://github.com/NousResearch/hermes-agent/issues/170166))

### Regressions / platform
12. **#148392 — Desktop unpin doesn't stick** ([link](https://github.com/NousResearch/hermes-agent/issues/148392))
13. **#159687 — Fresh macOS setup: `computer-use install` path mismatch breaks `permissions grant`** ([link](https://github.com/NousResearch/hermes-agent/issues/159687)) — First-run blocker for macOS users (P2).

### Lower severity (P3)
- **#139461 — 300+ hard-coded Desktop strings block i18n** ([link](https://github.com/NousResearch/hermes-agent/issues/139461)) — measured, long-standing.
- **#170418 — opencode-go `/v1/models` embedding/decision rows reach chat picker → `ModelProtocolUnsupported`** ([link](https://github.com/NousResearch/hermes-agent/issues/170418))
- **#167402 — Unknown video family name silently resolves to `pixverse-v6`** ([link](https://github.com/NousResearch/hermes-agent/issues/167402))
- **#170515 — `image_input_mode: native` ignored by `_model_supports_vision()`; custom aliases miss `supports_vision`** ([link](https://github.com/NousResearch/hermes-agent/issues/170515))
- **#165758 — Single malformed MCP tool schema parks entire server, drops healthy tools** ([link](https://github.com/NousResearch/hermes-agent/issues/165758))
- **#168359 — deepinfra-sandbox banner on every chat (backend misclassified)** ([link](https://github.com/NousResearch/hermes-agent/issues/168359))

**Stability assessment:** The compression/auto-compaction cluster (#169875, #170499, #170504) is the most concerning because failures are *silent and unauditable* — exactly the class of bug that erodes trust in a context-managed agent. The streaming cluster is broad but well-characterized with clear reproductions; three of these (keepalive handling) share a root cause and could be fixed together. Z.AI credential-pool fixes remain fragmented across four open PRs.

---

## 6. Feature Requests & Roadmap Signals

Active feature work and requests:

- **FAL video catalog expansion** — [#149304](https://github.com/NousResearch/hermes-agent/issues/149304) (65 endpoints), with PRs [#170510](https://github.com/NousResearch/hermes-agent/pull/170510) (21 tiers) and [#170287](https://github.com/NousResearch/hermes-agent/pull/170287) (Kling 4.5 Preview) already in review. **Strong signal this ships in the next release.**
- **Persistent cloud browser sessions (Browserbase)** — [#67653](https://github.com/NousResearch/hermes-agent/issues/67653) requests `browser.persist_across_turns` opt-in. Long-running (since July), `needs-decision` tag.
- **Bitwarden subdomain sign-in matching** — [#166912](https://github.com/NousResearch/hermes-agent/issues/166912) (P2, approved HTTPS subdomains under Base-domain matching).
- **Memory management UX** — PRs [#170095](https://github.com/NousResearch/hermes-agent/pull/170095) (Memory Manager desktop page) and [#169996](https://github.com/NousResearch/hermes-agent/pull/169996) (session-awareness) both target the Community **Memory** catalog. Indicates a growing memory/self-editing ecosystem.
- **Desktop Library filtering** — [#170444](https://github.com/NousResearch/hermes-agent/pull/170444) (filter by file format, separate uploads). Small but user-facing.

**Prediction for next release (v1.0.4 stable line):** FAL video tier additions, Desktop Library filtering, and one or more credential-pool retry fixes from the Z.AI cluster are most likely to land. The compression fixes are less likely to make the next cut given they lack associated PRs.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Desktop redesign regressions** dominate sentiment — #163051 has 15 comments tracking UX problems, regressions, and polish issues since the redesign became default on 2026-12-02. Users are clearly still adapting to the new shell.
- **Silent failures erode trust**: compaction not firing, not logging, and not telling the user (#170499, #170504) — users expect an agent that manages its own context to *say something* when it can't.
- **Session migration fragility** (#152673): cross-OS session imports become unresumable, a concrete workflow failure.
- **Wrong-backend routing** (#170166, #62076): multi-subscription users (Claude, ChatGPT, Z.AI) are getting the wrong provider silently — a billing/cost concern.
- **First-run friction on macOS** (#159687): a new user literally cannot grant permissions after install.

**Positive/neutral signals:**
- Heavy community contribution: multiple plugin-catalog PRs from external authors (XijlI, jojo2a, routerteamdev, rohitg00, xraysight, etc.) show a healthy third-party ecosystem.
- Repeated reporter (quietorbyte) filing precise, reproducible streaming bugs improves maintainability even if the volume is high.

**Use cases visible in reports:** multi-provider routing (Codex, Claude, Z.AI, Gemini, opencode-go), browser automation with vaults/Browserbase, Telegram delivery, remote preview panes, and video generation — a broad, power-user-leaning audience.

---

## 8. Backlog Watch

Long-unanswered items needing maintainer attention:

| Issue/PR | Age | Concern |
|---|---|---|
| **[#120655](https://github.com/NousResearch/hermes-agent/issues/120655)** — Vault scrubber substring-masks short values | since 2026-09-23 | **Security boundary** — `sweeper:risk-security-boundary`; still only 4 comments. Should be prioritized given it touches payment card data. |
| **[#67653](https://github.com/NousResearch/hermes-agent/issues/67653)** — Browserbase persistent sessions | since 2026-07-19 | `needs-decision`; awaits a product call on `browser.persist_across_turns`. 3 comments. |
| **[#62076](https://github.com/NousResearch/hermes-agent/issues/62076)** — Z.AI credential pool (5 bugs, consolidated) | since 2026-07-10 | Four overlapping fix PRs open (#46902, #136366, #103038, #161375); needs consolidation, not more patches. |
| **[#46902](https://github.com/NousResearch/hermes-agent/pull/46902) / [#46930](https://github.com/NousResearch/hermes-agent/pull/46930)** — absolute-datetime rate-limit parsing | since 2026-06-15/16 | One is tagged `duplicate`; duplicates lingering ~6 months with no merge. |
| **[#139461](https://github.com/NousResearch/hermes-agent/issues/139461)** — 300+ hard-coded strings block i18n | since 2026-10-15 | Measured, P3, but blocks all localization work; a "measure-and-sweep" follow-up is implied. |
| **[#103038](https://github.com/NousResearch/hermes-agent/pull/103038)** / **[#136366](https://github.com/NousResearch/hermes-agent/pull/136366)** | since Sep/Oct | Same Z.AI "reset at" fix duplicated across PRs — a maintainer decision on the canonical patch is overdue. |

**Recommendation for maintainers:** Consolidate the Z.AI rate-limit fix (4 PRs → 1), and prioritize the vault-scrubber security issue (#120655) and the compression-failure cluster (#169875/#170499/#170504), which currently have no associated fix PRs.

---

*Digest generated from GitHub activity snapshot for 2026-12-15. All links point to the public NousResearch/hermes-agent repository.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-15

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 50 issues and 50 PRs updated in the last 24 hours, split roughly 60/40 between open and resolved items. A new release (**v2.3.1**) shipped with a notable Mobile Web App feature, signaling investment in cross-device accessibility. However, the issue tracker reveals a **concentration of stability and regression bugs**—particularly around desktop composer state, backup integrity, and Windows/macOS environment handling—suggesting the 2.3.x line is under active stabilization pressure. The maintainer team appears responsive, with same-day PRs filed for several fresh bugs (e.g., #9292, #9291), but a growing backlog of cross-platform edge cases (path handling, timezone, IPC) indicates technical debt in platform abstraction layers.

---

## 2. Releases

### v2.3.1
**Highlights:**
- ✨ **Mobile Web App** — Adds a phone-browser experience at `platform.agentscope.io/m` supporting:
  - Switching between cloud and connected local workspaces
  - Continuing conversations on mobile
  - Handling approvals from a phone browser
  - *Constraint:* Local workspaces require an online host connected to the platform.

**Notes:** No breaking changes or migration steps were declared in the release notes. Given the volume of regressions reported against `v2.3.1-beta.3` and `v2.3.1b2` in the same window (see §5), users upgrading from 2.2.x should expect a follow-up patch.

---

## 3. Project Progress

### Merged / Closed PRs (17 total today; notable items)
| PR | Title | Impact |
|---|---|---|
| [#9205](https://github.com/agentscope-ai/QwenPaw/pull/9205) | fix(crons): compare mixed naive/aware schedule bounds | Resolves #9188 — repeat-until schedules now accept UTC deadline + local start |
| [#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) | test(shell): use native commands in Windows integration tests | Fixes #8970 — Windows CI shell tests now hit real success paths |
| [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) | fix(console): return standard Windows paths for uploaded attachments | Closes #8967 (partial) — eliminates `\\?\C:\` breaking preview URLs |
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) | fix(desktop): find locally installed tools missing from launcher PATH | Resolves #6831 — Homebrew ffmpeg now discoverable when launched from Finder |
| [#9264](https://github.com/agentscope-ai/QwenPaw/pull/9264) | fix(desktop): align the macOS app icon with neighboring Dock icons | Fixes #4412 — long-standing (7-month) icon sizing issue |
| [#9251](https://github.com/agentscope-ai/QwenPaw/pull/9251) / [#9252](https://github.com/agentscope-ai/QwenPaw/pull/9252) | fix(plugins): clarify test host channel injection errors / log RPC notification handler errors | Improves plugin debuggability |
| [#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190) | fix(security): fix outbound shell script approval | Security-relevant fix |
| [#9198](https://github.com/agentscope-ai/QwenPaw/pull/9198) | fix(agents): recover from video unavailable errors | Addresses #9183 — session no longer poisoned by provider 403 |
| [#9284](https://github.com/agentscope-ai/QwenPaw/pull/9284) | chore: bump version to 2.3.2b1 | Next cycle started |

**Themes:** Cross-platform correctness (Windows paths, macOS PATH/icon, Windows shell tests), backup/cron data integrity, and plugin observability.

---

## 4. Community Hot Topics

| Item | Comments | Underlying Need |
|---|---|---|
| [#7888](https://github.com/agentscope-ai/QwenPaw/issues/7888) [CLOSED] Chat page stuck on "Something went wrong" (React `insertBefore` NotFoundError) | 5 | Browser extensions injecting `<font>` wrappers around React-managed nodes break the chat route entirely. **Need:** defensive DOM handling / renderer isolation from third-party injection. |
| [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) Desktop composer keeps submitted text after sending (regression) | 4 | Duplicated today by [#9293](https://github.com/agentscope-ai/QwenPaw/issues/9293) on Console. **Need:** reliable composer state reset across route changes and localStorage restore logic. |
| [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) Offline image edit tool plugin | 3 | Users want agent-driven image manipulation **without external API dependency** — privacy and cost motivation. |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) Workspace startup fails completely on orphan `transcript_catalog.db` row | 3 | A single stale row bricks the whole workspace with HTTP 500. **Need:** resilient DB reconciliation / self-healing startup. |
| [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ channel silently swallows attachment download failures | 3 | Four silent `return None` paths in `QQMedia._download()` with zero logging — users see "bot is dead." **Need:** observability + graceful degradation. |

**Analysis:** The hottest threads cluster around **silent failure modes** (QQ attachments, orphan DB rows, AI review zombie approvals) and **UI state leakage** (composer, reasoning block scroll jump). Users are not asking for new capabilities as much as **predictable, diagnosable behavior**.

---

## 5. Bugs & Stability

Ranked by severity (potential for data loss / total breakage first):

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| 🔴 **Critical** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | One orphan `transcript_files` row makes the **entire workspace** unstartable (HTTP 500 on every agent request). | No PR yet |
| 🔴 **Critical** | [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) | Backup reports success even when staging worker failed to write a workspace file → **silent data loss in backups**. | No PR yet |
| 🟠 **High** | [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156) | Inbox update discards existing history after a temporary read failure (unreadable treated as empty). | No PR yet |
| 🟠 **High** | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | SiliconFlow providers hard-code `api_key_prefix="sk-"`, rejecting official `pk-` keys — **provider unusable**. | No PR yet |
| 🟠 **High** | [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | Container rebuild wipes `qwenpaw-creator` plugin deps → plugin permanently `failed`. | No PR yet |
| 🟡 **Medium** | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) / [#9293](https://github.com/agentscope-ai/QwenPaw/issues/9293) | Composer retains sent text (regression on Desktop beta, also Console 2.3.1). | No PR yet |
| 🟡 **Medium** | [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) | Windows 11 misdetected as Windows 10 (build-number vs `platform.release()`). | No PR yet |
| 🟡 **Medium** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | `qwenpaw chats create` inline form returns HTTP 422 (empty chat ID). | No PR yet |
| 🟡 **Medium** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) / [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | `--port 0` leaves stale Relay target; SDK WebSocket upgrade 500 on duplicate `Date` header. | No PR yet |
| 🟢 **Low** | [#9279](https://github.com/agentscope-ai/QwenPaw/issues/9279) | `pre-commit run --all-files` fails on main (mypy `arg-type` in `shutdown_cmd.py`). | No PR yet |
| 🟢 **Low** | [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) | Two app unit tests require symlink privilege on Windows (`WinError 1314`). | No PR yet |
| 🟢 **Low** | [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | Console uploads lose attachment path when parent dir contains `#`, `?`, or `%20`. | No PR yet |
| 🟢 **Low** | [#9287](https://github.com/agentscope-ai/QwenPaw/issues/9287) | Backup agent count includes workspaces with no files in archive. | ✅ [#9292](https://github.com/agentscope-ai/QwenPaw/pull/9292) |
| 🟢 **Low** | [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) | Collapsing reasoning block causes uncontrolled viewport jumps after history reload. | No PR yet |
| 🟢 **Low** | [#9270](https://github.com/agentscope-ai/QwenPaw/issues/9270) | Task rename via right-click is auto-cancelled. | No PR yet |

**Regression watch:** #9259 is explicitly labeled a **regression** on `v2.3.1-beta.3`; combined with #9293 on stable 2.3.1, the composer-clearing logic is a systemic weak point introduced recently. The backup issues (#9184, #9287) form a **backup reliability cluster** — likely the most consequential risk for self-hosted users.

---

## 6. Feature Requests & Roadmap Signals

| Request | Signal Strength | Likely Next Version? |
|---|---|---|
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — Switch execution Harnesses (built-in / Codex / Claude Code) within a chat | Large PR (size/XXXL) open under review | **Strong** — architecturally significant |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) — Unify session messaging, steering, execution control across Console/channels/background tasks | Large WIP PR (size/XXXL) | **Strong** — directly addresses "agent busy" UX |
| [#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236) — Offline image edit tool (resize/crop/rotate/convert/compress) | Clear spec, plugin-shaped | **Moderate** — good first-plugin candidate |
| [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) — Explain unhealthy memory tag index + offer rebuild | Under review | **Moderate** — Windows memory pane fix |
| [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) — IterationGate should run final summary instead of emitting only "Max iterations reached" | Enhancement, affects agent quality | **Moderate** |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) — Runtime base-path deployment for reverse proxies | Under review (size/XXXL) | **Moderate** — enterprise deployment enabler |

**Prediction:** v2.3.2 / v2.4 will likely center on **harness switching (#9165)**, **session/steering unification (#9286)**, and **backup performance (#9294)**. Mobile Web App may receive incremental polish rather than major expansion.

---

## 7. User Feedback Summary

**Pain Points (dissatisfaction):**
- **Silent failures everywhere:** QQ attachment downloads (#9172), AI review stale approvals (#9234), backup worker success-with-missing-file (#9184). Users repeatedly note "no ERROR/WARNING in logs" — the diagnostic story is the top complaint.
- **Platform papercuts:** Windows path handling (#8967, #9289), Windows version detection (#9160), macOS PATH (#6831) and icon (#4412) — a steady stream of OS-specific friction despite fixes landing.
- **Composer/UI state leakage:** Users must refresh or manually clear text; reasoning block collapse throws the viewport (#9169).
- **Backup slowness:** #4678 (open since May 2026) — 800 MB data takes minutes; PR #9294 begins addressing double-compression.

**Use Cases Observed:**
- Self-hosted Docker deployments behind reverse proxies (port 8088, base-path needs).
- Mobile continuation of cloud/local workspace conversations.
- Plugin ecosystem usage (QQ channel, creator plugin, MCP plugins).
- Cross-harness workflows (native agent + Codex + Claude Code).

**Satisfaction Signals:**
- Mobile Web App release is a tangible UX win.
- Fast turnaround on long-standing issues (#4412 icon, #6831 ffmpeg) — community goodwill from maintainer responsiveness.

---

## 8. Backlog Watch

Long-unanswered or high-impact items needing maintainer attention:

| Item | Age | Why It Matters |
|---|---|---|
| [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678) — Full-backup excessively slow | **~7 months** (since 2026-05-26) | Only 2 comments; directly affects data safety workflows. PR [#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294) offers partial relief but issue remains open. |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) — Runtime base-path deployment | **~1 month** (since 2026-11-13), size/XXXL, under review | Blocks enterprise/proxy deployments; large diff may need dedicated review bandwidth. |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — Harness switching | Since 2026-12-09, size/XXXL | High-value feature; needs architectural review before it goes stale. |
| [#8921](https://github.com/agentscope-ai/QwenPaw/pull/8921) — Memory tag index recovery | Since 2026-11-25, under review | Windows users blocked from memory browsing (#8863). |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) — Orphan DB row bricks workspace | 3 days, 3 comments, **no PR** | Critical severity with no fix in flight; warrants immediate triage. |
| [#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184) — Backup success on missing source file | 5 days, **no PR** | Silent data-loss class bug; should be prioritized alongside #4678. |

**Health Assessment:** QwenPaw is **actively maintained with strong contributor throughput**, but the ratio of newly-reported stability bugs to merged fixes (roughly 15 stability issues vs. ~9 relevant fixes today) suggests the project is in a **stabilization phase** rather than feature-expansion mode. The presence of three size/XXXL PRs under review (#8719, #9165, #9286) indicates meaningful roadmap investment, but review bandwidth may become the bottleneck. Priority recommendation: triage the **backup reliability cluster (#9184, #9287, #4678)** and **workspace startup resilience (#9215)** before the next stable release.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-15

## 1. Today's Overview

ZeroClaw shows **very high activity** today: 25 issues updated in the last 24h (24 open, 1 closed) and 50 PRs touched (45 open, 5 merged/closed), with no new releases. The tracker ecosystem remains dominated by the `v0.9.2` / schema-V4 live-configuration effort (#13258) and the runtime-split tracker (#12697), while a cluster of **S0/S2 memory backend bugs** filed by `yakumo-hx` reveals a concentrated weakness in the SQLite/Markdown/Qdrant memory layer. Maintainer attention is split between release engineering (macOS signing/notarization, install hardening) and architectural refactors. Several fix PRs directly address today's bug reports (#13399 for #13379, #13310 for superseded-memory overwrites), indicating a responsive triage loop. Overall health is **good on responsiveness, but strained on quality** — recurring memory data-loss and silent-failure classes suggest the backend needs test coverage investment.

---

## 2. Releases

**No new releases in this window.** None to report — no breaking changes or migration notes apply.

The most recent community signal on the release channel is a CI defect: **#13332** — *Stable can publish a verification-only release when the notes output is missing* (S2),
https://github.com/zeroclaw-labs/zeroclaw/issues/13332 — which explains how v0.9.1 was briefly published with only provenance instructions. A related hardening PR is open: **#13408** — *ci(release): sign and notarize both macOS CLI archives*,
https://github.com/zeroclaw-labs/zeroclaw/pull/13408.

---

## 3. Project Progress

Merge/close volume was low (5 PRs closed), with one notable closure:

- **#11076 [CLOSED]** — `feat(tools): add agy_cli coding-CLI tool for Antigravity CLI`
  https://github.com/zeroclaw-labs/zeroclaw/pull/11076
  Adds delegation to Google's Antigravity CLI (`agy`) as a coding-CLI tool, reflecting the industry migration away from Gemini CLI. Closed 2026-12-15.

**In-flight work advancing today (high-comment/open, updated 12-15):**

- **#13084** — *feat(session): activate durable history across application entrances*
  https://github.com/zeroclaw-labs/zeroclaw/pull/13084 — durable typed session history unified across CLI/RPC/ACP/gateway/channels.
- **#12654** — *feat(webchat): wire ACP startup cutover and switch dashboard transport to /acp*
  https://github.com/zeroclaw-labs/zeroclaw/pull/12654 — dashboard transport migration with `acp_webchat_cutover` flag.
- **#12258** — *feat(tools): add sync sessions_prompt tool for inter-agent session prompting*
  https://github.com/zeroclaw-labs/zeroclaw/pull/12258 — cross-agent prompting with provenance forgery protection.
- **#13404 / #13406 / #13401 / #13400** — a coordinated live-config delivery series (SQLite pause/resume, CLI routing to running daemon, native policy recheck, Telegram token rotation), all targeting the V4 stack behind #13258.

---

## 4. Community Hot Topics

Ranked by comment count among items updated in the last 24h:

1. **#12697 [OPEN] — [Tracker]: Split zeroclaw-runtime into smaller crates** (7 comments, 👍1)
   https://github.com/zeroclaw-labs/zeroclaw/issues/12697
   *Underlying need:* compile times and modular ownership. The community wants a smaller, composable runtime surface, and this tracker is the coordination vehicle for sequencing PRs.

2. **#10884 [OPEN] — Streaming clients hard-code a 300s idle timeout that `timeout_secs` cannot raise** (3 comments)
   https://github.com/zeroclaw-labs/zeroclaw/issues/10884
   *Underlying need:* long first-token latency is common with reasoning-heavy providers; users need configurable idle timeouts instead of a compile-time constant.

3. **#10341 [OPEN] — [Tracker]: Goal Mode implementation roadmap** (3 comments)
   https://github.com/zeroclaw-labs/zeroclaw/issues/10341
   *Underlying need:* coordinated delivery of V1/V2 policy decisions for autonomous goal execution while keeping V3 visible but unapproved.

4. **#13258 [OPEN] — Switch agent models and update live settings on V4 in v0.9.2** (2 comments)
   https://github.com/zeroclaw-labs/zeroclaw/issues/13258
   *Underlying need:* hot-reconfiguration without restarting unrelated agents.

5. **#13361 / #13377 / #13305** (2 comments each) — provider alias probing, Qdrant write-ordering data loss, and Forgejo mention drop; see §5.
   - https://github.com/zeroclaw-labs/zeroclaw/issues/13361
   - https://github.com/zeroclaw-labs/zeroclaw/issues/13377
   - https://github.com/zeroclaw-labs/zeroclaw/issues/13305

---

## 5. Bugs & Stability

Ranked by severity; fix PR noted where one exists.

**S0 — Data loss / security risk**

- **#13377 [OPEN]** — *Qdrant memory update deletes the old note before writing the new one*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13377 — a failed write loses the prior note permanently. **No fix PR yet; needs urgent attention.**
- **#13308 [OPEN]** — *`memory clear` also deletes another agent's memory that has the same key*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13308 — cross-agent data destruction on SQLite. No fix PR linked.

**S1 — Workflow blocked**

- **#13333 [OPEN]** — *Cross-Platform Build retries reject archives from successful sibling targets*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13333 — retry logic breaks native plugin checks for unrelated targets.

**S2 — Degraded behavior**

- **#13379 [OPEN]** — *After `memory clear` empties SQLite memory, `memory reindex` restores cleared entries from the old snapshot*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13379 — **Fix PR open: #13399** (https://github.com/zeroclaw-labs/zeroclaw/pull/13399).
- **#13395 [OPEN]** — *Memory stored over RPC with a dotted `session_id` is not found after SQLite reopens*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13395 — persistence/list inconsistency.
- **#13390 [OPEN]** — *Markdown backend: `memory list` reads `data_dir` and does not show what the agent stored in its workspace*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13390 — listing/reading path mismatch.
- **#13389 [OPEN]** — *A daily log saved as UTF-16LE makes the Markdown memory list fail, even for Core only*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13389 — encoding-robustness gap; blocks the whole list on one malformed file.
- **#13309 [OPEN]** — *A note containing a snapshot key heading line is split into two memories on recovery*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13309 — delimiter-injection style corruption.
- **#13305 [OPEN]** — *Forgejo Git channel silently drops mentions in PR conversation comments*
  https://github.com/zeroclaw-labs/zeroclaw/issues/13305 — no logs, silent failure.
- **#12361 [OPEN]** — *Multi-turn fails with providers requiring `reasoning_content` in assistant history (Reflection AI / Beam)*
  https://github.com/zeroclaw-labs/zeroclaw/issues/12361 — `ChatMessage` lacks the field; blocking for that provider class.
- **#13332 [OPEN]** — *Stable can publish verification-only release when notes output is missing* (release CI).
  https://github.com/zeroclaw-labs/zeroclaw/issues/13332

**Related open fix PRs today:**
- **#13310** — *fix(memory): prevent SQLite from silently overwriting superseded memories* — https://github.com/zeroclaw-labs/zeroclaw/pull/13310
- **#13401** — *fix(tools): recheck native policy before dispatch* — https://github.com/zeroclaw-labs/zeroclaw/pull/13401
- **#13407** — *fix(config): treat quoted heredoc bodies as literal data in shell policy* — https://github.com/zeroclaw-labs/zeroclaw/pull/13407
- **#13115** — *fix(oidc): accept untyped introspection answers (fosite/Pocket ID)* — https://github.com/zeroclaw-labs/zeroclaw/pull/13115

> **Pattern note:** six of today's issues target the memory subsystem across three backends, suggesting missing edge-case and failure-injection test coverage rather than isolated defects.

---

## 6. Feature Requests & Roadmap Signals

- **#13383 — Add an `@reboot` cron job type** https://github.com/zeroclaw-labs/zeroclaw/issues/13383 — one-shot on service start.
- **#13397 — Podman launcher (remote + pod + storage volume) for the Docker runtime** https://github.com/zeroclaw-labs/zeroclaw/issues/13397 — rootless/remote-container hosts without a Docker daemon.
- **#13345 — Optional IANA timezone for SOP cron triggers** https://github.com/zeroclaw-labs/zeroclaw/issues/13345 — DST-safe local scheduling.
- **#13398 — Opt-in native text formatting for WeChat iLink** https://github.com/zeroclaw-labs/zeroclaw/pull/13398 (PR, `channels.wechat.<alias>.text_format`).
- **#13258 — V4 live settings / model switching (v0.9.2 target)** https://github.com/zeroclaw-labs/zeroclaw/issues/13258 — the 19 draft PRs form a clear release theme.
- **#12844 — Opt-in Codex backend for web search** https://github.com/zeroclaw-labs/zeroclaw/pull/12844 (blocked on logging prerequisite #13002).
- **#12707 — Daemon-held OIDC refresh grants for device sessions (ADR-017)** https://github.com/zeroclaw-labs/zeroclaw/issues/12707.

**Prediction:** v0.9.2 most likely ships the **V4 live-config** cluster (#13258, #13400, #13401, #13404, #13406) plus **durable session history** (#13084). Cron `@reboot` (#13383) and SOP timezones (#13345) are small, well-scoped candidates for the following minor; Podman (#13397) and OIDC refresh grants (#12707) look like v0.10.x tier work.

---

## 7. User Feedback Summary

**Pain points (from real reports):**
- *Trust in memory persistence is eroding* — a single reporter (`yakumo-hx`) filed five memory bugs in three days spanning Qdrant, SQLite, and Markdown, covering data loss (#13377, #13308), resurrection after clear (#13379), encoding fragility (#13389), and delimiter corruption (#13309).
- *Silent failures are worse than errors* — Forgejo mentions drop with no log line (#13305); Qdrant writes lose data on partial failure (#13377).
- *Configurability gaps bite power users* — the 300s idle timeout in #10884 is unraisable via config, and provider alias probing is blocked by a key-prefix guard (#13361) even though runtime works.
- *Dashboard/UI mismatch* — pairing codes are 32-char by default but the `PairingDialog` still caps at 6 digits (#12783), breaking onboarding.

**Satisfaction signals:** the steady stream of fix PRs and trackers, plus dependabot and contributor activity (10+ distinct authors in this window), suggests an engaged and trusting contributor base despite the bug volume.

---

## 8. Backlog Watch

Long-open items needing maintainer attention:

- **#10884** (created 2026-09-15, ~3 months open) — streaming idle timeout; community-visible config gap.
  https://github.com/zeroclaw-labs/zeroclaw/issues/10884
- **#10341** (created 2026-08-25) — Goal Mode roadmap; strategic, still coordinating.
  https://github.com/zeroclaw-labs/zeroclaw/issues/10341
- **#11620** — *Show message times in the ZeroCode transcript* (closed 12-14 after ~2 months). ✅ Resolved.
  https://github.com/zeroclaw-labs/zeroclaw/issues/11620
- **#12783** (created 2026-11-28) — 6-digit pairing dialog vs 32-char policy; follow-up to #11648, still open.
  https://github.com/zeroclaw-labs/zeroclaw/issues/12783
- **#11463** (created 2026-10-02, XL) — ZeroCode local file-write diffs; `needs-maintainer-review` label, open ~2.5 months.
  https://github.com/zeroclaw-labs/zeroclaw/pull/11463
- **#11999** (created 2026-10-23) — dependabot actions bump; `needs-maintainer-review`, open ~7 weeks.
  https://github.com/zeroclaw-labs/zeroclaw/pull/11999
- **#13305** (created 2026-12-13) — Forgejo mention drop; S2 and channel-scoped, no owner assigned yet.
  https://github.com/zeroclaw-labs/zeroclaw/issues/13305

**Recommendation:** prioritize assigning owners to the S0 memory items (#13377, #13308) and the long-stalled review queue (#11463, #11999), and consider a dedicated memory-testing epic given today's bug cluster.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*