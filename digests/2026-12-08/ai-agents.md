# OpenClaw Ecosystem Digest 2026-12-08

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-08 07:03 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-08

## 1. Today's Overview

OpenClaw remains a high-velocity project with **500 issues and 500 PRs updated in the last 24 hours**, reflecting a mature but heavily-stressed codebase. Release activity continues on the beta channel with **v2026.12.6-beta.2**, which focuses on restart resilience for in-flight chats. The issue mix is concerning: a large share of the top-commented issues carry **P0/P1 severity tags** with `impact:crash-loop`, `impact:data-loss`, and `impact:message-loss` labels, suggesting stability and durability remain the dominant engineering challenges. Meanwhile, PR throughput is healthy (262 merged/closed vs. 238 open), and many fixes target security boundaries (exec approval, automation access scoping, secret reuse). Overall the project is **actively maintained but absorbing significant technical debt** around memory usage, session state management, and cross-channel delivery reliability.

---

## 2. Releases

### v2026.12.6-beta.2 — "Keep chats going through a restart"

**Highlights:**
- OpenClaw now **preserves acknowledged follow-ups and child-agent results** across restarts.
- Resumed work stays within the **original requester's access scope** (a security-relevant guarantee).
- Related PRs/issues: #211352, #212145, #212137, #211337
- Contributors credited: @daniel-lxs, @RomneyDa, @joshavant

**Breaking changes / migration notes:** None documented in this release. It's a targeted reliability patch on the beta channel; no config schema or API changes are mentioned. Users on stable should not need to migrate, but the changelog suggests this is partly in response to restart-recovery bugs (e.g., #142116, #200148) that have been reported over the last several weeks.

---

## 3. Project Progress

Though the digest does not enumerate merged PR titles directly, the PR queue shows several substantive fixes in flight or just closed today:

- **Security hardening on exec approval** — PR [#215547](https://github.com/openclaw/openclaw/pull/215547) requires approval for ambiguous shell token separators, closing an allowlist-bypass gap.
- **Automation access scoping** — PR [#215545](https://github.com/openclaw/openclaw/pull/215545) keeps automations within the requester's original access, fixing a privilege-regain bug.
- **Secret reuse in Control UI** — PR [#215411](https://github.com/openclaw/openclaw/pull/215411) closes issue #214065, letting users select saved secrets (HF_TOKEN, Twilio, etc.) when connecting models/services.
- **Codex thread isolation** — PR [#214715](https://github.com/openclaw/openclaw/pull/214715) keeps connected ChatGPT apps out of Codex threads unless explicitly opted in.
- **Linux IPv6 SSH Gateway fix** — PR [#215522](https://github.com/openclaw/openclaw/pull/215522).
- **File preservation on fork/rewind** — PR [#215443](https://github.com/openclaw/openclaw/pull/215443).
- **Knowledge search improvements** — PRs [#215539](https://github.com/openclaw/openclaw/pull/215539) (Korean particle matching) and [#215415](https://github.com/openclaw/openclaw/pull/215415) (search supplied conversation files).
- **Several closed/merged fix PRs** including [#215165](https://github.com/openclaw/openclaw/pull/215165) (Claude CLI fork recovery after compaction) and [#215515](https://github.com/openclaw/openclaw/pull/215515) (outbox recovery performance).

The dominant theme is **resilience under restart, reload, and long-lived sessions** — matching the release notes.

---

## 4. Community Hot Topics

The most-commented issues today reveal where user pain is concentrated:

| Issue | Severity | Comments | Theme |
|---|---|---|---|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | P2 crash-loop | 32 | Gateway OOM on constrained ARM64 hosts |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | **P0 data-loss** | 25 | SQLite WAL inode replacement → B-tree corruption |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | **P0** | 20 | Retired `heartbeat` config rejected by beta, unstable on stable |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | P1 | 18 | ~1.9 GB baseline RSS + SQLite transaction timeouts |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) | P2 | 17 | Subagent final answer lost + duplicate settle events |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | P2 | 16 | Enforceable checkpoints for long WebChat runs |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | P1 | 16 | Large-session context reads scan full transcript (19–25s) |

**Underlying needs:** Users are running OpenClaw on **resource-constrained hosts (ARM64, 1 GiB cgroups)**, **long-lived sessions** with hundreds of thousands of events, and **production-grade multi-channel deployments**. The community is essentially asking for: (a) predictable memory ceilings, (b) durable session state that survives restarts without corruption, and (c) bounded latency for context reads. None of these are new asks — several issues are 1–3 months old — which signals **maintainer attention is spread thin across many high-severity items**.

---

## 5. Bugs & Stability

Ranked by severity and impact:

### P0 / Critical
- **[#207162](https://github.com/openclaw/openclaw/issues/207162) — SQLite WAL sidecar inode replaced under live Gateway → B-tree corruption and SIGKILL** (data-loss, ext4). No fix PR yet; needs maintainer review.
- **[#178441](https://github.com/openclaw/openclaw/issues/178441) — Owner Telegram conversation permanently held by `providerReview`** with no recovery path. Release-blocker tag.
- **[#214279](https://github.com/openclaw/openclaw/issues/214279) — macOS app launches with no menu bar icon or window**; startup aborts on a re-seeded update trial.
- **[#200224](https://github.com/openclaw/openclaw/issues/200224) — Beta refuses retired `agents.defaults.heartbeat`, but removing it on stable re-enables heartbeats.** Classic config-migration trap.
- **[#214065](https://github.com/openclaw/openclaw/issues/214065) — Feature request: reuse saved secrets in Control UI** — already addressed by PR [#215411](https://github.com/openclaw/openclaw/pull/215411).

### P1 / High
- **[#181432](https://github.com/openclaw/openclaw/issues/181432)** — ~1.9 GB baseline RSS, SQLite transaction timeouts. (Related to #192547.)
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — 19–25s context snapshot reads on 231k-event sessions.
- **[#196512](https://github.com/openclaw/openclaw/issues/196512)** — Matrix E2EE crypto stores refused after reload/stop during startup.
- **[#133296](https://github.com/openclaw/openclaw/issues/133296)** — Secrets apply routes shared auth-profile refs to the agent store.
- **[#203979](https://github.com/openclaw/openclaw/issues/203979)** — Telegram DM lane blocked up to 24h due to idempotency key conflict.
- **[#200148](https://github.com/openclaw/openclaw/issues/200148)** — macOS in-process `/restart` hangs forever after failed gateway close.
- **[#101793](https://github.com/openclaw/openclaw/issues/101793)** — Assistant text preceding a tool call silently dropped on Signal.

### Regressions reported today
- **[#196820](https://github.com/openclaw/openclaw/issues/196820)** — Control UI locks at ~100% CPU in `Element.getAnimations()` loop (regression from 2026.10.10 → 2026.11.2).
- **[#210881](https://github.com/openclaw/openclaw/issues/210881)** — Editing quarantined MEMORY.md/USER.md doesn't restore it on 2026.12.1, contradicting docs.

**Fix PRs exist** for several items (e.g., #215547 for exec approval, #215545 for automation access). The WAL corruption (#207162) and heartbeat retirement (#200224) remain **without a linked fix PR** and are the most urgent maintainer attention items.

---

## 6. Feature Requests & Roadmap Signals

Notable open feature requests likely to influence the next release cycle:

1. **[#214065](https://github.com/openclaw/openclaw/issues/214065) — Offer matching saved secrets when connecting models/services.** Already implemented in PR [#215411](https://github.com/openclaw/openclaw/pull/215411) — **expect in a near-future release**.
2. **[#187264](https://github.com/openclaw/openclaw/issues/187264) — Caller-scoped, same-conversation scheduling for non-owner channel requests.** Security-review tagged; aligns with PR #215545's direction.
3. **[#91676](https://github.com/openclaw/openclaw/issues/91676) — Opt-in `skills.workshop.allowSandboxedAgents`.** 2 👍 — small but clear ask for sandboxed skill tooling.
4. **[#138990](https://github.com/openclaw/openclaw/issues/138990) — Enforceable checkpoints and bounded yields for long foreground runs.** Would address runaway agent turns.
5. **[#141295](https://github.com/openclaw/openclaw/issues/141295) — TTL/manual clear for interrupted/cancelled pending inputs.** Fixes model confusion caused by stale context.
6. **[#183966](https://github.com/openclaw/openclaw/issues/183966) — Restore "Add to Workboard" session menu + open linked card from chip.**
7. **Model catalog gap:** [#196248](https://github.com/openclaw/openclaw/issues/196248) — Claude Fable 5.2 (`claude-fable-5-2`) unsupported; needs catalog row.

**Prediction:** The next beta will likely include secret-reuse (#214065), exec-approval hardening (#215547), and automation access scoping (#215545). Checkpoint/enforceable-yield features (#138990) are more speculative and may slip.

---

## 7. User Feedback Summary

**Pain points (verbatim themes from issues):**
- **Memory and resource exhaustion** — multiple users running on ARM64 Linux and 1 GiB cgroup limits report OOM before the first model response (#192547, #181432).
- **Data durability fears** — SQLite WAL corruption (#207162), session writer claim failures (#152659), lost subagent finals (#155119).
- **Config-migration traps** — retiring `heartbeat` (#200224) and quarantining MEMORY.md/USER.md (#210881) both break documented workflows.
- **Cross-channel delivery unreliability** — Signal (#101793), Telegram (#203979, #210999), WhatsApp (#166583), Slack (#128809), Matrix (#196512) all have open delivery-loss bugs.
- **Control UI performance** — 5,000+ row sidebars (#215542), CPU loops (#196820), missing avatars/timestamps (#215357).
- **Update friction** — macOS LaunchAgent updates (#212026), Windows scheduled task access denial (#207674), Control UI npm update failures (#211931, closed).

**Satisfaction signals:** Users are engaged and contributing detailed field reports with logs; several issues are resolved via community PRs. Dissatisfaction is concentrated on **reliability at scale** and **upgrade/migration paths**, not on core feature direction.

---

## 8. Backlog Watch

Long-unanswered or stale-tagged issues that warrant maintainer attention:

| Issue | Age | Why it matters |
|---|---|---|
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Since 2026-07-07 | P1 message-loss on Signal; still open after 5 months. |
| [#128140](https://github.com/openclaw/openclaw/issues/128140) | Since 2026-08-23 | `memory_search` tool always times out (CLI works). **Now marked CLOSED** — verify fix landed. |
| [#124306](https://github.com/openclaw/openclaw/issues/124306) | Since 2026-08-15 | Exec approval card misses mount-point risk. **Closed** — check resolution. |
| [#138528](https://github.com/openclaw/openclaw/issues/138528) | Since 2026-09-04 | Stuck-session recovery discards `blocked_tool_call` classification. **Closed** today. |
| [#142116](https://github.com/openclaw/openclaw/issues/142116) | Since 2026-09-08 | Telegram lane wedge after restart recovery (12 comments, stale). |
| [#158144](https://github.com/openclaw/openclaw/issues/158144) | Since 2026-09-25 | claude-cli session pinned to weekly-limited profile; no fallback. |
| [#157182](https://github.com/openclaw/openclaw/issues/157182) | Since 2026-09-24 | Control UI lands everyone on `/chat/main`, retries forever if not visible. |
| [#157691](https://github.com/openclaw/openclaw/issues/157691) | Since 2026-09-24 | Codex turn intermittently fails policy handoff after config hot reload. |
| [#195256](https://github.com/openclaw/openclaw/issues/195256) | Since 2026-11-08 | Usage footer sent as standalone message when reply deduped. |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Since 2026-11-08 | Gateway-started runs can't declare reply optional; NO_REPLY replaced by fallback. |

**Highest-priority backlog items without fix PRs:** #207162 (WAL corruption), #200224 (heartbeat config trap), #196512 (Matrix E2EE state), #203979 (Telegram 24h lane block). These carry the combination of **P0/P1 severity, data-loss/security impact, and no linked fix PR** — the clearest signal of where maintainer bandwidth is most needed.

---

*Generated from GitHub data for 2026-12-08. All links point to `github.com/openclaw/openclaw`.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant & Agent Open-Source Ecosystem
**Data date: 2026-12-08** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is **mature enough to be stressed but young enough to be unstable**. All five tracked projects are shipping at high velocity (48–500 daily issue/PR updates), yet every one of them carries **P0/P1 stability, data-durability, or security debt** — a signature of systems moving from demo-grade to production-grade faster than their hardening cycles. A clear architectural schism has emerged: **OpenClaw** and **ZeroClaw** pursue gateway-centric, multi-channel runtimes with heavy session state, while **IronClaw**, **Hermes Agent**, and **QwenPaw** push toward sandboxed, pluggable, multi-agent execution. Across all projects, the loudest user themes are the same: **memory/resource ceilings, restart and recovery integrity, credential safety, and cross-channel reliability**. The ecosystem is converging on a common product thesis — the assistant must be *durable, trustworthy, and proactive* — but no project has yet fully delivered on all three.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | PR Merge/Close Ratio | Release Status | Health Score |
|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | 262 merged / 238 open | **v2026.12.6-beta.2** (beta, restart resilience) | ⚠️ **6.0/10** — mature but heavy debt (P0 data-loss, OOM, config traps) |
| **Hermes Agent** | 50 (43 open) | 50 (41 merged/closed) | 82% closed | **None** — canary v0.23.6 RED (10 failing jobs) | ⚠️ **6.5/10** — efficient merges, blocked release, recovery bugs |
| **IronClaw** | 1 | 12 (12 closed) | **100% closed** | None today (1.4.1-rc.2 already closed) | ✅ **8.5/10** — clean queue, XL features landing, 1 open bug |
| **QwenPaw** | 18 | 48 (9 closed, 39 open) | 19% closed | None (stable 2.3.0.post1; 2.3.1-beta.2 testing) | ⚠️ **6.5/10** — high velocity, beta regressions + key leakage |
| **ZeroClaw** | 9 | 50 (2 closed, 48 open) | **4% closed** | None — pre-v1.0 (tracker #12712) | ⚠️ **6.0/10** — contributor-rich, **CI red blocks merges**, review debt |

**Health score rubric:** weighted composite of release cadence, P0/open-bug load, PR queue closure ratio, and CI/release-blocker status.

**Key observations:**
- **IronClaw** is the only project with a clear PR queue (zero open PRs) and no release blockers — its velocity is "quality-gated," not "throughput-gated."
- **OpenClaw** operates at ~10× the raw volume of peers, but a large fraction of that volume is *maintenance churn* (stability fixes on 1–3-month-old issues).
- **Hermes Agent** and **ZeroClaw** both face **release blockers** (red canary; red CI security gate respectively) — these are ecosystem-wide chokepoints.
- **QwenPaw** and **ZeroClaw** have inverted close ratios (many open PRs), signaling **maintainer review bandwidth** as the binding constraint, not contributor supply.

---

## 3. OpenClaw's Position

### Advantages vs. Peers
- **Scale & ecosystem gravity.** At 500/500 daily updates, OpenClaw is an order of magnitude larger in community throughput than any peer. Its release channel, feature set (multi-channel, workboard, knowledge search), and contributor base make it the de facto reference implementation.
- **Multi-channel breadth unmatched.** OpenClaw has active, tracked delivery integration across Signal, Telegram, WhatsApp, Slack, Matrix, and WebChat. No peer matches this channel surface area.
- **Explicit security-scoping guarantees.** Release v2026.12.6-beta.2 codifies that resumed work stays within the **original requester's access scope** — a mature security primitive peers are still designing (cf. QwenPaw #9130, ZeroClaw #12408).

### Technical Approach Differences
- **Gateway-centric, stateful runtime.** OpenClaw treats long-lived sessions (231k-event transcripts, SQLite WAL, outbox recovery) as first-class — a design that enables rich context but directly produces its worst bugs (WAL inode corruption #207162, 1.9 GB baseline RSS #181432, 19–25s context reads #185111).
- **Contrast:** IronClaw and Hermes Agent are moving *away* from monolithic stateful gateways toward **per-user sandboxes** and **stateless/recoverable turn fences** respectively.

### Community Size Comparison
- OpenClaw's issue comment counts (20–32 on top threads) and PR volume dwarf peers by 5–10×.
- However, peer projects show **higher signal density per thread**: Hermes' #158538 (proactivity, 21 comments) and QwenPaw's #9107/#9061 threads are more architecturally consequential per comment than OpenClaw's long-running OOM/corruption threads, which are largely *symptom reports*.

**Verdict:** OpenClaw is the **incumbent by volume**, but its advantage is defensive — it is absorbing stability debt that more architecturally disciplined peers (IronClaw especially) are designing around.

---

## 4. Shared Technical Focus Areas

Five convergent requirements emerge across the ecosystem:

### 4.1 Context & Memory Management (ALL FIVE)
- **OpenClaw:** bounded context reads (#185111), 1.9 GB RSS (#181432)
- **ZeroClaw:** *the dominant theme* — proactive token-budget compaction (#10780), inert `context_compression` config (#10781), turn-end summaries (#13123), thinking-level selection (#13124)
- **IronClaw:** compaction hardening trio (#7975–#7978), pluggable memory backends (#7661)
- **QwenPaw:** 30× transcript store bloat (#9061), `/compact` unreachable in Bot Mode (#148272)
- **Hermes:** `/reload prompt` (#166017), Bot-Mode context shrink (#148272)
> **Need:** predictable token/disk/memory ceilings with *working* configuration knobs. Silent no-op configs (ZeroClaw) and invisible bloat (QwenPaw) are the fastest ways to lose user trust.

### 4.2 Restart & Recovery Integrity (OpenClaw, Hermes, QwenPaw, IronClaw)
- **OpenClaw:** restart resilience is *the* beta headline (#211352, #200148 hang)
- **Hermes:** silent in-flight work loss on power loss (#166028), `unknown_execution` fence (#164405)
- **QwenPaw:** memory backend startup race → fixed (#8867/#9106); Feishu reconnect → fixed (#8991/#9048)
- **IronClaw:** durable stores on trusted host (#7908)
> **Need:** acknowledge-anything-that-survives-restart. This is table-stakes trust; failures here generate "same bug again" frustration (Hermes #166032 → #134047).

### 4.3 Security & Credential Handling (OpenClaw, QwenPaw, ZeroClaw, IronClaw, Hermes)
- **OpenClaw:** exec-approval hardening (#215547), automation access scoping (#215545), saved-secret reuse (#215411)
- **QwenPaw:** **plaintext API key leakage** (#9122, with PR #9132 in flight)
- **ZeroClaw:** scoped HTTP credentials (#12408), firmware RUSTSEC advisories (#13122/#13127)
- **IronClaw:** workspace-boundary inconsistency between shell and file tools (#8175)
- **Hermes:** `guest_message` routing into core handlers (#166041)
> **Need:** security-by-default — credential redaction, consistent tool sandboxing, and scoped access. **QwenPaw's key leakage is the single most serious security regression** in the dataset.

### 4.4 Cross-Channel Delivery Reliability (OpenClaw, Hermes, QwenPaw, ZeroClaw)
- **OpenClaw:** open delivery-loss bugs across Signal/Telegram/WhatsApp/Slack/Matrix (#101793, #203979, #166583, #128809, #196512)
- **Hermes:** Discord/Telegram/WeChat/Slack turns wedged after restart (#164405)
- **ZeroClaw:** channel transcript corruption (#13130, #13119), captioned media (#12214)
- **QwenPaw:** channel delivery error cancels whole turn (#9098), online/offline toggle request (#9107)
> **Need:** channel parity and observable health. Users cannot distinguish "agent busy" from "agent broken."

### 4.5 Proactivity & Policy Control (Hermes, OpenClaw, QwenPaw)
- **Hermes:** self-scheduling with **approval cards** (#158538), middleware intentional-block (#64662)
- **OpenClaw:** caller-scoped scheduling (#187264), enforceable checkpoints (#138990)
- **QwenPaw:** anti-pre-exploration "direct execution" mode (#9119)
> **Need:** assistants that *act ahead* — but only with explicit, revocable user consent.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Target user** | Power users, multi-channel ops, self-hosters | Desktop + mobile personal assistant users | Agent-runtime developers / infra teams | Enterprise + individual (AgentScope ecosystem) | Rust-native agent developers, HW/firmware-adjacent |
| **Primary feature focus** | Multi-channel gateway, workboard, knowledge | Proactivity, middleware/plugin API, desktop UX | Sandboxed execution, pluggable memory, compaction | Console UI, remote-SSH agents, ACP, team Runtime | Context compaction, thinking budgets, A2A interop |
| **Architecture** | Monolithic stateful gateway (SQLite WAL) | Gateway + desktop shell + mobile beta, turn fences | Persistent per-user Docker sandbox + trusted host | Console + Hub + ACP providers | Rust core, A2A protocol crate, firmware targets |
| **Release posture** | Frequent beta channel | Blocked by red canary | RC-driven, gated | Beta-testing 2.3.1 | Pre-v1.0, roadmap-driven |
| **Notable asset** | Ecosystem scale & channel breadth | Proactivity feature momentum (teknium1) | Cleanest merge hygiene (100% PR closure) | Remote-SSH + enterprise shared-space | Most granular context-cost controls |
| **Biggest liability** | Stability debt at scale | Install/recovery trust erosion | Single sandbox-boundary bug | Key leakage + storage bloat | CI red + review debt |

**Distinct, non-overlapping bets:**
- **OpenClaw** is the **integration breadth** play.
- **Hermes Agent** is the **proactivity + plugin-ecosystem** play.
- **IronClaw** is the **runtime architecture** play (sandboxing/pluggability).
- **QwenPaw** is the **enterprise/team deployment** play.
- **ZeroClaw** is the **cost-efficiency + protocol-interop** play (A2A).

---

## 6. Community Momentum & Maturity

### Activity Tiers

**Tier 1 — Hypervelocity, high churn (maintenance-dominated):**
- **OpenClaw** (500/500 daily) — mature ecosystem in a stabilization struggle.
- **QwenPaw** (48 PRs, 18 issues) — shipping fast, beta regressions accumulating.

**Tier 2 — High-velocity, quality-gated:**
- **IronClaw** (12 PRs, 100% closed) — **the most disciplined project**, landing XL architectural features with a near-empty open queue.
- **ZeroClaw** (50 PRs, 4% closed) — contributor-rich but merge-blocked by CI; high latent velocity.

**Tier 3 — Efficient but release-blocked:**
- **Hermes Agent** (82% close ratio) — excellent throughput undermined by a red canary gating stable.

### Iterating vs. Stabilizing

| Project | Posture | Evidence |
|---|---|---|
| **IronClaw** | **Iterating confidently** | XL sandbox/memory/compaction features merged; no blockers |
| **OpenClaw** | **Stabilizing under duress** | Beta focused on restart resilience; P0 bugs unpatched |
| **QwenPaw** | **Stabilizing, then iterating** | Fixing Nov bugs; but new beta regressions |
| **Hermes** | **Stabilization blocked** | Canary red; recovery bugs cluster |
| **ZeroClaw** | **Pre-stabilization (iteration-heavy)** | 48 open PRs, CI red, pre-v1.0 |

**Maturity ranking (production-readiness):** IronClaw > OpenClaw > QwenPaw ≈ Hermes > ZeroClaw.
**Momentum ranking (feature velocity):** OpenClaw > QwenPaw > ZeroClaw > IronClaw > Hermes.
**Contributor-supply vs. review-bandwidth tension:** Sharpest in **ZeroClaw** and **QwenPaw** (many open, well-scoped PRs awaiting review — e.g., ZeroClaw #10412 open 103 days; QwenPaw `passionworkeer` batch of 8).

---

## 7. Trend Signals

Extracted from cross-project community feedback — actionable for AI agent developers:

1. **Durable, restart-safe state is now a hard requirement, not a feature.** Every project has a recovery bug. The winning pattern is **explicit acknowledgment-based recovery with access-scope preservation** (OpenClaw's beta direction; Hermes' proposed removal of the `unknown_execution` fence). *Build recovery semantics before features.*

2. **Context cost is the new UX battleground.** Token-budget compaction, thinking-level auto-selection, and model-window-aware thresholds (ZeroClaw, IronClaw) are the emerging competitive axis. Users are explicitly optimizing **cost per task**, not raw capability.

3. **Silent no-op configuration destroys trust faster than missing features.** ZeroClaw's inert `context_compression.*` keys and QwenPaw's ignored `--model` flag generate the loudest, most durable complaints. *Fail loud, or don't document the knob.*

4. **Credential safety is the ecosystem's weakest link.** Plaintext key leakage (QwenPaw #9122), secret-reuse UX gaps (OpenClaw #214065), and inconsistent tool sandboxing (IronClaw #8175) appear in *every* project. **Redaction-by-default and consistent boundary enforcement** are table-stakes that no project has fully shipped.

5. **Proactivity-with-approval is the next major feature wave.** Hermes' #158538 (self-scheduling via approvable cards) is the clearest signal; OpenClaw and QwenPaw are converging on adjacent "checkpoint/policy" primitives. The pattern is **agent acts, user approves, agent executes within scope** — combining autonomy with a revocable consent gate.

6. **CI/release health is a first-class product risk.** Red canaries (Hermes) and failing security gates (ZeroClaw RUSTSEC) throttle entire ecosystems' merge velocity. Projects with clean gates (IronClaw) compound their advantages.

7. **Multi-agent / protocol interoperability is the post-1.0 frontier.** ZeroClaw's A2A crate extraction and async session messaging, QwenPaw's ACP/team-Runtime work, and IronClaw's pluggable executors point to a 2027 landscape of **composable agents communicating over standard protocols** rather than monolithic assistants.

### Bottom Line for Decision-Makers
- **Adopting for production today:** IronClaw (cleanest ops) or OpenClaw (breadth, but budget for stability firefighting).
- **Adopting for personal/desktop use:** Hermes Agent (once canary clears) or QwenPaw.
- **Building on for Rust/edge/interop:** ZeroClaw (watch the CI block).
- **The cross-cutting lesson:** *Durability, cost control, and credential safety are the three pillars no project has fully nailed.* That gap defines the next 12 months of competition.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-08** | Source: github.com/NousResearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent shows **heavy sustained activity** on 2026-12-08: 50 issues and 50 PRs updated in the last 24 hours, with a striking **41 of 50 PRs merged/closed** — a strong indicator of an efficient merge pipeline, though the vast majority of those are low-risk `plugin-catalog` entries. The dominant concern is **release stability**: the canary build `canary.20261208T031250Z-v0.23.6` is red with 10 failing jobs (#163973, 46 comments), and a cluster of macOS installer and gateway-restart bugs (#166032, #164405, #166028) points to friction in install/update and recovery paths. Issue inflow (50 updated, 43 still open) outpaces closure (7 closed), suggesting maintainer triage is being outpaced by new reports. No new releases were cut today. Overall health: **actively developed, merge-efficient, but with accumulating stability debt around install, restart recovery, and platform-specific (mobile/Windows ARM64) edges.**

---

## 2. Releases

**No new releases today.** There is no changelog, breaking-change list, or migration note to report.

**Context worth flagging:** The canary release `canary.20261208T031250Z-v0.23.6` (targeting the v0.23.6 line) finished **failure** with 10 red jobs ([Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)). Because this tracker is auto-rewritten by `.github/workflows/stable-release.yml` after every canary run, the red canary is likely gating the next stable cut. Until green, expect no versioned release.

---

## 3. Project Progress

**PR throughput: 41 merged/closed vs. 9 open** — excellent closure ratio. However, nearly all closed PRs are `plugin-catalog` maintenance:

| PR | Change | Link |
|---|---|---|
| #165243 | Add `quote-author` plugin (hook-only, no network/credentials) | [#165243](https://github.com/NousResearch/hermes-agent/pull/165243) |
| #165221 | Update **Lenz** to v2.0.0 (unified `/api/v1/check`, 1–20 statements across fact/citation/math/logic) | [#165221](https://github.com/NousResearch/hermes-agent/pull/165221) |
| #165220 | Add **Neighbor** — zero-dependency "read-neighbors" nudge against file/memory/skill sprawl | [#165220](https://github.com/NousResearch/hermes-agent/pull/165220) |
| #162567 / #164501 | Add **ACE** stock-market search plugin + banner image | [#162567](https://github.com/NousResearch/hermes-agent/pull/162567) |
| #165203 | Re-pin **webgraft** 0.3.5 (search-order fix) | [#165203](https://github.com/NousResearch/hermes-agent/pull/165203) |
| #165184, #165202 | Add **gtfs-timetables** and **cooklang-recipes** (offline, read-only) | [#165184](https://github.com/NousResearch/hermes-agent/pull/165184) |
| #165082 | Re-pin **valun** 0.9.23 (GitBills pre-PR guardrail, 17 tools) | [#165082](https://github.com/NousResearch/hermes-agent/pull/165082) |
| #165034 | Bump **hermes-proton** (fixes garbled accents/emoji, 2FA token burn, calendar date-range) | [#165034](https://github.com/NousResearch/hermes-agent/pull/165034) |
| #165000 | Bump **Antigravity ACP provider** to v0.12.0 | [#165000](https://github.com/NousResearch/hermes-agent/pull/165000) |

**Genuine core-code progress today is thin.** The only non-catalog substantive PR is:
- [#166043](https://github.com/NousResearch/hermes-agent/pull/166043) — `fix: a data_policy_denied refusal names the fix on every surface, never /compress` (OPEN). Improves the `403 data_policy_denied` UX on Desktop and compression paths.

The plugin-catalog activity reflects a **healthy third-party ecosystem** but not core-agent advancement.

---

## 4. Community Hot Topics

Ranked by comment volume / discussion intensity:

1. **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973) — Canary v0.23.6 red (46 comments)** — Auto-tracker for 10 failing jobs. Highest-traffic item today and a release blocker. *Underlying need:* trustworthy canary signal and fast root-cause isolation.

2. **[#158538](https://github.com/NousResearch/hermes-agent/issues/158538) — "Proactivity in Hermes" (21 comments, teknium1)** — Feature proposal: Hermes should *self-schedule* jobs when the user mentions a future need (flight, appointment, deadline), surfacing each as an **approvable card**. *Underlying need:* users want a proactive assistant, not a reactive scheduler — but with an explicit approval gate for trust.

3. **[#64662](https://github.com/NousResearch/hermes-agent/issues/64662) — `llm_execution` middleware should be able to *intentionally block* provider execution (7 comments)** — Currently middleware exceptions are treated as recoverable and execution falls through. *Underlying need:* plugin authors need a first-class "deny" path for policy/safety enforcement.

4. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051) — Desktop redesign regression tracker (6 comments, 1 👍)** — Bugs/UX regressions since the redesigned shell became default (#152168, merged 2026-12-02). *Underlying need:* stabilization of a major, recently-defaulted UI overhaul.

5. **[#142484](https://github.com/NousResearch/hermes-agent/issues/142484) — `_OWN_TAB_PREAMBLE` leaks orphan `about:blank` tab + stale marker per daemon restart (6 comments, 1 👍)** — Resource leak in shared-browser named sessions.

**Pattern:** The community's most engaged discussions are about **agent behavior trust** (proactivity approval cards, middleware blocking) and **release/UI stability**.

---

## 5. Bugs & Stability

**Ranked by severity:**

**P1 (Critical)**
- **[#134047](https://github.com/NousResearch/hermes-agent/issues/134047) — CLOSED** — macOS website download still ships cache-reusing `Hermes-Setup` (same executable that caused a real install failure on 2026-10-06). Closed 2026-12-08, but see the *new* macOS report below.

**P2 (High)**
- **[#166028](https://github.com/NousResearch/hermes-agent/issues/166028) — NEW today** — Power loss / unclean restart **silently loses in-flight conversation work** or fences it behind an unusable pause gate. Directly threatens data integrity.
- **[#164405](https://github.com/NousResearch/hermes-agent/issues/164405) — Gateway restart mid-turn pauses Discord/Telegram/WeChat/Slack conversations indefinitely** via the `unknown_execution` fence. User gets "one" (presumably one message) and is stuck until `/discard`.
- **[#166032](https://github.com/NousResearch/hermes-agent/issues/166032) — NEW today** — macOS "App build out of date" → "Get the installer" routes users to a **June-era `Hermes-Setup`** that fails at `stage=desktop` (npm `EBADENGINE`, needs node ≥ 26) **and damages the checkout venv**. This is essentially a re-report/regression of the just-closed #134047 in a new surface.
- **[#148581](https://github.com/NousResearch/hermes-agent/issues/148581) — `session.resume` fails for three classes of stored sessions** (`storage_unavailable`, `not_found`, `runtime_coordination_required`), all shown in the client's own list. Poor diagnosability (bare reason code, no useful log).
- **[#163919](https://github.com/NousResearch/hermes-agent/issues/163919) — Parallel chat sessions congest the single shared renderer** → app-wide UI stutter across all sessions while turns stream.
- **[#150300](https://github.com/NousResearch/hermes-agent/issues/150300) — Docker image idle self-stop points at nonexistent launcher** (`<root>/.hermes/bin/hermes`), so idle watcher never runs.
- **[#164734](https://github.com/NousResearch/hermes-agent/issues/164734) — Hermes Mobile beta (build 51) freezes on iPad Pro 12.9"**, killed with `0x8BADF00D` (watchdog) ~30–80s after connecting — main thread stuck in SwiftUI updates.
- **[#164494](https://github.com/NousResearch/hermes-agent/issues/164494) — Tracking regressions** from #164247 (dashboard/serve chats run in gateway by default); 3 regressions as of Dec 7.
- **[#165448](https://github.com/NousResearch/hermes-agent/issues/165448) — Windows ARM64: `nvidia-compass` plugin uninstallable** — `fastuuid` (via nemo-compass→litellm) ships no `win_arm64` wheel. Upstream-caused.

**P2 (data loss / correctness)**
- **[#143716](https://github.com/NousResearch/hermes-agent/issues/143716) — Desktop chat image attachments deleted after 24h** while transcript still references them; description-route previews lost on hydration. *(This is a data-loss-adjacent counterpart to #166028.)*

**P3 (Moderate)**
- [#148272](https://github.com/NousResearch/hermes-agent/issues/148272) — `/compact` unreachable in Bot Mode → bots have no way to shrink context.
- [#156562](https://github.com/NousResearch/hermes-agent/issues/156562) & [#157389](https://github.com/NousResearch/hermes-agent/issues/157389) — **Mobile/touch input**: Return always sends on iOS (Shift+Return fails); Group Chat not touch-ready.
- [#141967](https://github.com/NousResearch/hermes-agent/issues/141967) — `recover_local_sessions` restores *every* local receipt at boot → ended/never-used sessions stay live forever.
- [#165448](https://github.com/NousResearch/hermes-agent/issues/165448) — Windows ARM64 plugin install (above).
- [#166023](https://github.com/NousResearch/hermes-agent/issues/166023) — NEW: bare `/webhooks/<route>` scripts fail with `UnscopedSecretError` on multiplexed gateway (webhook silently dropped).
- [#166037](https://github.com/NousResearch/hermes-agent/issues/166037) — NEW: `limit.output` misread as per-token price → false "Expensive Model Warning" on local llama.cpp.
- [#166041](https://github.com/NousResearch/hermes-agent/issues/166041) — NEW (security-adjacent): Telegram `guest_message` updates fall into core text/media handlers.
- [#156855](https://github.com/NousResearch/hermes-agent/issues/156855) — `catalog-dead-repos` weekly delisting aborts on one IP-allow-listed repo.

**Fix PRs exist?** For the `unknown_execution` fence cluster, PR-level fixes weren't listed today, but **RFC [#166029](https://github.com/NousResearch/hermes-agent/issues/166029)** (CLOSED) proposes removing/default-disabling the fence. Only [#166043](https://github.com/NousResearch/hermes-agent/pull/166043) is an open core fix.

---

## 6. Feature Requests & Roadmap Signals

**High-signal requests:**
- **[#158538](https://github.com/NousResearch/hermes-agent/issues/158538) — Proactivity (self-scheduling with approval cards)** — Championed by teknium1, 21 comments. Likely a *headline* feature for the v0.24/v0.25 cycle.
- **[#64662](https://github.com/NousResearch/hermes-agent/issues/64662) — Middleware "intentional block" for `llm_execution`** — Enables safety/policy plugins. Strong candidate for the plugin API roadmap.
- **[#166017](https://github.com/NousResearch/hermes-agent/issues/166017) — CLOSED — `/reload prompt`** to rebuild the cached system prompt after editing `SOUL.md`/`MEMORY.md` without gateway restart. Closed fast; watch for a follow-up PR.
- **[#159973](https://github.com/NousResearch/hermes-agent/issues/159973) — Desktop: make "Pasted content (N KB)" chip viewable** — re-read large pastes on scroll-back.
- **[#145289](https://github.com/NousResearch/hermes-agent/issues/145289) — Kanban: auditable same-repo completion-contract rebind** — operators need PR-rebind without weakening exact-equality checks.

**Prediction:** Proactivity (#158538) and middleware blocking (#64662) are the strongest candidates for the next major feature drop; both have long comment histories and a maintainer/author champion.

---

## 7. User Feedback Summary

**Pain points (real user reports):**
- **Recovery & data integrity is the loudest theme.** Users report lost work on power loss (#166028), conversations stuck forever after gateway restart (#164405), and silently unreachable sessions (#148581). cdvankammen filed two related issues (#164405, #166028) and an RFC (#166029) in three days — a sign of acute pain on messaging platforms.
- **Install/update trust erosion on macOS.** #166032 explicitly references the just-closed #134047, showing users experience the same installer failure through a *new* path. The "Get the installer" banner is a recurring complaint (#123737 referenced).
- **iPad/mobile reliability.** #164734 (watchdog kill) and #156562/#157389 (touch input) suggest the mobile beta is not yet production-ready for many users.
- **Context management frustration.** Bot Mode users can't `/compact` (#148272); long-lived gateway operators want `/reload prompt` (#166017).

**Satisfaction signals:** The fast closure of `/reload prompt` (#166017, same-day) and the steady stream of owner-submitted plugin-catalog PRs indicate an engaged, largely satisfied contributor base. Twelve distinct plugin authors shipped catalog updates today.

**Dissatisfaction signal:** Multiple "this is the same bug again" cross-references (#166032 → #134047) indicate users feel stability fixes aren't sticking across surfaces.

---

## 8. Backlog Watch

Long-lived, high-importance items still open and needing maintainer attention:

| Issue | Age | Why it matters |
|---|---|---|
| [#64662](https://github.com/NousResearch/hermes-agent/issues/64662) | Created 2026-07-14 (~5 months) | Middleware blocking — API-level request, blocks plugin safety ecosystem |
| [#54118](https://github.com/NousResearch/hermes-agent/issues/54118) | Created 2026-06-28 — **CLOSED today** | BG Review OOM on local llama.cpp — closed (as duplicate), no fix PR referenced |
| [#134047](https://github.com/NousResearch/hermes-agent/issues/134047) | Created 2026-10-06 — **CLOSED today** | macOS installer — but re-surfaced as #166032, warranty that closure ≠ resolution |
| [#145289](https://github.com/NousResearch/hermes-agent/issues/145289) | Created 2026-10-26 (~6 weeks) | Kanban completion-contract rebind; only 1 comment |
| [#142484](https://github.com/NousResearch/hermes-agent/issues/142484) | Created 2026-10-21 (~7 weeks) | Browser tab/marker leak on daemon restart; 6 comments, 1 👍, no fix PR |
| [#141967](https://github.com/NousResearch/hermes-agent/issues/141967) | Created 2026-10-20 (~7 weeks) | `recover_local_sessions` restores ended sessions forever; 3 comments, no PR |
| [#148581](https://github.com/NousResearch/hermes-agent/issues/148581) | Created 2026-11-03 (~5 weeks) | `session.resume` fails for whole classes of sessions — core RPC reliability |
| [#150300](https://github.com/NousResearch/hermes-agent/issues/150300) | Created 2026-11-06 (~1 month) | Docker idle self-stop points at nonexistent path |
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | Created 2026-12-02 | Desktop redesign regression tracker — needs close-out cadence after the v0.23 UI default switch |

**Maintainer attention priorities:** (1) the **release-blocking red canary #163973**; (2) the **recovery/data-integrity cluster** (#166028, #164405, #164494, #148581); (3) the **recurring macOS installer surface** — closing #134047 without a verified end-to-end fix appears to have produced #166032 the same day.

---

*Digest compiled objectively from provided GitHub activity data. Comment totals for PRs were `undefined` in the source and are not reported as counts.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-08

## 1. Today's Overview

IronClaw closed out an exceptionally heavy merge day: **12 pull requests were updated and all 12 were closed/merged**, with zero PRs left open. That is a strong signal of sustained maintainer throughput, and several of the merged PRs are large (multiple `size: XL`) structural features rather than trivial fixes. At the same time, **no new releases were cut today**, and the release-train PR (#8110) that promotes `1.4.1-rc.2` is already closed, suggesting the project is consolidating landed work in preparation for the next tagged release. The one active issue (#8175) is a QA-reported behavioral inconsistency between the shell tool and file-write tooling, which is worth watching because it touches a documented safety boundary. Overall, project health looks **strong on velocity and architecture**, with a single unresolved docs/behavior gap carrying moderate user-impact risk.

---

## 2. Releases

**No new releases in the last 24 hours.** The most recent release referenced in the data is the `ironclaw-v1.4.1` tag, and the RC branch was being advanced to `1.4.1-rc.2` via PR #8110 (already closed). No breaking changes or migration notes to report today.

---

## 3. Project Progress

All 12 PRs in the window were **closed/merged**, with clear feature clusters:

**Runtime & Sandbox Architecture**
- [#8075](https://github.com/nearai/ironclaw/pull/8075) — Made the embedded Pi sandbox loop the **startup default**, pinned a Bun/Pi agent-core worker into the sandbox image for benchmark use. *(stacked on #7908)*
- [#7908](https://github.com/nearai/ironclaw/pull/7908) — Spike of canonical executor running inside a **persistent per-user Docker sandbox**, keeping scheduler, authorization, model gateway, and durable stores on the trusted host.
- [#7648](https://github.com/nearai/ironclaw/pull/7648) — Added an experimental **ACP harness executor** with a per-run-profile router over `Arc<dyn TurnRunExecutor>`.

**Memory & Learning Pluggability**
- [#7661](https://github.com/nearai/ironclaw/pull/7661) — MCP-backed memory provider: bind memory backend **by config rather than factory arm** (first half of pluggable memory).
- [#7958](https://github.com/nearai/ironclaw/pull/7958) — Shared post-run **learning review router**, replacing the hidden skill-only learning model installer.

**Context Compaction Hardening**
- [#7975](https://github.com/nearai/ironclaw/pull/7975), [#7976](https://github.com/nearai/ironclaw/pull/7976), [#7978](https://github.com/nearai/ironclaw/pull/7978) — A trio of fixes deriving thresholds from the actual model window, bounding cumulative summarizer input, and hardening oversized-turn cuts.

**Channels, CLI & Correctness**
- [#7396](https://github.com/nearai/ironclaw/pull/7396) — Generic **progressive previews for Slack and Telegram**.
- [#7455](https://github.com/nearai/ironclaw/pull/7455) — CLI fallback to default workspace when cwd overlaps skill roots (closes #7431).
- [#7974](https://github.com/nearai/ironclaw/pull/7974) — Safe projection of untagged legacy observations.

Taken together, the merged set advances **sandboxing, pluggable memory, and compaction reliability** — three pillars of a maturing agent runtime.

---

## 4. Community Hot Topics

Activity volume was low at the community-interaction level (no issue or PR exceeded 1 comment, and no reactions were recorded), which is consistent with a maintainer-driven core team rather than a discussion-heavy community at this stage.

- **Most active issue:** [#8175 [OPEN] [qa-bug] Shell tool writes outside the workspace where write_file refuses](https://github.com/nearai/ironclaw/issues/8175) — 1 comment, reported by `Android-Login-Analysis`.
  - **Underlying need:** Users expect **consistent, documented workspace enforcement** across built-in tools. The gap is not just a bug — the reporter explicitly notes the docs don't clarify that the path limit applies only to file tools. This is a **documentation + security-model clarity** concern.
- **Highest-complexity merged PR (by scope):** [#7648 (ACP harness executor)](https://github.com/nearai/ironclaw/pull/7648) and [#7908 (persistent sandbox executor)](https://github.com/nearai/ironclaw/pull/7908) — both `size: XL`, `scope: sandbox`. These signal strong internal demand for **plug-in executors and isolated runtimes**.

No PR or issue reached a comment or reaction count high enough to qualify as a "hot" thread by normal standards; engagement remains concentrated among core contributors (`serrrfirat` authored 11 of 12 PRs).

---

## 5. Bugs & Stability

| Severity | Item | Status | Notes |
|----------|------|--------|-------|
| **Medium–High** | [#8175](https://github.com/nearai/ironclaw/issues/8175) — `builtin__shell` writes outside the workspace while `builtin__write_file` refuses | **OPEN**, 1 comment | Reproduced on `1.4.1` release binary (commit `b011eb3`). Potential **security-boundary inconsistency**: if the shell tool bypasses the workspace limit that file tools enforce, users may be exposed to unintended filesystem writes. No fix PR referenced yet. |
| **Low** | [#7974](https://github.com/nearai/ironclaw/pull/7974) — legacy observation shape lacking `kind` tag | **MERGED** | Handled safely by omitting invalid observations during projection; fail-closed elsewhere. |
| **Low** | [#7975](https://github.com/nearai/ironclaw/pull/7975) — oversized turn cuts in compaction | **MERGED** | Hardened boundary handling. |

**No crashes or regressions** were reported in this window. The single open bug (#8175) is the one item requiring maintainer follow-up; its severity hinges on whether the shell tool's behavior is intended (and merely undocumented) or an actual sandbox escape.

---

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed today, but the merged PRs strongly telegraph the roadmap:

- **Pluggable memory backends** (#7661) → expect further work on config-driven memory providers, likely landing in a `1.5.x` line.
- **Executor pluggability / ACP harness** (#7648) and **persistent sandbox defaults** (#8075, #7908) → the project is clearly moving toward **isolated, swappable agent execution** as a first-class capability. Given #8075 makes the Pi sandbox the *default*, the next release may include **hosted-sandbox as the standard boot profile**.
- **Progressive channel previews** (#7396) → likely precursor to broader multi-channel streaming UX (Discord, etc.).
- **Compaction intelligence** (#7975–#7978) → model-window-aware context management looks like an ongoing investment; further tuning probable.

**Prediction:** The next tagged release (post-`1.4.1-rc.2`) will likely headline **sandbox-default execution, config-bound memory providers, and compaction hardening**, with channel previews as a user-facing bonus.

---

## 7. User Feedback Summary

Real user signal in this window is limited to one QA report:

- **Pain point:** A QA tester (`Android-Login-Analysis`) found that the **workspace write restriction is inconsistently enforced** between the shell tool and file-write tool, and that **documentation does not state the limit is file-tools-only** ([#8175](https://github.com/nearai/ironclaw/issues/8175)).
- **Implication:** Users relying on IronClaw's workspace isolation for safety cannot currently trust that isolation uniformly. This is a **trust and predictability** issue more than a functional complaint.
- **Satisfaction signals:** None explicitly recorded, but the sheer volume of merged core features suggests an active, invested contributor base. Dissatisfaction is not evident beyond the single documentation-gap bug.

---

## 8. Backlog Watch

Given the data window, the primary item needing maintainer attention is:

- **[#8175](https://github.com/nearai/ironclaw/issues/8175) — Open QA bug (created 2026-11-29, updated 2026-12-07, 1 comment).** This issue has been open for **9 days** with only a single comment and no linked fix PR. Because it concerns a **potential sandbox/workspace boundary inconsistency** on a shipping release binary, it warrants prioritization — either as a code fix or, at minimum, a **documentation clarification** stating that the workspace limit is scoped to file tools. Left unaddressed, it risks eroding user confidence in IronClaw's isolation guarantees.

No other long-unanswered or stale items appear in this window; all 12 PRs were resolved, indicating the maintainers are keeping the open-PR queue essentially clear.

---

*Data source: github.com/nearai/ironclaw — digest generated 2026-12-08. Activity assessment: high merge velocity, zero new releases, one open medium-severity bug.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-08

## 1. Today's Overview

QwenPaw remains a very high-velocity project, with **48 PRs** and **18 issues** updated in the last 24 hours — a healthy ratio skewed toward code contribution. The day's activity is dominated by bug-fix PRs (many from the same contributor, `passionworkeer`, addressing `video_memory`/`creator` edge cases) and a cluster of **2.3.1b2 beta regression reports** from Windows Desktop users. Notably, several high-impact bugs from late November have now been closed by fix PRs: the **memory backend startup race (#8867 → PR #9106)** and the **Feishu WebSocket reconnect failure (#8991 → PR #9048)**. No new releases were cut today, so the project is in a "stabilize before release" posture, likely building toward a 2.3.1 stable. Community sentiment is mixed: strong appreciation for capability, but growing friction around beta stability, rate-limit defaults, and credential leakage.

---

## 2. Releases

**No new releases in the last 24 hours.**

The project is currently on `2.3.0.post1` stable with `2.3.1-beta.2` in testing. Given the number of open beta regressions (#9061, #9125, #9127, #9126), maintainers should consider whether 2.3.1 is ready for stable or needs another beta cycle.

---

## 3. Project Progress

**Merged / closed PRs today (9 total):**

- **[PR #9111](https://github.com/agentscope-ai/QwenPaw/pull/9111)** `[size/XXL]` — *feat(console): connect selected remote agents over SSH.* Users can now add agents from a remote machine via SSH host selection in Agent Management, with local/remote agents sharing a selection context. This is a significant step toward distributed/multi-machine deployments. ✅ Merged.
- **[PR #9106](https://github.com/agentscope-ai/QwenPaw/pull/9106)** `[size/S]` — *fix(memory): wait for startup plugins before lazy workspace creation.* Directly resolves the memory-backend fallback race in **#8867**. ✅ Merged.
- **[PR #9048](https://github.com/agentscope-ai/QwenPaw/pull/9048)** — *fix(feishu): recover from WebSocket connection and cleanup failures.* Shares a backoff policy between initial connection and reconnect, fixing the 14-minute silent disconnect in **#8991**. ✅ Merged.

**Issues closed today (4):** #8867 (memory fallback), #9126 (steer/iteration budget — *invalid*), #9127 (message queue bypass — *invalid*), #8991 (Feishu disconnect).

**In-flight:** 39 open PRs, including new security hardening **[PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)** (credential redaction in agent output) and UI fixes **[PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)** (streaming message preservation).

---

## 4. Community Hot Topics

1. **[Issue #9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)** — *Channel online/offline toggle notifications* (4 comments, open). User `TerebiSAMA` wants a built-in switchable "QwenPaw online ✅ / offline ❌" broadcast per channel so users can distinguish "agent busy" from "agent not running." **Underlying need:** observability and trust in long-running agent deployments; users currently cannot tell if a silent channel is a bug or a busy agent.
2. **[Issue #9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)** — *`qwenpaw task --model` silently ignored* (3 comments, open). CLI model override is discarded when the builder reloads agent config. **Underlying need:** reproducible, scriptable task execution — critical for CI/scheduled jobs.
3. **[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)** — *Transcript store bloats legacy history ~30× (203 MB → 6.0 GB)* (3 comments, open). **Underlying need:** long-lived instance migrations must not explode disk usage; this is a serious regression for production deployments.
4. **[Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** — *Migrate shared-space capability to Hub team Runtime* (1 comment). Enterprise proposal building on #8959, showcasing an already-running `SHARED OwnerSpace` implementation. **Underlying need:** team/multi-user agent collaboration with per-member identity.
5. **[Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)** — *API keys leaked in plaintext in agent replies and tool output* (1 comment). **Underlying need:** security-by-default; File Guard protects reads but not model verbosity.

---

## 5. Bugs & Stability

Ranked by severity (today's updates):

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| 🔴 Critical | [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) | **API key plaintext leakage** in agent replies / tool echoes; keys persist in transcripts, screenshots | ✅ [PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) (credential redaction) |
| 🔴 Critical | [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | **30× storage bloat** in 2.3.1b2 transcript store (203 MB → 6.0 GB) | ❌ No PR yet |
| 🟠 High | [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | `StreamIdleTimeoutError` terminates turn mid-output; 30s watchdog doesn't retry | ❌ No PR yet |
| 🟠 High | [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | Channel delivery error cancels entire agent turn; answer lost | ❌ No PR yet |
| 🟠 High | [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) | `--model` CLI flag silently ignored | ❌ No PR yet |
| 🟡 Medium | [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) | Console UI extremely laggy on ARM64 UOS 20 (Kirin) | ❌ No PR yet |
| 🟡 Medium | [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) | Offset-naive legacy timestamps break session lookup (`TypeError`) | ❌ No PR yet |
| 🟡 Medium | [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121) | Built-in terminal unusable on Platform instances (env var unsettable) | ❌ No PR yet |

**Positive note:** #8867 (memory fallback) and #8991 (Feishu disconnect) both closed with fixes today — good responsiveness on the highest-impact November bugs.

---

## 6. Feature Requests & Roadmap Signals

Likely candidates for upcoming versions (ranked by traction/clarity):

- **[#9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) / [#9128](https://github.com/agentscope-ai/QwenPaw/issues/9128)** — *Per-runner model selection for external ACP agents.* PR already open, low complexity; strong candidate for next minor release.
- **[#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117)** — *Responses API continuation (`previous_response_id` + `store`)* to cut bandwidth on multi-turn image editing. High-value for media workflows.
- **[#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** — *Hub team Runtime* from shared-space capability. Enterprise roadmap item tracking #8959.
- **[#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)** — *Switchable online/offline channel notifications.* Small, high-utility feature; likely to be accepted.
- **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** — *"Direct execution" mode / anti-pre-exploration loop template.* Tied to rate-limit pain; may revive #6321.

**Prediction:** The next release (2.3.1 stable or 2.4.0) will likely bundle: ACP model selection, credential redaction, remote-SSH agent management, and the memory/Feishu fixes already merged. Responses-API continuation and team Runtime are larger efforts likely slated for 2.4+.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Free-tier rate limits:** [#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120) (`llm_max_qpm` default 600 vs. real 20–40 QPM) and [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) (agent burns quota on 25-step exploration before executing). New users on NVIDIA/OpenRouter free tiers hit 429s within a day. **This is the loudest recurring theme today.**
- **Beta instability:** Three separate 2.3.1b2 regressions filed by `li8380` (#9125, #9126, #9127), plus the storage bloat — beta users are finding real breakage.
- **Security trust:** Plaintext key leakage (#9122) erodes confidence; users ask for masking by default.
- **Platform deployment gaps:** [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121) — built-in terminal is unusable on AgentScope Platform because an env-var gate can't be satisfied.

**Satisfaction / use cases:**
- Enterprise users are actively contributing implementations (#9130 shows a working `SHARED OwnerSpace`), signaling serious production adoption.
- Remote-SSH agent management (#9111) addresses real multi-machine workflows.
- Quick turnaround on #8867 and #8991 shows maintainers do respond to high-impact reports.

**Overall sentiment:** Enthusiastic but increasingly demanding — users are pushing QwenPaw from "personal assistant" toward "team/production platform" and expect hardening to match.

---

## 8. Backlog Watch

Long-open or repeatedly-bumped items needing maintainer attention:

- **[PR #8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)** `[first-time-contributor, size/XL]` — *fix(query-error-dump): bound diagnostic dumps and retention.* Open since **2026-11-11** (~4 weeks). Unbounded `qwenpaw_query_error_*.json` growth is a real disk-exhaustion risk. First-time contributor likely needs review guidance.
- **[PR #8894](https://github.com/agentscope-ai/QwenPaw/pull/8894)** `[first-time-contributor, size/S]` — *fix(session-thinking): render discovered models pinned by an agent.* Open since 2026-11-25; small fix awaiting review.
- **[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)** — 30× storage bloat, no fix PR after 4 days. **Highest-priority unaddressed bug.**
- **`passionworkeer` PR cluster** — [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905), [#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907), [#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909), [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911), [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915), [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917), [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932), [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) — eight small, well-scoped robustness fixes all open since late November. These are low-risk and could be batched-reviewed/merged to reduce PR debt.

**Recommendation:** Prioritize review of the `passionworkeer` batch and #8678 to unblock contributors, and assign an owner to #9061 (storage bloat) before it reaches stable users.

---

*Digest generated from GitHub activity for 2026-12-08. All links point to `github.com/agentscope-ai/QwenPaw`.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-08

## 1. Today's Overview

ZeroClaw shows a **high-velocity, pre-v1.0 development phase** with 50 PRs updated in the last 24 hours (48 still open) against 9 issue updates—a clear sign that maintainers and contributors are prioritizing code delivery over triage. No new releases landed today, consistent with an active roadmap-to-v1.0.0 tracker (#12712) that is still being shaped. The dominant theme across today's activity is **context management and runtime intelligence**: multiple overlapping PRs (#13123, #13124, #13125, #12038, #12059) are converging on token-budget compaction, thinking-level selection, and reasoning-effort propagation. Meanwhile, a security advisory (`RUSTSEC-2026-0649`) and several S2-severity channel bugs remain open, suggesting the project is in a healthy but contested stabilization window.

## 2. Releases

**None.** No new releases were published in the last 24 hours. The project's next milestone is tracked under [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) (Roadmap to v1.0.0), which replaces the earlier version plan in FND-001 §6.

## 3. Project Progress

Only **two PRs were closed** today, one of which is a security fix:

- **[#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) (CLOSED)** — `fix(deps): update serde_json to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650`. Bumped `serde_json` from 1.0.154 → 1.0.157 in the root `Cargo.lock` to clear two advisories that were failing `cargo deny check` and turning the Security job red on every PR. **Follow-up issue [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) was filed** to update two firmware lockfiles (`firmware/esp32/Cargo.lock` at 1.0.149 and `firmware/zeroclaw-fw-protocol/Cargo.lock`) that still pin the vulnerable version.
- **[#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) (CLOSED)** — `fix(infra): keep created_at of retained rows when replacing an ACP transcript`. Fixed a bug where `AcpSessionStore::replace_messages_inner` flattened `created_at` timestamps on all retained messages during trim/restore operations.

**Features advancing (open but actively updated):**
- **[#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123)** — opt-in turn-end summary compaction (XL size).
- **[#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038)** — summarize older turns when context window fills (the long-running fix for inert `context_compression`).
- **[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)** / **[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)** — auto thinking-level selection and reasoning-effort propagation to OpenAI-style providers.
- **[#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)** — folds message text into outbound media captions (addresses [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214)).

## 4. Community Hot Topics

Ranked by comment activity:

1. **[#12712 — [Tracker]: Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** (7 comments, 1 👍). This is the single most-discussed item and the project's north star. It replaces FND-001 §6 with a dated release plan. Underlying need: **the community wants a concrete, dated path to a stable 1.0** and clarity on which features ship when.
2. **[#10781 — Remove or implement inert context/history config keys](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** (6 comments). Users set `context_compression.*`, `history_pruning.keep_recent`, `collapse_tool_results`, `keep_tool_context_turns` expecting token savings—and get **no behavior change**. Underlying need: **trust in configuration surface**; silent no-ops erode user confidence.
3. **[#10780 — Restore proactive token-budget context compaction](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** (5 comments, S2, p1, in-progress). The systemic root cause behind #10781: v0.8.5 has no proactive token-budget compaction, only message-count trimming. Underlying need: **cost control and long-session reliability**, especially for users running exhaustive agentic workloads.

These two issues are tightly coupled and appear to be THE dominant engineering theme right now, directly mirrored by PRs #12038 and #13123.

## 5. Bugs & Stability

Ranked by severity:

**S2 — Degraded behavior:**
- **[#13130 — channel turn stopped at max_tool_iterations persists [turn-context] preamble + duplicate user row](https://github.com/zeroclaw-labs/zeroclaw/issues/13130)** (1 comment). A channel turn that hits `max_tool_iterations` writes a synthetic user-role prompt into the transcript and duplicates the last user row. **Fix PR exists: [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131)** keeps the summary prompt out of the channel transcript.
- **[#13119 — channel breadcrumb record stays `true` after first history row stops being the trim marker](https://github.com/zeroclaw-labs/zeroclaw/issues/13119)** (1 comment). The persisted `history_crumb_flags` state desynchronizes from the actual trim marker. **No fix PR identified yet.**
- **[#10780 — No proactive token-budget compaction](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** (S2, in-progress). Systemic, produces unbounded context growth.

**High-severity security:**
- **[#13122 — ci: Advisory scan failed (RUSTSEC-2026-0649)](https://github.com/zeroclaw-labs/zeroclaw/issues/13122)**. Auto-filed by GitHub Actions on 2026-12-07. Partially resolved by PR #13126 (root lockfile), but **firmware lockfiles remain vulnerable** per [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127). *This is the highest-priority open item* — a red CI Required Gate blocks all PR merges.

**Low severity / forward-looking:**
- **[#13132 — OpenAI TTS provider falls back to `tts-1`, shut down 2027-01-06](https://github.com/zeroclaw-labs/zeroclaw/issues/13132)** (0 comments). Low severity today (TTS off by default) but becomes a hard failure in ~13 months. **No fix PR yet** — a good candidate for a quick maintenance fix.

## 6. Feature Requests & Roadmap Signals

Active feature requests and their implied v1.0 relevance:

- **[#12214 — Outbound media markers cannot carry a caption](https://github.com/zeroclaw-labs/zeroclaw/issues/12214)** (enhancement, channel). Users want single captioned media messages on Telegram/WhatsApp. **PR [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) is open and directly implements this** — high likelihood of landing before v1.0.
- **[#10781 — Implement or remove inert config keys](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** (enhancement, docs, p2, accepted). Either wires up the keys or removes them from docs—**likely gated on #10780's compaction work**.
- **Thinking-level auto-selection** ([#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)), **reasoning-effort propagation** ([#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125), [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059)) — a cluster of **adaptive-cost features** that let ZeroClaw spend fewer tokens on trivial requests and more on hard ones. Strong v1.0 candidates.
- **A2A protocol extraction** ([#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712)) and **async `sessions_message`** ([#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259), per RFC #11027 / tracker #11119) signal **multi-agent interoperability** as a major post-0.8 theme.
- **Pluggable web search** ([#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061), Perplexity) and **new model providers** ([#13129](https://github.com/zeroclaw-labs/zeroclaw/pull/13129), LowRefusal) show continued **provider-surface expansion**.

**Prediction for next version:** turn-end summary compaction + the context_compression config implementation are the most likely headline features, directly closing #10780/#10781 which have been open since September 2026.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Silent no-op configuration** (#10781, #10780) is the loudest complaint: users set documented knobs expecting token savings and observe nothing. This is a trust/reliability issue, not just a feature gap.
- **Channel transcript corruption** (#13130, #13119): duplicated user rows, sticky breadcrumbs, and leaked internal prompts degrade conversation history integrity for anyone using channel integrations.
- **CI red blocking contributions** (#13122): the advisory failure on `CARGO_DENY` blocks every PR's pipeline—developers feel this as friction on their contributions.

**Use cases driving requests:**
- Long-running agentic sessions needing **cost control** (compaction, thinking levels).
- Rich **channel messaging** (captioned media, clean transcripts).
- **Multi-agent / A2A interop** and durable async messaging for delegated work.

**Satisfaction signals:** The 1 👍 on #12712 and the volume/heterogeneity of open PRs (web search, providers, A2A, session ownership) suggest an active, engaged contributor base. Misery is concentrated around the **inert config surface** and **CI friction**, not core architecture.

## 8. Backlog Watch

Long-unanswered or important items needing maintainer attention:

| Item | Age | Status | Why it matters |
|---|---|---|---|
| **[#12114 → #13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127)** | 1 day | Open, 0 comments | Firmware lockfiles still on vulnerable `serde_json`; CI stays red until fixed. |
| **[#10412 — Extract atomic session-ownership claim into SessionBackend](https://github.com/zeroclaw-labs/zeroclaw/pull/10412)** | ~103 days | Open, XL, breaking-change | Foundational concurrency/security refactor; risky and long-stalled. |
| **[#11712 — Extract A2A protocol into dedicated crate](https://github.com/zeroclaw-labs/zeroclaw/pull/11712)** | ~56 days | Open, XL, risk:high | Large architectural consolidation; needs maintainer review bandwidth. |
| **[#12408 — Manage scoped HTTP credentials](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)** | ~25 days | Open, needs-author-action | Author has documented restacks/responses—waiting on maintainer review. |
| **[#13132 — OpenAI `tts-1` shutdown 2027-01-06](https://github.com/zeroclaw-labs/zeroclaw/issues/13132)** | 1 day | Open, 0 comments | Low-severity now, hard failure later; a cheap preventive fix. |
| **[#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** & **[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** | ~88 days | Open, accepted | Long-standing; now has #12038/#13123 PRs attached—keep these moving. |

**Overall health assessment:** ZeroClaw is **active and contributor-rich**, with a clear v1.0 focus, but carries **maintainer-review debt** (three XL/high-risk PRs open ≥25 days) and an **unresolved CI security block** that, if left unaddressed, will throttle merge velocity. The context-management cluster is the project's central narrative and its biggest user-trust risk.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*