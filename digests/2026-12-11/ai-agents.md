# OpenClaw Ecosystem Digest 2026-12-11

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-11 10:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-11

## 1. Today's Overview

OpenClaw shows **very high activity** today: 500 issues and 500 PRs updated in the last 24 hours, with 3 releases cut (two beta, one stable line v2026.12.8 covering 150 commits / 115 PRs / 37 contributors). The ratio of open-to-closed issues (309:191) and open-to-merged PRs (278:222) indicates a healthy but backlog-heavy maintenance posture — roughly 60% of touched items remain open. Stability themes dominate the top of the comment charts: Gateway hangs/startup timeouts, memory growth, session-state corruption, and message loss recur across multiple high-severity reports, many of them weeks old. On the positive side, significant fix PRs are actively in flight today (worktree snapshot handling, MCP tool-call integrity, stealth auth for spawned ACP children, secret redaction in config backups), suggesting maintainers are responding to the crash-loop cluster. A notable share of top issues carry `clawsweeper:needs-info` or `needs-maintainer-review` labels, which points to triage bandwidth, not reporter apathy, as the current bottleneck.

**Health assessment:** Active and productive, but with a persistent tail of P0/P1 stability regressions (Gateway startup hangs, RSS growth, provider-thread mismatches) that span releases 2026.9.x through 2026.12.x and are not yet closed.

---

## 2. Releases

