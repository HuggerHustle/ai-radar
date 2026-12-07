# OpenClaw Ecosystem Digest 2026-12-07

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-07 02:26 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-07

## 1. Today's Overview

OpenClaw remains a high-velocity project: 500 issues and 500 PRs were updated in the last 24 hours, with a healthy 308 issues closed and 264 PRs merged/closed, indicating strong triage throughput. A single patch release (v2026.12.4) shipped, focused on restart-recovery safety and model-permission scoping. However, the tracker is still carrying a significant load of P0/P1 stability and security items — including SQLite corruption, write-admission queue wedges, and auth-profile routing bugs — some of which have fix PRs open but are not yet merged. Overall health is good on responsiveness, but the concentration of session-state and database-integrity defects across recent releases is a structural risk worth watching.

## 2. Releases

### v2026.12.4 — `openclaw 2026.12.4`

**Highlights:**
- **Safer restart recovery in shared chats.** If the original requester was not saved and someone else joined the session, interrupted work no longer resumes with the session owner's access. ([#212137](https://github.com/openclaw/openclaw/issues/212137)) — *Thanks @joshavant.*
- **Model permissions apply beyond chat.** Tightens permission scoping so model access rules are not limited to the chat surface.

**Breaking changes / migration notes:** None explicitly flagged in the release notes. Operators on shared/multi-user sessions should review the restart-recovery change as a behavior shift (interrupted work may not auto-resume in some shared-chat cases).

## 3. Project Progress

Today's merged/closed PRs (264 total) show a mix of fixes and infrastructure work. Notable items:

