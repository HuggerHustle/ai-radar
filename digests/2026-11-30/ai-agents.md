# OpenClaw Ecosystem Digest 2026-11-30

> Issues: 406 | PRs: 500 | Projects covered: 5 | Generated: 2026-11-30 02:37 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-11-30

## 1. Today's Overview

OpenClaw remains in a **high-velocity, high-tension development state**. Over the last 24 hours, the project saw **406 issue updates** (216 active/open, 190 closed) and **500 PR updates** (212 open, 288 merged/closed) — an extraordinary throughput that indicates both aggressive maintenance and a busy contributor base. Two releases landed: the stable **v2026.11.12** (122 commits, 89 PRs, 38 contributors) and the beta **v2026.12.1-beta.2**, which notably ships an email-trigger authentication hardening fix and improved oversized tool-result recovery. However, the issue tracker is dominated by **P0/P1 stability and data-integrity reports** — SQLite WAL corruption, crash-loops, gateway hangs, and session-state losses — suggesting the project is paying a significant reliability tax as it scales. The release cadence is strong, but the ratio of severe regressions to releases indicates the team is firefighting as much as shipping.

---

## 2. Releases

### v2026.11.12 (stable)
- Published with **122 commits, 89 PRs, 38 contributors** — a large rollup release.
- Release notes mirror the changelog; full details at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/202).
- No explicit breaking changes or migration notes were included in the provided data. **Recommendation:** users on 2026.11.x should review the release notes carefully before upgrading, given the volume of update-path and Doctor-related bugs currently open (see §5).

