# OpenClaw Ecosystem Digest 2026-12-23

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-23 01:14 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-23

## 1. Today's Overview

OpenClaw shows **very high development velocity** with 500 issues and 500 PRs updated in the last 24 hours, plus 2 new releases (v2026.12.21-beta.1 and v2026.12.18). The project is in an active stabilization phase: a large share of today's activity is bug-fix PRs targeting update/install reliability, session admission, and cron/automation correctness. However, several **P0/P1 crash-loop and data-loss issues** remain open (e.g., Docker Desktop SQLite corruption, macOS app memory blow-up, session admission failures), suggesting the beta line still carries meaningful stability risk. Maintainer throughput is strong (226 PRs merged/closed), but a growing "stale" backlog of product-decision-blocked issues indicates triage bandwidth is a bottleneck. Overall health: **high activity, moderate stability risk, healthy contribution pipeline**.

## 2. Releases

Two releases landed.

**v2026.12.21-beta.1** — Highlights:
- **OpenClaw ID**: opt into v2 from the Control UI; preserve the claw's address when upgrading remote access; save a readable recovery kit to 1Password. (#227612, #228979, #228982, #229753 — thanks @jalehman)
- **Side Chat**: explore a question beside the main conversation.

**v2026.12.18** — Highlights:
- **Knowledge**: import saved memories for all agents at once, or bring in LanceDB memories for a single agent. (#223912, #215320 — thanks @daniel-lxs)
- **Session approvals**: session creators can approve a guest's tool call once, or allow the tool for the rest of the session.

No explicit breaking changes or migration notes were published in the release bodies. The recovery-kit/1Password feature and remote-access address preservation are the most notable operational changes.

## 3. Project Progress

226 PRs were merged/closed in the last 24h. Notable closed items and fix directions:

- **#229992 [CLOSED, P0]** — Docker Desktop (macOS) `fakeowner` fsType caused cross-VM rollback-journal policy to be skipped → SIGBUS and corrupt `openclaw.sqlite`. Closed same day it was filed. [link](https://github.com/openclaw/openclaw/issues/229992)
- **#211218 [CLOSED]** — GitHub publication failing after 2026.12.1 upgrade due to missing `verified_email_json` column (schema migration gap). [link](https://github.com/openclaw/openclaw/issues/211218)
- **#230286 [CLOSED]** — `claude-cli` "requires usage credits" misclassified as unknown, cooling down the whole auth profile instead of just the model. [link](https://github.com/openclaw/openclaw/issues/230286)
- **#229544 [CLOSED]** — Windows update retrying EPERM on stale `.collecting-*` dirs without reporting it. [link](https://github.com/openclaw/openclaw/issues/229544)
- **#138260, #172031, #165674, #199216, #194547** — older stale issues closed.

Active fix PRs advancing: shutdown watchdog timing on Bun 1.5 (#230839), Doctor profile scoping (#230832, #230860), cron timeout diagnostics (#230062), Android attachment save/share (#226662), Anthropic hosted web search (#230825), Qwen plan/region selection (#230691).

## 4. Community Hot Topics

Most-commented issues (by discussion volume):

1. **#181662 [OPEN, P2, crash-loop]** — `npm update` keeps Gateway stopped ~19 min during activation; downtime grows each release. 27 comments. [link](https://github.com/openclaw/openclaw/issues/181662) — *Underlying need: predictable, low-downtime upgrade path for self-hosted users.*
2. **#211588 [OPEN, P1, crash-loop]** — Plugin loads during agent runs recopy every package/dependency on the Gateway main thread (2.5–11.7s stalls). 18 comments. [link](https://github.com/openclaw/openclaw/issues/211588) — *Need: plugin registry caching / incremental generation reuse.*
3. **#190307 [OPEN, P1]** — Gateway restart leaves agents permanently "degraded" (admission timeout); repair hint points to full `doctor --fix`. 17 comments. [link](https://github.com/openclaw/openclaw/issues/190307)
4. **#195397 [OPEN, P2]** — Gateway-started runs cannot declare a reply optional; explicit `NO_REPLY` replaced by fallback text. 15 comments. [link](https://github.com/openclaw/openclaw/issues/195397)
5. **#203582 [OPEN, P3]** — `chat.inject` notes never reach the model; agent answers first reply "blind." 13 comments. [link](https://github.com/openclaw/openclaw/issues/203582)

**Pattern**: the dominant community concern is **agent session lifecycle integrity** — admission, continuation custody, and message/state delivery across restarts and handoffs.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status |
|---|---|---|
| **P0** | #229992 Docker Desktop macOS bind mounts → SIGBUS + corrupt `openclaw.sqlite` | CLOSED (fixed) |
| **P1** | #211588 Plugin registry recopy stalls Gateway main thread 2.5–11.7s | OPEN, no fix PR |
| **P1** | #190307 Gateway restart permanently degrades agents (admission timeout) | OPEN, needs live repro |
| **P1** | #222571 Session admission fails for all non-live-interactive runs (MCP "status pending") | OPEN, needs info |
| **P1** | #208784 One `tools.deny` entry makes every Codex turn fail (1 MiB exec description on large MCP catalogs) | OPEN, source repro |
| **P1** | #212156 macOS app dashboard freezes, WebContent rAF loop grows to 19 GB | OPEN, no fix PR |
| **P2** | #181662 ~19 min Gateway downtime during npm update | OPEN, 27 comments |
| **P2** | #210270 `doctor --fix` hangs 37 min in legacy state migrations (quadratic Map copy) | OPEN |
| **P2** | #212874 Windows npm update exits 0 but CLI stays on old version | OPEN |
| **P2** | #209610 `logging.level` hot reload doesn't reach spawned module copies | OPEN, linked PR |
| **P2** | #214105 `kind:command` cron non-zero exit doesn't fire `failureAlert` (2026.11.10 regression) | OPEN |

**Takeaway**: crash-loop and data-loss issues are being actively closed, but several P1 session-state and performance regressions lack fix PRs and need maintainer attention.

## 6. Feature Requests & Roadmap Signals

- **#181791 [P3, security]** — Durable owner-native execution provenance for safe interruption recovery. [link](https://github.com/openclaw/openclaw/issues/181791)
- **#211568 [P2]** — Durable Goal pursuit: recover autonomously after run failures instead of manual Resume. [link](https://github.com/openclaw/openclaw/issues/211568)
- **#213039 [P2]** — Bounded hosted meetings across configured A2A peers. [link](https://github.com/openclaw/openclaw/issues/213039)
- **#213791 [P2]** — Provider content-filter recovery: quarantine-and-retry for poisoned sessions. [link](https://github.com/openclaw/openclaw/issues/213791)
- **#152863 [P2]** — Public external-supervisor graceful-stop handshake. [link](https://github.com/openclaw/openclaw/issues/152863)
- **#210218 [P2]** — Supervised update path for NixOS-managed Gateways. [link](https://github.com/openclaw/openclaw/issues/210218)

**Prediction**: durable Goal/interruption recovery (#181791, #211568) and provider content-filter recovery (#213791) align with the current session-integrity theme and are strong candidates for near-term roadmap inclusion. NixOS and external-supervisor support reflect growing enterprise/self-hosted demand.

## 7. User Feedback Summary

**Pain points:**
- **Upgrade reliability** dominates: multi-minute Gateway downtime (#181662), silent version mismatches on Windows (#212874), EPERM retries (#229544), and schema-migration gaps (#211218).
- **Session/state loss**: messages sent during agent work not shown in macOS UI (#230432), `chat.inject` invisible to the model (#203582), goals losing continuation custody across restarts (#192988).
- **Cross-platform parity gaps**: Linux lacks `gateway stop --disable` equivalent (#165674); Android notifications open wrong screen (#197221); WSL dashboard launch fails (#229951).
- **Identity/UX friction**: same person shown as different senders across WebUI/Telegram (#197730); usage footer sent as standalone message (#195256).

**Satisfaction signals**: rapid same-day closure of P0/P1 issues, active maintainer-authored fix PRs, and a steady beta cadence indicate responsive maintenance. Dissatisfaction centers on **stability of the update path and session continuity** rather than features.

## 8. Backlog Watch

Long-unanswered or product-decision-blocked items needing maintainer attention:

- **#181662** (created 2026-10-23, 27 comments) — Gateway downtime during update; high user impact, no fix PR. [link](https://github.com/openclaw/openclaw/issues/181662)
- **#190307** (2026-11-01, 17 comments) — P1 agent degradation after restart; needs live repro. [link](https://github.com/openclaw/openclaw/issues/190307)
- **#195397** (2026-11-08, 15 comments) — `NO_REPLY` semantics; needs product decision. [link](https://github.com/openclaw/openclaw/issues/195397)
- **#152863** (2026-09-19, 5 comments) — External-supervisor graceful-stop handshake; needs security review. [link](https://github.com/openclaw/openclaw/issues/152863)
- **#181791** (2026-10-23, 11 comments) — Execution provenance; needs security review. [link](https://github.com/openclaw/openclaw/issues/181791)
- **#200471, #209675, #211410, #211568** — multiple product-decision-blocked items accumulating "stale" status.

**Recommendation**: prioritize triage of the `clawsweeper:needs-product-decision` queue, as several high-comment, high-impact issues risk aging out without resolution.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## Personal AI Assistant & Agent Open-Source Ecosystem — 2026-12-23

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source ecosystem is consolidating around a common set of hard problems: **session lifecycle integrity, durable state across restarts, plugin/SDK extensibility, and credential-scoped tool execution**. Activity remains extraordinarily high across the active projects (OpenClaw, Hermes Agent, QwenPaw, ZeroClaw), with all four shipping fixes at a pace that suggests a maturing but still pre-1.0 maturity band. The dominant tension in late 2026 is between **feature velocity** (rapid SDK widening, provider expansion) and **operational reliability** (upgrade downtime, session corruption, silent failures). Security hardening — especially around credential handling and redirect/secret leakage — has moved from a niche concern to a first-class roadmap driver in the most advanced projects. Below the top tier, participation is concentrated in a small number of highly active repositories, with substantial "stale" backlog accrual indicating triage bandwidth, not contribution interest, is the binding constraint.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases | Health Score* | Maturity Band |
|---|---|---|---|---|---|
| **OpenClaw** | 500 updated | 500 updated (226 merged/closed) | 2 (beta.1 + 2026.12.18) | **Strong** (high velocity, moderate stability risk) | Leading / pre-1.0 stabiliz. |
| **Hermes Agent** | 50 updated (49 open, 1 closed) | 50 updated (8 merged/closed) | 1 canary | **Good** (merge healthy, triage backpressure) | Mid / growing |
| **QwenPaw** | 34 updated | 50 (29 merged/closed) | 0 | **Good** (responsive, remote-access stability cluster) | Mid / maturing |
| **ZeroClaw** | 22 updated (13 active) | 50 (38 open) | 0 (last v0.9.1) | **Moderate** (hardening, reviewer bottleneck) | Pre-1.0 / hardening |
| **IronClaw** | 0 | 0 | 0 | **n/a** (inactive) | Dormant |

\* Health score is a qualitative composite of merge throughput, issue close ratio, release cadence, and open-stability-issue severity as reported in each digest.

**Note on scale:** OpenClaw operates at roughly an order of magnitude higher issue/PR throughput than its peers, which makes its raw counts less comparable — its 226 merged PRs alone exceed the total updated PR volume of any other project.

---

## 3. OpenClaw's Position

**Advantages vs. peers**
- **Throughput and cadence:** Two releases in 24h and 226 merged PRs signal the strongest maintainer pipeline in the set. Same-day closure of P0/P1 issues (e.g., Docker Desktop SQLite corruption #229992, closed the day it was filed) demonstrates institutionalized triage.
- **Feature breadth:** OpenClaw ID v2, Side Chat, cross-agent memory import (incl. LanceDB), and session-scoped guest tool approvals place it ahead of peers on core assistant UX and agent identity.
- **Ecosystem gravity:** Its release features (recovery kits to 1Password, remote-access address preservation) are the kind of operational primitives other projects are still requesting.

**Technical approach differences**
- OpenClaw is a **full personal-assistant platform** with an opinionated gateway, doctor subsystem, cron/automation layer, and multi-surface (WebUI/Telegram/macOS/Android/WSL) delivery. Peers split this concern: Hermes pushes hard on an **SDK/plugin isolation model**; ZeroClaw on a **security-first credential broker**; QwenPaw on a **console/desktop + mission/multi-agent workflow**.

**Community size comparison**
- OpenClaw's issue comment volumes (27, 18, 17 comments on top threads) and total activity dwarf peers. Community concern is mature and focused on **session lifecycle integrity** rather than missing features — a signature of a large, self-hosted power-user base. Triage bandwidth is the bottleneck (growing `needs-product-decision` stale queue).

---

## 4. Shared Technical Focus Areas

Requirements emerging across two or more projects, with specific needs:

| Cross-cutting Requirement | OpenClaw | Hermes | QwenPaw | ZeroClaw | Specific Need |
|---|---|---|---|---|---|
| **Session/state durability across restarts** | #190307, #192988, #181662 | #155028, #174848 | #7966, #9377 | #12607, #3672 | Admission/continuation custody; no permanent "degraded" state; recovery without full `doctor --fix` |
| **Upgrade/update reliability** | #181662, #212874, #211218 | #174894, #164692 | #9283, #9319 | (v1.0 roadmap #12712) | Low-downtime updates; no silent version mismatch; persistence of installed plugins across rebuilds |
| **Plugin/SDK extensibility & isolation** | #211588 (registry stalls) | SDK PRs #174909/#174884/#174885, #101910 | #8071 theming, #9283 deps | scoped-credential RFCs | Plugin services without core-internal imports; dependency persistence; semantic theming tokens |
| **Credential/secret scoping** | #181791 (exec provenance) | #167303 redirect fix | #9435 (plaintext keys) | #12422, #12373, #12690 | Agents acting on external systems without the model seeing secrets; write-only credential management |
| **Silent-failure elimination** | #195397 (`NO_REPLY`) | #83933 (doctor advice) | #9216 (misclassified errors) | #13493, #12607 | Errors must be surfaced and classified correctly; "success" claims must be truthful |
| **Memory correctness/auditability** | #211568 (durable goals) | #155028 (DB bloat), #101910 | #9361 (recall budget) | #3672 (change history) | Provable memory state; bounded recall injection; audit trail for self-modified files |

**Consensus signal:** all four projects are independently converging on **durable, auditable, credential-safe agent execution** as the definition of "production-ready."

---

## 5. Differentiation Analysis

**Feature focus**
- **OpenClaw:** Broadest assistant surface — identity, side chats, memory import, session approvals, cron. Generalist personal-assistant platform.
- **Hermes Agent:** SDK and plugin ecosystem depth (three `hermes_sdk` capability-expansion PRs in one day), policy hooks, observability/billing. Extensibility-first.
- **QwenPaw:** Console/desktop UX, mission/multi-agent deployment, MCP client maturity, reranker/model-center. Workflow and multi-agent orchestration.
- **ZeroClaw:** Security and credential architecture (scoped credential grants, sandbox policy, approval-channel boundaries). Security-first, audit-oriented.

**Target users**
- OpenClaw → self-hosted power users and small teams running persistent assistants across surfaces.
- Hermes → plugin/SDK authors and integration developers building on a host platform.
- QwenPaw → multi-agent operators, NAS/self-hosters, console-centric knowledge workers.
- ZeroClaw → security-literate operators and enterprises (SIEM/Wazuh integration, approval-bound actions).

**Technical architecture**
- OpenClaw: Gateway + Doctor + multi-surface clients + cron/automation; SQLite persistence.
- Hermes: Plugin host with isolated profiles, `hermes_sdk` service surface, event/policy pipeline.
- QwenPaw: Console + mission controller + MCP clients + plugin runtime (container/image-sensitive).
- ZeroClaw: Rust runtime, credential broker, sandbox policy, native multi-supplier memory backends (Postgres/MariaDB/Turso).

---

## 6. Community Momentum & Maturity

**Activity tiers**
- **Tier 1 (scale leader):** OpenClaw — 500/500 issue/PR cadence; strongest maintainer throughput but also the largest triage debt.
- **Tier 2 (steady):** Hermes Agent and QwenPaw — 50 PRs each, healthy merges, engaged first-time contributors, but one shows triage backpressure (Hermes: 50 touched / 1 closed) and the other a stability cluster (QwenPaw: three independent WSS 503 reports).
- **Tier 3 (hardening):** ZeroClaw — 22 issues / 50 PRs, dominated by S0/S1 security closures; reviewer bandwidth is the constraint (`needs-author-action`/`needs-maintainer-review`).
- **Dormant:** IronClaw — no activity in 24h.

**Who is rapidly iterating vs. stabilizing**
- **Rapid iteration:** Hermes (SDK widening) and QwenPaw (MCP/elicitation, model routing, skill sort).
- **Stabilizing:** OpenClaw (explicitly in a stabilization phase targeting update/session reliability) and ZeroClaw (hardening toward v1.0.0 per roadmap tracker #12712).

---

## 7. Trend Signals

Data-backed signals of value to AI agent developers and decision-makers:

1. **Session continuity is the new reliability frontier.** The most-commented issues across OpenClaw (#190307, #181662) and Hermes (#155028) concern admission, continuation, and message delivery across restarts. *Implication:* design for durable, interruptible runs from day one; treat "Resume" as a fallback, not a feature.

2. **Upgrade-path fragility erodes trust faster than missing features.** Silent version mismatches (OpenClaw #212874), 502s after update (Hermes #174894), and dependency loss on rebuild (QwenPaw #9283) dominate dissatisfaction. *Implication:* ship supervised, reversible updates with schema-migration checksums as a first-class subsystem.

3. **Credential scoping is the leading architectural pressure.** ZeroClaw's 30-comment RFC (#12422) and the related credential family, plus secret-leakage fixes in Hermes (#167303) and QwenPaw (#9435), show operators want agents that act on external systems **without the model ever touching secrets**. *Implication:* adopt write-only credential references and broker-mediated tool execution.

4. **Plugin ecosystems need isolation guarantees, not just capability.** Hermes widening `hermes_sdk` while QwenPaw reports dependency loss and theme constraints, and OpenClaw stalls on plugin-registry recopy (#211588), together define the requirement: isolated services, persistent dependencies, and policy hooks that never silently bypass (Hermes #174912).

5. **Silent failure is the top UX complaint.** ZeroClaw reminders set-but-never-delivered (#13493), memory wrong-saving (#12607), QwenPaw misclassified routing errors (#9216), and OpenClaw's `NO_REPLY` replacement (#195397) all point to the same lesson: *surface and classify every failure path.*

6. **Memory is shifting from feature to liability.** QwenPaw's ~14k-char recall overflow (#9361) and Hermes's 5s `state_meta` full-scan / DB bloat (#155028) show recall needs **budgets, gating, and audit trails** (ZeroClaw #3672) — not just storage.

7. **MCP is becoming table stakes.** QwenPaw's MCP client gaps and elicitation/approval work (#9439/#9441) and MCP-catalog-induced failures in OpenClaw (#208784) indicate MCP interoperability is now a baseline expectation for agent platforms.

8. **Consolidation pressure:** With only a handful of repositories carrying the ecosystem's activity and one project dormant in-window, expect **contributor and user consolidation** around the top tier — with security/enterprise positioning (ZeroClaw) and SDK depth (Hermes) as the durable differentiation levers.

---

**Bottom line for technical decision-makers:** OpenClaw is the scale reference and the fastest-moving full platform, but its beta line still carries stability risk and triage debt. Hermes Agent is the most promising extensibility layer (SDK/plugin maturity) despite issue backpressure. QwenPaw is the workflow/multi-agent specialist with a concentrated remote-access stability fix pending. ZeroClaw is the security-hardening project whose credential-scoping RFC family is likely to influence how *all* peers approach agent authorization. Across all four, the ranking of engineering priorities in 2027 is clear: **durability, credential safety, honest failure reporting, and reversible upgrades.**

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-23 · **Repo:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **high sustained activity** heading into the December 23 window: **50 issues updated in the last 24h** (49 open/active, only 1 closed) and **50 PRs updated** (42 open, 8 merged/closed), plus a fresh **canary release (v1.0.8+canary.20261222T064612Z)**. The issue-to-close ratio is heavily skewed toward accumulation — 50 issues touched but only 1 closed — suggesting incoming reports are outpacing triage capacity. PR flow is healthier: 8 PRs moved to merged/closed, including several SDK-widening changes and security fixes, indicating maintainers are landing work while the backlog grows. The dominant themes in incoming activity are **gateway/session state performance**, **mobile/plugin OAuth and push delivery**, and **`hermes doctor` diagnostic gaps**. Overall project health is **active but backpressure-prone**: healthy merge throughput in the SDK and desktop layers, but a widening open-issue tail that warrants attention.

---

## 2. Releases

**New release:** [`canary.20261222T064612Z-v1.0.8`](https://github.com/NousResearch/hermes-agent/releases) — *Hermes Agent v1.0.8+canary.20261222T064612Z* (released December 22, 2026)

- **Channel:** canary (pre-stable). Desktop downloads noted for macOS Apple Silicon (DMG) via `hermes-assets.nousresearch.com`; the release body's builds table was truncated in the provided data.
- **Changes / breaking changes / migration notes:** Not enumerated in the available excerpt. The release metadata itself carries no changelog text beyond the version stamp and download section.
- **Note:** Given the volume of in-flight fixes targeting gateway session drain, plugin host `PYTHONPATH` resolution (#174894), and desktop GPU fallback re-probing (PR #174562), users on this canary should expect follow-on patches. Treat as a **rolling canary, not a stability milestone**.

---

## 3. Project Progress

**8 PRs merged/closed today.** Notable landed or closed work:

| PR | Title | Impact |
|---|---|---|
| [#174909](https://github.com/NousResearch/hermes-agent/pull/174909) | feat(sdk): give dashboard routes their plugin's services | Plugin dashboard backends no longer need to reach into `sys.modules` / core internals — cleaner plugin isolation. |
| [#174884](https://github.com/NousResearch/hermes-agent/pull/174884) | feat(sdk): widen plugin config, secrets and backend services | Plugins can now read more host settings, delete secrets, and manage more backends — real SDK capability expansion. |
| [#174885](https://github.com/NousResearch/hermes-agent/pull/174885) | feat(sdk): cost breakdowns, provider facts and model provider helpers | Observability/billing plugins can drop core-internal imports. |
| [#167303](https://github.com/NousResearch/hermes-agent/pull/167303) | fix(agent): refuse cross-origin redirects from Anthropic SDK clients | **Security:** closes a 307/308 redirect leak path where `x-api-key` / headers could be re-sent cross-origin. |
| [#174912](https://github.com/NousResearch/hermes-agent/pull/174912) | fix(sdk): never skip a policy plugin because its event is too large/deep | Policy guards no longer silently bypassed on large/deep events — safety-relevant. |
| [#174913](https://github.com/NousResearch/hermes-agent/pull/174913) | fix(models): plugin settings change refreshes cached model list | Fixes stale 1-hour model list cache after provider-setting edits. |
| [#174916](https://github.com/NousResearch/hermes-agent/pull/174916) | fix(plugins): refuse to disable/remove a plugin running a profile elsewhere | Prevents orphaning a sandboxed profile. |

**Theme:** The SDK/plugin surface is maturing fast — three of today's merged PRs are `hermes_sdk` capability expansions, a strong signal that the plugin ecosystem is being deliberately opened up.

---

## 4. Community Hot Topics

**Most active issues (by comment count):**

1. **[#155028](https://github.com/NousResearch/hermes-agent/issues/155028)** — *13 comments* — `perf(state)`: heartbeat poller full-scans `state_meta` every 5s; gated cron fires leave empty sessions + ~35 KB policy receipts. **Underlying need:** Gateways running frequent script-gated cron jobs suffer chronic `state.db` read load and DB bloat. This is a **long-running (Nov 13 → Dec 22) systemic performance concern** with real operational cost.

2. **[#101910](https://github.com/NousResearch/hermes-agent/issues/101910)** — *9 comments, 👍1* — Universal `before_final` hook for retrieval/policy gates. **Underlying need:** Memory/policy plugins lack a deterministic interception point before responses are streamed/persisted. This is an **architecture request** that directly connects to today's merged policy-plugin fixes.

3. **[#161007](https://github.com/NousResearch/hermes-agent/issues/161007)** — *9 comments* — Intermittent buzz in Desktop Read Aloud with streamed TTS on Linux. **Need:** Audio pipeline reliability; intermittent, generation-dependent.

4. **[#171171](https://github.com/NousResearch/hermes-agent/issues/171171)** — *8 comments, 👍4* — iOS App Store 1.0 over TestFlight beta → duplicate push notifications. **Highest reaction count in the top set** — users actively confirming the bug.

**Most-commented PRs:** [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) (gateway bounded control reads off serial queue) and [#169529](https://github.com/NousResearch/hermes-agent/pull/169529) (background results no longer trigger recap turn) anchor the most substantive open PR discussions — both are gateway-efficiency fixes.

---

## 5. Bugs & Stability

Ranked by severity/recurrence:

**Critical**
- **[#174894](https://github.com/NousResearch/hermes-agent/issues/174894)** — Secondary profile plugin host cannot import deps; `PluginHost._env()` drops PM runtime site-packages → **all plugin requests return HTTP 502**. Regression introduced by an update (`v1.0.8+607→+1417`). **No fix PR linked yet.**
- **[#167303](https://github.com/NousResearch/hermes-agent/pull/167303)** — *(fix landed)* Cross-origin redirect exposing Anthropic API keys/headers. **Security.** Fixed today.

**High**
- **[#171171](https://github.com/NousResearch/hermes-agent/issues/171171)** — Duplicate iOS push after App Store-over-TestFlight install.
- **[#171596](https://github.com/NousResearch/hermes-agent/issues/171596)** — `manage_connections` hangs with no OAuth card on Mobile; session stalls until backend timeout.
- **[#164692](https://github.com/NousResearch/hermes-agent/issues/164692)** — Linux desktop self-update swap race → Chromium SIGTRAP ("GPU process isn't usable"). **Related fix PR [#174562](https://github.com/NousResearch/hermes-agent/pull/174562)** re-probes Linux GPU fallback on build change. ✅
- **[#174801](https://github.com/NousResearch/hermes-agent/issues/174801)** — Session deletion aborts with `JSONDecodeError` on corrupt terminal admission payload; inconsistent with sibling "bad row must not block deletion" handling.
- **[#126217](https://github.com/NousResearch/hermes-agent/issues/126217)** — Stream ends without `finish_reason` (DeepSeek provider) → truncated reply then ~65s silence.
- **[#174848](https://github.com/NousResearch/hermes-agent/issues/174848)** — `clarify` answers don't clear `turn_origin`; remote-write guard blocks an already-approved `gh pr merge`.

**Medium**
- **[#174924](https://github.com/NousResearch/hermes-agent/issues/174924)** — Desktop chat scrolling triggers repeated 20–35 ms forced layouts.
- **[#174911](https://github.com/NousResearch/hermes-agent/issues/174911)** — CLI input line desyncs while typing (buffer correct).
- **[#174895](https://github.com/NousResearch/hermes-agent/issues/174895)** — `skill_view` blocks 120s on missing required env var in unattended turns.
- **[#136692](https://github.com/NousResearch/hermes-agent/issues/136692)** — `hermes vault add` crashes with `EOFError` on non-interactive stdin.
- **[#173852](https://github.com/NousResearch/hermes-agent/issues/173852)** — Windows DM delivery fails with Exit 126.

**Fixed/closed today:** [#151742](https://github.com/NousResearch/hermes-agent/issues/151742) (attached clients never received prompt text live).

---

## 6. Feature Requests & Roadmap Signals

| Request | Likelihood for next version | Rationale |
|---|---|---|
| **[#152050](https://github.com/NousResearch/hermes-agent/issues/152050)** — Device-code sign-in for plugin OAuth from paired DM | **High** | Complements existing plugin OAuth clients (#139077, #141510); auth work is active this cycle. |
| **[#172200](https://github.com/NousResearch/hermes-agent/issues/172200)** — Android "read replies aloud" parity with Desktop | **Medium** | TTS already exists in the stack; parity request is low-risk. |
| **[#171460](https://github.com/NousResearch/hermes-agent/issues/171460)** — Vendor push channels for mainland China (FCM unreachable) | **Medium** | Regional reach blocker; requires adapter work. |
| **[#40760](https://github.com/NousResearch/hermes-agent/issues/40760)** — Permanently-expandable tool-call accordions in Desktop | **Medium** | Pure UX; long-standing (Jun → Dec). |
| **[#174889](https://github.com/NousResearch/hermes-agent/issues/174889)** — `doctor` check for retired-session residue | **High** | Directly tied to hot issue #155028's 5s recovery loop; `doctor` improvements already in-flight. |
| **[#101910](https://github.com/NousResearch/hermes-agent/issues/101910)** — `before_final` universal hook | **Medium** | Architectural; labeled `needs-decision`. |
| **[#165084](https://github.com/NousResearch/hermes-agent/issues/165084)** — Better "model too small" error card | **Low-Medium** | Polish; touches error taxonomy. |

---

## 7. User Feedback Summary

**Pain points:**
- **Diagnostics frustrate users.** Multiple threads ([#83933](https://github.com/NousResearch/hermes-agent/issues/83933), [#143577](https://github.com/NousResearch/hermes-agent/issues/143577), [#174889](https://github.com/NousResearch/hermes-agent/issues/174889)) describe `hermes doctor` output as "incomprehensible" — flagging problems without telling users how to fix them, and offering stale advice (e.g., suggesting `auto_prune` when it's already enabled).
- **Gateway state bloat & read load** (#155028) from cron-heavy gateways — an operator-level concern about DB growth, not just a bug.
- **Mobile regressions:** duplicate iOS pushes (#171171), missing agents on secondary servers (#171838), missing OAuth cards (#171596).
- **Update-path fragility:** #174894 (502s after update), #164692 (GPU crash during Linux self-update) — users on the upgrade treadmill are hitting breakage.

**Satisfaction signals:** #171171's 👍4 and #171596's 👍2 show users confirming each other's bugs quickly (engaged community). The App Store-over-TestFlight migration preserving server+sign-in was explicitly praised in #171171 ("which is great").

**Dissent:** None new; feedback is bug-report-driven rather than ideological.

---

## 8. Backlog Watch

Items aging without resolution that need maintainer attention:

- **[#155028](https://github.com/NousResearch/hermes-agent/issues/155028)** — *Open since Nov 13 (40 days), 13 comments.* The single most-discussed issue, still unresolved. Its resolution likely cascades into #174889 and the 5s recovery loop.
- **[#83933](https://github.com/NousResearch/hermes-agent/issues/83933)** — *Open since Aug 11 (134 days).* Trivial `doctor` fix (size advisory ignores `auto_prune: true`), high user-visible annoyance, low fix cost. **Ideal quick-win.**
- **[#101910](https://github.com/NousResearch/hermes-agent/issues/101910)** — *Open since Sep 3 (111 days), `needs-decision`.* Blocks deterministic retrieval/policy enforcement — a foundational capability for the memory-plugin ecosystem.
- **[#136692](https://github.com/NousResearch/hermes-agent/issues/136692)** — *Open since Oct 11 (73 days).* `vault add` crashes on non-interactive stdin (`EOFError`) — breaks cron-driven secret management.
- **[#147283](https://github.com/NousResearch/hermes-agent/issues/147283)** — *Open since Oct 31 (53 days).* Log rotation applies to only 1 of 4 handlers; 8 writers never rotate — silent disk-growth risk.
- **[#144701](https://github.com/NousResearch/hermes-agent/pull/144701)** — *PR open since Oct 25 (59 days).* Gateway serial-queue blocking fix; substantive, still awaiting merge.

---

### Health Snapshot
| Dimension | Signal |
|---|---|
| Merge throughput | ✅ Healthy (8 PRs closed, SDK/security landed) |
| Issue triage | ⚠️ Backpressure (50 touched, 1 closed) |
| Release cadence | ✅ Consistent canary |
| Security posture | ✅ Improving (redirect + policy-plugin fixes) |
| Backlog age | ⚠️ Several 40–134 day items open |

*Data source: github.com/NousResearch/hermes-agent activity window ending 2026-12-23.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-23

## 1. Today's Overview

QwenPaw remains a very high-velocity project: 34 issues and 50 PRs were touched in the last 24 hours, with a healthy close ratio on PRs (29 merged/closed vs. 21 open) indicating active maintainer throughput. However, no new releases shipped, and the issue mix is dominated by stability reports around v2.3.1 — particularly the remote-access/"Add to phone" relay flow (multiple independent reports of WSS 503s) and plugin-dependency persistence across container/image rebuilds. Community contribution is strong (several first-time-contributor PRs and a large multi-agent usage feedback thread), but long-lived feature issues (#1129, open since March 2026) and a 22-comment plugin theming thread suggest some architectural requests are stalling. Overall health: **active and responsive, with a concentrated stability cluster in remote access and plugin runtime.**

## 2. Releases

No new releases in the last 24 hours. (Latest referenced in the wild: 2.3.1 stable, 2.3.2b1 beta.)

## 3. Project Progress

Merged/closed PRs and issues today (29 PRs closed/merged, 5 issues closed):

- **#9438** (closed) — `fix(skills)`: warn when malformed YAML frontmatter falls back in skill details, instead of silently returning empty metadata. [PR #9438](https://github.com/agentscope-ai/QwenPaw/pull/9438)
- **#9437** (closed) — `fix(creator)`: allow clearing the image tool API key so environment fallback works; resolves part of #9435. [PR #9437](https://github.com/agentscope-ai/QwenPaw/pull/9437)
- **#9093** (closed) — `fix(console)`: unify sidebar new-task button with the existing soft-accent style. [PR #9093](https://github.com/agentscope-ai/QwenPaw/pull/9093)
- **#9319** (closed issue) — plugin dependencies lost after runtime image upgrade (workspace/plugin_runtime recreates, PawApps stuck `failed`). [Issue #9319](https://github.com/agentscope-ai/QwenPaw/issues/9319)
- **#9113** (closed issue) — `qwenpaw task --model` silently ignored (builder reload discards override). [Issue #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)
- **#9216** (closed issue) — outbound routing: `OUTBOUND_TARGET_UNKNOWN` downgraded to `INTERNAL_ERROR`, making permanent delivery failures look retryable. [Issue #9216](https://github.com/agentscope-ai/QwenPaw/issues/9216)
- **#8686** (closed issue) — plugins: documented data directory + audit of destructive file operations. [Issue #8686](https://github.com/agentscope-ai/QwenPaw/issues/8686)

Notable in-flight PRs advancing features: reranker model center (#8472, XXXL), model-fallback metadata in chat responses (#8628), MCP elicitation via approval UI (#9441), and periodic tool-result cache pruning (#9434).

## 4. Community Hot Topics

1. **#8071 — Plugin-facing theme extension point** (22 comments, open since Oct 1). Plugins currently get a single knob (`colorPrimary`); authors want a semantic-token override layer. High engagement signals a real ecosystem demand for deeper theming. [Issue #8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)
2. **#7966 — Session permanently broken after provider switch** (6 comments). `file://` media URLs in history rejected with `invalid_parameter_error` on Desktop 2.2.2b3. Long-lived (Sept), still open — a session-corruption class bug. [Issue #7966](https://github.com/agentscope-ai/QwenPaw/issues/7966)
3. **#9056 — Performance degradation on NAS** (6 comments). User reports the current version is noticeably laggier than earlier builds, suspecting memory bloat from feature growth. [Issue #9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)
4. **#9401 — Multi-agent deployment feedback: 21 platform issues + 5 doc questions** (5 comments, opened 12-21). A structured, desensitized field report from months of multi-agent use — explicitly asks maintainers to triage/split. [Issue #9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)
5. **#9283 — Container rebuild wipes `qwenpaw-creator` plugin deps** (5 comments). Plugin permanently `failed` after `/app/venv` resets to image state. [Issue #9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)

**Underlying needs:** plugin lifecycle/persistence (deps, data dirs, theming), remote-access reliability, and cost/latency control over memory recall (#9361). The #9401 thread is effectively a community roadmap input.

## 5. Bugs & Stability

Ranked by severity:

- **CRITICAL — Remote access relay WSS 503 cluster.** #9366 (2.3.1 regression: `_same_origin` rejects Platform-embedded Console → 403 "Invalid request origin"; relay WS loops 503) and #9362 / #9327 (WSS handshake 503 after valid ticket + DPoP). Three independent reports across Desktop Windows, Docker Linux; #9366 has a 👍. **No linked fix PR visible yet.** [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) · [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) · [#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327)
- **HIGH — Plugin dependency loss on rebuild.** #9283 (container) and closed #9319 (image upgrade) describe the same root cause: `plugin_runtime`/`/app/venv` is not persisted, leaving PawApps `failed` with missing deps. **No fix PR in this window.** [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)
- **HIGH — Stale session model override bricks conversations.** #9377: a saved `meta.runtime_context.model` pointing at a disabled provider/model makes the run fail until manually reselected. **Fix PR exists: #9389** (`/model inherit` recovery command). [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)
- **HIGH — Background task notifications misroute.** #9412: notification sweep can target the wrong session, create a new chat, and force approval off. **No fix PR visible.** [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)
- **MEDIUM — MCP client gaps.** #9410 (GitHub MCP client stuck `inactive`, 503) — **fix PR #9422** (wait for connecting clients, report startup failures); #9439 (no elicitation support) — **fix PR #9441**; #9440 (MRTR not implemented). [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) · [#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439)
- **MEDIUM — Mission mode correctness.** #9359 (workers share edits, new files omitted from commits) — **fix PR #9388**; #9357 (controller asks for input without pausing). [#9359](https://github.com/agentscope-ai/QwenPaw/issues/9359)
- **MEDIUM — ChatGPT subscription 0% cache hits** (#9328): stable session-id header not sent; cost impact for subscription users. [Issue #9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)
- **LOW — UI/UX polish.** #9332 (MCP tab unfinished UI), #9426 (raw MCP icon), #9375 (jumpy streaming scroll). [#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) · [#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375)
- **LOW — Windows long-path plugin leases** (#9431) — **fix PR #9432**. [#9431](https://github.com/agentscope-ai/QwenPaw/issues/9431)

Also notable: #9435 bundles a **security** report (sensitive tool config fields such as `api_key` apparently exposed/plaintext) — partial mitigation in closed #9437; needs maintainer confirmation.

## 6. Feature Requests & Roadmap Signals

- **Per-skill / per-request model routing** — #1129 (open since 2026-03-10, 2 comments, 👍1): route cheap tasks to cheap models, complex to strong ones. Long-standing, still unaddressed.
- **Plugin theme extension (semantic tokens)** — #8071, 22 comments: most-discussed feature request; likely candidate for plugin API next cycle.
- **Shell subprocess context injection** — #9341: per-turn agent/session/user/channel ContextVars into `execute_shell_command`.
- **Memory-recall gating & budget** — #9361: min query length, injected payload token budget, expose `min_score`/`expand_links`. Strong cost/security rationale; complements #9295.
- **Skill scanner hardening** — #9179: invisible-character evasion and remote-payload scripts; detection-only, plausible near-term security hardening.
- **Skill pool sorting** — #9373: **PRs #9429 and #9436 both already proposed** — likely to land soon.
- **Console streaming smooth-scroll** — #9375.

**Prediction:** near-term releases most likely include MCP connection/elicitation fixes (#9422, #9441), skill sort (#9429/#9436), model-override recovery (#9389), and tool-result pruning (#9433/#9434). Memory-recall budgeting (#9361) and plugin theming (#8071) are strong candidates for the following minor.

## 7. User Feedback Summary

- **Reliability friction at the edges:** the mobile "Add to phone" path is effectively broken for a subset of 2.3.1 users across platforms — a high-visibility onboarding/remote-use failure.
- **Deployment/ops pain:** self-hosters on Docker/NA/S report plugin deps vanishing on rebuild and degraded performance on NAS hardware (#9056), suspecting memory growth from feature accretion.
- **Power users are invested but blocked:** the #9401 multi-agent report (21 issues + 5 doc questions) shows sophisticated users hitting context/media/token-estimation limits and asking for triage; the two-character-confirmation recall overflow in #9361 (~14k chars injected per turn) is a concrete prompt-injection/cost concern.
- **Security sensitivity:** users are actively probing the skill scanner (#9179) and reporting plaintext API-key handling (#9435).
- **Satisfaction signals:** high contributor energy (many Jack4A/BeiMu-new PRs, two competing skill-sort implementations), 22-comment design discussion on plugin theming, and 👍s on relay bug reports — engaged community, demanding polish.

## 8. Backlog Watch

- **#1129** — per-skill model selection, open ~9.5 months with minimal maintainer response. High strategic value for cost control; deserves a roadmap decision. [#1129](https://github.com/agentscope-ai/QwenPaw/issues/1129)
- **#7966** — provider-switch session corruption, open since Sept 24, 6 comments, no fix PR. Data-integrity class. [#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966)
- **#8071** — plugin theme extension point, 22 comments, open since Oct 1; design consensus may be forming but no implementation PR. [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)
- **#9401** — multi-agent feedback mega-thread requesting triage/splitting; needs a maintainer to decompose into tracked sub-issues or it risks being lost. [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)
- **#8472** — reranker model center (XXXL), open since Oct 28 and still under review; large PRs like this need review bandwidth or risk bit-rot. [PR #8472](https://github.com/agentscope-ai/QwenPaw/pull/8472)
- **#8628** — model fallback metadata, open since Nov 8 (first-time contributor); small, useful, awaiting review. [PR #8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)

---
*Data snapshot: 34 issues / 50 PRs updated 2026-12-22; 0 releases. Links point to github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-23

## 1. Today's Overview

ZeroClaw shows **very high activity** heading into the end of the year: 22 issues and 50 PRs were updated in the last 24 hours, with 13 active issues and 38 open PRs. The project is clearly in a **stabilization-and-hardening phase** ahead of v1.0.0 — evidenced by the roadmap tracker (#12712), a large cluster of security/credential RFCs, and multiple S0/S1 bug closures. However, momentum is somewhat constrained by **maintainer bandwidth**: many long-running PRs sit in `needs-author-action` / `needs-maintainer-review`, and several high-risk PRs (#7821, #12449, #13597) have remained open for weeks. A new CI advisory scan failure (#13586) is a fresh operational risk item. No releases were cut today.

---

## 2. Releases

**No new releases in the last 24 hours.** Latest referenced version in the field is **v0.9.1** (mentioned in issue #13591 regarding the Linux AppImage). The project is tracking toward v1.0.0 per the roadmap tracker [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712).

---

## 3. Project Progress

### Merged / Closed PRs (12 total today)

| PR | Title | Notes |
|---|---|---|
| [#11778](https://github.com/zeroclaw-labs/zeroclaw/pull/11778) | `fix(runtime)`: raise and expose ping-pong loop-detector threshold | Raises default loop warning from 4 cycles → 8, keeps Break at +2 cycles |
| [#11642](https://github.com/zeroclaw-labs/zeroclaw/pull/11642) | `feat(providers)`: add `reasoning_key` override for OpenAI-compatible backends | Fixes vLLM `reasoning` alias mismatch |
| [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) | `fix(channels/email)`: do not answer automatic mail | Closes the email autoreply-loop risk (#11749) |

### Closed Issues (9)

Notable closures:
- [#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) — **S0 memory clear cross-agent data loss** (SQLite `memory clear` deleted by key across agents). High-impact fix.
- [#12118](https://github.com/zeroclaw-labs/zeroclaw/issues/12118) — **S0 cmd.exe allowlist bypass** (workspace `git.bat` shadowed allowlisted `git`).
- [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) — scheduled reminders with no delivery destination silently failed.
- [#10641](https://github.com/zeroclaw-labs/zeroclaw/issues/10641) — per-field cron schedule input (Web UI).
- [#11867](https://github.com/zeroclaw-labs/zeroclaw/issues/11867) — task-scoped SSH reuse / idle watchdog.
- [#11207](https://github.com/zeroclaw-labs/zeroclaw/issues/11207) — bounded Tsubasa custom-provider documentation.
- [#10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373) — cross-surface agent-rename recovery.

**Progress signal:** Today's closures are dominated by **security/S0 and reliability bugs**, which is a healthy signal for pre-v1.0 hardening.

---

## 4. Community Hot Topics

Ranked by comment volume (most active first):

1. **[#12422 — RFC: Scoped use of operator-managed outbound credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — **30 comments** · RFC / identity-access · open. The single hottest thread. Proposes letting operators authorize an agent against a service **without exposing the credential to the model/chat/skill**. This is the anchor RFC for a whole credential family (see #12373, #12517, #12690, #12447).

2. **[#12712 — [Tracker] Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — 9 comments, 1 👍. Gives release order and target dates; supersedes the version plan in FND-001 §6. **Key coordination artifact** for anyone tracking what ships next.

3. **[#12690 — RFC: Remote Files tool with scoped credential grants](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — 8 comments. Opt-in Rust tool allowing operators to register named remote roots and grant bounded file ops.

4. **[#12373 — Write-only WebUI credential management and scoped secret references](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — 8 comments. Directly gated on RFC #12422; notes bounded HTTP + agent-backed SSH foundations have merged.

5. **[#3672 — Workspace file and memory change history](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — 7 comments, `risk:high`, `priority:p2`. Long-running (opened 2026-03-16). Addresses the gap where agent self-modification of `SOUL.md`/`AGENTS.md` has no audit trail.

6. **[#12447 — Wazuh investigation tool with scoped credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)** — 6 comments. SIEM integration, reuses the same scoped-credential abstraction.

**Underlying need:** The community's dominant 2026-Q4 theme is **credential and capability scoping** — letting agents act on external systems without the model ever seeing secrets. This is the single biggest architectural pressure on the project right now, and #12422 is the gate.

---

## 5. Bugs & Stability

Ranked by severity as reported:

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| **S0 (new/unaddressed)** | [#13586 — CI advisory scan failed (9 RUSTSEC advisories: 2026-0691 … 0704)](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | Open, no comments | ❌ No PR yet |
| **S0 (in review)** | [#12922 — Approval prompts on Slack/Discord/Lark render model-written arguments as markup](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | Open | ❌ No PR |
| **S1** | [#13591 — AppImage fails on Wayland: `EGL_BAD_PARAMETER` (v0.9.1 Linux x86_64)](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) | Open, same-day report | ❌ No PR |
| **S2 / behavioral** | [#12607 — Memory recall misses saved fact, saves wrong answer, keeps both after correction](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | Open | ❌ No PR |

**Closed today (fixes landed):** #13308 (S0 memory cross-agent deletion), #12118 (S0 cmd.exe allowlist bypass), #13493 (reminders silently dropped), #11749 (email auto-reply loops), #13132 (OpenAI TTS fallback to `tts-1`, deprecation deadline **January 6, 2027**), #10373 (agent-rename recovery).

**Notable:** The **new CI advisory failure (#13586)** with nine RUSTSEC IDs is the freshest stability/security concern — it has no maintainer response yet as of this digest.

---

## 6. Feature Requests & Roadmap Signals

**Likely candidates for the next release (v0.9.x → v1.0.0):**
- **Scoped credential grants** (#12422, #12690, #12373, #12447) — several implementation PRs already exist (#12517 extended catalog, #12438 native broker). The roadmap tracker explicitly gates these.
- **[#13585 — pgvector cosine + hybrid recall for the PostgreSQL memory backend](https://github.com/zeroclaw-labs/zeroclaw/issues/13585)** — new today. Natural follow-on to the MariaDB (#12807) and Turso (#12784) backend work.
- **[#13577 — Opt-in pre-turn decision model layer for routing/orchestration](https://github.com/zeroclaw-labs/zeroclaw/issues/13577)** — new today; a config-driven lightweight router ahead of the primary model.

**Provider expansion cluster (PRs, likely to merge soon):**
- [#13592 AIGROW provider](https://github.com/zeroclaw-labs/zeroclaw/pull/13592), [#13574 Synap provider](https://github.com/zeroclaw-labs/zeroclaw/pull/13574), [#13571 TinyFish web_search](https://github.com/zeroclaw-labs/zeroclaw/pull/13571), [#13597 resumable Gemini Files API](https://github.com/zeroclaw-labs/zeroclaw/pull/13597), [#13599 Anthropic thinking-display titles](https://github.com/zeroclaw-labs/zeroclaw/pull/13599).

**Predictions:** v1.0.0 likely prioritizes (a) credential scoping, (b) memory backend parity (Postgres/MariaDB/Turso), and (c) stability of the approval/channel security boundary over net-new providers.

---

## 7. User Feedback Summary

**Pain points reported by users:**
- **Silent failures are the top frustration.** #13493 (reminders "set" but never delivered) and #12607 (memory recall missing + wrong-saving) both describe ZeroClaw *claiming* success without delivering — an erosion-of-trust pattern.
- **Memory correctness/auditability** is repeatedly raised: #3672 (no change history for `SOUL.md`/`AGENTS.md` rewrites) and #12607 (no correction reconciliation) point to users wanting *provable* memory state.
- **Platform breakage:** #13591 Wayland AppImage is a workflow-blocking regression for Linux desktop users on v0.9.1.
- **Security-sensitive operators** are engaged and constructive (30-comment RFC, detailed S0 bug writeups from `IftekharUddin`, `CjS77`, `RustLangLatam`) — a sign of a mature, security-literate user base rather than a casual one.
- **Positive tone:** Contributors explicitly thank the team (#12607: *"thanks for your work on ZeroClaw!"*) and supply timelines/diagnostics — feedback is high-quality and reproducible.

**Satisfaction signal:** Dissatisfaction is concentrated on *silent-failure* UX and desktop packaging, not core architecture. Contributors are deeply invested in shaping the credential model.

---

## 8. Backlog Watch

Long-running items needing maintainer attention:

1. **[PR #7821 — canonical sandbox_policy schema with app-layer enforcement](https://github.com/zeroclaw-labs/zeroclaw/pull/7821)** — Open since **2026-06-17** (~6 months), `risk:high`, `size:XL`, `needs-author-action`. Core security PR; longest-open high-risk item.

2. **[Issue #3672 — Workspace file & memory change history](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — Open since **2026-03-16** (~9 months), `status:accepted`, `priority:p2`, `risk:high`. Accepted but no fix in sight.

3. **[Issue #12518 — Track retirement of the Python SSH task helper](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)** — blocked; maintainer needs to set formal assignee because GitHub denies the contributor update permission. Small administrative blocker with real follow-through cost.

4. **[PR #11213 — preserve interrupted requests / refuse scoped service termination](https://github.com/zeroclaw-labs/zeroclaw/pull/11213)** — Open since **2026-09-28**, `needs-author-action`, `needs-maintainer-review`. Fixes a self-kill scenario (shell tool restarting its own daemon before result persistence).

5. **[PR #12807 — opt-in MariaDB memory backend](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)** and **[PR #12784 — native local Turso preview](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)** — both `size:XL` memory backends awaiting dependency/design review.

6. **[PR #12999 — preserve structured model output and failures](https://github.com/zeroclaw-labs/zeroclaw/pull/12999)** — `size:XL`, cross-cutting across ~18 provider tags; needs coordinated review before the #13084 cutover.

**Recommendation for maintainers:** The backlog is dominated by **high-value, high-risk XL PRs** and **RFC-gated work** awaiting the #12422 Core decision. Unblocking #12422 and clearing the `needs-author-action` label bottlenecks (especially #7821, #11213) would unlock a significant merge wave.

---

*Digest generated from GitHub activity updated 2026-12-22 → 2026-12-23. All links point to `github.com/zeroclaw-labs/zeroclaw`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*