- **Network security hardening:** [PR #214115](https://github.com/openclaw/openclaw/pull/214115) — *fix: use patched Undici for OpenClaw network requests* — upgrades OpenClaw and five bundled plugins off Undici 8.13.1/8.11.2, both predating December security fixes. Awaiting maintainer. (P2, security)
- **Update-path performance:** [PR #214413](https://github.com/openclaw/openclaw/pull/214413) — *fix: stop copying the database to check an update* — targeted at the "Validating" hang on large state DBs.
- **Google Chat routing:** [PR #214426](https://github.com/openclaw/openclaw/pull/214426) (closed) — fixes DM-to-agent binding by `users/<id>` peer ID.
- **Slack message loss:** [PR #214408](https://github.com/openclaw/openclaw/pull/214408) — keeps complete messages in rich-text DM batches (P1, message-loss).
- **Memory roadmap:** [PR #213579](https://github.com/openclaw/openclaw/pull/213579) — *refactor: retire bundled Dreaming and preserve existing memory* — a larger cross-cutting change under review.
- **UI/UX fixes:** compact-chat effort slider ([PR #214397](https://github.com/openclaw/openclaw/pull/214397)), Mattermost session titling ([PR #214052](https://github.com/openclaw/openclaw/pull/214052)), draft-focus restoration ([PR #214428](https://github.com/openclaw/openclaw/pull/214428)).

## 4. Community Hot Topics

Most-discussed items by comment count:

1. **[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)** — 24 comments — *SQLite WAL sidecar inode replaced under live Gateway → B-tree corruption and SIGKILL* (P0, data-loss, crash-loop). The single most active thread; a production field incident on ext4.
2. **[Issue #150238](https://github.com/openclaw/openclaw/issues/150238)** — 19 comments — *Context budget / skip policy for Skill Workshop Experience Review on oversized sessions* (P2).
3. **[Issue #205007](https://github.com/openclaw/openclaw/issues/205007)** — 19 comments — *Security review: alleged device takeover* (P2, security). Low signal-to-noise, but flagged for security review.
4. **[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)** — 19 comments — *Write tool lacks append mode; isolated cron sessions destroy shared files* (P2, data-loss). A long-standing (since March) data-loss complaint.
5. **[Issue #41201](https://github.com/openclaw/openclaw/issues/41201)** — 16 comments — *Control UI avatar not displaying* (P2, regression, ux-friction).
6. **[Issue #181662](https://github.com/openclaw/openclaw/issues/181662)** — 15 comments — *npm update keeps Gateway stopped ~19 min during activating* (P2, crash-loop).

**Underlying needs:** The top threads cluster around (a) **data integrity** — SQLite corruption, file overwrites, WAL lifecycle; (b) **update/restart reliability** — long activation windows and unverified update paths; and (c) **context/session resource governance** for oversized sessions. These are operational-trust issues: users are running OpenClaw in production and need predictable, recoverable state.

## 5. Bugs & Stability

Ranked by severity:

**P0 / Release-blocking:**
- **[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)** — SQLite WAL inode replacement → B-tree corruption + SIGKILL (data-loss, crash-loop). No fix PR linked yet; needs maintainer review.
- **[Issue #194664](https://github.com/openclaw/openclaw/issues/194664)** — Codex protected-continuation blocks all follow-ups while Stop reports no active run (session-state, ux-release-blocker). Linked PR open.
- **[Issue #211931](https://github.com/openclaw/openclaw/issues/211931)** — Control-UI-initiated update fails with "No Git release is available for this channel" on npm installs (ux-release-blocker). No fix PR yet.
- **[Issue #210913](https://github.com/openclaw/openclaw/issues/210913)** — Google AI Ultra OAuth sign-in blocked with Error 403 access_denied (auth-provider, ux-release-blocker). No fix PR yet.
- **[Issue #214065](https://github.com/openclaw/openclaw/issues/214065)** — Feature: offer matching saved secrets when connecting a model/service in Control UI (auth-provider, ux-release-blocker).

**P1:**
- **[Issue #90840](https://github.com/openclaw/openclaw/issues/90840)** — Subagent run completion delivered to chat user as raw worker output instead of parent summary (session-state, security, message-loss). Regression.
- **[Issue #133296](https://github.com/openclaw/openclaw/issues/133296)** — `secrets apply` routes shared auth-profile refs to the agent store (security, auth-provider).
- **[Issue #135628](https://github.com/openclaw/openclaw/issues/135628)** — Context-engine turn outbox permanently starved by orphaned 'admitted' rows (session-state).
- **[Issue #212972](https://github.com/openclaw/openclaw/issues/212972)** — Agent SQLite write-admission queue wedges silently ~25–30s after startup (session-state, crash-loop). Newly filed (Dec 5).
- **[Issue #210881](https://github.com/openclaw/openclaw/issues/210881)** — Editing quarantined MEMORY.md/USER.md doesn't restore it (session-state, ux-friction).

**Fix PRs open for P0/P1 items:** #194664 (Codex continuation), #214286 (gateway wait for runtime deps), #214342 (helper inference allowlist), #214408 (Slack message loss). Several P0s (#207162, #211931, #210913) still lack linked fixes.

## 6. Feature Requests & Roadmap Signals

Actively discussed feature requests likely to influence the roadmap:

- **[Issue #6615](https://github.com/openclaw/openclaw/issues/6615)** — Denylist support for exec-approvals (+8 👍). High engagement on safety policy.
- **[Issue #7722](https://github.com/openclaw/openclaw/issues/7722)** — Filesystem sandboxing config (`tools.fileAccess`) (+4 👍). Security sandboxing demand.
- **[Issue #7403](https://github.com/openclaw/openclaw/issues/7403)** — Private Mode for demos/content creation (+3 👍).
- **[Issue #17840](https://github.com/openclaw/openclaw/issues/17840)** — Opt-in reaction-triggered agent turns (+2 👍).
- **[Issue #13615](https://github.com/openclaw/openclaw/issues/13615)** — Rate limiting/throttling for external API calls (+2 👍).
- **[Issue #18245](https://github.com/openclaw/openclaw/issues/18245)** — Credential Firewall: domain-pinned secret injection.
- **[Issue #13219](https://github.com/openclaw/openclaw/issues/13219)** — Per-model usage logging for cost tracking.

**Prediction:** Security-perimeter features (denylist, filesystem sandbox, credential firewall) and cost/usage governance align with the release's stated direction ("Model permissions apply beyond chat") and are strong candidates for near-term inclusion. The Dreaming retirement PR (#213579) signals memory-architecture consolidation is already in flight.

## 7. User Feedback Summary

- **Trust under production load is the dominant theme.** Users report running OpenClaw on ext4, Docker/NAS, and systemd hosts and hitting state-corruption and recovery failures (#207162, #181662, #188593, #187350 — the latter a 58s startup scan).
- **Update/restart ceremonies are painful.** Multi-minute Gateway downtime on npm updates (#181662), Windows Scheduler access denials (#207674), and Control-UI update dead-ends (#211931) frustrate operators.
- **Session/agent orchestration gaps:** Subagent completions lost or misrouted (#90840, #173650, #137710) and cron jobs with no termination controls (#130247) show power users pushing beyond current lifecycle design.
- **Channel-specific friction** persists: Feishu emoji regressions (#177277), Matrix search-unfriendly edits (#170261), iMessage edit discovery (#173599), Mattermost/Google Chat routing.
- **Positive signals:** High close rates and rapid fix PRs (many filed and fixed within 24–48h) indicate a responsive maintainer set, though the recurring "stale" tags and 8–24 comment threads on month-old issues suggest some items stall at product-decision gates.

## 8. Backlog Watch

Long-unanswered or high-value items needing maintainer attention:

- **[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)** (since 2026-03-08, 19 comments) — Write tool append mode / cron data loss. Data-loss severity plus 9 months open is a poor combination.
- **[Issue #6615](https://github.com/openclaw/openclaw/issues/6615)** (since 2026-02-01, +8 👍) — Exec-approvals denylist. Highest-reaction open feature; blocked on product decision.
- **[Issue #7722](https://github.com/openclaw/openclaw/issues/7722)** (since 2026-02-03, +4 👍) — Filesystem sandboxing. Security-relevant, awaiting security review.
- **[Issue #18245](https://github.com/openclaw/openclaw/issues/18245)** (since 2026-02-16, security) — Credential Firewall. Ties to several related security issues.
- **[Issue #135628](https://github.com/openclaw/openclaw/issues/135628)** (P1, since 2026-09-01) — Starved turn outbox; session-state impact with no linked fix.
- **[PR #163267](https://github.com/openclaw/openclaw/pull/163267)** (since 2026-10-02, XL) and **[PR #127770](https://github.com/openclaw/openclaw/pull/127770)** (since 2026-08-22) — both flagged `merge-risk: compatibility`, waiting on maintainer; large PRs aging.
- **[Issue #130247](https://github.com/openclaw/openclaw/issues/130247)** (P3, since 2026-08-26) — Cron jobs cannot end (no `--until`/`--max-runs`). Bulk-filed but a genuine operational gap.

**Health note:** Triage throughput is excellent, but the backlog is showing a pattern of security- and data-integrity issues that reach product/security decision gates and then age for months. Prioritizing a decision on the exec-approvals denylist (#6615) and filesystem sandbox (#7722) would close the two most-upvoted safety gaps.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## AI Agent & Personal AI Assistant Open-Source Ecosystem
**Data snapshot: 2026-12-07** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent OSS landscape is bifurcating into a **mature core tier** (OpenClaw) that is now grappling with production-grade operational trust issues — database integrity, update ceremonies, session-state recovery — and a **fast-iterating challenger tier** (Hermes, QwenPaw, ZeroClaw) still converging on feature completeness and architecture. A clear shared agenda has emerged across all projects: **credential scoping, sandboxing, memory governance, and reliable multi-channel operation**, indicating the category is moving from "does it work?" to "can I trust it with production data and real secrets?". Meanwhile, **local-model correctness (Ollama context handling)** and **enterprise auth (Azure identity)** surface as under-served gaps in the challenger tier. The single dominant structural risk across the ecosystem is **review bottleneck / contributor concentration** — high authoring velocity against limited maintainer merge capacity. IronClaw stands apart as the outlier: quiet, stable, and dependent on external contributor momentum.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed | Release Status | Health Score |
|---|---|---|---|---|---|
| **OpenClaw** | 500 updated / 308 closed | 500 updated / 264 merged+closed | 264 | v2026.12.4 shipped (patch) | 🟢 **Good** — high throughput, but P0 data-integrity load |
| **Hermes Agent** | 50 / 6 closed, 44 open | 50 / 19 merged+closed | 19 | None (v0.23.5 latest) | 🟡 **Healthy-but-fragile** — Desktop + Ollama regressions |
| **IronClaw** | 1 new (0 closed) | 0 | 0 | None | 🟡 **Quiet/neutral** — zero velocity this cycle |
| **QwenPaw** | 13 (1 closed, 12 open) | 21 (all open) | **0** | None (2.3.1-beta.2 in validation) | 🔴 **Strained** — zero merges + broken CI + 30× DB bloat |
| **ZeroClaw** | 18 / 7 closed | 50 / 17 merged+closed | 17 | None (0.9.0 latest) | 🟢 **Good** — steady triage, but review-concentration risk |

**Reading the table:** OpenClaw operates at roughly **10× the issue/PR volume** of any peer and is the only project shipping a release today. ZeroClaw and Hermes show balanced inflow/outflow. QwenPaw's **0 merges against 21 open PRs** is the sharpest red flag in the dataset — compounded by a CI outage (#9095) that blocks branch-protection gating for every incoming PR.

---

## 3. OpenClaw's Position

**Advantages vs peers:**
- **Scale and cadence:** ~500 issues + ~500 PRs touched daily, 264 merged/closed in 24h — an order of magnitude more throughput than any peer. Only project shipping releases on a rolling basis (v2026.12.4).
- **Ecosystem gravity:** Highest community engagement (24-comment top thread vs 15 for Hermes, 18 for ZeroClaw), broadest channel coverage (Slack, Google Chat, Mattermost, Matrix, Feishu, iMessage), and a formal memory roadmap (Dreaming retirement, PR #213579).
- **Triage discipline:** 308 issues closed and 264 PRs merged in one day demonstrates mature automation and maintainer bandwidth the challenger tier cannot match.

**Technical approach differences:**
- **SQLite-centric state model** — OpenClaw's P0 cluster (WAL inode corruption, write-admission queue wedges) is a direct consequence of pushing a single embedded DB hard under multi-user, multi-channel production load. Peers like Hermes and ZeroClaw have not surfaced this class of defect at comparable scale, likely because they have not yet hit the same concurrency ceiling.
- **Plugin-bundled architecture** — the Undici security upgrade touched "OpenClaw and five bundled plugins," reflecting a heavy built-in surface area versus the leaner provider-catalog model (IronClaw) or file-driven channel config (QwenPaw).

**Community size comparison:**
- OpenClaw's **top threads carry 15–24 comments** and its feature requests accumulate 8+ 👍 (e.g., exec-approvals denylist #6615). Hermes' top item (#158538, Proactivity) has 15 comments but is maintainer-authored; ZeroClaw's RFC #12422 has 18 comments but is driven largely by **one contributor**. OpenClaw's engagement is broader and more distributed — the strongest signal of a genuine user base rather than a single champion.

**Positioning caveat:** OpenClaw's lead is in **operational maturity at scale**, not architectural cleanliness. Its P0 backlog (data-loss, crash-loops, auth-routing) is the ecosystem's most serious, and the pattern of security/data-integrity items **aging for months at product-decision gates** is the principal threat to its lead.

---

## 4. Shared Technical Focus Areas

Requirements emerging independently across multiple projects — the strongest signal of category-wide demand:

| Need | Projects | Specific Evidence |
|---|---|---|
| **Credential scoping / secret management** | OpenClaw, ZeroClaw, Hermes | OpenClaw: Credential Firewall (#18245), auth-profile routing bug (#133296); ZeroClaw: RFC #12422 (18 comments) + WebUI credential mgmt (#12373) + XL PR stack; Hermes: approval-glob tightening (#159307), `browser_exec` gating (#159303) |
| **Sandboxing / execution policy** | OpenClaw, Hermes, ZeroClaw | OpenClaw: filesystem sandbox (#7722), exec-approvals denylist (#6615, +8👍); Hermes: approval gates for code execution; ZeroClaw: SSH task-helper scoping (#12418, landed) |
| **Memory governance / opt-in autonomy** | OpenClaw, Hermes, ZeroClaw | OpenClaw: Dreaming retirement (#213579), quarantined MEMORY.md bug (#210881); Hermes: opt-in consolidation (#106919, 4👍); ZeroClaw: session-trim data loss (#11711) |
| **Multi-channel reliability** | OpenClaw, QwenPaw, Hermes, ZeroClaw | OpenClaw: Slack message loss (#214408), Google Chat routing (#214426); QwenPaw: QQ silent drops (#9101), Windows file-send failures (#9100); Hermes: WhatsApp 405 (#73700); ZeroClaw: Telegram topic granularity (#13088) |
| **Local-model correctness** | Hermes (acute), OpenClaw (implied) | Hermes: Ollama 4096 cap (#43900), 64K gate mismatch (#141641) — silent truncation erodes trust |
| **Cost / usage governance** | OpenClaw, QwenPaw | OpenClaw: per-model usage logging (#13219), rate limiting (#13615); QwenPaw: prompt-cache params (#8061), DB bloat (#9061) |
| **Update / restart reliability** | OpenClaw, Hermes, QwenPaw | OpenClaw: npm update 19-min downtime (#181662), Control-UI dead-end (#211931); Hermes: dirty-checkout update storms (#161191); QwenPaw: reload failures (#8969, #9099) |

**Synthesis:** The ecosystem is converging on a **"trust perimeter"** — users want agents to act with *scoped* authority, *governed* memory, and *predictable* failure modes, without exposing raw credentials or silently losing data. This is no longer a differentiator; it is becoming table stakes.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Feature focus** | Breadth: multi-channel, memory roadmap, plugins | Proactivity/self-scheduling, multimodal fast-path | Provider catalog expansion | Multi-channel (QQ) + Console UX | Scoped credentials, SSH/A2A transport |
| **Target users** | Production operators, multi-user teams | Power users, local-model self-hosters | OpenAI-compatible provider consumers | Windows desktop + QQ/China-market users | Security-conscious operators, enterprise |
| **Architecture** | SQLite-centric, bundled plugins | Desktop app + Kanban workers | File-driven `providers.json` catalog | Channel/plugin runtime + Console | Rust core, credential vaults, SSH transport |
| **Release posture** | Rolling patches | Feature-batch releases | Minimal cadence | Beta validation (2.3.1-beta.2) | Feature-batch (0.9.x) |
| **Distinctive signal** | Scale + operational maturity | Maintainer-driven roadmap (teknium1) | Ecosystem-expansion ask (#8176) | Windows/QQ channel QA sweep | Single-contributor XL PR concentration |

**Key differentiators:**
- **OpenClaw** differentiates on **surface area and operational scale** — it is the only project where production-load failures (ext4 WAL corruption) are being reported, which is itself evidence of the deepest real-world adoption.
- **Hermes** differentiates on **agent autonomy** — the Proactivity RFC (#158538, maintainer-authored) positions it toward anticipatory agents, a roadmap direction no peer is pursuing as explicitly.
- **ZeroClaw** differentiates on **security architecture** — its scoped-credential RFC and Rust transport work target enterprise trust, but its reliance on one prolific contributor is a structural fragility.
- **QwenPaw** differentiates on **regional/channel specificity** — deep QQ integration and Windows desktop focus serve a market segment peers largely ignore.
- **IronClaw** differentiates on **interoperability** — a file-driven provider catalog makes it the lowest-friction target for third-party provider additions.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — Hyperactive / scaling:** **OpenClaw** — 10× peer volume, rolling releases, broad engagement. Rapidly iterating *and* stabilizing simultaneously, but carrying the ecosystem's heaviest P0 backlog.
- **Tier 2 — Actively iterating:** **Hermes Agent** and **ZeroClaw** — balanced inflow/outflow, strong maintainer/contributor authoring, but review throughput is the emerging bottleneck (Hermes: 44 open issues; ZeroClaw: 33 open PRs, several XL aging 3+ weeks).
- **Tier 3 — Strained / pre-stabilization:** **QwenPaw** — high churn (21 open PRs, 0 merges), broken CI (#9095), and a 30× storage regression (#9061). Needs a **stabilization sprint before its next release**; the fix pipeline exists but merge throughput has stalled.
- **Tier 4 — Dormant:** **IronClaw** — zero PR velocity, single constructive issue. Stable but dependent on external contributor momentum; a sustained zero-PR pattern would warrant maintainer-attention review.

**Maturity assessment:**

| Project | Maturity | Rationale |
|---|---|---|
| OpenClaw | **Production-grade, fragile at scale** | Real-world incidents, mature triage, but unresolved data-integrity P0s |
| Hermes | **Maturing fast** | Consolidated regression trackers, security-conscious PRs, but Desktop polish debt |
| ZeroClaw | **Maturing, review-constrained** | Strong architecture work, but merge velocity lags authoring |
| QwenPaw | **Pre-stabilization** | Feature-complete surface, but reliability/CI regressions block release |
| IronClaw | **Early / low-momentum** | Functional but minimal activity |

**Concentration risk (cross-cutting):** ZeroClaw's open XL PR stack is dominated by a single contributor (CastelloBrancoTecnologia), and Hermes' roadmap is heavily maintainer-authored (teknium1). This concentration is an **ecosystem-wide burnout risk** — clearing `needs-maintainer-review` queues is the single highest-leverage action across the challenger tier.

---

## 7. Trend Signals

**For AI agent developers and technical decision-makers:**

1. **Trust perimeter is the new baseline.** Credential scoping, sandboxing, and memory governance appear independently in **four of five projects**. Agents that cannot demonstrably *limit* their own authority will be unshippable in production. **Action:** design credential/sandbox architecture early; retrofitting is expensive (see OpenClaw's aging security backlog).

2. **Silent failure is the trust-killer, not crashes.** Recurring across projects: QwenPaw's `send_file_to_user` "reports success then kills turn" (#9100), Hermes' Ollama *silent* truncation (#43900), OpenClaw's no-op config saves. **Action:** invest in explicit failure surfacing and verification over graceful degradation.

3. **Local-model correctness is an under-served gap.** Hermes' Ollama context family (#43900, #141641) has sat ~6 months with no fix. The technically sophisticated self-hosted segment is vocal and underserved — a differentiation opportunity for any project that solves *enforced* context-window handling.

4. **Memory is becoming a governance question, not a feature.** OpenClaw (Dreaming retirement), Hermes (opt-in consolidation, 4👍), ZeroClaw (trim data loss) all show users demanding **transparent, opt-in, recoverable** memory mutation. **Action:** default-safe approval gates for any background memory consolidation.

5. **Enterprise auth (Azure identity) is a stalled blocker.** ZeroClaw's #7342 has been accepted but open ~6 months. Identity-based auth (vs API keys) is a hard requirement for regulated deployments — an open lane for a project willing to prioritize it.

6. **Review throughput is the ecosystem's binding constraint.** High authoring velocity against limited maintainer merge capacity — most acute in QwenPaw (0 merges) and ZeroClaw (XL PRs aging 3+ weeks). **Action:** for adopters, evaluate *merge latency* alongside activity metrics; for maintainers, invest in review automation and contributor distribution.

7. **Interoperability via low-friction catalogs wins integrations.** IronClaw's file-driven `providers.json` makes provider additions trivial (#8176) — a pattern that lowers ecosystem-contribution friction. **Action:** design extension points as data files, not code, where possible.

8. **The category is shifting reactive → anticipatory.** Hermes' Proactivity RFC (self-scheduling behind an approval card) signals the frontier: agents that *infer intent* and act ahead of explicit requests, with human-in-the-loop consent. Expect this to define the next competitive cycle.

---

**Bottom line for decision-makers:** OpenClaw remains the reference implementation and the safest bet for production scale — provided you can tolerate its unresolved data-integrity backlog. Hermes and ZeroClaw are the strongest challengers, differentiated on autonomy and security respectively, but both are review-constrained. QwenPaw needs a stabilization sprint before it is release-ready. IronClaw is stable but momentum-dependent. Across all projects, the winning architecture will be the one that treats **credential scoping, memory governance, and explicit failure surfacing** as first-class design constraints — not afterthoughts.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-07** | Source: github.com/nousresearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent shows **high-velocity, healthy-but-fragile** activity on 2026-12-07: 50 issues and 50 PRs were touched in the last 24 hours, with 6 issues closed and 19 PRs merged/closed — a roughly balanced inflow/outflow. However, **44 issues remain open/active** and **no new release shipped**, meaning the pending change surface is accumulating ahead of the next version cut. A striking cluster today is **Kanban worker import-shadowing** (six PRs closed, many originating weeks earlier) — a long-tail bug class that finally converged. Meanwhile, the **Desktop redesign (merged 2026-12-02)** continues to generate a steady stream of regression reports, now consolidated under tracker #163051, with maintainer `teknium1` personally filing/merging multiple polish fixes today.

**Overall assessment:** High maintainer responsiveness and strong triage hygiene; risk is concentrated in Desktop regressions and local-model (Ollama) correctness.

---

## 2. Releases

**No new releases in the last 24 hours.** Latest stable referenced in issues: `v0.23.5 (2026.9.24)` (per #161191). Multiple open issues are *blocked on the next release* (e.g., #136115 stale fork version reporting), suggesting the next cut will carry meaningful fixes but also unresolved P2s.

---

## 3. Project Progress

### Closed/Merged Today — Highlights
The dominant theme was **fixing Kanban worker `sys.path` shadowing** — a family of bugs where a worker spawned with `python -m` in a task workspace (especially a Hermes checkout/worktree) imported the workspace's modules instead of the pinned install, crashing cards on stdlib-name collisions (e.g., `inspect.py`).

| PR | Title | Status |
|---|---|---|
| [#159413](https://github.com/NousResearch/hermes-agent/pull/159413) | fix(kanban): keep the task workspace off the worker client's sys.path | CLOSED |
| [#148789](https://github.com/NousResearch/hermes-agent/pull/148789) | fix(kanban): launch worker client with `-P` so workspace files cannot shadow stdlib | CLOSED |
| [#145518](https://github.com/NousResearch/hermes-agent/pull/145518) | fix(kanban): launch worker client from installed repo root | CLOSED |
| [#143584](https://github.com/NousResearch/hermes-agent/pull/143584) | fix(kanban): spawn with `-P` so a Hermes worktree can't shadow the pinned tree | CLOSED |
| [#138506](https://github.com/NousResearch/hermes-agent/pull/138506) | fix(kanban): keep task cwd off sys.path of module-form workers | CLOSED |
| [#135422](https://github.com/NousResearch/hermes-agent/pull/135422) | fix(kanban): prevent worktree workspace from shadowing hermes_cli/pm | CLOSED |
| [#131693](https://github.com/NousResearch/hermes-agent/pull/131693) | fix(kanban): keep a worker's own workspace off sys.path at boot | CLOSED |
| [#126896](https://github.com/NousResearch/hermes-agent/pull/126896) | fix(kanban): spawn module-form workers with `-P` (duplicate) | CLOSED |

Corresponding issues closed: #142358 (worker dies on `inspect` shadow), #146040 (worker imports Hermes modules from card workspace), #143583 (worktree → "no dependency environment committed"). **This is the single largest stability win of the day** — it retires a recurring Kanban spawn failure class.

Other closures:
- [#165066](https://github.com/NousResearch/hermes-agent/issues/165066) — Windows gateway boot loop (bundled Git's GNU `whoami.exe` shadowing Windows `whoami`).
- [#149408](https://github.com/NousResearch/hermes-agent/issues/149408) — Desktop bot row falsely showing "finished — unread".
- [#164888](https://github.com/NousResearch/hermes-agent/issues/164888) — Desktop composer pill off-centre.

### In-Flight Feature Work (Open PRs)
- [#160119](https://github.com/NousResearch/hermes-agent/pull/160119) — **Native multimodal fast-path** extended to audio, PDF, video + direct-to-model Turn-1 attachments + Settings UI (large surface).
- [#160378](https://github.com/NousResearch/hermes-agent/pull/160378) — Legacy A2A protocol fallback (`tasks/send`) for pre-v1.0 peers.
- [#159307](https://github.com/NousResearch/hermes-agent/pull/159307) — **Security:** tighten `hermes approvals suggest` to reviewed globs only (33 of 134 dangerous classes previously slipped through).
- [#159303](https://github.com/NousResearch/hermes-agent/pull/159303) — **Security:** route `browser_exec` code through the approval gate like `execute_code`.

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|---|---|---|---|
| 1 | [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) — **Proactivity in Hermes** (agent self-schedules jobs w/ approval card) | 15 | Roadmap-defining |
| 2 | [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) — Ollama silently capped at 4096 `num_ctx` | 12 | Core correctness |
| 3 | [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) — WhatsApp bridge HTTP 405 pairing failure (stale WA Web version) | 12 | Integration breakage |
| 4 | [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) — Opt-in for unattended memory consolidation | 11 (👍4) | Privacy/governance |
| 5 | [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) — `sdlc-review` force-load crashes Kanban workers pre-model | 10 | Reliability |

**Underlying needs analysis:**
- **#158538 (Proactivity)** is the most strategically significant thread: it asks Hermes to *infer* scheduling intent ("I have a flight Tuesday") and self-create jobs behind an approval card. This signals the user base wants Hermes to move from **reactive assistant → anticipatory agent**. Expect this to shape the next major roadmap discussion.
- **#43900 / #141641** reveal a persistent **local-model trust gap**: Hermes reads the theoretical GGUF context/served window but doesn't *act* on it, producing silent truncation and garbled retries. Local/self-hosted users are a vocal, technically sophisticated core.
- **#106919** shows **4 upvotes and 11 comments** on a *governance* question — users want transparent, opt-in autonomy for memory mutation, not silent background consolidation.
- **#73700** (WhatsApp) is a pure integration-health problem — an upstream dependency (Baileys/fetchLatestBaileysVersion) is dating the bridge.

---

## 5. Bugs & Stability

Ranked by severity (P2 highest impact below; P3 cosmetic/edge):

### P2 — High Severity

| Issue | Impact | Fix PR exists? |
|---|---|---|
| [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 4096-token cap | Silent truncation, garbled retries — breaks all long local sessions | No known fix PR |
| [#141641](https://github.com/NousResearch/hermes-agent/issues/141641) 64K gate passes when Ollama serves smaller window | Same family as above; gate validates wrong source | No |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp pairing HTTP 405 | Bridge unusable; reconnect loop | No (upstream-caused) |
| [#137365](https://github.com/NousResearch/hermes-agent/issues/137365) Async aux client cache force-closes in-use client | Vision calls fail w/ "Connection error" | No |
| [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) `sdlc-review` force-load crashes workers pre-model | Kanban review lane un-runnable | No |
| [#161191](https://github.com/NousResearch/hermes-agent/issues/161191) `hermes update` never clears on dirty source checkout | SIGTERM-storms gateway, update fenced | No |
| [#158734](https://github.com/NousResearch/hermes-agent/issues/158734) kimi-k3 deferred tool calls send `{}` args | All arg-bearing MCP/plugin tools break on Kimi | No |
| [#151655](https://github.com/NousResearch/hermes-agent/issues/151655) `/memory approve` uses default MemoryStore (2200/1375, not 4000/2500) | Silently clamps configured memory limits | No |
| [#145284](https://github.com/NousResearch/hermes-agent/issues/145284) Memory limit edits don't reach live session | Config change ineffective at runtime | No |
| [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) `state_meta` stores full profile config per session | DB bloat on long-lived installs | No |
| [#164957](https://github.com/NousResearch/hermes-agent/issues/164957) Desktop unsaved SOUL.md freezes all navigation | Complete UI lockout (work-loss risk) | No |
| [#165060](https://github.com/NousResearch/hermes-agent/issues/165060) Wayland/Hyprland stale height → composer off-window | Linux tiling users lose composer | No |
| [#164194](https://github.com/NousResearch/hermes-agent/issues/164194) Workspace pill mis-names folder | Misleading context | No |

### P3 — Lower Severity
[#146369](https://github.com/NousResearch/hermes-agent/issues/146369) (self-duplicate steer injection), [#149921](https://github.com/NousResearch/hermes-agent/issues/149921) (spurious "empty section" warning), [#145102](https://github.com/NousResearch/hermes-agent/issues/145102) (CJK whitespace word counts), [#148137](https://github.com/NousResearch/hermes-agent/issues/148137) (`-cn` provider auth mislabeling), [#145567](https://github.com/NousResearch/hermes-agent/issues/145567) (ACP chat `launch_credentials_unavailable`), [#164875](https://github.com/NousResearch/hermes-agent/issues/164875), [#165274](https://github.com/NousResearch/hermes-agent/issues/165274).

**Stability read:** The **Ollama context family** (#43900, #141641) and **Desktop redesign regressions** (cluster under #163051) are the two biggest open stability risks. None of the P2 items above have linked fix PRs as of this snapshot.

---

## 6. Feature Requests & Roadmap Signals

**Strong candidates for next release (high traction + maintainer engagement):**

1. **Proactivity / self-scheduling** ([#158538](https://github.com/NousResearch/hermes-agent/issues/158538), 15 comments) — authored by `teknium1` (maintainer). Highest-probability roadmap item.
2. **Native multimodal fast-path** — PR [#160119](https://github.com/NousResearch/hermes-agent/pull/160119) already open (audio/PDF/video, direct-to-model attachments). Likely shipping soon.
3. **Opt-in memory consolidation** ([#106919](https://github.com/NousResearch/hermes-agent/issues/106919), 4 👍) — governance feature, moderate momentum.
4. **Legacy A2A fallback** ([#160378](https://github.com/NousResearch/hermes-agent/pull/160378)) — interop for legacy servers; low risk, likely to land.
5. **`/images` TUI command + safe pending-image clearing** ([#165276](https://github.com/NousResearch/hermes-agent/pull/165276)) — quality-of-life, opened today.
6. **Security hardening** — approval-glob tightening ([#159307](https://github.com/NousResearch/hermes-agent/pull/159307)) and `browser_exec` gating ([#159303](https://github.com/NousResearch/hermes-agent/pull/159303)) indicate a **security-conscious release theme**.

**Prediction:** Next version likely = multimodal attachments + Kanban spawn fix (already merged) + security hardening + a batch of Desktop redesign polish.

---

## 7. User Feedback Summary

**Pain points (real, recurring):**
- **Local model users feel mis-served:** Ollama context is read but not enforced (#43900, #141641) — users explicitly report *silent* truncation with no warning, which erodes trust in self-hosted workflows.
- **Update experience on source installs is rough:** #161191 documents three `hermes update` re-runs in one evening, each fencing the gateway and SIGTERM-storming it. #136115 shows stale version detection on fork clones. Source-install users are a committed segment being let down.
- **Desktop redesign is generating regression fatigue:** cluster of UI issues (unsaved-draft navigation lockout #164957, off-window composer #165060, tabs reopening wrong #165275, model name disappearing on narrow layouts #165263). Beta reporters are actively filing with screenshots — engagement is good, but polish debt is visible.
- **Integration reliability:** WhatsApp pairing (#73700) and ACP-created chats (#145567) break continuity across clients.
- **Governance appetite:** The memory-consolidation opt-in thread (#106919) shows users *want* autonomy but demand transparency and default-safe approval gates — a mature user base thinking about trust.

**Satisfaction signals:** Rapid maintainer response (many issues → same-day PRs from `teknium1`), consolidated regression trackers, and security-conscious PRs suggest an actively steward‑ed, responsive project — dissatisfaction is mostly *specific* rather than *structural*.

---

## 8. Backlog Watch

Long-standing, important, and still unanswered (attention warranted):

| Issue | Age | Why it matters |
|---|---|---|
| [#43900](https://github.com/NousResearch/hermes-agent/issues/43900) Ollama 4096 cap | Since **2026-06-11** (~6 months) | Foundational correctness for local models; 12 comments, still no fix PR |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp HTTP 405 | Since **2026-07-29** (~4 months) | Complete integration outage; upstream-caused but needs a mitigation strategy |
| [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) Memory consolidation opt-in | Since **2026-09-09** (~3 months) | Needs a decision; tagged `needs-decision`; 4 👍 |
| [#137365](https://github.com/NousResearch/hermes-agent/issues/137365) Aux client loop-close | Since **2026-10-12** (~2 months) | Cross-event-loop async bug; vision failures |
| [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) `sdlc-review` force-load crash | Since **2026-10-25** (~6 weeks) | Blocks Kanban review lane entirely |
| [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) `state_meta` bloat | Since **2026-11-07** (~1 month) | Long-lived install performance degradation |
| [#136115](https://github.com/NousResearch/hermes-agent/issues/136115) Fork-clone stale version | Since **2026-10-10** (~2 months) | Blocks plugin install version gating |

**Maintainer call to action:** The **Ollama context family (#43900/#141641)** and **WhatsApp bridge (#73700)** are the two longest-lingering high-impact items. Both are tagged P2 with real user impact, and neither has a linked fix PR — they deserve explicit scoping decisions in the next cycle.

---

*Digest generated from GitHub data snapshot 2026-12-07. Comment counts reflect the snapshot; PR comment counts were unavailable (`undefined`) for most entries.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-07

## 1. Today's Overview

IronClaw is in a quiet period today, with zero pull request activity and no new releases. The only recorded activity in the last 24 hours is a single open issue (#8176) requesting the addition of OpenAny as a built-in OpenAI-compatible LLM provider. With no merged PRs, no closed issues, and no code movement, overall project activity is **low to minimal** for this cycle. The absence of PR throughput may reflect maintainer bandwidth constraints or a lull between release cycles. The one incoming issue, however, signals continued external interest in expanding IronClaw's provider ecosystem.

## 2. Releases

No new releases were published in the last 24 hours. There are no changelog, breaking-change, or migration notes to report.

## 3. Project Progress

No pull requests were merged, closed, or updated in the last 24 hours. No features advanced, and no fixes landed during this window. Project velocity for the day is effectively **zero**.

## 4. Community Hot Topics

**Issue #8176 — feat: add OpenAny as a built-in OpenAI-compatible LLM provider**
- Author: siopenany | Status: OPEN | Created/Updated: 2026-12-06 | Comments: 0 | 👍: 0
- Link: [nearai/ironclaw Issue #8176](https://github.com/nearai/ironclaw/issues/8176)

Although this is the only active item and has no comments or reactions yet, it is the sole community signal today. The request asks for OpenAny — a "Business-to-Agent (B2A) Gateway" that connects AI agents to models, data APIs, and tools — to be added as a first-class entry in the built-in provider catalog at `crates/domains/ironclaw_llm/assets/providers.json`, alongside io.net, Together, and MiniMax.

**Underlying need:** This issue reflects a broader demand for **provider interoperability and consolidation**. Users want a single credential/key to route agents across multiple model and tool backends, reducing integration friction. The fact that the request targets the built-in catalog (rather than a plugin) suggests users expect zero-config, out-of-the-box provider support.

## 5. Bugs & Stability

No bugs, crashes, or regressions were reported in the last 24 hours. Stability indicators are neutral today.

## 6. Feature Requests & Roadmap Signals

One feature request is active today:

- **Add OpenAny as a built-in OpenAI-compatible LLM provider** ([#8176](https://github.com/nearai/ironclaw/issues/8176))

**Prediction:** Because IronClaw's provider catalog is file-driven (`providers.json`), this addition is likely low-effort and could land in a near-term patch or minor release — provided the OpenAny endpoint is genuinely OpenAI-API-compatible and maintainers accept third-party provider entries. If accepted, expect it grouped with other provider additions rather than shipped as a standalone release highlight. There is insufficient data today to predict other roadmap items.

## 7. User Feedback Summary

**Pain point / use case:** The sole feedback item centers on reducing multi-provider friction. The requester positions OpenAny as a unified gateway that lets agents reach "models, data APIs, and tools—with one key." This points to a real user need: **avoiding per-provider credential sprawl and integration overhead**.

**Satisfaction/dissatisfaction:** No explicit praise or complaints were logged today. Sentiment is neutral-to-constructive — a feature request rather than a bug report, which generally indicates the project is functional enough that users are focused on expansion rather than breakage.

## 8. Backlog Watch

There are **no long-unanswered issues or PRs** flagged in today's data. The single open issue (#8176) was created just one day ago (2026-12-06) and therefore does not yet qualify as backlog. 

**Watch note:** If #8176 remains without a maintainer response or triage label over the coming days, it should be flagged — a brand-new contributor's first issue going unanswered can dampen future community participation. Maintainers may want to acknowledge it promptly and indicate whether third-party provider additions are in scope.

---

### Health Summary

| Signal | Status |
|---|---|
| PR throughput | ⬜ None (0 merged/closed) |
| Issue inflow | 🟢 Low (1 new, constructive) |
| Release cadence | ⬜ None this cycle |
| Stability | 🟢 No regressions reported |
| Community engagement | 🟡 Minimal (0 comments/reactions) |

**Bottom line:** IronClaw shows a quiet, stable day with no code movement but one promising ecosystem-expansion request. The project's health is not in question on the basis of a single low-activity day, but sustained zero-PR periods would warrant attention to maintainer responsiveness and contributor momentum.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-07

## 1. Today's Overview

QwenPaw is in a **high-activity, high-churn state** with no new releases. In the last 24 hours, **13 issues** were updated (12 open/active, only 1 closed) and **21 PRs** were touched — **all 21 remain open with zero merged or closed**. The issue mix skews heavily toward Windows-specific channel bugs (QQ delivery, `send_file_to_user`, reload failures, logging) filed largely by a single reporter (`leemwood`), suggesting a concentrated QA sweep of the 2.3.0.post1/2.3.1-beta.2 Windows desktop build. Two cross-cutting regressions stand out: the **~30× transcript store bloat** (#9061) and **all `pull_request_target` CI workflows failing to start** since 2026-12-02 (#9095), the latter of which blocks branch-protection gating for every incoming PR. With no merges today, the maintainer queue is growing rather than draining — a healthy signal of engagement but a **potential review bottleneck**.

## 2. Releases

**None.** No new releases in the last 24 hours. The latest publicly referenced builds are `2.3.0.post1` (stable desktop) and `2.3.1-beta.2` (beta), and many of today's reports originate from the beta, indicating active pre-release validation.

## 3. Project Progress

**No PRs were merged or closed today** (0 of 21). However, several open PRs directly target today's top bugs, indicating fixes are queued:

- **#9094** `fix(reload): drain pathless history stores instead of raising` — closes #8969 (channel config hot-reload failure). [Link](https://github.com/agentscope-ai/QwenPaw/pull/9094)
- **#9097** `fix(console): restore the running indicator in the tab favicon` — reverts #8829, closes #9096 regression. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9097)
- **#9090** `fix(chats): guard optimistic history cursors and cap resume retries` — fixes #9071. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9090)
- **#9081** `feat(app): gzip text-based Console assets` — closes #9080 (perf). [Link](https://github.com/agentscope-ai/QwenPaw/pull/9081)
- **#9088** `fix(browser): preserve explicit timeout=0 in wait handlers` — closes #9015. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9088)
- **#9089** `docs(config): explain cdp_url and identity` — closes #9075. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9089)

Net effect: **no shipped progress today**, but a substantial fix pipeline is staged.

## 4. Community Hot Topics

Ranked by comment activity:

1. **#9061 — Transcript store bloats legacy history ~30×** (3 comments) — 203 MB `history.db` → **6.0 GB** across per-chat DBs, single chat 5.7 GB. Data-migration correctness and storage-cost concern. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9061)
2. **#9103 — Console clips wide markdown tables** (2 comments, **CLOSED**) — `display:block` lost on table override, truncating paragraphs too. Only closed item today. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9103)
3. **#9077 — ValidationError on null usage fields** (2 comments) — every model turn fails via `agent2api` provider. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9077)
4. **#8969 — Channel config save fails to hot-reload** (2 comments) — HTTP 200 but workspace stays stale. [Link](https://github.com/agentscope-ai/QwenPaw/issues/8969)

**Underlying needs:** users are running **long-lived, large-history deployments** and multi-channel (QQ) setups; they need migration safety, storage predictability, and config changes that apply without restart.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| 🔴 Critical | [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | **All `pull_request_target` workflows fail (`startup_failure`, 0 jobs)** since 2026-12-02 — CI/branch-protection blind spot | No |
| 🔴 Critical | [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | **~30× DB bloat** on migration; single chat hits 5.7 GB | No |
| 🔴 Critical | [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) | Unbounded `full_history=true` saturates backend; large sessions **can't recover via `/new`** | No |
| 🟠 High | [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | **Channel delivery errors cancel the entire agent turn**, answer lost | No |
| 🟠 High | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | Every model turn fails via `agent2api` on null usage fields | No |
| 🟠 High | [#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100) | `send_file_to_user` fails on Windows (`\\?\`→`/?/`), **reports success then kills turn** | No |
| 🟠 High | [#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101) | QQ channel **silently drops all group messages** with `require_mention=true` | No |
| 🟡 Medium | [#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099) | Graceful reload fails (`SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`), restart needed | #9094 (partial) |
| 🟡 Medium | [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) | Channel config save no-ops the running workspace | #9094 |
| 🟡 Medium | [#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) | Plugin worker logging broken; stderr mangles UTF-8 | No |
| 🟢 Low | [#9096](https://github.com/agentscope-ai/QwenPaw/issues/9096) | Regression: tab favicon running indicator removed | #9097 |

**Pattern:** a cluster of Windows/QQ channel-plugin defects (logging, mention detection, path handling, reload) share a root theme — **the channel/plugin runtime is under-tested on Windows and lacks resilient error isolation** (delivery failures should not cancel turns).

## 6. Feature Requests & Roadmap Signals

- **#9085** — Scheduled-task "target session ID" dropdown should show conversation names and expose a copyable `session_id` (currently bare UUIDs, and the right-click copy returns a different `id`). [Link](https://github.com/agentscope-ai/QwenPaw/issues/9085) — *High likelihood for next console release*; small, well-scoped UX fix.
- **#8061** — Let custom gateways declare OpenAI prompt-cache params. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8061) — cost/perf optimization for self-hosted gateways.
- **#8434** — Quick Add Model button in Models page. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8434) — reduces model-add flow from 5 interactions to fewer.
- **#8328** — Offline Docker image with Office/PDF toolchain. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8328) — air-gapped/enterprise deployment signal.

**Prediction:** #9085 (session-name UX) and the favicon revert (#9097) are the most likely near-term inclusions; storage/CI fixes (#9061, #9095) are gating issues that may force a `2.3.1` patch.

## 7. User Feedback Summary

- **Pain points:** Windows desktop users face a **compounding set of channel/plugin failures** — group messages silently dropped, file sends failing while reporting success, broken logging making diagnosis take "hours." Long-lived users face **runaway storage** (30× growth) and **unrecoverable saturated sessions**.
- **Satisfaction signals:** #9103 (markdown table clipping) was **closed same-cycle**, showing responsive triage on console rendering.
- **Dissatisfaction drivers:** silent failures (config saves that no-op, drops with no error) and **misleading success reporting** (#9100) erode trust more than hard crashes.
- **Use cases:** long-lived multi-channel assistants (QQ groups), self-hosted gateway integrations, Windows desktop deployments, scheduled tasks.

## 8. Backlog Watch

Long-open items needing maintainer attention:

- **#8061** (created 2026-09-30, ~68 days) — prompt-cache params for custom gateways; under review, stalled. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8061)
- **#7066** (created 2026-08-16, ~113 days) — persist rotated OAuth2 `refresh_token`; first-time contributor, still open. [Link](https://github.com/agentscope-ai/QwenPaw/pull/7066)
- **#8328** (created 2026-10-19) — offline Docker variant; first-time contributor awaiting review. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8328)
- **#8133** (created 2026-10-08) — CJK emphasis boundary fix in chat Markdown; `size/XL`, under review. [Link](https://github.com/agentscope-ai/QwenPaw/pull/8133)
- **#9095** — CI `pull_request_target` outage is the **highest-priority backlog item**; while unresolved, no PR can be properly gated, which may explain the zero-merge day. [Link](https://github.com/agentscope-ai/QwenPaw/issues/9095)

**Health verdict:** Community engagement is strong and reports are detailed/reproducible, but **zero merges + broken CI + a 30× storage regression** signal a project that needs a stabilization sprint before the next release. The fix pipeline exists; the bottleneck is review/merge throughput.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-07

## 1. Today's Overview

ZeroClaw remains in a highly active development phase, with 18 issues and 50 PRs updated in the last 24 hours. Activity is skewed toward long-running feature work: 33 PRs remain open, many of them large (size:XL) credential/vault/SSH scoping efforts from a single prolific contributor (CastelloBrancoTecnologia). Seven issues were closed today, mostly minor S3 bugs, indicating steady triage throughput. No new releases were cut, and the open PR backlog continues to grow, with several XL PRs now open for over three weeks. Overall project health is good on throughput, but there are early signals of review bottleneck and contributor concentration risk.

## 2. Releases

No new releases in the last 24 hours. The latest referenced version in the wild remains `zeroclaw 0.9.0 (6c78ba5)`.

## 3. Project Progress

Seven issues were closed today, largely small-to-medium stability fixes:

- **#12746 [CLOSED]** — Chat message box focus restoration after reconnect ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12746))
- **#12969 [CLOSED]** — Clarified memory backend labels for inert per-agent selectors ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12969))
- **#12956 [CLOSED]** — Empty skill directory no longer permanently blocks a skill name ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12956))
- **#12943 [CLOSED]** — Empty channel section with no `schema_version` no longer becomes a broken default alias ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12943))
- **#12045 [CLOSED]** — Response bodies from user/LLM-controlled URLs are now size-capped before buffering ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12045)) — *security-relevant*
- **#10316 [CLOSED]** — SOP step-budget exhaustion no longer overwrites accepted cancellations as Failed ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/10316))
- **#12649 [CLOSED]** — Channel-routed tools no longer registered when the channel does not exist ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12649))

On the PR side, 17 PRs were merged/closed. Notably, **#12418 [CLOSED]** (`fix(ssh): keep the Python task helper agent-only`) landed, tightening the SSH tool surface ([link](https://github.com/zeroclaw-labs/zeroclaw/pull/12418)). The bulk of merged work remains small-to-medium fixes; the large scoped-credential feature stack (PRs #12408, #12481, #12482, #12517, #12596, #12659, #12695) is still open and advancing incrementally.

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#12422 RFC: Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | 18 | Highest-engagement thread; security-model RFC |
| [#12373 WebUI credential management & scoped secret refs](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | 6 | Direct consumer of the RFC |
| [#11711 Trimming deletes older turns from session store](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) | 5 | Data-loss bug |
| [#12746 Chat focus bug (closed)](https://github.com/zeroclaw-labs/zeroclaw/issues/12746) | 3 | UX regression, resolved |
| [#7342 Azure OpenAI identity-based auth](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | 2 | Enterprise auth request |

**Underlying need:** The community's dominant concern is **credential scoping and secret management** — how to let agents act on behalf of operators without exposing secrets to the model, chat, or skill text. The #12422 RFC and #12373 feature are the anchor points for a large, coordinated PR stack. This is a security-model-level concern, not cosmetic, and it is driving the majority of open XL PRs.

## 5. Bugs & Stability

Ranked by severity as reported:

**S2 — Degraded behavior**
- **#13119** — Channel breadcrumb record stays `true` after first history row stops being trim marker ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/13119)) — *new today, no fix PR yet*
- **#13116** — `glob_search` skips absolute-pattern gate for `~/…` and `C:\…` patterns ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/13116)) — *new today; fix PR #13120 already open* ✅
- **#13094** — Tool schema cleaning drops constraints beside `anyOf`/`oneOf` ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/13094))
- **#11711** — Trimming long conversation permanently deletes older turns from session store ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11711)) — *data-loss class, open since Oct 13*

**S3 — Minor**
- **#12817** — Windows locked-swap tests fail intermittently with os error 32 ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12817)) — *flaky CI, ongoing*

**Assessment:** Two new S2 bugs filed today, but one already has a matching fix PR (#13120). The persistent concern is #11711 — a data-loss bug in session persistence that has been open ~8 weeks without a linked fix. This is the highest-priority stability item to watch.

## 6. Feature Requests & Roadmap Signals

- **#13107** — Retire `runtime.kind = "cloudflare"` and refuse unknown runtime kinds ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/13107)) — *config-hygiene, likely quick win*
- **#13088** — Telegram topic-only `trusted_groups` entries ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/13088)) — *channel granularity, active discussion*
- **#7342** — Azure OpenAI identity-based auth ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/7342)) — *enterprise blocker, open since June, tagged `status:accepted`*
- **#12373** — Write-only WebUI credential management ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373))
- **#11891** — RFC: Inbound A2A streaming and task lifecycle ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11891))

**Prediction:** The scoped-credential stack (RFC #12422 + #12373) is the most likely candidate for the next minor release once the dependent PRs land. #13107 (retire `cloudflare` runtime kind) is small and low-risk, likely to ship quickly. Azure OpenAI identity auth (#7342) is an accepted enterprise ask but has stalled — it may slip unless a maintainer picks it up.

## 7. User Feedback Summary

- **Pain point — secret exposure:** Operators want to grant agents scoped authority without handing over underlying credentials. This is the clearest, most-articulated user need in the tracker, led by CastelloBrancoTecnologia's RFC and PR stack.
- **Pain point — session data loss:** #11711 reports that context-budget trimming *permanently deletes* older turns. This is a trust-eroding bug for anyone relying on session history.
- **Pain point — enterprise auth friction:** #7342 highlights Azure subscription policies that forbid API-key auth, forcing identity-based auth — a hard blocker for some deployments.
- **Satisfaction signals:** Fast triage on S3 bugs (multiple closed within days of filing) and rapid PR authoring (fix PR #13120 filed same day as bug #13116) suggest a responsive core. The friction is in *review throughput*, not authoring.

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#11711 Session trim data loss](https://github.com/zeroclaw-labs/zeroclaw/issues/11711) | ~8 weeks | Data-loss bug, no linked fix |
| [#7342 Azure OpenAI identity auth](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | ~6 months | Accepted but stalled; enterprise blocker |
| [#11891 A2A streaming RFC](https://github.com/zeroclaw-labs/zeroclaw/issues/11891) | ~7 weeks | Cross-cutting architecture RFC, low engagement |
| [#11847 Native Rust XMPP channel PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) | ~7 weeks | `needs-maintainer-review`, `risk:high`, XL |
| [#11869 Task-owned SSH transport reuse PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11869) | ~7 weeks | `needs-maintainer-review`, `risk:high`, XL |
| [#12408 Scoped HTTP credentials PR](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) | ~3 weeks | `needs-author-action`, `risk:high`, XL |

**Health note:** The project's principal risk is not inactivity but **review concentration**. A single contributor (CastelloBrancoTecnologia) authors the majority of open XL PRs, several of which have sat for 3+ weeks awaiting review. Clearing the `needs-maintainer-review` queue — especially #11847, #11869, and the scoped-credential stack — would materially improve merge velocity and reduce contributor burnout risk.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*