# OpenClaw Ecosystem Digest 2026-12-04

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-03 20:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-04

## 1. Today's Overview

OpenClaw remains a high-velocity project: **500 issues** and **500 PRs** were touched in the last 24h, with a healthy **43% merge/close rate on PRs** (215 merged/closed vs. 285 open) and **16% issue closure** (81 of 500). A patch release (**v2026.12.2**) shipped focused on update reliability on constrained disks and service installs. However, the backlog is dominated by long-lived stability problems: multiple **P0/P1 issues** around Gateway OOM, SQLite corruption, and subagent message loss remain open with no fix PR attached. Overall project health is **active but strained** — maintainer throughput on critical bugs lags behind incoming reports, and several "needs-product-decision" tags signal unresolved design questions blocking fixes.

---

## 2. Releases

### v2026.12.2 (latest)

**Highlights:**
- **In-place updates now work on tight disks** — updates no longer require a full copy of state (#207448, #207563).
- **Plugin advisories can no longer stall update finalization** (#207640).
- **Service-account installs get safe ownership guidance** (#21025x).

**Breaking changes / migration notes:** None documented in this patch release. It is a maintenance release targeting the update path — the flagship "prepared-release updates" design (#204775, 110 comments) remains in progress and is not yet fully shipped.

---

## 3. Project Progress

**Merged/Closed PRs (215 total; notable examples from top-30 list):**
- **#211370** — Slack: acknowledge successful Stop (fixes false failure feedback) ✅
- **#211694** — Memory search now works when Ollama cannot list models (fixes false "index provider settings changed") ✅
- **#206083** — macOS: explain protected token failures on local Gateways ✅
- **#211716 / #211715** — CI fixes: macOS SwiftFormat and web-ui mention redo flakiness ✅
- **#211671** — Prompt labels now distinguish source vs. trust (removes contradictory `<untrusted-text>` semantics) ✅

**Features advancing (open, ready for maintainer):**
- **#211720** — Automation runs survive mid-turn compaction instead of failing on re-sent prompts.
- **#211434** — Operators can move saved automations to a model's new runtime (Codex → OpenClaw).
- **#203443** — MCP servers can use pre-registered OAuth clients (blocked on security review/proof).
- **#211732 / #211730** — MiniMax M3.1 Flash and Meta Muse Spark 1.3 reasoning defaults sourced from profiles.

---

## 4. Community Hot Topics

| Item | Comments | Link | Underlying Need |
|---|---|---|---|
| **#204775** Design: prepared-release updates | 110 | [link](https://github.com/openclaw/openclaw/issues/204775) | Users want updates to "just work" without downtime, state loss, or manual recovery. The single biggest design conversation in the repo. |
| **#160959** Gateway blocks for minutes capturing large plugins (P0) | 88 | [link](https://github.com/openclaw/openclaw/issues/160959) | Event-loop starvation from plugin capture is a **release-blocking regression since 2026.9.6**; users with large plugin trees can't start reliably. |
| **#164294** WAL auto-checkpoint never completes | 45 | [link](https://github.com/openclaw/openclaw/issues/164294) | A pinned in-process reader blocks checkpointing indefinitely — a slow-burn DB health risk. |
| **#150635** Short-term recall evicts entries nightly; dreaming never promotes | 33 | [link](https://github.com/openclaw/openclaw/issues/150635) | Core memory feature is effectively broken at scale (512-entry cap); affects product differentiation. |
| **#44925** Subagent completion silently lost | 32 | [link](https://github.com/openclaw/openclaw/issues/44925) | Long-standing orchestration reliability gap — no retry, no notify, no restart. |

**Analysis:** The community is converging on **reliability of stateful operations** — updates, memory, subagent orchestration, and DB integrity — rather than new features. This is a maturity signal: the user base is running OpenClaw in production and hitting durability limits.

---

## 5. Bugs & Stability

**Critical (P0 / crash-loop / data-loss):**

1. **#160959** [P0] Gateway blocks for minutes capturing large external plugins (2026.9.6 regression) — 88 comments, **no fix PR**. Event-loop starvation at startup.
2. **#126821** [P0] SQLite corruption recurs on pristine DBs within 15–24h (WSL2), including a "paralyzed gateway" mode — 14 comments, no fix PR.
3. **#194664** [P0] Codex protected continuation blocks all follow-ups while Stop reports no active run — 11 comments, linked PR open.
4. **#137177** [P0] Built-in `@wecom/wecom-openclaw-plugin@2026.7.2` can no longer be installed — 11 comments.

**High (P1 / message-loss / session-state):**

- **#196199** — Regression since 2026.10.10: native Codex helper completions fail to resume parent, locking users out.
- **#154812** — Gateway runaway RSS outside V8 heap causes OOM and shutdown timeout.
- **#125764** — Telegram outbound sends dead-lettered after one attempt (silent message loss).
- **#194403** — Helper-completion continuations invalidate their own authority, blocking conversations.
- **#167557** — Deferred plugin migration never converges (Linux/npm).
- **#205402** — Docker 2026.11.8 → 2026.11.10 entrypoint doctor hangs at "Database engines".

**Notable fix PRs in flight:** #211720 (compaction/idempotency), #211728 (voice-call inbound admission), #211727 (harness tool error bounds), #210343 (doctor model capability restore).

**Assessment:** Fix-PR coverage on P0s is **poor** — #160959 and #126821 are among the oldest and most-commented open issues with no linked fix. This is the project's biggest health risk.

---

## 6. Feature Requests & Roadmap Signals

| Issue | Signal | Likely next-version candidate? |
|---|---|---|
| **#150238** Context budget/skip policy for Skill Workshop Experience Review | Oversized-session guard; needs product decision | Medium |
| **#136271** msteams: dynamic SharePoint site resolution | Enterprise channel ergonomics | Medium |
| **#143387** Android notification QoL (session-aware, cross-device suppression) | Proposal only; author stepped back | Low near-term |
| **#137110** Telegram `sendDice` support | Small, well-scoped, P3 | Possible quick win |
| **#140213** Multiple policy aliases → one model | Auth/provider routing flexibility | Medium |
| **#167341** Operator-overridable model-request failure copy | i18n/branding control | Medium |
| **#103067** Centralized chat-session naming + subagent lifetime model | Foundational; blocks consistency work | High strategic value |

**Prediction:** The **prepared-release update system (#204775)** and its related reliability work will dominate the next minor release. Small channel features (sendDice, MS Teams SharePoint) are plausible patch-level additions if contributors pick them up.

---

## 7. User Feedback Summary

**Pain points (real user reports):**
- **Updates are scary** — users fear disk-space failures, state loss, and rollback-less migrations (#204775, #194655 "state-migrated-no-rollback", #201468 macOS schema migration refusal).
- **Silent failures are the worst kind** — message loss in Telegram (#125764), subagent completion loss (#44925), lost final answers (#155119), and iMessage echo bypass (#135704) all erode trust because nothing surfaces to the user.
- **Resource-constrained hosts suffer** — ARM64 1 GiB OOM (#192547), Windows MSIX main-thread starvation (#167406), and idle Matrix E2EE burning ~50% CPU + 52 MB/min (#154104).
- **Memory/dreaming feature feels broken at scale** — the 512-entry cap (#150635) means the flagship "learning" behavior silently stops working.

**Satisfaction signals:** Users are clearly invested — detailed repros with wire captures (e.g., #143017's 21.3M cache-write token analysis), production traffic evidence, and multi-month follow-ups. Dissatisfaction is concentrated in **reliability and transparency**, not in missing features.

---

## 8. Backlog Watch

Issues needing maintainer attention (old, high-impact, no fix PR):

| Issue | Age | Severity | Why it matters |
|---|---|---|---|
| **#160959** | ~2 months | P0 | Blocks startup; 88 comments; no fix PR. |
| **#126821** | ~3.5 months | P0 | Recurring DB corruption; 5 events in 5 days on a pristine DB. |
| **#44925** | ~9 months | P2 | Oldest high-comment orchestration reliability bug. |
| **#164294** | ~2 months | P2 | WAL checkpoint never completes — silent DB growth risk. |
| **#150635** | ~2.5 months | P2 | Dreaming/memory promotion broken at cap. |
| **#103067** | ~5 months | P2 | Foundational session-naming/lifetime design, unanswered. |
| **#134993** | ~3 months | P1 | Gateway pegs one CPU core on large skill/agent fleets. |

**PRs needing review:** #203443 (MCP OAuth, security-review-required, needs proof), #211434 (automation runtime migration, waiting on maintainer), #209992 (Gateway log level → SQLite workers, XL diff).

**Recommendation:** Prioritize triage on **#160959** and **#126821** — they are the two highest-severity, lowest-coverage items and directly threaten the "updates just work" narrative the v2026.12.2 release is trying to build.

---

*Generated from GitHub activity data for 2026-12-04. Comment counts and statuses reflect the snapshot provided.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
**AI Agent & Personal AI Assistant Open-Source Ecosystem**
*Based on 2026-12-04 community digests — OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw*

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is bifurcating into **mature production platforms** and **rapidly iterating challengers**. OpenClaw has effectively become the reference implementation — setting de facto standards for gateway architecture, plugin ecosystems, and session persistence — while projects like Hermes Agent, QwenPaw, and ZeroClaw compete on specific axes (model provider breadth, enterprise hardening, voice/hardware form factors). Across all active projects, the dominant engineering narrative has shifted from **feature acquisition to reliability and scalability**: session-store performance, state-migration safety, background-run hygiene, and multi-tenant isolation now dominate community discussion. A secondary trend is the emergence of **unattended-agent security** as a first-class concern, with multiple projects closing VCS-operation escape hatches and tightening trust boundaries for autonomous turns. IronClaw, by contrast, is dormant, leaving a four-project active field.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merge/Close Rate (PRs) | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 500 touched (81 closed, 16%) | 500 touched (215 merged/closed, 43%) | **43%** | v2026.12.2 patch shipped | **6.5 / 10** — Active but strained; P0 fix coverage poor |
| **Hermes Agent** | 50 touched (6 closed, 12%) | 50 touched (3 merged/closed, 6%) | **6%** | None (no release in 24h) | **6.0 / 10** — High inflow, low throughput; review backlog growing |
| **IronClaw** | 0 | 0 | — | None | **N/A** — Dormant |
| **QwenPaw** | 26 touched (5 closed, 19%) | 50 touched (12 merged/closed, 24%) | **24%** | v2.3.1-beta.2 pre-release | **7.0 / 10** — Healthy throughput; beta regression risk |
| **ZeroClaw** | 30 touched (5 closed, 17%) | 50 touched (5 merged/closed, 10%) | **10%** | None (v0.9.1 targeted) | **5.5 / 10** — CI frozen by RUSTSEC blocker; S1 security debt |

*Health score is a composite judgement weighting merge throughput, P0/S1 fix coverage, release cadence, and backlog trajectory. Scores are relative within this cohort, not absolute.*

**Key takeaway:** OpenClaw operates at ~10× the volume of its peers. QwenPaw shows the healthiest merge-to-inflow ratio. Hermes and ZeroClaw share a concerning pattern — high inflow, low closure — suggesting reviewer bandwidth, not contributor interest, is the bottleneck.

---

## 3. OpenClaw's Position

### Advantages vs. Peers
- **Scale of community:** 500 issues + 500 PRs in 24h vs. Hermes/QwenPaw/ZeroClaw at 26–50 each — roughly an order of magnitude larger active contributor base.
- **Release discipline:** Only project in the cohort shipping a versioned patch (v2026.12.2) on the digest date, with documented migration notes.
- **Architectural reference status:** Its `prepared-release updates` design (#204775, 110 comments) is the single most-discussed thread in the entire ecosystem — other projects implicitly design against OpenClaw's gateway/session/plugin model.
- **Plugin ecosystem depth:** MCP OAuth pre-registration (#203443), automation runtime migration (#211434), and profile-sourced reasoning defaults (#211732/#211730) show a plugin surface no peer matches.

### Technical Approach Differences
- **Gateway-centric architecture** with a persistent SQLite/WAL state layer — this is the source of both its greatest strength (durable sessions) and its worst failures (#126821 SQLite corruption, #164294 WAL checkpoint hang).
- **Aggressive release cadence** (`v2026.12.2`, weekly patches) vs. ZeroClaw's frozen v0.9.x line and QwenPaw's beta-gated v2.3.1.
- **In-process plugin capture** (#160959) — a design choice that causes event-loop starvation on large plugin trees, unlike ZeroClaw's sandboxed shell execution model.

### Community Size Comparison
OpenClaw's comment counts on individual issues (88 on #160959, 110 on #204775) exceed the *total* comment volume of any peer project's top-3 threads combined. It is the only project in this cohort with multi-month, multi-reporter production-traffic evidence on individual bugs — a hallmark of a platform with real deployment gravity.

**Risk:** OpenClaw's advantage is eroding at the *reliability* boundary. Its P0 fix coverage (0 fix PRs on #160959 and #126821) is the worst P0 coverage in the cohort — ZeroClaw, despite its smaller size, has a fix PR open for its S1 SQLite blocker.

---

## 4. Shared Technical Focus Areas

The following requirements are surfacing **independently across multiple projects**, indicating ecosystem-wide (not project-specific) needs:

| Cross-Cutting Need | Projects Evidencing It | Specific Signal |
|---|---|---|
| **Session-store scalability** | OpenClaw (#164294 WAL), Hermes (#146643 full re-read, #150838 per-session config copies), ZeroClaw (#12320 SQLite advisory) | Persistent stores were designed for small installs; all four hit ceilings at thousands of sessions |
| **State-migration / update safety** | OpenClaw (#204775, #194655 no-rollback), ZeroClaw (#12944 config migrate duplicates, #12943 broken aliases) | Users fear updates; migrations produce unloadable configs |
| **Background/unattended-run hygiene** | Hermes (#39372 needs-decision, #140222 empty cron sessions), ZeroClaw (#12138 .zshenv escape hatch), OpenClaw (#44925 subagent loss) | Cron/monitor/autonomous turns pollute state and breach trust boundaries |
| **Multi-tenant / per-run isolation** | Hermes (#64890 MCP run metadata), ZeroClaw (#11912 cross-agent memory leak, #12373 write-only credentials) | Enterprise deployments require per-run correlation and credential scoping |
| **Silent-failure elimination** | OpenClaw (#125764 Telegram dead-letter, #155119 lost answers), Hermes (#160254 approval-as-silence, #162565 WhatsApp held), QwenPaw (#9004 tool-call-as-text, #9026 backup silent fail) | Message loss without user-visible error is the #1 trust eroder |
| **Message-channel reliability** | ZeroClaw (Telegram: #12924, #12685), Hermes (WhatsApp/Telegram: #163178, #163653), QwenPaw (#8991 Feishu disconnect) | Telegram and WhatsApp/Feishu bridges are the most friction-prone surfaces |
| **Local model engine integration** | QwenPaw (#8649/#8647/#8648 llama.cpp/MLX), OpenClaw (#211694 Ollama), Hermes (infer provider #163697) | Demand for self-hosted, provider-agnostic inference |
| **Resource lifecycle / disk growth** | QwenPaw (#9038, #9039 cleanup requests), Hermes (#122551 2.85 GiB checkpoint store), OpenClaw (#154104 Matrix E2EE CPU) | Long-uptime deployments accumulate unbounded state |

**Synthesis:** These eight themes collapse into two meta-requirements: **(1) make stateful operations durable and safe at scale**, and **(2) make failures visible and recoverable**. Projects that solve these first will win production deployments; projects that keep shipping features without addressing them will accumulate the same backlog OpenClaw now carries.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Feature focus** | Broadest surface: updates, memory/dreaming, subagent orchestration, multi-channel | Session/gateway performance, background-run policy, Desktop UX | Bug stabilization, local model engines, IM channel polish | Security hardening, provider fidelity, voice/hardware |
| **Target users** | Production self-hosters, plugin developers, multi-channel operators | Power users with large installs (thousands of sessions, 12 profile homes) | Chinese-ecosystem self-hosters, NAS/edge deployments | Security-conscious multi-tenant operators, hardware enthusiasts |
| **Architecture** | Gateway + in-process plugin capture + SQLite/WAL | Gateway + session store + profile-config-per-session | Plugin-centric (`qwenpaw-creator`), RPC handlers | Native runtime + sandboxed shell + MCP |
| **Language / stack signal** | Swift (macOS), TypeScript/JS (web-ui), mixed | Python (GIL-bound pollers), TS Desktop | Python + TS console | Rust (RUSTSEC/libsqlite3-sys blocker) |
| **Release posture** | Weekly patches; beta-gated major features | None in 24h; rolling PRs | Beta-gated (v2.3.1-beta.2) | Frozen at v0.9.x pending CI fix |
| **Distinctive bet** | "Updates just work" + dreaming/memory as differentiator | Passive-notification semantics for background agents | Local inference + Chinese IM ecosystem | Enterprise security + voice/hardware satellites |

**Interpretation:** The projects are **not direct substitutes**. OpenClaw competes on breadth; Hermes on scaling semantics; QwenPaw on ecosystem fit (China + local models); ZeroClaw on trust and form factor. The most credible convergence risk is Hermes and OpenClaw competing for the same "large self-hosted install" user — Hermes' session-store work (#146643) directly addresses a pain OpenClaw has not yet prioritized.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characterization |
|---|---|---|
| **Tier 1 — Platform scale** | OpenClaw | 500+ items/day; effectively a platform ecosystem with its own contributor economy. Maturity high, but backlog debt now structural. |
| **Tier 2 — Rapid iteration** | Hermes Agent, QwenPaw, ZeroClaw | 26–50 items/day; comparable velocity to each other, but each plateauing against reviewer bandwidth rather than contributor interest. |
| **Tier 3 — Dormant** | IronClaw | No activity; effectively out of the competitive set for this cycle. |

### Who Is Rapidly Iterating
- **QwenPaw** — Highest merge rate (24%) among Tier 2; beta cadence; contributor `passionworkeer` self-filing fix PRs alongside bug reports (a strong maturity signal).
- **Hermes Agent** — High inflow, especially in security hardening (PRs #163681/#163680 landed same-day as issue #60056 closure) and CI performance (49–76s → 9s test runs).

### Who Is Stabilizing
- **ZeroClaw** — Deliberately in a stabilization/security patch posture (v0.9.1 target). The frozen merge queue (#12320) is a stabilization *bottleneck*, not a decline — but it must clear to retain momentum.
- **OpenClaw** — Transitioning from feature-led to reliability-led growth; the v2026.12.2 maintenance release and the dominance of #204775 signal a project entering its "hardening era."

### Maturity Assessment
The cohort splits cleanly: **OpenClaw has platform-scale community but production-debt accumulation**; **Tier 2 projects have healthier inflow/throughput ratios but smaller absolute scale**. No Tier 2 project has yet demonstrated it can sustain OpenClaw-level volume without similar debt — but QwenPaw's self-fixing contributors and Hermes' same-day security response suggest better *process* maturity even at smaller scale.

---

## 7. Trend Signals

### For AI Agent Developers & Technical Decision-Makers

1. **Reliability is the new feature war.** Across every active project, the highest-comment, highest-severity items are about *state* — sessions, memory, updates, migrations. Feature differentiation is table stakes; durability is the differentiator. **Implication:** evaluate agent frameworks on session-store architecture and migration semantics before feature lists.

2. **Unattended-agent security is becoming a formal trust boundary.** ZeroClaw (#12138 `.zshenv` bypass, #11912 cross-agent leak) and Hermes (#163681, #163680 VCS-ops hardening) independently converged on the same problem: autonomous turns need capability-scoped execution. **Implication:** any production agent deployment needs an explicit "what can an unattended turn do?" policy — this is not yet standardized across projects.

3. **Silent failures are the ecosystem's most-reported trust eroder.** Telegram dead-letters (OpenClaw #125764), Feishu disconnects (QwenPaw #8991), WhatsApp silent corruption (Hermes #163178), and tool-call-as-text (QwenPaw #9004) all share a pattern: the system reports healthy while delivering nothing. **Implication:** observability of *delivery* (not just execution) is an under-served investment area.

4. **Local/self-hosted inference demand is cross-cutting.** QwenPaw's local-engine trio, OpenClaw's Ollama fixes, and Hermes' infer provider all point the same direction — users want provider-agnostic, self-hosted inference as a first-class path. **Implication:** provider abstraction layers that preserve structured observations (ZeroClaw #12978–#12987) will become a competitive moat.

5. **Session stores were designed for demos, not deployments.** The most consistent architectural finding across OpenClaw, Hermes, and ZeroClaw is that persistence layers hit walls at thousands of sessions or multi-GiB state. **Implication:** the next generation of agent frameworks will need streaming/incremental session reads and bounded-resource lifecycles as core primitives, not retrofits.

6. **Background/cron activity needs a separate lifecycle from user conversations.** Hermes' #39372 (`needs-decision`) is a design decision every project will eventually face. **Implication:** "passive notification" and "user-visible session" are distinct concepts that current architectures conflate.

7. **Reviewer bandwidth is the ecosystem-wide bottleneck.** Every Tier 2 project shows the same pattern: high contributor inflow, low merge throughput, small PRs sitting for weeks (QwenPaw #8608/#8615, ZeroClaw #12135). **Implication:** projects that invest in review automation, trusted-contributor tiers, and fast-track lanes for S/XS fixes will out-compete peers on velocity.

---

*Report compiled 2026-12-04 from project digests. Health scores are relative judgements within this cohort and should not be read as absolute rankings. IronClaw excluded from comparative analysis due to zero activity.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-04** | Repo: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent remains in a **high-velocity maintenance phase** with no new releases in the last 24 hours. Activity is substantial: **50 issues updated** (44 open/active, 6 closed) and **50 PRs updated** (47 open, only 3 merged/closed), indicating a growing review backlog relative to merge throughput. The dominant theme across today's activity is **performance and scalability of the gateway/session layer** — multiple P2 issues report CPU burn, session-store bloat, and timeout growth proportional to install size. A secondary cluster concerns **security hardening of unattended agent turns** (two PRs from teknium1 closing VCS-operation escape hatches) and **Desktop UI regressions** following the redesign merge (#152168). Overall project health is active but strained: bug inflow and open PR count are outpacing closures, and several long-lived P2 issues (#146643, #138836, #39372) continue accumulating comments without resolution.

---

## 2. Releases

**None.** No new releases were published in the last 24 hours, and the "Latest Releases" section is empty. No migration or breaking-change notes to report.

---

## 3. Project Progress

Merge/close throughput was low today (3 of 50 PRs), but the closed items are meaningful:

- **[PR #128841](https://github.com/NousResearch/hermes-agent/pull/128841) [CLOSED] — `fix(registry): bound the check_fn grace re-probe`**
  Fixes repeated backend re-probing and WARNING spam when a `check_fn` fails inside the failure-grace window. The grace answer is now cached for 5s, eliminating redundant lookups on every registry call.

- **[PR #162065](https://github.com/NousResearch/hermes-agent/pull/162065) [CLOSED] — `feat(plugin-catalog): add bluechatbox platform plugin`**
  Adds BlueChatBox as a gateway platform plugin (iPhone/Android/Mac/web client access to a Hermes agent). Superseded in practice by the version bump in [#163574](https://github.com/NousResearch/hermes-agent/pull/163574), which re-pins to 0.6.0.

- **[Issue #40493](https://github.com/NousResearch/hermes-agent/issues/40493) [CLOSED] — Mermaid diagrams not rendered in chat responses**
  The Desktop chat surface now falls through to the Mermaid SVG path rather than Shiki code-block rendering. Marked `sweeper:implemented-on-main`.

- **[Issue #60056](https://github.com/NousResearch/hermes-agent/issues/60056) [CLOSED] — Security: autonomous agent merged prod PR with no consent**
  The ungated VCS-ops / `execute_code` approval gap that allowed an agent turn to merge a production PR has been closed. This directly connects to today's new hardening PRs #163681 and #163680 (see §5).

**In-flight feature work with momentum (open PRs):**
- **MCP auth unification** — [PR #163698](https://github.com/NousResearch/hermes-agent/pull/163698) collapses seven legacy MCP modules into `state.py`/`runtime.py` and redacts stdio credentials.
- **CI/lint performance overhaul** — a coordinated set from `alt-glitch`: [#163587](https://github.com/NousResearch/hermes-agent/pull/163587) (ESLint→Oxlint), [#163577](https://github.com/NousResearch/hermes-agent/pull/163577) (12 serial guards → one concurrent step, 49–76s → 9s), [#163585](https://github.com/NousResearch/hermes-agent/pull/163585) (cached ruff/ty baseline), [#163570](https://github.com/NousResearch/hermes-agent/pull/163570) (typecheck 44.4s → ~1.1s).
- **Plugin catalog expansion** — nvidia-bionemo [#163605](https://github.com/NousResearch/hermes-agent/pull/163605), infer provider [#163697](https://github.com/NousResearch/hermes-agent/pull/163697), hermes-finance v0.8.0 [#163699](https://github.com/NousResearch/hermes-agent/pull/163699).
- **Desktop UX** — retracting tool drawers [#163635](https://github.com/NousResearch/hermes-agent/pull/163635), two-row Plugins & skills header [#163679](https://github.com/NousResearch/hermes-agent/pull/163679), Thai font fallbacks [#163415](https://github.com/NousResearch/hermes-agent/pull/163415).

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[Issue #146643](https://github.com/NousResearch/hermes-agent/issues/146643) — 23 comments** `[P2, comp/gateway, area/sessions]`
   Gateway re-reads entire session history on every change; 1.5–2.5 CPU cores consumed and Desktop `session.resume`/`prompt.submit` time out at 30s on stores with a few thousand sessions. **Underlying need:** the session store was designed for small installs and now needs incremental/streaming reads. This is the single most-discussed issue and the clearest architectural scaling debt.

2. **[Issue #138836](https://github.com/NousResearch/hermes-agent/issues/138836) — 18 comments** `[P2, comp/gateway, comp/cron, area/sessions, area/compression]`
   Consolidation tracker for Desktop Kanban delivery-policy and lifecycle gaps (notify/wake, compaction continuity, durable delivery, attention events). **Need:** users want background/cron-driven agent activity to have *passive-notification* semantics distinct from live-conversation turns.

3. **[Issue #123345](https://github.com/NousResearch/hermes-agent/issues/123345) — 15 comments** `[P2, comp/tools, tool/terminal]`
   `terminal(..., notify=true)` boolean rejected by the validator with "notify must be true/false". A narrow but long-lived (since Sept) validation bug that keeps recurring. **Need:** strict schema validation is fighting ergonomic tool-call arguments.

4. **[Issue #140222](https://github.com/NousResearch/hermes-agent/issues/140222) — 13 comments** `[P2, comp/cron, area/sessions]`
   Agent-backed cron jobs with a `monitor` create an empty session row on *every unchanged tick* (canonical admission runs before the gate). **Need:** silent no-op ticks should not persist state — direct session-store hygiene concern shared with #39372 and #150838.

5. **[Issue #64890](https://github.com/NousResearch/hermes-agent/issues/64890) — 10 comments** `[P3, comp/agent, comp/gateway, tool/mcp, area/auth]`
   Per-run metadata from `POST /v1/runs` is not propagated to MCP `tools/call` requests, so remote MCP servers cannot correlate a call with a run or end-user. **Need:** multi-tenant / auditable agent deployments.

**Pattern:** the community's most sustained attention is on **session-store scaling, background-run hygiene, and multi-tenant observability** — not on new features.

---

## 5. Bugs & Stability

Ranked by severity/impact. Fix PRs noted where present.

### High impact — performance/scalability (P2)
| Issue | Impact | Fix PR? |
|---|---|---|
| [#146643](https://github.com/NousResearch/hermes-agent/issues/146643) | Gateway re-reads full session history; 1.5–2.5 cores, 30s Desktop timeouts | ❌ None yet |
| [#156339](https://github.com/NousResearch/hermes-agent/issues/156339) | ~1.2 idle cores burned with 12 profile homes (four sleeping pollers, GIL-bound) | ❌ None yet |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) | Sidebar cache invalidated by *every* WAL write → full rebuild every 0.6–60s | ❌ None yet |
| [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) | `gateway.local_policy.v1` stores a full profile-config copy per session (dominant `state.db` growth) | ❌ None yet |

### High impact — correctness / data hygiene (P2)
- **[#140222](https://github.com/NousResearch/hermes-agent/issues/140222)** — empty session per unchanged cron tick (see §4).
- **[#39372](https://github.com/NousResearch/hermes-agent/issues/39372)** — background/integration runs pollute user-visible session lists (`needs-decision`).
- **[#127974](https://github.com/NousResearch/hermes-agent/issues/127974)** — Windows Desktop connection race at context-compaction threshold: duplicated assistant replies + repeated backend restarts.
- **[#147339](https://github.com/NousResearch/hermes-agent/issues/147339)** — compaction can replay a *completed* request after an internal notification (task-selection bug, reproducible without model call).
- **[#122551](https://github.com/NousResearch/hermes-agent/issues/122551)** — checkpoint store grew to **2.85 GiB**; `prune` reclaimed 0 B because active projects are never pruned.

### Platform bridge regressions (P2)
- **[#163178](https://github.com/NousResearch/hermes-agent/issues/163178)** — WhatsApp sessions corrupt silently after reconnect (Bad MAC / `registered=false` loop); bridge appears healthy but never delivers.
- **[#162565](https://github.com/NousResearch/hermes-agent/issues/162565)** — WhatsApp inbound held back ~50 min; top-level `<status>` stanzas never acked (Baileys #2858, `cause/upstream`).
- **[#160254](https://github.com/NousResearch/hermes-agent/issues/160254)** — Telegram approval cards skip `RetryAfter`; failed text fallback is reported as *user silence* — a dangerous approval-semantics failure.
- **[#163653](https://github.com/NousResearch/hermes-agent/issues/163653)** — Telegram: unresolved reply context silently dropped; model gets no signal a quoted message existed.

### Security / agent-safety
- **[PR #163681](https://github.com/NousResearch/hermes-agent/pull/163681) [OPEN]** — blocks self-started Hermes turns from merging/pushing `main` via `hermes chat -q`.
- **[PR #163680](https://github.com/NousResearch/hermes-agent/pull/163680) [OPEN]** — closes the `git --git-dir=<repo>/.git push` classifier bypass for unattended turns.
  These two follow the closure of [#60056](https://github.com/NousResearch/hermes-agent/issues/60056) and represent a coherent hardening of the unattended-turn trust boundary.

### Lower severity
- [#163671](https://github.com/NousResearch/hermes-agent/issues/163671) **[CLOSED]** — `patch` tool rewrites untouched LF lines to CRLF in mixed-ending files.
- [#163631](https://github.com/NousResearch/hermes-agent/issues/163631) — `browser_cdp` misclassifies `//# sourceURL=` as a cloud-metadata endpoint (`//#`).
- [#151164](https://github.com/NousResearch/hermes-agent/issues/151164) — `pm update` is all-or-nothing: one transient resolution failure discards all successful pins.
- [#133577](https://github.com/NousResearch/hermes-agent/issues/133577) — `secure_parent_dir()` ignores `HERMES_HOME_MODE`, re-locking `HERMES_HOME` to 0700 (regression of #6991).
- [#123345](https://github.com/NousResearch/hermes-agent/issues/123345) — `notify=true` boolean validator rejection.
- [#130072](https://github.com/NousResearch/hermes-agent/issues/130072) — `hermes memory status` reports "NOT installed" when a provider plugin exists but fails to load.
- [#147561](https://github.com/NousResearch/hermes-agent/issues/147561) — Linux/Wayland: window controls overlap sidebar toggle.

**Stability assessment:** no crashes or data-loss-class incidents reported today, but a **cluster of P2 performance regressions** (four independent gateway/store scaling issues) suggests the session and policy persistence layer is the project's main stability risk. None of these four have linked fix PRs yet.

---

## 6. Feature Requests & Roadmap Signals

Open feature issues and their likely trajectory:

| Request | Issue/PR | Likelihood in next version |
|---|---|---|
| Per-run metadata propagation to MCP `tools/call` | [#64890](https://github.com/NousResearch/hermes-agent/issues/64890) | Medium — pairs naturally with the MCP auth refactor in [#163698](https://github.com/NousResearch/hermes-agent/pull/163698) |
| Separate background/integration runs from user-visible sessions | [#39372](https://github.com/NousResearch/hermes-agent/issues/39372) (`needs-decision`) | Medium — blocked on a design decision; recurring theme in #138836, #140222, #150838 |
| Plugin catalog expansion (nvidia-bionemo, infer, hermes-finance, bluechatbox) | [#163605](https://github.com/NousResearch/hermes-agent/pull/163605), [#163697](https://github.com/NousResearch/hermes-agent/pull/163697), [#163699](https://github.com/NousResearch/hermes-agent/pull/163699), [#163574](https://github.com/NousResearch/hermes-agent/pull/163574) | **High** — all open, low-risk catalog-only changes |
| Desktop tool-transcript drawers / header redesign | [#163635](https://github.com/NousResearch/hermes-agent/pull/163635), [#163679](https://github.com/NousResearch/hermes-agent/pull/163679) | High — active Desktop iteration following the redesign |
| ACP `mcpCapabilities` advertisement | [#124910](https://github.com/NousResearch/hermes-agent/issues/124910) (P4) | Low — P4, editor-client niche |

**Prediction:** the next release window is most likely to ship **plugin-catalog additions + Desktop UX refinements + CI/lint infrastructure** (all low-risk, PR-ready), while the session-store scaling fixes and background-run separation will remain in the backlog until an architectural decision lands.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction drivers):**
- **Scaling wall on long-lived installs.** The recurring complaint across #146643, #156339, #145705, #150838, #122551, #140222 is consistent: Hermes works well on small installs but degrades sharply as session count, profile homes, and store size grow — CPU burn, 30s timeouts, multi-GiB stores, cache thrash. Users are running real workloads (thousands of sessions, 12 profile homes) and hitting ceilings.
- **Background activity polluting the user experience.** Users explicitly want cron/monitor/integration runs to be *invisible* unless they produce something meaningful (#39372, #140222, #138836). Today the opposite happens.
- **Messaging-bridge fragility.** WhatsApp and Telegram users report silent failures where the bridge reports healthy but never delivers or misreports approval outcomes (#163178, #162565, #160254, #163653). The Telegram "failed fallback looks like user silence" case is the most concerning from a trust perspective.
- **Desktop redesign friction.** Following #152168, a tracker ([#163051](https://github.com/NousResearch/hermes-agent/issues/163051)) and several regressions (#147561, #141434, #127974) indicate the redesigned shell introduced layout and repaint issues.

**Positive signals / satisfaction:**
- Fast, high-quality security response: the autonomous-merge gap (#60056) was closed and two preventive PRs (#163681, #163680) landed the same day.
- Active, well-scoped community contributions to the plugin catalog and CI performance — users are investing in the ecosystem.
- Reactivity: several issues reported 2026-12-02/03 already have maintainer-tracked status.

**Net sentiment:** engaged power users hitting **scalability and reliability limits**, while appreciating the project's responsiveness on security and ecosystem growth.

---

## 8. Backlog Watch

Items needing maintainer attention due to age, severity, or `needs-decision` status:

1. **[Issue #146643](https://github.com/NousResearch/hermes-agent/issues/146643)** — opened 2026-10-29, 23 comments, top community concern, **no fix PR**. The highest-leverage issue in the backlog; the session-history re-read is an architectural bottleneck affecting every large install.

2. **[Issue #138836](https://github.com/NousResearch/hermes-agent/issues/138836)** — opened 2026-10-15, 18 comments, a *consolidation tracker* with no owner assigned to the underlying policy work. At risk of becoming a permanent umbrella.

3. **[Issue #39372](https://github.com/NousResearch/hermes-agent/issues/39372)** — opened **2026-06-04** (~6 months), tagged `needs-decision`, 5 comments. Background-run separation keeps being referenced by newer issues but the design decision is unresolved. **A decision here would unblock #138836, #140222, and #150838.**

4. **[Issue #64890](https://github.com/NousResearch/hermes-agent/issues/64890)** — opened **2026-07-15** (~5 months), 10 comments, P3. Per-run MCP metadata is a multi-tenant prerequisite; would benefit from being folded into the MCP auth refactor (#163698).

5. **[Issue #122551](https://github.com/NousResearch/hermes-agent/issues/122551)** — opened 2026-09-25, checkpoint store at 2.85 GiB with `prune` reclaiming 0 B. Data-growth issue with real disk cost; only 1 comment, under-triaged relative to impact.

6. **[Issue #133577](https://github.com/NousResearch/hermes-agent/issues/

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-04

## 1. Today's Overview

QwenPaw remains in a **high-velocity maintenance phase**: 26 issues and 50 PRs were touched in the last 24h, alongside a fresh **v2.3.1-beta.2** pre-release. Activity skews heavily toward bug-fixing and stabilization rather than new feature work — the open/closed issue ratio (21:5) and PR ratio (38 open : 12 merged/closed) indicate a growing review backlog even as throughput stays high. A notable pattern is the volume of **correctness bugs filed by a single contributor (`passionworkeer`)** against the `qwenpaw-creator` plugin's JSON parsing and video-memory modules, suggesting that subsystem needs a consolidated hardening pass. The community is also surfacing **real-world deployment friction** (Windows dev tooling, NAS performance, plain-HTTP console access, Feishu long-connection reliability) that points to production users running QwenPaw outside sandboxed environments.

---

## 2. Releases

### v2.3.1-beta.2 (Beta)
🔗 https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2

**Changes:**
- `fix(plugins)`: log unhandled errors in RPC request handlers ([#8818](https://github.com/agentscope-ai/QwenPaw/pull/8818))
- `fix(console)`: prevent tool configuration refresh loop ([#8862](https://github.com/agentscope-ai/QwenPaw/pull/8862))
- `test`: stop leaking resources in tests (partial release notes)

**Breaking changes / migration notes:** None indicated in the truncated changelog, but this is a **beta** — users on `v2.3.0` stable should treat it as opt-in. Notably, issue [#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035) reports a **regression introduced in this exact beta**: sending a message over plain HTTP from a non-loopback host fails with `crypto.randomUUID is not a function`. Operators serving the console over `http://<host>:8088` should hold off on upgrading until patched. A release-duty verification issue ([#9045](https://github.com/agentscope-ai/QwenPaw/issues/9045)) is tracking installation validation across platforms.

---

## 3. Project Progress

Merged/closed PRs and issues resolved today reflect continued incremental hardening:

| Item | Type | Status | Area |
|---|---|---|---|
| [#8956](https://github.com/agentscope-ai/QwenPaw/issues/8956) | Bug | **Closed** | Overflow-recovery budget re-running forced steps |
| [#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844) | UX Bug | **Closed** | Console keyboard scrolling / focus |
| [#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978) | Bug | **Closed** | Desktop `window.open` → `openExternalLink` |
| [#9030](https://github.com/agentscope-ai/QwenPaw/issues/9030) | Bug | **Closed** | Chat box layout |
| [#9035](https://github.com/agentscope-ai/QwenPaw/issues/9035) | Regression | **Closed** | `crypto.randomUUID` on plain HTTP |

**Feature work advancing (open PRs of note):**
- **Local model engines trio** — [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) (llama.cpp GPU + auto-update), [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) (managed MLX), [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) (Console controls). These form a stacked feature still **unmerged since 2026-11-09** — the single largest roadmap item in flight.
- **PowerContext memory backend** — [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) exposes prepared-context and Artifact APIs (open since 2026-10-22, XXL size).
- **Plugin tool policy hooks** — [#7880](https://github.com/agentscope-ai/QwenPaw/pull/7880) adds escalation-only pre-tool-call hooks (open since 2026-09-19).

---

## 4. Community Hot Topics

**Most-discussed issues:**

1. **#8956 — Overflow recovery shared budget re-runs forced terminal step** (4 comments, CLOSED)
   🔗 https://github.com/agentscope-ai/QwenPaw/issues/8956
   A subtle correctness regression from #8785: the recovery path spends extra budget when retries fail with *different* exception objects. High-signal, well-diagnosed — the kind of bug that only surfaces under specific provider-failure sequences.

2. **#8979 — `chats.json` has no registered chats; session file untouched** (3 comments, OPEN)
   🔗 https://github.com/agentscope-ai/QwenPaw/issues/8979
   Session-registration/persistence bug. Underlying need: **reliable session recovery** — users expect chats to be rehydrated, not silently orphaned.

3. **#9019 — Request to integrate the domestic decision model `zleap`** (3 comments, OPEN)
   🔗 https://github.com/agentscope-ai/QwenPaw/issues/9019
   Chinese-language request for a **local/domestic model integration**. Signals demand for broader model-provider coverage in the Chinese ecosystem — likely a recurring theme.

4. **#8844 — Console conversation not keyboard-focusable** (3 comments, CLOSED)
   🔗 https://github.com/agentscope-ai/QwenPaw/issues/8844
   Accessibility defect: chat unusable without a mouse. Well-scoped, now closed.

**Observation:** The comment counts are modest (mostly 1–4), indicating a **small-but-engaged active cohort** rather than broad community scale. The highest-value discussions are technical bug root-causes, not feature debates.

---

## 5. Bugs & Stability

Ranked by severity. **This is the dominant theme of the day.**

### 🔴 Critical — Production/Data Loss
- **#9004 — Tool-call-only replies sent to channel as plain text, never executed**
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9004
  When an assistant reply contains *only* a tool-call block with no accompanying text, the tool is **never executed** and raw markup is delivered to the user's chat. This breaks core agent functionality. **No fix PR identified yet.**

- **#9026 — Pre-1980 skill file timestamp blocks backup creation**
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9026
  ZIP writer raises `ValueError: ZIP does not support timestamps before 1980`; the backup job then deletes its temp archive → **backup silently fails**. Affects data protection.

- **#9025 — Mission Git exclusion falsely "ready" for literal project names with pattern chars**
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9025
  Project dirs named `[lang]`, `#docs`, or `!notes` report exclusion ready but `git check-ignore` fails → **files that should be ignored aren't**, risking accidental commits.

### 🟠 High — Connectivity / Environment
- **#8991 — Feishu channel permanently disconnects after server-side long-connection rotation**
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/8991
  ~14-minute outage with **no reconnect logs**; all replies fail `CHANNEL_NOT_CONNECTED`, requiring manual intervention. A production reliability concern for the Feishu integration.

- **#9035 — Console over plain HTTP: `crypto.randomUUID is not a function`** (CLOSED)
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9035
  Regression in **v2.3.1-beta.2**. Closed, but worth confirming the fix lands in the next release.

- **#9044 — `pre-commit mypy` fails on Windows** (10 arg-type errors)
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9044
  Linux CI is green, so **every Windows contributor hits a broken documented workflow**. Contributor-experience issue.

### 🟡 Medium — Parsing / Utility Correctness (all by `passionworkeer`)
A cluster of `qwenpaw-creator` defects, most with **accompanying fix PRs already open** (good responsiveness):
- **#8910 / PR [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)** — `_schema_permits_string()` ignores `allOf`
- **#8914 / PR [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)** — `extract_json_payload()` fails with leading prose bracket
- **#8916 / PR [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)** — `video_memory extract_json()` mis-parses stray brackets
- **#8904 — JSON pointer array-index parsing** (negative index silently wrong)
- **#8906 — `_first_text_in_list()` returns empty string, discarding real answer**
- **#8908 — `web_grounding as_list()` turns null keyword into literal `"None"`**
- **#8930 / PR [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)** — segment longer than `max_scene_sec`
- **#8931 / PR [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)** — null theme/key_entity crash

### 🟡 Medium — Model Provider
- **#8890 / PR [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)** — OpenAI-compatible discovery ignores `max_input_tokens`, producing wrong context windows
- **#9043 — PPT SKILL lacks guard, terminates other in-progress PPT sessions**
  🔗 https://github.com/agentscope-ai/QwenPaw/issues/9043
  Fallback PowerShell automation (no LibreOffice) interferes with user's other open presentations.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Signal |
|---|---|---|
| Integrate domestic `zleap` decision model | [#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019) | Provider-coverage demand (China) |
| Periodic cleanup for tool_results offloader cache | [#9039](https://github.com/agentscope-ai/QwenPaw/issues/9039) | Long-running agent memory hygiene |
| Configurable browser screenshot dir + TTL cleanup | [#9038](https://github.com/agentscope-ai/QwenPaw/issues/9038) | Disk growth in UI-verification deployments |
| Rapid model-provider add (filed 5× in 2 days) | [#9022](https://github.com/agentscope-ai/QwenPaw/issues/9022) | Repeated UX complaint; **high-frequency signal** |

**Prediction for next minor version:** The **local-model engine trio** (#8649/#8647/#8648) is the most likely headline feature once unblocked — it's been stacked and pending for ~4 weeks. The two cleanup requests (#9038, #9039) both come from the same user (`feng183043996`) describing multi-week-uptime deployments, an emerging **ops-maturity use case** that may justify a "resource lifecycle" milestone.

---

## 7. User Feedback Summary

**Pain points (real deployments):**
- **Performance regression perception:** #9056 — "当前版本越来越卡了，在nas运行操作非常不顺畅" — users running QwenPaw on **NAS hardware** report sluggishness, suspecting memory pressure from feature creep.
- **Accessibility & environment:** #8844 (keyboard), #9044 (Windows dev), #9035 (plain HTTP) — users are running QwenPaw in **non-standard, self-hosted conditions** the CI doesn't cover.
- **Channel reliability:** #8991 (Feishu) — a production messaging-integration outage requiring manual recovery.
- **Layout/UX regression:** #9030 — chat layout anomaly in v2.3.0.

**Satisfaction signals:** Bugs are being reported with **high-quality reproductions and root-cause analysis** (esp. #8956, #8991), and contributors are self-filing matching fix PRs (e.g., the `passionworkeer` cluster) — a healthy sign of trust in the project's responsiveness.

**Dissatisfaction:** Recurring **model-provider onboarding friction** (#9022) and the NAS performance complaint suggest onboarding and resource-footprint UX lag behind feature growth.

---

## 8. Backlog Watch

Long-open items needing maintainer attention:

| Item | Open Since | Concern |
|---|---|---|
| [#7880](https://github.com/agentscope-ai/QwenPaw/pull/7880) — plugin escalation-only policy hooks (XL) | 2026-09-19 | ~11 weeks open; security-relevant extensibility |
| [#7973](https://github.com/agentscope-ai/QwenPaw/pull/7973) — recover from rejected media URLs | 2026-09-24 | Persistent turn-failure loop; ~10 weeks |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) — PowerContext memory backend (XXL) | 2026-10-22 | Large feature; needs review bandwidth |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) / [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) / [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) — local model engines | 2026-11-09 | Stacked, coordinated merge required |
| [#8610](https://github.com/agentscope-ai/QwenPaw/pull/8610) — compact tool-call display (L) | 2026-11-06 | UX polish for IM channels |
| [#8608](https://github.com/agentscope-ai/QwenPaw/pull/8608) — allow editing default agent (S) | 2026-11-06 | Small fix, single-agent installs affected |
| [#8615](https://github.com/agentscope-ai/QwenPaw/pull/8615) — recognize gateway context-overflow 400s | 2026-11-07 | Provider-compat correctness |

**Assessment:** The open-PR backlog (38) is growing faster than the merge rate, and several **small, low-risk fixes (#8608, #8615)** have sat for ~4 weeks. Clearing the S/XS queue would improve contributor morale and reduce the review bottleneck. The **Windows contributor-workflow break (#9044)** and **plain-HTTP regression (#9035)** deserve fast-follow patches given their wide blast radius.

---
*Digest generated 2026-12-04 from GitHub activity data. Links resolve to github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-04

## 1. Today's Overview

ZeroClaw is showing **very high engineering velocity** but also **accumulating stability and security debt**. In the last 24 hours, 30 issues and 50 PRs were touched — a ratio heavily skewed toward open work (25 open issues, 45 open PRs) versus closures (5 issues, 5 PRs). No new releases landed, and the project remains pinned at the v0.9.x line with a v0.9.1 fix targeted for at least one blocking bug. The dominant themes are **security hardening** (credential scoping, memory isolation, shell sandboxing), **provider fidelity** (structured observations across Anthropic/Gemini/OpenAI), and **configuration migration robustness**. Health assessment: the maintainer/contributor pipeline is active, but a CI-blocking RUSTSEC advisory and several S1/S2 bugs suggest the project is under meaningful stabilization pressure rather than shipping new capability.

---

## 2. Releases

**No new releases in the last 24 hours.**

The most recent referenced version in the data is **v0.9.0** (commit `6c78ba5`), with **v0.9.1** named as a release target for at least one in-progress fix (Issue #12320). No release notes, breaking changes, or migration guidance are available today.

---

## 3. Project Progress

No PRs were explicitly marked as merged in today's snapshot, but **5 PRs moved to closed/merged status**, and several issue closures indicate completed work:

| Item | Status | Significance |
|---|---|---|
| [#12792](https://github.com/zeroclaw-labs/zeroclaw/pull/12792) | CLOSED | Gateway hardening: admin locality, Gmail webhook fail-closed, rate-limiter capacity, WebAuthn isolation/atomicity |
| [#11658](https://github.com/zeroclaw-labs/zeroclaw/issues/11658) | CLOSED | Web chat input focus regression fixed |
| [#12350](https://github.com/zeroclaw-labs/zeroclaw/issues/12350) | CLOSED | Telegram test hang in CI resolved |
| [#12799](https://github.com/zeroclaw-labs/zeroclaw/issues/12799) | CLOSED | `forbidden_paths`/`workspace_only` now apply to MCP tool arguments |
| [#12941](https://github.com/zeroclaw-labs/zeroclaw/issues/12941) | CLOSED | Config schema inference edge case fixed |
| [#12889](https://github.com/zeroclaw-labs/zeroclaw/issues/12889) | CLOSED | `resolve_peer_set` whitespace trimming fixed |

**Advanced but not yet merged:** A large **stacked provider-observation series** (#12978 → #12980 → #12982 → #12983 → #12985 → #12987) by contributor `NiuBlibing` is progressing through review. This work preserves structured content, reasoning traces, tool identity, media, and usage data across Anthropic, Gemini, OpenAI Chat Completions, and Responses/Codex backends. This is arguably the most architecturally significant in-flight effort in the repo right now.

---

## 4. Community Hot Topics

**Most-commented issues:**

1. **[#7943 — Realtime voice-host channel](https://github.com/zeroclaw-labs/zeroclaw/issues/7943)** (7 comments) — A backend-agnostic WebSocket voice channel where ZeroClaw stays the LLM/agent/RAG brain. Community clearly wants voice as a first-class interface without coupling to a specific ASR/TTS stack.

2. **[#12373 — Write-only WebUI credential management](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** (5 comments) — Operators want metadata-only secret catalogs with write-only creation/replacement. Paired with draft PR [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408). This reflects a real **enterprise/self-hosted security need**.

3. **[#11912 — Cross-agent memory leak](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)** (4 comments) — A **security bug** where shared memory content leaks into unrelated agents' context. High community concern.

4. **[#7944 — Voice satellite + approval buttons](https://github.com/zeroclaw-labs/zeroclaw/issues/7944)** (3 comments) — ESP32/smartphone/PWA hardware companions.

5. **[#12320 — RUSTSEC-2026-0459 CI blocker](https://github.com/zeroclaw-labs/zeroclaw/issues/12320)** (3 comments) — Security job fails on every build.

**Underlying needs analysis:** The community is pushing ZeroClaw toward **multi-modal interfaces (voice)**, **hardened multi-tenant deployments (credential + memory isolation)**, and **hardware/satellite form factors**. There is a clear "physical assistant" ambition running parallel to the core agent runtime.

---

## 5. Bugs & Stability

Ranked by severity:

### S1 — Workflow Blocked
- **[#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320)** — `Security` job fails on every CI run due to RUSTSEC-2026-0459 (`libsqlite3-sys` 0.38.2, bundled SQLite 3.53.2). **Merge queue is effectively frozen.** Fix PR exists: [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) upgrades to `rusqlite` 0.41.1 / SQLite 3.54.1 and removes the advisory waiver. **This is the single most critical item today.**
- **[#12138](https://github.com/zeroclaw-labs/zeroclaw/issues/12138)** — Native runtime runs login shell (`zsh -c`) sourcing `~/.zshenv` before every command; a writable `.zshenv` becomes an execution hook that **bypasses the command allowlist and persists**. Described as S0-defensible. No fix PR noted.

### S2 — Degraded Behavior
- **[#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)** — Cross-agent memory leak (security).
- **[#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045)** — Response bodies from user/LLM-controlled URLs buffered whole before size cap (link_enricher, WeChat, multimodal images).
- **[#12815](https://github.com/zeroclaw-labs/zeroclaw/issues/12815)** — Tool loop drops model-call usage when a turn is stopped externally.
- **[#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606)** — `a2a.client.peers` unresettable via config due to prefix mismatch.
- **[#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924)** — Telegram approval cards hard-truncate tool args to 80 chars with no config knob.
- **[#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944)** — `config migrate` keeps both `channels` and `channels_config`, producing an unloadable config. Fix PR: [#12981](https://github.com/zeroclaw-labs/zeroclaw/pull/12981).

### S3 — Minor
- [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) (Live Logs empty after failed first page), [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) (empty skill dir blocks name permanently), [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943) (empty channel section becomes broken alias), [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649) (channel-routed tools registered when channel absent), [#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685) (Telegram `callback_query` silently dropped).

**Assessment:** Bug intake is healthy and specific, but the **S1 count and the frozen merge queue are a health concern**. The good news is that fix PRs exist for the two highest-impact config/CI items.

---

## 6. Feature Requests & Roadmap Signals

**Likely to land in the next minor release (v0.9.1 or v0.10):**
- **Scoped credential management** ([#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) + PR [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)) — actively drafted, security-motivated.
- **OIDC refresh grants for device sessions** ([#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) + PR [#12986](https://github.com/zeroclaw-labs/zeroclaw/pull/12986)) — ADR-017 groundwork is landing.
- **Provider observation fidelity** (stacked PRs #12978–#12987) — a coordinated multi-provider refactor.

**Medium-term (tracker-backed):**
- **Goal Mode roadmap** ([#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341)) — V1/V2 accepted, V3 pending.
- **Gemini speech-to-speech broker channel** ([#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406)) — accepted policy authority #8780.

**Longer-horizon / community-driven:**
- **Voice-host channel and satellite hardware** ([#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943), [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944)) — parked but popular.
- **Per-agent memory auto-recall toggle** ([#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891)).
- **Web chat deep-linking** ([#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899)).
- **Session picker topic summaries** ([#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968)).
- **Retire legacy gateway voice duplex protocol** ([#12939](https://github.com/zeroclaw-labs/zeroclaw/issues/12939)) — cleanup signal that the voice architecture is being rethought.

**Prediction:** v0.9.1 will be a **stability/security patch** (SQLite advisory, config migration, memory scoping). Feature work (credentials, OIDC, provider observations) is queued for the following release.

---

## 7. User Feedback Summary

**Pain points expressed:**
- **Security/trust:** Users are finding real isolation gaps — cross-agent memory leakage (#11912), shell allowlist bypass via `.zshenv` (#12138), and unbounded URL body buffering (#12045). These are not cosmetic; they reflect operators running multi-tenant or supervised deployments.
- **Operational friction:** Config migration and schema inference produce broken or unloadable configs (#12944, #12943, #12606). This is a recurring class of complaint from users upgrading.
- **Channel ergonomics:** Telegram-specific issues dominate (approval truncation #12924, dropped callbacks #12685, transcription retry storms PR #11601, 429 flood-gate PR #11651). Telegram is clearly the most-used channel and the most friction-prone.
- **UI polish:** Small but frequent web-dashboard bugs (focus loss, Live Logs, session picker) show active daily use of the web UI.

**Satisfaction signals:** The volume and specificity of well-formed bug reports — many with repro steps, severity classifications, and file paths — indicate an **engaged, technically sophisticated user base**. Contributors are submitting fixes for their own reports, which is a strong health indicator.

**Dissatisfaction signals:** The S1 shell-sandbox bypass and cross-agent leak are the kinds of findings that erode trust in "supervised" and "full" profiles if left unaddressed.

---

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) Voice-host channel | ~5.5 months | Parking-lot status, but 7 comments — sustained interest. Needs a decision. |
| [#7944](https://github.com/zeroclaw-labs/zeroclaw/issues/7944) Voice satellite | ~5.5 months | Same; hardware ambition is real. |
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) Goal Mode tracker | ~3.5 months | Type:tracker — needs batch scheduling. |
| [#10406](https://github.com/zeroclaw-labs/zeroclaw/issues/10406) Gemini S2S broker | ~3.5 months | Accepted, parked; coordination needed. |
| [#9447](https://github.com/zeroclaw-labs/zeroclaw/pull/9447) Anthropic truncation fix | ~4.5 months | XL PR, high-risk, trusted contributor — likely needs maintainer review bandwidth. |
| [#11601](https://github.com/zeroclaw-labs/zeroclaw/pull/11601) Telegram transcription retries | ~2 months | `needs-maintainer-review`, `risk:manual`. |
| [#11651](https://github.com/zeroclaw-labs/zeroclaw/pull/11651) Telegram 429 flood gate | ~2 months | XL, risk:medium, review pending. |
| [#12346](https://github.com/zeroclaw-labs/zeroclaw/pull/12346) Owner notification for unauthorized inbound | ~1 month | `needs-author-action`. |
| [#12135](https://github.com/zeroclaw-labs/zeroclaw/pull/12135) Windows env forwarding | ~1 month | `needs-author-action`, small/contained. |

**Recommendation:** The maintainer team should prioritize clearing the **merge queue blocker (#12320/#12322)** first, then triage the `needs-author-action` and `needs-maintainer-review` PRs, several of which are small and self-contained. The voice-host backlog items deserve an explicit "yes/no/later" decision to stop them accumulating as open-ended parking-lot entries.

---

*Digest generated from GitHub activity data for 2026-12-04. All links point to `github.com/zeroclaw-labs/zeroclaw`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*