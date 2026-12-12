# OpenClaw Ecosystem Digest 2026-12-12

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-12 10:58 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-12

## 1. Today's Overview

OpenClaw shows **extremely high activity** with 500 issues and 500 PRs updated in the last 24 hours, plus 3 releases. The issue tracker is heavily skewed toward **open/active items** (398 open vs 102 closed), and there are 317 open PRs against 183 merged/closed — suggesting a growing backlog relative to throughput. The project is clearly stable/mature in scope (multi-channel, multi-agent, plugin ecosystem) but is **carrying significant unresolved stability debt**: the top-commented issues are dominated by P0/P1 resource leaks, startup hangs, and crash-loop regressions. Community engagement is deep but strained — many high-comment issues are recurring regressions (e.g., memory leaks, plugin load timeouts) rather than new features. Release cadence is healthy, but many shipped versions are followed by regression reports within days.

---

## 2. Releases

**3 releases in the window:**

- **v2026.12.10** (stable) — Highlights:
  - GPT-6.3 Astra now recognized by the bundled Codex runtime on ChatGPT subscriptions (#218618).
  - Allows GPT-6.3 Astra to keep reasoning across tool calls.
  
- **v2026.12.12-beta.1** (beta) — Highlights:
  - Knowledge can now learn from **Notion pages** via the "Learn from Notion" scribe (#214877, related #206845).
  - Google AI Ultra subscribers can use **Gemini web search without a separate API key** (existing API keys still supported).
  
- **v2026.12.9** — Large cumulative release: **2,752 commits, 1,745 PRs, 201 credited accounts** in the contribution record.

**Breaking changes / migration notes:** No explicit breaking-change warnings surfaced in the release summaries. However, the v2026.12.1 memory-provenance change (quarantining `MEMORY.md`/`USER.md` as untrusted — see #210881) is behaving as a de-facto migration concern for users and is generating regressions. Users upgrading should review the memory-provenance documentation.

**Links:** [v2026.12.10](https://github.com/openclaw/openclaw/releases), [v2026.12.12-beta.1](https://github.com/openclaw/openclaw/releases), [v2026.12.9](https://github.com/openclaw/openclaw/releases)

---

## 3. Project Progress

**183 PRs merged/closed in the last 24h.** Notable themes in open PRs advancing:

- **iOS client hardening** — A cluster of PRs by @vyctorbrzezowski fixes chat-history correctness during scroll, pagination, and streaming:
  - [#219213](https://github.com/openclaw/openclaw/pull/219213) copy/preview whole reply on scroll
  - [#219193](https://github.com/openclaw/openclaw/pull/219193), [#219191](https://github.com/openclaw/openclaw/pull/219191), [#219194](https://github.com/openclaw/openclaw/pull/219194), [#219209](https://github.com/openclaw/openclaw/pull/219209) — history pagination and dedup fixes
  - [#219211](https://github.com/openclaw/openclaw/pull/219211) Lock Screen Live Activity wrapping
- **Update mechanism reliability** — multiple PRs (#218646, #218737, #218909) fix `openclaw update` for exact-commit and shallow Git installs.
- **Provider/header correctness** — [#219176](https://github.com/openclaw/openclaw/pull/219176) sends configured provider headers for media generation (PixVerse, fal, Google, etc.).
- **Security** — [#218516](https://github.com/openclaw/openclaw/pull/218516) **closed** keeping attach-handoff credentials out of file logs (a live multi-agent token leak).
- **Subagent delivery correctness** — [#218682](https://github.com/openclaw/openclaw/pull/218682) **closed** preventing duplicate subagent results after Gateway restart.
- **MCP in native chats** — [#218733](https://github.com/openclaw/openclaw/pull/218733) exposes configured MCP servers in native Antigravity/ACP turns (root cause traced to `host-tool-loopback.ts`).

Net: steady incremental correctness work, with a strong **mobile-client and update-path** concentration today.

---

## 4. Community Hot Topics

Ranked by comment count:

| Item | Comments | Link |
|---|---|---|
| #160959 Gateway blocks for minutes on large plugins (P0, diamond lobster) | 92 | [#160959](https://github.com/openclaw/openclaw/issues/160959) |
| #91588 Gateway memory leak 350MB → 15.5GB, OOM (P0) | 43 | [#91588](https://github.com/openclaw/openclaw/issues/91588) |
| #159662 `prepared-model-catalog.worker.js` unbounded leak ~4–5 GB/h (P2) | 30 | [#159662](https://github.com/openclaw/openclaw/issues/159662) |
| #187900 `openclaw doctor` hangs indefinitely on Linux (P1) | 29 | [#187900](https://github.com/openclaw/openclaw/issues/187900) |
| #181662 npm update keeps Gateway stopped ~19 min (P2) | 22 | [#181662](https://github.com/openclaw/openclaw/issues/181662) |
| #78308 Channel-mediated approval for MCP tool calls (P2, feature) | 20 | [#78308](https://github.com/openclaw/openclaw/issues/78308) |

**Underlying needs:** The community's dominant concern is **process resource management in the Gateway** — event-loop blocking, memory leaks, and startup/shutdown latency. The second cluster is **security/consent** (MCP approval envelopes, tool-deny enforcement, secrets handling). The third is **harness/backend parity** (Codex vs claude-cli vs native). Users are essentially operating production fleets on a single-user-scale architecture and are hitting its scaling limits.

---

## 5. Bugs & Stability

Ranked by severity (P0/P1 first), with fix-PR status:

**P0 / Crash-loop / Blocker**
- **#160959** — Gateway event loop blocks for minutes on large external plugins (2026.9.6 regression). No fix PR. 92 comments — the top pain point. [#160959](https://github.com/openclaw/openclaw/issues/160959)
- **#91588** — Gateway memory leak 350MB→15.5GB over days, repeated OOM. No fix PR. [#91588](https://github.com/openclaw/openclaw/issues/91588)
- **#209705** — Update to 2026.11.12 times out on Windows (validation pipeline ~65 min > 60 min ceiling). No fix PR. [#209705](https://github.com/openclaw/openclaw/issues/209705)

**P1**
- **#159662** — `prepared-model-catalog.worker.js` unbounded leak (~4–5 GB/h). No fix PR. [#159662](https://github.com/openclaw/openclaw/issues/159662)
- **#187900** — `doctor` hangs indefinitely on Linux (all modes). [#187900](https://github.com/openclaw/openclaw/issues/187900)
- **#181120** — macOS Gateway hangs on worker MessagePort lock. [#181120](https://github.com/openclaw/openclaw/issues/181120)
- **#166894** — Windows restart hangs 30 min–2 h on multi-agent installs. [#166894](https://github.com/openclaw/openclaw/issues/166894)
- **#182476** — Windows `update repair` fails with `OPENCLAW_STATE_LEASE_LOST`. [#182476](https://github.com/openclaw/openclaw/issues/182476)
- **#213571** — Telegram hot channel restart failure restarts whole Gateway. [#213571](https://github.com/openclaw/openclaw/issues/213571)
- **#196512** — Matrix E2EE crypto stores left refused after reload/stop during startup (data loss). [#196512](https://github.com/openclaw/openclaw/issues/196512)
- **#162497** — SQLite worker store capped at 64 → ~64-agent gateways fail every turn. [#162497](https://github.com/openclaw/openclaw/issues/162497)
- **#144809** — claude-cli turns > `RUN_STALE_TAKEOVER_MS` lose entire reply. [#144809](https://github.com/openclaw/openclaw/issues/144809)

**Security**
- **#132303** — `agents.list[].tools.deny` not enforced for claude-cli backend (denied tools stay available). [#132303](https://github.com/openclaw/openclaw/issues/132303)
- **#133296** — Secrets apply routes shared auth-profile refs to agent store. [#133296](https://github.com/openclaw/openclaw/issues/133296)
- **#65624** — Mattermost slash commands default to cleartext callback URLs (CVSS ~7.6/8.6). [#65624](https://github.com/openclaw/openclaw/issues/65624)
- **#134446** — macOS `/usr/bin/security` keychain SecretRef unusable (root-owned command rejected). [#134446](https://github.com/openclaw/openclaw/issues/134446)

**Trend:** Many top issues are **older than 2 months** (some since June/September) and still lack fix PRs — a sign of maintainer bottleneck on the resource-lifecycle and harness-parity subsystems. Fix PRs exist for some (e.g., `#132303`, `#218516` closed) but the graph suggests the backlog is outpacing recovery rate.

---

## 6. Feature Requests & Roadmap Signals

**Most likely to land next (aligned with active work):**
- **Notion knowledge ingest** — shipped in v2026.12.12-beta.1; likely stabilizes into stable. [#214877](https://github.com/openclaw/openclaw/issues/214877)
- **GPT-6.3 Astra / Codex reasoning across tool calls** — just shipped in v2026.12.10; iterative follow-ups expected.
- **Gemini web search via Google AI Ultra subscription** — shipped in beta; likely next stable.

**Pending features with strong signals:**
- **#78308** — Channel-mediated approval for MCP tool calls (consent envelope). 20 comments, diamond-lobster rating, needs security review. **High likelihood of prioritization** given the security cluster. [#78308](https://github.com/openclaw/openclaw/issues/78308)
- **#209747 / #210901 / #210935** — Per-MCP-server taint control, trusted-memory for non-owner/scheduled turns, and owner notification when `USER.md`/`MEMORY.md` is excluded. Multiple related issues suggest a **memory-provenance roadmap theme**. [#209747](https://github.com/openclaw/openclaw/issues/209747), [#210901](https://github.com/openclaw/openclaw/issues/210901), [#210935](https://github.com/openclaw/openclaw/issues/210935)
- **#212013** — Gateway setting for where forwarded phone notifications go. [#212013](https://github.com/openclaw/openclaw/issues/212013)
- **#209231** — Docs drift across multi-PR behavior changes (docs-agent scope limitation). [#209231](https://github.com/openclaw/openclaw/issues/209231)

**Prediction:** The next 1–2 stable releases will emphasize **security hardening (MCP consent, tool-deny enforcement, secrets)** and **memory-provenance UX**, with continued mobile-client polish.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Resource leaks and hangs are the #1 dissatisfaction driver.** Users report running the Gateway for days and watching RSS balloon (15.5GB), forcing repeated OOM restarts. This is not an edge case — it affects single-user installs.
- **Update/restart downtime is a recurring complaint** — 19-minute npm update stalls, 5.5-minute shutdowns, 30 min–2 h Windows hangs. Users explicitly note downtime "grows each release."
- **Startup/plugin-load latency on Windows** — plugin phase regularly consumes 57–60s of a 60s budget (#160485, #159499).
- **Harness/backend inconsistency** — `claude-cli` and Codex backends silently ignore config (`tools.deny`, turn authority) or lose replies, eroding trust for automation users.
- **Security posture** — Cleartext callback URLs, credentials in logs, and root-owned-keychain rejection are denting confidence for operators.

**Use cases:** Multi-agent single-machine deployments (Windows/macOS/Linux), family gateways with non-owner principals, scheduled automation (cron `agentTurn`), channel-heavy setups (Telegram/WhatsApp/Matrix/Mattermost).

**Satisfaction:** High on **feature breadth** (Notion, Gemini, GPT-6.3 Astra, channel support) and **fast release cadence**; low on **operational stability and predictability** for always-on deployments.

---

## 8. Backlog Watch

Long-unanswered important items needing maintainer attention:

| Issue | Age | Why it matters |
|---|---|---|
| [#91588](https://github.com/openclaw/openclaw/issues/91588) Gateway memory leak (P0) | Since Jun 2026 | No fix PR; 43 comments; core stability |
| [#160959](https://github.com/openclaw/openclaw/issues/160959) Gateway blocks on large plugins (P0) | Since Sep 2026 | 92 comments; highest-engagement bug; no fix |
| [#187900](https://github.com/openclaw/openclaw/issues/187900) `doctor` hangs on Linux (P1) | Since Oct 2026 | Blocks diagnostics/recovery entirely |
| [#166894](https://github.com/openclaw/openclaw/issues/166894) Windows restart hang 30 min–2 h (P1) | Since Oct 2026 | No fix PR |
| [#132303](https://github.com/openclaw/openclaw/issues/132303) `tools.deny` not enforced (P1 security) | Since Aug 2026 | Security regression, no fix |
| [#134446](https://github.com/openclaw/openclaw/issues/134446) macOS keychain SecretRef broken (P1) | Since Aug 2026 | Blocks macOS secret management |
| [#162497](https://github.com/openclaw/openclaw/issues/162497) SQLite store cap 64 (P1) | Since Oct 2026 | Hard scale ceiling for ~64 agents |
| [#78308](https://github.com/openclaw/openclaw/issues/78308) MCP consent envelope (P2 feature) | Since May 2026 | 20 comments; awaiting security review |

**PRs needing attention:** Several **closed** PRs in this window (#218516, #218682) resolved genuine leaks/security issues — worth confirming the fixes were merged into main and released. Open PRs like [#218040](https://github.com/openclaw/openclaw/pull/218040) (Vitest 5.1.2) and [#217148](https://github.com/openclaw/openclaw/pull/217148) (XL, delivery status) are waiting on maintainer.

**Health assessment:** The project **ships fast and broadly** but is **carrying an aging P0/P1 backlog with no fix PRs**, concentrated in gateway resource management and harness parity. If these are not addressed, the daily-active-operations user base will continue to see regressions outpace fixes. Recommend prioritizing the P0 leak/blocking triage (#91588, #160959, #187900) in the next release cycle.

---

*Sources: all data from GitHub issue/PR/release metadata for openclaw/openclaw, aggregated 2026-12-12.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Data date: 2026-12-12 | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw**

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape on 2026-12-12 is bifurcating into two camps: **mature, multi-channel generalist platforms** (OpenClaw) carrying heavy operational debt at scale, and a **second tier of focused contenders** (Hermes Agent, ZeroClaw, QwenPaw) competing on desktop UX, architectural consolidation, and self-hosting control. Across all projects, the dominant engineering themes are converging: **memory reliability, credential/identity scoping, MCP integration ergonomics, and resource-lifecycle stability** — indicating the category has moved past "can it work?" into "can it run unattended for weeks?" Territory differentiation is now driven by **deployment surface** (OpenClaw = fleet-grade multi-channel; Hermes = desktop; ZeroClaw = self-hosted security/ops; QwenPaw = CLI/server) rather than raw feature count. Velocity is high everywhere, but **merge throughput and P0/P1 backlog aging** are the emerging differentiators between projects that scale and projects that stall.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | Open / Closed Issues | PRs Updated (24h) | Merged / Closed PRs | Open PRs | Releases (24h) | Health Score* | Phase |
|---|---|---|---|---|---|---|---|---|
| **OpenClaw** | 500 | 398 / 102 | 500 | 183 | 317 | 3 (stable + beta + cumulative) | **6.0 / 10** | Mature, debt-laden |
| **Hermes Agent** | 50 | 42 / 8 | 50 | 6 | 44 | 1 (canary) | **6.5 / 10** | Fix-forward post-redesign |
| **IronClaw** | 0 | — | 0 | 0 | — | 0 | **N/A (dormant)** | Inactive |
| **QwenPaw** | 12 | 11 / 1 | 8 | 0 | 8 | 0 | **5.5 / 10** | Merge-starved beta |
| **ZeroClaw** | 28 | 23 / 5 | 50 | 6 | 44 | 0 | **7.0 / 10** | Architectural consolidation |

\* **Health score** is a composite heuristic (0–10) weighing: merge/close throughput vs. inflow, P0/P1 backlog age, release cadence, security posture, and reviewer responsiveness. It is directional, not absolute — a 7.0 (ZeroClaw) reflects strong forward motion despite review bottleneck; a 6.0 (OpenClaw) reflects high shipping velocity undermined by an aging P0 backlog with no fix PRs.

**Key observations:**
- **OpenClaw operates at 10× the issue/PR volume of any peer** but carries the largest unresolved P0/P1 set.
- **ZeroClaw shows the best inflow/quality balance** — a coordinated, stacked V5 migration and active security work.
- **QwenPaw is the clearest bottleneck case**: high-quality community fix PRs sitting unmerged while XXL/XXXL reviews age ~1 month.
- **Hermes Agent's fixes land fast** (24–72h for desktop regressions) but the Windows core-tool backlog is untouched.
- **IronClaw is dormant** — no activity; treat as inactive for planning purposes.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale and surface area.** OpenClaw is the only project with a mature multi-channel, multi-agent, plugin-ecosystem scope (Telegram, WhatsApp, Matrix, Mattermost, iOS client, native ACP/Antigravity). No peer matches its integration breadth.
- **Release cadence and contribution base.** v2026.12.9 alone logged **2,752 commits, 1,745 PRs, 201 credited accounts** — an order of magnitude beyond any peer's contributor pool.
- **Backend/model coverage.** Fast adoption of GPT-6.3 Astra (Codex reasoning across tool calls), Gemini web search via subscription, and Notion ingest — it leads on frontier-model integration.

**Technical approach differences:**
- OpenClaw runs a **Gateway-centric, multi-agent architecture** designed for single-machine fleets. This is both its strength (unified channel/agent orchestration) and its weakness: the Gateway's event loop and memory model are being pushed past their design envelope (see #91588: 350MB → 15.5GB RSS; #160959: multi-minute event-loop blocking on large plugins).
- Peers are more **modular by design** — ZeroClaw's provider/config registry (V4→V5) and Hermes' desktop/backend split are attempts to avoid the monolithic-Gateway scaling cliff OpenClaw now faces.

**Community size comparison:**
- OpenClaw's engagement dwarfs peers (top issues at 92 and 43 comments vs. peers' 15-comment ceilings). However, **high comment volume on unresolved P0 bugs is a liability signal, not purely a strength** — it indicates a large installed base hitting unfixed production issues.
- Peers (Hermes, ZeroClaw, QwenPaw) show **lower reaction counts (👍 ≈ 0–2)** and smaller comment threads — engineering-heavy, focused contributor bases rather than mass-market user crowds.

**Net position:** OpenClaw is the **category reference implementation** and the most feature-complete, but its competitive moat is eroding on the axis that matters most for always-on deployments: **operational stability and predictability.** If P0 resource-leak/blocking triage is not prioritized, focused competitors will capture the "reliable self-hosted fleet" segment.

---

## 4. Shared Technical Focus Areas

The following requirements emerge independently across multiple projects, signaling **category-level, not project-specific, demand:**

| Cross-Project Requirement | Projects | Specific Needs Observed |
|---|---|---|
| **Memory reliability & provenance** | OpenClaw, ZeroClaw, Hermes | OpenClaw: memory-provenance quarantine regressions, trusted-memory for scheduled turns (#209747/#210901/#210935); ZeroClaw: persistent-memory parity tracker (#8891), silent non-injection of consolidated memories (#13267); Hermes: compaction ordering corruption (#156992). |
| **Credential / identity scoping** | OpenClaw, ZeroClaw | OpenClaw: secrets routed to wrong store (#133296), keychain SecretRef broken (#134446), credentials in logs (#218516); ZeroClaw: write-only WebUI credentials (#12373), scoped credential grants (#12690), device OIDC grant binding (#13286). |
| **MCP integration ergonomics** | OpenClaw, QwenPaw | OpenClaw: MCP consent envelope (#78308), per-server taint control (#209747), MCP in native chats (#218733); QwenPaw: MCP permissions panel "painful" for bulk edits (#9191), MCP error masking (#8875, closed). |
| **Tool-permission enforcement** | OpenClaw, Hermes, ZeroClaw | OpenClaw: `tools.deny` not enforced on claude-cli backend (#132303); Hermes: `approvals.scope=all` opt-in gating PR (#146069, 45 days open); ZeroClaw: sandboxing / per-agent build isolation RFC (#12494). |
| **Resource-lifecycle stability** | OpenClaw, Hermes, QwenPaw | OpenClaw: Gateway memory leaks, event-loop blocking, startup hangs; Hermes: orphaned Windows process trees (#132958); QwenPaw: single orphan DB row → whole-workspace failure (#9215). |
| **Cross-platform correctness (esp. Windows)** | OpenClaw, Hermes | OpenClaw: Windows update timeout, restart hangs (#209705, #166894); Hermes: Windows `write_file` refusal (#126622), ClearType regression (#166363), MSIX update failures (#167580). |
| **Silent-failure elimination** | ZeroClaw, Hermes, QwenPaw | ZeroClaw: "no error, no warning, no log line" recurring complaint (SOPs, Gmail Push, memory); Hermes: plugin memory provider silently disabled after Store update (#168426); QwenPaw: error misclassification masking root cause (#9216). |
| **Config/secret change without restart** | ZeroClaw, OpenClaw | ZeroClaw: live agent-model switching (#13258/#13283); OpenClaw: live config/update reliability work. |

**Takeaway for developers:** If you are building an agent platform in 2026, **memory provenance, scoped credentials, MCP consent, and Windows correctness are table stakes** — every serious project is being forced to solve them.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **Feature focus** | Multi-channel, multi-agent fleet orchestration; frontier-model integration | Desktop-first UX; local + remote agent management; A2A multi-machine | Self-hosted security/ops; provider/config registry; memory parity | CLI/server hardening; MCP + RPC correctness; session storage extensibility |
| **Target users** | Power operators running always-on fleets (family gateways, scheduled automation) | Individual desktop users, developers wanting polished local UX | Security-conscious self-hosters, SIEM/ops, sandboxed dev workflows | CLI/API integrators, RPC/outbound-heavy deployments |
| **Technical architecture** | Monolithic Gateway, multi-channel ingress, plugin ecosystem | Desktop shell + backend split (post-redesign), canary CI pipeline | Modular provider/config registry (V4→V5 migration), daemon-based | Standalone CLI + server, SQLite-backed, beta cycle (2.3.1b3) |
| **Primary weakness** | P0 resource leaks/hangs; aging backlog | Windows core tools; redesign regression surface | Review bottleneck on stacked PRs; aging P1 bugs | Merge throughput; fragility under single-row/error faults |
| **Deployment model** | Single-machine multi-agent fleet | Desktop app (macOS/Windows) + remote agents | Self-hosted daemon, encrypted messaging (SimpleX) | CLI/server, reverse-proxy-capable (pending #8719) |
| **Notable differentiators** | Channel breadth, model freshness, iOS client | Desktop polish velocity, A2A, pet/UX affordances | Security RFCs (Wazuh, scoped grants, OIDC), V5 live model switching | MCP error fidelity, pluggable storage, parallel agent calls |

**Strategic read:** No two projects are converging on the same architecture. OpenClaw bets on **breadth and orchestration**; Hermes on **desktop experience**; ZeroClaw on **security and modularity**; QwenPaw on **CLI/server correctness**. This suggests the category is still pre-consolidation — winners will likely be defined by which **deployment surface** wins developer mindshare, not by feature parity.

---

## 6. Community Momentum & Maturity

**Activity tiers (2026-12-12):**

- **Tier 1 — High-velocity, high-debt: OpenClaw.** 500/500 issue/PR updates, 3 releases, 183 merges. Mature scope, but **inflow (317 open PRs) outpaces throughput** and the P0 backlog is aging (issues from June/September with no fix PR). This is a **scale-strained mature project** — it ships fast but regresses fast.

- **Tier 2 — Focused iteration: ZeroClaw & Hermes Agent.**
  - **ZeroClaw (7.0)** is in **intense architectural consolidation** — a coordinated V5 migration stack (#12448–#12457) gating downstream work, plus active security/identity RFCs. Momentum is high and forward-looking; risk is **review latency on stacked PRs**.
  - **Hermes Agent (6.5)** is in a **fix-forward phase** after its 2026-12-02 desktop redesign became default. Fixes land in 24–72h (impressive responsiveness), but the **non-desktop backlog (Windows, A2A, multi-GPU) is aging**.

- **Tier 3 — Merge-starved: QwenPaw (5.5).** Self-correcting community (fix PRs exist for most active bugs) but **zero merges today** and XXL+ PRs aging ~1 month. Stable scope, **bottlenecked throughput** — the clearest "needs maintainer triage" case.

- **Tier 4 — Dormant: IronClaw.** No activity; not competitive at present.

**Maturity signals:**
- **Stabilizing:** OpenClaw (scope), Hermes (post-redesign), QwenPaw (beta scope).
- **Rapidly iterating / pre-consolidation:** ZeroClaw (v1.0.0 roadmap push), Hermes (desktop).
- **Community quality:** All active projects show **detailed, high-quality bug reports** with reproducibility — an engineering-heavy contributor base, not mass-market. Low reaction counts everywhere confirm focused rather than viral adoption.

---

## 7. Trend Signals (Industry-Level)

Extracted from cross-project community feedback — high value for AI agent developers:

1. **"Always-on" is the new bar, and most architectures aren't ready.** Memory leaks, event-loop blocking, and startup/shutdown latency (OpenClaw P0s) plus process-tree leaks (Hermes) reveal that agent runtimes designed for interactive sessions fail under days-long unattended operation. **Design for resource lifecycle from day one.**

2. **Silent failure is the most corrosive UX problem.** Across ZeroClaw, Hermes, and QwenPaw, users repeatedly cite "no error, no warning, no log line" as the core frustration (dropped Gmail Push, silently disabled memory providers, misclassified errors). **Observability and explicit error fidelity are competitive features, not afterthoughts.**

3. **Memory is the next battleground — and provenance is the hard part.** Multiple projects are simultaneously building memory-provenance/trust models (OpenClaw's MEMORY.md quarantine, ZeroClaw's parity tracker, Hermes' compaction ordering). **Trusted vs. untrusted memory, consolidation observability, and deterministic ordering are unsolved and in demand.**

4. **Consent and scoped credentials are becoming mandatory.** MCP consent envelopes (OpenClaw #78308), tool-deny enforcement (#132303), `approvals.scope=all` (Hermes #146069), and scoped credential grants/OIDC (ZeroClaw) all point to **a market demanding fine-grained, auditable permissioning** as agents gain tool access.

5. **Windows is the neglected platform — and a differentiation opportunity.** Every multi-platform project reports disproportionate Windows breakage (OpenClaw update/restart hangs, Hermes file-tool/ClearType/MSIX failures). **First-class Windows support is an open competitive lane.**

6. **Live reconfiguration without restart is expected.** ZeroClaw's live model switching (#13258) and the general push away from restart-heavy update paths signal that **zero-downtime config changes are becoming a baseline expectation.**

7. **Fragility isolation is a design requirement.** QwenPaw's single orphan DB row taking down an entire workspace (#9215) and OpenClaw's single-plugin event-loop blocking (#160959) show that **per-agent/per-plugin fault isolation** is now a hard architectural requirement, not a nice-to-have.

8. **The category is pre-consolidation.** With four active projects on four distinct architectures and deployment surfaces, **no dominant design pattern has emerged** — a window for new entrants focused on reliability-first, self-hosted, or desktop-native niches.

---

**Bottom line for technical decision-makers:** OpenClaw is the reference platform but is **operationally over-extended**; ZeroClaw and Hermes are the most dynamic near-term competitors in security-ops and desktop respectively; QwenPaw needs maintainer throughput to stay relevant. The category's unresolved problems — **memory provenance, scoped consent, silent-failure elimination, and always-on stability** — define both the risk surface and the opportunity for the next generation of agent platforms.

*Sources: aggregated GitHub issue/PR/release metadata for openclaw/openclaw, nousresearch/hermes-agent, nearai/ironclaw, agentscope-ai/QwenPaw, zeroclaw-labs/zeroclaw, 2026-12-12.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest — 2026-12-12

## 1. Today's Overview

Hermes Agent showed very high activity on 2026-12-12, with 50 issues and 50 PRs updated in the last 24 hours, plus one new canary release (`canary.20261212T065149Z-v1.0.2`). The project's dominant theme remains the **desktop redesign** (tracked in #163051): the vast majority of updated issues and PRs concern regressions, UX gaps, and platform-specific bugs introduced since the redesigned shell became default on 2026-12-02. Maintainer `teknium1` landed or opened a dense cluster of small, targeted desktop fixes today, indicating a coordinated stabilization push. Windows-specific bugs remain an outsized share of the bug tracker (MSIX updates, ClearType, cold-boot, file tools, terminal process trees), suggesting platform health is the biggest risk area. Overall the project is in an active "fix-forward" phase after a major UI change, with healthy responsiveness but a large regression surface still open.

---

## 2. Releases

**New release: `canary.20261212T065149Z-v1.0.2`** (canary channel, released December 12, 2026)

- Hermes Agent `v1.0.2+canary.20261212T065149Z`.
- Ships **Hermes Desktop** builds, including at least a macOS Apple Silicon DMG (download table is truncated in the provided data, so full OS/arch coverage is unverified).
- This is a **canary** build, not a stable release — expect it to track ongoing desktop-redesign fixes (see Section 3).
- No breaking-change or migration notes are included in the release body provided. The release notes are essentially build metadata + download links rather than a changelog.

**Assessment:** Low information value; the release appears to be a routine canary cut of the continuous builds pipeline rather than a milestone. No action required for stable-channel users.

---

## 3. Project Progress

6 PRs were merged/closed in the last 24h. The closed PRs cluster tightly around **desktop redesign regressions**, and the just-merged set maps directly onto several user-reported bugs:

| PR | Status | What it fixes | Related issue |
|---|---|---|---|
| [#168619](https://github.com/NousResearch/hermes-agent/pull/168619) | CLOSED | Mobile voice notes now play in Desktop (player under bubble; raw `MEDIA:` path line and duplicate file link removed) | #167008 |
| [#168617](https://github.com/NousResearch/hermes-agent/pull/168617) | CLOSED | Simple-mode agent chip docks in the top bar after navigation (Library → Chats) instead of floating in the transcript | #168433 |
| [#168616](https://github.com/NousResearch/hermes-agent/pull/168616) | CLOSED | Dictation waveform now spans the full strip lane at any composer width (bar count follows lane width, min 76) | #167878 |
| [#168615](https://github.com/NousResearch/hermes-agent/pull/168615) | CLOSED | Composer hint stays down through an IME commit (no one-frame re-mount for CJK input) | #168319 |
| [#168611](https://github.com/NousResearch/hermes-agent/pull/168611) | CLOSED | New agent photo survives reloads instead of reverting to a stale browser-storage copy | #168149 (roster avatar) |
| [#158698](https://github.com/NousResearch/hermes-agent/pull/158698) | CLOSED | Suppresses CSS transitions on hidden/switching panes, eliminating the 1–2s (INP ~1141ms) keep-alive session-switch freeze | #158689 |

**Net progress:** Desktop polish is advancing quickly — the maintainer is closing user-visible regressions within roughly 24–72 hours of a confirmed report. The performance fix in #158698 is the most substantive (a deterministic multi-second UI freeze eliminated).

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[#126622 — Windows `write_file` permanently refuses](https://github.com/NousResearch/hermes-agent/issues/126622)** (15 comments, open since Sep 28) — `stat()`/`fstat()` `st_ctime_ns` source mismatch in `_file_version`; breaks writes platform-wide on Windows NTFS. *Underlying need:* cross-platform correctness of the file-versioning guard. Long-lived and still open → **backlog risk.**

2. **[#163051 — Desktop redesign tracker](https://github.com/NousResearch/hermes-agent/issues/163051)** (13 comments, 2 👍) — umbrella issue for bugs/UX regressions since #152168. *Underlying need:* a single coordination point and burn-down for the redesign fallout.

3. **[#156992 — Compaction summary row timestamp/display_order disagree](https://github.com/NousResearch/hermes-agent/issues/156992)** (10 comments, open since Nov 17) — P1, session-compression correctness: compaction row is stamped at compaction time but ordered ahead of the verbatim tail. *Underlying need:* deterministic transcript ordering for long sessions.

4. **[#78007 — A2A long tasks can never complete](https://github.com/NousResearch/hermes-agent/issues/78007)** (8 comments, open since Aug 3) — client timeout 120s < server reply window 300s, and raw-URL calls can't raise it. *Underlying need:* configurable cross-agent task deadlines.

5. **[#148846 — Desktop queued prompts lose Edit/Steer](https://github.com/NousResearch/hermes-agent/issues/148846)** (7 comments, 1 👍) — gateway serves no queued-row controls. *Underlying need:* parity between Desktop queue UI and backend capabilities.

**Analysis:** The community's attention is overwhelmingly on (a) desktop redesign regressions and (b) long-running cross-cutting correctness bugs (Windows file IO, session compression, A2A timeouts). The comment volumes are modest (max 15), suggesting a focused, engineering-heavy user base rather than a mass-market crowd.

---

## 5. Bugs & Stability

Ranked by severity and impact, with fix status:

**P1**
- **[#156992 — Compaction timestamp/display_order mismatch](https://github.com/NousResearch/hermes-agent/issues/156992)** — corrupts intra-session ordering perception; affects every post-compaction window. **No linked fix PR visible.**

**P2 — Windows platform cluster (highest concentration of risk)**
- **[#126622 — `write_file` permanently refuses on Windows](https://github.com/NousResearch/hermes-agent/issues/126622)** — core tool unusable after a full read; 15 comments, no fix PR.
- **[#132958 — `terminal` timeout leaves process tree running on Windows](https://github.com/NousResearch/hermes-agent/issues/132958)** — orphaned processes after timeout; no fix PR.
- **[#161692 — Desktop cold-boot launch ~always fails at 75s deadline](https://github.com/NousResearch/hermes-agent/issues/161692)** — CPU-progress heuristic can't see an I/O-bound reconcile; retry succeeds. Platform-wide first-run failure.
- **[#167580 — MSIX update teardown leaves detached gateway → `ERROR_PACKAGES_IN_USE`](https://github.com/NousResearch/hermes-agent/issues/167580)** — in-app update fails while gateway runs.
- **[#168426 — Store update rotates PM install key → plugin dependency envs never rebuilt](https://github.com/NousResearch/hermes-agent/issues/168426)** — silently disables plugin-backed memory provider after every Store update. **New today.**
- **[#166363 — Redesigned UI loses ClearType (grayscale AA only)](https://github.com/NousResearch/hermes-agent/issues/166363)** — readability regression on Windows.
- **[#166893 — Window Glass invisible in portal shell](https://github.com/NousResearch/hermes-agent/issues/166893)** — opaque layer paints over DWM material. **Fix PR open: [#168639](https://github.com/NousResearch/hermes-agent/pull/168639).**

**P2 — Desktop core**
- **[#148846 — Queued prompts lose Edit/Steer](https://github.com/NousResearch/hermes-agent/issues/148846)**, **[#156032 — Save Image fails for pasted/dropped (`blob:`) images](https://github.com/NousResearch/hermes-agent/issues/156032)**, **[#168326 — Rendered reply vanishes at turn end (hydrate race, variant of #123047)](https://github.com/NousResearch/hermes-agent/issues/168326)**, **[#167403 — New sidebar lost running-session indicator + context-usage readout](https://github.com/NousResearch/hermes-agent/issues/167403)**, **[#166997 — Remote agent activity shows on same-named local card](https://github.com/NousResearch/hermes-agent/issues/166997)**.

**P3 / minor — mostly fixed today:** #167878 (waveform), #168319 (IME placeholder), #168396 (worktree picker discoverability).

**Stability verdict:** Regression inflow is still ahead of fix throughput in absolute terms (42 open/active vs 8 closed), but the fixes landing today are precisely targeted. Windows is the standout weak platform.

---

## 6. Feature Requests & Roadmap Signals

- **[#166715 — Group-chat Stop is icon-only](https://github.com/NousResearch/hermes-agent/issues/166715)** (P3 feature) — add a labelled Stop affordance. **Fix PR open today: [#168618](https://github.com/NousResearch/hermes-agent/pull/168618)** (labelled Stop in every shipped language + Escape stops the room).
- **[#168247 — Advisory Desktop perf lane in release E2E](https://github.com/NousResearch/hermes-agent/pull/168247)** — perf regression testing vs. previous release on same VM. Strong signal the team wants to prevent future perf regressions like #158689.
- **[#146069 — `approvals.scope=all`](https://github.com/NousResearch/hermes-agent/pull/146069)** — opt-in gating of **every** tool call with previews and decision records (default stays `dangerous`). Long-open feature PR; still active — **possible candidate for an upcoming minor/stable release.**
- **[#159097 — plugin-catalog: manina](https://github.com/NousResearch/hermes-agent/pull/159097)** — real iPhone/Android control via Manina CLI. Ecosystem expansion.
- **[#168638 — Pet avatars in redesign](https://github.com/NousResearch/hermes-agent/pull/168638)** (feature restored) / [#163129](https://github.com/NousResearch/hermes-agent/issues/163129) — pet picking was dropped in the new picker; **fix PR open.**
- **[#168635 — Settings Back arrow](https://github.com/NousResearch/hermes-agent/pull/168635)** — navigation affordance gap in redesigned Settings.
- **[#168637 — Terminal pane from chat bar View menu on phone](https://github.com/NousResearch/hermes-agent/pull/168637)** — mobile discoverability.

**Prediction for next version:** The next stable likely bundles (a) the desktop redesign burn-down (glass/ClearType, pets, Stop label, Settings back, sidebar metadata, Remote session history), (b) the perf-lane test infra, and possibly (c) `approvals.scope=all` if review completes. Nothing points to a breaking-change release; all signals are additive/patch-level.

---

## 7. User Feedback Summary

**Pain points (recurring themes):**
- **The redesign "took things away."** Classic-shell affordances disappeared rather than degraded: running-session indicator + context-usage readout (#167403), session metadata counts (#165042, closed), queued-prompt Edit/Steer (#148846), pet avatars (#163129), New Worktree / base-branch discoverability (#168396). Several reporters explicitly frame these as "the state exists, the presentation lost it."
- **Visual quality regressions on Windows:** ClearType/subpixel AA replaced by grayscale AA (#166363); Window Glass broken in portal shell (#166893).
- **Cross-platform reliability:** Windows `write_file` refusal (#126622) and orphaned terminal processes (#132958) are long-standing, high-friction issues for Windows users (15 and 8 comments respectively).
- **Silent failures:** plugin memory provider silently unavailable after Store update (#168426); remote activity attributed to local same-named agent (#166997); rendered replies vanishing at turn end (#168326) — these erode trust because the user gets no error.

**Positive signals:** Multiple user reports were closed same-day or next-day (#168149, #168319, #167008, #158689), and the maintainer's fix PRs directly reference user issues — responsiveness is visibly good, and reaction counts (only a few 👍 across the board) suggest a small but engaged base rather than mass dissatisfaction.

**Satisfaction overall:** Mixed-to-improving. Users are frustrated by the redesign regressions but appear willing to file detailed, high-quality reports — a sign of investment in the product.

---

## 8. Backlog Watch

Issues/PRs needing maintainer attention, ranked by age × impact:

1. **[#126622 — Windows `write_file` permanently refuses](https://github.com/NousResearch/hermes-agent/issues/126622)** — open **75 days**, 15 comments, no fix PR, blocks a core tool on an entire OS. **Top priority.**
2. **[#78007 — A2A long tasks can never complete](https://github.com/NousResearch/hermes-agent/issues/78007)** — open **131 days**, 8 comments; makes a headline feature (multi-machine A2A) unusable for >2min tasks. Needs a config surface for the client timeout.
3. **[#132958 — `terminal` timeout leaves process tree on Windows](https://github.com/NousResearch/hermes-agent/issues/132958)** — open **69 days**; resource-leak / safety concern, no fix.
4. **[#118418 — Multi-GPU "FULL" VRAM detection for local runtime](https://github.com/NousResearch/hermes-agent/issues/118418)** — open **82 days**, 5 comments; 2×24GB reported as 24GB, context setting ignored. Local-model users are a growing cohort and this is a hard blocker.
5. **[#156992 — Compaction ordering (P1)](https://github.com/NousResearch/hermes-agent/issues/156992)** — open since Nov 17, 10 comments, still no fix PR despite P1 label.
6. **[#146069 — `approvals.scope=all` PR](https://github.com/NousResearch/hermes-agent/pull/146069)** — open **45 days**; substantial security-relevant feature with no merge decision, risking bit-rot against a fast-moving tree.

**Maintainer load note:** With 42 open/active issues and 44 open PRs versus 8 closes and 6 merges, inflow clearly exceeds outflow today. The desktop cluster is being handled promptly, but the *non-desktop* backlog (Windows core tools, A2A, multi-GPU, approvals) is aging — those are the items most likely to need explicit triage in the next sprint.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-12

## 1. Today's Overview

QwenPaw shows **high issue-triage activity but zero merge throughput** today: 12 issues were updated (11 open, only 1 closed) and 8 PRs remain open with **no merges or releases**. The issue mix is dominated by a cluster of CLI/server correctness bugs (ports, host resolution, URL construction, error classification) filed by the same reporter (`yaozy2020`), suggesting a focused hardening pass on the standalone CLI and RPC/outbound layers. A previously reported MCP session-teardown bug (#8875) was closed, and fix PRs exist for several active bugs (#9217, #9210, #9214, #9212), indicating the community is self-correcting faster than maintainers are merging. Overall health is **stable but merge-starved** — a large review backlog (including XXL/XXXL PRs open since November) is the main risk signal.

## 2. Releases

**No new releases in the last 24 hours.** The most recent activity references `2.3.1b3` (main at `daf4fbcc6`), indicating the project is in a beta cycle. No changelog, breaking changes, or migration notes to report.

## 3. Project Progress

**No PRs were merged or closed today** (0 merged/closed out of 8 updated). However, one issue was resolved:

- **#8875 [CLOSED]** — MCP `streamable_http` client masked server 4xx errors as "not connected" and tore down the session. Closed after ~3 weeks; misleading error handling for legacy-handshake MCP servers is now resolved.
  https://github.com/agentscope-ai/QwenPaw/issues/8875

Feature work in flight (unmerged): pluggable session storage (#9154, XXL), runtime base-path deployment (#8719, XXXL), and parallel foreground delegation docs (#9213).

## 4. Community Hot Topics

Activity is thin on reactions (all 👍 = 0), so ranking is by comment count:

1. **#9134 [OPEN] Multiple Chat Agents** (3 comments) — Request for parallel `chat_agents` tool calls without sequential waiting.
   https://github.com/agentscope-ai/QwenPaw/issues/9134
2. **#9219, #9215, #9191, #6831, #8875** (2 comments each) — WebSocket upgrade HTTP 500, workspace startup failure from orphan DB rows, MCP tools UX, macOS Whisper/ffmpeg, MCP error masking.
   https://github.com/agentscope-ai/QwenPaw/issues/9219 · https://github.com/agentscope-ai/QwenPaw/issues/9215 · https://github.com/agentscope-ai/QwenPaw/issues/9191

**Underlying needs:** (a) users want genuine multi-agent parallelism, not just orchestration; (b) MCP integration ergonomics (permissions UI, error fidelity) are a recurring friction point; (c) resilience — a single bad DB row or 4xx response should not cascade into total workspace/session failure.

## 5. Bugs & Stability

Ranked by severity (today's reports unless noted):

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **Critical** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | One orphan row in `transcript_catalog.db` → **entire workspace fails to start**, all requests return HTTP 500 | No |
| **Critical** | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | `OUTBOUND_TARGET_UNKNOWN` downgraded to `INTERNAL_ERROR`; permanent failures retried forever, parked messages unreplayable | **Yes — #9217** |
| **High** | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | SDK channel WebSocket upgrade → HTTP 500 (duplicate `Date` header from worker + Uvicorn) | No |
| **High** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | `app --port 0` leaves Relay target at port 0 and channel ingress hostless | No |
| **High** | [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | Host recorded as `::1` builds invalid API URL; agent tools fail before request | No |
| **High** | [#9209](https://github.com/agentscope-ai/QwenPaw/issues/9209) | STRATA context-overflow 400 unclassified → Scroll recovery never runs | **Yes — #9210** |
| **Medium** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | Inline `qwenpaw chats create` → HTTP 422 (empty chat ID sent) | No |
| **Medium** | [#9221](https://github.com/agentscope-ai/QwenPaw/issues/9221) | Mocked Hub CLI test leaks fake API endpoint into pytest process/workspace | No |
| **Medium** | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831, opened 2026-08-08) | macOS Desktop can't find Homebrew ffmpeg → local Whisper disabled | **Yes — #9212** |

**Pattern:** four bugs (#9219, #9222, #9221, #9220, #9218) share the reporter `yaozy2020` and the same `main` commit — a concentrated CLI/server correctness sweep. The `::1` host and `--port 0` issues suggest IPv6 and dynamic-port binding paths are under-tested.

## 6. Feature Requests & Roadmap Signals

- **#9134 — Multiple Chat Agents (parallel tool calls):** Directly addressed by PR **#9213**, which updates tool descriptions and EN/ZH collaboration skills to emit parallel `chat_with_agent` calls. **Likely to land soon.**
  https://github.com/agentscope-ai/QwenPaw/issues/9134
- **#9191 — MCP Tools & Permissions UX:** Panel auto-closes on every toggle, forcing repeated re-navigation for multi-tool edits. No PR yet; strong candidate for next minor release.
  https://github.com/agentscope-ai/QwenPaw/issues/9191
- **Pluggable session storage (#9154, XXL, under review)** — if merged, signals a roadmap shift toward extensible storage backends beyond SQLite.

## 7. User Feedback Summary

**Pain points:**
- *Fragility:* A single orphan DB row (#9215) or duplicate header (#9219) takes down an entire workspace/session — users expect per-agent isolation.
- *Retry storms:* Permanent outbound delivery failures retry indefinitely (#9216), wasting resources and masking root causes.
- *Configuration friction:* macOS users repeatedly hit Whisper/ffmpeg failures despite correct Homebrew installs (#6831, open since August).
- *MCP UX:* The permissions panel workflow is described as "painful" for bulk edits (#9191).
- *Multi-agent latency:* Users explicitly want parallel, non-blocking agent calls (#9134).

**Satisfaction signal:** Zero 👍 across all items suggests either a small/quiet reporter base or low engagement on feature voting — worth watching.

## 8. Backlog Watch

Longest-open items needing maintainer attention:

1. **#8719 [OPEN, size/XXXL, Under Review]** — Console runtime base-path deployment (fixes #8714). Open since **2026-11-13** (~1 month), last updated today with no merge. Blocks reverse-proxy deployments.
   https://github.com/agentscope-ai/QwenPaw/pull/8719
2. **#6831 [OPEN]** — macOS Homebrew ffmpeg/Whisper detection. Open since **2026-08-08** (~4 months). A fix PR (#9212) now exists — **should be prioritized for merge.**
   https://github.com/agentscope-ai/QwenPaw/issues/6831
3. **#9154 [OPEN, size/XXL, Under Review]** — Pluggable session storage. Open since 2026-12-08; large surface area likely needs sustained review.
   https://github.com/agentscope-ai/QwenPaw/pull/9154

**Maintainer action recommended:** the review queue holds at least two XXL+ PRs and a month-old XXXL PR, while small, ready fix PRs (#9212, #9210, #9217) sit unmerged. Clearing the small fixes first would reduce active bug count and unblock community contributors.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-12

## 1. Today's Overview

ZeroClaw shows **very high development velocity** today, with 28 issues and 50 PRs updated in the last 24 hours. However, the ratio is skewed heavily toward open work: 44 of 50 PRs remain open, and only 6 were merged/closed, while 23 of 28 issues remain active. The dominant theme is a **large, stacked provider/config registry migration (V4 → V5)** led by contributor NiuBlibing, spanning at least 7 interdependent PRs (#12448, #12450, #12452, #12453, #12454, #12455, #12456, #12457), which is likely blocking a wave of related work. Persistent memory, security/identity-access, and agent-model-switching surface repeatedly across issues and PRs, indicating active architectural maturation toward the v1.0.0 roadmap. No new releases were published today.

## 2. Releases

**None.** No new releases in the last 24 hours. The last release referenced in the data is v0.8.5 (mentioned in issue #10828). Note that the v1.0.0 roadmap tracker (#12712) is actively maintained, suggesting a release is being staged but not yet cut.

## 3. Project Progress

Six PRs/issues were merged or closed in the last 24h:

- **[CLOSED] #9779** — `[sop] sops_dir` documented default was not honored by the daemon, causing SOPs to silently never load. Fixed after ~4 months open (11 comments). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/9779)
- **[CLOSED] #13116** — `glob_search` skipped its absolute-pattern gate for `~/…` and `C:\…` patterns (S2 degraded behavior). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)
- **[CLOSED] #13244** — `install.sh --dry-run` accepted unknown features with `--preset full` (S3 minor). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13244)
- **[CLOSED] #11489** — ZeroCode Config field labels and full descriptions improved (P2). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11489)
- **[CLOSED] #11487** — ZeroCode Config now confirms consequential Delete/Reset actions (P2). [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11487)

**Feature advancement (open but progressed):** The V5 config/provider-registry stack advanced with new commits today, and PR #13283 (feat(config)!: migrate to V5 and switch agent models between turns) was opened as a **breaking-change** integration PR. PR #13285 (plugin polling) and PR #13286 (device OIDC grant binding) were also opened today.

## 4. Community Hot Topics

Ranked by comment count:

1. **[#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891)** — *[Tracker] Persistent memory: curation, relevance, operability planes to parity* — **15 comments**, open since July, updated yesterday. The most-discussed item. Signals memory subsystem maturity is a top community concern.
2. **[#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779)** — SOP default-dir bug — **11 comments**, now closed.
3. **[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)** — *Stopping agent mid-work erases tool calls and thinking from context* — **9 comments**, P1, open since July. A serious UX/runtime defect.
4. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — *[Tracker] Roadmap to v1.0.0* — **8 comments**, 1 👍. The canonical planning thread.
5. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — RFC: Remote Files tool with host integration + scoped credentials — **7 comments**.
6. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — Write-only WebUI credential management / scoped secret references — **7 comments**.

**Underlying needs:** The community is coalescing around three themes — (a) **memory reliability** (parity with mature peers), (b) **security/credential scoping** (write-only secrets, scoped grants, OIDC, sandboxing), and (c) **operability** (live config changes, plugin responsiveness). The high comment counts on trackers vs. individual bugs suggest a mature contributor base coordinating multi-PR rollouts.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| S1 (workflow blocked) | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) — stopping agent mid-work erases context (tool calls + thinking) | Open, P1 | No |
| S2 (degraded) | [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) — with default `embedding_provider="none"`, per-turn memory injection never returns consolidated/saved memories | Open (new 12/11) | No |
| S3 (minor) | [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828) — `openai-codex --device-code` uses obsolete endpoint, returns 404 | Open, P1 | No |
| S3 (minor) | [#13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246) — resetting session while title request pending stores old topic (on unmerged #13174) | Open | No |
| P1 | [#9661](https://github.com/zeroclaw-labs/zeroclaw/issues/9661) — Gmail Push notifications acknowledged while messages dropped | Open, accepted | No |
| Security | [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) — unmaintained `chrono`/`chrono-tz` (RUSTSEC-2026-0543/0555) | Open | No |

**Notable:** #13267 is a freshly filed, high-impact memory bug (consolidated memories silently not injected under the default keyword-only recall path) — likely to gain traction given the memory tracker's activity. No fix PRs are open for the top-severity items yet.

## 6. Feature Requests & Roadmap Signals

Active feature requests and RFCs:

- **[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)** — Change an agent's model without reloading the daemon (v0.10). Backed by PR #13283 and docs PRs #13261/#13282 — **almost certainly landing in v0.10**.
- **[#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284)** / PR [#13285](https://github.com/zeroclaw-labs/zeroclaw/pull/13285) — Poll a channel plugin when its HTTP request is answered. Opened today with a matching PR — **fast-track candidate**.
- **[#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)** — OpenAI-compatible images endpoint for `image_gen` (incl. self-hosted).
- **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — Remote Files tool with scoped credential grants (RFC).
- **[#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)** — Wazuh investigation tool with sanitized evidence.
- **[#12494](https://github.com/zeroclaw-labs/zeroclaw/issues/12494)** — RFC: Per-agent isolated development build runner (security).
- **[#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) / [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269)** — `/ws/chat` memory consolidation opt-out + observability (turn_id, stored keys).

**Prediction:** The strongest v0.10 signals are **live model switching** (#13258/#13283), **plugin polling responsiveness** (#13284), and **WebSocket memory consolidation controls** (#13268/#13269) — all filed by maintainers/active contributors within the last two days.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Runtime state loss** — Stopping an agent mid-turn discards tool calls and reasoning (#8794), a workflow-blocking frustration.
- **Silent failures** — SOPs never loading with no warning (#9779), dropped Gmail Push notifications (#9661), and memory consolidation silently not injecting (#13267). Multiple users flag "no error, no warning, no log line" as the core problem.
- **Stale/broken integrations** — `openai-codex --device-code` 404 (#10828).
- **Config UX friction** — Long field paths, clipped arrays, truncated descriptions in ZeroCode (#11489, now fixed); accidental destructive actions without confirmation (#11487, now fixed).

**Use cases:** Self-hosted image generation (#13217), SIEM/security investigation (Wazuh, #12447), remote file operations with scoped credentials (#12690), encrypted messaging via SimpleX (PR #12316), and multi-agent development sandboxing (#12494).

**Satisfaction signals:** Trackers with sustained multi-month commenting (#8891, #12712) show an engaged, committed community. Rapid closure of config-UX issues (#11487, #11489) suggests maintainers are responsive to polish requests.

## 8. Backlog Watch

Long-open items needing maintainer attention:

- **[#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)** — Open since **2026-07-07** (~5 months), S1, P1, 9 comments, no fix PR. The oldest high-severity open bug.
- **[#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828)** — Open since **2026-09-13** (~3 months), P1 device-auth 404, only 3 comments. Blocking Codex users.
- **[#9661](https://github.com/zeroclaw-labs/zeroclaw/issues/9661)** — Open since **2026-08-02** (~4 months), P1 Gmail Push drop, accepted but stalled at 2 comments.
- **[#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891)** — Memory parity tracker, open since **2026-07-09**; 7 named open items (4 issues, 3 PRs) still unresolved.
- **Stacked PR chain #12448–#12457** (NiuBlibing) — Largest open PR cluster, some tagged `needs-maintainer-review` / `needs-author-action`. This stack gates the V5 migration and multiple downstream PRs; **review latency here is the primary throughput risk** to the project's near-term roadmap.
- **[#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)** — Security: unmaintained `chrono`/`chrono-tz` with no safe upgrade. Open since 2026-11-17; a dependency-policy decision is pending.

---

**Health assessment:** ZeroClaw is in an **intense architectural-consolidation phase** — high PR volume, a large coordinated V5 stack, and active security/identity work, all pointing toward a v1.0.0 push. The main risk is **review bottleneck**: a majority of PRs are open and inter-stacked, while several P1 bugs (notably #8794) have sat unfixed for months. No stability regressions were introduced today, but the default-path memory bug (#13267) warrants prompt attention.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*