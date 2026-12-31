# OpenClaw Ecosystem Digest 2026-12-31

> Issues: 461 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-31 01:37 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-31

## 1. Today's Overview

OpenClaw closes out 2026 with intense but maintenance-heavy activity: **461 issues** and **500 PRs** were updated in the last 24 hours, yet **zero releases** shipped. The open/closed ratio is roughly balanced for issues (266 open / 195 closed) and PRs (293 open / 207 merged or closed), indicating an active triage and review pipeline rather than a frozen codebase. However, the top of the issue queue is dominated by **P0/P1 stability and data-integrity problems** — SQLite corruption, crash loops, session-state leaks, and multi-second Gateway stalls — many tagged `clawsweeper:needs-maintainer-review` or `needs-product-decision`, suggesting a growing bottleneck at the maintainer decision layer. Several long-running issues (#185111, #181662, #130257, #140213) have been open since August–October and are still awaiting maintainer action. The single strongest signal of the day is the sheer volume of "waiting on maintainer" status labels, which points to a project that is healthy in contribution flow but constrained in review throughput.

## 2. Releases

**No new releases were published in the last 24 hours.** The latest referenced versions in the issue tracker are `2026.12.21` / `2026.12.22`, and there is no changelog data to summarize. Operators on older builds should note that multiple regressions are reported specifically against **2026.12.21+** (see Bugs & Stability below), so holding at 2026.12.13 or earlier is a defensible short-term posture until a fix release lands.

## 3. Project Progress

No releases, but the merged/closed PR set shows incremental hardening and doc/UX cleanup:

- **#229986 [CLOSED]** `docs(slack): clarify progress defaults` — resolves #229593 by correcting operator expectations about Slack progress cards vs. typing reactions. ([link](https://github.com/openclaw/openclaw/pull/229986))
- **#225177 [CLOSED]** `fix: reject command options on non-command automations` — closes a silent-failure class where `openclaw automations add` reported success but dropped `--command-input`. ([link](https://github.com/openclaw/openclaw/pull/225177))
- **#222082 [CLOSED]** `fix: keep other agents in their workspaces during baseline setup` — fixes workspace hijacking when running `setup --baseline --workspace` for one agent. ([link](https://github.com/openclaw/openclaw/pull/222082))
- **#218445 [CLOSED]** docs fix removing references to a removed sidebar automation badge. ([link](https://github.com/openclaw/openclaw/pull/218445))
- **#201608 / #197147 [CLOSED]** doc corrections for browser profile `--color` and `daemon restart --preserve-definition`. ([#201608](https://github.com/openclaw/openclaw/pull/201608), [#197147](https://github.com/openclaw/openclaw/pull/197147))
- **#194802 [CLOSED]** `fix(codex): private conversation recall misses indexed sessions` — Codex-backed memory recall now hits the intended private corpus. ([link](https://github.com/openclaw/openclaw/pull/194802))

On the **open PR frontier**, the most consequential in-flight work targets session state and message delivery:
- **#236726 [OPEN, P1]** `fix: keep chats opening after V2 transcript storage is turned on` — addresses blank "Restoring…" screens for older chats after enabling `session.transcriptStorage: v2`. ([link](https://github.com/openclaw/openclaw/pull/236726))
- **#236446 [OPEN]** Telegram topic continuity across Control UI resets. ([link](https://github.com/openclaw/openclaw/pull/236446))
- **#234007 [OPEN]** memory-exhaustion fix for long Codex chat resumes. ([link](https://github.com/openclaw/openclaw/pull/234007))
- **#232286 [OPEN]** removes the six-minute memory-flush stall in `openclaw agent` turns. ([link](https://github.com/openclaw/openclaw/pull/232286))
- **#231681 [OPEN]** prompt-cache loss when background work finishes after an `openclaw agent` message. ([link](https://github.com/openclaw/openclaw/pull/231681))

## 4. Community Hot Topics

The most-commented items reveal a community focused on **session reliability, cost attribution, and context management**:

| Rank | Item | Comments | Link |
|---|---|---|---|
| 1 | #185111 — Large-session context reads scan full transcript before applying model-context limits (19–25s stalls on a 231,865-event Telegram session) | 47 | [link](https://github.com/openclaw/openclaw/issues/185111) |
| 2 | #181662 — `npm update` keeps Gateway stopped ~19 min during `activating` | 33 | [link](https://github.com/openclaw/openclaw/issues/181662) |
| 3 | #207162 [CLOSED] — `openclaw.sqlite-wal` inode replaced under live Gateway → B-tree corruption & SIGKILL | 30 | [link](https://github.com/openclaw/openclaw/issues/207162) |
| 4 | #211588 — Plugin loads recopy every package on Gateway main thread (2.5–11.7s stalls) | 26 | [link](https://github.com/openclaw/openclaw/issues/211588) |
| 5 | #130257 — Delegated ACP runs record no tokens/cost (parent $0.04 vs child $14.14 unattributable) | 22 | [link](https://github.com/openclaw/openclaw/issues/130257) |
| 6 | #141172 — A run dying before first session commit leaks `agent.run.started` forever | 21 | [link](https://github.com/openclaw/openclaw/issues/141172) |
| 7 | #130247 — Cron jobs cannot end: no `--until` / `--max-runs` | 21 | [link](https://github.com/openclaw/openclaw/issues/130247) |

**Underlying needs analysis:** The community is being squeezed by three converging forces. First, **context-window economics** — long-lived sessions are now large enough that naive snapshotting and history rebuilding causes multi-second stalls (#185111, #209249) and prompt-cache invalidation. Second, **cost accountability** — delegated/subagent runs are opaque, and cron jobs have no natural termination, so operators cannot control spend (#130257, #130247). Third, **crash recovery trust** — WAL inode replacement, leaked run records, and B-tree corruption destroy confidence in persistent state (#207162, #141172). These are not cosmetic issues; they are the concerns of operators running OpenClaw as always-on infrastructure.

## 5. Bugs & Stability

Ranked by severity, with fix-PR status:

**P0 — Release blockers / data loss / crash loops**
- **#207162 [CLOSED]** — `openclaw.sqlite-wal` inode replaced under a live Gateway on ext4 → B-tree corruption and SIGKILL. Closed today. ([link](https://github.com/openclaw/openclaw/issues/207162))
- **#158277 [OPEN]** — "Talk on Watch" fails with "Voice changed its remote network address" on physical Apple Watch; release-blocker tag, security review required, no fix PR. ([link](https://github.com/openclaw/openclaw/issues/158277))
- **#161800 [OPEN]** — iOS embedded Dashboard creates a new browser device identity on every page load → pairing request loop. Security review and live repro required. ([link](https://github.com/openclaw/openclaw/issues/161800))
- **#236509 [OPEN]** — macOS desktop 2026.12.21 credential recovery loop; Git Gateway/CLI update returns HTTP 404. Related fix PR **#236727** opens ([link to issue](https://github.com/openclaw/openclaw/issues/236509), [PR](https://github.com/openclaw/openclaw/pull/236727)).
- **#228040 [OPEN]** — macOS app Reload doesn't clear stale WKWebView cache after Gateway update ("Importing a module script failed"); needs-info. ([link](https://github.com/openclaw/openclaw/issues/228040))

**P1 — Severe UX friction / crash-loop / session state**
- **#185111 [OPEN]** — 19–25s context snapshot reads on huge sessions; waiting on maintainer. ([link](https://github.com/openclaw/openclaw/issues/185111))
- **#211588 [OPEN]** — Plugin registry loads stall the Gateway main thread for 2.5–11.7s; waiting on maintainer. ([link](https://github.com/openclaw/openclaw/issues/211588))
- **#186684 [OPEN]** — `claude-cli` tool-list change invalidates native session; agent restarts with no history. Security review required. ([link](https://github.com/openclaw/openclaw/issues/186684))
- **#236726 [OPEN, fix PR]** — Chats fail to open after enabling V2 transcript storage. ([PR link](https://github.com/openclaw/openclaw/pull/236726))

**P2 — Behavior bugs, message loss, lock contention**
- **#181662 [OPEN]** — 19-minute Gateway downtime during `npm update` `activating` phase. ([link](https://github.com/openclaw/openclaw/issues/181662))
- **#235636 [OPEN]** — 2026.12.21+ on Docker Desktop bind mount: `cron store unreadable: database is locked` every minute, high idle CPU, ~600 MB/day logs. ([link](https://github.com/openclaw/openclaw/issues/235636))
- **#209249 [OPEN]** — Mid-turn context maintenance re-serializes tool-call blocks, invalidating provider prompt cache. ([link](https://github.com/openclaw/openclaw/issues/209249))
- **#209663 [OPEN]** — Codex app-server turn continues after confirmed final reply → duplicate reworded message. Message loss tag. ([link](https://github.com/openclaw/openclaw/issues/209663))
- **#208896 [OPEN]** — 6–12s database write holds on a 3 GB agent DB. ([link](https://github.com/openclaw/openclaw/issues/208896))
- **#231049 / #231224 [OPEN, fix-shape-clear, queueable-fix]** — Non-writable profile dir errors and Doctor repair stops; both have clear fix shapes pending. ([#231049](https://github.com/openclaw/openclaw/issues/231049), [#231224](https://github.com/openclaw/openclaw/issues/231224))
- **#236122 [OPEN]** — Ollama effort selector shows "Ultrafast" instead of model-supported `low/medium/high`. ([link](https://github.com/openclaw/openclaw/issues/236122))

**Notable closures today** (positive signal): #207162, #209745, #213710, #219073, #225171, #223431, #210385, #210270, #196718, #216040, #187242, #157762, #226988, #222645, #210732, #210679, #210218, #210150.

## 6. Feature Requests & Roadmap Signals

Active feature requests cluster around **extensibility, cost control, and multimodal input**:

- **#151178** — Let Active Memory delegate escalation decisions to a plugin provider (opt-in single-owner). Status: waiting on maintainer / needs security review. ([link](https://github.com/openclaw/openclaw/issues/151178))
- **#206611** — Opt-in semantic search for `knowledge_grep` reusing memory embeddings, keyword fallback. ([link](https://github.com/openclaw/openclaw/issues/206611))
- **#72591** — Per-agent MCP server scoping (currently 12 agents × 10 servers = 120 spawned processes). ([link](https://github.com/openclaw/openclaw/issues/72591))
- **#140213** — Allow multiple policy aliases to resolve to one configured model. ([link](https://github.com/openclaw/openclaw/issues/140213))
- **#223970** — Pass inbound audio/video attachments to GPT-6.3 Astra for native understanding. ([link](https://github.com/openclaw/openclaw/issues/223970))
- **#130247** — Cron end conditions (`--until` / `--max-runs`) and cumulative run counters. ([link](https://github.com/openclaw/openclaw/issues/130247))
- **#129599** — Buzz channel policy and lifecycle extension boundaries (contributor proposal, maintainer alignment pending). ([link](https://github.com/openclaw/openclaw/issues/129599))
- **#209675** — Expose structured cron failure info to `message_sending` hooks. ([link](https://github.com/openclaw/openclaw/issues/209675))

**Prediction for the next version cycle:** The strongest landing candidates are the ones with `fix-shape-clear` / `queueable-fix` tags (#231049, #231224, #233689) and PRs already open on `main` (#236726, #236446, #236594, #236617, #236023). Feature-wise, **per-agent MCP scoping (#72591)** and **cron end conditions (#130247)** have the largest operator-impact surface and have been open long enough that a product decision is overdue — likely candidates if a roadmap review happens in January. The **Active Memory escalation provider (#151178)** is the most architecturally significant ask but is blocked on a security review.

## 7. User Feedback Summary

**Pain points, in operators' own framing:**
- *"keeps the managed Gateway stopped for ~19 minutes"* (#181662) — update downtime is treated as an availability incident.
- *"a child run spend is unattributable (parent turn $0.04 vs child $14.14)"* (#130257) — cost opacity on delegated work is a financial-control problem.
- *"a run that dies before its first session commit leaks its agent.run.started forever"* (#141172) — orphaned state erodes trust in the run ledger.
- *"Endless agent DB integrity-gate loop (high idle CPU, ~600 MB/day log)"* (#235636) — resource burn with no operator-visible cause.
- *"I urgently require assistance restoring my OpenClaw desktop application without losing my existing configurations, agents, skills, credentials or automations."* (#236509)

**Satisfaction signals:** The community is productive — many users (alexph-dev, kitiyeung, vinny4820, UHDPass, geekforlife) are filing detailed, well-structured field reports with environment, reproduction, and impact, and several contributors (daniel-lxs, roboclaw-bot, vyctorbrzezowski, thatsrue) are shipping multi-file fixes. The volume of precise bug reports is itself evidence of an engaged, technically sophisticated user base.

**Dissatisfaction signals:** The recurring pattern of `clawsweeper:needs-maintainer-review` and `status: ⏳ waiting on maintainer` on high-severity items, plus the `stale` label appearing on P1/P2 issues (#192688, #113159, #209249, #51860), suggests contributors feel their reports are not being triaged fast enough. Several closures today were resolved by **stale-bot rather than human decision** (#210218, #210150, #122625, #187242), which risks losing legitimate signal.

## 8. Backlog Watch

Items needing maintainer attention, sorted by age × severity:

- **#72591** — Per-agent MCP server scoping. Open since **2026-04-27** (8 months), diamond-lobster rating, security review required, product decision required. High operator impact. ([link](https://github.com/openclaw/openclaw/issues/72591))
- **#51860** — Gateway install hardcodes `~/Library/LaunchAgents`, preventing boot-without-login on macOS. Open since **2026-03-21**, `stale`, P2, security+message-loss tags. ([link](https://github.com/openclaw/openclaw/issues/51860))
- **#113159** — Usage-limit cooldown ignores real reset time except for OpenAI/Codex. Open since **2026-07-23**, `stale`, waiting on maintainer. ([link](https://github.com/openclaw/openclaw/issues/113159))
- **#130257** — ACP delegated run cost unattributable. Open since **2026-08-26**, diamond lobster, needs-product-decision. ([link](https://github.com/openclaw/openclaw/issues/130257))
- **#130247** — Cron jobs cannot end. Open since **2026-08-26**, needs-product-decision. ([link](https://github.com/openclaw/openclaw/issues/130247))
- **#140213** — Multiple policy aliases to one model. Open since **2026-09-06**, has a decision packet referenced, awaiting maintainer sign-off. ([link](https://github.com/openclaw/openclaw/issues/140213))
- **#141172** — Leaked `agent.run.started` on pre-commit failure. Open since **2026-09-07**, session-state impact. ([link](https://github.com/openclaw/openclaw/issues/141172))
- **#151178** — Active Memory escalation provider. Open since **2026-09-17**, waiting on security review. ([link](https://github.com/openclaw/openclaw/issues/151178))
- **#158277 / #161800** — P0 Apple Watch / iOS device-identity bugs, both open since **late September**, both requiring live repro that only a maintainer with the right hardware can perform. ([#158277](https://github.com/openclaw/openclaw/issues/158277), [#161800](https://github.com/openclaw/openclaw/issues/161800))

**Backlog recommendation:** The maintainer review queue is the project's

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot Date: 2026-12-31** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape at the close of 2026 is characterized by **high contribution velocity coupled with review bottlenecks**. Across the five tracked projects, four show active daily activity (IronClaw was dormant), with combined daily throughput of ~546 issues and ~629 PR updates — yet **zero stable releases** shipped on this date. The ecosystem is converging on a common set of hard problems: session-state durability, cost/token attribution, prompt-cache preservation, and security hardening of tool-execution surfaces. Meanwhile, maturity is uneven — some projects are shipping features (QwenPaw's multi-harness, ZeroClaw's channel fixes) while others are firefighting P0 data-integrity and crash-loop regressions (OpenClaw, ZeroClaw). The dominant meta-signal is that **these projects are transitioning from "demo-grade" to "always-on infrastructure" expectations**, and their review/decision pipelines are not yet scaled to match.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Open/Closed Skew | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 461 (266 open / 195 closed) | 500 (293 open / 207 merged-closed) | Balanced triage, heavy maintainer backlog | ❌ None (latest ref 2026.12.22) | **6.5 / 10** — high activity, P0 data-integrity open, maintainer bottleneck |
| **Hermes Agent** | 50 (27 open / 23 closed) | 50 (41 open / 9 merged-closed) | PR review backlog (4.5:1) | ✅ Canary `v1.1.2+canary` | **7.5 / 10** — coordinated TOCTOU sweep landed, systemic truncation unfixed |
| **IronClaw** | 0 | 0 | — | ❌ None | **N/A** — dormant |
| **QwenPaw** | 6 (4 open / 2 closed) | 29 (27 open / 2 merged-closed) | Severe PR review bottleneck (13.5:1) | ❌ None (2.3.2b1 beta) | **7.0 / 10** — strong security push, backup/restore instability |
| **ZeroClaw** | 29 (24 open / 5 closed) | 50 (39 open / 11 merged-closed) | Moderate backlog | ❌ None (v0.9.1 gated) | **6.0 / 10** — 3× S0 security items open, release-gate unresolved |

\* *Health score is a composite heuristic weighing open P0/P1 severity, review throughput, release cadence, and closure responsiveness. Not a formal metric — directional only.*

**Key observations:**
- **OpenClaw** operates at ~10× the issue/PR volume of any peer — it is the ecosystem's de facto reference implementation, but its maintainer review layer is the binding constraint.
- **Hermes Agent** is the only project that shipped a release artifact today (canary), and its TOCTOU sweep is the cleanest example of coordinated hardening in the set.
- **QwenPaw** and **ZeroClaw** both show review-queue ratios above 10:1 or trending there — a structural risk if unaddressed.
- **IronClaw** contributed no signal; treat as inactive for ecosystem analysis.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of community signal.** 461 issues / 500 PRs in 24h is roughly 9–10× Hermes Agent and 15–80× QwenPaw/ZeroClaw. This produces the richest field-report corpus in the ecosystem — bug reports come with environment, repro, and impact.
- **Breadth of surface area.** OpenClaw spans Gateway, Desktop (macOS/iOS/Watch), Slack, Telegram, Codex, ACP delegation, cron, plugins, and a SQLite-backed session store. No peer matches this footprint.
- **Reference status.** Other projects' digests implicitly benchmark against OpenClaw's feature set (multi-harness, plugin SDK, channel policies).

**Technical approach differences:**
- **SQLite-centric state** with WAL — powerful but the source of the ecosystem's most severe data-integrity failures (#207162 B-tree corruption, #235636 lock contention). Peers like Hermes Agent lean more on per-subsystem locks and in-memory registries.
- **Gateway-as-daemon architecture** — long-lived process with plugin loading on the main thread (#211588, 2.5–11.7s stalls). This is a heavier runtime model than QwenPaw's per-chat harness or ZeroClaw's channel-scoped workers.
- **ACP delegation** for subagent work — architecturally ambitious, but the source of unattributable cost (#130257) and leaked run records (#141172).

**Community size comparison:**
OpenClaw's daily issue+PR volume (~961) exceeds the combined total of all four peers (~185). Its contributor roster (alexph-dev, kitiyeung, daniel-lxs, roboclaw-bot, vyctorbrzezowski, thatsrue, and many more) is an order of magnitude larger. The trade-off is visible: **the maintainer decision layer is the ecosystem's single largest throughput constraint**, with `clawsweeper:needs-maintainer-review` and `waiting on maintainer` labels accumulating on P0/P1 items.

---

## 4. Shared Technical Focus Areas

The following requirements emerge across **two or more** projects — these are the ecosystem's convergent pain points:

| Theme | Projects | Specific Needs |
|---|---|---|
| **Session state durability & crash recovery** | OpenClaw (#141172 leaked run records, #207162 WAL corruption), Hermes (#24687–#24694 TOCTOU sweep), QwenPaw (#9574 cross-session contamination, #9575 wrong-repo forks) | Atomic state transitions; session-scoped isolation; recovery from partial commits |
| **Cost / token attribution** | OpenClaw (#130257 ACP delegated cost unattributable, #130247 cron has no end condition), ZeroClaw (#11204 OpenRouter $0.00), QwenPaw (#8628 model_used observability) | Per-run and per-delegation cost ledgers; observable model fallback; spend caps |
| **Prompt-cache preservation & context economics** | OpenClaw (#185111 19–25s snapshot reads, #209249 mid-turn cache invalidation), Hermes (#110126 truncation class, #24640 context autodetect) | Context-window-aware snapshotting; cache-stable serialization; correct ctx detection |
| **Security hardening of tool execution** | ZeroClaw (#13848 shell allowlist bypass, #12299 approval bypass), QwenPaw (#9570–#9576 path traversal, git injection, Seatbelt bypass), Hermes (#179130 credential leak, #179157 config approval gate) | Consistent approval prompts across surfaces; canonical path resolution; env-var filtering |
| **Backup / restore / data portability** | QwenPaw (#9552, #9549 — model configs lost on restore), OpenClaw (implicit: session transcript storage migration #236726) | Complete workspace round-trip; no silent config loss; self-service recovery |
| **Multi-agent / multi-session isolation** | OpenClaw (#72591 per-agent MCP scoping), QwenPaw (#9574, #9575) | Session-scoped repos; per-agent resource scoping; no cross-session supersession |
| **Update / release infrastructure trust** | Hermes (#136281 stable.json 404), ZeroClaw (#13832 advisory scan failures, #11580 size cap) | Graceful updater failure; deterministic release gates |
| **OpenAI-compatible / interop endpoints** | ZeroClaw (#8550), OpenClaw (implicit via Codex/ACP) | Drop-in compatibility with Open WebUI, LobeChat, existing tooling |

**Interpretation:** These are not isolated bugs — they are the **operational requirements of running an agent as infrastructure**. The ecosystem is collectively discovering that "personal assistant" workloads demand the same rigor as production services: durable state, auditable spend, and hardened execution surfaces.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Full-stack personal assistant platform (Gateway + Desktop + channels) | Agent runtime correctness & concurrency safety | Multi-harness agent + plugin SDK | Channel breadth + local-model support |
| **Target users** | Power operators running always-on assistants | Developers dogfooding agents as contributors | Plugin authors, multi-agent users | Self-hosters, local-LLM users, enterprise |
| **Architecture** | Gateway daemon + SQLite/WAL + plugin loader | Subsystem registries with lock discipline | Per-chat harness switching + ACP plugins | Channel-scoped workers + sandbox (Firejail/Seatbelt) |
| **Distinctive feature** | ACP delegation, Watch/iOS clients, cron | TOCTOU-hardened concurrency, Rich Messages | Mid-conversation harness switch (QwenPaw ↔ Codex ↔ Claude) | OpenAI-compatible endpoint, Arduino firmware, RAG RFC |
| **Security posture** | Broadest attack surface; approval inconsistency | Active hardening PR train | Concentrated audit response (8 security PRs today) | 3× S0 open — highest current risk |
| **Release cadence** | Frequent but currently blocked on maintainer review | Canary-first, stable gated on infra fix | Beta stabilization (2.3.2b1) | v0.9.1 gated on size-cap + advisory scan |
| **Weakness** | Maintainer bottleneck; P0 data integrity | Systemic truncation class unfixed | Backup/restore fragility; review backlog | Shell/approval bypasses; release-gate indecision |

**Key takeaway:** The projects are **complementary rather than directly competitive**. OpenClaw is the platform play; Hermes Agent is the correctness play; QwenPaw is the extensibility play; ZeroClaw is the interop/self-host play. A developer choosing between them is really choosing an architectural philosophy — heavy platform vs. lean runtime vs. plugin-first vs. channel-first.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — High-velocity, high-stress: OpenClaw.** ~961 daily issue+PR updates. Rapidly iterating, but the maintainer decision layer is saturated. Maturity is high in surface area, **low in reliability guarantees** (P0 data-integrity items open).
- **Tier 2 — Focused hardening: Hermes Agent, ZeroClaw.** Both ~50–80 daily updates. Hermes is **stabilizing** (coordinated TOCTOU sweep closed, canary shipped); ZeroClaw is **stressed** (S0 security items open, release-gate blocked).
- **Tier 3 — Consolidating: QwenPaw.** Low issue volume (6) but high PR volume (29) — the community is **shipping fixes faster than maintainers can merge**. Backup/restore instability is the current stabilization target.
- **Tier 4 — Dormant: IronClaw.** No activity; excluded from momentum analysis.

**Momentum characterization:**
- **Rapidly iterating:** OpenClaw (features + fixes), QwenPaw (security + multi-harness).
- **Stabilizing:** Hermes Agent (concurrency debt being retired), ZeroClaw (channel/runtime fixes landing).
- **At risk of stalling:** ZeroClaw's v0.9.1 (release-gate + advisory scan), QwenPaw's review queue (13.5:1 ratio).

**Maturity verdict:** None of the five projects is "production-mature" in the sense of guaranteed state durability and auditable spend. The most mature in *engineering discipline* is Hermes Agent (visible lock-discipline audit); the most mature in *feature surface* is OpenClaw; the most mature in *plugin extensibility* is QwenPaw.

---

## 7. Trend Signals

Extracted from cross-project community feedback — actionable for AI agent developers:

1. **Agents are being run as infrastructure, not toys.** The language in field reports — "availability incident," "financial-control problem," "erodes trust in the run ledger" — signals that users now expect SLAs, cost accounting, and crash recovery. **Design implication:** treat session state as a transactional ledger, not a cache.

2. **Cost attribution is a first-class feature, not a nice-to-have.** OpenClaw (#130257), ZeroClaw (#11204), and QwenPaw (#8628) all report cost opacity. **Design implication:** emit per-run, per-delegation, and per-model token/cost records by default; make fallback model switches observable.

3. **Prompt-cache invalidation is the hidden performance tax.** OpenClaw's #185111 (19–25s stalls) and #209249 (mid-turn cache loss) show that naive context maintenance destroys provider-side caching. **Design implication:** serialize context in a cache-stable form; snapshot incrementally; never re-serialize tool-call blocks mid-turn.

4. **Security is moving from perimeter to tool-execution surface.** ZeroClaw's shell allowlist bypass (#13848), QwenPaw's path-traversal/git-injection batch (#9570–#9576), and Hermes' credential-leak PRs (#179130) all target the same class: **the agent's own tool calls are the attack surface.** **Design implication:** canonicalize paths, filter env vars, require approval consistently across every entry point (dashboard, API, channel).

5. **Multi-agent isolation is architecturally unresolved.** OpenClaw (#72591) and QwenPaw (#9574, #9575) both suffer from agents sharing default state. **Design implication:** session-scoped repos, per-agent resource scoping, and explicit fork semantics are table stakes for multi-agent workloads.

6. **Update infrastructure is a trust surface.** Hermes' `stable.json` 404 (#136281, 13 comments) shows that a broken updater damages user confidence more than a missing feature. **Design implication:** updaters must fail gracefully, self-heal, and report channel status transparently.

7. **Interop is the fastest path to adoption.** ZeroClaw's OpenAI-compatible endpoint request (#8550, open 6 months) reflects demand from Open WebUI/LobeChat users. **Design implication:** shipping an OpenAI-compatible surface unlocks an existing ecosystem of clients without building one.

8. **Review capacity is the ecosystem's binding constraint.** Across all four active projects, open-PR-to-merged ratios range from 4.5:1 (Hermes) to 13.5:1 (QwenPaw). **Design implication for maintainers:** recruiting merge-rights maintainers or automating low-risk merges converts contribution volume into shipped value; for developers:** prefer projects with visible review throughput when choosing a dependency.

---

**Bottom line for technical decision-makers:** The ecosystem is healthy in contribution and unhealthy in throughput. The projects that win 2027 will be those that (a) treat session state and cost as auditable ledgers, (b) harden tool execution consistently across surfaces, and (c) solve the maintainer review bottleneck — because the community is already generating more high-quality fixes than any of them can ship.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-31** | Repository: [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent closes out 2026 with a **very high activity day**: 50 issues and 50 PRs updated in the last 24 hours, plus one canary release (v1.1.2+canary.20261230T064714Z). The issue pipeline skews slightly toward open work (27 active vs. 23 closed), while the PR queue is notably backlogged — 41 open PRs against only 9 merged/closed — suggesting a review bottleneck rather than a development slowdown. The day's merged/closed issue mix is dominated by a **sweep of concurrency/TOCTOU bug fixes** (many tagged `sweeper:implemented-on-main`), indicating a coordinated hardening pass. Meanwhile, a small set of high-comment issues (update-channel 404, DeepSeek output truncation, Windows symlink profiles) are driving sustained community attention. Overall health: **active and productive, with a growing unreviewed PR queue worth watching.**

---

## 2. Releases

**New release today: `canary.20261230T064714Z-v1.1.2`** — *Hermes Agent v1.1.2+canary* (released December 30, 2026).

- **Channel:** Canary (pre-stable), build stamp `20261230T064714Z`.
- **Contents:** Per the release notes, this build ships the **Hermes Desktop** distribution (macOS Apple Silicon DMG among the assets). The changelog body is truncated in the provided data (`HERMES_BUILDS_TABLE` placeholder), so **the full changelog is not available in this snapshot**.
- **Breaking changes / migration notes:** None documented in the available excerpt. Canary builds are typically not recommended for production; users on `stable` may want to wait for promotion.
- **Caveat for users:** Given the **open issue #136281** (the `stable.json` update channel returning HTTP 404), stable-channel users may experience failed update checks independent of this release — see Bugs & Stability below.

> ⚠️ The release notes as supplied are incomplete. For authoritative details, consult the GitHub release page directly.

---

## 3. Project Progress

Today's closures were overwhelmingly **bug fixes**, particularly a coordinated **concurrency/TOCTOU hardening blitz** (many authored by `wesleysimplicio`), now merged to main:

| Issue | Title | Status |
|---|---|---|
| [#24687](https://github.com/NousResearch/hermes-agent/issues/24687) | `agent/transports` `_discovered` flag set before imports complete (TOCTOU) | ✅ Closed (implemented on main) |
| [#24731](https://github.com/NousResearch/hermes-agent/issues/24731) | TOCTOU race in `get_async_client()` leaks orphaned async HTTP client | ✅ Closed |
| [#24651](https://github.com/NousResearch/hermes-agent/issues/24651) | `_openrouter_prewarm_done.is_set()+.set()` non-atomic — duplicate prewarm threads | ✅ Closed |
| [#24623](https://github.com/NousResearch/hermes-agent/issues/24623) | `_global_allow_private_urls()` stale-flag race | ✅ Closed |
| [#24669](https://github.com/NousResearch/hermes-agent/issues/24669) | Four TOCTOU races in `browser_tool.py` lazy-init singletons | ✅ Closed |
| [#24694](https://github.com/NousResearch/hermes-agent/issues/24694) | `providers/_discover_providers()` sets `_discovered=True` before registry populated | ✅ Closed |
| [#24673](https://github.com/NousResearch/hermes-agent/issues/24673) | `_load_google_modules()` TOCTOU in Google Chat adapter | ✅ Closed |
| [#24650](https://github.com/NousResearch/hermes-agent/issues/24650) | `get_timezone()` TOCTOU | ✅ Closed |
| [#24613](https://github.com/NousResearch/hermes-agent/issues/24613) | `get_last_init_error()` reads without documented lock | ✅ Closed |
| [#136281](https://github.com/NousResearch/hermes-agent/issues/136281) | Update check fails: `stable.json` 404 | ✅ Closed (13 comments — top issue of the day) |
| [#47762](https://github.com/NousResearch/hermes-agent/issues/47762) | `send_message` doesn't render Rich Messages (marked duplicate) | ✅ Closed |
| [#102850](https://github.com/NousResearch/hermes-agent/issues/102850) | Desktop "This machine" shows remote backend hardware | ✅ Closed |
| [#171092](https://github.com/NousResearch/hermes-agent/issues/171092) | Desktop "Add provider…" opens global route, not current profile | ✅ Closed |

**Net effect:** a meaningful reduction in the project's "flaky concurrency" debt, and closure of two user-visible Desktop bugs. The PR side, however, shows only 9 merged/closed against 41 open — the day's *fixes are landing*, but the *review queue is growing*.

---

## 4. Community Hot Topics

Ranked by comment volume:

1. **[#136281 — Update check fails: `hermes-assets.nousresearch.com` returns 404 for `stable.json`](https://github.com/NousResearch/hermes-agent/issues/136281)** — *13 comments, now CLOSED.* The single hottest issue. Root cause diagnosed as the stable release channel manifest returning HTTP 404, causing `hermes` to report `Channel object not found` / `release-unavailable`. **Underlying need:** reliable, transparent update infrastructure; users need the updater to fail gracefully and self-heal. Given today's canary release, this is a high-priority infra fix.

2. **[#110126 — Output-cap/truncation is a four-subsystem systemic failure class (DeepSeek V4 root cause)](https://github.com/NousResearch/hermes-agent/issues/110126)** — *6 comments, OPEN, P2.* Argues that `finish_reason='length'` truncation is **one failure class across four subsystems affecting 35+ scattered issues**, not dozens of isolated P3s. **Underlying need:** users want maintainers to treat truncation as a systemic root cause (DeepSeek V4) rather than whack-a-mole; strong signal for a consolidated fix.

3. **[#142944 — Symlink/junction profile folders can't chat, clients never connect](https://github.com/NousResearch/hermes-agent/issues/142944)** — *5 comments, 1 👍, OPEN.* Windows junction / macOS-Linux symlink profiles are listed and served but clients fail to connect. **Underlying need:** portability of user data layouts (external drives, synced folders) — a real Windows power-user pain point.

4. **[#102850 — Desktop "This machine" shows remote backend resources](https://github.com/NousResearch/hermes-agent/issues/102850)** — *4 comments, 1 👍, CLOSED.* Misleading hardware labeling when connected to a remote gateway.

5. **Concurrency TOCTOU trio** ([#24687](https://github.com/NousResearch/hermes-agent/issues/24687), [#24681 vision/kimi](https://github.com/NousResearch/hermes-agent/issues/24681), [#24680 session_search](https://github.com/NousResearch/hermes-agent/issues/24680), [#24640 context autodetect](https://github.com/NousResearch/hermes-agent/issues/24640)) — *4 comments each.* A single reporter (`wesleysimplicio`) is driving a broad concurrency audit; several now merged.

**Pattern:** The community's energy splits between **infrastructure reliability** (updates, truncation, concurrency) and **Desktop/polish UX** (profiles, provider routing, hardware labels).

---

## 5. Bugs & Stability

Ranked by severity, with fix-PR status:

**P2 — High**
- **[#110126 — DeepSeek V4 output truncation systemic failure class](https://github.com/NousResearch/hermes-agent/issues/110126)** (OPEN). 35+ open issues collapse into one root cause. No single fix PR identified; flagged `sweeper:partial`. **Highest-priority open stability concern.**
- **[#24640 — Incorrect context auto-detection](https://github.com/NousResearch/hermes-agent/issues/24640)** (OPEN, P2). Reported actual `ctx_window` ≠ detected (120000 vs. 256K shown), affecting local oMLX-hosted MiniMax. Risk of premature truncation/overrun.
- **[#179798 — Hosted group chat: member replies can't send images/files](https://github.com/NousResearch/hermes-agent/issues/179798)** (OPEN, P2). `MEDIA:` paths render as literal text in rooms but work in 1:1 chats. Delivery-scope regression.
- **[#162946 — Terminal `&` guard false-positive on heredoc body](https://github.com/NousResearch/hermes-agent/issues/162946)** (OPEN, P2). Foreground terminal refuses legitimate commands where `&` appears only inside a quoted heredoc. Reported by an Opus 5.5 agent on behalf of a user.
- **[#179827 (PR) — queued messages to offline machine now flush once and only once](https://github.com/NousResearch/hermes-agent/pull/179827)** (OPEN, P2). Fix pending review.
- **[#180366 (PR) — Desktop dictation loses words; Stop/Esc don't mute mic](https://github.com/NousResearch/hermes-agent/pull/180366)** (OPEN, P2). Fix pending.

**P3 — Medium**
- **[#24681 — `vision_analyze` fails with `kimi-coding` provider](https://github.com/NousResearch/hermes-agent/issues/24681)** (OPEN). Native vision fast path blocked; requires `hermes setup` despite config. `sweeper:partial`.
- **[#24680 — `session_search` only indexes LLM summaries, not raw session text](https://github.com/NousResearch/hermes-agent/issues/24680)** (OPEN). Active sessions invisible; cross-session recall unreliable.
- **[#24733 (PR) — dashboard custom theme first-paint flash](https://github.com/NousResearch/hermes-agent/pull/24739)** (OPEN). Cosmetic but visible.
- **[#154723 — Four Windows test-portability failures](https://github.com/NousResearch/hermes-agent/issues/154723)** (OPEN). Fixtures only, no product impact.
- **[#180171 — `worker_turn_scope`/`construct_kwargs` leak `JSONDecodeError` on corrupt frame](https://github.com/NousResearch/hermes-agent/issues/180171)** (CLOSED, P3). Unhandled `json.loads` on corrupt managed-worker frame.

**Security-flagged PRs in flight (good sign):** [#179130 (media-dir credential leak) in PR](https://github.com/NousResearch/hermes-agent/pull/179130), [#179157 (approval gate for `hermes config set` on security/hooks)](https://github.com/NousResearch/hermes-agent/pull/179157), [#180236 (ask before `crontab -r`)](https://github.com/NousResearch/hermes-agent/pull/180236), [#180393 (git reset --hard arg-order)](https://github.com/NousResearch/hermes-agent/pull/180393), [Bitwarden token redaction PR](https://github.com/NousResearch/hermes-agent/pull/180218). A clear **security-hardening theme** is underway.

---

## 6. Feature Requests & Roadmap Signals

Active feature requests (predicting next-version candidates):

- **[#180001 — Kanban: notify subscribers when a task pauses for quota](https://github.com/NousResearch/hermes-agent/issues/180001)** (P3, billing). Cites 199 quota stops across 7,830 cards/30 days. Likely to land as a **gateway/cron notification** improvement.
- **[#163813 — Bounded request-policy context for web providers; scope `web_search` memo entries](https://github.com/NousResearch/hermes-agent/issues/163813)** (P3). Extends `search(query, limit)` to carry interactive-vs-background intent. Plugin-API evolution signal.
- **[#24675 — Persist compression summaries to SQLite + `temp_memory.md` for cross-session memory](https://github.com/NousResearch/hermes-agent/issues/24675)** (P3, substantial). Directly addresses the same pain as #24680; likely to be prioritized together.
- **[#65834 — One-click "Last prompt" shortcut for long Desktop conversations](https://github.com/NousResearch/hermes-agent/issues/65834)** (P3, 1 👍). Small, high-value Desktop UX.
- **[#24733 — `/yolo <duration>` and `/yolo until <time>` bounded auto-expiry](https://github.com/NousResearch/hermes-agent/issues/24733)** (P3). Popular ergonomic safety feature.

**Prediction:** The next stable will likely bundle **memory/session-search persistence** (#24675/#24680), **web-provider policy context** (#163813), and **quota-pause notifications** (#180001), alongside the security-hardening PR train already in flight.

---

## 7. User Feedback Summary

**Pain points voiced:**
- **Update infrastructure distrust** — the `stable.json` 404 (#136281) directly broke the update path; 13 comments show this touched many users.
- **Truncation / context confusion** — users report models "spiraling" on `finish_reason='length'` (#110126) and wrong context windows (#24640), eroding trust in long sessions.
- **Desktop polish gaps** — provider routing to wrong profile (#171092), misleading "This machine" hardware (#102850), worktree dialog focus (#167545), dictation word-loss (#180366).
- **Windows-specific friction** — symlink/junction profiles (#142944) and test-portability (#154723) suggest Windows is a second-class platform in edge cases.
- **Memory continuity** — recurring requests that recall survive restarts (#24675, #24680).

**Positive signals:**
- Multiple attributions like *"Posted by Opus 5.5 running on Hermes Agent, acting on behalf of @mgr-nick"* (#162946) — users **dogfooding the agent to file its own bug reports**, a strong sign of engagement.
- Fast, coordinated closure of the TOCTOU sweep — users get visible responsiveness on concurrency reports.

**Overall satisfaction:** Mixed-positive. Infrastructure reliability and truncation remain the two areas most likely to generate dissatisfaction; Desktop and memory are the most active improvement surfaces.

---

## 8. Backlog Watch

Important items needing maintainer attention (oldest / longest-running / highest leverage):

1. **[#110126 — DeepSeek V4 systemic truncation](https://github.com/NousResearch/hermes-agent/issues/110126)** — Open since **2026-09-13**, 35+ linked issues, no consolidated fix. **Highest-leverage open item**; needs an owner and a unified remediation plan.
2. **[#142944 — Symlink/junction profile connection failure](https://github.com/NousResearch/hermes-agent/issues/142944)** — Open since **2026-10-22**, only 5 comments despite cross-platform (Windows+macOS+Linux) impact. Under-triaged for its severity.
3. **[#154723 — Windows test-portability failures](https://github.com/NousResearch/hermes-agent/issues/154723)** — Open since **2026-11-12**. Low risk but blocks Windows contributor confidence.
4. **[#65834 — "Last prompt" Desktop shortcut](https://github.com/NousResearch/hermes-agent/issues/65834)** — Open since **2026-07-16**, 1 👍, no PR. Small feature aging in the queue.
5. **[#24690 — Replace 129 `print()` calls with proper logging in gateway/platforms](https://github.com/NousResearch/hermes-agent/issues/24690)** — Open since **2026-05-13**, `sweeper:maintenance`. Medium-effort cleanup that improves observability everywhere.
6. **[PR #103171 — Branded HTML cron email + generation gate](https://github.com/NousResearch/hermes-agent/pull/103171)** — Open since **2026-09-04** (PR), now marked **duplicate**; needs consolidation into the canonical fix to avoid duplicate work.
7. **[PR #154388 — Remote-gateway bots with gateway badge + outage resilience](https://github.com/NousResearch/hermes-agent/pull/154388)** — Open since **2026-11-12**, broad blast radius; has been waiting on review for ~7 weeks.

**Watch item:** The **41 open vs. 9 merged PR ratio** is the clearest health risk today — the project is generating fixes faster than it is reviewing them, and several security PRs (#179130, #179157, #180236, #180393) would benefit from expedited review.

---

*Data source: GitHub activity for NousResearch/hermes-agent, 24h window ending 2026-12-31. Release notes were partially truncated in the provided dataset; figures reflect only the supplied items.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-31

## 1. Today's Overview

QwenPaw enters the final day of 2026 with **high engineering velocity but zero releases**: 6 issues and 29 PRs were updated in the last 24h, yet no new version was cut. Activity is dominated by defensive/security hardening and sandbox correctness work — 8 of the 12 most recent PRs are `fix(...)` patches touching path traversal, auth bypass, git argument injection, and environment variable filters. A cluster of **backup/restore regressions** (Issues #9552, #9549) and **subagent/ultrawork session isolation bugs** (#9574, #9575) points to instability introduced around the 2.3.1.post1 → 2.3.2b1 transition. The project remains healthy in contribution terms (multiple first-time contributors, long-running PRs being revived), but the backlog of open PRs (27 open vs. 2 merged/closed) is a growing review bottleneck.

---

## 2. Releases

**None.** No new releases in the last 24h. Latest tracked version in issues is `2.3.1.post1` (stable) and `2.3.2b1` (`main` @ `f1489f0` / `56acedc32`), suggesting 2.3.2 is in beta stabilization rather than release-ready.

---

## 3. Project Progress

Only **2 PRs were merged/closed** today, both worth noting:

- **[#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) [CLOSED, Under Review, size/XXXL] feat(harness): switch between multiple Harnesses in the same Console chat** — the landmark feature allowing users to switch between QwenPaw's built-in agent and Codex mid-conversation. Its follow-up **[#9565](https://github.com/agentscope-ai/QwenPaw/pull/9565)** (optional Claude Agent + configurable ACP plugins) opened the same day, confirming the multi-harness architecture is now landing incrementally.
- **[#9562](https://github.com/agentscope-ai/QwenPaw/pull/9562) [CLOSED, first-time-contributor, size/S] fix(backup): preserve checkpoint Git directories during restore** — restores `objects/` and `refs/` for `checkpoints/shadow.git` when backing up file-only archives.

Additionally, one **bug issue closed** as fixed: **[#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552)** (workspace backup failure + model config not restored) and **[#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549)** (chat deletion blocking backups), both resolved within ~24h of filing — a positive responsiveness signal despite the underlying backup subsystem instability.

---

## 4. Community Hot Topics

Ranked by comment activity:

| Item | Type | Comments | Link |
|---|---|---|---|
| #9552 Backup/restore fails, model params lost | Issue (CLOSED) | 6 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9552) |
| #9574 `/ultrawork` in one session kills another session's fork | Issue (OPEN) | 3 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9574) |
| #9549 Chat deletion fails after restore, blocks backups | Issue (CLOSED) | 3 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9549) |
| #9575 `spawn_subagent(fork=True)` uses wrong repo | Issue (OPEN) | 2 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9575) |
| #9553 Wake-turn hard-cancelled at 600s | Issue (OPEN) | 2 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9553) |
| #9573 macOS Seatbelt `deny_paths` bypass | Issue (OPEN) | 1 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9573) |

**Underlying needs:** (a) *Reliability of the backup/restore lifecycle* — two of the top three threads describe the same subsystem failing under different entry points, indicating architectural fragility rather than isolated bugs; (b) *Multi-session / multi-agent isolation* — #9574 and #9575 both stem from agents sharing default repository/project state, suggesting the session-scoping model needs a rethink; (c) *Long-running agent trust* — #9553 shows the 600-second wake timeout is too rigid for genuine agent workloads.

---

## 5. Bugs & Stability

Ranked by severity:

1. **🔴 HIGH — [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553) Background task notification hard-cancelled at `WAKE_TIMEOUT_SECONDS=600`** while the agent is actively working on the task the notification requested. Affects Desktop (Windows 10). Result is lost work and false failure reports. No fix PR yet.
2. **🔴 HIGH — [#9574](https://github.com/agentscope-ai/QwenPaw/issues/9574) Session cross-contamination:** starting `/ultrawork`, `/team`, or `/autopilot` in a second session marks the first session's live forks as superseded, causing completed work to be reported as failed. Reproducible on `main` @ `f1489f0`. No fix PR yet.
3. **🟠 MEDIUM — [#9575](https://github.com/agentscope-ai/QwenPaw/issues/9575) `spawn_subagent(fork=True)` binds to the agent's default repository, not the chat-bound one** — forked subagents work on the wrong files and branches cannot be merged back. No fix PR yet.
4. **🟠 MEDIUM — [#9573](https://github.com/agentscope-ai/QwenPaw/issues/9573) macOS Seatbelt `deny_paths` bypassed** by writable mount allows, symlink aliases, ancestor renames, and non-canonical paths. Security-relevant. **Fix PR exists: [#9576](https://github.com/agentscope-ai/QwenPaw/pull/9576)** (first-time contributor, size/XL).
5. **🟡 RESOLVED (today) — [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) / [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) Backup and restore failures** — workspace packaging aborts, chat deletion cleanup never completes, model configuration is silently dropped on restore (forcing users to re-enter API keys and multimodal/thinking-strength settings). Both closed; verify fixes in 2.3.2.

**Security-adjacent fix PRs in flight (from today's batch):** [#9571](https://github.com/agentscope-ai/QwenPaw/pull/9571) path traversal in backup restore, [#9572](https://github.com/agentscope-ai/QwenPaw/pull/9572) loopback auth exemption via trusted proxy, [#9570](https://github.com/agentscope-ai/QwenPaw/pull/9570) git option-like ref injection, [#9569](https://github.com/agentscope-ai/QwenPaw/pull/9569) `GIT_*`/`NODE_OPTIONS` env leakage, [#9567](https://github.com/agentscope-ai/QwenPaw/pull/9567) fail-closed on auth file load error, [#9568](https://github.com/agentscope-ai/QwenPaw/pull/9568) AST validator introspection bypass. This is an unusually concentrated security hardening push — likely a coordinated audit response.

---

## 6. Feature Requests & Roadmap Signals

Currently open feature PRs that signal where the roadmap is heading:

- **Multi-harness agents** — [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) (merged/closed) + [#9565](https://github.com/agentscope-ai/QwenPaw/pull/9565) (Claude Agent + ACP plugins). Expect harness-switching to be the headline capability of the next minor release.
- **Search provider expansion** — [#9563](https://github.com/agentscope-ai/QwenPaw/pull/9563) adds You.com as a fourth `web_search` provider (with a China-reachable mirror), and [#9564](https://github.com/agentscope-ai/QwenPaw/pull/9564) adds a full You.com Search tool plugin (`you_search`, `you_extract`).
- **Model fallback observability** — [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) surfaces `model_used` / `model_requested` in chat responses, complementing [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020)'s fallback-candidate cooldown logic.
- **Theming/plugin SDK depth** — [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) adds shape, depth, and focus theme tokens, following the 31 semantic color roles opened in #8787.
- **Channel resilience** — [#9558](https://github.com/agentscope-ai/QwenPaw/pull/9558) decouples worker startup from platform connectivity (fixes 10-second startup loss).

**Prediction for next version (2.3.2 stable or 2.4):** harness switching, You.com search integration, backup/restore correctness fixes, and the security-hardening batch. The user-facing pain in #9552 (re-entering model API keys and multimodal parameters after restore) is a strong candidate for a dedicated config-export improvement.

---

## 7. User Feedback Summary

**Dissatisfaction drivers:**
- *Data portability is broken* — users cannot reliably back up workspaces containing conversations, and restoring does not bring back model configurations, forcing manual re-entry of API keys and multimodal/thinking parameters across many models (#9552). This is described as "极度繁琐" (extremely tedious) and is the most-commented thread of the day.
- *Backup failures cascade* — a single stale "conversation deletion cleanup is pending" state permanently blocks all future backups (#9549), which users experience as data-loss risk with no self-service recovery.
- *Agent trust erosion* — work that visibly completes is reported as failed (#9574), and long-running tasks are killed at a fixed 600s regardless of actual progress (#9553). Both undermine confidence in the autopilot/ultrawork modes that QwenPaw markets as differentiators.
- *Cross-platform rough edges* — macOS sandboxing is under-active (#9573) while Windows desktop users hit the wake-timeout bug (#9553), suggesting platform-specific QA gaps.

**Satisfaction signals:** Rapid closure of #9552 and #9549 within ~24h, plus the volume of first-time contributors (AnityaLab, OPCI-2208-IVL, bei7777, tzhu0704) and the revival of month-old PRs (#8384, #8389, #8445, #8628), indicate an engaged, responsive maintainer community.

---

## 8. Backlog Watch

Long-unanswered / stalled important items needing maintainer attention:

| Item | Age | Why it matters | Link |
|---|---|---|---|
| #8020 feat(providers): model fallback cooldown | ~3 months | Directly addresses repeated retry backoff (5x) on known-broken primaries; no comments despite size/XXXL | [link](https://github.com/agentscope-ai/QwenPaw/pull/8020) |
| #8384 fix(hub): Docker-in-container runtime reachability | ~2 months | Blocks containerized Hub deployments; core infra | [link](https://github.com/agentscope-ai/QwenPaw/pull/8384) |
| #8389 fix(app): read `QWENPAW_CORS_ORIGINS` at runtime | ~2 months | Web UI/CLI-saved CORS origins silently ignored — a functional gap for self-hosters | [link](https://github.com/agentscope-ai/QwenPaw/pull/8389) |
| #8445 fix(mcp): legacy Streamable HTTP handshake | ~2 months | Compatibility with a class of MCP servers (e.g. ezBookkeeping, #8424) | [link](https://github.com/agentscope-ai/QwenPaw/pull/8445) |
| #8628 feat(providers): model fallback metadata | ~7 weeks | Observability for silent model switches; low-risk, size/M | [link](https://github.com/agentscope-ai/QwenPaw/pull/8628) |
| #9474 feat(plugins): theme tokens | ~1 week | Part of the broader plugin SDK campaign (#8071, #8787) | [link](https://github.com/agentscope-ai/QwenPaw/pull/9474) |

**Health note:** With 27 open PRs vs. 2 closed in 24h, the merge/review pipeline is the project's clearest bottleneck — several high-value fixes have been waiting 2–3 months. Prioritizing review capacity (or recruiting additional maintainers with merge rights) would convert today's impressive contribution volume into shipped value.

---
*Generated from GitHub activity data for agentscope-ai/QwenPaw on 2026-12-31. All links point to the canonical repository.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-31

## 1. Today's Overview

ZeroClaw shows **high-velocity, high-complexity activity** heading into the new year: 29 issues and 50 PRs were touched in the last 24 hours, with 11 PRs merged/closed and 5 issues closed. However, the project carries **elevated risk signals** — multiple `risk:high` and S0/S1 severity items are open, including an active advisory-scan failure (RUSTSEC-2026-0724/0740/0741) and a confirmed shell-allowlist bypass (#13848). No new releases were cut today, and the `release:v0.9.1` size-cap task (#11580) remains unresolved with only ~0.7 MB of headroom under the 64 MiB binary limit. Activity is concentrated in runtime/session, channel ordering fixes, memory/RAG, and security hardening — a healthy but **stability-stressed** posture.

## 2. Releases

**No new releases today.** No changelog or migration notes to report.

Notable release-adjacent blockers:
- [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — x86_64 Linux release binary is ~0.7 MB under the 64 MiB cap; needs a documented headroom policy before v0.9.1 ships (`release-gate`, p1).
- [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) / [#13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863) — recurring advisory-scan failures may gate the next release.

## 3. Project Progress

**Closed / merged today (11 PRs, 5 issues):**
- [#13661](https://github.com/zeroclaw-labs/zeroclaw/pull/13661) (closes [#9665](https://github.com/zeroclaw-labs/zeroclaw/issues/9665)) — WeCom health checks made side-effect-free and errcode-aware; Channel Doctor no longer sends visible test messages.
- [#13648](https://github.com/zeroclaw-labs/zeroclaw/pull/13648) — Observability broadcast hooks now fan out to all live scoped hooks instead of newest-wins.
- [#13767](https://github.com/zeroclaw-labs/zeroclaw/pull/13767) — Discord approval/gate prompts consolidated onto a shared message sender.
- [#13772](https://github.com/zeroclaw-labs/zeroclaw/pull/13772) — Discord message-split tests now verify full content reassembly.
- [#13776](https://github.com/zeroclaw-labs/zeroclaw/pull/13776) — Sandbox `deny_read` home-path assertion tightened (no longer accepts empty/wrong paths).
- [#13765](https://github.com/zeroclaw-labs/zeroclaw/pull/13765) — Arduino firmware now discards overlong serial frames through the delimiter.
- [#12840](https://github.com/zeroclaw-labs/zeroclaw/issues/12840) (closed) — Webhook channels no longer drop conversation history between turns.
- [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279) (closed) — Channel startup transcript-cap data-loss window addressed.
- [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) (closed) — Firejail `--nowheel` sandbox failure resolved.

**In flight (large PRs awaiting review):** [#13643](https://github.com/zeroclaw-labs/zeroclaw/pull/13643) (browser `capability_status`), [#13655](https://github.com/zeroclaw-labs/zeroclaw/pull/13655) (durable peer-agent turn linking/cancel), [#13659](https://github.com/zeroclaw-labs/zeroclaw/pull/13659) (duplicate final-reply suppression), [#13861](https://github.com/zeroclaw-labs/zeroclaw/pull/13861) (approval/recovery stack integration).

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#11235](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) RFC: Knowledge corpus / RAG for the agent | 9 | Strong demand for operator-owned document retrieval; `type:rfc`, `risk:high` |
| [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) Binary size cap policy | 9 | Release governance debate, `status:accepted` |
| [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) OpenRouter spend shows $0.00 | 8 | Cost-observability gap for OpenRouter users |
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) OpenAI-compatible chat completions endpoint | 7 | Interop with Open WebUI/LobeChat; long-running (since June) |

**Underlying needs:** The community is pushing ZeroClaw toward (a) **document-grounded answers (RAG)** rather than raw model recall, (b) **drop-in OpenAI API compatibility** so existing tooling can connect, and (c) **accurate cost/usage telemetry** across providers. The size-cap thread reflects maintainer rigor around release determinism rather than a user-facing feature.

## 5. Bugs & Stability

**S0 — security/data-loss:**
- [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) — `shell` tool allowlist bypass: argument checks miss equivalent forms (`python3 -c`, `npm exec`, etc.), so allowlisted programs run refused commands. `p1`, `domain:security`.
- [#12299](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) — `/v1/chat/completions` runs shell tool calls **without the dashboard approval prompt**. S0, security review confirmed.
- [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) — Skills silently dropped when `max_system_prompt_chars` (64k default) is exceeded — occurs whenever all tools are enabled. Related: [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) (limit not enforced; unsafe unlimited default).

**S1 — workflow blocked:**
- [#13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) — `ask_user` followed by an action in the same reply executes the action **before** the user answers, even on "No."
- [#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) (closed) — SOP step deletion/add edited wrong row.

**S2 — degraded behavior:**
- [#13865](https://github.com/zeroclaw-labs/zeroclaw/issues/13865) — Telegram `channel_post` updates silently dropped.
- [#13883](https://github.com/zeroclaw-labs/zeroclaw/issues/13883) — Bluesky dispatches unread threads newest-first (**fix PR exists:** [#13885](https://github.com/zeroclaw-labs/zeroclaw/pull/13885)).
- [#13779](https://github.com/zeroclaw-labs/zeroclaw/issues/13779) — llama.cpp/vLLM/LM Studio/custom providers still time out at 120 s when `timeout_secs` unset.
- [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) — OpenRouter cost/token classification broken.

**CI/security:**
- [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832), [#13863](https://github.com/zeroclaw-labs/zeroclaw/issues/13863) — Advisory scan failures (RUSTSEC-2026-0724, 0740, 0741).

**Fix status:** Reddit oldest-first (#13887) and Bluesky oldest-first (#13885) fixes are open; the shell-approval and allowlist bypasses have **no linked fix PR yet**.

## 6. Feature Requests & Roadmap Signals

- **OpenAI-compatible endpoint** [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) — in progress; likely for v0.9.x given ecosystem demand.
- **RAG / knowledge corpus** [#11235](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) — RFC accepted-ish; high architectural lift, likely post-v1.0.
- **Browser `capability_status` tool** [#13643](https://github.com/zeroclaw-labs/zeroclaw/pull/13643) — near merge.
- **Configurable `web_fetch` User-Agent** [#13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844) and **Keenable `objective` param** [#13301](https://github.com/zeroclaw-labs/zeroclaw/issues/13301) — small, likely next minor.
- **External reranker auth + custom CA** [#13878](https://github.com/zeroclaw-labs/zeroclaw/issues/13878) / PR [#13879](https://github.com/zeroclaw-labs/zeroclaw/pull/13879) — enterprise-oriented; candidate for v0.9.1.
- **Discord opt-out of built-in `/ask`** [#13660](https://github.com/zeroclaw-labs/zeroclaw/pull/13660) — channel flexibility.
- **Stability-tiers docs page** [#13881](https://github.com/zeroclaw-labs/zeroclaw/issues/13881) — v1.0.0 checklist item from #12712.

**Prediction:** v0.9.1 will likely bundle the reranker auth (#13879), WeCom health fix (#13661, merged), channel ordering fixes (#13885/#13887), and possibly the size-cap policy decision (#11580). RAG and the OpenAI endpoint will slip to later.

## 7. User Feedback Summary

- **Cost visibility is a real pain:** OpenRouter users report `$0.00` spend and misclassified "free tok" (#11204) — undermines budget trust.
- **Local-model users are second-class:** Unset `timeout_secs` still abandons llama.cpp/vLLM/LM Studio at 120 s (#13779), while Ollama got a 600 s fix.
- **Prompt-budget fragility:** Operators enabling many tools lose skills silently (#13786) and can exceed budgets without warnings (#11908) — the `64000` default is too tight for real deployments.
- **Security posture concerns:** Approval prompts are inconsistent across surfaces (dashboard vs. `/v1/chat/completions`, #12299) and shell allowlists can be bypassed (#13848) — eroding trust for production use.
- **Interop demand:** Users want OpenAI-compatible clients (Open WebUI, LobeChat) to "just work" (#8550).
- **Satisfaction signals:** Quick closures of channel data-loss bugs (#12840, #12279) and fast channel-ordering PRs (#13885, #13887) indicate responsive maintainership.

## 8. Backlog Watch

Long-running or high-importance items needing maintainer attention:

- [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) — OpenAI-compatible endpoint, open since **2026-06-30** (6 months), 7 comments, `status:in-progress`. High community value; needs a merge path.
- [#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420) — Anthropic stored OAuth profiles, open since **2026-07-26**, `trusted contributor`, `risk:high`, size XL. Stalled despite trust signal.
- [#9511](https://github.com/zeroclaw-labs/zeroclaw/issues/9511) — Diff-aware Semgrep advisory PR comments, open since **2026-07-28**, `status:accepted`, size:S — low effort, high security value, still unshipped.
- [#9641](https://github.com/zeroclaw-labs/zeroclaw/issues/9641) — Dashboard reconnect harness, open since **2026-08-01**, `status:accepted`. Blocks confidence in detached-turn behavior.
- [#11235](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) — RAG RFC since **2026-09-29**, 9 comments, `needs-author-action`, `risk:high`. Strategic direction decision pending.
- [#13373](https://github.com/zeroclaw-labs/zeroclaw/pull/13373) — Goal Mode V1 slice 17/17, open since **2026-12-14**, size XL, multi-area. Likely needs reviewer bandwidth to land.
- [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) — Release size gate policy, since **2026-10-06**, `release:v0.9.1` — **ship-blocking** if undecided.

---

**Health verdict:** ZeroClaw is actively maintained with strong merge throughput and responsive channel/runtime fixes, but carries **compounding security and prompt-budget debt** (three S0-class items open) plus unresolved release-gate and advisory-scan issues. Priority for maintainers in the next cycle: land fix PRs for #13848/#12299 (shell/approval bypass), decide #11580 (size cap), and resolve the RUSTSEC advisory failures before cutting v0.9.1.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*