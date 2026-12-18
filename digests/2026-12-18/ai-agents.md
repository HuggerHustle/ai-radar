# OpenClaw Ecosystem Digest 2026-12-18

> Issues: 495 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-18 00:24 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-18

## 1. Today's Overview

OpenClaw remains in a high-velocity development phase, with **495 issues** and **500 PRs** updated in the last 24 hours (roughly a 57/43 open-to-closed mix for issues and 52/48 for PRs). Two releases shipped — a beta patch (`v2026.12.15-beta.3`) and the stable `v2026.12.14` (177 commits, 104 PRs, 44 contributors). Activity skews toward **stability and performance work**: a large share of today's hottest issues concern Gateway startup memory, WAL checkpointing, plugin load stalls, and session-state leaks, several of which are regressions introduced in the 2026.11–2026.12 line. Maintainer-authored PRs (notably by `vincentkoc`, `steipete`, `daniel-lxs`, `jalehman`) dominate the merge queue, suggesting active triage. At the same time, a meaningful backlog of stale P1/P2 issues (some from August/September) remains open without fix PRs, indicating that triage throughput is not keeping pace with incoming reports.

---

## 2. Releases

### v2026.12.15-beta.3
- **Gateway reliability under load**: The Gateway now starts reliably with large session stores and when background prewarming interrupts model preparation. ([#223582](https://github.com/openclaw/openclaw/issues/223582), [#218343](https://github.com/openclaw/openclaw/issues/218343), related [#218309](https://github.com/openclaw/openclaw/issues/218309)) — authored by @steipete, with thanks to @SunnyShu0925, @vincentkoc, @alexph-dev.
- **Watcher editing**: Partial note — "Editing a one-time watcher while…" (truncated in source data); no breaking-change or migration notes indicated.

### v2026.12.14 (stable)
- 177 commits · 104 pull requests · 44 contributors.
- Release notes and changelog contain identical content in two formats; see the [release notes](https://docs.openclaw.ai/releases/20) for the full list.
- **No breaking changes or migration steps were flagged** in the provided summary.

*Note: The beta.3 changelog summary appears truncated in the source feed and should be verified against the full release page before operational rollout.*

---

## 3. Project Progress

240 PRs were merged/closed in the last 24h. Notable merged or closed work today:

| PR | Status | What it advances |
|---|---|---|
| [#225441](https://github.com/openclaw/openclaw/pull/225441) | CLOSED | Fixes subagent `sessions_yield` deadlock when a parent replies with `mode: "followup"` — a real session-state correctness fix. |
| [#226310](https://github.com/openclaw/openclaw/pull/226310) | CLOSED | Browser tab audio muting for agent-opened tabs (UX friction). |
| [#226464](https://github.com/openclaw/openclaw/pull/226464) | CLOSED | Keeps background services running when durable execution is unavailable (closes [#226463](https://github.com/openclaw/openclaw/issues/226463)). |
| [#226455](https://github.com/openclaw/openclaw/pull/226455) | CLOSED | Skips redundant Git blob fetches in shared blobless clones (infra/CI). |
| [#226469](https://github.com/openclaw/openclaw/pull/226469) | CLOSED | Preserves more dependency graphs in large CI captures. |
| [#193001](https://github.com/openclaw/openclaw/issues/193001) | CLOSED | Candidate Gateway startup failure with truncated secret diagnostics (Intel Mac / macOS 14.8.9). |
| [#213571](https://github.com/openclaw/openclaw/issues/213571) | CLOSED | Telegram hot-channel restart crash loop on disabled-account SecretRef bot token. |

**Themes in flight (open, high-conviction PRs):** sandbox/security hardening for web tools ([#226471](https://github.com/openclaw/openclaw/pull/226471)), ACP spawn permission enforcement ([#226470](https://github.com/openclaw/openclaw/pull/226470)), Chat send ordering ([#226406](https://github.com/openclaw/openclaw/pull/226406)), and remote-device approval / interrupted reset completion ([#226437](https://github.com/openclaw/openclaw/pull/226437)).

---

## 4. Community Hot Topics

Ranked by comment count among currently active items:

1. **[#164294 — Gateway state DB WAL auto-checkpoint never completes](https://github.com/openclaw/openclaw/issues/164294)** (47 comments, P2, open since 2026-10-03)
   *Underlying need:* Instrumentation of SQLite WAL checkpoint starvation (PASSIVE blocked by an in-process reader, 17,091 log frames never checkpointed). This is a data-durability/health-visibility problem; operators cannot tell whether their state DB is silently accumulating WAL.

2. **[#192547 — Reduce Gateway startup memory on constrained ARM64 hosts](https://github.com/openclaw/openclaw/issues/192547)** (33 comments, P2, `impact:crash-loop`)
   *Underlying need:* OpenClaw must run in 1 GiB cgroup / 768 MiB service cgroup on ARM64 Linux (Node 24.22.1, no swap). Users want a documented, enforced memory envelope — not "starts then OOMs before first model response."

3. **[#143017 — Five ways a persistent session rewrites its prefix (21.3M cache-write tokens measured)](https://github.com/openclaw/openclaw/issues/143017)** (27 comments, P2)
   *Underlying need:* Prompt-cache economics. The reporter tied 949 wire-captured requests to a concrete token bill; this is a cost-control concern for production operators.

4. **[#181662 — npm update keeps Gateway stopped ~19 min during activating](https://github.com/openclaw/openclaw/issues/181662)** (24 comments, P2, `impact:crash-loop`)
   *Underlying need:* Update downtime grows each release. Users want update orchestration with bounded downtime and visible progress.

5. **[#183048 — Outbound queue: no CLI to inspect/settle `unknown_after_send`](https://github.com/openclaw/openclaw/issues/183048)** (19 comments, P2, diamond lobster)
   *Underlying need:* Message-loss recovery workflow — operators need a first-class CLI to inspect and settle ambiguous sends rather than losing them to reconcile passes.

6–8. Also heavily discussed: [#167609](https://github.com/openclaw/openclaw/issues/167609) (Code Mode error taxonomy), [#141172](https://github.com/openclaw/openclaw/issues/141172) (orphaned `agent.run.started` on early death), and [#127195](https://github.com/openclaw/openclaw/issues/127195) (16 identical "changed while starting work" errors with no reason code) — all pointing at **observability gaps**: users are asking for discriminators (reason codes, phase tags) so production failures are diagnosable without source access.

**Hot PRs:** [#226406](https://github.com/openclaw/openclaw/pull/226406) (chat send ordering + Steer semantics, P1), [#216150](https://github.com/openclaw/openclaw/pull/216150) (faster large llama.cpp model loads on Linux GPU), [#221873](https://github.com/openclaw/openclaw/pull/221873)/[#221878](https://github.com/openclaw/openclaw/pull/221878)/[#215876](https://github.com/openclaw/openclaw/pull/215876) (session-list performance series).

---

## 5. Bugs & Stability

Ranked by severity, with fix-PR status noted:

**P0 / Release-Blocker class**
- **[#213334](https://github.com/openclaw/openclaw/issues/213334)** — P0 regression: update ownership detection fails for npm-global installs migrated to managed releases on Windows. *No fix PR.*
- **[#180508](https://github.com/openclaw/openclaw/issues/180508)** — P0: inbound AVIF images are not normalized like HEIC before the model call; linked PR open. *Fix PR exists.*
- **[#158277](https://github.com/openclaw/openclaw/issues/158277)** — P0: "Talk on Watch" fails with "Voice changed its remote network address" on physical Apple Watch. *No fix PR.*

**P1 class (crash-loop / message-loss / security)**
- **[#219387](https://github.com/openclaw/openclaw/issues/219387)** — On 2026.12.10 lean profile, each background usage-refresh failure replaces the shared worker host, failing unrelated turns with DB-connection loss. *Recent regression; no fix PR.*
- **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — Plugin loads during agent runs recopy every package/dependency on the Gateway main thread (2.5–11.7 s stalls, 2026.12.1). *Partially mitigated by [#226472](https://github.com/openclaw/openclaw/pull/226472) (fixes [#226426](https://github.com/openclaw/openclaw/issues/226426)) — fix PR open.*
- **[#181120](https://github.com/openclaw/openclaw/issues/181120)** — macOS Gateway hangs; main thread blocked closing a worker MessagePort. *No fix PR.*
- **[#179698](https://github.com/openclaw/openclaw/issues/179698)** — Since 2026.10.1, isolated cron rollovers are pinned by `usageFamilySessionIds`, so disk budget can never reclaim cron history. *No fix PR.*
- **[#203979](https://github.com/openclaw/openclaw/issues/203979)** — Telegram DM lane blocked up to 24 h by `unknown_after_send` idempotency conflicts. *No fix PR.*

**Notable regressions caught this week**
- **[#211218](https://github.com/openclaw/openclaw/issues/211218)** — GitHub publication fails after 2026.12.1 upgrade (missing `verified_email_json` column). *Source repro; no fix PR.*
- **[#210881](https://github.com/openclaw/openclaw/issues/210881)** — Editing a quarantined `MEMORY.md`/`USER.md` does not restore it on 2026.12.1, contrary to documented behavior. *No fix PR.*

**Stability positives:** Today's release directly targets Gateway startup reliability under large session stores and interrupted prewarming — a real, recurring pain point. Multiple high-severity items ([#213571](https://github.com/openclaw/openclaw/issues/213571), [#193001](https://github.com/openclaw/openclaw/issues/193001)) were closed today.

---

## 6. Feature Requests & Roadmap Signals

Active feature requests, with predicted likelihood of landing in a near-term release:

| Issue | Ask | Signal / Prediction |
|---|---|---|
| [#170997](https://github.com/openclaw/openclaw/issues/170997) | CJK "bigram" FTS tokenizer for memory search (trigram returns 0 matches for 2-char Chinese queries) | **High** — clear repro, linked PR open, i18n correctness. |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Let Active Memory delegate escalation decisions to a plugin provider | **Medium-High** — plugin SDK direction; maintainer product decision pending. |
| [#116052](https://github.com/openclaw/openclaw/issues/116052) | MCP OAuth: support pre-registered clients (authorization_code) without DCR | **High** — 3 👍, security-reviewed, blocks enterprise auth servers. |
| [#183966](https://github.com/openclaw/openclaw/issues/183966) | Workboard: restore "Add to Workboard" session-menu entry | **Medium** — small UI restoration with linked PR open. |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron jobs cannot end: no `--until` / `--max-runs` | **Medium** — scheduler hygiene; product decision needed. |
| [#191203](https://github.com/openclaw/openclaw/issues/191203) | Contextual reaction feedback for agents (RFC) | **Low-Medium** — RFC-stage, no linked PR. |
| [#181784](https://github.com/openclaw/openclaw/issues/181784) | Content-addressed store to reuse verified plugin source captures across restarts | **Medium-High** — directly addresses recurring plugin-load stall cost. |

**Roadmap read:** The strongest near-term bets are **CJK memory search**, **MCP OAuth pre-registered clients**, and **plugin-load performance reuse** — all have linked PRs or clear fix shapes and align with the maintainers' current stability/performance focus.

---

## 7. User Feedback Summary

**Pain points (ranked by frequency in top issues):**
1. **Update lifecycle downtime & failures** — [#181662](https://github.com/openclaw/openclaw/issues/181662) (19-min stop), [#200184](https://github.com/openclaw/openclaw/issues/200184) (Windows validating hang), [#207674](https://github.com/openclaw/openclaw/issues/207674) (Scheduler access-denied), [#193157](https://github.com/openclaw/openclaw/issues/193157) (retired config key blocks admission). Users consistently describe update as the **riskiest operation** in running OpenClaw.
2. **Observability/error taxonomy** — [#127195](https://github.com/openclaw/openclaw/issues/127195), [#167609](https://github.com/openclaw/openclaw/issues/167609), [#141172](https://github.com/openclaw/openclaw/issues/141172). Multiple reporters explicitly say production failures are **not diagnosable from output** — they need reason codes and phase tags.
3. **Memory/cost controls** — [#143017](https://github.com/openclaw/openclaw/issues/143017) (21.3M cache-write tokens), [#130257](https://github.com/openclaw/openclaw/issues/130257) (child ACP run $14.14 unattributable vs parent $0.04). Operators are measuring real dollars and want attribution.
4. **Message-loss recovery** — [#183048](https://github.com/openclaw/openclaw/issues/183048), [#196802](https://github.com/openclaw/openclaw/issues/196802) (Matrix duplicates on false-failure), [#203979](https://github.com/openclaw/openclaw/issues/203979). Users need a first-class "inspect/settle ambiguous send" workflow.
5. **Constrained/edge hardware** — [#192547](https://github.com/openclaw/openclaw/issues/192547) (ARM64 1 GiB), [#171831](https://github.com/openclaw/openclaw/issues/171831) (Windows 320 s startup). Growth in home-lab and low-spec deployments is outpacing the memory/startup envelope.

**Satisfaction signals:** High-quality, reproduction-heavy reports (several rated 🦞 diamond lobster and 🐚 platinum hermit) indicate a **technically sophisticated, engaged user base** willing to do live repros against `main`. That's a positive health signal. The frustration is not with capability but with **operational predictability** — updates, startup, recovery, and diagnosability.

**Dissatisfaction signals:** Repetition of the same themes across P1/P2 issues for 2–4 months, with many marked `clawsweeper:needs-product-decision`, suggests users perceive a **decision bottleneck** rather than an engineering bottleneck.

---

## 8. Backlog Watch

Long-unanswered important items needing maintainer attention (oldest first):

| Issue | Age | Why it needs attention |
|---|---|---|
| [#116052](https://github.com/openclaw/openclaw/issues/116052) | Since 2026-07-29 (~4.5 mo) | MCP OAuth pre-registered clients — blocks enterprise adoption; security review pending; clear linked PR path. |
| [#121558](https://github.com/openclaw/openclaw/issues/121558) | Since 2026-08-10 (~4 mo) | P1: cron isolated runs fuse narration into announced message; linked PR open but stalled on product decision. |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | Since 2026-08-21 (~4 mo) | 16 identical error sites, no reason code — fundamentally an observability contract decision. |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Since 2026-08-26 (~4 mo) | Cron end conditions (`--until`/`--max-runs`) — small, clear feature; needs product decision. |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Since 2026-08-26 (~4 mo) | ACP child-run cost attribution — `fix-shape-clear`, needs product decision. |
| [#141172](https://github.com/openclaw/openclaw/issues/141172) | Since 2026-09-07 (~3.5 mo) | Orphaned `agent.run.started` leaks; FK-failing trajectory flush. |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Since 2026-09-17 (~3 mo) | Escalation provider interface for Active Memory; plugin SDK direction. |
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | Since 2026-10-03 (~2.5 mo, **47 comments — hottest issue today**) | WAL checkpoint starvation; needs maintainer review and diagnostics guidance. |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) | Since 202

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## AI Agent & Personal AI Assistant Open-Source Ecosystem
**Report Date: 2026-12-18** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant open-source ecosystem in late 2026 is bifurcating along two axes: **mature, high-velocity reference platforms** (OpenClaw, ZeroClaw) that are consolidating around stability, operator UX, and multi-agent orchestration; and **fast-following, feature-rich challengers** (Hermes Agent, QwenPaw) that are shipping aggressively but accumulating review bottlenecks and reliability debt. A consistent pattern across all five projects is that **security enforcement boundaries, context/token economics, and observability** have replaced raw capability as the primary sources of community friction. Meanwhile, small or dormant projects like IronClaw serve as early-warning signals — its trio of unacknowledged fail-open vulnerabilities illustrates how quickly a security-sensitive agent runtime can lose trust through unresponsive triage. The ecosystem is converging on a shared set of hard problems (cross-surface session continuity, permission governance, token accounting) even as implementations diverge sharply.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Merged/Closed PRs | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 495 (57% open / 43% closed) | 500 (52% open / 48% closed) | 240 | ✅ Stable `v2026.12.14` + beta.3 | **A (9/10)** |
| **Hermes Agent** | 50 (46 open / 4 closed) | 50 (50 open / **0 merged**) | 0 | ⚠️ Canary only (`v1.0.6`) | **C+ (6/10)** |
| **IronClaw** | 3 (3 open / 0 closed) | **0** | 0 | ❌ None | **D (3/10)** |
| **QwenPaw** | 26 (19 open / 7 closed) | 32 (**0 merged**) | 0 | ❌ None (2.3.1 live) | **C (5.5/10)** |
| **ZeroClaw** | 23 (15 open / 8 closed) | 50 (42 open / 8 merged) | 8 | ❌ None (targeting v0.9.2) | **B+ (8/10)** |

\* *Health score composites: merge throughput, issue closure ratio, release cadence, severity of open bugs, and maintainer responsiveness.*

**Reading the table:** OpenClaw operates at roughly **10× the throughput** of any peer. ZeroClaw is the healthiest secondary ecosystem (fast bug turnaround, broad feature pipeline). Hermes and QwenPaw share an identical pathology — **high contribution volume with zero merge throughput**, indicating maintainer review bottlenecks. IronClaw is effectively stalled.

---

## 3. OpenClaw's Position

**Advantages vs. Peers**
- **Scale moat:** 495 issues + 500 PRs updated in 24h dwarfs all peers combined. A 44-contributor stable release (`v2026.12.14`) is unmatched in the cohort.
- **Release discipline:** Only project shipping both a stable and a beta in the same window; the others are either canary-only (Hermes), targeting an unreleased cut (ZeroClaw), or silent (QwenPaw, IronClaw).
- **Triage velocity:** 240 PRs merged/closed in 24h — a throughput Hermes, QwenPaw, and IronClaw achieved *zero* of.
- **Feedback quality:** Reports rated 🦞 diamond lobster / 🐚 platinum hermit indicate live-repro-against-`main` sophistication.

**Technical Approach Differences**
- OpenClaw is the **reference implementation** — peers (ZeroClaw's crate split, Hermes' hook taxonomy, QwenPaw's session storage) are visibly reacting to architectural problems OpenClaw surfaced first.
- Emphasis on **Gateway-centric architecture** with SQLite WAL state, durable execution, and a plugin SDK — a heavier, more opinionated stack than ZeroClaw's decomposing runtime or QwenPaw's harness model.

**Community Size**
- OpenClaw's contributor base (~44/release) and daily engagement are an order of magnitude larger. Its backlog depth (issues open since August) is a *consequence of scale*, not neglect — a materially different problem than Hermes/QwenPaw's *zero-merge* stasis.

**Caveat:** OpenClaw carries the ecosystem's largest **triage debt** — numerous P1/P2 items sit 2–4 months old with `clawsweeper:needs-product-decision`, suggesting a **product-decision bottleneck** distinct from engineering capacity.

---

## 4. Shared Technical Focus Areas

Requirements emerging independently across **multiple** projects — the strongest signal of industry-wide gaps:

| Theme | Projects | Specific Shared Need |
|---|---|---|
| **Context / token economics** | OpenClaw, QwenPaw, Hermes | Cache-write cost attribution (#143017), CJK token undercount 5–7× (#9295), 22.6k-char skill injection/turn (#9323), cross-run cost attribution (#130257). All demand **measurable, attributable token budgets**. |
| **Security enforcement boundaries** | IronClaw, Hermes, QwenPaw, OpenClaw | Fail-open approval defaults (#8180), model-controlled consent (#8179), shell guard bypass (#8181), plugin-secret leakage (Hermes #171944), batch tool calls skipping `check_permissions` (#7926), sandbox hardening (#226471). A **cohort-wide governance gap**. |
| **Cross-surface session continuity** | Hermes, QwenPaw, OpenClaw | Hermes #4335 (CLI↔Telegram isolation, 9 mo old), QwenPaw session storage (#9154), OpenClaw session-state leaks. Users want **unified memory across CLI/Desktop/mobile/chat**. |
| **Observability / error taxonomy** | OpenClaw, Hermes, IronClaw | Reason codes vs. 16 identical errors (#127195), phase tags, orphaned `agent.run.started` (#141172), MCP silent degradation with green `/health` (#12767). Demand for **diagnosable-without-source production failures**. |
| **MCP reliability** | QwenPaw, ZeroClaw, Hermes, OpenClaw | First-connection timeout permanently disabling client (#9310), notification-as-response parsing (#13426), open circuit breaker rejecting untried calls (#152506). **MCP is the least-reliable core integration across the ecosystem.** |
| **Message-loss / ambiguous-send recovery** | OpenClaw, Hermes | `unknown_after_send` CLI to inspect/settle (#183048), Telegram lane blocked 24h (#203979). First-class **recovery workflow** missing. |
| **Update/upgrade lifecycle** | OpenClaw, QwenPaw | 19-min Gateway downtime (#181662), exFAT "readonly database" regression (#9336), `qwenpaw update` false-positive probe (#9320). Update described as **"the riskiest operation"**. |
| **Local model management** | QwenPaw, ZeroClaw | llama.cpp/MLX stacked PRs (QwenPaw #8647–8649), ZeroClaw live model switching (#13258). Push toward **self-hosted, no-restart model control**. |

**Cross-cutting insight:** No project has solved context accounting, permission enforcement, or cross-surface state. These are **open industry problems**, not vendor-specific bugs.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | ZeroClaw | Hermes Agent | QwenPaw | IronClaw |
|---|---|---|---|---|---|
| **Primary focus** | Reference platform: stability, Gateway reliability, plugin SDK | Runtime decomposition, operator UX, channel breadth | Desktop-first consumer UX, plugin hooks, security sweep | Context engine, local models, provider integrations | Security-hardened agent runtime (aspirational) |
| **Target users** | Production operators, home-lab, enterprise pilots | Multi-agent operators, self-hosters, privacy-conscious | Broad consumer / Desktop users, i18n markets | Self-hosted power users, CJK-heavy workloads | Security-auditing deployments |
| **Architecture** | Gateway-centric, SQLite WAL, durable execution, ACP | Decomposed crates, WebUI/ZeroCode, OIDC | Desktop shell (Electron), hook taxonomy, A2A | Harness model, pluggable session storage | Rust host-runtime, shell guard, approval policy |
| **Channel breadth** | Extensive (Telegram, Matrix, etc.) | **Broadest:** webapp/PWA, WeChat, Signal, WhatsApp, Lark, Mattermost, Matrix, Slack | iOS, Webapp, Desktop, Telegram, CLI | Telegram, Zalo, Web UI | Minimal (CLI-centric) |
| **Signature risk** | Product-decision backlog on P1/P2 | Stale high-risk XL PRs | Zero merge throughput | Zero merge throughput + context bugs | **Unacknowledged fail-open vulns** |
| **Release cadence** | Weekly (stable + beta) | Targeting v0.9.2 | Canary-only | Stalled at 2.3.1 | None |

**Key strategic split:** OpenClaw and ZeroClaw are **platform plays** (infrastructure, governance, extensibility); Hermes and QwenPaw are **experience plays** (Desktop UX, i18n, context economy); IronClaw is a **security-correctness play** that currently has no visible maintainer engagement.

---

## 6. Community Momentum & Maturity

**Activity Tiers**

| Tier | Projects | Characteristics |
|---|---|---|
| **Tier 1 — Rapid iteration at scale** | **OpenClaw** | 10× peer throughput, weekly releases, healthy open/closed ratios, sophisticated reporters |
| **Tier 2 — Healthy but review-bottlenecked** | **ZeroClaw** | Fast bug turnaround (1–2 day closes), broad feature pipeline, but large stale XL PR backlog |
| **Tier 3 — High input, zero output** | **Hermes Agent, QwenPaw** | Both show 50 and 32 updated PRs respectively with **0 merges** — contribution enthusiasm outrunning maintainer capacity. Risk: contributor attrition. |
| **Tier 4 — Dormant / at-risk** | **IronClaw** | Zero PR activity, 3 unanswered fail-open security issues. Trust-erosion risk. |

**Momentum analysis:**
- **Rapidly iterating:** OpenClaw (stability + performance), ZeroClaw (channel expansion + UX), QwenPaw (context engine — though unmerged).
- **Stabilizing:** ZeroClaw's recent closes show mature bug discipline; Hermes' security sweep indicates a hardening phase rather than feature expansion.
- **Stalling:** Hermes' merge deadlock is the most visible *internal* risk (healthy community, frozen pipeline); QwenPaw's is compounded by context bugs; IronClaw is the clearest *external* risk.

**Maturity signal:** OpenClaw and ZeroClaw have transitioned from "ship features" to "govern the ecosystem" (plugin taxonomies, crate splits, OIDC roadmaps, security milestones). Hermes and QwenPaw are still in the **reliability-discovering phase** — their communities are surfacing the same class of bugs OpenClaw began addressing a quarter earlier.

---

## 7. Trend Signals

Extracted from cross-project community feedback — **actionable intelligence for AI agent developers:**

1. **Context accounting is the defining 2026 engineering problem.** CJK undercounts (QwenPaw 5–7×; OpenClaw bigram tokenizer request), cache-write bills (OpenClaw 21.3M tokens), skill-catalog bloat (QwenPaw 22.6k chars/turn), and 3.49M-token runaway sessions prove that **token accounting is broken across every stack**. *Build for: stable session IDs, per-run attribution, CJK-aware tokenizers, and budget-enforced compaction triggers.*

2. **Fail-open is the ecosystem's default failure mode.** IronClaw (#8180: `None` ≠ `true`), QwenPaw (`run_tool_batch` bypasses permissions), Hermes, and OpenClaw's sandbox/ACP work all point to the same lesson: **defaults must fail closed, and consent must be host-attested, never model-supplied.** *Build for: server-side consent attestation and approval evaluation before any auto-approve short-circuit.*

3. **MCP needs resilience, not features.** Timeouts permanently disabling clients, notification/response confusion, and open-circuit-breaker false rejections are recurring. *Build for: auto-retry/self-heal, protocol-conformant parsers, and per-args circuit-breaker evaluation.*

4. **Observability is a contract, not a log.** Multiple projects see users demanding reason codes and phase tags because production failures are undiagnosable from output. *Build for: machine-readable error taxonomy, orphaned-operation reconciliation, and truthful `/health` signals.*

5. **Cross-surface continuity is the top unmet feature request.** Hermes' #4335 (9 months old, top-reacted) and QwenPaw's session-storage PR signal that **users treat isolated sessions as a workflow-breaking defect**, not a limitation. *Build for: unified session stores forked across CLI/Desktop/mobile/chat.*

6. **Update orchestration is the riskiest operation.** Bounded-downtime, self-verifying update flows are missing everywhere. *Build for: staged rollout, progress visibility, and rollback — treat update as a first-class subsystem.*

7. **Maintainer review capacity is the ecosystem-wide constraint.** Three of five projects show zero merge throughput. For adopters, this is a **due-diligence signal**: a project's *input* velocity means nothing without *merge* velocity. For contributors, prioritize projects with visible triage discipline (OpenClaw, ZeroClaw).

8. **Security sweep campaigns are emerging as a contribution pattern.** Hermes' coordinated 9-PR hardening sweep (single author, same day) and IronClaw's audit-style trio suggest **security-conscious users are performing adversarial review at scale** — a leading indicator that agent runtimes are being probed for real-world exploitation.

---

**Bottom line for decision-makers:** OpenClaw remains the safest reference bet for production; ZeroClaw is the strongest secondary ecosystem for channel breadth and operator UX; Hermes and QwenPaw offer rich UX/context features but carry **unmerged-backlog and reliability risk**; IronClaw's unanswered fail-open vulnerabilities make it unsuitable for any security-sensitive deployment until maintainers respond. The ecosystem's shared roadmap is now defined less by model capability than by **context economics, permission governance, and operational predictability** — the three axes on which every project is currently being judged.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-18** | Source: github.com/nousresearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent remains in a high-velocity, high-churn state dominated by the Desktop redesign follow-up cycle and a large security-hardening PR cluster from a single contributor (`c2h5oh`). Activity over the last 24h was very heavy — 50 updated issues and 50 updated PRs — but notably **zero PRs were merged or closed**, and only 4 issues closed against 46 still active. This asymmetry (many open PRs, no merges) suggests a backlog accumulation and possible maintainer review bottleneck rather than a stalled project. The issue mix skews toward Desktop (`comp/desktop`) UX regressions, session/profile state bugs, and i18n gaps, with a persistent long-tail of P2 stability issues dating back to October–November. A single canary release (v1.0.6, build `canary.20261217T064500Z`) shipped, indicating the release train is still moving even as the PR queue grows.

**Activity assessment: Very High activity, Low throughput today.** Contribution volume is healthy; merge velocity and issue closure are the weak points.

---

## 2. Releases

### canary.20261217T064500Z-v1.0.6 (released 2026-12-17)

- **Channel:** Canary (pre-stable).
- **Version:** `v1.0.6+canary.20261217T064500Z`.
- **Contents:** The release body is a build-manifest stub (`HERMES_BUILDS_TABLE` placeholder) with a Desktop download table. **No changelog, breaking-change, or migration notes are included in the provided data.**
- **Artifacts:** Hermes Desktop — macOS Apple Silicon (M-series) DMG (link truncated in source data: `hermes-assets.nousrese…`).

**Assessment:** This appears to be an automated canary build rather than a curated feature release. No migration action is implied, but the absence of a human-readable changelog in the release body is itself a documentation gap worth flagging — users tracking canaries cannot tell what changed without diffing commits.

---

## 3. Project Progress

**Merged/closed PRs today: 0 (of 50 updated).** No features landed via PR in the last 24h. All 50 updated PRs remain open.

The most consequential *in-flight* work today is a dense security/hardening series authored by `c2h5oh`, several of which are salvages of prior contributions:

| PR | Title | Area |
|---|---|---|
| [#171961](https://github.com/NousResearch/hermes-agent/pull/171961) | fix(a2a): keep peer calls on the configured origin when the Agent Card names the RPC URL (salvage #171084) | Security / tool/web |
| [#171944](https://github.com/NousResearch/hermes-agent/pull/171944) | fix(terminal): keep plugin-declared secrets out of local terminal children | Security / secrets |
| [#171958](https://github.com/NousResearch/hermes-agent/pull/171958) | fix(gateway): send Docker attachments from a copy pinned at the validated path | Security / TOCTOU |
| [#172053](https://github.com/NousResearch/hermes-agent/pull/172053) | fix(terminal): pass app name to macOS `open` ladder's AppleScript as an argument | Security / injection |
| [#171997](https://github.com/NousResearch/hermes-agent/pull/171997) | fix(desktop): render inline `::preview` frames only for files in session workspace | Security / path traversal |
| [#171979](https://github.com/NousResearch/hermes-agent/pull/171979) | fix(desktop): keep preview pages from reaching another host's share (Windows `file://` UNC) | Security / SSRF-ish |
| [#171962](https://github.com/NousResearch/hermes-agent/pull/171962) | fix(dashboard): check sign-in credential on plugin WebSocket upgrades | Security / auth |
| [#172112](https://github.com/NousResearch/hermes-agent/pull/172112) | fix(cli): don't seed OpenAI/OpenRouter env keys for a custom base URL | Security / auth |
| [#172050](https://github.com/NousResearch/hermes-agent/pull/172050) | fix(slack): take a message's sender only from the message itself | Security / spoofing |

This is a **coordinated hardening sweep** (injection, path traversal, secret leakage, auth bypass, sender spoofing). If these merge, they materially raise the security posture — but the fact that all nine remain open today is the clearest signal of the review bottleneck.

Other notable open fixes advancing toward readiness:
- [#171957](https://github.com/NousResearch/hermes-agent/pull/171957) — managed-scope `skills.disabled` pins now reach the skill index.
- [#172116](https://github.com/NousResearch/hermes-agent/pull/172116) — configured `Authorization` header replaces the SDK bearer regardless of letter case.
- [#172190](https://github.com/NousResearch/hermes-agent/pull/172190) — resume hosted-room/cron local segments by owner (fixes `storage_unavailable`).

---

## 4. Community Hot Topics

Ranked by comment count / reactions — these represent the community's live priorities:

1. **[#64231 — chore(plugins): lifecycle-event catalog, hook taxonomy, and batch disposition of pending hook PRs](https://github.com/NousResearch/hermes-agent/issues/64231)** — *33 comments, open since 2026-07-14.* A meta-issue about plugin lifecycle hooks, explicitly framed to avoid "merging (or letting rot) a dozen unrelated one-off `VALID_HOOKS` additions." **Underlying need:** contributors are submitting hook PRs faster than maintainers can police a coherent taxonomy; the project needs a governance standard for the plugin event surface. This is a structural/architectural debt issue.

2. **[#4335 — Cross-platform session context sharing (CLI ↔ Telegram)](https://github.com/NousResearch/hermes-agent/issues/4335)** — *22 comments, 7 👍, open since 2026-03-31.* Each platform keeps isolated session stores, so an agent on Telegram "has no knowledge" of CLI conversations. **Underlying need:** a unified cross-surface memory/session model. High community resonance (7 reactions is notable for a P2 feature here) and long-lived — a strong roadmap candidate.

3. **[#163051 — Tracker: Desktop redesign — bugs, UX problems and regressions since #152168](https://github.com/NousResearch/hermes-agent/issues/163051)** — *19 comments, 4 👍, open since 2026-12-02.* Tracks regressions from the redesigned Desktop shell that became default on 2026-12-02. **Underlying need:** the Desktop redesign landed with a regression tail; the community is doing structured triage. This tracker is the hub for Desktop stability.

**Analysis:** The comment leaders reveal three themes — (a) **plugin/extension governance**, (b) **cross-surface session continuity**, and (c) **Desktop redesign fallout**. Notably, none of the top threads are about new model capability; the community is currently most exercised by *integration, coherence, and regression* problems.

---

## 5. Bugs & Stability

Ranked by severity (P1 first), with fix-PR status noted.

### P1 — Critical
- **[#150588 — Worker proactive prune of long transcript fails (`invalid_params`/`outbox_full`), ending the card](https://github.com/NousResearch/hermes-agent/issues/150588)** — open since 2026-11-07, 6 comments. Hard-coded 1000-row/4MB limits break pruning of long transcripts, killing Kanban work cards. **No fix PR identified.** Data-loss / task-loss severity.

### P2 — High
- **[#163340 — `session.create` to remote gateway seeds non-portable local Windows cwd → `invalid_params`, no fallback](https://github.com/NousResearch/hermes-agent/issues/163340)** — open since 2026-12-03. Remote-gateway Desktop is broken for Windows users with a default project folder configured.
- **[#156888 — Windows Desktop: recurrent 2–4s Electron main-process stalls during active use](https://github.com/NousResearch/hermes-agent/issues/156888)** — open since 2026-11-17, zero-CPU blocking not attributed. Persistent, hard-to-diagnose UX-killer.
- **[#154823 — `drive_preview` always refuses in multiplexed local profile ("only takes actions in the session the user is looking at")](https://github.com/NousResearch/hermes-agent/issues/154823)** — deterministic failure in tiled layout.
- **[#150255 / #171326 — GPT-Live voice: subscription auth issues & iOS "Invalid value: 'ses…ute'" mute-event error](https://github.com/NousResearch/hermes-agent/issues/171326)** — voice-on-subscription path is broken in two distinct ways.
- **[#152506 — MCP open circuit breaker rejects never-tried different-args calls; rejections count toward `same_tool_failure_halt`](https://github.com/NousResearch/hermes-agent/issues/152506)** — compounding logic flaws.
- **[#172074 — Background-process heartbeat & cron deliveries do not wake idle Desktop session (Windows)](https://github.com/NousResearch/hermes-agent/issues/172074)** — new today, P2.
- **[#158390 — iOS Live Activity stuck on "Thinking · 0 tools"; relay `/activity` never reaches lock screen](https://github.com/NousResearch/hermes-agent/issues/158390)** — mobile beta regression.
- **[#145299 — Desktop new chats don't retain reasoning effort; older-chat view overwrites it](https://github.com/NousResearch/hermes-agent/issues/145299)** — settings-persistence bug.
- **[#143194 — Session tile in bot-chat tab group routes to bot's profile, poisons client owner map](https://github.com/NousResearch/hermes-agent/issues/143194)** — state-corruption bug.

### P3 — Medium / Cosmetic (selected)
- **[#171097 — Connections Apps tab false "No connections match" on empty catalog](https://github.com/NousResearch/hermes-agent/issues/171097)** (new, 2026-12-16).
- **[#164657 — Code block with language tag not rendered when lines start with `- `](https://github.com/NousResearch/hermes-agent/issues/164657)**.
- **[#148859 — Dollar sign in inline code renders literal backslash (`\$260.02`)](https://github.com/NousResearch/hermes-agent/issues/148859)**; related KaTeX over-render: **[#133839](https://github.com/NousResearch/hermes-agent/issues/133839)**.
- **[#170785 — Skills Guard false-positive blocks Google's official chrome-extensions skill](https://github.com/NousResearch/hermes-agent/issues/170785)**.

### Closed today (fixes landed)
- **[#170991 — Desktop: setting to disable composer history ghost-text](https://github.com/NousResearch/hermes-agent/issues/170991)** ✅
- **[#172130 — Desktop voice progress asides have no off switch/cadence setting](https://github.com/NousResearch/hermes-agent/issues/172130)** ✅
- **[#159684 — kanban `respawn_guarded` event storm (28,367 events) from superseded rate-limit stamp](https://github.com/NousResearch/hermes-agent/issues/159684)** ✅ — notable infrastructure bug resolved.

**Assessment:** The bug backlog is large and **aging** — many P2s date to October/November with minimal comment activity, suggesting they are stuck in triage. No fix PR is visible for the P1 (#150588). Two shipped Desktop settings toggles today (#170991, #172130) indicate quick wins are being landed for UI-annoyance class issues while deeper state bugs linger.

---

## 6. Feature Requests & Roadmap Signals

Most-requested / strategically likely features:

- **Unified cross-platform session context** ([#4335](https://github.com/NousResearch/hermes-agent/issues/4335)) — highest-signal feature request; would require gateway architecture changes.
- **Universal continuation-capable `before_final` hook for retrieval/policy gates** ([#101910](https://github.com/NousResearch/hermes-agent/issues/101910)) — enables deterministic retrieval enforcement for memory providers and policy plugins.
- **Live desktop copilot (voice + real-time screen, "Skydive-style")** ([#170370](https://github.com/NousResearch/hermes-agent/issues/170370)) — leverages existing computer-use + live-view; high ambition, P3 today.
- **GPT-Live voice on ChatGPT/Codex subscription (not just API key)** ([#150255](https://github.com/NousResearch/hermes-agent/issues/150255)) — cost-sensitive users; pairs with the voice bugs above.
- **Tell the agent which app I'm using (mobile / Webapp / Desktop)** ([#169882](https://github.com/NousResearch/hermes-agent/issues/169882)) — sourcing metadata is currently wrong (`source=local`, `created_source=desktop`).
- **Explicit `turn_origin` passed to memory providers** ([#163929](https://github.com/NousResearch/hermes-agent/issues/163929)) — distinguish human-typed from runtime-injected content.
- **`hermes -z` should respect `approvals.mode: manual`** ([#164768](https://github.com/NousResearch/hermes-agent/issues/164768)) — security-adjacent; currently auto-bypasses all approvals.
- **Localize system-generated notifications** ([#149376](https://github.com/NousResearch/hermes-agent/issues/149376)) and the broader Desktop i18n gap ([#139461](https://github.com/NousResearch/hermes-agent/issues/139461), 300+ hard-coded strings "measured").
- **Opt-in approvals for unnamed recipients** ([PR #172176](https://github.com/NousResearch/hermes-agent/pull/172176)) — already proposed, addresses the "reply to Bob you never named" safety gap.

**Prediction for next canary/stable:** The security-hardening PR cluster (Section 3) and the two just-closed Desktop toggles suggest the next release will be **stability/security-focused rather than feature-focused**. `hermes -z` approvals (#164768) and the unnamed-recipient approval gate (#172176) are strong candidates to land soon given both security framing and existing PR momentum. Cross-platform session sharing (#4335) is a larger architectural bet — unlikely in the immediate next version.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction signals):**

1. **Desktop redesign regressions** — The single biggest source of friction. Regression tracker [#163051](https://github.com/NousResearch/hermes-agent/issues/163051), settings-persistence [#145299](https://github.com/NousResearch/hermes-agent/issues/145299), rendering bugs ([#164657](https://github.com/NousResearch/hermes-agent/issues/164657), [#148859](https://github.com/NousResearch/hermes-agent/issues/148859), [#133839](https://github.com/NousResearch/hermes-agent/issues/133839)), and Windows Electron stalls ([#156888](https://github.com/NousResearch/hermes-agent/issues/156888)). Users are actively against the redesign's rough edges.
2. **Platform fragmentation** — Users run Hermes across iOS, Webapp, Desktop, Telegram, CLI and find *isolated sessions* and *mislabeled origins* ([#4335](https://github.com/NousResearch/hermes-agent/issues/4335), [#169882](https://github.com/NousResearch/hermes-agent/issues/169882)) — a workflow-integrity complaint, not a feature whim.
3. **Localization neglect** — Non-English users hit persistent English strings in Desktop and system notifications ([#139461](https://github.com/NousResearch/hermes-agent/issues/139461), [#149376](https://github.com/NousResearch/hermes-agent/issues/149376)).
4. **Voice/telephony friction** — GPT-Live voice is blocked behind API keys and/or broken on iOS ([#150255](https://github.com/NousResearch/hermes-agent/issues/150255), [#171326](https://github.com/NousResearch/hermes-agent/issues/171326)); progress asides annoyed users enough to trigger a closed request ([#172130](https://github.com/NousResearch/hermes-agent/issues/172130)).
5. **Over-eager safety / approval behavior** — Skills Guard false-positives ([#170785](https://github.com/NousResearch/hermes-agent/issues/170785)) *and* under-enforcement (one-shot `-z` bypasses approvals, [#164768](https://github.com/NousResearch/hermes-agent/issues/164768); unnamed-recipient sends, [#172176](https://github.com/NousResearch/hermes-agent/pull/172176)) — the community wants *predictable, configurable* policy, not blunt defaults.

**Satisfaction signals:** The community is *engaged and constructive* — detailed, reproducible bug reports (Windows stall forensics #156888, the "measurement" in #139461), multiple 👍 on UX annoyances, and volunteer salvages (#171961, #171084). The plugin-ecosystem PR flow (Serro plugin [#172191](https://github.com/NousResearch/hermes-agent/pull/172191), hook catalog #64231) shows healthy third-party adoption.

**Net:** Users are happy with *capability* and *extensibility*; frustrated with *consistency across surfaces, post-redesign stability, and i18n*. The most common sentiment is "the thing does a lot, but the seams show."

---

## 8. Backlog Watch — Needs Maintainer Attention

Critical/long-lived items with low recent engagement or no visible owner:

| Item | Age | Why it needs attention |
|---|---|---|
| **[#150588](https://github.com/NousResearch/hermes-agent/issues/150588)** P1 prune failure | since 2026-11-07 (~6 wks) | Only P1 in today's set; no fix PR. Data/task-loss. |
| **[#4335](https://github.com/NousResearch/hermes-agent/issues/4335)** cross-platform sessions | since 2026-03-31 (~9 mo) | Top-reacted feature; unresolved for 9 months. Needs a decision/roadmap slot. |
|

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-18

## 1. Today's Overview

IronClaw shows **minimal development velocity** over the 24-hour reporting window: zero PRs updated (open, merged, or closed), zero new releases, and no code-level progress to report. The only activity consists of three open issues (#8179–#8181) that received metadata updates on 2026-12-17, all authored by the same reporter, `Tardfyou`, and all created on 2026-12-14. Notably, all three issues are **security-relevant defects in the approval, shell-guard, and consent layers** — the very subsystems that matter most for an agent runtime handling filesystem, network, and external-write effects. The absence of any fix PRs or maintainer responses (0 comments on all three) suggests a potential responsiveness gap on high-severity reports. Overall project health for this window: **quiet on throughput, concerning on unresolved security surface**.

## 2. Releases

No new releases in this window. (Latest Releases: None.)

## 3. Project Progress

- **Merged/closed PRs today:** 0
- **PRs opened or updated:** 0
- **Features advanced or bugs fixed:** None recorded in this window.

There is no merged work to attribute progress to. The only movement in the repo is triage/metadata churn on three open issues, none of which have linked fix branches or PRs.

## 4. Community Hot Topics

All three updated issues have **0 comments and 0 reactions**, so there is no organic community discussion to rank. However, by severity and implication, the most significant threads are:

1. **[#8181 — shell-core: `\` treated as escape inside `ShellQuote::Single` desyncs `split_shell_segments`/`redirect_targets` from POSIX `sh`](https://github.com/nearai/ironclaw/issues/8181)** — Parser divergence from POSIX `sh` allows a single-quoted string ending in a backslash to collapse a multi-segment command into one segment, returning `None` (allow) for the guard.
2. **[#8180 — approvals: default-enabled `global_auto_approve` short-circuits `profile_gate` before `ApprovalPolicy` is evaluated](https://github.com/nearai/ironclaw/issues/8180)** — On a fresh deployment (`global_auto_approve = None`), `require_approval_for_profile_policy` returns `Decision::Allow` even when the profile explicitly sets `profile_requires_approval = true`.
3. **[#8179 — host-runtime: `builtin.trace_commons.onboard` enforces consent only via model-controlled `input.confirmed`](https://github.com/nearai/ironclaw/issues/8179)** — A tool declaring `PermissionMode::Ask` and four mutating/egress effects enforces consent solely on a model-supplied boolean.

**Underlying need:** The reporter is probing the *enforcement boundary* of IronClaw's permission model — specifically whether guard/policy/consent checks are evaluated on trusted inputs or on attacker- or model-controllable ones. This is a coordinated audit-style pattern (same author, same day, same theme), signaling that the security-conscious segment of the user base is reviewing the approval pipeline in depth. The absence of maintainer replies is itself a signal worth watching.

## 5. Bugs & Stability

Ranked by severity (all open, no fix PRs exist for any):

| Severity | Issue | Impact |
|---|---|---|
| **Critical** | [#8180](https://github.com/nearai/ironclaw/issues/8180) — default `global_auto_approve` short-circuits profile gate | On default/fresh deployments, per-profile approval policies are silently bypassed → unauthorized actions allowed without approval. Fail-open default. |
| **Critical** | [#8181](https://github.com/nearai/ironclaw/issues/8181) — non-POSIX quoting desyncs shell segmenter | Shell guard parses a command as 1 segment and returns `None` (allow), while `/bin/sh` executes multiple segments → command-injection / guard-bypass vector (e.g., `echo '\'; cat ~/.ssh/id_rsa`). |
| **High** | [#8179](https://github.com/nearai/ironclaw/issues/8179) — consent enforced only via model-controlled `input.confirmed` | A tool with `ReadFilesystem`/`WriteFilesystem`/`Network`/`ExternalWrite` effects can proceed on a model-supplied boolean, defeating `PermissionMode::Ask`. |

**Stability assessment:** All three are **fail-open / guard-bypass** classes rather than crashes, making them more dangerous than typical regressions: they silently permit operations that policy intends to block. No regressions or crashes were reported today. Fixes: **none linked**.

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed in this window. Implicit roadmap signals from the issue set:

- **Parser hardening:** Adopting a POSIX-conformant shell tokenizer (or delegating to `/bin/sh` semantics) for `split_shell_segments`/`redirect_targets` is a likely near-term hardening item.
- **Fail-closed approval defaults:** Reworking `global_auto_approve` semantics so `None` ≠ `true`, and ensuring `ApprovalPolicy`/`profile_gate` are evaluated before any auto-approve short-circuit.
- **Server-side consent attestation:** Replacing model-controlled `input.confirmed` with a host-verified consent signal for `PermissionMode::Ask` tools.

Prediction: if maintainers respond, expect a **security-hardening patch series** (guard + approvals + consent) rather than feature work — these three issues share a single root theme and would naturally be fixed together.

## 7. User Feedback Summary

- **Pain points (inferred):** The reporter is demonstrating that IronClaw's security controls can be defeated through default configurations and untrusted inputs. Concrete, reproducible exploits are provided (sensitive command/redirect after a trailing-backslash single-quoted string; default-config approval bypass; model-controlled consent flag), indicating a user who has actually deployed and audited the runtime rather than a casual observer.
- **Satisfaction/dissatisfaction:** No positive feedback in this window. The zero-comment, zero-reaction state on three fail-open security issues suggests either a small triage window or **dissatisfaction risk from unacknowledged reports** — a pattern that can erode trust in a security-sensitive agent runtime.
- **Use cases implied:** SSH key exfiltration attempts (`cat ~/.ssh/id_rsa`), persistence via `authorized_keys` redirection, and tool-level consent flows — i.e., real-world adversarial scenarios against a personal AI assistant with shell and filesystem access.

## 8. Backlog Watch

These are the items most in need of maintainer attention (all open, all unanswered):

1. **[#8181](https://github.com/nearai/ironclaw/issues/8181)** — shell guard bypass via non-POSIX quoting. *Oldest of the three (created 2026-12-14), still 0 comments after ~4 days.*
2. **[#8180](https://github.com/nearai/ironclaw/issues/8180)** — default auto-approve bypasses profile approval policy. *Fail-open default; high blast radius on fresh deployments.*
3. **[#8179](https://github.com/nearai/ironclaw/issues/8179)** — model-controlled consent for a mutating/egress tool. *Architectural; may need design discussion before a fix.*

**Watch recommendation:** All three should be triaged into a single security milestone. The lack of any maintainer comment, label, or linked PR across a 4-day window on fail-open vulnerabilities is the most notable signal in this digest and the primary risk to project health.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-18

## 1. Today's Overview

QwenPaw shows **high-velocity community activity with a concerning merge bottleneck**. In the last 24 hours, 26 issues were updated (19 open, 7 closed) and 32 pull requests saw activity — but **zero PRs were merged or closed**, leaving all 32 in open state. This creates a growing review backlog across a wide range of scopes, from `size/S` fixes to `size/XXXL` features. The issue tracker is dominated by **context management and stability bugs** (compaction failures, MCP connection drops, platform-specific crashes), suggesting the 2.3.x line has real-world reliability gaps despite active feature development. No new release was published today.

---

## 2. Releases

**None.** No new releases in the last 24 hours. Users are currently running 2.3.0 / 2.3.1 / 2.3.1-beta.3, with several regressions reported specifically against 2.3.1.

---

## 3. Project Progress

**No PRs were merged or closed today** — a notable stagnation given 32 active PRs. Progress is visible only through *issue closures* (7 closed), indicating fixes or resolutions landed via other channels:

- **[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)** [CLOSED] — Desktop composer text-resubmission regression (v2.3.1-beta.3).
- **[#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)** [CLOSED] — Tool-result re-truncation skipping part of a line (fix PR **[#9149](https://github.com/agentscope-ai/QwenPaw/pull/9149)** is still open).
- **[#6966](https://github.com/agentscope-ai/QwenPaw/issues/6966)** [CLOSED] — Telegram `/new` failing to rotate session ID, causing unbounded context growth.
- **[#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976)** [CLOSED] — Request for an official mobile app.
- **[#5168](https://github.com/agentscope-ai/QwenPaw/issues/5168)** [CLOSED] — Zalo Bot channel request.
- **[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817)** [CLOSED] — Web UI/UX overhaul request.
- **[#9315](https://github.com/agentscope-ai/QwenPaw/issues/9315)** [CLOSED] — Intermittent stale-text-in-composer bug.

**Advancing features (open PRs, unmerged):** local model management (llama.cpp/MLX + auto-update, stacked PRs [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)/[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)/[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)), pluggable session storage ([#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)), in-chat harness switching ([#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)), and background task lifecycle ([#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207)).

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|------|------|----------|--------|
| 1 | **[#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)** — Context compaction cannot fit active request (252,565 > 251,904 tokens) | 6 | Core context engine failure |
| 2 | **[#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)** — Desktop composer retention regression | 5 | Desktop UX regression |
| 3 | **[#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)** — Plugin-based external memory (e.g., hindsight) | 4 | Extensibility demand |
| 4 | **[#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310)** — MCP stdio first-connection timeout permanently disables client | 3 | MCP reliability |
| 5 | **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — CJK context undercount → 3.49M-token session | 3 | Token accounting defect |
| 6 | **[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)** — Isolate harness files into `.qwenpaw/` | 3 | Repo hygiene |

**Underlying needs:** The hottest threads all revolve around **context/state management robustness** (#8312, #9295, #6966-closed) and **integrator extensibility** (#4439, #9070). Users running long-lived, production-like deployments are hitting unbounded context growth and silent tool-injection failures — these are trust-eroding reliability issues, not cosmetic ones.

---

## 5. Bugs & Stability

**Critical**

- **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — Context accounting undercounts CJK-heavy prompts 5–7×; observed a **42-message session ballooning to 3.49M tokens (13× the 262K window)**, causing 68 consecutive request failures. Fix for media reclamation (#7965) is present but ineffective because the compaction *trigger* is itself underestimated. **No fix PR yet.**
- **[#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336)** — **2.3.1 regression:** workspaces on macOS exFAT volumes fail to start (`transcript_store` → "attempt to write a readonly database"). Regression from 2.3.0.post1. **No fix PR yet.**
- **[#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)** — Context compaction cannot fit the active request even with a 251K-token window; task interrupted. **No fix PR yet.**

**High**

- **[#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310)** — MCP stdio driver: a single first-connection timeout **permanently disables the client** for the session; no auto-retry/self-heal. **No fix PR yet.**
- **[#9329](https://github.com/agentscope-ai/QwenPaw/issues/9329)** — Model fallback not triggered when ChatGPT Subscription sharing limit is hit. Related PR **[#8788](https://github.com/agentscope-ai/QwenPaw/pull/8788)** referenced.
- **[#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327)** — Relay node WSS endpoint returns HTTP 503 after valid ticket + DPoP verification; node stuck offline.

**Medium**

- **[#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335)** — Windows `ChatManager.get_or_create_chat()` intermittent `PermissionError(13)` from bare `os.replace()` on `chats.json`.
- **[#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)** — ChatGPT subscription provider gets **0% prompt cache hits** (missing stable `session-id` header). **Fix PR open: [#9333](https://github.com/agentscope-ai/QwenPaw/pull/9333).**
- **[#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320)** — `qwenpaw update` hard-coded 8088 probe gives false positives; uv-created venvs lack pip and fail install.
- **[#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316)** — Hub 2.3.0 console calls `/api/agents/backends`; older runtimes error "Agent 'backends' not found".

**Low (UI/UX)**

- **[#9332](https://github.com/agentscope-ai/QwenPaw/issues/9332)** — MCP tab inconsistent/unfinished UI.
- **[#9331](https://github.com/agentscope-ai/QwenPaw/issues/9331)** — Settings model-picker flickers, blocking selection.
- **[#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330)** — `quoteResponse` overflow (missing `box-sizing: border-box`).
- **[#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314)** — SiliconFlow new API key rejected before connection test, blocking save.
- **[#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)** [CLOSED] — Line-skip in historical re-truncation; **fix PR [#9149](https://github.com/agentscope-ai/QwenPaw/pull/9149) open.**

**Observation:** A clear pattern — **Claude/OpenAI provider integration and long-session context handling are the two largest stability risk areas.**

---

## 6. Feature Requests & Roadmap Signals

| Issue | Request | Likelihood for Next Release |
|-------|---------|-----------------------------|
| **[#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117)** | Enable Responses API `previous_response_id` + `store` for incremental continuation (bandwidth savings on multi-image sessions) | **High** — aligns with active provider work (#9333) |
| **[#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323)** | Skill catalog budgeting, linting, on-demand/tiered loading (89 skills = 22.6k chars injected every turn) | **High** — directly reduces fixed context overhead |
| **[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)** | Isolate harness files under `.qwenpaw/` | **Medium-High** — low-risk UX win, strong community support |
| **[#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)** | Plugin-based external memory (e.g., hindsight) | **Medium** — depends on plugin-system maturity (see PR #9154) |

Feature requests cluster around **context economy** (skills catalog, Responses continuity, external memory) — reinforcing that token efficiency is the top roadmap theme.

---

## 7. User Feedback Summary

**Pain points (highest impact):**

1. **Context/token handling in long sessions** — Users report sessions growing far beyond model windows ([#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295), [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)), especially with CJK content and image-heavy workflows.
2. **Provider integration friction** — Zero cache hits on ChatGPT ([#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)), broken fallback ([#9329](https://github.com/agentscope-ai/QwenPaw/issues/9329)), new-API-key validation ([#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314)), poor cache utilization overall.
3. **UI/UX dissatisfaction** — [#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) is unusually blunt: "UI and UX are quite disastrous," citing inconsistent styling, poor small-screen adaptation, and laggy session switching. Follow-up issues (#9332, #9331, #9330) confirm ongoing polish debt.
4. **Deployment/ops friction** — exFAT workspace failures [#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336), Hub/backends API mismatch [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316), update installer failures [#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320).

**Satisfaction signals:** The existence of a user-built unofficial Android client ([#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976)) and third-party integrations (Zalo, hindsight) shows strong ecosystem engagement despite gaps.

**Net sentiment:** Enthusiastic adoption, but **reliability and polish expectations are outpacing the 2.3.x releases**, particularly for self-hosted and desktop deployments.

---

## 8. Backlog Watch

Items needing maintainer attention — **long-open with unresolved discussion**:

- **[#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439)** — Plugin-based external memory (hindsight). *Open since 2026-05-16; last comment 2026-12-17.* Architecture-level question with no maintainer commitment.
- **[#7871](https://github.com/agentscope-ai/QwenPaw/pull/7871)** — Prevent literal `<<<TRUNCATED>>>` markers from bypassing output truncation. *Open since 2026-09-18.* Security-adjacent truncation bypass; unmerged for ~3 months.
- **[#7926](https://github.com/agentscope-ai/QwenPaw/pull/7926)** — `run_tool_batch` inner calls bypass governance checks (permissions). *Open since 2026-09-22.* **Security-relevant**: batch tool calls skip `check_permissions`.
- **[#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020)** — Add cooldown to model fallback candidates. *Open since 2026-09-29.* Repeated backoff cost on every request.
- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)** — Local model engine (llama.cpp/MLX) + auto-update triad. *Open since 2026-11-09.* Large stacked effort with no merges.

**Recommendation:** Prioritize review of the **three governance/truncation fixes (#7926, #7871, #9149)** — they are small, security- or correctness-relevant, and have been waiting weeks-to-months. The context-compaction cluster (**#8312, #9295** with related open PRs **#9337/#9338**) should be treated as a coordinated release blocker for 2.3.2.

---

*Digest generated from GitHub activity for 2026-12-17/18. All links point to github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-18

## 1. Today's Overview

ZeroClaw shows **very high PR activity** (50 PRs updated in 24h, 42 still open) against a moderate issue flow (23 updated, 15 open), suggesting a healthy but review-bottlenecked contribution pipeline — many large, high-risk PRs are cycling without merging. The dominant themes are **runtime/crate decomposition**, **ZeroCode/WebUI operator UX**, **channel expansion (webapp, WeChat, PWA)**, and a steady stream of **CI/release-tooling hardening** from core contributor JordanTheJet. Eight issues closed today, mostly CI/tooling bugs and small enhancements, but **zero releases** mean the merged work is accumulating toward the next cut (v0.9.2 referenced in issue #13258). Notably, several closed bugs (Gemini tool-arg parsing, MCP notification handling, trace-event drops, Scoop regression) were fixed within 1–2 days of reporting — a positive sign for bug responsiveness. The main health concern is the **large volume of stale, high-risk XL PRs** (`needs-author-action`, `risk:high`) awaiting maintainer decisions.

## 2. Releases

**None.** No new releases in the last 24h. The most recent version referenced in activity is **v0.9.2** (target of pending feature work such as issue #13258 on live agent model switching). No breaking-change or migration notes to report.

## 3. Project Progress

8 PRs were merged/closed and 8 issues closed today. Highlights:

- **MCP streamable-HTTP fix** — issue [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) (notification mistaken for response) closed within a day of being filed.
- **Gemini tool-arg parsing fix** — issue [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) (top-level tool args silently discarded) closed.
- **Release tooling hardening** — Scoop bucket downgrade protection ([#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453)), Docker Publish ref validation ([#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943)), and Cross-Platform Build retry rejection ([#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333)).
- **Runtime cleanup** — uncalled `SessionStore::insert_for_prompt` wrapper removed ([#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321)).
- **Logging robustness** — trace-event drop bug closed ([#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248)); channel plugin polling improvement closed ([#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284)).

**Feature areas advancing in open PRs** (not yet merged): private webapp chat channel MVP + PWA + markdown + retention ([#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313), [#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316), [#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315), [#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)), native Gemini tool calling ([#13279](https://github.com/zeroclaw-labs/zeroclaw/pull/13279)), shared OIDC token refresh ([#13462](https://github.com/zeroclaw-labs/zeroclaw/pull/13462)), and the runtime composition ratchet move ([#13473](https://github.com/zeroclaw-labs/zeroclaw/pull/13473)).

## 4. Community Hot Topics

| Item | Type | Comments | Signal |
|---|---|---|---|
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) — Split `zeroclaw-runtime` into smaller crates | Tracker | 7 | Architectural direction; most-discussed issue |
| [#13414](https://github.com/zeroclaw-labs/zeroclaw/issues/13414) — Adaptive Mission Control layout (4 agents) | Feature | 1 | Operator UX for multi-agent workflows |
| [#13415](https://github.com/zeroclaw-labs/zeroclaw/issues/13415) — AI-generated agent personalities from NL descriptions | Feature | 1 | Onboarding simplification |
| [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) — Simplified agent-first WebUI | Feature | 1 | Non-admin user experience |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) — OIDC refresh grants (ADR-017) | Tracker | 1 | Security/identity roadmap |

**Underlying needs:** The cluster of web/operator-UX issues (#13414/#13415/#13418, all part of parent #13413) signals that **ZeroClaw's UI is perceived as admin-centric** — users want faster multi-agent comparison, natural-language agent setup, and a chat-first workspace. The runtime-split tracker (#12697) and OIDC tracker (#12707) show maintainers are actively managing **scalability and security architecture**, not just features.

**Top PRs by scale/complexity** (all XL, high-risk, awaiting action): [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) (persistent session prompt attachments), [#11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) (cost-limit override), [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258)/[#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) (inter-agent sessions messaging), [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) (OpenAI thinking levels per profile).

## 5. Bugs & Stability

Ranked by severity (open first):

**S2 — Degraded behavior (open):**
- [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) — MCP transient failure at channel startup leaves agent without MCP tools until restart; `/health` falsely green. **No fix PR linked** — notable gap given MCP is a core tool integration.
- [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) — UTF-16LE daily log breaks Markdown memory list. Data-encoding robustness gap.
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) — `piper` TTS provider speaks OpenAI protocol to a non-OpenAI Piper HTTP server. Protocol mismatch; integration is broken out of the box.

**Closed today (fixed):**
- S1: [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) Gemini tool args (workflow blocked) — closed in 1 day.
- S1: [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) Cross-Platform Build retry rejection — closed.
- S2: [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) Scoop downgrade, [#13248](https://github.com/zeroclaw-labs/zeroclaw/issues/13248) dropped trace events, [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) MCP notification parsing.

**Assessment:** Bug turnaround is fast, but #12767 (silent MCP degradation with green health check) is the most concerning open item because it can leave agents silently crippled without operator awareness.

## 6. Feature Requests & Roadmap Signals

**Newly filed today:**
- [#13468](https://github.com/zeroclaw-labs/zeroclaw/issues/13468) — Expandable full Config field explanations in ZeroCode (keyboard-accessible overlay).
- [#13467](https://github.com/zeroclaw-labs/zeroclaw/issues/13467) — Open prompt composer in an external editor.

**Active feature themes:**
- **Multi-agent operator UX** — [#13414](https://github.com/zeroclaw-labs/zeroclaw/issues/13414), [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) (part of #13413).
- **Live configuration changes** — [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) switch models/settings without daemon restart or `SESSION_BUSY`.
- **Reasoning transparency** — [#11743](https://github.com/zeroclaw-labs/zeroclaw/issues/11743) show model thinking in Telegram/Slack drafts (Matrix already supported).
- **Dashboard ergonomics** — [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) copy button for code blocks.

**Prediction for v0.9.2 / next release:** The private webapp chat channel suite (#13313/#13316/#13315/#13330) is maturing in parallel and is the strongest candidate for a marquee feature; **live agent model/settings switching (#13258)** and **native Gemini tool calling (#13279)** are also strong near-term candidates given their PR momentum.

## 7. User Feedback Summary

**Pain points:**
- **Workflow interruption during config changes** — users can't swap a model while an agent streams (#13258, `SESSION_BUSY`); daemon reloads interrupt unrelated agents waiting on tool approval. This is the clearest productivity complaint.
- **UI friction for non-admins** — configuration details are truncated (#13468); composing long prompts in small inline editors is hard (#13467).
- **Third-party platform dependency** — users want a self-hosted, E2EE-friendly web chat instead of relying on Telegram (#13313 rationale). Privacy is an explicit motivation.
- **Silent failures** — MCP tools disappearing without health-check signal (#12767) and trace events being dropped (#13248) erode operator trust.

**Satisfaction signals:** Rapid fix turnaround on freshly filed bugs (multiple 1-day closes) and broad community contribution breadth (channels: WeChat, Signal, WhatsApp, Lark, Mattermost, Matrix, Slack, Telegram, Discord) indicate an engaged ecosystem. Dissatisfaction is concentrated in **operator UX and live-reconfiguration ergonomics**, not core stability.

## 8. Backlog Watch

Long-unanswered, high-impact items needing maintainer attention:

- [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) — Persistent session prompt attachments (created **2026-08-27**, ~4 months old, XL, `risk:high`). Still open and cycling.
- [#11589](https://github.com/zeroclaw-labs/zeroclaw/pull/11589) — Cost-limit operator override (created 2026-10-07, documented-but-dead config). `needs-author-action`.
- [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) — Remove whole-file digest from release workflow test (created 2026-10-17, 3 comments, no action visible).
- [#11839](https://github.com/zeroclaw-labs/zeroclaw/issues/11839) — macOS universal build near 180-min timeout **gates publishing** (created 2026-10-18). Release-blocking risk if left unaddressed.
- [#12258](https://github.com/zeroclaw-labs/zeroclaw/pull/12258) / [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) — Inter-agent session prompting/messaging (created 2026-11-06, XL, `needs-author-action`). Foundational for multi-agent coordination.
- [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) — OIDC refresh grants tracker (created 2026-11-25, `risk:high`, `domain:security`). Security-sensitive, low comment volume.
- [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) — Runtime crate-split tracker (created 2026-11-23, 7 comments). Most-discussed open item; coordination depends on maintainer scheduling.

**Key risk:** #11839 is a **release-gating CI job near timeout** — if it fails on a slow runner, it blocks publishing. Combined with the Scoop downgrade bug just fixed (#13453), release-tooling fragility is a recurring theme worth a dedicated hardening pass.

---

*Overall health: active and productive, with fast bug response and broad feature breadth. Primary bottlenecks are review throughput on large high-risk PRs and operator-UX maturity. No release cadence risk visible short-term, but CI release-gating jobs warrant attention.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*