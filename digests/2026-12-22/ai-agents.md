# OpenClaw Ecosystem Digest 2026-12-22

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-22 02:38 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-22

## 1. Today's Overview

OpenClaw shows **very high throughput** today: 500 issues and 500 PRs updated in the last 24 hours, with 468 PRs merged/closed against only 32 still open — a strongly merge-biased cadence typical of a mature release train. Three releases landed (two stable/beta lines plus an LTS-equivalent `extended-stable`), indicating active backporting and stabilization work alongside feature development. However, the open-issue backlog is dominated by long-lived P1/P2 items (some dating to July–September 2026) carrying `clawsweeper:needs-maintainer-review` and `needs-product-decision` labels, suggesting **triage throughput is lagging behind intake**. Overall project health is strong on the delivery side, with a visible accumulation of unresolved correctness/security issues that warrant maintainer attention.

## 2. Releases

Three releases were published:

- **v2026.12.18-beta.3** — Beta line. Highlights:
  - Quota-exhaustion recovery: when a model runs out of quota, a compatible fallback can resume from recorded tool results without repeating completed work or losing delegated-task tracking (#227712, #227348 — thanks @VACInc, @daniel-lxs).
  - Fix for overdue one-shot jobs after a Gateway restart (details truncated in source).
  - No breaking changes or migration notes stated.

- **v2026.12.17** — Stable line. 241 commits, 199 PRs, 88 contributors. Release notes and changelog are published in two formats at `docs.openclaw.ai/releases/...`. No breaking changes called out in the provided excerpt.

- **v2026.11.34** — `extended-stable` (LTS-equivalent) gateway-only release. Contents: OpenClaw from late November 2026 plus critical security updates, reliability/performance fixes, and new model support. **Recommended for operators on LTS tracks**; no migration steps documented in the excerpt.

> Note: The beta.3 changelog appears truncated mid-sentence ("overdue one-shot r…"); full notes should be consulted before upgrading.

## 3. Project Progress

Today's merged/closed PR volume (468) is dominated by a large batch of **UI/automation ergonomics fixes** from the `roboclaw-bot` contributor, most closed on 2026-12-22:

- **Automations UX overhaul** (multiple closed PRs): choosing delivery accounts by name (#199281), recipients by conversation/thread (#199330), time zones without typing zone IDs (#199315), model/reasoning choices scoped to the task (#199383), and Android equivalents (#199310, #199390).
- **Inbox/Research UI**: finding questions, handoffs, and decisions in the Inbox (#194147); restoring a live-updating Deep Research card in chat (#194888).
- **Settings reorganization series** (parts 1–6 of 24, #199796–#199801): documentation of Settings page organization, redirecting old links, removing duplicated model selectors, adding a General Settings landing page.
- **Android reliability**: keeping messages sent during long turns from timing out (#229329).
- **CI hardening**: blocking new per-file ratchet violations on main (#229972).

Still-open PRs advancing notable features: sandbox workspace separation (#215616, security-sensitive), OpenClaw ID v2 child sessions (#229961), cache-TTL pruning fix (#222440), faster fork preparation in compacted chats (#229760), and Slack DM thread-opener correctness (#229987).

## 4. Community Hot Topics

Most active discussions (by comment count):

1. **[#167609](https://github.com/openclaw/openclaw/issues/167609)** (20 comments) — Code Mode reports guest-script TypeErrors as `code internal_error`, indistinguishable from host failures. *Underlying need:* better error taxonomy/observability so operators can tell user-code bugs from platform bugs.
2. **[#158144](https://github.com/openclaw/openclaw/issues/158144)** (11 comments) — `claude-cli` long-lived sessions stay pinned to a weekly-limited Anthropic profile instead of rotating through `auth.order`. *Need:* correct multi-account failover for subscription auth.
3. **[#202001](https://github.com/openclaw/openclaw/issues/202001)** (11 comments) — System prompt section churn invalidates prompt cache between requests in one session. *Need:* stable prompt assembly to protect cache economics.
4. **[#193355](https://github.com/openclaw/openclaw/issues/193355)** (9 comments) — GPT-Live Mac Talk answers as generic ChatGPT instead of the configured agent. *Need:* identity/context fidelity in voice surfaces.
5. **[#192088](https://github.com/openclaw/openclaw/issues/192088)** (9 comments) — `config.patch` doesn't warn that a restart-required change will self-restart the Gateway. *Need:* honest, actionable API contracts.

Hot PRs: [#229299](https://github.com/openclaw/openclaw/pull/229299) (live turn timer resets on reload/chat switch), [#229984](https://github.com/openclaw/openclaw/pull/229984) (Tool Search batch limit handling), [#229893](https://github.com/openclaw/openclaw/pull/229893) (one-click pause/resume of a chat's automations).

**Pattern:** a large share of top threads concern **auth-provider routing and session-state correctness** — the two areas generating the most operator friction.

## 5. Bugs & Stability

Ranked by severity (P0 highest):

- **P0 — [#117742](https://github.com/openclaw/openclaw/issues/117742)** `apply_patch` multi-file failure leaves earlier deletions committed (data loss). Open since 2026-08-02; no new fix PR.
- **P0 — [#153401](https://github.com/openclaw/openclaw/issues/153401)** Update recovery requires manual service/state/diagnostic intervention (crash-loop, security). Maintainer-tagged, still open.
- **P1 — [#228360](https://github.com/openclaw/openclaw/issues/228360)** Claude CLI returns HTTP 400 third-party usage in fresh sessions on 2026.12.15/16 — **regression**, related to #86761.
- **P1 — [#213522](https://github.com/openclaw/openclaw/issues/213522)** WhatsApp channel disconnects every ~10 min (status=500) on exact 600/1200/1800s cadence (message loss).
- **P1 — [#197422](https://github.com/openclaw/openclaw/issues/197422)** Talk keeps delegating after Control UI Gateway socket drops; tools then fail with "operator run authority" error.
- **P1 — [#117763](https://github.com/openclaw/openclaw/issues/117763)** Reef notify-only messages acknowledged/delivered after being queued only in ephemeral buffer (message loss).
- **P1 — [#117770](https://github.com/openclaw/openclaw/issues/117770)** Channel ingress identity ignores `lane_key`, silently dropping acknowledged messages.
- **P1 — [#226377](https://github.com/openclaw/openclaw/issues/226377)** (CLOSED) WebChat retried a busy Codex thread for 9 minutes per send with no way to stop the background command.
- **P2 (security)** — [#114893](https://github.com/openclaw/openclaw/issues/114893) cron webhook bearer token attached to any job-supplied host; [#152579](https://github.com/openclaw/openclaw/issues/152579) voice-call staleness token only issued for Twilio (late plivo/telnyx callbacks answer the previous question); [#97660](https://github.com/openclaw/openclaw/issues/97660) `secrets apply` deletes non-migrated credentials when two env vars share a value.
- **P2 (data loss)** — [#124390](https://github.com/openclaw/openclaw/issues/124390) `apply_patch` reports success while rewriting bytes outside the hunk (indentation/BOM/CRLF/EOF).

**Fix-PR status:** several P2 items carry `clawsweeper:linked-pr-open` (e.g., #204135, #205487, #217111, #205410, #204197, #205312), meaning candidate fixes exist but are not yet merged. The P0/P1 data-loss and message-loss issues largely lack attached fix PRs.

## 6. Feature Requests & Roadmap Signals

Active feature requests likely to influence upcoming releases:

- **[#164954](https://github.com/openclaw/openclaw/issues/164954)** — voice-call: scoped tool allowlist for phone calls plus caller identity for `toolsBySender`. Security-review tagged.
- **[#174301](https://github.com/openclaw/openclaw/issues/174301)** — voice-call: `transfer_call` to hand a live call to a human (agent tool, RPC, CLI, realtime).
- **[#166158](https://github.com/openclaw/openclaw/issues/166158)** — expose host-resolved `derivedTargets` to `before_tool_call` hooks for policy plugins.
- **[#200112](https://github.com/openclaw/openclaw/issues/200112)** — resumable small-host bootstrap with bounded acceptance receipts (installed/running/inference-ready states).
- **[#198910](https://github.com/openclaw/openclaw/issues/198910)** — release-matched synthetic example for offline migration/lifecycle qualification.

**Prediction:** the voice-call scoped-permissions cluster (#164954, #174301, #166158) is coherent enough to land as a bundled "voice-call security & escalation" feature set. Bootstrap resumability (#200112) aligns with the recurring update-recovery pain in #153401/#198514 and is a plausible next-version reliability theme.

## 7. User Feedback Summary

- **Auth/account routing is the #1 pain point.** Multiple reports (#158144, #203326, #204135, #203019, #229835) describe subscription/OAuth profiles not being selected correctly, weekly limits not triggering rotation, and Codex subscription routes requiring an inference relay. Users are running multi-account setups that the routing layer doesn't fully honor.
- **Silent data/message loss erodes trust.** #117763, #117770, #117742, #124390, #200986 (assistant content delivered mid-run never memory-indexed on abnormal end) are all "it said it worked, but it didn't" classes of failure.
- **Prompt-cache economics matter to users.** #202001 and #217111 show users diagnosing cache invalidation themselves — sophisticated operators are sensitive to per-turn cost.
- **UX friction in configuration and automation editing** is being actively reduced (the large roboclaw-bot batch), suggesting prior dissatisfaction with raw-ID entry and hidden advanced fields.
- **Satisfaction signals:** high contributor count (88 in v2026.12.17), fast merge cadence, and community members submitting detailed live repros and even local patches (e.g., #206188) indicate an engaged, technically capable user base.

## 8. Backlog Watch

Important items with minimal maintainer movement:

- **[#117742](https://github.com/openclaw/openclaw/issues/117742)** (P0, data loss, open since 2026-08-02) — `apply_patch` partial-commit bug; no fix PR.
- **[#153401](https://github.com/openclaw/openclaw/issues/153401)** (P0, maintainer-tagged, crash-loop/security, open since 2026-09-20) — update recovery requires manual intervention.
- **[#114893](https://github.com/openclaw/openclaw/issues/114893)** (P2, security, open since 2026-07-28) — cron webhook token leakage to arbitrary hosts.
- **[#97660](https://github.com/openclaw/openclaw/issues/97660)** (data-loss/security, open since 2026-06-29) — `secrets apply` deletes non-migrated credentials.
- **[#117763](https://github.com/openclaw/openclaw/issues/117763)** / **[#117770](https://github.com/openclaw/openclaw/issues/117770)** (P1, message loss, open since 2026-08-02) — durable ingress identity bugs.
- **[#164954](https://github.com/openclaw/openclaw/issues/164954)**, **[#174301](https://github.com/openclaw/openclaw/issues/174301)**, **[#166158](https://github.com/openclaw/openclaw/issues/166158)** (security-review, open since Oct 2026) — voice-call permission model awaits product decision.
- Long-running PRs awaiting author/maintainer: **[#215616](https://github.com/openclaw/openclaw/pull/215616)** (sandbox workspace separation, security-sensitive, open since 2026-12-08), **[#149408](https://github.com/openclaw/openclaw/pull/149408)** (workboard strict-schema fix, open since 2026-09-15).

**Recommendation:** prioritize the P0 `apply_patch` atomicity issue and the update-recovery cluster — both have clear user-impact narratives and appear stalled on product/maintainer decision rather than technical complexity.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Snapshot date:** 2026-12-22 | **Projects:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape is bifurcating into a **mature core reference stack** (OpenClaw) and a **fast-following field of differentiated challengers** (Hermes, QwenPaw, ZeroClaw, IronClaw). Activity is concentrated in five clusters: **session/context lifecycle correctness**, **auth-provider routing and multi-account failover**, **security hardening (allowlists, sandboxing, secret scrubbing)**, **multi-channel/multi-device reliability**, and **remote/thin-client architectures**. Across projects, the dominant engineering risk has shifted from feature gaps to **silent correctness failures** — context loss, message loss, false success confirmations, and resource leaks at scale. Enterprise/self-host adoption signals (Azure Entra ID, Office 365 SMTP, private CAs, multi-room hosted deployments) are now visible in community feedback, indicating the category is moving out of hobbyist use.

---

## 2. Activity Comparison

| Project | Issues (updated / closed) | PRs (updated / merged-closed) | Releases (last 24h) | Health Score* | Momentum Tier |
|---|---|---|---|---|---|
| **OpenClaw** | 500 / n/a (backlog P0/P1 aging) | 500 / 468 merged-closed (32 open) | 3 (beta.3, stable, extended-stable) | **8.5 / 10** | Tier 1 — Mature release train |
| **Hermes Agent** | 50 / 2 closed | 50 / 10 merged-closed (40 open) | 1 (canary v1.0.8) | **6.5 / 10** | Tier 2 — High intake, backlog pressure |
| **QwenPaw** | 29 / 4 closed | 50 / 22 merged-closed | 0 | **6.0 / 10** | Tier 2 — Bug-fix latency lagging intake |
| **ZeroClaw** | 39 / 29 closed | 50 / 33 merged-closed (17 open) | 0 | **8.0 / 10** | Tier 1 — Hardening sprint |
| **IronClaw** | 1 / 0 | 0 / 0 | 0 | **N/A (quiet)** | Tier 3 — Maintenance window |

\*Health score is a composite heuristic weighing merge throughput, backlog age, P0/P1 fix coverage, release cadence, and security responsiveness. IronClaw scored N/A due to insufficient signal.

**Key observations:**
- **OpenClaw and ZeroClaw** are the only projects operating at genuine release-train cadence with high merge throughput.
- **Hermes and QwenPaw** exhibit the classic "intake > resolution" imbalance — 40 open PRs and growing bug backlogs respectively.
- **IronClaw** was effectively dormant on this date, offering no responsiveness signal.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of contributor base:** 88 contributors on a single stable release (v2026.12.17) vs. Hermes/QwenPaw where activity is concentrated in a handful of maintainers (e.g., `teknium1`, `passionworkeer`).
- **Release maturity:** Operates three parallel release channels (stable, beta, `extended-stable` LTS-equivalent) — a governance structure none of the peers match. ZeroClaw ships versioned but without an LTS track; Hermes' only recent artifact is a canary.
- **Integration breadth:** Voice-call, WebChat, Slack, WhatsApp, Android, and Deep Research surfaces coexist with shared session semantics — broader than QwenPaw's channel set or ZeroClaw's enterprise-email focus.

**Technical approach differences:**
- OpenClaw favors a **plugin + hooks architecture** (`before_tool_call`, `toolsBySender`, `derivedTargets`) enabling policy extension without forking — more open than ZeroClaw's schema-enforced sandbox policy (still stalled in PR #7821) or Hermes' plugin-served skill catalogs.
- OpenClaw's prompt-cache economics (#202001, #217111) are treated as a first-class operator concern; peers discuss cache hits reactively (e.g., QwenPaw #9328 ChatGPT 0% cache hits).

**Community size comparison:**
- OpenClaw is roughly **5–10× more active** than any single peer by raw issue/PR volume (500 vs. 50/50/39/1). However, this is also its liability: P0 bugs (e.g., #117742 `apply_patch` data loss, open since 2026-08-02) age longer than equivalents in smaller projects, where a single maintainer can close an S0 in a day (ZeroClaw #13308).

**Positioning:** OpenClaw is the **reference implementation and integration hub**, but its triage throughput — not its engineering capability — is the binding constraint.

---

## 4. Shared Technical Focus Areas

Five requirements are emerging across **multiple** projects, indicating category-level rather than project-specific needs:

| Cross-cutting need | OpenClaw | Hermes | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Session/context integrity** | #202001 (prompt churn), #167609 (error taxonomy) | #173654 (P1 silent context wipe), #173523 (compaction mutex) | #9295 (3.49M-token session collapse), #9323 (skill catalog bloat) | #13308/#13379 (memory clear/reindex cross-agent loss) | — |
| **Auth-provider routing / multi-account failover** | #158144, #203326, #204135 (subscription profile pinning) | — | #9328, #9329 (subscription cache + fallback failure) | #7342 (Azure Entra ID) | — |
| **Remote / thin-client access** | (native apps) | #172094 (Hermes Light, no local runtime) | #9362/#9366 (mobile relay broken on 2.3.1) | — | — |
| **Security hardening (allowlist / secret / sandbox)** | #114893 (cron webhook token leak), #97660 (secrets apply) | #173089 (env scrub gaps), #172895 (MCP approval bypass) | #9345 (password leak), #9412 (approval downgrade) | #11058, #12118 (S0 allowlist bypasses), #12314 (cmd.exe hijack) | — |
| **Durable message delivery / honest confirmations** | #117763, #117770 (silent message loss) | #30708 (BlueBubbles dedup) | #9412 (wrong-session notifications) | #13493 (false reminder confirmations) | — |

**The strongest shared theme is "silent failure of state."** Every active project except IronClaw has at least one P0/P1 issue where the system reports success while losing context, messages, or memory. This is the category's dominant trust risk.

**Context.dev** appears as a convergent feature request in **both IronClaw (#8182) and QwenPaw (#9408/#9409)** — suggesting a vendor-neutral web-search integration pattern is forming.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Primary focus** | Full-surface personal assistant platform | Multi-room / hosted agent runtime + Desktop | Multi-agent production deployments | Security-hardened, enterprise/self-host | Minimal, quiet, extensions-first |
| **Target users** | Power users, multi-account operators, plugin devs | Self-hosters running always-on rooms; Desktop users | Multi-agent operators (incl. CJK markets) | Regulated/enterprise, fleet operators | Early adopters waiting on maintainer signal |
| **Architecture signal** | Plugin + hooks, multi-channel, LTS channels | Desktop thick/thin split (Hermes Light), orchestrator/inbox | Channel-heavy, harness (Codex) agents, plugin runtime | Rust-native, schema-enforced sandbox, SQLite memory | Rust packages, host-managed approval + key injection |
| **Standout strength** | Ecosystem breadth & governance | Desktop experience & delegation orchestration | Chinese-language / multi-agent channel coverage | Same-day S0 closure velocity | Low surface area, clear extensibility pattern |
| **Standout weakness** | Triage latency on P0s | Backlog growth, state/compression debt | Bug-fix latency vs. intake; mobile regressions | Long-stalled XL PRs (sandbox schema) | Near-zero activity signal |

**Notable divergence:** ZeroClaw's same-day closure of three S0 security issues contrasts sharply with OpenClaw's 5-month-old P0 data-loss bug — suggesting **smaller, security-focused teams can out-respond larger platforms** on critical correctness work. Hermes and QwenPaw occupy the middle: high engagement, but architectural debt (session state, compaction) not yet resolved.

---

## 6. Community Momentum & Maturity

**Tier 1 — Rapidly iterating with strong throughput (mature governance):**
- **OpenClaw:** Merge-biased cadence (468/500 PRs closed), triple release channels, 88 contributors. *Risk:* backlog aging on P0/P1.
- **ZeroClaw:** 29/39 issues closed, 33/50 PRs merged, three S0s resolved same-day. *Risk:* XL security PRs stalled on author action.

**Tier 2 — High engagement, backlog pressure, architecture debt:**
- **Hermes Agent:** 40 open PRs vs. 10 closed; hottest thread open since August (#77253). Active but accumulation is outpacing resolution.
- **QwenPaw:** 25 open issues vs. 4 closed; fix-PR coverage only ~27% of listed bugs. Contributor-friendly but release cadence lags.

**Tier 3 — Dormant / maintenance window:**
- **IronClaw:** Zero PRs, zero releases, one untouched feature request. Stability positive, responsiveness unevaluable.

**Stabilization signals:** OpenClaw and ZeroClaw are **stabilizing** (LTS/security sprints). Hermes and QwenPaw are **still expanding surface area** while firefighting state bugs — a classic pre-1.0 pattern.

---

## 7. Trend Signals

Five industry trends are legible from this snapshot, with direct implications for AI agent developers:

1. **Context budgeting is the new scaling problem.** Long-running sessions hit hard walls (QwenPaw #9295: 3.49M tokens, 13× window; #9323: 22.6k chars of skill metadata per turn). Developers must design **explicit context accounting, compaction triggers, and media reclamation** from day one — not retrofit them. CJK/non-English users surface undercounting defects that English-only testing misses.

2. **Silent correctness failures erode trust faster than crashes.** "It said it worked but didn't" (OpenClaw #117763, ZeroClaw #13493, QwenPaw #9412) is a category-wide pattern. Agents need **durable, honest delivery receipts** and **fail-closed semantics** — not optimistic acknowledgments.

3. **Auth-provider routing is a first-class subsystem.** Multi-account OAuth/subscription setups are common (OpenClaw #158144, QwenPaw #9328/#9329), and cache-hit economics matter to sophisticated operators. Treat provider selection, rotation, and failover as **infrastructure**, not configuration.

4. **Security posture is a differentiator, not a checkbox.** Allowlist bypasses (ZeroClaw S0s), secret leaks (QwenPaw #9345, OpenClaw #97660), and approval-path gaps (Hermes #172895, QwenPaw #9412) are actively exploited classes. Sandboxing schemas and env-scrub lists need **canonical, enforced** definitions — ZeroClaw's stalled PR #7821 is a cautionary tale.

5. **Thin-client / remote-gateway architectures are emerging.** Hermes Light (#172094) and QwenPaw's mobile relay work (#9362/#9366) show users want **Desktop/mobile as clients** to a remote runtime, with opt-in device access. This inverts the current local-first assumption and will reshape session-state design.

6. **Enterprise adoption is arriving via compliance.** Azure Entra ID, Office 365 STARTTLS, private CA paths, and fleet-scale cron jitter requests (#7342, #11751, #11747, #10969) signal regulated deployments. **Audit trails for agent self-modification** (ZeroClaw #3672, open 9 months) will become table stakes.

**Bottom line for developers:** the category's competitive frontier has moved from *capability* (what the agent can do) to *accountability* (whether it does what it says, safely, at scale, for non-English and enterprise users). Projects that solve context accounting, honest delivery, and enforced sandboxing — not just add channels — will lead the next cycle.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-22 | **Repository:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** heading into the holiday period: 50 issues updated in the last 24h (48 still open vs. only 2 closed), 50 PRs touched (40 open, 10 merged/closed), and one new canary release (`canary.20261221T065238Z-v1.0.8`). The issue-to-close ratio is a caution flag — the inbound rate is clearly outpacing resolution, and the tracker is accumulating a growing stock of open reports. Several long-lived P1/P2 stability items (mid-session context loss, hosted-room busy loops, desktop read-aloud regressions) resurfaced today with renewed discussion, indicating persistent architectural debt in session/compression state handling. On the positive side, maintainer-led fix PRs by `teknium1` (plugin loading races, DB open races, test worker slots) and a strong batch of fail-closed security fixes suggest the core team is prioritizing reliability over new surface area. Overall health: **active and responsive, but backlog pressure is building, and data-integrity bugs are the dominant risk class.**

---

## 2. Releases

### `canary.20261221T065238Z-v1.0.8` (canary channel)
- **Release date:** December 21, 2026
- **Type:** Canary pre-release (not stable; expect rough edges)
- **Contents (from release notes):** Canary build shipped with a downloadable **Hermes Desktop** artifact — macOS Apple Silicon (M-series) DMG hosted on `hermes-assets.nousresearch.com`. The full builds table and multi-platform assets were referenced but truncated in the data provided; channel/asset details for Windows/Linux were not visible.
- **Breaking changes / migration notes:** None stated in the visible release text. As a canary, users on stable should not migrate automatically; operators on canary should verify desktop artifact integrity and expect resets.
- **Link:** [Release canary.20261221T065238Z-v1.0.8](https://github.com/NousResearch/hermes-agent/releases)

*Note: Insights are limited because the build/download table was partially truncated in the source data.*

---

## 3. Project Progress

**Merged / closed PRs today (10 total; notable items):**

| PR | Title | Impact |
|---|---|---|
| [#174343](https://github.com/NousResearch/hermes-agent/pull/174343) | Two Hermes programs opening the database at once no longer get a false "permanently broken" error | **Reliability win** — retry-on-race for concurrent DB opens after updates (gateway + CLI coexistence). |
| [#174315](https://github.com/NousResearch/hermes-agent/pull/174315) | Plugins no longer miss an event that arrives while plugins are still loading | Fixes a startup race where early events silently skipped notification; bounded 5s wait. |
| [#169155](https://github.com/NousResearch/hermes-agent/pull/169155) | Advanced Delegation gets its own Settings ▸ Plugins page | **UX/feature advance** — subagent delegation settings now discoverable instead of buried under Model → Subagents. |
| [#172298](https://github.com/NousResearch/hermes-agent/pull/172298) | Full-origin localStorage never refuses a prompt send | Fixes `QuotaExceededError` aborting prompt submission in the webapp. |

**Open PRs advancing the roadmap (not yet merged):**
- [#174306](https://github.com/NousResearch/hermes-agent/pull/174306) — Orchestrators stop re-running tests subagents already passed (delegation efficiency).
- [#172094](https://github.com/NousResearch/hermes-agent/pull/172094) — **Hermes Light**: Desktop connects to remote gateways with *no bundled local runtime* — a major architectural direction.
- [#158218](https://github.com/NousResearch/hermes-agent/pull/158218) — Plugin-served skill catalogs exposed through the Skills HTTP API.
- [#174401](https://github.com/NousResearch/hermes-agent/pull/174401), [#174400](https://github.com/NousResearch/hermes-agent/pull/174400) — Provider base-URL normalization and PM metadata scanning perf (fixes #174390).

**Theme of the day:** concurrency correctness (DB opens, plugin loading, test worker slots) and fail-closed security hardening.

---

## 4. Community Hot Topics

*Ranked by comment count.*

1. **[#77253](https://github.com/NousResearch/hermes-agent/issues/77253)** — *Desktop code blocks with no language tag/text/yaml not rendered — misclassified as prose* — **18 comments, 👍5**, open since Aug 3. The hottest thread. `isLikelyProseFence`/`isLikelyProseCodeBlock` in `markdown-code.ts` misrender fences. **Underlying need:** Markdown rendering fidelity on Desktop; a heuristic that keeps misfiring months later is a maintainability smell.
2. **[#30708](https://github.com/NousResearch/hermes-agent/issues/30708)** — *BlueBubbles adapter lacks inbound dedup → duplicate processing + two parallel sessions per message* — **10 comments**. Flagged `needs-decision`, tagged with `sweeper:risk-session-state` and `sweeper:risk-message-delivery`. **Need:** every other adapter dedups by GUID; this one doesn't, causing duplicated work and split sessions.
3. **[#44140](https://github.com/NousResearch/hermes-agent/issues/44140)** — *Desktop GUI: auto-scroll, sidebar overlap, custom session groups* — **8 comments, 👍5**. Three UX pain points bundled. **Need:** streaming ergonomics and sidebar usability.
4. **[#161007](https://github.com/NousResearch/hermes-agent/issues/161007)** — *Intermittent buzz during Desktop Read Aloud with streamed TTS on Linux* — **8 comments**. Audio artifact, non-deterministic position.
5. **[#136619](https://github.com/NousResearch/hermes-agent/issues/136619)** — *Hosted room driver busy-loops at ~1 CPU core when one serve hosts 2+ rooms* — **7 comments, 👍1**. `_run_room_once` wakeup ping-pong; burns a full core on idle. **Need:** resource efficiency for multi-room hosted deployments.

**Analysis:** The top threads are all *quality-of-life or correctness* issues rather than feature excitement — Desktop rendering, adapter correctness, TUI resource use. Users are running Hermes in always-on/multi-room and multi-device configurations, which exposes concurrency and resource bugs that single-session testing misses.

---

## 5. Bugs & Stability

*Ranked by severity, most critical first.*

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **P1** | [#173654](https://github.com/NousResearch/hermes-agent/issues/173654) | **Data integrity:** switching model mid-session wipes conversation context — next turn treated as session's first message; `/compress` fails with `error_revision_conflict`. Silent context loss. | Not identified in today's PR list. |
| **P2** | [#169128](https://github.com/NousResearch/hermes-agent/issues/169128) | Gateway crash on corrupt `state.db` is masked by misleading *"launch session authority cannot be removed"* error, hiding the real `StateDbCorruptError`. | Partially addressed in spirit by [#174343](https://github.com/NousResearch/hermes-agent/pull/174343) (retry-on-race), but corruption-masking itself not confirmed fixed. |
| **P2** | [#173523](https://github.com/NousResearch/hermes-agent/issues/173523) | Compaction holds `state.db` writer mutex **21–33s** (`_reconcile_display_orders` full rescan), starving turn-lease and ledger writes. | No. |
| **P2** | [#136619](https://github.com/NousResearch/hermes-agent/issues/136619) | Hosted room driver busy-loops at ~1 CPU core with 2+ rooms. | No. |
| **P2** | [#173351](https://github.com/NousResearch/hermes-agent/issues/173351) | `write_file` refused by `HERMES_WRITE_SAFE_ROOT` still summarized as "wrote to" after compaction — a gap in the earlier #131673 fix. | No. |
| **P2** | [#174360](https://github.com/NousResearch/hermes-agent/issues/174360) | Connector downloads reject non-NFC filenames (macOS NFD Korean names → `FILE_NOT_ALLOWED`). Strong i18n angle. | No. |
| **P2** | [#174207](https://github.com/NousResearch/hermes-agent/issues/174207) | Mobile iOS: messages from Hermes web missing on phone, persist across cold relaunch. | No. |
| **P2** | [#163995](https://github.com/NousResearch/hermes-agent/issues/163995) | Compression continuation session doesn't inherit user-set parent title; re-titled by LLM. | No. |
| **P2** | [#159245](https://github.com/NousResearch/hermes-agent/issues/159245) | Dashboard change watcher keeps polling every 0.5s after last client disconnects. | No. |
| **P2** | [#149196](https://github.com/NousResearch/hermes-agent/issues/149196) | Each 5s poll opens one DB connection per retained terminal task (up to 2048 × rooms). | No. |
| **P3 sec** | [#173089](https://github.com/NousResearch/hermes-agent/issues/173089) | Env-scrub blocklist misses `MCP_OBSIDIAN_API_KEY`, `MS_GRAPH_*` — terminal/`execute_code` env leak path. | Security-fix PRs exist for adjacent paths ([#174271](https://github.com/NousResearch/hermes-agent/pull/174271), [#174279](https://github.com/NousResearch/hermes-agent/pull/174279), [#174267](https://github.com/NousResearch/hermes-agent/pull/174267)), but not this specific list. |
| **P3 sec** | [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) | MCP approval forms on messaging gateways answered via `clarify`, bypassing `approvals.approvers`/`approvers_only`. | No. |
| **P2** | [#101269](https://github.com/NousResearch/hermes-agent/issues/101269) | Hermes' `uv` escapes PM store, shadowing user's own `uv` on Windows. | No. |
| **P2** | [#128397](https://github.com/NousResearch/hermes-agent/issues/128397) | Running test suite on native Windows permanently edits developer's user `PATH` (HKCU). | No. |

**Pattern:** Three of the top bugs are *state/compression* problems (context loss, compaction mutex, compaction re-titling), and three are *resource/multi-tenant* problems (busy-loop, watcher poll, DB connection per task). Both clusters suggest session lifecycle management is the highest-priority engineering area.

---

## 6. Feature Requests & Roadmap Signals

**User-requested features active today:**

| Issue / PR | Request | Likelihood in next version |
|---|---|---|
| [#172094](https://github.com/NousResearch/hermes-agent/pull/172094) | **Hermes Light** — Desktop as remote-gateway client with no local runtime (opt-in device access) | **High** — substantial open PR, fits thin-client direction. |
| [#163539](https://github.com/NousResearch/hermes-agent/issues/163539) | Mobile swipe-to-reply/quote into composer | **Medium-High** — small surface, high user familiarity (WhatsApp/Telegram parity). |
| [#91030](https://github.com/NousResearch/hermes-agent/issues/91030) | Desktop sidebar: separate Projects vs. Sessions into independent sections w/ own sorting | **Medium** — recurring sidebar UX theme alongside #44140. |
| [#44140](https://github.com/NousResearch/hermes-agent/issues/44140) | Desktop auto-scroll, sidebar overlap fix, custom session groups | **Medium** — 👍5, bundle of three asks; likely split into pieces. |
| [#24830](https://github.com/NousResearch/hermes-agent/issues/24830) | Wake-on-LAN packet to local custom providers (e.g. Ollama on a gaming PC) | **Low-Medium** — niche but well-scoped; fits local-model cost/power concerns. |
| [#160144](https://github.com/NousResearch/hermes-agent/issues/160144) | Cron output routes via orchestrator/inbox instead of interrupting Bot Chat | **Medium** — fits the orchestrator/inbox direction seen in [#174306](https://github.com/NousResearch/hermes-agent/pull/174306). |
| [#132780](https://github.com/NousResearch/hermes-agent/issues/132780) | `window_overrides` grow-only — operators need a downward context ceiling for managed models | **Medium** — operator/enterprise ask; small config-surface fix. |

**Prediction:** The next minor version is likely to center on (a) **remote/thin-client Desktop** (Hermes Light), (b) **orchestrator/inbox routing** for cron and delegation, and (c) **sidebar/navigation consolidation** on Desktop. Pure feature asks (swipe-to-reply, WoL) may slip unless picked up as drive-by contributions.

---

## 7. User Feedback Summary

**Pain points (real users, verbatim-driven):**

- **Silent data loss is the top trust concern.** [#173654](https://github.com/NousResearch/hermes-agent/issues/173654) describes model-switching mid-session as a **P1** that "silently" wipes context and breaks `/compress`. This is the kind of bug that erodes confidence in long-running sessions.
- **Multi-device inconsistency.** [#174207](https://github.com/NousResearch/hermes-agent/issues/174207): messages visible on web but *missing on iOS even after multiple cold relaunches*. Cross-client sync is a recurring expectation.
- **Always-on resource cost.** [#136619](https://github.com/NousResearch/hermes-agent/issues/136619) (full CPU core idle) and [#149196](https://github.com/NousResearch/hermes-agent/issues/149196) (DB connection per retained task) matter to self-hosters running multi-room setups; [#159245](https://github.com/NousResearch/hermes-agent/issues/159245) (0.5s polling forever) compounds it.
- **Internationalization gaps.** [#174360](https://github.com/NousResearch/hermes-agent/issues/174360) — Korean NFD filenames fail on macOS; a concrete Unicode-normalization failure that affects real non-English users.
- **Desktop rendering polish.** [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) (18 comments) — code blocks misclassified as prose, open since August; users clearly care about rendering fidelity, and the slow-burn duration is itself a frustration signal.
- **Onboarding/install friction on Windows.** [#101269](https://github.com/NousResearch/hermes-agent/issues/101269), [#128397](https://github.com/NousResearch/hermes-agent/issues/128397), [#172497](https://github.com/NousResearch/hermes-agent/issues/172497) — a cluster of Windows PM/install/PATH pollution issues that hurt developer trust.

**Satisfaction signals:** Users are deeply engaged (many 👍, long comment threads), and niche contributor PRs (e.g. [#174327](https://github.com/NousResearch/hermes-agent/pull/174327) chat-fkeys catalog entry) show a healthy plugin ecosystem. The community is investing effort but increasingly surfacing *correctness* rather than *wishlist* feedback.

**Dissatisfaction drivers:** silent context loss, cross-device drift, idle CPU/polling waste, and long-lived unfixed desktop rendering.

---

## 8. Backlog Watch

*Important, long-unanswered items needing maintainer attention.*

| Age | Item | Why it matters |
|---|---|---|
| ~4.5 months (Aug 3) | [#77253](https://github.com/NousResearch/hermes-agent/issues/77253) — Desktop prose/code fence misclassification | Hottest thread (18 comments); a rendering heuristic that keeps failing. Needs a decision: fix heuristic, add a toggle, or replace the classifier. |
| ~7 months (May 13) | [#24830](https://github.com/NousResearch/hermes-agent/issues/24830) — Wake-on-LAN for local providers | Long-open, low-comment but clearly scoped feature; a decision (accept/defer/close) would help backlog hygiene. |
| ~7 months (May 23) | [#30708](https://github.com/NousResearch/hermes-agent/issues/30708) — BlueBubbles inbound dedup | Tagged `needs-decision`; correctness parity gap with every other adapter. |
| ~3 months (Sep 29) | [#128397](https://github.com/NousResearch/hermes-agent/issues/128397) — Windows tests mutate real user PATH | Affects contributors' machines; bad developer-experience signal. |
| ~2.5 months (Oct 11–13) | [#136619](https://github.com/NousResearch/hermes-agent/issues/136619), [#137493](https://github.com/NousResearch/hermes-agent/issues/137493) — hosted-room CPU burn; Docker `--storage-opt` probe creates doomed container per process | Both are pure-efficiency/stability fixes; high leverage, low apparent priority. |
| ~2 months (Oct 9–12) | [#135623](https://github.com/NousResearch/hermes-agent/issues/135623) — Read-aloud re-reads previous reply; [#137036](https://github.com/NousResearch/hermes-agent/issues/137036) — ZFS reflink/`UV_LINK_MODE` passthrough | Read-aloud has multiple open threads (#161007, #135623) — a systemic streaming-TTS issue. |

**Maintainer call-to-action:** Prioritize (1) the **state/compression cluster** (#173654 P1, #173523, #

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-22

## 1. Today's Overview

IronClaw activity on 2026-12-22 was minimal but not idle: one open issue was updated, with zero pull request activity and no new releases. The single active item is a feature request for an optional native Context.dev web-search tool (`#8182`), opened on 2026-12-21 and untouched by comments or reactions as of this digest. With no merges, no closures, and no release artifacts in the last 24 hours, the project is in a quiet maintenance window rather than a period of active iteration. Overall health indicators are stable — no regressions or crashes were reported — but the near-zero throughput means there is little signal on maintainer responsiveness today.

## 2. Releases

No new releases in the last 24 hours. No release-related notes to report.

## 3. Project Progress

No pull requests were opened, merged, or closed in the last 24 hours, so no features advanced and no fixes landed. Development throughput for the day is effectively zero.

## 4. Community Hot Topics

There is only one active discussion item in the reporting window:

- **[Issue #8182 — feat(extensions): add optional native Context.dev search with a user-provided API key](https://github.com/nearai/ironclaw/issues/8182)** (OPEN, 0 comments, 0 👍, updated 2026-12-21)

Even though engagement is low, the underlying need is worth noting: the author points out that Context.dev users can already wire up a separate MCP server, but teams that only need public web search would benefit from a first-party native tool where the host manages **approval and API-key injection** while leaving Exa's existing behavior untouched. This is a request for tighter integration ergonomics and safer credential handling rather than new search capability per se. No other issues or PRs crossed the activity threshold.

## 5. Bugs & Stability

No bugs, crashes, or regressions were reported or updated in the last 24 hours. Stability risk for today is low, with no open fix PRs pending in this window.

## 6. Feature Requests & Roadmap Signals

One feature request is on the table:

- **Native Context.dev search via a user-supplied API key** ([#8182](https://github.com/nearai/ironclaw/issues/8182)) — proposed as an optional Rust package with a single capability, keeping the current MCP-server and Exa paths intact.

**Prediction:** This is a well-scoped, additive proposal that fits the "host-managed approval + key injection" pattern IronClaw already appears to follow. Given it was filed just yesterday with no maintainer response yet, it is too early to place in the next version, but it is a plausible candidate for an upcoming extensions-focused release if maintainers signal interest (e.g., a "help wanted" or design comment). No other roadmap signals exist in this window.

## 7. User Feedback Summary

The only user signal today comes from the issue author (MENGUEDAVIS), whose feedback is pragmatic rather than dissatisfied: the existing MCP-based setup works for Context.dev account holders, but requires more setup than a first-class tool would. The stated use case is **teams that only need public web search**, suggesting a segment of users who want simpler onboarding, less configuration, and centralized secret management. There is no negative sentiment or complaint about breakage; satisfaction cannot be assessed from a single feature request.

## 8. Backlog Watch

- **[Issue #8182](https://github.com/nearai/ironclaw/issues/8182)** — 1 day old, 0 comments. Not yet "long-unanswered," but it is the only open item in the window and currently lacks any maintainer triage, label, or acknowledgment. It should be watched over the next few days; if it remains without response, it risks becoming stale.

**Digest assessment:** IronClaw is quiet today — zero PR movement, zero releases, and one open feature request. The absence of bugs and regressions is a positive stability signal, but the low engagement on the sole active issue means maintainer responsiveness cannot be evaluated from this snapshot.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-22

## 1. Today's Overview

QwenPaw shows **high community activity but a concerning bug-to-fix ratio**: 29 issues and 50 PRs were touched in the last 24h, yet only 4 issues closed and zero new releases shipped. The dominant theme is **long-session context management collapse** — Issue #9295 (3.49M-token session, 13× the model window) is the epicenter of a cluster of related reports on token accounting, compact triggering, and media reclamation (#9295, #9323, #9401). A second cluster involves **remote-access/mobile relay failures** (#9362, #9366, #9390) affecting Windows Desktop 2.3.1 users. Maintainer throughput is healthy (22 PRs merged/closed recently, including a batch of video_memory fixes from one contributor), but the backlog of open, unassigned user-reported bugs is growing faster than it is being triaged.

## 2. Releases

**None.** No new releases in the last 24h. The latest installable build remains **v2.3.0.post1 / v2.3.1**, and several reports explicitly state the issues persist on `main` (e.g., #9412 on `main@07d2d45`, #9302 on `main@5c3a0545`).

## 3. Project Progress

No PRs merged in the reporting window, but the following were **closed** (merged or resolved) according to the data:

- **PR #8787** — `feat(plugins): expose the semantic colour roles to plugin themes` — 31 semantic colour roles for plugin theming landed; this unblocks the frontend plugin lifecycle work in #9397. ([link](https://github.com/agentscope-ai/QwenPaw/pull/8787))
- **PR #8933, #8932, #8917, #8915, #8911, #8909** — a six-PR batch from `passionworkeer` hardening `qwenpaw-creator`'s `video_memory` and structured-output utilities (JSON extraction, segment capping, schema `allOf` handling, null coercion). ([#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933), [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932), [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917), [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915), [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911), [#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909))
- **Issue #9219** — SDK channel WebSocket HTTP 500 (duplicate `Date` header) closed. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9219))
- **Issue #9319** — runtime image upgrade recreating `workspace/plugin_runtime` (PawApps stuck at `status=failed`) closed. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9319))
- **Issue #9102** — `runner_process` plugin logging broken / UTF-8 stderr mangled closed. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9102))
- **Issue #9336** — exFAT workspace "readonly database" failure on macOS closed. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9336))

**In-flight high-value PRs:** #9286 (unified session messaging/steering, XXXL), #9397 (frontend plugin lifecycle, XXXL), #9398 (model catalog refresh — 31 provider shards, 252 models), #9197 (Windows verbatim path media delivery).

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) — Compact trigger undercounts CJK context; 3.49M-token session, 68 consecutive request failures | 9 | **Highest-engagement issue.** Users are running multi-agent production deployments and hitting hard context walls. The 5–7× CJK claim was retracted in a 12-19 comment, but the underlying unbounded-growth defect is confirmed and **not fixed by #7965**. |
| [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) — 21 platform issues + 5 documentation questions from multi-agent operator | 1 | A consolidated feedback dump from the same reporter as #9295; may be split into sub-issues. Signals **power users hitting systemic gaps**, not one-off bugs. |
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) / [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) — "Add to phone" QR 403 + relay WSS 503 | 2 + 2 (3 👍 on #9362) | **Mobile remote access is broken end-to-end** on 2.3.1 Windows — both the origin check and the relay handshake fail independently. |
| [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) + [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) — Background task notifications target wrong session | 3 (issue) | Fast turnaround: issue filed 12-22, fix PR opened same day by the reporter. |

**Underlying needs:** (a) production-grade context/token accounting for non-English and long-running sessions; (b) reliable remote/mobile access; (c) clearer ownership boundaries for background work and notifications.

## 5. Bugs & Stability

Ranked by severity:

1. **🔴 #9295 — Unbounded context growth (data-loss-adjacent availability outage).** 42-message session reached 3.49M prompt tokens (13× window), causing 68 consecutive failed requests / 120s first-token timeouts. Root cause: compact trigger underestimates CJK-heavy context; #7965 media reclamation is chained behind a trigger that never fires. **No fix PR yet.** ([link](https://github.com/agentscope-ai/QwenPaw/issues/9295))
2. **🟠 #9362 / #9366 — Remote access entirely broken on 2.3.1 Windows.** `_same_origin` rejects the platform-embedded Console (403 "Invalid request origin") and relay WS returns persistent 503 after successful auth. Regressions. **No fix PR visible.** ([#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362), [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366))
3. **🟠 #9390 — Hub Docker runtimes missing `QWENPAW_RUNTIME_API_URL` → HTTP 401 invoking sub-agents.** Breaks multi-agent deployments in Docker backend. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9390))
4. **🟠 #9412 — Background task notifications can target wrong session, create new chat, and force `approval_level=off`.** Security-relevant (approval downgrade). **Fix PR #9414 open.** ([issue](https://github.com/agentscope-ai/QwenPaw/issues/9412), [PR](https://github.com/agentscope-ai/QwenPaw/pull/9414))
5. **🟠 #9345 — Hidden headline line in ACP clients leaks full password that the reply had masked.** Secret-exposure bug in agent output rendering. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9345))
6. **🟡 #9310 — MCP stdio first-connection timeout permanently disables client.** No self-heal; recurring tool-loss at session start. **Fix PR #9360 open** (background retry). ([issue](https://github.com/agentscope-ai/QwenPaw/issues/9310), [PR](https://github.com/agentscope-ai/QwenPaw/pull/9360))
7. **🟡 #9328 — ChatGPT subscription provider gets 0% prompt cache hits** (stable session-id header not sent) — cost-impacting. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9328))
8. **🟡 #9329 — Model fallback not triggered when ChatGPT Subscription Sharing limit is reached**, despite working alternative provider. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9329))
9. **🟡 #9368 — WeChat channel plugin 0.1.2 poll tight-loop** (~25 req/s), log flooding, never triggers QR re-auth. ([link](https://github.com/agentscope-ai/QwenPaw/issues/9368))
10. **🟡 #9335 — Windows intermittent `PermissionError` on `chats.json` `os.replace()`** (single-file metadata rewrite + AV/indexer contention). ([link](https://github.com/agentscope-ai/QwenPaw/issues/9335))
11. **🟡 #9302 — Legacy migration appends pre-retention history after recent turns**; console appears to end weeks in the past (no data loss). ([link](https://github.com/agentscope-ai/QwenPaw/issues/9302))

**Fix-PR coverage this window: 3 of 11 listed (≈27%).**

## 6. Feature Requests & Roadmap Signals

- **[#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323)** — Skill catalog (level-1 metadata) budget, diagnostics, and on-demand loading. Author measured 89 skills → ~22.6k chars injected **every turn**, exceeding all workspace prompt files combined (~15.2k). Strong candidate for a near-term fix given the context-pressure theme.
- **[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)** — Scheduled-task "target session ID" dropdown should show conversation names; expose/copy real `session_id`. Small UX win.
- **[#9267](https://github.com/agentscope-ai/QwenPaw/issues/9267)** — Per-session model selection for harness (Codex) agents; currently agent-scoped.
- **[#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341)** — Inject per-turn context (agent/session/user/channel) into shell subprocess env.
- **[#9411](https://github.com/agentscope-ai/QwenPaw/issues/9411)** — Throttle checkpoint auto `git gc` so a large shadow repo cannot saturate the host.
- **[#9408](https://github.com/agentscope-ai/QwenPaw/issues/9408) / [PR #9409](https://github.com/agentscope-ai/QwenPaw/pull/9409)** — Add Context.dev as an opt-in `web_search` provider (AnySearch remains default).
- **[#9407](https://github.com/agentscope-ai/QwenPaw/issues/9407)** — Phased Arabic (ar-EG) i18n with RTL support.
- **[#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)** — `/model` cannot switch session-pinned models in channels, even when the pinned model is down (no self-rescue).

**Prediction:** Given #9295's gravity and #9323's concrete measurements, **context-budgeting features (skill catalog budgets, compact-trigger accuracy, media reclamation) are the most likely focus of the next release**, alongside the already-open fix PRs #9414, #9360, and the model-catalog refresh #9398.

## 7. User Feedback Summary

**Pain points:**
- **Long-session reliability is the #1 complaint.** Two separate production deployments report unbounded token growth and outright session failure (#9295, #9401). One user framed it as "compact 形同虚设" (compact is effectively useless).
- **Mobile/remote access is unreliable** on Windows 2.3.1 — users cannot connect their phones at all (#9362, #9366).
- **MCP is fragile**: connections are lost between sessions with no self-heal (#9310), and GitHub MCP setup fails with confusing "inactive" 503 errors (#9410).
- **UI polish gaps** erode trust: flickering model-selection dropdowns make choices impossible (#9331), MCP tab UI is called "unfinished" (#9332), and bare-UUID session selectors confuse users (#9085).

**Satisfaction signals:** One contributor posted a comprehensive, well-structured 21-item feedback list (#9401) — a sign of **engaged power users who want the project to succeed**, not churn. The rapid same-day issue→fix-PR turnaround on #9412 shows contributors are willing to patch what they report.

## 8. Backlog Watch

Items needing maintainer attention (aging, high-impact, low response):

- **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** (open since 12-15, 9 comments, still no fix PR) — the flagship context bug; deserves a tracked milestone or owner.
- **[#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)** (open since **2026-11-13**, ~5 weeks) — `/model` cannot switch pinned session model in channels; users cannot self-rescue from a dead pinned model.
- **[#8434](https://github.com/agentscope-ai/QwenPaw/pull/8434)** (open since **2026-10-26**, ~8 weeks) — "Quick Add Model" button; small UX PR awaiting review.
- **[#8804](https://github.com/agentscope-ai/QwenPaw/pull/8804)** (open since **2026-11-18**) — startup latency improvement; large perf win that remains unmerged.
- **[#9197](https://github.com/agentscope-ai/QwenPaw/pull/9197)** (open since 12-11, size/XL) — Windows verbatim-path media delivery fixes; relevant to the Windows-heavy bug cluster.

**Assessment:** The project is **active and contributor-friendly**, but its **release cadence and bug-fix latency lag behind its issue intake**. The context-accounting cluster (#9295/#9323/#9401) and the remote-access regressions (#9362/#9366/#9390) are the two fires most worth extinguishing before the next version ships; both have clear user demand and partial community-provided groundwork.

---
*Data source: github.com/agentscope-ai/QwenPaw, snapshot 2026-12-22. Links are to canonical issue/PR URLs; summaries are paraphrased from reporter-provided text.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-22

## 1. Today's Overview

ZeroClaw shows exceptionally high throughput today: 39 issues updated (29 closed, 10 still active) and 50 PRs updated (33 merged/closed, 17 open), with zero new releases. The activity profile is heavily fix-oriented rather than feature-oriented — a large cluster of long-lived bugs (some open since September/October) closed today, alongside multiple security PRs landing. Notably, several S0/S1-severity issues (memory data loss, allowlist bypass, shell hijack, Telegram voice-blocking) reached resolution the same day, suggesting an active hardening sprint. Overall project health is strong on responsiveness but reveals a substantial backlog of deep security/architecture debt accumulated over Q3–Q4.

## 2. Releases

No new releases today. (Latest referenced version in issues: v0.9.0.)

## 3. Project Progress

33 PRs were merged/closed today. Key advances:

**Security hardening (major theme)**
- [#12314](https://github.com/zeroclaw-labs/zeroclaw/pull/12314) (CLOSED) — **BREAKING**: stops `cmd.exe` working-directory command hijack on Windows via `NoDefaultCurrentDirectoryInExePath=1` on all Windows shell spawns. Resolves #12118's S0 allowlist bypass.
- [#13547](https://github.com/zeroclaw-labs/zeroclaw/pull/13547) (CLOSED) — `memory clear` now clears only rows owned by the calling agent (`forget_for_agent`), fixing cross-agent data loss (#13308).
- [#13546](https://github.com/zeroclaw-labs/zeroclaw/pull/13546) (CLOSED) — OpenAI TTS no longer silently defaults to `tts-1` (deprecated 2027-01-06); requires explicit model with a migration notice.

**Channels & integrations**
- [#13556](https://github.com/zeroclaw-labs/zeroclaw/pull/13556) (CLOSED) — Mattermost inbound file relay to agent workspace (opt-in, images to vision).
- [#13520](https://github.com/zeroclaw-labs/zeroclaw/pull/13520) (CLOSED) — Cron exposes real delivery truth to agents; fixes misleading reminder confirmations (#13493).
- [#13496](https://github.com/zeroclaw-labs/zeroclaw/pull/13496) (OPEN) — DingTalk Thinking/Done emotion reactions.

**Runtime, providers, tooling**
- [#12742](https://github.com/zeroclaw-labs/zeroclaw/pull/12742) (CLOSED) — New `trustedrouter` OpenAI-compatible provider (TEE-attested routing, 600+ models).
- [#12844](https://github.com/zeroclaw-labs/zeroclaw/pull/12844) (CLOSED) — Opt-in Codex backend for web search.
- [#12579](https://github.com/zeroclaw-labs/zeroclaw/pull/12579) (CLOSED) — MCP-declared MP4 resources routed into Qwen video input.
- [#12796](https://github.com/zeroclaw-labs/zeroclaw/pull/12796) (CLOSED) — Log writer sweeps orphaned trim/migration temp files.
- [#13362](https://github.com/zeroclaw-labs/zeroclaw/pull/13362) (CLOSED) — Gateway banner announces actual TLS scheme.
- [#13569](https://github.com/zeroclaw-labs/zeroclaw/pull/13569) (CLOSED) — Runtime coordination-test config ownership fix.

## 4. Community Hot Topics

Most-commented items in the last 24h:

- [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) [OPEN, 6 comments, since 2026-03-16] — **Workspace file and memory change history.** ZeroClaw's design explicitly invites agent self-modification ("This file is yours to evolve"), yet there is no audit trail when `SOUL.md`, `AGENTS.md`, or memory are rewritten. Underlying need: **agent self-modification without accountability is a governance gap** — users want an undo/diff trail before granting autonomy. Tagged `risk:high` + `security`.
- [#10969](https://github.com/zeroclaw-labs/zeroclaw/issues/10969) [OPEN, 6 comments] — **Jitter window for cron/heartbeat dispatch.** Cron expressions cluster on round times; co-scheduled agents all fire at `:00:00`. Underlying need: **fleet-scale deployments** hitting thundering-herd/rate-limit problems as users run many agents per host.
- [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) [OPEN, 3 comments] — **Goal Mode roadmap tracker (#8303, #9702, #9703).** The largest open architectural initiative; issue remains the umbrella for V1/V2 accepted policy with V3 RFC visible-but-unapproved. Signals sustained maintainer investment in agentic goal pursuit.
- [#11613](https://github.com/zeroclaw-labs/zeroclaw/issues/11613) [CLOSED, 4 comments] — Cost ledger drops provider `total_tokens`; hidden reasoning tokens (Gemini via OpenAI-compatible provider) undercounted. Closed today — directly tied to #13547-family fixes.
- [#11138](https://github.com/zeroclaw-labs/zeroclaw/issues/11138) [CLOSED, 4 comments] — Bounded delegation should honor caller's tool-level approval for inherited tools. Closed today; part of the delegation-permission thread (#10937). Underlying need: **trust boundaries in multi-agent delegation**.

## 5. Bugs & Stability

Bugs updated today, ranked by severity:

| Severity | Issue | Description | Fix PR |
|---|---|---|---|
| **S0** | [#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) CLOSED | `memory clear` deletes another agent's memory with same key | [#13547](https://github.com/zeroclaw-labs/zeroclaw/pull/13547) ✅ |
| **S0** | [#11058](https://github.com/zeroclaw-labs/zeroclaw/issues/11058) CLOSED | `allowed_commands` exempts high-risk command from `block_high_risk_commands`, runs unprompted with no approval/log | Resolved in batch ✅ |
| **S0** | [#12118](https://github.com/zeroclaw-labs/zeroclaw/issues/12118) CLOSED | Workspace-written `git.bat` runs as allowlisted `git` under cmd.exe | [#12314](https://github.com/zeroclaw-labs/zeroclaw/pull/12314) ✅ |
| **S1** | [#10863](https://github.com/zeroclaw-labs/zeroclaw/issues/10863) CLOSED | Telegram retries rejected voice updates indefinitely, blocks later messages (production incident) | Resolved ✅ |
| **S1** | [#13539](https://github.com/zeroclaw-labs/zeroclaw/issues/13539) CLOSED | Agentic delegate exposes `model_switch` it cannot apply | Closed same-day ✅ |
| **S2** | [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) OPEN | Dashboard chat ignores runtime profile thinking settings | No PR yet ❌ |
| **S2** | [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) OPEN | Piper TTS sends OpenAI-style requests to Piper's own HTTP server | No PR yet ❌ |
| **S2** | [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) CLOSED | Channel hot reload drops resolved `data_dir` (serde skip) | Closed ✅ |
| **S2** | [#12924](https://github.com/zeroclaw-labs/zeroclaw/issues/12924) CLOSED | Telegram approval card truncates tool args to 80 chars, no config knob | Resolved via [#13561](https://github.com/zeroclaw-labs/zeroclaw/pull/13561) ✅ |
| **S2** | [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) CLOSED | Reminders claimed delivered when no delivery destination set | [#13520](https://github.com/zeroclaw-labs/zeroclaw/pull/13520) ✅ |
| **S2** | [#13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207) CLOSED | Ollama unset `timeout_secs` cuts local models at 120s; 600s family default never applies | Resolved ✅ |
| **S2** | [#12998](https://github.com/zeroclaw-labs/zeroclaw/issues/12998) CLOSED | Discord/Matrix multi-message mode drops pre-tool narration | Resolved ✅ |
| **S2** | [#12632](https://github.com/zeroclaw-labs/zeroclaw/issues/12632) CLOSED | Voice auto-send can send text typed after dictation ends | Resolved ✅ |
| **S2** | [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) CLOSED | `memory reindex` restores cleared entries from old snapshot | Resolved ✅ |
| **S2** | [#11208](https://github.com/zeroclaw-labs/zeroclaw/issues/11208) CLOSED | Unrecognized `memory.backend` silently falls back to Markdown | Resolved ✅ |
| **S3** | [#11834](https://github.com/zeroclaw-labs/zeroclaw/issues/11834) CLOSED | Workspace not clippy-clean on Rust 1.99 (CI pinned 1.98.0) | Resolved ✅ |

**Assessment:** An unusually clean stability day — the vast majority of reported bugs (including all three S0s) were closed with fixes. Two S2s remain open without PRs: **#12492** (dashboard thinking config) and **#13472** (Piper TTS protocol mismatch), both worth watching.

## 6. Feature Requests & Roadmap Signals

Active feature requests updated today:

- [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) — Workspace/memory change history (oldest open item, 9 months). **Likely candidate for a "governance/audit" milestone.**
- [#10969](https://github.com/zeroclaw-labs/zeroclaw/issues/10969) — Cron jitter window. Small scoped change (`status:accepted`), plausible near-term.
- [#13418](https://github.com/zeroclaw-labs/zeroclaw/issues/13418) — Simplified agent-first WebUI workspace (part of #13413). Newest UX direction.
- [#11753](https://github.com/zeroclaw-labs/zeroclaw/issues/11753) CLOSED — Configurable acknowledgement reaction emojis (global + per-channel + "none"). Accepted and closed today → likely in next release.
- [#10932](https://github.com/zeroclaw-labs/zeroclaw/issues/10932) CLOSED — Voice-note STT echo (opt-in transcript surface).
- [#11255](https://github.com/zeroclaw-labs/zeroclaw/issues/11255) CLOSED — WhatsApp Web inbound images saved to workspace as `[IMAGE:<path>]`.
- [#11751](https://github.com/zeroclaw-labs/zeroclaw/issues/11751) / [#11747](https://github.com/zeroclaw-labs/zeroclaw/issues/11747) CLOSED — Email channel: `tls_ca_cert_path` and STARTTLS (Office 365 port 587). Both closed → enterprise email support converging.
- [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) CLOSED — Azure OpenAI identity-based auth (Entra ID) — enterprise security policy driver.
- [#12960](https://github.com/zeroclaw-labs/zeroclaw/issues/12960) CLOSED — Test that reserved plugin names match factory refusals.

**Roadmap prediction:** The next release (0.9.x → 0.10?) likely bundles: configurable ack reactions, email TLS/STARTTLS, Azure identity auth, WhatsApp image support, memory clear/reindex correctness, and the Windows cmd.exe security hardening (breaking). Goal Mode remains a longer-horizon V1/V2 item under #10341.

## 7. User Feedback Summary

Real user pain points evident in today's data:

- **Autonomy vs. accountability** (#3672): Users embrace agent self-modification but are frustrated there's no history/undo when the agent rewrites its own soul/config or memory.
- **Cross-agent data safety** (#13308, #13379): Memory operations (`clear`, `reindex`) silently affecting other agents or restoring from stale snapshots eroded trust in the SQLite backend — fixed today but a recurring pattern.
- **Security expectations** (#11058, #12118): Users discovered allowlist bypasses where "blocked" high-risk commands ran unprompted — a serious trust violation now patched.
- **Dishonest confirmations** (#13493): Users were told reminders "reached the chat" with no delivery destination. This class of "confident but wrong" assistant behavior is a top satisfaction killer.
- **Enterprise/self-host friction** (#7342, #11751, #11747): Azure subscription policies block API keys; private-CA and Office-365 SMTP setups are common in corporate environments — ZeroClaw is being adopted in regulated/enterprise contexts.
- **Reliability at scale** (#10969): Multi-agent operators hitting synchronized cron storms — indicates growing fleet deployments.
- **Provider hygiene** (#11613, #13207, #13132, #13472): Cost accuracy, timeout defaults, and TTS deprecations show integration surface is broad and brittle — users are running Gemini, Ollama, Piper, OpenAI across many configs.

Overall sentiment: **constructive and security-aware** — users file precise, reproducible reports (many with PR references and version numbers), and maintainers close them promptly. Dissatisfaction clusters around correctness honesty (false confirmations) and security bypasses.

## 8. Backlog Watch

Long-unanswered or high-risk items needing maintainer attention:

- [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) — **Open since 2026-03-16 (9+ months), 6 comments, `risk:high`.** The agent self-modification audit trail. Despite being accepted and repeatedly discussed, no milestone. Oldest and most strategically important open item.
- [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) — Goal Mode tracker (3+ months, `type:tracker`). Depends on #8303/#9702/#9703; needs roadmap clarity on V2 timeline.
- [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) — **Open since 2026-06-17, `needs-author-action`, `size:XL`, `risk:high`.** Canonical `sandbox_policy` schema with application-layer enforcement (refs #6996). Central to the security architecture but stalled on author response for ~6 months — a gate for multiple dependent security fixes.
- [#10446](https://github.com/zeroclaw-labs/zeroclaw/pull/10446) — Open since 2026-08-29, `needs...`/`experienced contributor`, `risk:high`, `size:XL`. Rejects tool-call envelopes leaked into prose instead of rendering them. Production symptom (gpt-5.6 via codex provider) — important agent-loop robustness fix still unmerged.
- [#11644](https://github.com/zeroclaw-labs/zeroclaw/pull/11644) — Open since 2026-10-10, `needs-maintainer-review`, `risk:high`. Prevents shell diagnostics leaking to channels from cron jobs. Security-relevant, awaiting review.
- [#12083](https://github.com/zeroclaw-labs/zeroclaw/pull/12083) — Open since 2026-10-28, `size:XL`. Validates memory consolidation output before storage. Important for memory integrity; large and slow-moving.
- [#13488](https://github.com/zeroclaw-labs/zeroclaw/pull/13488) — Open, `needs-author-action`, `size:XL`. `refactor(cron)`: extract scheduler crate + precondition gates. Architectural refactor tied to #13418 WebUI work.
- [#13496](https://github.com/zeroclaw-labs/zeroclaw/pull/13496) — Open, `risk:high`, `size:L`. DingTalk emotion reactions — needs review.

**Recommendation for maintainers:** The single most impactful unblock is advancing **PR #7821** (sandbox policy canonicalization) and resolving the long-stalled **#3672** (change history) — both underpin the security/trust themes dominating this week's closures. Several `needs-author-action` PRs (#7821, #13488) also suggest contributor-side stalls worth a maintainer nudge.

---
*Data source: zeroclaw-labs/zeroclaw GitHub activity for 2026-12-22. Links resolve to `https://github.com/zeroclaw-labs/zeroclaw/(issues|pull)/<number>`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*