### v2026.12.9-beta.3
- **Highlights:**
  - Application previews now stay separate from the Gateway ([#217182](https://github.com/openclaw/openclaw/pull/217182), thanks @joshavant).
  - Only administrators can create device setup codes ([#215520](https://github.com/openclaw/openclaw/pull/215520), thanks @joshavant) — **security-relevant hardening**.
  - Memory retention reduced for long streaming replies, finished agent runs, and completed Codex turns (addresses the class of memory/RSS concerns reported in [#182369](https://github.com/openclaw/openclaw/issues/182369)).
- **Breaking changes / migration notes:** None stated in the provided excerpt beyond the admin-only setup-code change, which may affect non-admin automation that previously issued setup codes.

### v2026.12.8 (stable line)
- 150 commits · 115 pull requests · 37 contributors.
- Release notes/changelog published at docs.openclaw.ai/releases; excerpt truncated, so downstream breaking changes cannot be confirmed from this data.

### v2026.12.9-beta.1
- **Highlights:**
  - Installed agents: sign in to Antigravity without leaving OpenClaw, with failure diagnostics ([#210956](https://github.com/openclaw/openclaw/pull/210956), [#212366](https://github.com/openclaw/openclaw/pull/212366), thanks @obviyus and @daniel-lxs).
  - Session history: searchable commands, failures, and file activity in past conversations ([#212668](https://github.com/openclaw/openclaw/pull/212668)).

**Release cadence read:** Rapid beta iteration (three tags in ~2 days) plus a stable minor indicates the project is shipping aggressively, likely in response to the open P0/P1 stability backlog.

---

## 3. Project Progress

The data window shows **222 PRs merged/closed** in 24h. Notable advances visible in the top-commented PR list include:

- **Secrets hygiene:** [#217380](https://github.com/openclaw/openclaw/pull/217380) — *remove migrated secrets from config backups* (closes [#217347](https://github.com/openclaw/openclaw/issues/217347)); fixes plaintext credentials persisting in `openclaw.json.bak` after `secrets apply`, and `secrets audit` reporting clean. Security-sensitive, likely-cherry-pick candidate.
- **Outbound delivery correctness:** [#212519](https://github.com/openclaw/openclaw/pull/212519) — restores the inbound plugin execution frame in the reply `beforeDeliver` hook (session-state integrity for plugin-scoped delivers).
- **ACP/Antigravity tool access:** [#218262](https://github.com/openclaw/openclaw/pull/218262) (closed) — allows Antigravity subagents to use OpenClaw tools via `call_mcp_tool` (fixes [#218261](https://github.com/openclaw/openclaw/issues/218261)); [#216805](https://github.com/openclaw/openclaw/pull/216805) — lets native ACP chats continue after conversation rewind.
- **Session/turn lifecycle:** [#217428](https://github.com/openclaw/openclaw/pull/217428) — stop leftover command processes when a turn is cancelled (flagged NOT READY by author); [#218031](https://github.com/openclaw/openclaw/pull/218031) — mid-turn messages can stop remaining parallel tool calls in `steer` mode (related [#163852](https://github.com/openclaw/openclaw/issues/163852)).
- **Correctness of spawned-agent metadata:** [#218180](https://github.com/openclaw/openclaw/pull/218180) — Gateway now shows the ACP child's real model instead of the parent's (fixes [#218142](https://github.com/openclaw/openclaw/issues/218142)).
- **UI reconnect robustness:** [#217645](https://github.com/openclaw/openclaw/pull/217645) and [#217646](https://github.com/openclaw/openclaw/pull/217646) — fix chat history resuming from stale cursors and replace stale rows on reconnect.
- **Automation reliability:** [#218325](https://github.com/openclaw/openclaw/pull/218325) — keep completed Activity recaps after model changes; [#218334](https://github.com/openclaw/openclaw/pull/218334) — scheduled Codex runs no longer marked failed when a search matches nothing.
- **Identity/security (large):** [#217426](https://github.com/openclaw/openclaw/pull/217426) — opt-in hybrid identity authentication (XL, security-sensitive), and [#218329](https://github.com/openclaw/openclaw/pull/218329) — archive completed trajectories before retention trims them (data-loss prevention, P1).

---

## 4. Community Hot Topics

Ranked by comment count (issue threads carry the most discussion this cycle):

| Rank | Item | Comments | Why it matters |
|---|---|---|---|
| 1 | [#178359](https://github.com/openclaw/openclaw/issues/178359) — `doctor --fix --non-interactive` idles 15+ min in repair prep | 49 | P1 crash-loop; **oldest and loudest thread** (created 2026-10-20). Doctor hangs on macOS and Linux ([#187900](https://github.com/openclaw/openclaw/issues/187900), 23c) block upgrades and repairs. |
| 2 | [#148707](https://github.com/openclaw/openclaw/issues/148707) — reply lost: "no active tool authority snapshot" on turn displacement | 24 | Session-state + message-loss regression from 2026.9.4; still open. |
| 3 | [#209164](https://github.com/openclaw/openclaw/issues/209164) (CLOSED) — memory provenance silently removes USER.md/MEMORY.md | 23 | Diamond-lobster rated; closed today — quarantine-change product decision landed. |
| 4 | [#187900](https://github.com/openclaw/openclaw/issues/187900) — doctor hangs indefinitely on Linux, all modes | 23 | Reinforces the doctor-hang cluster as the top blocker group. |
| 5 | [#152981](https://github.com/openclaw/openclaw/issues/152981) — Gateway startup hangs ~17 min at sidecars.model-runtime (P0) | 22 | Workspace-plugin/model-runtime publication timeout; ux-release-blocker. |
| 6 | [#185111](https://github.com/openclaw/openclaw/issues/185111) — large-session context reads scan full transcript (19–25s per snapshot) | 21 | Session state scale problem: diamond-lobster, source repro. |
| 7 | [#150238](https://github.com/openclaw/openclaw/issues/150238) — context budget/skip policy for Skill Workshop review | 21 | Product-decision needed; oversized sessions. |
| 8 | [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update keeps Gateway stopped ~19 min; downtime grows each release | 20 | Update-path reliability; host idle while activation stalls. |

**Underlying needs:** The top threads cluster into three operator pain families: (a) **repair/update paths that hang** (doctor, npm update, activation), (b) **session-state integrity under concurrency/scale** (turn displacement, large transcripts, resets), and (c) **memory/config trust semantics** (memory provenance — now addressed and closed). Operators clearly run OpenClaw as a long-lived systemd/launchd service with sizeable session histories; edge conditions in lifecycle transitions (standby thaw, update activation, pre-compaction flush) are the recurring failure surface.

---

## 5. Bugs & Stability

Reported/updated today, ranked by severity (P0 → P1), with fix-PR status:

**P0 — Release blockers / crash-loop:**
- [#152981](https://github.com/openclaw/openclaw/issues/152981) — Gateway startup hangs ~17 min at `sidecars.model-runtime`, then times out (Windows 11). *No linked fix PR visible.*
- [#190563](https://github.com/openclaw/openclaw/issues/190563) — Cannot resume paused Codex chat: provider review/native thread mismatch (regression). *Needs security review; no fix PR.*
- [#169844](https://github.com/openclaw/openclaw/issues/169844) — Control UI Gateway update on Windows hangs at "Activating," leaves Scheduled Task disabled and gateway stopped.
- [#141443](https://github.com/openclaw/openclaw/issues/141443) — Linux AppImage blank/black window on CachyOS Wayland (since 2026.8.2).
- [#214279](https://github.com/openclaw/openclaw/issues/214279) — macOS app: no menu bar icon/window; startup aborts on self-pending Gateway update trial (re-seeded every launch).
- [#216472](https://github.com/openclaw/openclaw/issues/216472) — Doctor refuses FTS tables with `SqliteSchemaMismatchError` (PRAGMA `table_xinfo` hidden FTS5 columns treated as extra). *Fix-shape clear; not repro on main.*

**P1 — Crash-loop / message-loss / session-state:**
- [#178359](https://github.com/openclaw/openclaw/issues/178359) — doctor `--fix` idle 15+ min (49 comments, needs-info).
- [#187900](https://github.com/openclaw/openclaw/issues/187900) — doctor hangs at title frame on Linux, all modes.
- [#148707](https://github.com/openclaw/openclaw/issues/148707) — reply lost with tool-authority snapshot error.
- [#182369](https://github.com/openclaw/openclaw/issues/182369) — Gateway RSS grows ~0.1 GiB/h off-heap; internal `rss_threshold` monitor never fires. *Partially mitigated by beta.3 retention reductions; issue remains open.*
- [#185111](https://github.com/openclaw/openclaw/issues/185111) — 19–25s context snapshot reads on 231k-event session.
- [#160060](https://github.com/openclaw/openclaw/issues/160060) — Windows Gateway silently dies ~54 min after standby thaw, no exit log/dump.
- [#153453](https://github.com/openclaw/openclaw/issues/153453) — WhatsApp replies delayed awaiting recovery after adapter switch.
- [#160762](https://github.com/openclaw/openclaw/issues/160762) — claude-cli + Telegram: mid-turn message dropped; drained prompt carries previous body.
- [#203979](https://github.com/openclaw/openclaw/issues/203979) — Telegram DM lane blocked up to 24h: cancelled pending input makes redelivery fail with idempotency-key conflict.
- [#203465](https://github.com/openclaw/openclaw/issues/203465) — `sessions_spawn` `runTimeoutSeconds` expiry on claude-cli child treated as model failure → whole child restarts on fallback (60s limit reported after 225s).
- [#211784](https://github.com/openclaw/openclaw/issues/211784) — cold transcript selection takes 5–130s per pass (SQL-bound).
- [#157605](https://github.com/openclaw/openclaw/issues/157605) — High sustained CPU 240–276% post-2026.9.6 (stuck `sessions.list` materialization).
- [#209888](https://github.com/openclaw/openclaw/issues/209888) — Background automation results poison session context (`openclawModelPlacement` never persisted).
- [#111631](https://github.com/openclaw/openclaw/issues/111631) — `sessions_spawn` subagents don't inherit parent `tools.profile` (docs contradict behavior).
- [#213920](https://github.com/openclaw/openclaw/issues/213920) — acpx native harness turns hit 360s reply watchdog, fail without transcript recorder, break non-ACP fallbacks.
- [#167667](https://github.com/openclaw/openclaw/issues/167667) — ChatGPT Responses tool continuation fails with "Rustponses cannot replay."

**P2 (notable):**
- [#211218](https://github.com/openclaw/openclaw/issues/211218) — GitHub publication fails after 2026.12.1 upgrade: missing `verified_email_json` column (SQLite schema drift across upgrade).
- [#210520](https://github.com/openclaw/openclaw/issues/210520) — Update failure outcome report (2026.12.1).
- [#205202](https://github.com/openclaw/openclaw/issues/205202) (CLOSED) — 2026.11.9→2026.11.10 update blocked by Doctor legacy-main migration failure (addressed; a companion UX fix is in [#205767](https://github.com/openclaw/openclaw/pull/205767)).
- [#200747](https://github.com/openclaw/openclaw/issues/200747) — npm `EIDLETIMEOUT` on large installs (default fetch timeout too low).
- [#195256](https://github.com/openclaw/openclaw/issues/195256) — Usage footer sent as standalone message when final reply deduped.
- [#127195](https://github.com/openclaw/openclaw/issues/127195) — 16 call sites emit identical "changed while starting work" error with no reason code (observability debt).
- [#160494](https://github.com/openclaw/openclaw/issues/160494) — cron run rejected at admission on session rotation; every retry re-enters rejection.

**Closed fixed today (positive):** [#96242](https://github.com/openclaw/openclaw/issues/96242) (duplicate Telegram messages), [#91456](https://github.com/openclaw/openclaw/issues/91456) (Telegram DM lane guarded after timeout), [#208118](https://github.com/openclaw/openclaw/issues/208118) (duplicate destination transcript rows), [#208686](https://github.com/openclaw/openclaw/issues/208686) (`AsyncWorkScopeClosedError` after scheduler work scope drained), [#212774](https://github.com/openclaw/openclaw/issues/212774) (pre-compaction memory flush on >64 MiB sessions), [#214279-adjacent metrics], plus the diamond-lobster memory-provenance [#209164](https://github.com/openclaw/openclaw/issues/209164).

**Assessment:** The bug distribution is heavily weighted to **lifecycle transitions** (startup, update/activation, standby thaw, reset/compaction) and **concurrency at scale**, not to core feature logic. Several fixes exist ([#217428](https://github.com/openclaw/openclaw/pull/217428), [#217380](https://github.com/openclaw/openclaw/pull/217380), [#218262](https://github.com/openclaw/openclaw/pull/218262)), but the doctor-hang cluster (three top-50 issues, 80+ combined comments) has no clearly linked merged fix yet — the single biggest stability risk.

---

## 6. Feature Requests & Roadmap Signals

Requests visible with traction today, mapped to likely next-version candidates:

- **Masked secrets — prevent agents from reading raw API keys** ([#10659](https://github.com/openclaw/openclaw/issues/10659), 15c, 4👍, diamond-lobster, since Feb 2026). High security value; fits the "hybrid identity" theme of [#217426](https://github.com/openclaw/openclaw/pull/217426). *Moderate likelihood soon, but requires product decision.*
- **Fix `exec` not inheriting `skills.entries.*.env`** ([#31583](https://github.com/openclaw/openclaw/issues/31583), 15c, 2👍, linked PR open). Regression-class; likely to land as a targeted fix.
- **MCP event consumption → start an agent run per event** ([#166586](https://github.com/openclaw/openclaw/issues/166586), closed) — signals demand for event-driven agents; watch for a follow-up proposal.
- **Model catalogs by role/person** ([#217189](https://github.com/openclaw/openclaw/issues/217189), closed) — shared-Gateway admin controls; trend toward multi-tenant/team deployments.
- **Context budget/skip policy for Skill Workshop Experience Review** ([#150238](https://github.com/openclaw/openclaw/issues/150238), 21c) — anticipates oversized-session governance.
- **Usage footer to expose auth profile (`model.auth_label`)** ([#169428](https://github.com/openclaw/open

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot date: 2026-12-11** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape has entered a **post-major-release hardening phase**, where breadth of capability now outpaces stability guarantees. OpenClaw, Hermes Agent, and QwenPaw are all shipping rapidly (multiple beta/stable tags within 48–72 hours), but each carries a visible tail of P0/P1 lifecycle regressions—gateway hangs, session-state corruption, desktop crashes, and silent message loss. ZeroClaw, by contrast, is in a **maintenance-and-refactor cycle** oriented toward a v1.0.0 foundation, with maintainer bandwidth as the binding constraint. Across all projects, the community is pushing the same architectural frontier: **multi-agent, multi-profile, multi-tenant orchestration**, and the seams—credential scoping, dispatcher caps, relay identity, long-task timeouts—are where failures concentrate. IronClaw remains an outlier with near-zero activity in this window, representing a development-stall risk rather than a competitive signal.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Open:Closed Ratio | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | ~60:40 (issues), ~55:45 (PRs) | 3 releases in ~2 days (v2026.12.9-beta.3, v2026.12.8 stable, v2026.12.9-beta.1) | **7.5 / 10** |
| **Hermes Agent** | 50 | 50 | ~96:4 | 3 releases (v1.0.1, v1.0.2, canary) | **6.5 / 10** |
| **QwenPaw** | 16 | 46 | ~52:48 (PRs) | v2.3.1-beta.3 (beta stabilization) | **7.0 / 10** |
| **ZeroClaw** | 36 | 50 | ~81:19 (issues), ~90:10 (PRs) | No release (v0.9.0 last ref; v1.0.0 tracked) | **6.0 / 10** |
| **IronClaw** | 1 | 0 | 100:0 | No release | **2.5 / 10** |

\*Health score is a composite of activity velocity, fix-PR responsiveness, backlog age, release cadence, and severity of open P0/P1 items. Scores are relative, not absolute.

**Key read:** OpenClaw operates at **~10× the throughput** of any peer, but its absolute backlog volume is also the largest. QwenPaw shows the healthiest *fix-to-bug ratio* (3 of top 5 high-severity bugs already have fix PRs). ZeroClaw and Hermes both display concerning open:closed ratios indicating triage is not keeping pace with intake.

---

## 3. OpenClaw's Position

**Advantages vs peers:**
- **Scale & ecosystem gravity:** 500 issues + 500 PRs updated in 24h is roughly an order of magnitude above Hermes/ZeroClaw and two orders above IronClaw. This is the de facto reference implementation for the category.
- **Release velocity:** Three tags in ~48 hours (two beta, one stable covering 150 commits / 115 PRs / 37 contributors) demonstrates mature CI/CD and a large contributor base.
- **Security posture leadership:** Proactive hardening (admin-only device setup codes, secret redaction in config backups, opt-in hybrid identity auth #217426, trajectory archival #218329) sets the bar peers are still approaching.
- **Breadth of integration:** ACP/Antigravity, Codex, MCP tool-call integrity, multi-channel (Telegram, WhatsApp, Slack) — none of the peers match this surface area.

**Technical approach differences:**
- OpenClaw runs as a **long-lived Gateway service** (systemd/launchd) with explicit lifecycle states (standby thaw, update activation, pre-compaction flush). This architecture delivers power but concentrates failures at *transition boundaries*—confirmed by the doctor-hang, npm-update-stall, and activation-timeout clusters.
- Peers lean lighter: Hermes emphasizes a Desktop client + relay model; ZeroClaw is actively **decomposing a monolith** (`zeroclaw-runtime` → smaller crates); QwenPaw is desktop/installer-centric.

**Community size comparison:**
- OpenClaw: ~37 contributors active *in a single stable release cycle* alone; top issue threads reach 49 comments.
- Hermes: High engagement but concentrated (top thread 12 comments); ~2 PRs merged in 24h vs 50 touched.
- ZeroClaw/QwenPaw: Smaller, technically sophisticated contributor bases (ZeroClaw shows maintainer-driven RFCs; QwenPaw shows first-time contributors — a positive leading indicator).
- IronClaw: Effectively dormant in this window.

**Verdict:** OpenClaw is the **market-defining project** and the correct reference for architectural patterns, but its stability tail (doctor-hang cluster: 3 top-50 issues, 80+ comments, no merged fix) is a genuine competitive vulnerability for operators choosing a production base.

---

## 4. Shared Technical Focus Areas

The following requirements emerge **independently across multiple projects**, which makes them the strongest signal of genuine market demand:

| Theme | Projects | Specific Needs |
|---|---|---|
| **Session-state integrity under interruption/concurrency** | OpenClaw (#148707 tool-authority snapshot, #185111 slow snapshots), Hermes (#167358 position-keyed transcripts, #141569 compaction wedge), ZeroClaw (#8794 mid-work context erasure) | Durable, ID-keyed session state; graceful stop/rewind semantics; no silent work loss |
| **Silent failure elimination / observability** | OpenClaw (#127195 identical errors, no reason codes), Hermes (#167593 disappearing answers), ZeroClaw (#9779 sops_dir, #13248/#13249 log/trace loss) | Fail-loud behavior; reason codes; durable log/trace queues |
| **Credential scoping & agent-safe secrets** | OpenClaw (#10659 masked secrets, #217380 backup redaction), ZeroClaw (#12422 scoped outbound creds, #12373 write-only WebUI), QwenPaw (#7119 0o600 master key) | Agents use credentials *without* exposing them to model context; operator-managed grants |
| **Multi-profile / multi-agent orchestration** | OpenClaw (ACP children, #111631 tools.profile inheritance), Hermes (#146035 relay mailbox, #167238 profile grouping), ZeroClaw (#11712 A2A crate) | Fleet-level identity, per-profile scheduling, bounded spawning |
| **Long-running task timeouts & lifecycle** | OpenClaw (#203465 runTimeoutSeconds), Hermes (#78007 120s vs 300s A2A), ZeroClaw (#13261 live model changes) | Configurable, honest timeouts; no spurious failure escalation |
| **Windows / cross-platform parity** | OpenClaw (#190563, #169844 activation hangs), QwenPaw (#6534 NSIS loop, #7312 stdin hang, #8000 double-launch), ZeroClaw (#13238 SCM service, #11827 process-tree) | Consistent install/update/run behavior outside Linux/macOS |
| **Resource growth / memory & disk hygiene** | OpenClaw (#182369 RSS growth), Hermes (#143577 1.0 GB cache), QwenPaw (harness file isolation #9070) | Bounded memory under streaming; prunable caches; project-root cleanliness |

**Synthesis:** The recurring failure surface is **lifecycle transitions and concurrency at scale**, not core feature logic. Every project's hardest bugs live at startup, update, thaw, stop, compaction, and profile-switch boundaries.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Primary focus** | General-purpose gateway/platform; breadth of integrations | Desktop-centric assistant + plugin catalog ecosystem | Desktop app + scheduled/inbox automation | Security-hardened runtime + A2A protocol | Narrow Discord/WASM deployment |
| **Target user** | Operators running long-lived services; power users; teams | Individual power users running profile fleets | Desktop end-users, some enterprise | Security-conscious operators, Rust-centric devs | QA / early deployment testers |
| **Architecture** | Monolithic Gateway with sidecars, plugin hook frames | Desktop client + relay + cloud + plugin catalog | Tauri desktop, CLI, harness-switching | Rust workspace being split into crates | WASM channel + Tokio runtime |
| **Differentiator** | Integration surface + identity/auth depth | Plugin catalog velocity + multi-profile sessions | Harness switching (built-in/Codex/Claude Code) + cron/inbox | Scoped credentials + OIDC + supply-chain rigor | None observable today |
| **Weakest flank** | Stability tail; triage bandwidth | Post-v1.0 Desktop UX regressions; 96% open ratio | Windows platform reliability | Review latency; 4-month-old P1-accepted bugs | Total inactivity |
| **Governance signal** | Maintainer-labeled triage (needs-info/review) | Catalog rule-5 intake governance | Release Duty verification issues (#9208) | Roadmap tracker #12712 (v1.0.0) | None |

**Notable strategic divergence:** ZeroClaw is the only project treating **credential scoping as a first-class RFC-gated foundation** before expanding catalog work—an architecturally mature choice. QwenPaw is the only one pursuing **runtime harness-switching** (a distinct bet on model-agnostic execution). Hermes is the only one betting heavily on a **plugin catalog as the growth engine**. OpenClaw leads on **integration breadth and security hardening** but has not consolidated its stability posture.

---

## 6. Community Momentum & Maturity

**Activity tiers:**
- **Tier 1 — Hyperactive (industry anchor):** *OpenClaw.* 500/500 in 24h. Rapid iteration, but a durable P0/P1 tail.
- **Tier 2 — Rapidly iterating (post-major-release):** *Hermes Agent, QwenPaw.* Both within days of a major/stable milestone; both showing classic strain (high open ratios, cross-cutting regressions). Hermes is broader but more volatile; QwenPaw is narrower but shows faster fix responsiveness.
- **Tier 3 — Maintenance/refactor (pre-v1.0):** *ZeroClaw.* Consolidating architecture, security-hardening, and formalizing release cadence. Bandwidth-constrained; P1 items aging 4+ months.
- **Tier 4 — Stalled:** *IronClaw.* Single issue touched in 24h; no PRs, no releases. Development velocity effectively zero.

**Maturity assessment:**
- **Most mature release engineering:** OpenClaw (37 contributors, stable + beta discipline).
- **Most mature contributor onboarding:** QwenPaw (multiple first-time contributors landing accepted PRs).
- **Most mature architectural planning:** ZeroClaw (RFC process, crate decomposition, v1.0 tracker).
- **Least mature (risk):** IronClaw — a 7-month-old high-severity production bug (#4030, 100% CPU Tokio pin) with one comment and no fix is a serious trust erosion signal.

---

## 7. Trend Signals

**For AI agent developers and technical decision-makers:**

1. **"Lifecycle transition" is the new reliability frontier.** Startup, update, thaw, stop, compaction, and profile-switch boundaries produce the majority of P0/P1 bugs across all projects. Design for these states explicitly (idempotent resume, durable state checkpoints, reason-coded errors) rather than treating them as edge cases.

2. **Silent failure is the #1 trust killer.** Users across OpenClaw, Hermes, and ZeroClaw independently complain about operations that fail with "no error, no warning, no log line." Fail-loud defaults and structured reason codes are becoming table stakes.

3. **Credential scoping is the defining security architecture question.** The industry is converging on agents that *use* secrets without *seeing* them (masking, write-only credential stores, scoped outbound grants). ZeroClaw's RFC-gated approach and OpenClaw's masked-secrets request (#10659) point to where the category is heading.

4. **Multi-profile, multi-machine orchestration is the breakout use case—and the weakest layer.** Users are running 6–7 agent profiles in production fleets. Relay identity ambiguity, dispatcher cap bypasses, and A2A timeouts are the seams. Address them or watch adoption stall at single-agent scale.

5. **Platform parity (especially Windows) is an adoption gate.** Installer loops, path corruption, stdin hangs, and update activation failures recur across OpenClaw, QwenPaw, and ZeroClaw. Linux/macOS-first development leaves a large user segment underserved.

6. **Session state must be ID-keyed and interruption-safe.** Position-keyed UI state (Hermes #167358), context erasure on stop (ZeroClaw #8794), and snapshot authority loss (OpenClaw #148707) all trace to the same root: session state is treated as transient rather than durable.

7. **Resource hygiene is a silent operational tax.** Unbounded RSS growth, unpruned 1 GB caches, and harness-file pollution of project roots are recurring operator complaints. Bounded memory and prunable artifacts are quality-of-life features that drive retention.

8. **Triage bandwidth is the real bottleneck—not contributor supply.** OpenClaw, ZeroClaw, and Hermes all show high open:closed ratios and PRs blocked on `needs-author-action` or awaiting review for 30–67 days. For a healthy ecosystem, **maintainer capacity, not issue intake, is the scarce resource**—and projects that automate triage or expand reviewer ranks will out-compete those that don't.

---

*Report compiled from 2026-12-11 GitHub activity digests for OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw. Metrics reflect trailing 24-hour windows. Health scores are qualitative composites intended for comparative, not absolute, use.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-11** | Repository: [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent is in an intense post-v1.0 stabilization and ecosystem-expansion phase. Activity is very high: 50 issues and 50 PRs were touched in the last 24 hours, with roughly 96% of each remaining open — a ratio that suggests the maintainers are currently triaging and accumulating work rather than clearing it. Three releases landed in two days (v1.0.1, v1.0.2, plus a canary), signaling a rapid patch cadence to get v1.0 desktop builds into users' hands. The PR queue is dominated by a wave of *plugin-catalog* submissions (Venice, Telnyx, Taskade, CCXT, Tripo, Kratos, etc.), showing the plugin ecosystem is becoming a major growth vector. At the same time, a substantial backlog of P1/P2 bugs — particularly around Desktop transcript rendering, messaging relays, and the Kanban dispatcher — is being actively re-surfaced by users, indicating that v1.0's breadth has outpaced some stability guarantees.

**Health assessment:** Growing fast, community-engaged, but showing classic post-major-release strain — high open-to-close ratio and several cross-cutting P1/P2 regressions.

---

## 2. Releases

Three releases in the window:

### v1.0.2 — "Desktop builds" patch
- **Released:** December 10, 2026
- **What it ships:** The desktop binaries that v1.0.1 omitted — macOS `.dmg`/`.zip`, Windows installers (x64, arm64, universal), Linux AppImages (x64/arm64), plus the Microsoft Store app, Docker, and the CLI/installer bundle.
- **Breaking changes:** None described (patch release).
- **Migration notes:** None required; this completes the v1.0.1 artifact set rather than changing behavior.

### v1.0.1 — Consolidated stable rollup
- **Released:** December 10, 2026
- **What it ships:** Rolls up ~311 PRs merged since v1.0.0 into a stable tag for the GitHub release (CLI + installers), Microsoft Store app, Docker, and Hermes Cloud. **Full curated notes are deferred to v1.1.0.**
- **Breaking changes:** Not itemized in the release body — worth flagging that users upgrading from v1.0.0 should review v1.1.0 notes when published.
- **Migration notes:** None in body; the ~311-PR delta means behavior drift is likely and review is advised.

### canary.20261211T065518Z-v1.0.1 — Canary build
- **Released:** December 11, 2026
- **What it ships:** Canary channel build of v1.0.1 with the desktop download table (macOS Apple Silicon DMG among them).
- **Migration notes:** Canary channel — for early testers only.

**Takeaway:** Release engineering is healthy and fast, but the volume of untagged behavior change in v1.0.1 is a documentation risk until v1.1.0 notes land.

---

## 3. Project Progress

Only **2 PRs** were merged/closed in the last 24h (of 50 touched), so today's headline is **catalog intake, not code landing**. Notable open/advancing work:

| PR | Title | Signal |
|---|---|---|
| [#168023](https://github.com/NousResearch/hermes-agent/pull/168023) | fix(desktop): tab-strip "+" opens in Home, project draft stays in its project | Direct fix for Desktop UX regression (mirrors issue #168002) |
| [#168048](https://github.com/NousResearch/hermes-agent/pull/168048) | feat(auth): track Anthropic OAuth login age, warn before refresh grant dies | Reliability fix for headless gateways |
| [#168046](https://github.com/NousResearch/hermes-agent/pull/168046) | plugin-catalog: land 6 approved entries whose own PRs can't carry them | Maintainer unblocking the catalog backlog |
| [#163423](https://github.com/NousResearch/hermes-agent/pull/163423) | feat(plugin-catalog): pin tripo to 0.1.2 | Verified-tier plugin upkeep |
| [#166469](https://github.com/NousResearch/hermes-agent/pull/166469) | fix(catalog): update Ando platform to v0.2.16 for Hermes 1.0 | Compatibility migration off retired MCP OAuth aliases |
| [#166498](https://github.com/NousResearch/hermes-agent/pull/166498) / [#166616](https://github.com/NousResearch/hermes-agent/pull/166616) | venice 1.1.0 bump / whale re-pin + banner | Version hygiene across catalog |

**Closed issues today (2):**
- [#138350](https://github.com/NousResearch/hermes-agent/issues/138350) — Legacy `dashboard` spawn never registers shell hooks (config.yaml `hooks:` inert for Desktop-hosted sessions). **Security/compatibility-relevant fix landed.**
- [#162916](https://github.com/NousResearch/hermes-agent/issues/162916) — ChartRunner plugin re-listing after rule-20 delisting. **Catalog governance in action.**

**Net:** The most meaningful *code* progress today is the Desktop tab-strip/Home fix and the auth-refresh warning; everything else is ecosystem maintenance.

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[#146035](https://github.com/NousResearch/hermes-agent/issues/146035)** (12 comments) — *Bot-relay mailbox is root-ambiguous; profile-scoped writes split the relay and stall cross-machine agent DMs.* P2, `comp/gateway`, `tool/file`, `area/profiles`.
   - **Underlying need:** Multi-machine, multi-profile agent-to-agent messaging is a flagship use case, and the relay's storage root is ambiguous. Users are effectively running distributed agents and hitting a foundational identity/location bug.

2. **[#143222](https://github.com/NousResearch/hermes-agent/issues/143222)** (11 comments) — *Kanban `/dispatch` bypasses `max_in_progress` caps.* P2.
   - **Underlying need:** Users want *bounded* autonomous spawning. A dashboard nudge that ignores caps means a single click can flood a queue — a real cost/runaway control concern.

3. **[#147756](https://github.com/NousResearch/hermes-agent/issues/147756)** (11 comments) — *Desktop Bot relay strands settled replies without an outbox push.* P2, `comp/desktop`.
   - **Underlying need:** Reliability of the Desktop relay — replies that "settle" but never get delivered erode trust in the whole Desktop agent loop.

4. **[#20143](https://github.com/NousResearch/hermes-agent/issues/20143)** (8 comments) — *WhatsApp self-chat mode drops user's own group messages.* P2, `platform/whatsapp`.
   - **Underlying need:** Group/self-chat workflows on WhatsApp are a top request; the bridge's `fromMe` drop is a hard blocker.

5. **[#78007](https://github.com/NousResearch/hermes-agent/issues/78007)** (6 comments) — *A2A long tasks can never complete (120s client timeout vs 300s server window).*
   - **Underlying need:** Long-running inter-agent tasks need configurable timeouts; the hard-coded 120s client cap makes A2A unusable for real work.

**Pattern:** The hottest topics are all **multi-agent / multi-profile plumbing** — relay mailboxes, dispatcher caps, A2A timeouts, per-profile cron. This is the community pushing Hermes from a single-agent assistant toward a fleet orchestrator, and the seams are showing.

---

## 5. Bugs & Stability

**New / re-surfaced today, ranked by severity:**

| Severity | Issue | Area | Summary | Fix PR? |
|---|---|---|---|---|
| **P1** | [#167358](https://github.com/NousResearch/hermes-agent/issues/167358) | Desktop chat | Transcript messages keyed by **position** → partial replies, hidden interim answers, and `useClientLookup` double-unmount **renderer crashes** on v1.0.0 | No |
| **P1-ish (P2)** | [#167593](https://github.com/NousResearch/hermes-agent/issues/167593) | Desktop chat | Final answer followed by a background-process notice folds into "Worked for…" and **disappears** (data loss in UI) | No |
| P2 | [#163... #167961](https://github.com/NousResearch/hermes-agent/issues/167961) | Cron / profiles | Cron in a named profile with its own timezone **fires only every second occurrence** (timezone repair re-anchors each run) | No |
| P2 | [#168037](https://github.com/NousResearch/hermes-agent/issues/168037) | MCP | Elicitation consent form re-asked **on every call** (no `remember_key`) | No |
| P2 | [#168026](https://github.com/NousResearch/hermes-agent/issues/168026) | Dashboard/Webapp | Redesigned Webapp **hides folder menu / Change working directory** for existing chats | Possibly #168023 |
| P2 | [#167578](https://github.com/NousResearch/hermes-agent/issues/167578) | Desktop sessions | "Reopen last chat" gates remembered-session writes by active agent → **never restores cross-agent chat** | No |
| P2 | [#168002](https://github.com/NousResearch/hermes-agent/issues/168002) | Desktop | Chat started from **Home** lands in an auto-folder project and looks lost | [#168023](https://github.com/NousResearch/hermes-agent/pull/168023) |
| P2 (security) | [#168041](https://github.com/NousResearch/hermes-agent/issues/168041) | CLI / auth | **First-run setup silently skipped**; Anthropic env key + Claude Code subscription auto-adopted without consent (Windows MSIX, v1.0.0) | No |
| P2 | [#149870](https://github.com/NousResearch/hermes-agent/issues/149870) | Gateway | Desktop model switch writes **no `model_switch` row** → model never told, GUI never shows "model changed" | No |

**Earlier-reported but still-active regressions (P2–P3):** [#147342](https://github.com/NousResearch/hermes-agent/issues/147342) Slack duplicate event → double turn; [#141569](https://github.com/NousResearch/hermes-agent/issues/141569) compaction leaves a tool-call group ahead of the summary, **wedging sessions**; [#150076](https://github.com/NousResearch/hermes-agent/issues/150076) background terminal spawns miss `DISPLAY`/`XAUTHORITY` so GUI apps fail; [#121651](https://github.com/NousResearch/hermes-agent/issues/121651) rejected `complete` silently releases an auth/quota hold.

**Assessment:** The Desktop client, freshly released at v1.0.0/v1.0.2, is the **concentrated risk area** — #167358 (crash-adjacent) and #167593 (answer loss) are the two most concerning for end users. The first-run setup security behavior (#168041) also deserves fast maintainer attention. Almost none of today's bugs have a fix PR yet except the Home/tab-strip one.

---

## 6. Feature Requests & Roadmap Signals

| Issue | Request | Likelihood for v1.1 |
|---|---|---|
| [#167238](https://github.com/NousResearch/hermes-agent/issues/167238) | Desktop redesign: **group by Agents/Sessions/Projects** + global status sort so "Needs input" surfaces first | Medium-High — pure frontend, high UX value |
| [#168045](https://github.com/NousResearch/hermes-agent/issues/168045) | **Native authenticated fresh-session** for existing Telegram/Discord chats (no `/new` from user) | Medium — operator-facing, aligns with multi-profile push |
| [#165084](https://github.com/NousResearch/hermes-agent/issues/165084) | Repetition-loop error card should hint **"model too small for agent prompt"**; stop `retryable:true` futile retries | Medium — local-model users are vocal |
| [#168035](https://github.com/NousResearch/hermes-agent/issues/168035) | Redesigned Desktop is **hard to use** (always-visible tab strip, mixed profiles, hidden classic toggle) | High — direct backlash to v1.0 redesign |
| [#166777](https://github.com/NousResearch/hermes-agent/pull/166777), [#166721](https://github.com/NousResearch/hermes-agent/pull/166721), [#166528](https://github.com/NousResearch/hermes-agent/pull/166528), [#166714](https://github.com/NousResearch/hermes-agent/pull/166714), [#166711](https://github.com/NousResearch/hermes-agent/pull/166711), [#166499](https://github.com/NousResearch/hermes-agent/pull/166499), [#167588](https://github.com/NousResearch/hermes-agent/pull/167588), [#166347](https://github.com/NousResearch/hermes-agent/pull/166347) | **Plugin catalog expansion**: Venice search/media, Telnyx SMS/ClawTalk, Taskade, Cysuo provider, CCXT (x2), SuperSearch | High — catalog rule 5 is accelerating intake |

**Prediction:** v1.1.0 will likely (a) close out the deferred curated v1.0.1 notes, (b) ship Desktop UI fixes for the tab-strip/Home class of bugs (#168023-style), and (c) land a large batch of catalog entries. The multi-profile session-grouping request (#167238) is the most likely *net-new* UI feature.

---

## 7. User Feedback Summary

**Pain points (strongest signals):**
- **Multi-profile / multi-agent friction is the #1 theme.** Users run 6–7 agent profiles across projects ([#167238](https://github.com/NousResearch/hermes-agent/issues/167238)) and the Desktop/session layer doesn't model this well: cross-agent chat restore fails (#167578), chats from Home get misfiled (#168002), and relay/profiles split (#146035).
- **Desktop v1.0 regression dissatisfaction.** The redesign is being called "hard to use" (#168035), with tab strips everywhere, mixed profiles, and a hidden classic-mode toggle. Two answer-visibility bugs (#167593, #167358) compound the frustration and one crashes the renderer.
- **Trust in delivery/receipt is shaky.** WhatsApp silent drops (#20143, #146426), Feishu duplicate sends (#121108), and Slack double-turns (#147342) mean users can't be sure a message arrived once and only once — a serious issue for agents acting on their behalf.
- **Local/small-model users feel underserved.** Repetition-loop errors blame the provider rather than telling the user the model is too small for the agent prompt (#165084).
- **Setup/consent surprise.** A fresh Windows install silently skipped first-run setup and bound credentials (#168041) — a trust and security concern.

**Positive signals:** Rapid patch cadence (3 releases in 2 days), active maintainer triage of the catalog (unblocking 6 approved entries in #168046), and an engaged plugin ecosystem (Venice, Telnyx, CCXT, Taskade, Tripo, Ando). Users clearly *like the product enough to run it in production fleets* — which is precisely why the plumbing bugs are being reported so vocally.

---

## 8. Backlog Watch

Long-lived, important issues still open and needing maintainer prioritization:

| Age | Issue | Why it matters |
|---|---|---|
| ~7 months (May 2026) | [#20143](https://github.com/NousResearch/hermes-agent/issues/20143) WhatsApp self-chat drops group messages | Platform parity blocker; 8 comments, no fix in sight |
| ~5 months (Jul 2026) | [#56767](https://github.com/NousResearch/hermes-agent/issues/56767) WhatsApp adapter ignores `WHATSAPP_GROUP_ALLOW_FROM` env | Migration regression from built-in→plugin adapter |
| ~4 months (Aug 2026) | [#78007](https://github.com/NousResearch/hermes-agent/issues/78007) A2A 120s client vs 300s server timeout | Makes long multi-agent tasks *impossible* |
| ~4 months (Aug 2026) | [#80231](https://github.com/NousResearch/hermes-agent/issues/80231) `active_pr` respawn guard blocks legitimate merge-gate/review tasks | Kanban automation deadlock |
| ~3 months (Sep 2026) | [#121651](https://github.com/NousResearch/hermes-agent/issues/121651) Rejected `complete` silently releases auth/quota hold | State-corruption in the dispatcher |
| ~2 months (Oct 2026) | [#143577](https://github.com/NousResearch/hermes-agent/issues/143577) `~/.hermes/cache/uv/` is 1.0 GB and outside every pruner | Disk-growth footgun; `hermes doctor` gives no remedy; 6 comments |
| ~2 months (Oct 2026) | [#138350](https://github.com/NousResearch/hermes-agent/issues/138350) — **CLOSED 2026-12-11** | Good sign: a long-running security/compat item was resolved |

**Maintainer attention recommended on:** the WhatsApp cluster (#20143, #56767, #146426), the A2A timeout (#78007), and the Kanban guard/state trio (#80231, #121651, #155673) — these are all high-comment, low-movement issues where user workarounds are clearly failing.

---

*Digest generated from GitHub activity on 2026-12-11. Counts reflect issues/PRs updated in the trailing 24h; "today's fix PRs" are identified by links in the item text. All links point to NousResearch/hermes-agent.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-11

## 1. Today's Overview

IronClaw shows **minimal activity** over the past 24 hours, with only a single issue receiving an update and zero pull requests or releases. The project's development velocity appears stalled today, though this may reflect normal fluctuation rather than a systemic issue. The lone active item is a long-standing QA bug report (#4030) originally filed on 2026-05-25 — nearly seven months ago — flagging a Discord channel failure with 100% CPU usage from Tokio workers. The fact that this issue is still open and only now being re-touched suggests either slow triage or a hard-to-reproduce defect. Overall project health is **neutral-to-concerning** pending additional data points.

## 2. Releases

No new releases in the last 24 hours. Nothing to report.

## 3. Project Progress

No pull requests were opened, merged, or closed today. There is **no measurable forward progress** on code changes in this window, which limits any assessment of feature advancement or bug fixes.

## 4. Community Hot Topics

Only one item shows activity:

- **[Issue #4030](https://github.com/nearai/ironclaw/issues/4030)** — *[QA] Discord channel stops replying while ironclaw stays active with tokio workers pinned at 100% CPU*
  - Author: `sanghyunna` | Status: OPEN | Comments: 1 | 👍: 0 | Updated: 2026-12-11

**Underlying need:** This issue touches the critical intersection of the Discord WASM channel, tool execution, and the `build_software` subsystem. Users deploying IronClaw as a long-running service (systemd) expect reliable message handling; a silent reply failure combined with runaway CPU indicates a likely async runtime deadlock, runaway loop, or unhandled panic inside a Tokio task. The low comment count (1) suggests maintainers have not yet engaged deeply — a potential red flag for a high-impact reliability bug.

## 5. Bugs & Stability

| Severity | Item | Notes |
|----------|------|-------|
| **High** | [Issue #4030](https://github.com/nearai/ironclaw/issues/4030) — Discord channel stops replying, Tokio workers pinned at 100% CPU | Reproducible per author (systemd + Discord WASM channel + `build_software`). No fix PR exists. Open for ~7 months. |

**Assessment:** The 100% CPU pin with silent service degradation is a serious stability concern for production deployments. The long open duration without a linked fix PR indicates this may require maintainer prioritization. No crashes or regressions were newly reported today.

## 6. Feature Requests & Roadmap Signals

No new feature requests were filed or updated today. The only active issue is a bug report, not a feature ask. Without additional roadmap signals, no predictions can be made about the next version's contents from this dataset alone.

## 7. User Feedback Summary

The single piece of user feedback captured today comes from a QA tester running IronClaw locally via systemd with the Discord WASM channel enabled. The **pain point** is clear: reliability degradation over time in long-running deployments — the agent remains "alive" but stops functioning, a failure mode that is particularly difficult to diagnose operationally. Satisfaction is implicitly **negative** on this specific workflow. No positive feedback was recorded in this window.

## 8. Backlog Watch

- **[Issue #4030](https://github.com/nearai/ironclaw/issues/4030)** — **High priority.** Open since 2026-05-25, only 1 comment, no linked PR, and re-touched on 2026-12-11. This is the strongest candidate for maintainer attention: it is a production-impacting reliability bug in a core integration (Discord) with a plausible root cause in the Tokio runtime layer. The long silence risks eroding contributor and user trust.

---

*Data source: github.com/nearai/ironclaw — snapshot for 2026-12-11. All counts reflect a 24-hour window unless otherwise noted.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-11

## 1. Today's Overview

QwenPaw shows **very high velocity** today: 46 PRs and 16 issues touched in 24 hours, plus a fresh beta release (v2.3.1-beta.3). The project is clearly in an intense pre-release stabilization cycle—many closures are regression fixes and test-hardening PRs tied to desktop packaging, Windows path handling, and channel delivery. However, the ratio of open PRs (24) to merged/closed (22) indicates a substantial review backlog. Activity skews **bug-fix and platform-compatibility heavy**, with recurring Windows/macOS desktop issues dominating community reports.

## 2. Releases

**v2.3.1-beta.3** (published today)
- `ci(nightly)`: nightly verification of the release desktop build (#9020)
- `fix(release)`: recovery of beta.2 from verified desktop artifacts (#9041)
- `fix(recovery)`: partial changelog (truncated in source data)
- A community **Release Duty verification issue #9208** was auto-opened with a 4-hour deadline — installation verification is in progress across platforms.

No breaking changes or migration notes are documented in this release. It is a **beta stabilization release**, not a feature drop.

## 3. Project Progress

**Merged/Closed PRs today (22):** Notable closures include a long tail of older PRs now landing:

- **#3371 — `qwenpaw doctor` CLI diagnostic command** (opened April, closed today): read-only checks for config, workspace, channel/MCP readiness, API reachability, model connectivity. A meaningful developer-experience addition.
- **#4210 — Inbox + enhanced cron jobs**: one-time, fixed-repeat, and repeat-until schedules — the foundation for the schedule bugs reported today.
- **#9185 — Per-turn token usage reporting via ACP**.
- **#9200 — Fix: prevent tool re-execution after cancellation** (stop a tool → it re-ran).
- **#9201, #9202 — Windows test-harness robustness fixes** (SQLite fixture cleanup, plugin event file replacement).
- **#7119 — Security: master key file now created with owner-only `0o600` permissions** (critical hardening, landed after months).
- **#8630 — Preserve `enabled` state on partial channel updates** (credentials-only re-save no longer silently disables channels).

**Still open and advancing:** #8770 (reject chats during background startup), #8376 (PowerContext memory backend), #9165 (harness switching between built-in agent / Codex / Claude Code), #9197 (Windows verbatim `\\?\` media path fixes).

## 4. Community Hot Topics

**Most discussed issues:**

- **#9126 → #9195 — IterationGate bypasses final summary** (6 comments, closed then re-opened as #9195): When `max_iters` is exhausted, the agent emits only `"Max iterations (100) reached"` and discards in-progress reasoning — even with a task unfinished. This is the single most-commented issue and reflects a **core loop-control UX concern**.
- **#7339 — Auto-scroll lock in Desktop streaming** (3 comments, closed): Users want to disable auto-scroll during token streaming to read earlier output.
- **#6534 — NSIS installer infinite "still running" loop** (3 comments, closed): Installer's own process matched its check → installation impossible on Windows.
- **#7312 — Python hangs in `execute_shell_command`** (3 comments, closed): Inherited stdin pipe, missing `stdin=DEVNULL`.
- **#8000 — Double-launch terminates first instance's backend** (2 comments, closed): No single-instance guard on Windows.
- **#9183 — Video-only fallback misses provider 403** (1 comment, open): Session permanently stuck.

**Underlying need:** The community is most vocal about **desktop stability and Windows compatibility** — installers that loop, windows that won't return, processes that hang. These are existential friction points for adoption.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status | Fix PR |
|---|---|---|---|
| **High** | #9183 — Provider 403 `video_not_available` permanently poisons the session | Open | **#9198** (fix: recover from video-unavailable errors) |
| **High** | #9194 — Gemini provider ValidationError when MCP tool schemas contain deprecated metadata | Open | None yet |
| **High** | #9206 — Background task records lost on restart; completion never notifies chat | Open | **#9207** (persist + notify) |
| **High** | #9102 — `runner_process` plugin workers have no working logging; UTF-8 stderr mangled | Open | None yet |
| **High** | #9126/#9195 — IterationGate discards in-progress work at limit | Closed→reopened | None yet |
| **Medium** | #9188 — Repeat-until rejects UTC deadline paired with local start | Open | **#9205** (mixed naive/aware bound comparison) |
| **Medium** | #9204 — Console startup failures in Docker/port-forwarded deployments | Open | None yet |
| **Resolved** | #6534, #7312, #8000, #4764, #4744, #7339 | Closed today | — |

**Assessment:** Multiple high-severity bugs landed within 24–48 hours of the beta. The good news is that **fix PRs already exist for 3 of the top 5** (#9198, #9207, #9205), suggesting responsive maintainer triage.

## 6. Feature Requests & Roadmap Signals

- **#9070 — Isolate harness-generated files into a `.qwenpaw/` folder** (open): Users are annoyed by internal files polluting project roots. Strong candidate for next minor release.
- **#7339 — Scroll locking toggle** (closed today): Likely shipped or accepted.
- **#9165 — Switch execution Harnesses within a chat** (open PR, XXXL): Built-in agent ↔ Codex ↔ Claude Code. A major architectural direction.
- **#8328 — Offline Docker image with Office/PDF toolchain** (open, first-time contributor): Strong enterprise/air-gapped signal.
- **PowerContext memory backend (#8376)** and **ACP token usage (#9185)** point to a maturing extensibility layer.

**Prediction:** `.qwenpaw/` isolation (#9070) and video/background-task robustness fixes are the most likely next-version inclusions given active PRs.

## 7. User Feedback Summary

**Pain points:**
- **Windows remains the weakest platform**: installer loops, path corruption (`\\?\`), stdin hangs, double-launch, file-locking test failures — repeatedly surfaced across months-old (#6534, #7312) and new issues.
- **macOS Intel support questioned** (#4744) — users unsure if Tauri builds cover Intel chips.
- **Iteration limits silently truncate work** (#9126/#9195) — perceived as the agent "giving up" mid-task.
- **Docker/remote deployment friction** (#9204) — console startup instability under port forwarding.
- **Pollution of project roots by harness files** (#9070) — usability complaint from an otherwise satisfied user.

**Satisfaction signals:** Multiple first-time contributors (#8376, #8328, #9205), a healthy mix of closures, and users self-describing as "really enjoying" the harness (#9070). Dissatisfaction concentrates on platform reliability rather than core capability.

## 8. Backlog Watch

Long-open items needing maintainer attention:

- **#8376 — PowerContext prepared context & Artifact APIs** (open since 2026-10-22, XXXL): Large memory-backend contribution awaiting review; risk of contributor fatigue.
- **#8328 — Offline Docker image with Office/PDF toolchain** (open since 2026-10-19, first-time contributor): Valuable for enterprise, no visible maintainer engagement.
- **#8770 — Reject chats until background startup completes** (open since 2026-11-16, XL): Addresses a silent hang with no error/timeout/log — a serious reliability gap.
- **#8935 — Adopt running llama-server and bind to job** (open since 2026-11-26, XXL): Local model server resilience; awaiting review.
- **#9165 — Harness switching** (open since 2026-12-09, XXXL): Ambitious; needs architectural guidance.

**Recommendation:** Prioritize review bandwidth on #8376 and #8328 to retain first-time contributors, and #8770 as it fixes a silent failure mode.

---

*Data source: github.com/agentscope-ai/QwenPaw, snapshot 2026-12-11. Links to individual items are embedded above.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-11

## 1. Today's Overview

ZeroClaw shows **high activity** with 36 issues and 50 PRs updated in the last 24 hours, though the project remains in a **maintenance-heavy phase** with no new releases. The open/active issue count (29) significantly outpaces closures (7), and 45 of 50 updated PRs remain open — suggesting a growing review backlog. Activity is concentrated on security/identity work (OIDC grants, scoped credentials), runtime architecture refactoring (crate splitting), and a cluster of logging/trace reliability bugs filed by maintainer JordanTheJet. The v1.0.0 roadmap tracker (#12712) was updated today, signaling active planning, but the volume of open P1 issues and stale dependabot PRs (some open 30+ days) indicates maintainer bandwidth is a bottleneck.

---

## 2. Releases

**No new releases.** The last notable milestone reference is v0.9.0 (mentioned in issue #13133), with v0.9.1 and v1.0.0 tracked in roadmap issue #12712.

---

## 3. Project Progress

**Merged/Closed PRs today:** 5 (detail limited in dataset).

**Closed Issues today (7), notably:**
- **#13133** — Slack Socket Mode liveness detection (28h silent outage) — *closed, but fix status unclear from summary*
- **#12968** — Session picker topic summaries
- **#12899** — `/agent/<alias>/new` web chat links
- **#13192** — `zeroclaw config schema --path` fragment bug
- **#12133** — Windows shell/skill/hardware env var omissions (`APPDATA`/`LOCALAPPDATA`)
- **#13197** — Exclude built-in `zeroclaw-docs` guide from agents by default

**Features advancing in open PRs:**
- **#13265** — OIDC refresh grants during device enrollment (security)
- **#13264** — Azure OpenAI identity-based auth (addresses #7342)
- **#11712** — Extract A2A protocol into dedicated `zeroclaw-a2a` crate
- **#12450** — Canonical V5 provider registry (large, XL-scope)
- **#13238** — First-class Windows SCM service support
- **#12036** — External rerank endpoint for memory recall

---

## 4. Community Hot Topics

| Rank | Item | Comments | Link |
|------|------|----------|------|
| 1 | **#12422** RFC: Scoped operator-managed outbound credentials | 20 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) |
| 2 | **#9779** `sops_dir` documented default not honoured (SOPs silently never load) | 9 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) |
| 3 | **#8794** Stopping agent mid-work erases tool calls/thinking from context | 8 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) |
| 4 | **#12712** Roadmap to v1.0.0 tracker | 7 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) |
| 5 | **#12697** Split `zeroclaw-runtime` into smaller crates | 7 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) |
| 6 | **#12373** Write-only WebUI credential management | 6 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) |

**Underlying needs analysis:**
- **Credential/secret management is the dominant theme** (#12422, #12373, #12690). Operators want agents to use credentials *without exposing them to the model context* — a fundamental security-architecture concern.
- **Silent failures erode trust** (#9779, #8794): users repeatedly report operations that fail with no error/warning/log. This points to a need for better observability and fail-loud behavior.
- **Architecture scalability** (#12697, #12712): maintainers are proactively decomposing the monolithic runtime, suggesting the project is maturing beyond its initial design.

---

## 5. Bugs & Stability

**Severity-ranked (new/reported today unless noted):**

| Severity | Issue | Status | Fix PR? |
|----------|-------|--------|---------|
| **S2** | **#13250** Auto-approved cron tool also approves carried shell command (security bypass) | Open | None yet |
| **S2** | **#13259** `zeroclaw` shell-tool commands use `~/.zeroclaw`, not `--config-dir` | Open | None |
| **S2** | **#13249** Queued log events lost on process exit | Open | None |
| **S2** | **#13248** Trace events silently dropped when log writer falls behind | Open | None |
| **S3** | **#13244** `install.sh --dry-run` accepts unknown feature with `--preset full` | Open | None |
| **P1 (accepted)** | **#9779** `sops_dir` default not honoured — SOPs never load | Open, accepted | None |
| **P1 (accepted)** | **#8794** Stopping agent mid-work erases context | Open, accepted | None |
| **P1 (accepted)** | **#9661** Gmail Push notifications acknowledged while dropped | Open, follow-up | None |
| **P1 (accepted)** | **#10828** `openai-codex --device-code` 404 on obsolete endpoint | Open | None |
| **High-risk** | **#13127** Firmware lockfiles pin vulnerable serde_json 1.0.149 (RUSTSEC-2026-0649/0650) | Open | Partial (#13126 root only) |

**Notable regression risk:** #13250 (auto-approve privilege escalation) and #13248/#13249 (log/trace loss) together suggest the daemon's queue-based logging and approval systems need hardening. **No dedicated fix PRs appear to exist yet** for the S2 bugs filed today — these are fresh.

---

## 6. Feature Requests & Roadmap Signals

**Likely candidates for near-term versions (v0.9.1 / v1.0.0):**

1. **Credential scoping system** (#12422, #12373, #12690) — Now the subject of active RFC voting; the "shared foundation" (secret backend/catalog + scoped grants) is described as gating broader catalog work. **Strong signal for v1.0.0.**
2. **Lucid memory backend retirement** (#9644) — Explicitly targeted for **v0.9.1**.
3. **Azure OpenAI identity-based auth** (#7342) — PR #13264 opened today; likely to land soon.
4. **Telegram public bot mode** (#13253) — `trusted_groups = ["*"]` with grant-only semantics.
5. **Remote Files tool** (#12690) — RFC-stage, opt-in Rust tool with scoped credential grants.
6. **Live model changes for running agents** (#13261) — Proposal opened today.

**Roadmap context (#12712):** The v1.0.0 tracker replacing FND-001 §6 indicates a formal release cadence is being locked in.

---

## 7. User Feedback Summary

**Pain points (real user reports):**
- **Silent failures** are the #1 frustration: #9779 ("no error, no warning, no log line"), #13249, #13248, #13133 (28-hour silent outage).
- **Context loss on interruption** (#8794): users lose agent reasoning when stopping mid-work — a workflow-blocking (S1) issue.
- **Cross-platform friction**: Windows env var omissions (#12133, now closed), Windows process-tree containment (#11827), Windows SCM service (#13238) — Windows support is clearly a recurring gap.
- **Credential exposure anxiety**: Multiple users (CastelloBrancoTecnologia, tidux) are driving security hardening from real operational needs.

**Satisfaction signals:** The high volume of contributor-driven RFCs and trackers (many authored by maintainer JordanTheJet and community members) suggests an engaged, technically sophisticated user base invested in the project's architecture.

**Dissatisfaction signals:** The `needs-author-action` tag appearing on multiple PRs (#13238, #12450, #12404, #12426, #13101) and dependabot PRs open 30+ days (#11536, #11999) suggest review latency is frustrating contributors.

---

## 8. Backlog Watch

**Long-unanswered important items needing maintainer attention:**

| Issue/PR | Age | Why it matters |
|----------|-----|----------------|
| **#11536** (PR) | ~67 days | Dependabot bump, auto-rebase disabled, blocked >30 days — StageX supply-chain update |
| **#11999** (PR) | ~49 days | 9 GitHub Actions updates (codeql, upload-artifact) — CI security posture |
| **#11990** (PR) | ~50 days | `excluded_tools` not honoured per channel instance — security-relevant |
| **#11827** (PR) | ~55 days | Windows daemon process-tree containment (kill-on-close job) — stability |
| **#9779** (Issue) | ~127 days | P1 accepted, no fix PR — SOP subsystem silently broken for default configs |
| **#8794** (Issue) | ~157 days | S1 workflow-blocked, P1 accepted — context loss on agent stop |
| **#9661** (Issue) | ~131 days | P1 accepted, Gmail Push message loss |
| **#9644** (Issue) | ~132 days | Lucid memory retirement targeted for v0.9.1 — still open |

**Assessment:** Several **P1-accepted issues have sat for 4+ months without fix PRs**, which is a project-health concern. The `status:no-stale` tag on many of these indicates maintainers are aware but capacity-constrained. Prioritizing at least #9779 and #8794 (both high-impact, accepted, and user-visible) would materially improve trust.

---

*Digest generated from GitHub activity data for 2026-12-11. All links point to github.com/zeroclaw-labs/zeroclaw.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*