### v2026.12.1-beta.2
Highlights:
- **Email triggers now require the authenticated sender mailbox to match the allowlisted address** (#206758, thanks @daniel-lxs) — a security-hardening change that may break existing configurations where the sending identity differs from the allowlisted address. **Migration note:** operators using email triggers should verify their allowlist matches the actual authenticated sender.
- **Oversized tool results now recover the tail instead of losing truncated details** in the chat transcript (#206880, #201795) — a UX/data-fidelity improvement.

---

## 3. Project Progress

With **288 PRs merged/closed** in 24h, the project advanced on several fronts, though the provided PR sample skews toward open/just-updated items. Notable closed/merged work visible today includes:

- **UI/UX friction fixes (Web UI):** multiple merged PRs improving navigation state — keeping Workboard links on the requested board (#208060), opening matched messages from chat search (#208524), restoring the selected automation after editing (#208487), and fixing Cloud environment repository switching on refresh (#208521).
- **Rate-limit resilience:** PR #208714 (closed) enables continuing a rate-limited turn on a backup model after tools finish — a meaningful reliability improvement for subscription/API-key mixed setups.
- **Gateway robustness:** Telegram Mini App `/dashboard` shadowing regression resolved (#142336, closed).
- **Auth-provider diagnostics:** subagent-completion authority revocation handling and claude-cli session invalidation bugs closed (#166964, #159512).

Overall, the merge volume is healthy, but a large share of throughput is **defensive** — fixing regressions rather than net-new capability.

---

## 4. Community Hot Topics

The most-commented items reveal a community deeply engaged with **update reliability and session integrity**:

1. **[#204775 — Design: prepared-release updates (state, ownership, plan)](https://github.com/openclaw/openclaw/issues/204775)** — 100 comments. The single hottest thread. Tracks the entire update path on `main`: what's landed and what remains. High engagement here signals the community views the update mechanism as a critical, fragile surface.
2. **[#178359 — `doctor --fix --non-interactive` idles 15+ min, never repairs DB](https://github.com/openclaw/openclaw/issues/178359)** — 35 comments, P1. A long-running diagnostic deadlock.
3. **[#191476 — Matrix room stuck on "Plugin matrix consumer is closed"](https://github.com/openclaw/openclaw/issues/191476)** — 18 comments (now closed). Race condition between `image_generate` completion and inbound messages.
4. **[#203442 — Update activation Doctor fails: "Plugin deepseek Doctor source must be prepared"](https://github.com/openclaw/openclaw/issues/203442)** — 17 comments, P1. Post-stop Doctor failure during 2026.11.4 → 2026.11.10-beta.1 activation.

**Underlying need:** The community is concentrated on the **update/activation lifecycle and plugin initialization ordering**. Multiple threads describe the Doctor/plugin-preparation pipeline failing mid-update, which erodes trust in the release process. The high comment counts on update-design topics (#204775) suggest users want a **predictable, observable update contract**.

---

## 5. Bugs & Stability

Ranked by severity. Several **P0 release-blockers** and **data-loss/crash-loop** reports dominate:

| Severity | Issue | Impact | Fix PR? |
|---|---|---|---|
| **P0** | [#207162 — `openclaw.sqlite-wal` inode replaced under live Gateway → B-tree corruption & SIGKILL](https://github.com/openclaw/openclaw/issues/207162) | **Data loss / crash-loop** on Linux ext4 | No fix PR identified |
| **P0** | [#202518 — claude-cli run never closes after `sessions_spawn` + `sessions_yield`](https://github.com/openclaw/openclaw/issues/202518) | Session-state / message-loss | No fix PR identified |
| **P0** | [#203065 — macOS app-owned Gateway stuck on 2026.11.4, credential recovery loop](https://github.com/openclaw/openclaw/issues/203065) | Release-blocker / unusable app | No fix PR identified |
| **P1** | [#166641 — `web_fetch` cold fallback synchronously captures plugins on Gateway main thread → liveness stalls](https://github.com/openclaw/openclaw/issues/166641) | Crash-loop | Linked PR open |
| **P1** | [#190307 — Gateway restart leaves agents "degraded" (admission timeout)](https://github.com/openclaw/openclaw/issues/190307) | Session-state | Needs live repro |
| **P1** | [#169797 — Gateway 2026.9.9/10.1 uses ~2.5× memory of 2026.9.4 on single-CPU host](https://github.com/openclaw/openclaw/issues/169797) | Regression | No fix PR |
| **P1** | [#181662 — npm update keeps Gateway stopped ~19 min during activation](https://github.com/openclaw/openclaw/issues/181662) | Downtime growing each release | No fix PR |
| **P2** | [#207086 — Discord splits raw markdown at 2,000 chars before converting tables](https://github.com/openclaw/openclaw/issues/207086) | UX friction | **Fix-shape clear / queueable** |

**Assessment:** The most alarming signal is the **absence of fix PRs on the P0 data-integrity issues** (#207162, #202518, #203065). SQLite WAL inode replacement causing B-tree corruption is a **production-critical** failure mode. The update-path downtime (#181662) is explicitly described as *growing each release*, which is a systemic concern rather than an isolated bug.

---

## 6. Feature Requests & Roadmap Signals

Active user-requested features, with likelihood of landing soon:

- **[#138990 — Enforceable checkpoints and bounded yields for foreground WebChat runs](https://github.com/openclaw/openclaw/issues/138990)** (14 comments) — runtime checkpoint policy. Likely a **medium-term roadmap** item given the yield/session bugs currently in flight.
- **[#170997 — CJK bigram tokenizer for memory FTS](https://github.com/openclaw/openclaw/issues/170997)** (11 comments, linked PR open) — **high likelihood** of landing; trigram yields 0 matches for 2-char Chinese queries. Clear spec, has a PR.
- **[#184803 — Option to disable spoken task receipt on Talk agent-consult calls](https://github.com/openclaw/openclaw/issues/184803)** — UI/config toggle, low complexity.
- **[#130247 — Cron `--until` / `--max-runs` and cumulative run counter](https://github.com/openclaw/openclaw/issues/130247)** — scheduler lacks end conditions; **strong candidate** for next minor release.
- **[#168624 — Safety-first Android Auto support](https://github.com/openclaw/openclaw/issues/168624)** — explicitly deprioritized by author; unlikely soon.

**Prediction for next releases:** Expect the CJK tokenizer (#170997), cron run-limits (#130247), and several Web UI state-preservation fixes to land next. Checkpoint policy (#138990) and Android Auto remain further out.

---

## 7. User Feedback Summary

**Pain points (high signal):**
- **Update fragility is the dominant complaint.** Users report the Gateway staying stopped for ~19 minutes during activation (#181662), Doctor failing mid-update (#203442), and app-owned services not being replaced (#203065). The design thread #204775 (100 comments) crystallizes this: users want a reliable, transparent update path.
- **Memory/performance regressions** on single-CPU and NAS/Docker hosts (#169797, #187350) make self-hosting expensive — one user reports 58s of startup just scanning the plugin tree.
- **Session integrity** issues (#202518, #190307, #137710) cause dropped completions and "degraded" agents that require full `doctor --fix`.
- **One distressed user** (#205007) reports a perceived total account/device takeover and conflates it with the Go BSD license — likely a security-support request that needs careful, non-alarmist maintainer triage.

**Satisfaction:** Mixed. Contributors are clearly invested (38 contributors on one release; 100-comment design threads), and many UX-friction fixes are shipping. But the **volume of P0/P1 stability reports** and growing update downtime suggest that for production/self-hosted users, reliability is currently the top unmet need.

---

## 8. Backlog Watch

Long-standing or high-impact items needing maintainer attention:

- **[#114067 — `openclaw --help` ~35× slower with a `plugins` key](https://github.com/openclaw/openclaw/issues/114067)** (open since 2026-07-26, 10 comments) — CLI entry-point performance regression affecting every invocation.
- **[#161378 — Severe Gateway/SQLite regression across 2026.8→2026.9; user rolled back to 2026.7.35 LTS](https://github.com/openclaw/openclaw/issues/161378)** — a two-month production struggle; deserves a maintainer response.
- **[#187350 — Plugin metadata snapshot rescans entire tree on startup (58s on NAS/Docker)](https://github.com/openclaw/openclaw/issues/187350)** — needs live repro; significant for container/NAS users.
- **[#124306 — Exec approval card doesn't flag mount-point `rm -rf` targets](https://github.com/openclaw/openclaw/issues/124306)** — **safety-relevant**; only syntactic risks are annotated, not blast radius.
- **[#60398 — Gateway install fails on external APFS home volume](https://github.com/openclaw/openclaw/issues/60398)** — closed as stale, but the macOS external-volume issue may recur; worth a canonical fix note.

**Maintainer recommendation:** Prioritize assigning owners to the **P0 data-integrity issues** (#207162, #202518, #203065) and publish a status on the **update-path design (#204775)** — the community's engagement there shows it is the project's most trust-sensitive surface.

---

*Generated 2026-11-30 from OpenClaw GitHub activity (github.com/openclaw/openclaw). All links point to the corresponding issues/PRs.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Date: 2026-11-30** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is characterized by **high-velocity development paired with a reliability reckoning**. Every active project in this sample is shipping faster than it can harden: OpenClaw processed ~900 issues/PRs in 24 hours while carrying multiple P0 data-integrity blockers; Hermes Agent ships canaries while triaging Windows regressions; ZeroClaw accumulates 44 open PRs with `risk:high` security items aging for weeks. The common maturation pattern is clear — projects have moved past "does the agent work?" and into "does it work *reliably, securely, and at scale*?" The community's loudest signals are no longer feature requests but **update-path trust, session integrity, sandbox/governance enforcement, and multi-profile/fleet deployment**. Meanwhile, enterprise and third-party integration demand (QwenPaw, ZeroClaw) is arriving faster than extension APIs can absorb it.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score |
|---|---|---|---|---|
| **OpenClaw** | 406 updates (216 open / 190 closed) | 500 updates (212 open / 288 merged/closed) | 2 releases: stable v2026.11.12 + beta v2026.12.1-beta.2 | ⚠️ **Strained** — extreme throughput, multiple P0 data-loss bugs with *no fix PR* |
| **Hermes Agent** | 50 (34 open / 16 closed) | 50 (42 open / 8 merged/closed) | 2 canaries (v0.23.5), no stable | 🟡 **Good but strained** — high velocity, Windows regression cluster, uneven fix coverage |
| **IronClaw** | 0 | 0 | None | ⚪ **Dormant** — no activity in 24h |
| **QwenPaw** | 13 (5 closed) | 14 (8 merged/closed) | None (latest v2.3.0.post1) | 🟢 **Stable & responsive** — healthy close ratio, but 2 critical governance bugs open |
| **ZeroClaw** | 11 | 50 (44 open / 6 merged/closed) | None | 🟡 **Mixed** — strong contributor energy, review-bandwidth bottleneck, high-risk backlog |

**Reading the table:** OpenClaw operates at roughly 8–10× the throughput of its peers, but its health is the most precarious because severe bugs lack fix PRs. QwenPaw shows the healthiest *ratio* (draining backlog, closing long-lived PRs). ZeroClaw's 44:6 open-to-merged PR ratio is the clearest sign of a review bottleneck.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of contributor base.** OpenClaw's stable release alone carried **38 contributors and 122 commits** — larger than any peer's entire 24h PR volume. This is the ecosystem's reference implementation by community mass.
- **Release cadence.** Only OpenClaw shipped a *stable* release plus a beta in the window; peers shipped canaries or nothing.
- **Breadth of surface.** Web UI, gateway, Telegram/Mini App, Matrix, email triggers, claude-cli, DeepSeek plugin ecosystem — OpenClaw integrates more surfaces than any peer.

**Technical approach differences:**
- OpenClaw is the **most plugin-heavy and update-lifecycle-centric** project — its hottest thread (#204775, 100 comments) is entirely about the *update contract*, a concern no peer discusses at this depth.
- It carries the heaviest **SQLite/Gateway coupling**, which is precisely where its P0 corruption bugs live (#207162 WAL inode replacement). Peers like ZeroClaw are actively diversifying *away* from SQLite (Turso/MariaDB) — OpenClaw has not.

**Community size comparison:** OpenClaw's 100-comment design threads and 406 daily issue updates dwarf Hermes (16-comment top issue) and QwenPaw (11-comment top issue). It is the ecosystem's gravity well — but that scale is also its reliability liability, as the ratio of severe regressions to releases indicates firefighting as much as shipping.

---

## 4. Shared Technical Focus Areas

Four requirements recur across multiple projects — these are ecosystem-level, not project-specific:

**a) Update / lifecycle reliability** *(OpenClaw, Hermes)*
- OpenClaw: 19-min gateway downtime during activation (#181662, "growing each release"); Doctor failures mid-update (#203442).
- Hermes: `hermes update` leaves stale editable-install state (#134413); Desktop "could not check for updates" (#161591, fixed).
- **Need:** a predictable, observable, resumable update contract.

**b) Session / context integrity** *(OpenClaw, Hermes, QwenPaw)*
- OpenClaw: `sessions_spawn`/`sessions_yield` never closing (#202518, P0); "degraded" agents post-restart (#190307).
- Hermes: compaction silently tombstoning skills (#86421); prompt never delivered to Kanban workers (#146955).
- QwenPaw: perceived chat-history loss (#8134, the loudest complaint); `GeneratorExit` state loss (#7410, fixed).
- **Need:** durable, transparent session state across restarts, compaction, and streaming.

**c) Sandbox / governance enforcement** *(QwenPaw, ZeroClaw)*
- QwenPaw: tool calls bypass governance under STRICT (#8972); rules match literal text not resolved commands, TOCTOU bypass (#8973).
- ZeroClaw: `forbidden_paths`/`workspace_only` don't apply to MCP tool args (#12799); emergency-stop is CLI-only state file (#9390); cron `delivery.to` accepts any recipient (#12810).
- **Need:** *runtime-verified* security guarantees, not documented ones — the same "docs say X, HEAD does Y" audit pattern appears in both projects.

**d) Multi-profile / fleet & enterprise deployment** *(Hermes, QwenPaw, ZeroClaw)*
- Hermes: owner-admission identity check blocking all Kanban workers (#161484); gateway `client_only` mode.
- QwenPaw: enterprise fork wanting upstream extension interfaces (#8959); base-path reverse-proxy deployment (#8719).
- ZeroClaw: OIDC device sessions (ADR-017), memory-backend portability (Turso/MariaDB).
- **Need:** formal extension APIs and server-authoritative deployment modes as single-profile assumptions break.

**e) Silent-failure observability** *(Hermes, QwenPaw, ZeroClaw)*
- Hermes users repeatedly ask *why* fallback activated (#141660) or which credential was used (#141659).
- QwenPaw: 1GB+ memory / multi-second freezes with no diagnostic (#8977).
- ZeroClaw: status API reports wrong backend (#12802).
- **Need:** actionable diagnostics — "silent failure until timeout" is the ecosystem's most-cited frustration.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Feature focus** | Broadest surface integration + plugin ecosystem | Gateway orchestration + Desktop UX + fallback routing | Console chat performance + MCP ecosystem + governance | Runtime security enforcement + credential scoping |
| **Target users** | Self-hosters, plugin developers, multi-channel operators | Fleet/always-on deployments, multi-profile gateway users | Console/web users, enterprise adopters, MCP integrators | Security-conscious production operators |
| **Architecture** | Plugin-heavy, SQLite/Gateway-coupled, update-lifecycle-centric | Desktop + gateway + systemd/Kanban, provider-fallback rich | Console/SDK-centric, chat-pagination-focused, preset MCP | Rust, security-first, diversifying storage backends |
| **Signature risk** | P0 SQLite corruption, update downtime | Windows regression surface (3 of 4 P1s) | Governance bypass (#8972/#8973) | Emergency-stop contract unimplemented |
| **Maturity signal** | Firefighting at scale | Hardening phase | Draining backlog | Review-bandwidth constrained |

**Key architectural divergence:** ZeroClaw is the only project treating *storage portability* (Turso, MariaDB) as a first-class roadmap item — a hedge against exactly the SQLite failure mode that has produced OpenClaw's P0s. Hermes is the only project where *Desktop shell reliability* (OS freezes, `pythonw`, non-ASCII paths) is a top-tier concern. QwenPaw is unique in having enterprise forks actively offering to upstream.

---

## 6. Community Momentum & Maturity

**Activity tiers (by 24h throughput):**

- **Tier 1 — Hyperactive / firefighting:** **OpenClaw** (900+ updates). Maximum momentum, maximum instability. Firefighting and shipping simultaneously.
- **Tier 2 — High-velocity / hardening:** **Hermes Agent**, **ZeroClaw** (50 items each). Both rapidly iterating but in a consolidation posture — Hermes closing August-era PRs, ZeroClaw's 44 open PRs signaling a review bottleneck.
- **Tier 3 — Steady / responsive:** **QwenPaw** (27 items). The healthiest close-to-open ratio; draining backlog, landing months-old contributions. Stabilizing.
- **Tier 4 — Dormant:** **IronClaw** (zero activity).

**Rapidly iterating:** OpenClaw (features + fixes at extreme rate), ZeroClaw (security PRs, OIDC slices).
**Stabilizing:** QwenPaw (closing the multi-month chat-pagination saga), Hermes (clearing stalled backlog, moving to fallback-routing refinements).

**Maturity observation:** The projects with the *highest* raw activity (OpenClaw, ZeroClaw) are not the healthiest — both have high-severity items aging without fix PRs. The project with the *best* health ratio (QwenPaw) operates at moderate volume. **Momentum and maturity are inversely correlated in this sample** — a classic scaling-inflection signal.

---

## 7. Trend Signals

Seven industry trends extracted from cross-project community feedback, with implications for AI agent developers:

1. **The update path is now a trust surface.** OpenClaw's 100-comment update-design thread and Hermes' update-fragility complaints show that *how* an agent updates matters as much as what it does. **Implication:** treat updates as a product feature with an explicit contract, resumability, and observability — not a side effect of `git pull`.

2. **"Silent failure until timeout" is the dominant UX failure mode.** Every project reports it (Hermes #146955, OpenClaw session loss, QwenPaw freezes). **Implication:** invest in failure *narration* — why a fallback fired, which credential was used, what a stalled worker is waiting on.

3. **Security guarantees are being audited, not assumed.** ZeroClaw's #9390 ("every line checked against HEAD") and QwenPaw's #8972/#8973 governance bypasses mark a shift: users verify enforcement in runtime paths and file bugs when docs diverge. **Implication:** security features must be *runtime-enforced and test-covered*, or they become credibility liabilities.

4. **SQLite is becoming a scaling liability.** OpenClaw's P0 WAL corruption and ZeroClaw's storage-portability push (Turso, MariaDB) point the same direction. **Implication:** abstract the storage layer early; single-file SQLite under concurrent gateway load is a known failure mode.

5. **Multi-profile / fleet deployment has outrun single-profile assumptions.** Hermes' owner-admission and gateway-state bugs, QwenPaw's enterprise fork — users deploy in fleets the architecture wasn't designed for. **Implication:** design admission, identity, and state management for multi-tenant/fleet from the start.

6. **Compaction is a context-fidelity risk, not just a token optimization.** Hermes' skill-pruning saga (#86421, 3 months open) shows compaction silently degrading agent capability. **Implication:** make compaction lossy in *tokens* but lossless in *capability* — re-inject critical context or block on stale markers.

7. **Enterprise and third-party integration is arriving faster than extension APIs.** QwenPaw's upstream-merge request (#8959) and MCP connector contributions (#8975/#8976) are proactive ecosystem pull. **Implication:** publish formal extension/contribution interfaces before enterprise forks fragment the ecosystem.

**Bottom line for decision-makers:** The ecosystem has collectively entered a **hardening phase**. The winning projects in 2027 will be those that convert their velocity into *verified reliability* — specifically by closing P0 data-integrity gaps (OpenClaw), runtime-enforcing security contracts (ZeroClaw, QwenPaw), and treating update/session/compaction lifecycles as first-class product surfaces rather than plumbing.

---

*Report compiled 2026-11-30 from per-project GitHub community digests. Health scores are analytical assessments based on throughput ratios, fix-PR coverage of high-severity items, and backlog age — not official project metrics.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-11-30** · Repo: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent is in an active, high-velocity development cycle, shipping two canary releases of **v0.23.5** on 2026-11-29/30 while carrying a substantial triage load: 50 issues (34 open / 16 closed) and 50 PRs (42 open / 8 merged or closed) updated in the last 24 hours. Activity is concentrated in three areas — **gateway/admission reliability**, **Desktop/Windows stability**, and **fallback-provider correctness** — with a notable cluster of Windows-specific and multi-profile bugs surfacing from the v0.22.x → v0.23.x upgrade path. The issue mix skews toward P1/P2 regressions rather than pure feature demand, suggesting the team is in a hardening phase rather than a feature-expansion phase. Positively, a wave of older backlog PRs (Feishu messaging, observability, terminal PATH) was closed today, indicating maintainers are clearing long-stalled contributions. Overall health is **good but strained**: throughput is high, yet several recurring "same-class" failures (owner-admission identity, Windows `pythonw`, cloud gateway state) point to architectural debt that needs a consolidation pass.

---

## 2. Releases

Two canary builds were published; no stable release accompanied them.

| Release | Tag | Date |
|---|---|---|
| Canary | `canary.20261129T161541Z-v0.23.5` | 2026-11-29 |
| Canary | `canary.20261129T064533Z-v0.23.5` | 2026-11-29 |

**Summary:** Both are `v0.23.5+canary.<timestamp>` builds distributed as Hermes Desktop binaries (macOS Apple Silicon DMG and additional OS/arch combinations referenced in the release table). Release notes are auto-generated build tables with no hand-written changelog.

**Breaking changes / migration notes:** None explicitly declared. However, the issue tracker shows users on the **v0.22.5 → v0.23.x** path reporting regressions (Windows Kanban prompt delivery, gateway autostart state, `hermes update` editable-install staleness), so operators upgrading from v0.22.x should validate gateway, cron, and multi-profile setups before promoting canaries to production. No deprecation or migration guide was published with these canaries.

---

## 3. Project Progress

Eight PRs were merged or closed in the last 24h, reflecting a broad, cross-cutting cleanup:

- **[#161670]** `feat(webhook): continue signed sessions in Discord threads` — enables a signed webhook to resume a completed session inside a private Discord thread, preserving session ID and transcript. (Platform expansion.)
- **[#161665]** `fix(gateway): admit a unit whose EnvironmentFile contents pin its home` — directly pairs with open issue [#161484]: relaxes `verify_systemd` so the documented `hermes-lcm` EnvironmentFile convention passes Kanban owner admission.
- **[#161591]** `fix(update): bound the passive check's downgrade-guard git probes` — fixes a Windows Desktop "could not check for updates" failure by sharing one deadline across probes.
- **[#161667]** `fix(agent): allow deferred title upgrade on fallback runtime` (fixes #161590) — title upgrade now fires after fallback to `fallback_providers`.
- **[#95593]** `feat(observability): expose current Langfuse trace id to subprocess env` — new `HERMES_LANGFUSE_TRACE_ID` env var for subprocess correlation.
- **[#95607]** `feat(terminal): add opt-in agent-bin override dir to subprocess PATH` — optional `$HERMES_HOME/agent-bin` PATH prepend, byte-identical when absent.
- **[#95594]** `feat(telegram): generic action buttons with safe callback dispatch` — closes the callback half of #15311.
- **[#64234]** / **[#89929]** / **[#46361]** — Feishu fixes: `@BotName` → `<at>` conversion, per-IP WS connect failover for DNS black holes, and stable message UUID + stream chunk dedup.

**Net:** Progress is strongest in **observability, terminal sandboxing, and messaging-platform reliability (Telegram, Feishu, Discord)**. Multiple long-open PRs from August were finally closed, signaling maintainer bandwidth returning to the backlog.

---

## 4. Community Hot Topics

The most-commented items reveal where users are investing attention:

1. **[Issue #146955](https://github.com/NousResearch/hermes-agent/issues/146955)** — *16 comments* — **Windows v0.22.5: Kanban worker admitted+bound but prompt never delivered, idles in `read_frame` until timeout.** A P1 multi-profile gateway regression affecting Windows 11. **Underlying need:** users running multi-profile gateway setups on Windows need deterministic prompt delivery to Kanban workers; the silence-until-timeout behavior makes the failure invisible.
2. **[Issue #86421](https://github.com/NousResearch/hermes-agent/issues/86421)** — *11 comments* — **Compaction: re-inject skill content (or block on stale `SKILL_PRUNED` marker).** Follow-up to #84718/#86267. **Underlying need:** long-session context fidelity — users want skills to survive compaction rather than being silently tombstones in the context window.
3. **[Issue #161484](https://github.com/NousResearch/hermes-agent/issues/161484)** — *4 comments* — **Owner-admission identity check refuses units using the `hermes-lcm` EnvironmentFile convention.** Fleet VM regression where every Kanban worker's admission fails deterministically.
4. **[Issue #134413](https://github.com/NousResearch/hermes-agent/issues/134413)** — *4 comments* — **`hermes update` leaves editable-install finder stale** — a pulled top-level module stays unimportable (`ModuleNotFoundError`). A plugin-catalog developer hit this three times in ten days.

**Analysis:** The hottest topics cluster around **multi-profile/gateway orchestration** and **compaction/context management**. Users are pushing Hermes into fleet-like, always-on deployments where identity verification, worker admission, and context retention are load-bearing — and the current single-profile assumptions are showing strain. The backlog consolidation thread **[#160908](https://github.com/NousResearch/hermes-agent/issues/160908)** (Kanban notify/wake family, ~25 reports, 10 PRs) is essentially a community-led request for a **missing delivery contract** across surfaces.

---

## 5. Bugs & Stability

Ranked by severity (reported or updated 2026-11-30):

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| **P1** | [#146955](https://github.com/NousResearch/hermes-agent/issues/146955) | Windows multi-profile gateway: Kanban worker prompt never delivered, idles until timeout | No PR yet |
| **P1** | [#161484](https://github.com/NousResearch/hermes-agent/issues/161484) | Owner-admission identity check blocks `hermes-lcm` EnvironmentFile units — **all** Kanban workers refused | ✅ [#161665](https://github.com/NousResearch/hermes-agent/pull/161665) |
| **P1** | [#144932](https://github.com/NousResearch/hermes-agent/issues/144932) | Gateway crash-loops under Windows service (`pythonw`); `_uvicorn_console_logging()` doesn't handle `sys.stdout=None` | No PR yet |
| **P1** | [#159527](https://github.com/NousResearch/hermes-agent/issues/159527) | `container_boot`: stranded `gateway_state=starting` permanently disables gateway autostart (Hermes Cloud) | No PR yet |
| **P2** | [#161636](https://github.com/NousResearch/hermes-agent/issues/161636) | **Windows Desktop freezes the entire OS** on launch with non-ASCII profile path (regression vs v0.23.2, Electron 44.10.2) | No PR yet |
| **P2** | [#161664](https://github.com/NousResearch/hermes-agent/issues/161664) | Gateway async `bot_roster` calls sync `relay_operation` → `fsync` on event loop; watchdog exit 75 under disk pressure | ✅ Closed |
| **P2** | [#91091](https://github.com/NousResearch/hermes-agent/issues/91091) | Anthropic monthly-spend-limit 429 misclassified as `rate_limit` → ~50min stall before fallback | No PR yet |
| **P2** | [#156362](https://github.com/NousResearch/hermes-agent/issues/156362) | Cold-cache Nous Portal on-sale models dropped on first picker build (billing/pricing) | No PR yet |
| **P2** | [#145011](https://github.com/NousResearch/hermes-agent/issues/145011) | Each Desktop reconnect spawns idle SSH terminal; teardown rewrites entire remote `.hermes/` (32 MB) to local disk | No PR yet |
| **P3** | [#123193](https://github.com/NousResearch/hermes-agent/issues/123193) | `plugin-guard-v8` regex alternation inside injection-detection module scores `critical`, blocks plugin | No PR yet |

**Notable patterns:**
- **Windows is the leading regression surface** (3 of 4 P1s). The `pythonw`/`sys.stdout=None` and non-ASCII-profile-freeze issues are the most disruptive because they affect the Desktop shell at startup.
- **"Same-class" security/safety pitfalls** — `secure_parent_dir()` over-chmodding to `0700` ([#161647](https://github.com/NousResearch/hermes-agent/issues/161647), closed) and `plugin-guard-v8` false positives — recur across releases, suggesting these guards need a shared, tested policy rather than per-call patches.
- **Fix coverage is uneven:** only the admission bug has a matching fix PR today; the two highest-impact Windows bugs do not.

---

## 6. Feature Requests & Roadmap Signals

**Likely near-term (strong signals — 2+ items, existing momentum):**
- **Gateway `client_only` / remote-primary Desktop** — [#157223](https://github.com/NousResearch/hermes-agent/issues/157223) (closed) plus related update-resume work signals a push toward server-authoritative Desktop deployments.
- **Per-entry fallback provider selectors** — [#156361](https://github.com/NousResearch/hermes-agent/issues/156361) `for_models` glob and [#158252](https://github.com/NousResearch/hermes-agent/issues/158252) same-family bounds both landed/closed, indicating **richer fallback routing is a stated roadmap priority**.
- **Desktop workspace persistence** — [#158255](https://github.com/NousResearch/hermes-agent/issues/158255) (cross-machine layout save/restore) and [#155933](https://github.com/NousResearch/hermes-agent/issues/155933) (preserve multi-column layout) point to multi-device, multi-window workflows.
- **Discord/Telegram/Discord action surfaces** — merged PRs today extend signed-session continuation and inline buttons; expect continued messaging-platform parity work.

**Medium-term (recurring demand):**
- **Configurable `execute_code` sandbox allow-list** ([#135411](https://github.com/NousResearch/hermes-agent/issues/135411), 2 👍) — to enable MCP tools / "Code Mode" inside the sandbox.
- **Collapsible plugin nav in Desktop sidebar** ([#141263](https://github.com/NousResearch/hermes-agent/issues/141263), [#161641](https://github.com/NousResearch/hermes-agent/issues/161641)) — accessibility-driven; two independent reports.
- **Compaction re-injects skills** ([#86421](https://github.com/NousResearch/hermes-agent/issues/86421)) — a design-level change likely to land behind a flag first.

**Prediction for next version (v0.23.x/v0.24):** Fallback-routing refinements, Telegram/Discord action buttons, and gateway `client_only` mode are the most likely candidates to reach stable, given merged PRs and closed design issues already in motion.

---

## 7. User Feedback Summary

**Pain points (verbatim themes):**
- **Silent failures are the top frustration.** "#146955" describes workers idling in `read_frame` until timeout — no error, no prompt. "[#159527]" describes a gateway that "registered ... down on every boot" with no desired_state. Users repeatedly ask *why* something failed, echoed by [#141660](https://github.com/NousResearch/hermes-agent/issues/141660) ("Fallback activated" does not say why) and [#141659](https://github.com/NousResearch/hermes-agent/issues/141659) (API-call log doesn't name the pooled credential).
- **Billing/limit misclassification costs real time.** [#91091](https://github.com/NousResearch/hermes-agent/issues/91091) reports ~50-minute stalls when an Anthropic spend-limit 429 is treated as transient; users want billing errors to rotate immediately.
- **Update/install fragility.** [#134413](https://github.com/NousResearch/hermes-agent/issues/134413) — a plugin developer hit stale editable-install state three times in ten days, eroding trust in `hermes update`.
- **Windows reliability is the loudest dissatisfaction.** Three separate P1/P2 reports ([#146955], [#144932], [#161636]) describe crashes, freezes, or non-delivery on Windows 11, including one that "freezes the whole OS."

**Satisfaction signals:** Users are clearly invested — filing detailed repro steps, negotiating salvage offers for stale PRs ([#160908]), and praising newer ergonomics (multi-column layout, per-folder model defaults). The sentiment is **frustrated-but-engaged**: users are pushing Hermes into production fleet patterns faster than the gateway/Desktop hardening can keep up.

---

## 8. Backlog Watch

Long-unanswered or structurally important items needing maintainer attention:

- **[Issue #86421](https://github.com/NousResearch/hermes-agent/issues/86421)** *(created 2026-08-14, 11 comments, still open)* — Compaction skill re-injection. Three months open, touches the skill-loader/compressor pipeline; scoped out of earlier fixes. **High impact on long-session quality.**
- **[Issue #91091](https://github.com/NousResearch/hermes-agent/issues/91091)** *(created 2026-08-20, still open)* — Anthropic spend-limit misclassification. A trivial classification fix with outsized user cost; no PR after ~3 months.
- **[Issue #123193](https://github.com/NousResearch/hermes-agent/issues/123193)** *(created 2026-09-25)* — `plugin-guard-v8` false-positive `critical` verdict on an injection-detection module. Blocks legitimate plugin submission; a policy/tuning fix is overdue.
- **[Issue #135411](https://github.com/NousResearch/hermes-agent/issues/135411)** *(created 2026-10-09, 2 👍)* — Configurable `execute_code` allow-list. Tagged `needs-decision`; a roadmap decision would unblock MCP-in-sandbox users.
- **[Issue #146955](https://github.com/NousResearch/hermes-agent/issues/146955)** *(created 2026-10-30, 16 comments, P1, no fix PR)* — The single most-commented open issue and a P1, yet no linked fix. **Warrants a maintainer status update.**
- **[Issue #160908](https://github.com/NousResearch/hermes-agent/issues/160908)** *(created 2026-11-27)* — Consolidation offer for the Kanban notify/wake family (~25 reports, 10 PRs). A community member is explicitly offering to shepherd a unified contract; a maintainer response would prevent further fragmentation.

**Recommendation:** Prioritize a maintainer acknowledgment on **#146955** (P1, high engagement, no fix) and a decision on **#160908** (prevents PR sprawl). The **#91091** classification fix is low-effort/high-value and could likely ship in the next canary.

---

*Digest compiled from GitHub activity on 2026-11-30. All links point to `github.com/NousResearch/hermes-agent`. Severity labels reflect maintainer/community tags; fix-PR status is based on linked references visible in the dataset.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-11-30

## 1. Today's Overview

QwenPaw shows **high maintenance velocity** today: 13 issues and 14 PRs were touched in the last 24 hours, with 8 PRs merged/closed and 5 issues closed — a healthy close-to-open ratio that suggests the maintainers are actively draining the backlog rather than accumulating it. No new releases shipped, but a cluster of long-lived PRs (some dating back to March and August 2026) were finally closed today, notably around the chat pagination/virtual-scrolling theme and runtime state preservation. At the same time, a fresh wave of **security-adjacent governance bugs** (#8972, #8973) and a **streaming UI freeze regression** (#8977) opened, indicating the project is under real production load and users are probing edge cases in the tool-policy layer. Overall: **stable and responsive, with a maturing but still leaky governance subsystem** as the main risk area.

---

## 2. Releases

**No new releases in the last 24h.** (Latest referenced in the wild: v2.3.0 / v2.3.0.post1.) Nothing to migrate.

---

## 3. Project Progress

Eight PRs were merged/closed today. The dominant theme was **long-conversation performance and state integrity** — a multi-month saga finally resolving:

- **[PR #7361](https://github.com/agentscope-ai/QwenPaw/pull/7361)** `feat(chats): paginate long chat history and virtualize the transcript` — CLOSED. This is the frontend counterpart to backend pagination (#7049) that had been explicitly blocked pending frontend support. Closes the loop on the freeze/memory issues.
- **[PR #8858](https://github.com/agentscope-ai/QwenPaw/pull/8858)** `fix(console): paginate restored conversation history` — CLOSED. Marks reconnected/handoff history correctly so the SDK can page it.
- **[PR #7413](https://github.com/agentscope-ai/QwenPaw/pull/7413)** `fix(runtime): preserve state when stream generator closes` — CLOSED. Persists interrupted runtime state on `GeneratorExit` exactly once; closes issue #7410.
- **[PR #1489](https://github.com/agentscope-ai/QwenPaw/pull/1489)** & **[PR #1481](https://github.com/agentscope-ai/QwenPaw/pull/1481)** — CLOSED. Two March-era chat fixes (stop-button recovery, message loss on page switch).
- **[PR #8203](https://github.com/agentscope-ai/QwenPaw/pull/8203)** `fix(console): echo the user's own message as first frame of run stream` — CLOSED.
- **[PR #6704](https://github.com/agentscope-ai/QwenPaw/pull/6704)** `feat(chat): session fork` — CLOSED (first-time contributor).
- **[PR #8958](https://github.com/agentscope-ai/QwenPaw/pull/8958)** `fix(e2e): match each prompt to its reply in paginated chat history` — CLOSED.

**Assessment:** The chat-history performance arc is effectively closed. Next frontier appears to be **runtime robustness** and **console deployment flexibility** ([PR #8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) base-path deployment remains open under review).

---

## 4. Community Hot Topics

Ranked by engagement (comments/reactions) in the window:

1. **[Issue #8134](https://github.com/agentscope-ai/QwenPaw/issues/8134)** — *聊天记录和大模型上下文窗口关联* — **11 comments**, CLOSED. High-emotion bug report ("聊天记录说没就没了" / "chat history vanishes without warning"). The frustration and the fact it took from Oct 8 to Nov 30 to close suggests a **perceived data-loss trust issue** — the single most important signal today.
2. **[Issue #8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)** — *企业版 Platform-Worker 实现及上游整合建议* — OPEN, 3 comments, 1 👍. An **enterprise fork wanting to upstream**, asking maintainers to review scope and define extension interfaces. Strategic signal: upstream may need a formal contribution/extension path.
3. **[Issue #3915](https://github.com/agentscope-ai/QwenPaw/issues/3915)** — *Virtual scrolling for Console WebUI* — 4 comments, 1 👍, CLOSED. The enhancement that motivated the pagination PRs.
4. **[Issue #8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)** — *Console chat UI freezes during streaming* — OPEN, 2 comments. A regression-style report that the alias closure in `@agentscope-ai/chat` is recomputed per message update; cost scales with accumulated chats. This is notable because it **postdates** the pagination work and suggests the fix may be incomplete for streaming-heavy sessions.
5. **[Issue #8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) / [PR #8976](https://github.com/agentscope-ai/QwenPaw/pull/8976)** — *Qichacha MCP connector with native OAuth* — OPEN, 2 comments each. Ecosystem integration demand.

**Underlying needs:** (a) users demand **trustworthy message persistence**; (b) **performance under long/streaming conversations** is still not fully solved; (c) **enterprise and third-party integration** is arriving faster than the extension API can absorb it.

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| 🔴 Critical (security) | **[#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)** — Tool calls bypass governance: `run_tool_batch`, MCP tools, `spawn_subagent` under STRICT, sandbox file tools, bad custom rules | OPEN | None yet |
| 🔴 Critical (security) | **[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)** — Governance rules match the *literal text* the model wrote, not the resolved command/path/URL; TOCTOU path change; `Bash(touch *)` bypass | OPEN | None yet |
| 🟠 High | **[#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)** — Console freezes tens of seconds during streaming; cost grows with chat count | OPEN | None yet |
| 🟠 High | **[#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)** — Desktop 2.3.0-post1 cannot fetch/load models at all; prior models missing | OPEN | None yet |
| 🟡 Medium | **[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)** — `chats.json` has no registered chats; session files orphaned | OPEN | None yet |
| 🟡 Medium | **[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)** — Desktop external-link buttons unresponsive (`window.open` not migrated to `openExternalLink`); prior fix #4239/#4270 incomplete | OPEN | None yet |
| 🟢 Fixed | **[#8980](https://github.com/agentscope-ai/QwenPaw/issues/8980)** — Scheduled task with Stream mode still shows only final result | CLOSED | — |
| 🟢 Fixed | **[#8134](https://github.com/agentscope-ai/QwenPaw/issues/8134)** — Chat history loss vs. context window | CLOSED | — |
| 🟢 Fixed | **[#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923)** — 1GB+ Chrome memory on long chats (no pagination) | CLOSED | #7361/#8858 |
| 🟢 Fixed | **[#7410](https://github.com/agentscope-ai/QwenPaw/issues/7410)** — Partial state lost on `GeneratorExit` | CLOSED | #7413 |

**Key takeaway:** The **governance/tool-policy bypass issues (#8972, #8973) are the most serious open items** — they undermine the security model itself, and neither has a linked fix PR. This should be maintainer priority #1. The Desktop model-fetch failure (#8971) is a hard blocker for new Desktop users.

---

## 6. Feature Requests & Roadmap Signals

- **MCP ecosystem expansion** — [Issue #8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) / [PR #8976](https://github.com/agentscope-ai/QwenPaw/pull/8976): Qichacha MCP connector with native OAuth and on-demand tool discovery. A draft, first-time-contributor PR already exists. **Likely candidate for a near-term release** if the preset pattern generalizes.
- **Enterprise extension interfaces** — [Issue #8959](https://github.com/agentscope-ai/QwenPaw/issues/8959): request for upstream-mergeable extension points and a formal PR-splitting process. Predicts a **plugin/extension API** discussion in upcoming roadmap.
- **Runtime base-path deployment** — [PR #8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) (OPEN, size/XXXL, under review since Nov 13): `QWENPAW_BASE_PATH` for reverse-proxy deployments. Strong signal that **self-hosted/behind-proxy deployments** are a growing use case.
- **Session fork** — [PR #6704](https://github.com/agentscope-ai/QwenPaw/pull/6704) just closed; may land as a checkpoint-style feature.
- **Provider metadata normalization** — [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974): recognize `max_input_tokens` in OpenAI-compatible discovery, aligning with Anthropic/DashScope. Small but signals ongoing **multi-provider parity** work.

**Predicted next-version content:** MCP preset cards, base-path support, and continued console confirmation/approval UX cleanup ([PR #8859](https://github.com/agentscope-ai/QwenPaw/pull/8859)).

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Data loss / history disappearance** (#8134) — the loudest complaint; users fear losing conversations and do not trust the context-window explanation. Closed today, but trust damage lingers.
- **Performance under long chats** (#3915, #3923, #8977) — 1GB+ browser memory and multi-second freezes; the primary UX complaint for power users. Partially resolved, but #8977 shows streaming sessions still degrade.
- **Desktop model loading broken** (#8971) — new Desktop users cannot select any model; severe first-run blocker.
- **Security model not enforced** (#8972, #8973) — reported by a security-minded user (Android-Login-Analysis) with concrete bypasses; erodes confidence in the governance feature.
- **UI dead buttons** (#8978) — "发布插件" button does nothing on Desktop; minor but visible polish gap.

**Positive signals:**
- **Enterprise adoption** (#8959) — a real enterprise deployment built on QwenPaw wanting to contribute back; strong validation.
- **Ecosystem pull** (#8975/#8976) — third-party MCP integrations being contributed proactively.
- **Long-tail fixes landing** — months-old PRs (#1481, #1489, #6704, #7361) finally closing; contributors feel heard.

**Net sentiment:** Users are engaged and building on QwenPaw, but **reliability (data persistence + performance) and security enforcement** are the two themes that will determine retention.

---

## 8. Backlog Watch

Items needing maintainer attention:

1. **[Issue #8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) & [Issue #8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)** — OPEN, security-critical, **no linked fix PR**, opened Nov 29. Highest priority.
2. **[PR #8719](https://github.com/agentscope-ai/QwenPaw/pull/8719)** — OPEN since Nov 13, size/XXXL, "Under Review." Base-path deployment is a common self-hosting need; large PRs risk stalling. Needs reviewer bandwidth.
3. **[PR #8588](https://github.com/agentscope-ai/QwenPaw/pull/8588)** — OPEN since Nov 5, "Under Review, size/XXL." OpenViking memory follow-up cleanup; long review cycle.
4. **[PR #8859](https://github.com/agentscope-ai/QwenPaw/pull/8859)** — OPEN since Nov 23, size/XXXL. Console confirmation/approval UX overhaul; touches security-relevant UX, deserves careful review.
5. **[PR #7828](https://github.com/agentscope-ai/QwenPaw/pull/7828)** — OPEN since Sep 17, first-time contributor, size/XXXL, vague title "Dev my fix." **Stale and likely abandoned or needing triage** — no description content, risk of contributor drop-off.
6. **[Issue #8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)** — Enterprise integration proposal awaiting maintainer response on extension interfaces; strategic, should not go cold.

---

*Data source: GitHub activity for agentscope-ai/QwenPaw, 2026-11-30. All links resolve to the project's issue/PR pages.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-11-30

## 1. Today's Overview

ZeroClaw remains a high-velocity, security-focused project with **61 total items updated in the last 24 hours** (11 issues, 50 PRs) and no new releases. Activity is dominated by a large open PR backlog (44 open vs. 6 merged/closed), suggesting maintainers are reviewing more than merging. The dominant theme today is **runtime security enforcement**: emergency-stop semantics, sandbox path confinement, secret-handling hardening, and credential scoping (OIDC, HTTP, channel API keys). A cluster of bugs also surfaced around **daemon startup, log-file leakage, MCP tool argument validation, and cron delivery routing**, several filed or updated today. Overall health is mixed: strong contributor engagement and fast triage, but a growing queue of high-risk (`risk:high`, `priority:p1`) security items and a bloated open-PR count warrant maintainer attention.

## 2. Releases

No new releases in the last 24 hours. None to report.

## 3. Project Progress

Merged/closed today (6 items):

- **[PR #12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805)** — `feat(oidc): redeem refresh grants through a versioned state machine (#12707 slice 2b)`. Advances the OIDC device-session roadmap (ADR-017) by making grant redemption single-flight with compare-and-set deletion semantics. *Closed, not merged.*
- **[PR #12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811)** — `fix(deps): patch curve25519-dalek for RUSTSEC-2026-0620`, bumping `5.0.0 → 5.1.0`. Security-relevant dependency fix.
- **[PR #12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028)** — `test(session): cover multiline Unicode JSONL framing`. Regression coverage for Unicode/CRLF/embedded-JSON transcripts.
- **[Issue #12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719)** — Closed: flaky macOS tunnel test (`start_forwarder_rechecks_the_process_after_the_probe`) with a 200 ms timing window.

**Features advancing (open PRs under active review):**
- OIDC refresh-grant state machine ([#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) tracker, PR [#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805))
- macOS `computer_use` tool + OpenRouter image delivery ([PR #12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776))
- MariaDB memory backend ([PR #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)) and native local Turso preview ([PR #12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784))
- Scoped HTTP credentials ([PR #12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408))

## 4. Community Hot Topics

Most active items by comment count/reactions (24h window; reactions are 0 across the board, so comments drive ranking):

| Item | Type | Comments | Link |
|---|---|---|---|
| #9390 — emergency stop is a CLI-only state file | Issue (bug, p1, risk:high) | 6 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/9390) |
| #9802 — RFC: Complete emergency-stop enforcement | Issue (RFC, p1, blocked) | 4 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/9802) |
| #12570 — Daemon hangs from leaked `runtime-trace.tmp.*` | Issue (bug, S1) | 3 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/12570) |
| #12158 — 10 unpatched vulnerabilities (security scan) | Issue (security) | 2 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/12158) |
| #12067 — `untrusted_guard_sensitivity` moves guards oppositely | Issue (bug, security:policy) | 2 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) |
| #12707 — OIDC refresh grants tracker (ADR-017) | Tracker | 1 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) |

**Underlying needs:** The strongest signal is a community push for **verifiable security guarantees** rather than documentation. Issue #9390 and its companion RFC #9802 show contributors auditing claims against HEAD and finding the emergency-stop contract unimplemented in runtime paths — a trust issue. Second, there's demand for **operational resilience** (#12570 daemon hang) and **honest reporting** (#12158 disputing "fixed" status). Third, memory-backend flexibility (Turso/MariaDB) reflects deployments wanting portability without SQLite lock contention.

## 5. Bugs & Stability

Ranked by severity:

**S1 — Workflow blocked**
- **[#12570](https://github.com/zeroclaw-labs/zeroclaw/issues/12570)** — Daemon hangs at startup when the log directory holds millions of leaked `runtime-trace.tmp.*` files. Two defects combine: `trim_to_last_entries` leaks temp files on error, and startup scans them. *No fix PR identified.*

**S2 — Degraded behavior**
- **[#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799)** — `forbidden_paths` and `workspace_only` do not apply to MCP tool arguments (filed today). Sandbox escape surface: path restrictions enforced for built-in file/shell tools but not MCP path args. *No fix PR identified; high security impact.*
- **[#12810](https://github.com/zeroclaw-labs/zeroclaw/issues/12810)** — Cron `delivery.to` accepts any recipient, allowing jobs to message addresses outside the agent's peer groups. `validate_delivery_config` only checks non-empty fields. *No fix PR identified.*
- **[#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)** — Status API and dashboard report the per-agent selector (`sqlite`) instead of the effective install-wide backend (PostgreSQL). Observability/correctness bug.

**S3 — Minor**
- **[#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067)** — `untrusted_guard_sensitivity` moves prompt guard and leak detector in opposite directions; sensitivity formulas inconsistent. *Note: PR [#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794) fixes sensitivity formulas — likely resolves this.*

**Fix PRs in flight:** #12794 (secret/config 0600 writes, OTP replay, sensitivity formulas), #12792 (gateway hardening: Gmail webhook fail-closed, rate-limiter capacity), #12809 (enforce risk-profile approvals on unattended agent/cron runs — addresses the class of bug behind #12810), #12787 (parser: quoted close tags).

## 6. Feature Requests & Roadmap Signals

- **[#12709](https://github.com/zeroclaw-labs/zeroclaw/issues/12709)** — Native local Turso as opt-in memory backend (SQLite remains default; explicitly *not* libSQL/Turso Cloud). Draft PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) notes the engine pin currently fails the repo's dependency policy — likely a gating issue.
- **[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)** — Daemon-held OIDC refresh grants for device sessions (ADR-017). Tracker active; slice 2b closed today. **Strong candidate for next minor release.**
- **[PR #12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776)** — Feature-flagged macOS `computer_use` tool + OpenRouter tool-result image delivery. Default-off, risk-profile gated.
- **[PR #12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807)** — MariaDB/MySQL opt-in memory backend with keyword recall.
- **[PR #12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)** — Write-only, locally encrypted HTTP Basic/API-key aliases bound to one HTTPS origin.

**Prediction:** OIDC device sessions (#12707) and the memory-backend options (Turso/MariaDB) are the most likely next-version headline features, contingent on dependency-policy resolution for Turso. The `computer_use` tool will likely remain feature-flagged given its risk profile.

## 7. User Feedback Summary

- **Distrust of documented security guarantees.** Issue #9390 is unusually rigorous — the reporter states "every cited line was opened and every quote checked against HEAD" — signaling users are auditing claims and finding gaps between docs and runtime. This is a credibility risk for a project positioning as security-focused.
- **Fork-divergence friction.** #12158 reports 10 unpatched upstream vulnerabilities with reference implementations available in a fork; users are doing upstream's security work and waiting. This is both a compliment (community competence) and a warning (maintainer bottleneck).
- **Operational pain at scale.** #12570 (millions of leaked temp files) reflects production deployments hitting the log subsystem hard; users run long-lived daemons and notice.
- **Satisfaction signals:** Rapid, detailed responses (comments on #9390, #9802) and active PR review suggest maintainers are engaged, which tempers dissatisfaction.

## 8. Backlog Watch

Long-unanswered or blocked items needing maintainer attention:

- **[#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)** — `status:blocked` RFC (created 2026-08-07, updated today). Depends on PR #9440 for the first honest runtime enforcement slice. Blocked for ~4 months; the emergency-stop contract remains incomplete.
- **[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)** — p1, `risk:high`, `status:no-stale`; open since July. The foundational bug for the emergency-stop saga.
- **[#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158)** — 10 unpatched vulnerabilities with reference fixes; open since October 31. High-value if maintainers can port the fork's patches.
- **[PR #12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)** — `needs-author-action`, `risk:high`, open since November 13. Scoped HTTP credentials — large security-surface PR stalled on author action.
- **[PR #12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)** — Draft Turso preview explicitly asking for design feedback ("Would an explicitly selected, local Turso backend... be useful?"). Requests maintainer direction; dependency policy conflict unresolved.
- **[PR #12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691)** — Stacked on #12641; open since November 23. Will remain blocked until the base PR lands.

---

**Health assessment:** ZeroClaw shows strong contributor energy and a security-conscious community, but the open-PR backlog (44) and multiple `risk:high`/p1 items open for weeks-to-months indicate review bandwidth is the constraint. The project would benefit from a focused security-triage sprint to clear #12158, #12799, and #9802.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*