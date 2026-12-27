# OpenClaw Ecosystem Digest 2026-12-27

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-27 00:34 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-27

## 1. Today's Overview

OpenClaw shows **very high ongoing activity** but with no new releases today, indicating a stabilization/hardening phase rather than a feature-shipping cycle. In the last 24 hours, 500 issues and 500 PRs were touched — 381 issues remain open/active and 319 PRs are still open, a heavy open-to-closed ratio that suggests the maintainer queue is under sustained pressure. The issue mix skews toward **session-state, memory, and performance regressions** (long-session context reads, gateway RSS growth, transcript worker latency), while the PR queue is dominated by **security-boundary fixes** (sandbox exclusions, symlink authorization, plugin state isolation) and cross-platform polish (Windows encoding, iOS/Android UX). Notably, several long-lived P1 bugs (#185111, #182369, #162211) are still without merged fix PRs, which is the primary health concern. Overall: a mature, security-conscious project with a growing backlog of hard, state-related bugs.

## 2. Releases

**No new releases today.** The last referenced builds in issue traffic span 2026.9.x → 2026.12.x, and many reports are re-checked against `main`. No breaking changes, migration notes, or upgrade guidance to report.

## 3. Project Progress

With 181 PRs merged/closed in the last 24h, several notable threads advanced:

- **Feishu markdown config** — [#233361](https://github.com/openclaw/openclaw/pull/233361) accepts documented `markdown.tables` and migrates legacy fields (closes #233359), fixing a `config validate` failure.
- **Codex prompt-cache preservation** — [#233583](https://github.com/openclaw/openclaw/pull/233583) keeps Codex chats' prompt cache when a helper subagent returns (closes #231214).
- **Plugin data protection** — [#219078](https://github.com/openclaw/openclaw/pull/219078) prevents old plugin copies from using replacement state after reload/update (closes #127621), and is ready for maintainer look.
- **Recovery flow** — [#233748](https://github.com/openclaw/openclaw/pull/233748) lets a recovery kit re-provision a browser that lost its keys (P1, security-tagged).
- **Android read-state correctness** — [#233163](https://github.com/openclaw/openclaw/pull/233163) marks answers read only when the chat is on-screen.
- **Mac device-limit messaging** — [#233724](https://github.com/openclaw/openclaw/pull/233724) (closed) tells users when their account has too many devices instead of a silent "Not approved."

Many PRs remain in `waiting on author` or `needs proof`, so merge velocity is gated by contributor follow-up rather than maintainer review alone.

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|------|------|----------|--------|
| 1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) — Large-session context reads scan full transcript | 46 | Highest-engagement issue; 19–25s stalls on a 231k-event session |
| 2 | [#150238](https://github.com/openclaw/openclaw/issues/150238) — Context budget/skip policy for Skill Workshop (CLOSED) | 23 | Product-decision resolved; stale-tagged |
| 3 | [#183048](https://github.com/openclaw/openclaw/issues/183048) — Outbound queue has no CLI to settle `unknown_after_send` | 23 | Slack delivery ambiguity, needs product decision |
| 4 | [#143387](https://github.com/openclaw/openclaw/issues/143387) — Android notification QoL (proposal only) | 21 | Author withdrew implementation plans |
| 5 | [#182369](https://github.com/openclaw/openclaw/issues/182369) — Gateway RSS grows ~0.1 GiB/h off-heap | 20 | P1, crash-loop risk, no fix PR |
| 6 | [#141172](https://github.com/openclaw/openclaw/issues/141172) — Died run leaks `agent.run.started` forever | 20 | Session-state FK failure, stale |
| 7 | [#112638](https://github.com/openclaw/openclaw/issues/112638) — `session.maintenance enforce` doesn't bound store | 19 | Silent unbounded growth |

**Underlying needs:** The community is converging on a single theme — **unbounded session/transcript state**. Users want predictable resource ceilings (context budgets, disk limits, memory bounds) and observability/settlement tools when things go wrong (`unknown_after_send`, leaked run records). The 46-comment count on #185111 signals this is the community's top operational pain.

## 5. Bugs & Stability

Ranked by severity:

**P1 / crash-loop or data-loss:**
- [#182369](https://github.com/openclaw/openclaw/issues/182369) — Gateway RSS grows ~0.1 GiB/h off-heap; internal `rss_threshold` monitor never fires → restart loops. **No fix PR.**
- [#162211](https://github.com/openclaw/openclaw/issues/162211) — Startup blocks event loop 40–200s; health monitor misreads stall as disconnect → restart loop. **No fix PR.**
- [#185111](https://github.com/openclaw/openclaw/issues/185111) — 19–25s context-snapshot stalls on large sessions. **No fix PR.**
- [#193979](https://github.com/openclaw/openclaw/issues/193979) — MCP Relay fails to validate ChatGPT client metadata (P0, release-blocker, auth-provider). **No fix PR.**
- [#194114](https://github.com/openclaw/openclaw/issues/194114) — Gateway-controlled GPT-Live Talk call ends seconds after first delegation (`fix-shape-clear`, queueable).

**P2 regressions / state bugs (selected):**
- [#119222](https://github.com/openclaw/openclaw/issues/119222) — Aborted runs leave in-flight tools executing detached → duplicate side effects (maintainer-tagged).
- [#112638](https://github.com/openclaw/openclaw/issues/112638) — Maintenance `enforce` mode silently exceeds limits (thread/channel entries exempt from reclaim).
- [#204970](https://github.com/openclaw/openclaw/issues/204970) — `sessions search` can't reach cold transcripts; exclusion enforced three ways.
- [#215528](https://github.com/openclaw/openclaw/issues/215528) — Transcript worker lanes retired after 90s idle add ~3.6s before next model call.
- [#208720](https://github.com/openclaw/openclaw/issues/208720) — Windows: ordinary chat spends minutes in local turn preparation.
- [#216716](https://github.com/openclaw/openclaw/issues/216716) — Main session transcript grows unbounded; `/new` never rotates session id.
- [#233391](https://github.com/openclaw/openclaw/issues/233391) — Saving one short message re-reads the whole chat window, blocking other saves (queueable-fix).

**Security-boundary PRs (defensive, not yet exploited):**
- [#233642](https://github.com/openclaw/openclaw/pull/233642) — OpenShell file-bridge bypassed mirror exclusions (`.git`, hooks).
- [#233655](https://github.com/openclaw/openclaw/pull/233655) — Codex `fs/copy` symlink could alias read-denied paths.

**Assessment:** The most severe bugs (RSS leak, startup stall, large-session reads) are all **long-lived and unfixed**, and share a root cause: state that grows without bound and a monitor/estimator layer that under-reports it. This is the project's dominant stability risk.

## 6. Feature Requests & Roadmap Signals

High-signal requests likely to shape near-term releases:

- **Reaction-triggered agent turns** — [#17840](https://github.com/openclaw/openclaw/issues/17840) (👍3, most-reacted issue shown). Interactive polling patterns.
- **Cross-provider cron fallback accounts** — [#192009](https://github.com/openclaw/openclaw/issues/192009) (CLOSED; product decision made).
- **Voice-call language setting** — [#164965](https://github.com/openclaw/openclaw/issues/164965) — non-English speech recognition.
- **macOS deep-link to open a session** — [#204020](https://github.com/openclaw/openclaw/issues/204020) — `openclaw://session`.
- **CarPlay support (bounded joint effort)** — [#218044](https://github.com/openclaw/openclaw/issues/218044).
- **Keyboard session navigation** — [#203494](https://github.com/openclaw/openclaw/issues/203494) (Cmd+1–9, Ctrl+Tab).
- **Deferred remote MCP discovery in Codex** — [#202199](https://github.com/openclaw/openclaw/issues/202199) — reduces first-turn latency.
- **Startup/reload budget config exposure** — [#225107](https://github.com/openclaw/openclaw/issues/225107) — seven hard-coded constants should be configurable.

**Prediction:** Latency/perf-related requests (MCP deferral, startup budgets, transcript-worker tuning) and channel-fidelity features (voice notes to reply models, [#232283](https://github.com/openclaw/openclaw/pull/232283); reaction triggers) are the most likely candidates for the next minor. CarPlay/Cmd+1–9 are lower priority.

## 7. User Feedback Summary

**Pain points:**
- **Scale breaks interactivity.** Large, long-lived sessions cause multi-second-to-minute stalls (#185111, #208720, #215528). Users running single-user deployments with ~50 cron jobs and browser automation hit memory ceilings (#182369).
- **Silent, unbound state growth.** Disk limits "silently exceeded" (#112638), transcripts grow "unbounded" (#216716), and search can't reach archived data (#204970) — users feel they've lost control of their own data.
- **Ambiguous failure states.** `unknown_after_send` with no settlement CLI (#183048); MCP `get_reply` stuck "running" after auth failure (#226361); deep_research swallowing real errors into generic messages (#205501). Users want actionable errors.
- **Cross-surface identity/UX inconsistencies.** Same person shows as two identities across WebUI/Telegram (#197730); duplicate bubbles (#206375); stale agent-rail previews (#226424).

**Satisfaction signals:** Contributors are actively engaging (many re-checks against `main`, detailed repros), and closed items (#150238, #192009, #152992, #209018) show maintainers do resolve product decisions. Dissatisfaction concentrates on **P1 performance/stability issues that remain unfixed for months** (some filed since 2026-06/07).

## 8. Backlog Watch

Long-unanswered items needing maintainer attention:

| Item | Age | Why it matters |
|------|-----|----------------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Since Oct 26, 46 comments | Top-engagement perf bug, no fix PR, diamond-lobster rating |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Since Oct 24 | P1 memory leak + broken monitor, crash-loop, no fix PR |
| [#162211](https://github.com/openclaw/openclaw/issues/162211) | Since Sep 30 | P1 restart loop, needs-info, no fix PR |
| [#112638](https://github.com/openclaw/openclaw/issues/112638) | Since Jul 22 | Maintenance enforce silently fails; needs product decision |
| [#101929](https://github.com/openclaw/openclaw/issues/101929) | Since Jul 8 | Estimator over-counts 2.3–2.6x; partial repair merged, still open |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Since Aug 26 | ACP child run spend unattributable ($14.14 vs $0.04) |
| [#95582](https://github.com/openclaw/openclaw/issues/95582) | Since Jun 21 | Backup leaves multi-GB orphaned temp/staging dirs |
| [#119222](https://github.com/openclaw/openclaw/issues/119222) | Since Aug 4 | Aborted-run tools execute detached (maintainer-tagged, no fix) |
| [#193979](https://github.com/openclaw/openclaw/issues/193979) | Since Nov 6 | P0 MCP Relay / ChatGPT metadata, release-blocker |
| [#233642](https://github.com/openclaw/openclaw/pull/233642) | 1 day | Security-boundary PR (sandbox exclusions) awaiting author |

**Recommendation for maintainers:** Prioritize a consolidated fix theme around **bounded session/transcript state** (unifying #185111, #112638, #216716, #141172) and **restoring the health/monitor signal path** (#182369, #162211), as these dominate the high-severity, high-engagement backlog and currently have no fix PRs in flight.

---
*Data source: github.com/openclaw/openclaw, snapshot 2026-12-27. Digest generated from 500 issues + 500 PRs updated in the prior 24h; no releases published.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot date: 2026-12-27** | Projects: OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape is bifurcating into **mature, security-conscious frameworks** (OpenClaw, ZeroClaw) and **fast-iterating, bug-heavy challengers** (Hermes Agent, QwenPaw), while a long-tail of niche runtimes (IronClaw) sits idle. Across all active projects, the dominant engineering theme in late 2026 is no longer "new capabilities" but **bounded state, cost observability, and cross-surface reliability** — session/transcript growth, memory provenance, provider token accounting, and channel delivery correctness. Maintainer bandwidth, not contributor supply, is the binding constraint: every active project shows an open-to-merged PR ratio skewed heavily toward open work. The ecosystem is converging on a shared stack of concerns (compaction, MCP lifecycle, sandboxing, multi-channel delivery), which means interoperability and differential value now hinge on execution quality rather than feature breadth.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases | Activity Tier | Health Score* | Primary Risk |
|---|---|---|---|---|---|---|
| **OpenClaw** | 500 touched (381 open) | 500 touched (319 open, 181 merged/closed) | None (stabilization) | Tier 1 — flagship | **7.5 / 10** | Unfixed P1 perf/memory bugs, no fix PRs |
| **Hermes Agent** | 50 (46 open, 4 closed) | 50 (40 open, 10 merged/closed) | 2 canaries (v1.1.1) | Tier 2 — high velocity | **6.5 / 10** | Widening intake/resolution gap; regression #175771 |
| **QwenPaw** | 12 (11 open, 0 closed) | 22 (11 open, 11 merged/closed) | None | Tier 2 — hardening 2.3.1 | **6.0 / 10** | Hard blockers (#9480 quota, #9506 login loop) with no PRs |
| **ZeroClaw** | 20 (12 open, 8 closed) | 50 (46 open, 4 merged/closed) | None (pre-v1.0) | Tier 2 — pre-v1.0 push | **7.5 / 10** | 46-PR review backlog; S1 dashboard bug #13722 |
| **IronClaw** | 1 (1 open, 0 closed) | 0 | None | Tier 4 — dormant | **3.0 / 10** | No disclosure channel; unanswered security issue since July |

\* Health Score is a composite heuristic weighing merge velocity, backlog severity, release cadence, and responsiveness to high-severity items — not a vendor metric.

**Read:** OpenClaw dwarfs peers in raw volume by ~10× on issues and ~10× on PRs versus the mid-tier, but its merge ratio is the healthiest among high-volume projects (181/500 closed). ZeroClaw is the strongest pre-release momentum story. IronClaw is effectively inactive and presents a governance risk.

---

## 3. OpenClaw's Position

**Advantages vs peers**
- **Category-defining scale.** 500 issues + 500 PRs touched in 24h is an order of magnitude beyond Hermes/QwenPaw/ZeroClaw. This volume produces a self-reinforcing ecosystem effect (contributor pipelines, forks, integration guides) that smaller peers cannot replicate quickly.
- **Mature security posture.** OpenClaw is the only project shipping *defensive security-boundary PRs as routine work* (OpenShell mirror-exclusion bypass #233642, Codex `fs/copy` symlink aliasing #233655, recovery-kit re-provisioning #233748). Peers are still closing process gaps (IronClaw has no `SECURITY.md`; ZeroClaw is opening its first sandboxing PRs).
- **Broadest cross-platform surface.** Windows encoding, iOS/Android read-state, Mac device limits, Feishu/Codex integration — OpenClaw operates across more surfaces than any peer.

**Technical approach differences**
- OpenClaw optimizes for **single-user, long-lived, multi-channel sessions** with a gateway-centric architecture (session-state registry, transcript workers, maintenance enforcement, context budgets). Its bugs are *architectural* (unbounded transcript state, monitor under-reporting), not feature gaps.
- By contrast, ZeroClaw emphasizes **provider correctness and sandboxed execution** (cron/heartbeat sandboxing, cross-profile delegate policy); QwenPaw emphasizes **compaction reasoning and local-model engines**; Hermes emphasizes **desktop/computer-use and Missions supervision**.

**Community size comparison**
- OpenClaw's comment counts (top issue #185111 = 46 comments; #150238 = 23) are comparable to the *entirety* of IronClaw's engagement and 2× Hermes's hottest thread (#171167 = 27). Its community is materially larger and more operationally sophisticated — users file cost-attribution bugs (#130257: $14.14 vs $0.04) and runtime invariants, not just UX complaints.

---

## 4. Shared Technical Focus Areas

Five requirements recur across multiple projects — these are the ecosystem's de facto shared roadmap:

**1. Bounded session / transcript / context state** *(OpenClaw, Hermes, QwenPaw, ZeroClaw)*
- OpenClaw: unbounded transcript growth (#216716), maintenance enforce silently failing (#112638), 19–25s context reads (#185111).
- Hermes: compression-chain flag propagation (#98979), "compression lock held" regression (#175771), desktop drops turns mid-session (#161059).
- QwenPaw: decision compaction never drops (#9496), base64 media blocks eviction (#9508).
- ZeroClaw: channel turns re-prefill entire conversation, breaking prefix-cache (#13549).

**2. Provider token/cost accounting & observability** *(OpenClaw, Hermes, ZeroClaw)*
- OpenClaw: ACP child-run spend unattributable (#130257); estimator over-counts 2.3–2.6× (#101929).
- ZeroClaw: cluster of six fix PRs opened in one day for provider usage miscounting (#13743–#13750).
- Hermes: compression/cost interaction in gateway hygiene (#174090).
- *Need:* per-provider, per-agent usage attribution with correct cache/reasoning token handling.

**3. MCP / tool lifecycle reliability** *(OpenClaw, Hermes, QwenPaw)*
- OpenClaw: MCP Relay metadata validation P0 (#193979); startup blocks on MCP retries (Hermes #144555 closed).
- QwenPaw: MCP GitHub 503 "saved but not active" (#9410); MRTR `input_required` support in flight (#9501).
- Hermes: gateway boot MCP retry latency (resolved).
- *Need:* deterministic activation state, deferred discovery, and interactive-MCP support.

**4. Memory integrity & provenance** *(ZeroClaw, OpenClaw, QwenPaw)*
- ZeroClaw: typed `Preference` rows bypass classification on consolidation merge (#10755, risk:high, ~3.5 months open).
- OpenClaw: context-budget/skip policy resolved for Skill Workshop (#150238).
- QwenPaw: reframing compaction from *relevance* to *droppability* (#9502).
- *Need:* typed, auditable memory that survives compaction without silent corruption.

**5. Cross-surface continuity & delivery correctness** *(all active projects)*
- Hermes: iOS GPT-Live no agent handoff (#171167, 27 comments); terminal thin client to remote gateway (#114691, 👍9); Slack replay (#118349), cron mirror mislabeling (#118863).
- ZeroClaw: Telegram duplicates (#9718), WhatsApp dropped documents (#13738), ignored DMs (#13632).
- QwenPaw: cron `last_run_*` lost on restart (#9494); Feishu parity (#9459).
- OpenClaw: `unknown_after_send` with no settlement CLI (#183048); cross-identity inconsistency (#197730).
- *Need:* idempotent delivery, durable session state across restarts, and consistent identity across web/mobile/CLI/channels.

**Security** spans all five projects: OpenClaw (symlink aliasing, sandbox exclusions), ZeroClaw (default forbidden-path gaps, cron sandboxing), QwenPaw (skill scanner disguised-text detection #9453), Hermes (Cloudflare token redaction #176977), IronClaw (no disclosure channel). Notably, **secret redaction is an unsolved cross-project problem** — Hermes leaks `cfat_/cfut_/cfk_` prefixed tokens; QwenPaw masks env values only in the CLI list command (#9498).

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Feature focus** | Multi-channel session infrastructure; security boundaries | Desktop copilot + computer-use + Missions supervision | Compaction correctness + local models (MLX/GPU) | Provider accuracy + sandboxed automation + v1.0 hardening | Reborn runtime (undefined scope) |
| **Target users** | Power operators running many cron jobs, browser automation, multi-channel | Desktop power users; self-hosted multiplex-gateway topologies | Multi-agent operators; desktop end-users; Feishu/WeChat channel users | Production self-hosters approaching v1.0 | Undisclosed |
| **Architecture** | Gateway-centric, single-user long-session, transcript workers | Gateway + Desktop + mobile surfaces; Missions registry | Console + Skills + MCP + local engines | Multi-channel daemon + dashboard + ACL/profile model | Reborn runtime |
| **Maturity stage** | Mature (post-1.0, hardening) | Maturing (v1.1.x canary) | Stabilizing (2.3.1 line) | Pre-1.0 (v1.0.0 roadmap #12712) | Stagnant |
| **Security posture** | Proactive (routine boundary PRs) | Reactive (P3 token redaction open) | Reactive (skill scanner in review) | Hardening in flight (sandboxing PRs) | Absent (no disclosure channel) |
| **Notable gap** | No bounded-state fix in flight | Intake/resolution gap | Hard blockers untriaged | Review bandwidth bottleneck | Maintainer responsiveness |

**Key architectural divergence:** OpenClaw and Hermes both operate **gateway-centric multi-surface architectures** and suffer the same class of bugs (state growth, restart-loop, cross-surface inconsistency) — suggesting this architecture pattern carries *structural* reliability costs. ZeroClaw differentiates with a **profile/ACL + sandboxing** model that appears more defensively designed but less battle-tested. QwenPaw is the only project investing seriously in **local-model parity** (MLX engine, llama.cpp GPU controls — a 7-week-old stacked PR series at risk of rebase drift).

---

## 6. Community Momentum & Maturity

**Tier 1 — Flagship, stabilizing**
- **OpenClaw:** Highest absolute activity; merge ratio 181/500 closed = healthy relative to volume. But zero releases in 24h and multiple P1 bugs unfixed for **2–6 months** (#185111 since Oct, #162211 since Sep, #112638 since Jul). Narrative: *mature core, deepening backlog debt.*
- **Health: 7.5/10.**

**Tier 2 — Rapid iterators with rising debt**
- **ZeroClaw:** Strongest pre-release trajectory — 8 issues closed in 24h including long-standing items (#4668 MariaDB, ~9 months). But 46 open PRs vs 4 merged signals a **review bottleneck**; high-risk security PRs (#13327, #13627) await review. *Rapid iteration, bandwidth-constrained.*
- **Hermes Agent:** Two canaries in one day (06:44Z, 20:59Z) shows fast response cycles, but 46/50 issues and 40/50 PRs remain open — a **widening intake/resolution gap**. Fresh regression #175771 (introduced 2026-12-23) is a quality signal to watch.
- **QwenPaw:** Healthy merge throughput (11/22 PRs closed) but **zero issues closed** — pure backlog accumulation. Two total blockers (#9480 quota, #9506 login loop) have no fix PRs.
- **Health: 6.0–7.5/10.**

**Tier 4 — Dormant**
- **IronClaw:** Single issue in 24h, zero PRs, zero merges, and an **unanswered security disclosure request** (#8184) referencing a question open since July (#6000). Effectively inactive with a governance gap. **Health: 3.0/10.**

**Momentum summary:** ZeroClaw is the fastest-iterating project relative to its maturity stage; Hermes has the highest feature velocity but the worst debt trajectory; OpenClaw is the most stable but carries the largest absolute backlog; QwenPaw is treading water on issue resolution; IronClaw is stalled.

---

## 7. Trend Signals

Six industry trends extracted from cross-project community feedback:

**1. "Bounded state" is the defining requirement of 2026.** The top-engagement issue in OpenClaw (#185111, 46 comments) and the top open-risk issues in ZeroClaw (#10755) and Hermes (#161059) all concern state that grows or diverges without bounds. **Developers should design for explicit resource ceilings (context, disk, memory) and observable enforcement, not best-effort cleanup.** OpenClaw's `session.maintenance enforce` failing silently is a cautionary case study.

**2. Cost observability is now table stakes.** ZeroClaw opened six provider-usage fix PRs in a single day; OpenClaw has a live cost-attribution bug (#130257). Users running production agents demand **per-provider, per-agent, cache-aware token accounting** — misreporting erodes trust faster than missing features.

**3. Memory provenance is the next reliability frontier.** ZeroClaw's risk:high provenance bug (#10755) shows that *untyped memory is dangerous memory*. The ecosystem is shifting from "can the agent remember?" to "can we audit and trust what it remembers?" **Typed, classified, auditable memory is a defensible differentiator.**

**4. Cross-surface continuity is the loudest unmet need.** Hermes's #114691 (terminal thin client, 👍9) and #171167 (iOS no agent handoff, 27 comments), plus ZeroClaw's channel-delivery bugs, point to the same demand: **users want one coherent agent identity and session across web, mobile, CLI, and messaging channels.** Projects that solve cross-surface handoff cleanly will win power-user loyalty.

**5. Secret redaction is an unsolved, systemic gap.** Four of five projects have open or recently-closed secret-handling issues (Hermes `cf*_` tokens, QwenPaw env masking, OpenClaw sandbox paths, ZeroClaw forbidden paths). **Redaction must be enforced at the model-context boundary, not per-surface** — the current surface-by-surface approach is unreliable by construction.

**6. Maintainer bandwidth is the ecosystem's real constraint — not contributors.** Every active project shows open PRs far exceeding merged PRs; OpenClaw and QwenPaw both have trivial PRs waiting months (#6429, #5843, #8926). **For developers evaluating these projects, merge latency on security and small fixes is a better health signal than raw activity volume.** Automation of triage (e.g., splitting mega-issues like QwenPaw's #9401 into 21 labeled sub-issues) is an underused lever.

---

*Data basis: four community digests (OpenClaw, Hermes Agent, QwenPaw, ZeroClaw, IronClaw) dated 2026-12-26/27, each derived from the 50–500 most recently updated issues and PRs per repository. Health scores are cross-project heuristics, not vendor-published metrics. Counts are point-in-time snapshots and should not be read as cumulative project history.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-27** | Source: `github.com/NousResearch/hermes-agent`

---

## 1. Today's Overview

Hermes Agent remains in a **high-velocity but bug-heavy** state, with 50 issues and 50 PRs updated in the last 24 hours. Activity is heavily weighted toward open work (46/50 issues active, 40/50 PRs open), and only 4 issues and 10 PRs were closed/merged — indicating a **widening gap between intake and resolution**. Two canary releases shipped (v1.1.1 canaries), suggesting active stabilization work on the v1.1.x line rather than a large feature push. The issue tracker is dominated by P1/P2 bugs across sessions, compression, gateway, and desktop surfaces, with several long-lived issues (#131743, #50798, #118349) still open after months. Overall health: **active development, but stability and backlog hygiene are the primary concerns.**

---

## 2. Releases

Two canary builds were published for the same patch version line:

- **`canary.20261226T205946Z-v1.1.1`** — [release link](https://github.com/NousResearch/hermes-agent/releases)
- **`canary.20261226T064437Z-v1.1.1`** — [release link](https://github.com/NousResearch/hermes-agent/releases)

Both are tagged `v1.1.1+canary.<timestamp>`, dated **December 26, 2026**, and ship Hermes Desktop binaries (macOS Apple Silicon DMG shown; other OS rows truncated in the provided data).

**Notes:**
- These are **canary** builds, not stable — expect rough edges and use only for pre-release validation.
- No changelog body, breaking changes, or migration notes were included in the release metadata beyond the build table.
- The dual same-day canaries (06:44Z and 20:59Z) suggest rapid iteration, likely responding to fixes merged during the day.

---

## 3. Project Progress

10 PRs were merged/closed in the last 24h. Notable closed items and advancing work:

| Item | Status | What it means |
|---|---|---|
| [#173438](https://github.com/NousResearch/hermes-agent/pull/173438) — Minimal read-only Missions view | **CLOSED** | First cut of a Missions registry + `/api/missions` + desktop page landed. |
| [#172911](https://github.com/NousResearch/hermes-agent/pull/172911) — docs(computer-use) Linux/Wayland corrections | **CLOSED** | Fixes docs that were out of sync with the pinned cua-driver (0.76.3). |
| [#173456](https://github.com/NousResearch/hermes-agent/pull/173456) — adaptive follow-up capture mode | **CLOSED** | Elements-only re-reads after text actions in computer-use. |
| [#144555](https://github.com/NousResearch/hermes-agent/issues/144555) — gateway boot blocks ~7s on MCP retries | **CLOSED** | Startup latency regression resolved. |
| [#98979](https://github.com/NousResearch/hermes-agent/issues/98979) — `publish_compression_child()` drops hidden/pinned/archived | **CLOSED** | Compression-chain flag propagation contract restored. |
| [#166507](https://github.com/NousResearch/hermes-agent/issues/166507) — gateway re-parses config.yaml per profile | **CLOSED** | Multiplexed-gateway stall fixed. |

**Direction:** Momentum is on **computer-use / Missions infrastructure** and **gateway/session performance fixes**, not on new headline features. Two follow-up Missions PRs ([#172902](https://github.com/NousResearch/hermes-agent/pull/172902)) and a dense pagination PR ([#172625](https://github.com/NousResearch/hermes-agent/pull/172625)) remain open, implying the Missions and computer-use workstreams are mid-flight.

---

## 4. Community Hot Topics

Ranked by comment count (engagement proxy):

1. **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167) — iOS GPT-Live audio works but no agent handoff** (27 comments, 👍14, P1)
   *Need:* Cross-surface handoff between the iOS live-voice layer and the Hermes agent backend is broken for self-hosted setups. High reaction count signals broad impact on mobile voice users.

2. **[#131743](https://github.com/NousResearch/hermes-agent/issues/131743) — Codex long-task first-progress stalls** (17 comments, P2)
   *Need:* 300s first-substantive-progress stalls in long tool-heavy Codex sessions. Open since **October** — a persistent streaming/reliability concern.

3. **[#170370](https://github.com/NousResearch/hermes-agent/issues/170370) — Live desktop copilot (voice + real-time screen), Skydive-style** (11 comments, 👍5, P2)
   *Need:* Users want a real-time voice+vision desktop copilot. Aligns with the active computer-use PR cluster — likely a roadmap signal.

4. **[#161059](https://github.com/NousResearch/hermes-agent/issues/161059) — Desktop chat pane drops turns mid-session** (10 comments, P2)
   *Need:* UI drops pre-compaction *and* recent turns while `state.db` stays intact — a trust-damaging rendering bug.

5. **[#118349](https://github.com/NousResearch/hermes-agent/issues/118349) — Slack thread-parent replay after restart** (10 comments, P3)
   *Need:* Duplicate-turn delivery on Slack after gateway restart.

6. **[#114691](https://github.com/NousResearch/hermes-agent/issues/114691) — Terminal thin client to remote gateway** (6 comments, **👍9**, P3)
   *Need:* Highest reaction-to-comment ratio in the list. Desktop already supports remote gateways; users want parity from the terminal/TUI.

**Underlying theme:** The community's loudest asks are **cross-surface continuity** (mobile ↔ desktop ↔ terminal ↔ gateway) and **long-session reliability** (streaming, compression, replay).

---

## 5. Bugs & Stability

Ranked by severity, with fix-PR presence noted:

**P1**
- **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167) — iOS GPT-Live no agent handoff** (27 comments). No linked fix PR in provided data.

**P2 (highest-impact subset)**
- **[#131743](https://github.com/NousResearch/hermes-agent/issues/131743) — Codex first-progress stalls** (open since Oct). No fix PR shown.
- **[#161059](https://github.com/NousResearch/hermes-agent/issues/161059) — Desktop drops turns mid-session**. No fix PR shown.
- **[#175771](https://github.com/NousResearch/hermes-agent/issues/175771) — Precompaction deferral ends a fitting turn as "compression lock held"** (regression introduced by #175249 on 2026-12-23). **Regression — high priority.**
- **[#169095](https://github.com/NousResearch/hermes-agent/issues/169095) — Desktop clarify card silently drops answer**. UX/trust bug.
- **[#150103](https://github.com/NousResearch/hermes-agent/issues/150103) — Desktop freezes during inline `session.create` (3m47s under load)**.
- **[#176944](https://github.com/NousResearch/hermes-agent/issues/176944) — Mobile Session Details "not_found" for non-default profiles**.
- **[#173652](https://github.com/NousResearch/hermes-agent/issues/173652) — RoomLink permanent 403 after first auto-compression**.
- **[#118863](https://github.com/NousResearch/hermes-agent/issues/118863) — Cron delivery mirror stored as user turn**. Session-state corruption risk.
- **[#173852](https://github.com/NousResearch/hermes-agent/issues/173852) — Windows bot-DM delivery fails with Exit 126**.
- **[#161692](https://github.com/NousResearch/hermes-agent/issues/161692) — Windows cold-boot launch fails at ~75s deadline** (AV interference).
- **[#175640](https://github.com/NousResearch/hermes-agent/issues/175640) — Codex "sign-in expired" persists after re-login** (stale `last_auth_error`).
- **[#172750](https://github.com/NousResearch/hermes-agent/issues/172750) — v1.0.7 Docker image records py<3.14-gated `neutts`**, breaking stage2 deps.

**P3 / Security**
- **[#176977](https://github.com/NousResearch/hermes-agent/issues/176977) — Cloudflare prefixed tokens (`cfat_`, `cfut_`, `cfk_`, `cfast_`) not redacted** — secret leakage into model context and session store. Security-relevant despite P3.
- **[#172966](https://github.com/NousResearch/hermes-agent/issues/172966) — Gemini 3.8 Flash TTS appends noise burst** (cause/upstream).
- **[#97347](https://github.com/NousResearch/hermes-agent/issues/97347) — Deleted profile dir recreated by TUI gateway**.

**Open fix PRs in flight (candidates to resolve above):**
- [#176975](https://github.com/NousResearch/hermes-agent/pull/176975) — Windows desktop responsiveness during message send.
- [#176739](https://github.com/NousResearch/hermes-agent/pull/176739) — detached same-model forks borrow parent prepared summaries (compression).
- [#174090](https://github.com/NousResearch/hermes-agent/pull/174090) — gateway hygiene false-triggering compression on Codex natively-compacted sessions.
- [#149145](https://github.com/NousResearch/hermes-agent/pull/149145) — tool-loop guard window reset on context boundary.
- [#160961](https://github.com/NousResearch/hermes-agent/pull/160961) / [#160955](https://github.com/NousResearch/hermes-agent/pull/160955) — plugin uninstall leaves tools/providers registered.

**Stability read:** **Compression/session-state** and **Windows/desktop reliability** are the two biggest bug clusters. Several fixes are staged but not yet merged.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Signal |
|---|---|---|
| Live desktop copilot (voice + real-time screen) | [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) 👍5 | Strong overlap with active computer-use PR cluster (#172625, #173456). |
| Terminal thin client → remote gateway | [#114691](https://github.com/NousResearch/hermes-agent/issues/114691) 👍9 | Highest reaction count; desktop parity gap. Likely candidate for TUI next cycle. |
| Lossless PNG passthrough for vision | [#176482](https://github.com/NousResearch/hermes-agent/issues/176482) | Opt-in bypass of 1568px downscale / force_jpeg. |
| Per-model reasoning-effort discovery from custom endpoints | [#174122](https://github.com/NousResearch/hermes-agent/pull/174122) (PR open) | Local-model UX improvement. |
| Persistent Missions (executor/evaluator supervisor) | [#172902](https://github.com/NousResearch/hermes-agent/pull/172902) (open) | Read-only view already merged (#173438) — likely to land next. |

**Prediction for next version:** Missions persistence (#172902) and computer-use capture pagination (#172625) are the most likely to merge given their prerequisite PRs already closed. Remote-gateway TUI (#114691) needs a maintainer decision but has the strongest user pull.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Data/UI divergence:** Desktop shows turns disappearing while `state.db` is intact (#161059) — erodes trust in the chat surface.
- **Silent failures:** Clarify cards that drop answers (#169095) and stalled Codex progress (#131743) leave users unsure whether the agent is working.
- **Cross-platform friction:** Multiple Windows-specific bugs (#173852, #161692, #147427, #176975) suggest Windows is a second-class surface.
- **Auth/credential noise:** Stale "sign-in expired" banners (#175640) and unredacted Cloudflare tokens (#176977).
- **Perceived hangs:** Long `hermes update` and gateway boot look frozen (#176965, #144555).

**Positive signals / use cases:**
- Self-hosted and **multiplex-gateway** users are pushing sophisticated topologies (multiple profiles, RoomLink rooms, remote gateways), indicating Hermes is being used as central infrastructure — and that hardening around profiles/sessions is the top ask.
- Enthusiastic feature demand (voice copilot, terminal thin client) indicates a **growing, engaged power-user base**.

**Satisfaction read:** Core capability is trusted; **surface reliability and consistency across desktop/mobile/CLI** are the friction.

---

## 8. Backlog Watch

Long-unanswered or repeated-regression items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) — Docker bind-mount uses in-container `HERMES_HOME` | **~6 months** (Jun 22) | Breaks documented docker-compose self-host; sandbox skills/caches empty. |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) — Deleted profile dir recreated | **~4 months** (Aug 28) | Profile lifecycle bug; no fix PR. |
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) — Codex long-task stalls | **~3 months** (Oct 2) | High-comment reliability issue with no fix PR. |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) / [#118863](https://github.com/NousResearch/hermes-agent/issues/118863) — Slack replay & cron mirror mislabeling | **~3 months** (Sep 21–22) | Message-delivery risk label; recurring theme. |
| [#53988](https://github.com/NousResearch/hermes-agent/issues/53988) — Signal attachments fail across containers | **~6 months** (Jun 28) | Standard Docker deployment affected. |
| [#122917](https://github.com/NousResearch/hermes-agent/pull/122917) — superseded by [#176965](https://github.com/NousResearch/hermes-agent/pull/176965) | Stale since Sep 25 | PM progress heartbeats; single-contributor bottleneck. |

**Recommendation:** A triage pass on the "risk-message-delivery" and "risk-session-state" sweeper labels — these recur across months (Slack, Signal, cron, RoomLink) and represent systemic delivery-layer debt rather than isolated bugs.

---

*Generated from GitHub data snapshot for 2026-12-27. Metrics are point-in-time and reflect the 50 most recently updated issues and PRs.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-27

## 1. Today's Overview
IronClaw shows minimal activity over the past 24 hours, with only a single issue updated and no pull request or release activity. The sole update is a security-related issue (#8184) reporting the absence of a private vulnerability disclosure channel, which remains open and unanswered. With zero merged PRs, zero new releases, and no community engagement (comments/reactions) on the day's only item, the project is effectively in a low-activity state. The persistence of an unanswered reporting-process question since July (#6000) suggests a maintainer responsiveness gap in security/community operations rather than active development. Overall project health is stable but stagnant today, with a governance/process concern surfacing rather than a code-level one.

## 2. Releases
No new releases in the last 24 hours. Nothing to report on changes, breaking changes, or migration notes.

## 3. Project Progress
No pull requests were merged, closed, or updated in the last 24 hours. No features advanced and no fixes landed today. Development throughput for the day is zero.

## 4. Community Hot Topics
Only one item saw activity, and it drew no comments or reactions:

- **[Issue #8184 — Private channel needed to report a security issue (1.4.1)](https://github.com/nearai/ironclaw/issues/8184)** — OPEN, 0 comments, 0 👍, created and updated 2026-12-26.

**Underlying need:** The reporter (`90ICEDA`) has a security report for the *Reborn runtime*, reproduced on release 1.4.1, but has no private channel to submit it. They note the repo has no `SECURITY.md`, private vulnerability reporting is disabled, and the earlier question issue [#6000](https://github.com/nearai/ironclaw/issues/6000) has been open since July. The core need is a **secure, private disclosure path** for vulnerabilities — a standard expectation for any project handling runtime/agent execution. The lack of any engagement (no comments, no maintainer response) indicates the topic is not yet being triaged.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today in the conventional sense. However, one **security-process gap** is worth flagging:

- **Severity: Medium–High (process/security exposure)** — [Issue #8184](https://github.com/nearai/ironclaw/issues/8184): An undisclosed security vulnerability in the Reborn runtime (v1.4.1) cannot be reported privately because private vulnerability reporting is disabled and no `SECURITY.md` exists. No fix PR exists, and no maintainer has responded. The underlying vulnerability itself is unknown/unpatched as of this digest.

No fix PRs are open for this item.

## 6. Feature Requests & Roadmap Signals
The only signal today is a **process/feature request**: enable GitHub private vulnerability reporting and/or add a `SECURITY.md` with disclosure instructions. This is a low-effort, high-value configuration change rather than a code feature.

**Prediction:** If maintainers act, the most likely near-term change is enabling private vulnerability reporting and adding a `SECURITY.md`. It is unlikely to appear in a versioned release; it would be a repository configuration change. A formal security policy could plausibly be referenced in the next patch release notes if one ships.

## 7. User Feedback Summary
- **Pain point:** A user with a legitimate security finding has **no way to report it privately**, forcing them to open a public issue (which itself risks partial disclosure) just to ask how to report.
- **Dissatisfaction signal:** The reporter explicitly points out that a related question (#6000) has gone unanswered since July, implying frustration with maintainer responsiveness on security/community process.
- **Use case:** Security research/testing against the Reborn runtime on release 1.4.1.
- **Satisfaction:** No positive feedback recorded today; the single data point is negative on process, not on product functionality.

## 8. Backlog Watch
Two items merit maintainer attention:

- **[Issue #8184 — Private channel needed to report a security issue (1.4.1)](https://github.com/nearai/ironclaw/issues/8184)** — New (2026-12-26), 0 comments. Needs a maintainer to enable private vulnerability reporting or provide a disclosure contact. **Priority: High** given it concerns an unreported security vulnerability.
- **[Issue #6000](https://github.com/nearai/ironclaw/issues/6000)** — Referenced as open since **July** and still unresolved. This is a long-unanswered process question about how to report issues; it is the root cause of today's #8184. **Priority: High** — resolving it would prevent recurring friction.

**Note:** No PRs are pending review, so backlog risk is concentrated entirely in these two issues.

---
*Data source: [github.com/nearai/ironclaw](https://github.com/nearai/ironclaw). Digest generated from activity covering 2026-12-26 to 2026-12-27.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-26

## 1. Today's Overview

QwenPaw shows **high maintenance velocity** with 22 PRs and 12 Issues touched in the last 24 hours, but a **notable absence of merges into `main`** relative to open work (11 open vs. 11 closed/merged). Activity is dominated by **compaction/context-management fixes**, **MCP client reliability**, and **console UX polish** — a strong signal the team is hardening the 2.3.1 release line. The community is converging around two high-traffic threads: a large multi-agent feedback dossier (#9401) and a decision-model compaction bug (#9496). No new releases today, and zero issues were closed, suggesting a **backlog accumulation risk** even as PR throughput stays healthy.

---

## 2. Releases

**None.** No new versions published on 2026-12-26. The last shipped line referenced in issue reports is QwenPaw `2.3.1` / `2.3.1.post1`.

---

## 3. Project Progress

Eleven PRs were closed or merged today. Highlights of what advanced:

- **[#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499)** — `fix(scroll)`: retry transient provider failures (rate limit, 5xx, connection reset) during continuation summary generation instead of abandoning the turn.
- **[#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502)** — `fix(context)`: reframes binary compaction questions from *relevance* to *droppability*, directly targeting the decision-compaction bug in #9496.
- **[#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498)** — `fix(cli)`: masks persisted env values in `qwenpaw env list`, closing an API-key-leak-into-scrollback issue.
- **[#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497)** — `fix(plugins)`: self-heals wiped plugin dependencies once at startup after container rebuilds/upgrades.
- **[#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504)** — `feat(feishu)`: exposes `channel.text_merge.v1` for non-streaming replies, addressing #9459.
- **[#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503)** — `feat(scroll)`: surfaces compaction trigger comparison and outcome in logs/state.
- **[#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)** — `feat(local-models)`: llama.cpp GPU controls + runtime auto-update (base of a 3-PR stacked feature).
- **[#6429](https://github.com/agentscope-ai/QwenPaw/pull/6429)** — Removed redundant `/new` from the Console slash-command panel.
- **[#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843)** — `fix(tool_guard)`: detects `find -delete` as a dangerous shell command.

**In-flight (open) work worth tracking:**
- **[#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453)** — `feat(security)`: flags disguised text and remote payloads in skills (the small form of #9179's scanner hardening).
- **[#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)** — `feat(console)`: opt-in unified chat with run recovery and per-chat tool isolation (XXXL).
- **[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** — `feat(console)`: full-duplex voice chat with agent handoffs (XXXL).
- **[#9501](https://github.com/agentscope-ai/QwenPaw/pull/9501)** — `feat(mcp)`: MRTR `input_required` support in the modern HTTP client (unblocks interactive MCP servers, #9440).

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|---|---|---|---|
| 1 | [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) — Multi-agent deployment feedback (21 platform issues + 5 doc questions) | 12 | **Highest-value community artifact.** A months-long multi-agent operator asking maintainers to triage/split. Items A.1 and #9295 drive the compaction work now shipping. |
| 2 | [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) — Decision compaction never drops; ReMe phrasing makes superseded evidence answer "keep" | 11 | **Root-cause quality report** with reproduction tables. Directly addressed by [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502). |
| 3 | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) — MCP/GitHub 503 "client saved but not active yet" | 8 | Recurring MCP activation failure across many methods — likely a lifecycle/state bug. |
| 4 | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) — Skill pool needs sorting buttons for large lists | 4 | Scalability UX gap for power users. |
| 5 | [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) — Desktop misses frontend plugins loaded after initial startup scan | 4 | Desktop-only regression. |
| 6 | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) — `CronJobState` not backfilled on startup | 4 | Data-permanence bug for scheduled jobs. |

**Underlying needs:** The community is a mix of **serious operators** (multi-agent, cron, channel integrations) and **desktop end-users**, and the top threads all center on **observability, persistence, and reliability at scale** — not missing features.

---

## 5. Bugs & Stability

Ranked by impact:

| Severity | Issue | Status |
|---|---|---|
| 🔴 **High** | [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) — `MODEL_QUOTA_EXCEEDED` on **every** request; user cannot use QwenPaw at all | No fix PR |
| 🔴 **High** | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) — Web App `/m` infinite log-in loop | No fix PR |
| 🔴 **High** | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) — MCP GitHub 503 "saved but not active" | No fix PR |
| 🟠 **Medium** | [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) — Decision compaction never fires | Fix PR: **[#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502)** |
| 🟠 **Medium** | [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) — Inline base64 user media blocks scroll-context eviction, stalls sessions | Fix PR: **[#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509)** |
| 🟠 **Medium** | [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) — Desktop misses late-loading frontend plugins | No fix PR |
| 🟠 **Medium** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) — Cron `last_run_*` lost on restart | Fix PR: **[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)** (as PR-labeled issue) |
| 🟡 **Low** | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) — Console scroll-up jumps to old history-window boundary (2.3.1.post1 regression) | No fix PR |

**Read:** Two of the highest-severity issues (quota, login loop) have **no linked fix PRs yet** and deserve triage attention. The compaction/media family is actively being addressed.

---

## 6. Feature Requests & Roadmap Signals

| Request | Likelihood in next version |
|---|---|
| **[#9459](https://github.com/agentscope-ai/QwenPaw/issues/9459)** — Feishu/Lark `channel.text_merge.v1` | ✅ **Already in PR [9504](https://github.com/agentscope-ai/QwenPaw/pull/9504)** (closed today) |
| **[#9421](https://github.com/agentscope-ai/QwenPaw/issues/9421)** — `/history compact` explainability | ✅ **PR open** |
| **[#8646](https://github.com/agentscope-ai/QwenPaw/issues/8646)** — Managed MLX engine + GPU controls for QwenPaw Local | ✅ **Stacked PRs [8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)/[8648](https://github.com/agentscope-ai/QwenPaw/pull/8648), base [8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) closed** — likely lands as a coordinated feature |
| **[#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — Skill pool list sorting | 🟡 Plausible — low-effort UI, high power-user payoff |
| **[#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453)** — Skill scanner disguised-text/remote-payload detection | ✅ In review (size/M) |

**Prediction:** The **next patch release** will lean heavily on: decision-compaction correctness (#9502), base64 media eviction (#9509), Feishu text merge (#9504), env masking (#9498), and plugin self-heal (#9497). MLX/GPU controls will likely arrive as a **minor feature release** once the 3-PR stack is fully merged.

---

## 7. User Feedback Summary

- **Satisfaction signal:** [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) is a *constructive engagement* — an operator running multi-agent deployments for months, offering desensitized reproductions and asking for correct usage guidance rather than filing complaints. This is the strongest indicator of a mature user base willing to invest in the project.
- **Frustration signals:**
  - **Hard blockers:** [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) ("cants use qwen paw because of it"), [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) (endless login loop), [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) (MCP unusable, plus a pointed note about the community forum experience).
  - **Diagnosability gaps:** Users repeatedly hit "silently doing the wrong thing" (compaction never firing, plugins vanished, cron state gone) — the recurring theme is *the system doesn't tell them what's happening*. Several of today's merged PRs (#9503, #9500, #9421) directly answer this.
  - **Scalability pain:** Skill list sorting (#9373) and long-session scroll behavior (#9505, #9508) reflect users pushing the product well past typical usage.
- **Channel-specific feedback:** Feishu users actively requesting parity with WeChat integration quality (#9459).

---

## 8. Backlog Watch

Long-lived or slow-moving items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| **[#8646](https://github.com/agentscope-ai/QwenPaw/issues/8646)** / **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** / **[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)** — MLX engine + GPU controls | Since **2026-11-09** (~7 weeks) | Large coordinated stack; base #8649 closed but downstreams still open. Risk of rebase drift. |
| **[#8926](https://github.com/agentscope-ai/QwenPaw/pull/8926)** — `test(contract)`: xdist collection stability (size/XS) | Since **2026-11-26** | Trivial-size fix, month-old; blocks reliable parallel test collection. |
| **[#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843)** — `find -delete` guard | Since **2026-07** (~5 months) | Security-adjacent tool-guard gap; closed today (good) but illustrates historic lag on low-visibility safety fixes. |
| **[#6429](https://github.com/agentscope-ai/QwenPaw/pull/6429)** — Remove `/new` suggestion | Since **2026-07** (~5 months) | Cosmetic, closed today; represents a class of "one-line PRs waiting months for review." |
| **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — MCP GitHub 503 | 5 days, 8 comments, no fix PR | Recurring, blocks a core integration path; needs a root-cause owner. |
| **[#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480)** — `MODEL_QUOTA_EXCEEDED` | 1 day, total blocker | Needs immediate triage; could be a broader account/quota regression. |

**Health note:** Merge latency on small PRs (#6429, #5843, #8926) suggests a **review-bandwidth bottleneck** despite healthy comment activity. Consider triaging #9401's 21 sub-items into labeled sub-issues to make progress legible to the community that filed them.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-27

## 1. Today's Overview

ZeroClaw shows **high-velocity, healthy activity** with 20 issues updated (12 open, 8 closed) and 50 PRs updated (46 open, 4 merged/closed) in the last 24 hours, though no new releases were cut. The project is in an active pre-v1.0 push, anchored by the v1.0.0 roadmap tracker (#12712), with a heavy concentration of work in provider correctness (usage/token accounting), channel reliability (Telegram, DingTalk, WhatsApp), and security sandboxing. Activity is broadly distributed across 46 open PRs, indicating a wide contributor base but also a growing review backlog. Notably, several long-running issues were closed today (memory, cost enforcement, path security), suggesting maintainers are clearing debt ahead of v1.0. The absence of releases is expected given the roadmap tracker is still open.

---

## 2. Releases

**None.** No new releases in the last 24 hours. The project remains on the pre-v1.0 track per the roadmap tracker (#12712).

---

## 3. Project Progress

4 PRs were merged/closed and 8 issues closed in the last 24 hours:

- **[CLOSED] #12134** — Default `forbidden_paths` did not cover `/mnt` (WSL) or Windows drive roots/UNC paths. *Security hardening resolved.* [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12134)
- **[CLOSED] #12477** — `cost.enforcement.mode` was ignored, so budget overruns always stopped turns even in "warn" mode (S1 workflow-blocking). *Cost governance fixed.* [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12477)
- **[CLOSED] #12022** — Opt-in external rerank stage for memory recall. *Memory feature landed.* [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12022)
- **[CLOSED] #11020** — ACP TodoWrite plan persistence failures now have an observable contract. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11020)
- **[CLOSED] #4668** — MariaDB memory backend request (parking-lot since March). *Long-standing request resolved.* [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/4668)
- **[CLOSED] #13673** — `tool_search` stopword scoring bug (S3). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13673)
- **[CLOSED] #13612** — `memory_recall` ignored per-query `search_mode` on SQLite. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13612)
- **[CLOSED] #13663** — Dashboard kept blank sessions since #10412. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13663)

**In-flight features advancing (open PRs):**
- **Session execution scopes & approval replies** — PR #13083 (XL, cross-cutting). [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)
- **Goal supervision / execution epochs** — PR #11882 (Goal V1 proposal 5/12). [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)
- **Cron/heartbeat sandboxing** — PR #13327 (breaking, risk:high) confines scheduled jobs like the shell tool. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13327)
- **Cross-profile delegate policy** — PR #13627 enforces target policy on delegated workspace tools. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13627)
- **Local Turso memory backend preview** — PR #12784 (draft, design feedback). [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)

---

## 4. Community Hot Topics

| Item | Comments | Link | Underlying Need |
|---|---|---|---|
| **#12712** Roadmap to v1.0.0 (tracker) | 9 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Community wants release clarity and dates; roadmap is the coordination hub. |
| **#10755** Memory provenance on consolidation merge (risk:high) | 5 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | Users need trustworthy memory: typed `Preference` rows bypass classification, risking silent data corruption. |
| **#13549** Channel turns re-prefill whole conversation | 4 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | Cost/latency pain: `[turn-context]` preamble not persisted breaks prefix-cache replay. |
| **#9718** Telegram duplicate messages (tool_call + content) | 4 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | Production channel reliability; in-progress, risk:high. |
| **#10884** Streaming 300s idle timeout hard-coded (p1) | 4 | [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | Slow-first-token providers die as "timed out" despite config. |

**Analysis:** The community is converging on two themes — **memory integrity** (#10755) and **channel/streaming reliability** (#13549, #9718, #10884). The v1.0 roadmap tracker (#12712) is the single most-discussed item, signaling strong demand for a stable release milestone. High-risk labels on #10755 and #9718 indicate these are the most consequential open threads.

---

## 5. Bugs & Stability

**New today (2026-12-26):**

- **#13722 [S1, workflow blocked]** Web dashboard: adding a step after deleting a middle SOP step edits the wrong row and blocks saving. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) — *No fix PR yet.*
- **#13728 [S3]** Bedrock repeats user text when `[IMAGE:` marker is unclosed. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) — *No fix PR yet.*
- **#13738 [WhatsApp]** Inbound document attachments downloaded but never persisted/injected as content markers. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13738) — *No fix PR yet.*

**Recent open, high-severity (still unfixed):**

- **#10755 [S2, risk:high]** Memory provenance lost on consolidation merge. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)
- **#9718 [S2, risk:high, in-progress]** Telegram duplicate messages. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9718)
- **#10884 [S2, p1, in-progress]** Hard-coded 300s stream idle timeout. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)
- **#13549 [S2]** Channel prefix-cache divergence on every message. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)
- **#13472 [S2]** `piper` TTS sends OpenAI-style requests to Piper's native server. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)
- **#13632 [S2, needs-repro]** Reply pacing causes bot to ignore DMs. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13632)
- **#13683 [S2]** WebUI saves `chat_template_kwargs` as string, not object. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13683)
- **#13698 [S2]** Dashboard `toolCatalog` cache never invalidated after daemon reload. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13698)

**Fix PRs opened today addressing provider bugs:**
- #13743 Copilot: read tool calls from every response choice. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13743)
- #13746 Bedrock: count prompt cache reads/writes in usage. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13746)
- #13745 Azure OpenAI: keep cached/reasoning tokens. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13745)
- #13749 Gemini: preserve thought + total token counts. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13749)
- #13750 Moonshot: read `cache_write_tokens`. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13750)
- #13751 ElevenLabs: read 422 validation errors. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13751)
- #13712 OpenRouter: sanitize HTTP error bodies on streaming path (risk:high, security). [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13712)

**Assessment:** No crashes reported. Stability concerns are concentrated in **provider token accounting** (a cluster of 6 fix PRs opened today) and **channel/dashboard correctness**. The S1 dashboard SOP bug (#13722) is the most urgent unfixed item.

---

## 6. Feature Requests & Roadmap Signals

**Active feature signals:**
- **#12712 Roadmap to v1.0.0** — Defines release ordering and target dates; the dominant roadmap signal. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)
- **#4668 MariaDB memory backend** — *Closed today*; likely to be considered for v1.0 or a point release. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/4668)
- **#12022 External rerank stage for memory recall** — *Closed today*, opt-in `/v1/rerank` integration. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12022)
- **PR #12784 Turso local memory backend** — Draft seeking design feedback; a candidate for post-v1.0. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)
- **PR #11882 Goal V1 (5/12)** — Multi-part Goal supervision feature; part of a 12-PR series. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)
- **PR #13083 Session execution scopes + approval replies** — Foundational for multi-channel approvals. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)

**Prediction for next version:** The clustered provider-usage fixes (#13743–#13751) and security hardening (#13327, #13627) are merge-ready and likely to land in the next point release. The Goal V1 series and session-scope work (#11882, #13083) are larger and more likely targeted at v1.0.0 itself.

---

## 7. User Feedback Summary

**Pain points:**
- **Cost & latency** — Users are frustrated by hidden re-prefill costs (#13549) and unraisable timeouts (#10884); one reports "slow-first-token turns die."
- **Reliability of messaging channels** — Duplicate Telegram messages (#9718), ignored DMs with reply pacing (#13632), and dropped WhatsApp documents (#13738) hurt trust in production deployments.
- **Configuration ergonomics** — WebUI bugs (#13683 string vs object, #13698 stale cache, #13722 SOP editor) frustrate operators configuring the dashboard.
- **Memory trust** — The high-risk provenance issue (#10755) reflects users depending on memory correctness for agent behavior.

**Satisfaction signals:**
- Rapid closure of security (#12134) and cost-governance (#12477) issues suggests responsiveness.
- Long-standing MariaDB request (#4668) finally closed — a positive signal to self-hosted users.
- The active v1.0 roadmap tracker (#12712) shows engaged maintainer-community collaboration.

**Overall sentiment:** Constructive and demanding — users are pushing hard on production-readiness (channels, cost, memory) as v1.0 approaches.

---

## 8. Backlog Watch

Long-unanswered or high-importance items needing maintainer attention:

- **#10755** (created 2026-09-10, risk:high) — Memory provenance bug open ~3.5 months. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)
- **#9718** (created 2026-08-03, risk:high, in-progress) — Telegram duplicates open ~5 months. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9718)
- **#10884** (created 2026-09-15, p1) — Streaming timeout open ~3.5 months. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)
- **PR #11882** (created 2026-10-19) — Goal V1 5/12, open ~2 months, XL scope. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)
- **PR #13083** (created 2026-12-05) — Session scopes, XL, cross-cutting. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13083)
- **PR #13327** (created 2026-12-13, breaking, risk:high) — Cron/skill sandboxing; needs maintainer review. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13327)
- **PR #13627** (created 2026-12-24, risk:high) — Cross-profile delegate policy; `needs-maintainer-review`. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13627)
- **PR #12784** (created 2026-11-28, draft) — Turso memory backend awaiting design feedback. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)

**Note:** With 46 open PRs and only 4 merged/closed today, the review queue is the project's main bottleneck. High-risk security PRs (#13327, #13627, #13712) and the p1 streaming fix (#10884) warrant prioritized maintainer attention.

---

*Data source: github.com/zeroclaw-labs/zeroclaw · Digest generated 2026-12-27*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*