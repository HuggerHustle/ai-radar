# OpenClaw Ecosystem Digest 2026-12-14

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-14 09:27 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-14

## 1. Today's Overview

OpenClaw remains a highly active project with **500 issues and 500 PRs updated in the last 24 hours**, split roughly evenly between open and closed states, indicating healthy triage throughput. Two releases shipped: a **beta** (`v2026.12.12-beta.3`) focused on GPT-6.3 Astra persistent-reasoning fixes, and an **extended-stable/LTS gateway release** (`v2026.11.33`) bundling security and reliability backports. Activity is dominated by **stability and maintenance concerns** — long-session context scanning, SQLite session state stalls, Windows updater issues, and cold-transcript search gaps — several flagged P0/P1 and rated "diamond lobster" (high-impact). Maintainer engagement is strong on fix PRs, but a notable cluster of issues carries `needs-maintainer-review` / `needs-product-decision` labels, suggesting a review bottleneck relative to report volume.

## 2. Releases

**v2026.12.12-beta.3** — Beta channel
- **Persistent reasoning:** Chats now keep responding when toggling GPT-6.3 Astra persistent reasoning on/off; deadlines are restored when reopening a compacted conversation, and completed tool results are delivered to the original response after compaction. (#218793 and related)
- No breaking changes or migration notes stated.

**v2026.11.33** — Gateway-only `extended-stable` (LTS equivalent)
- Based on end-of-November 2026 OpenClaw code plus **critical security updates, reliability/performance fixes, and new model support**.
- Intended for operators who want stability without tracking beta churn.
- No explicit breaking changes or migration steps noted.

**Takeaway:** The beta targets a single high-value model-integration regression (Astra compaction/reasoning), while the LTS release consolidates security and perf fixes — a healthy dual-track cadence.

## 3. Project Progress

**255 PRs merged/closed** in the last 24h. Notable closures and movement:

- **[#209340](https://github.com/openclaw/openclaw/pull/209340)** (CLOSED) — Fix: MCP server form questions now reach Telegram/chat channels instead of hanging silently.
- **[#221993](https://github.com/openclaw/openclaw/pull/221993)** (CLOSED) — iMessage fix: corrected group messages are used when answering queued questions.
- **[#222038](https://github.com/openclaw/openclaw/pull/222038)** (CLOSED) — Preserves agent workspaces when retrying a state-only uninstall (data-loss prevention).
- **[#217338](https://github.com/openclaw/openclaw/issues/217338)** (CLOSED) — PostgreSQL port verification rollback on stable updates resolved via linked PR.
- **[#210716](https://github.com/openclaw/openclaw/issues/210716)** (CLOSED) — Linux AppImage install failure on Fedora Atomic (symlinked `/home`) fixed.

**In-flight (open) work advancing:**
- **[#222284](https://github.com/openclaw/openclaw/pull/222284)** — Keep prompt cache warm on resumed turns after tool failure/repetition.
- **[#222303](https://github.com/openclaw/openclaw/pull/222303)** — Deduplicate/batch cold archive search authorization (perf).
- **[#218545](https://github.com/openclaw/openclaw/pull/218545)** — Bedrock: retry transient IMDS credential failures.
- **[#218281](https://github.com/openclaw/openclaw/pull/218281)** (P1) — Prevent MCP tool-call name collisions from silently redirecting saved operations.

Net: strong fix throughput on cross-platform install/update reliability and session-state integrity.

## 4. Community Hot Topics

Ranked by comment volume:

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** (23 comments, OPEN, P1) — Large-session context reads scan the full transcript before applying model-context limits, causing 19–25s snapshot reads on a 231,865-event Telegram session.
   - *Underlying need:* Scalable context-window management for very long-lived sessions; users expect sub-second reads regardless of history depth.

2. **[#114414](https://github.com/openclaw/openclaw/issues/114414)** (22 comments, OPEN) — Automated "dated TODO sweep" surfacing overdue code cleanup items.
   - *Underlying need:* Tech-debt visibility and maintainer accountability tooling.

3. **[#166641](https://github.com/openclaw/openclaw/issues/166641)** (15 comments, OPEN, P1) — `web_fetch` fallback discovery synchronously captures unrelated plugins on the Gateway main thread, causing liveness stalls.
   - *Underlying need:* Architectural separation so plugin loading can't block the event loop.

4. **[#199617](https://github.com/openclaw/openclaw/issues/199617)** (15 comments, OPEN, P2) — Windows update to beta.3 twice fails Scheduled Task validation (`gateway-stop-unverified`).
   - *Underlying need:* Reliable Windows update/validation pipeline.

5. **[#137110](https://github.com/openclaw/openclaw/issues/137110)** (14 comments, OPEN) — Telegram `sendDice` support request.
   - *Underlying need:* Fuller parity with Telegram's native Bot API surface.

**Pattern:** The hottest discussions cluster around **session/context scalability** and **cross-platform update reliability**, with a secondary theme of channel-feature completeness (Telegram, notifications).

## 5. Bugs & Stability

Ranked by severity (P0 > P1 > P2), most impactful first:

**P0 — Release blockers / critical**
- **[#203134](https://github.com/openclaw/openclaw/issues/203134)** (OPEN, P0) — 2026.11.6: session wedges on "SQLite session entry changed before lifecycle upsert"; only Gateway restart clears it. *Fix shape clear, needs maintainer review.*
- **[#213334](https://github.com/openclaw/openclaw/issues/213334)** (OPEN, P0) — Update ownership detection fails for npm-global installs migrated to managed releases on Windows. *Fix shape clear.*
- **[#183680](https://github.com/openclaw/openclaw/issues/183680)** (OPEN, P0) — Windows PowerShell installer completes npm install but no automatic setup handoff.
- **[#206824](https://github.com/openclaw/openclaw/issues/206824)** (OPEN, P0) — iOS app cannot recover local credentials after iPhone-to-iPhone migration.

**P1 — High impact**
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — Full-transcript context scan latency (see §4).
- **[#166641](https://github.com/openclaw/openclaw/issues/166641)** — Gateway main-thread liveness stalls from plugin capture.
- **[#211784](https://github.com/openclaw/openclaw/issues/211784)** (OPEN) — Cold transcript selection takes 5–130s per pass (SQL-only, no lock waits).
- **[#217697](https://github.com/openclaw/openclaw/issues/217697)** (OPEN) — Repeated `models.list` RPC + session-row projection stalls main thread (1,048s across 1,094 stalls in 50 min on a 30-agent Gateway).
- **[#216397](https://github.com/openclaw/openclaw/issues/216397)** (OPEN) — `claude-cli` turns rejected with "Terminal accounting session changed." *Linked PR open.*
- **[#161253](https://github.com/openclaw/openclaw/issues/161253)** (OPEN, security) — Pre-compaction memory flush writes into the selected project directory.

**P2 — Notable**
- **[#211784](https://github.com/openclaw/openclaw/issues/211784)**, **[#204970](https://github.com/openclaw/openclaw/issues/204970)** (cold transcripts unreachable by search, enforced 3 ways), **[#203594](https://github.com/openclaw/openclaw/issues/203594)** (inflated prompt-token estimates), **[#154104](https://github.com/openclaw/openclaw/issues/154104)** (Matrix E2EE idle CPU ~50%, 52 MB/min writes).

**Assessment:** A recurring **session-state / main-thread stall** theme dominates P0–P1 reports — several with linked fix PRs open, indicating active remediation. Windows update/uninstall reliability remains a persistent weak spot (numerous DonnieFi reports).

## 6. Feature Requests & Roadmap Signals

- **[#217241](https://github.com/openclaw/openclaw/issues/217241)** (CLOSED) — Native iOS push notifications when an agent finishes. *Likely fast-tracked given closure.*
- **[#222219](https://github.com/openclaw/openclaw/issues/222219)** (OPEN) — Remember/protect custom workspaces across config resets and state-only uninstalls.
- **[#173184](https://github.com/openclaw/openclaw/issues/173184)** (OPEN, security) — Config-driven retention policy for `trajectory_runtime_events` (currently hardcoded, stores sensitive tool I/O).
- **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — Telegram `sendDice` action.
- **[#202178](https://github.com/openclaw/openclaw/issues/202178)** — Auto-dismiss browser/PWA notifications after messages are viewed.
- **[#200692](https://github.com/openclaw/openclaw/issues/200692)** — Home Assistant OS supported install path/docs.

**Prediction:** Retention/privacy controls (`trajectory_runtime_events`) and notification UX (iOS push, browser dismiss) are strong candidates for near-term releases. Workspace durability is likely to gain priority given data-loss severity.

## 7. User Feedback Summary

**Pain points:**
- **Performance at scale:** Multi-agent and long-session Gateways experience main-thread stalls and multi-second-to-minute context operations (#185111, #211784, #217697) — the loudest dissatisfaction signal.
- **Windows update/uninstall fragility:** A large cluster of DonnieFi reports (Scheduled Task validation, MAX_PATH uninstall leftovers, EIDLETIMEOUT, interrupted-update repair) indicates Windows is the least-polished platform.
- **Cross-device migration:** iOS credential loss post iPhone-to-iPhone transfer (#206824) undermines trust for mobile users.
- **Search gaps:** Cold-archived transcripts silently invisible to `sessions_search` (#204970) frustrates users relying on historical recall.
- **Security/privacy:** Memory flush writing into project dirs (#161253) and unmanaged retention of sensitive tool I/O (#173184) are operator concerns.

**Satisfaction signals:** Fast merge cadence, clear fix-shape labeling, and rapid closure of community reports (#210716, #217338) suggest responsiveness; the LTS track reassures stability-focused operators.

## 8. Backlog Watch

Issues/PRs needing maintainer attention (long-lived or blocked on decisions):

- **[#114414](https://github.com/openclaw/openclaw/issues/114414)** — Dated TODO sweep; 22 comments, open since July, needs maintainer review for resolved/removed aliases.
- **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — Telegram `sendDice`; open since September, awaiting product decision despite clear scope.
- **[#142783](https://github.com/openclaw/openclaw/issues/142783)** — Plugin typed hooks stop dispatching after multi-agent migration (memory plugins dead); regression, needs info.
- **[#156935](https://github.com/openclaw/openclaw/issues/156935)** — Audit/drain reports delivered legacy yield as active; open since September, `not-repro-on-main`.
- **[#143980](https://github.com/openclaw/openclaw/issues/143980)** — `taskSuggestions.accept` fails for Docker-sandboxed agents; security review pending, linked PR open.
- **[#207067](https://github.com/openclaw/openclaw/pull/207067)** — Release artifact retention PR, "ready for maintainer look" since Nov 28.

**Recommendation:** Several `needs-product-decision` items (dice support, retention policy, workspace durability) are feature-complete but gated on maintainer prioritization — clearing this queue would convert community goodwill into shipped value. The Docker-sandbox and typed-hooks regressions deserve escalation given their impact on plugin ecosystems.

---
*Generated from GitHub activity data for OpenClaw on 2026-12-14. Links reference the openclaw/openclaw repository.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Data window: 2026-12-14** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape has matured into a **multi-polar ecosystem** with a clear reference implementation (OpenClaw) surrounded by faster-moving challengers differentiated by architecture, deployment model, and target user. Activity is dominated by **stability hardening at scale** — long-session context management, gateway lifecycle correctness, cross-platform install/update reliability, and permission/security enforcement — rather than greenfield feature discovery. Two distinct maturity postures are visible: a **maintenance-and-LTS posture** (OpenClaw) and **post-redesign/post-beta stabilization** postures (Hermes, QwenPaw, ZeroClaw). Security researchers are now actively probing agent runtime boundaries (IronClaw), and privacy/retention controls have become first-class community demands across the board.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score |
|---|---|---|---|---|
| **OpenClaw** | 500 (≈even open/closed) | 500 (255 merged/closed) | ✅ Two releases: beta `v2026.12.12-beta.3` + LTS `v2026.11.33` | 🟢 **9/10** — very high throughput, strong triage, dual-track cadence; minor review bottleneck |
| **Hermes Agent** | 50 (46 open / 4 closed) | 50 (47 open / 3 merged) | 🟡 Canary `v1.0.3` (CI recovered from prior red) | 🟡 **6.5/10** — high engagement, but Desktop 1.0 regression debt and merge queue backlog |
| **IronClaw** | 3 (all open, all new) | 0 | ⚪ No release | 🔴 **4/10** — zero dev velocity, 3 unaddressed security reports (2 authorization-bypass class) |
| **QwenPaw** | 31 (22 open / 9 closed) | 29 (24 open / 5 merged) | ⚪ No release; mid-cycle on `v2.3.1-beta.3` verification | 🟡 **6.5/10** — fast same-day fix loops, but security governance bugs + workspace-bricking issue unpatched |
| **ZeroClaw** | 31 (30 open / 1 closed) | 50 (49 open / 1 merged) | ✅ `v0.9.1` shipped (533 commits, 77 contributors) | 🟡 **7/10** — healthy contribution funnel, strained merge throughput, safety-enforcement debt |

**Read:** OpenClaw operates at an order of magnitude greater volume than peers. ZeroClaw and Hermes show the most acute **open/closed PR imbalance** (review bottleneck). IronClaw is the outlier — a security-response phase with no forward development velocity.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Throughput moat:** ~500 issues + ~500 PRs/day is ~10× Hermes/QwenPaw/ZeroClaw and ~166× IronClaw's issue volume. No peer matches its triage cadence.
- **Dual-track release discipline:** Only project shipping both a **beta channel** (model-integration regressions like GPT-6.3 Astra) and an **LTS/extended-stable** track — a maturity signal competitors lack (ZeroClaw, QwenPaw, Hermes ship canary/beta only).
- **Cross-platform breadth:** Actively fixing Fedora Atomic, Windows Scheduled Tasks, iOS migration, AppImage — a surface area peers haven't reached.

**Technical approach differences:**
- Sits as the **core reference** with a **Gateway + plugin + session-state (SQLite) architecture**, whereas Hermes emphasizes a **Desktop shell + remote gateway**, ZeroClaw emphasizes **crate-split runtime + MCP**, and IronClaw emphasizes **formal permission/policy enforcement**.
- OpenClaw's dominant pain theme — **main-thread stalls from plugin capture and full-transcript scans** (#166641, #185111, #217697) — is an architectural consequence of its monolithic gateway, a weakness more modular peers (ZeroClaw's crate split #12697) are explicitly addressing.

**Community size:** Largest by a wide margin. Its comment volumes (15–23 comments on top threads) exceed peers' hottest threads, and its backlog spans months (e.g., #114414 open since July). The tradeoff: a **`needs-product-decision` queue** that converts less of its community goodwill into shipped features than faster-moving rivals.

---

## 4. Shared Technical Focus Areas

Convergent requirements appearing across **multiple** projects:

| Need | Projects | Specific Evidence |
|---|---|---|
| **Long-session / context scalability** | OpenClaw, Hermes, QwenPaw | OpenClaw #185111 (19–25s scans on 231k-event sessions); Hermes #169726 (compaction indexing perf); QwenPaw #9257 (session lockup after 100-iteration cap) |
| **Permission / security enforcement actually works** | IronClaw, ZeroClaw, QwenPaw | IronClaw #8180/#8179 (authz bypass); ZeroClaw #9390/#13331 (estop/OTP gating no-ops); QwenPaw #9243/#9244 (governance rules ineffective) |
| **Credential / secret non-exposure** | ZeroClaw, OpenClaw | ZeroClaw #12143 (MCP env inheritance), #12373 (write-only creds); OpenClaw #173184 (unmanaged sensitive tool I/O retention) |
| **Cross-platform install/update reliability** | OpenClaw, QwenPaw, Hermes | OpenClaw Windows cluster (P0 #213334, #183680); QwenPaw #7660/#6380; Hermes #143124 (562k-file ACL scan) |
| **Session-state / data integrity** | Hermes, QwenPaw, OpenClaw | Hermes #169434 (duplicate rows); QwenPaw #9215 (orphan row bricks workspace); OpenClaw #203134 (SQLite session wedge) |
| **Gateway lifecycle correctness under multi-profile/fleet** | OpenClaw, Hermes, ZeroClaw | OpenClaw #217697 (30-agent stall); Hermes #155582 (retry retired session); ZeroClaw #13324 (uncancelled workers) |
| **Observability / silent-failure elimination** | QwenPaw, ZeroClaw, OpenClaw | QwenPaw #9172 (silent QQ drops), #9125; ZeroClaw #13319 (high-cardinality OTel); OpenClaw #204970 (cold transcripts invisible to search) |

**Bottom line:** The ecosystem is converging on a shared trust-and-scale problem set — **can the agent run for months, across platforms and profiles, without leaking secrets, silently failing, or bypassing its own safety controls?**

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Primary focus** | Core reference platform; breadth | Desktop UX + multimodal voice | Security/permission runtime | Console/Desktop + multi-channel | Pre-1.0 runtime + safety |
| **Target users** | Operators, plugin developers, multi-platform | Power users, fleet operators, SDLC teams | Security-conscious enterprises | NAS/self-host, Feishu/QQ/Telegram | Contributors, self-host, SIEM-aware ops |
| **Architecture** | Monolithic Gateway + plugins + SQLite | Desktop shell + remote gateway | Kernel/approvals + capability policy | Console + agent2api + pluggable storage | Crate-split runtime + MCP + daemon |
| **Maturity stage** | Stable + LTS | Post-Desktop-1.0 stabilization | Triage/response | Mid-beta (v2.3.1-beta.3) | Pre-1.0 (v0.9.1 → v0.9.2) |
| **Signature strengths** | Scale, cadence, breadth | Voice/multimodal, SSH devices, production fleets | Formal policy model (flawed but explicit) | Offline-first, channel parity | OIDC device grants, RFC process, IANA/SIEM hooks |
| **Signature weaknesses** | Main-thread stalls, review backlog | Desktop regression debt | Zero fix velocity | Security governance gaps | Merge bottleneck, estop unenforced |

**Key insight:** No two projects are competing head-on. OpenClaw is the **substrate**; Hermes is the **consumer UX layer**; ZeroClaw and IronClaw are **security-hardening experiments**; QwenPaw is the **channel/self-host specialist**. Overlap exists mainly in the shared trust-and-scale concerns above.

---

## 6. Community Momentum & Maturity

**Activity tiers:**
- **Tier 1 — Industrial scale:** OpenClaw (1,000 combined daily events). Engineered for volume.
- **Tier 2 — High velocity:** Hermes, QwenPaw, ZeroClaw (60–80 events/day each). Real shipping cadence, but merge/review constrained.
- **Tier 3 — Dormant/response:** IronClaw (3 events/day, 0 PRs). Effectively paused pending security triage.

**Rapidly iterating:**
- **ZeroClaw** — v0.9.1 (533 commits/77 contributors) plus a clearly scoped v0.9.2 V4-schema track and active PRs (#13336 live model switching). Highest feature-momentum-per-contributor.
- **Hermes** — three near-release PRs (GPT-Live/Nous Portal, native audio/video for Astra, named SSH machines) all from core maintainer `teknium1` → next minor is largely de-risked.
- **QwenPaw** — same-day report→fix loops (#9258→#9260, #9256→#9261) demonstrate a tight contributor loop.

**Stabilizing / absorbing debt:**
- **OpenClaw** — deliberately entering LTS posture; the job now is fixing P0 session-state and Windows-update clusters, not new surface area.
- **Hermes** — absorbing **Desktop 1.0 regression debt**; the redesign (#152168) is the single largest bug source.
- **QwenPaw** — absorbing **v2.3.1-beta.3 regression debt** and unresolved security-governance gaps.
- **IronClaw** — needs to exit response mode; 3 open security issues with 0 fix PRs is the ecosystem's sharpest risk indicator.

---

## 7. Trend Signals

Extracted from cross-project community feedback — high value for AI agent developers building in this space:

1. **"Fail-closed" is becoming the default expectation.** IronClaw (#8180 default-on auto-approve), ZeroClaw (#9390 estop no-op), and QwenPaw (#9243 governance ignored) all show users discovering that *documented safety controls don't actually enforce*. **Implication:** ship permission models with enforcement-order guarantees and fail-closed defaults; treat user-toggleable flags as untrusted input.

2. **Credential non-exposure is a first-class UX problem, not just a backend one.** ZeroClaw #12373 (write-only creds) and #12143 (MCP env inheritance) plus OpenClaw #173184 (unmanaged tool-I/O retention) signal demand for **scoped, use-without-see secret backends** and **configurable retention policies** for trajectory/tool data.

3. **Scale is the new reliability frontier.** Multi-agent/multi-profile gateways (OpenClaw #217697, Hermes #155582, ZeroClaw #13324) break in ways single-user setups never expose. **Implication:** design for cancellation propagation, session retirement semantics, and event-loop isolation from day one — retrofitting is costly (see OpenClaw's plugin-capture stalls).

4. **Silent failure is the most corrosive UX anti-pattern.** QwenPaw (#9172, #9125, #9215) and OpenClaw (#204970) show users abandoning features when errors produce zero logs. **Implication:** instrument every async boundary; surface partial-failure states rather than swallowing them.

5. **Cross-platform update/install reliability is an unsolved, high-friction problem.** Every project with a desktop/mobile footprint reports Windows/macOS/Linux install or update breakage (OpenClaw's DonnieFi cluster, QwenPaw #7660/#6380, Hermes #143124). **Implication:** the update pipeline deserves the same rigor as the runtime — signed, resumable, verifiable, with clear remediation paths.

6. **Privacy-by-configuration is rising.** Opt-in PII masking (ZeroClaw #13287), retention policies (OpenClaw #173184), and per-agent memory recall opt-out (ZeroClaw #12891) reflect a user base that wants **granular, auditable data governance** — increasingly a procurement blocker for enterprise adoption.

7. **Supply-chain hygiene is now table-stakes.** ZeroClaw #12505 (chrono RUSTSEC advisories) and Hermes #59998 (post-update CVE signal) show `cargo-deny`-style tooling and dependency-freshness reporting entering mainstream expectations.

8. **Dual-track (beta + LTS) release cadence is a maturity differentiator.** Only OpenClaw currently ships both; peers running canary-only create churn fatigue among stability-focused operators. Expect LTS channels to become a competitive requirement as these projects target production deployments.

---

*Report compiled from 2026-12-14 community digests. All counts and links reference the source project repositories as cited in each digest.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-14** | Source: github.com/nousresearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent shows **very high activity** on 2026-12-14: 50 issues and 50 PRs were updated in the last 24h, with a fresh canary release (`canary.20261214T070524Z-v1.0.3`) shipping this morning. The project remains in an intense **post-Desktop-1.0 stabilization phase** — a majority of top issues are Desktop UI regressions, session/profile attribution bugs, and gateway reliability problems tied to the redesigned shell (merged 2026-12-02). Community engagement is concentrated in a small set of high-traffic threads, while the long tail of issues is mostly single-comment bug reports. Notably, one prior canary release (2026-12-13) was tracked as **red** (5 failing jobs) and has now been closed, suggesting CI recovered with today's build. Overall health: **active and responsive**, but carrying meaningful regression debt from the recent redesign.

---

## 2. Releases

### 🟡 `canary.20261214T070524Z-v1.0.3` (December 14, 2026)

- **Channel:** canary (pre-stable)
- **Base version:** v1.0.3
- **Contents:** Latest canary build with Hermes Desktop artifacts (macOS Apple Silicon DMG confirmed in release notes; full build table truncated in source data).
- **Breaking changes / migration notes:** None stated in the visible release notes. Canary channel users should expect standard churn.
- **Context:** This release supersedes the 2026-12-13 canary, which was flagged **red** in CI (5 failing jobs, tracked in [#163973](https://github.com/NousResearch/hermes-agent/issues/163973), now **closed**). The closure of that tracker alongside a new canary suggests the failure was resolved before the next build — a healthy recovery signal.

> ⚠️ Note: The release body references a desktop artifact table that is partially truncated in the provided data; verify asset availability before recommending to users.

---

## 3. Project Progress

**Merged/closed PRs today (3 total)** — the data shows only the header count; specific merged PR titles are not in the sampled top-20 (which are all open). Based on PR metadata:

| PR | Status | Area |
|---|---|---|
| [#169699](https://github.com/NousResearch/hermes-agent/pull/169699) | Open | Desktop chat-switch performance (teardown/serialization fix) |
| [#169702](https://github.com/NousResearch/hermes-agent/pull/169702) | Open | Desktop remote-gateway connect/reconnect speed |
| [#169726](https://github.com/NousResearch/hermes-agent/pull/169726) | Open | Compaction file-reference indexing perf |
| [#169710](https://github.com/NousResearch/hermes-agent/pull/169710) | Open | WSL paste responsiveness / terminal shutdown races |
| [#169440](https://github.com/NousResearch/hermes-agent/pull/169440) | Open | Config migration refactor (Step 8 of #151791) |

**What's advancing:** A clear **performance-and-responsiveness theme** dominates today's PRs — Desktop chat switching, remote gateway handshake overlap, compaction indexing, and WSL clipboard handling. On the feature side, notable in-flight work includes named SSH machines as agent devices ([#169734](https://github.com/NousResearch/hermes-agent/pull/169734)), GPT-Live on Nous Portal ([#169675](https://github.com/NousResearch/hermes-agent/pull/169675)), and native audio/video ingestion for GPT-6.3 Astra ([#169673](https://github.com/NousResearch/hermes-agent/pull/169673)).

**Closed Issues today (4):** Includes [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) (red canary tracker) and [#122151](https://github.com/NousResearch/hermes-agent/issues/122151) (Bot Mode group-chat leak to shared gateways — privacy-relevant, good to have closed).

---

## 4. Community Hot Topics

Ranked by comment count / reactions:

| Rank | Item | Comments | Link |
|---|---|---|---|
| 1 | **[CLOSED]** Canary release red tracker | 47 | [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) |
| 2 | MCP `lazy: true` never engages (SDK `ttlMs=0`) | 14 | [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) |
| 3 | Tracker: Desktop redesign bugs/regressions | 14 (👍4) | [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) |
| 4 | Kanban review lane crashes workers pre-model | 11 | [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) |
| 5 | GPT-Live subscription appends rejected | 10 | [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) |
| 6 | Gateway recovery loop retries retired session forever | 10 | [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) |

**Underlying needs analysis:**
- **CI/release reliability is the #1 magnet** — the automated red-canary tracker (#163973) drew 47 comments, showing the community watches build health closely. The new canary today appears to resolve it.
- **MCP lazy-loading contract mismatch (#127942)** reflects a deeper need: users want *predictable resource footprints* (no resident processes until first tool use). The root cause (SDK default `ttlMs=0`) is a third-party integration friction point.
- **The Desktop redesign tracker (#163051, 👍4)** is the single most "upvoted" item and signals the redesign (#152168) introduced a class of UX regressions users are actively cataloging. This is the dominant sentiment driver right now.
- **Gateway session lifecycle bugs (#155582, #144570)** point to a structural need: the gateway's recovery/retirement semantics and skill-resolution fallbacks are not robust under multi-profile / multiplexed deployments.

---

## 5. Bugs & Stability

Ranked by severity (P2 = high, P3 = moderate in this project's scheme):

### 🔴 High Severity (P2)

| Bug | Summary | Fix PR? |
|---|---|---|
| [#168349](https://github.com/NousResearch/hermes-agent/issues/168349) | Desktop 1.0: new session from a **named profile's** `+` creates it in **default** profile (wrong `state.db`, `profile_name=default`) | ❌ No |
| [#169728](https://github.com/NousResearch/hermes-agent/issues/169728) | `computer_use` on Linux COSMIC **turns on Orca screen reader** (gateway missing `XDG_CURRENT_DESKTOP`) — accessibility/privacy impact | ❌ No |
| [#155582](https://github.com/NousResearch/hermes-agent/issues/155582) | Gateway recovery loop retries **retired** session forever; log bloat (3,560+ lines) | ❌ No |
| [#169434](https://github.com/NousResearch/hermes-agent/issues/169434) | Compaction re-states user turns as **duplicate rows** in session store (row-level corruption, not just render) | ⚠️ Partial (#131104) |
| [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) | GPT-Live on ChatGPT subscription: **every append rejected** ("session.thinking.append" wire mismatch) | ❌ No (but [#169675](https://github.com/NousResearch/hermes-agent/pull/169675) reworks GPT-Live auth) |
| [#143299](https://github.com/NousResearch/hermes-agent/issues/143299) | Email replies use **wrong subject** (most recent vs. answered) | ❌ No |
| [#151748](https://github.com/NousResearch/hermes-agent/issues/151748) | Multiplexed gateway spawns **separate stdio MCP server per profile** (resource leak) | ❌ No |
| [#163619](https://github.com/NousResearch/hermes-agent/issues/163619) | Desktop shows **false "no reply" error** after 45s quiet on long oneshot sessions | ❌ No |
| [#169469](https://github.com/NousResearch/hermes-agent/issues/169469) | `voice.tts` stop **races** the speak handle — reply spoken after stop | ❌ No |
| [#144328](https://github.com/NousResearch/hermes-agent/issues/144328) | Catalog fetch silently fails on **gzip** `/models` response → degrades to static catalog | ❌ No |

### 🟡 Moderate Severity (P3)

- [#159217](https://github.com/NousResearch/hermes-agent/issues/159217) — `--version` prints **stale release date** (`__release_date__` never bumped); on v0.23.3 it still says 2026.9.24.
- [#143124](https://github.com/NousResearch/hermes-agent/issues/143124) — Windows elevated `hermes update` walks **562k files** in `windows_home_acl` with no progress/interrupt; re-enters on every launch.
- [#166274](https://github.com/NousResearch/hermes-agent/issues/166274) — Desktop work log draws every thought/tool call as its own row, flooding chat (since `532a8133ae`).
- [#139219](https://github.com/NousResearch/hermes-agent/issues/139219) — Desktop bots-relay `roster.json` flaps connection attribution; `bot_peers` gap blinds tool layer.

**Stability assessment:** The **Desktop redesign (1.0)** is the single largest bug source today, followed by **gateway session-lifecycle** issues. Most P2 bugs lack linked fix PRs, indicating a triage backlog. Positively, several are perf/UX (not data-loss), and the two most concerning data-integrity issues (#169434 duplicate rows, #168349 wrong-profile writes) have active discussion.

---

## 6. Feature Requests & Roadmap Signals

| Feature | Issue/PR | Signal Strength | Roadmap Likelihood |
|---|---|---|---|
| Official **Firefox + Chrome extensions** to drive the user's real browser (per-site perms) | [#149740](https://github.com/NousResearch/hermes-agent/issues/149740) | Medium | Long-term (high user value, high effort) |
| Custom OpenAI-compatible providers declare **per-model reasoning-effort caps** | [#154352](https://github.com/NousResearch/hermes-agent/issues/154352) | Medium | Likely near-term (extends existing `clamp_effort()`) |
| **Native skill-sleep / staged self-improvement** (SkillOpt methodology) | [#71266](https://github.com/NousResearch/hermes-agent/issues/71266) | Low (needs-decision) | Speculative |
| Desktop: **hide Bot Screen hero** when unused | [#146631](https://github.com/NousResearch/hermes-agent/issues/146631) | 👍2 | Quick win candidate |
| User-set **spoken-reply length cap** for live voice (fixed at 60 words) | [#169352](https://github.com/NousResearch/hermes-agent/issues/169352) | Low | Small, likely |
| Sync **profile identity** (avatar/name) to Telegram/Matrix | [#169687](https://github.com/NousResearch/hermes-agent/issues/169687) | Low (new) | Backlog |
| **Named SSH machines** as agent devices + `hermes machines` CLI | PR [#169734](https://github.com/NousResearch/hermes-agent/pull/169734) | **In PR** | 🚀 **Strong — likely next minor** |
| GPT-Live on **Nous Portal** as live-voice default | PR [#169675](https://github.com/NousResearch/hermes-agent/pull/169675) | **In PR** | 🚀 **Strong** |
| Native **audio/video ingestion** for GPT-6.3 Astra | PR [#169673](https://github.com/NousResearch/hermes-agent/pull/169673) | **In PR** | 🚀 **Strong** |

**Prediction:** The next stable/minor release will likely headline **multimodal voice (GPT-Live via Nous Portal)**, **native audio/video to Astra**, and **named SSH machines**, since all three already have open PRs from core maintainer `teknium1`. Reasoning-effort caps for custom providers is a probable follow-on.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Desktop 1.0 regressions** are the loudest complaint cluster — users are cataloging them in [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) (👍4). Specific grief: wrong-profile session creation, work-log flooding, out-of-order duplicated replies, and false "no reply" errors.
- **Gateway reliability under multi-profile/multi-machine setups** — retry loops, MCP server duplication, roster flapping — hits power users running fleet deployments.
- **Versioning/ops hygiene frustration**: stale `--version` dates, no post-update CVE signal ([#59998](https://github.com/NousResearch/hermes-agent/issues/59998)), and Windows ACL scans that take forever.
- **Release-process opacity**: the 47-comment red-canary tracker shows users (and bots) closely watching build health.

**Positive signals / use cases:**
- Real-world deployments are sophisticated: multi-machine fleets (macOS + Linux), Purelymail/Gmail email pipelines, Telegram/Matrix bots, kanban-driven SDLC review lanes, and white-labeled self-hosted installs. The platform is being **stretched into production**.
- Users are invested enough to file **detailed, well-labeled bugs** (structured templates, reproduction steps, commit hashes) — a strong indicator of an engaged, technical community.

**Satisfaction:** Confidence in the **core architecture and feature velocity** is high (native multimodal, voice, SSH devices all inbound), but **perceived stability of the Desktop 1.0 surface is the current weak point**.

---

## 8. Backlog Watch

Long-unanswered or important items needing maintainer attention:

| Item | Age (from creation) | Why it matters |
|---|---|---|
| [#59998](https://github.com/NousResearch/hermes-agent/issues/59998) — `hermes update` leaves known-vulnerable deps, no CVE signal | **~5.5 months** (Jul 7) | **Security** — 2 comments, no fix. Supply-chain risk. |
| [#71266](https://github.com/NousResearch/hermes-agent/issues/71266) — Native skill-sleep (SkillOpt) | **~4.8 months** (Jul 25) | Tagged `needs-decision` — awaiting maintainer product call. |
| [#127942](https://github.com/NousResearch/hermes-agent/issues/127942) — MCP `lazy:true` never engages | **~2.5 months** (Sep 29) | Marked `duplicate` but still 14 comments — high user interest, feature effectively broken. |
| [#143124](https://github.com/NousResearch/hermes-agent/issues/143124) — Windows elevated `hermes update` ACL scan (562k files) | **~1.8 months** (Oct 22) | Windows users effectively blocked from clean updates. |
| [#144570](https://github.com/NousResearch/hermes-agent/issues/144570) — Kanban review-lane skill crash, no bundle fallback | **~1.7 months** (Oct 25) | 11 comments, breaks SDLC kanban workflow; no linked PR. |
| [#107755](https://github.com/NousResearch/hermes-agent/pull/107755) — mittwald AI Hosting as first-class provider | **~3 months** (Sep 10) | Open PR, EU-hosted provider — stuck awaiting review. |
| [#106679](https://github.com/NousResearch/hermes-agent/pull/106679) — skill_ledger nested-duplicate path fix | **~3 months** (Sep 9) | Simple bug fix PR stalled; blocks Categorized skill backups. |

**Recommendation:** Prioritize the **security-adjacent #59998** and the two **stale but simple fix PRs (#106679, #107755)** for maintainer triage, and give a **product decision on #71266**, which has been waiting nearly five months.

---

### Health Snapshot

| Metric | Value | Read |
|---|---|---|
| Issues updated (24h) | 50 (46 open / 4 closed) | 🔥 Very active |
| PRs updated (24h) | 50 (47 open / 3 merged-closed) | 🔥 Very active, merge-heavy review queue |
| New releases | 1 (canary) | ✅ CI recovered from prior red |
| Dominant theme | Desktop 1.0 regressions + gateway stability | ⚠️ Regression debt from redesign |
| Sentiment | Engaged but regression-fatigued | ⚖️ Mixed |

**Bottom line:** Hermes Agent is a **fast-moving, high-engagement project** currently absorbing the cost of a major Desktop redesign. Feature velocity is strong (voice, multimodal, SSH devices inbound), but **stability on the Desktop surface and gateway session lifecycle should be the near-term priority** to convert user enthusiasm into satisfaction.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-14

## 1. Today's Overview

IronClaw saw **no release, merge, or PR activity** in the last 24 hours, but the day was dominated by a **coordinated cluster of three security reports** filed by the same reporter (`Tardfyou`) against a single commit (`b0b999d`). All three issues target the approval/permission and shell-parsing subsystems, with two rated as **authorization-bypass class** (`CWE-863`/`CWE-862`) and one as a **shell-quoting correctness bug** (`CWE-636`). With zero PRs open or merged, none of these vulnerabilities have an associated fix in flight. Activity is low in volume but **high in severity**, suggesting the project is in a triage-and-response phase rather than active development.

---

## 2. Releases

No new releases in the last 24 hours. (No release notes, breaking changes, or migration guidance available.)

---

## 3. Project Progress

**No PRs were opened, merged, or closed today.** There is no observable feature advancement or fix landing in this 24-hour window. The only forward motion is inbound security reporting (see §5). The absence of any open PRs against three freshly filed security issues is a notable gap, since at least two carry clear authorization-bypass impact.

---

## 4. Community Hot Topics

Engagement today is minimal by comment/reaction counts (all issues: 0 comments, 0 👍). Ranking by severity and discussion value rather than raw reaction:

| Issue | Type | CWE | Comments | 👍 | Link |
|---|---|---|---|---|---|
| #8180 — `global_auto_approve` overrides policy constraints | Security/Bug | CWE-636, CWE-863 | 0 | 0 | [nearai/ironclaw#8180](https://github.com/nearai/ironclaw/issues/8180) |
| #8179 — `trace_commons.onboard` exempted from approval gate | Security/Bug | CWE-862 | 0 | 0 | [nearai/ironclaw#8179](https://github.com/nearai/ironclaw/issues/8179) |
| #8181 — Single-quote backslash escape mismatch in `shell_core.rs` | Security/Bug | CWE-636, CWE-863 | 0 | 0 | [nearai/ironclaw#8181](https://github.com/nearai/ironclaw/issues/8181) |

**Underlying need:** The reporter is probing the *approval enforcement boundary* of the agent runtime — specifically whether user/model-controllable flags can silently downgrade a security gate. #8180 (default-enabled auto-approve shadowing `ApprovalPolicy`) and #8179 (a capability exempted from the gate while trusting a model-supplied `confirmed=true`) point to the same architectural concern: **policy evaluation order and exemption lists can be exploited before the intended guard runs.** #8181 is a complementary shell-parsing correctness issue that could defeat quote-based argument sanitization.

---

## 5. Bugs & Stability

All three issues were created **and** updated on 2026-12-14 against commit `b0b999d`. Ranked by severity:

**🔴 Critical — #8180: Default-enabled `global_auto_approve` overrides `ApprovalPolicy` & `OrgPolicyConstraints`**
- [nearai/ironclaw#8180](https://github.com/nearai/ironclaw/issues/8180)
- **CWE-636 (Not Failing Securely), CWE-863 (Incorrect Authorization)**
- `crates/kernel/ironclaw_approvals/src/auto_approve.rs:43,96-102` and `profile_gate.rs:391-399` evaluate the user-level `global_auto_approve` flag (**default `true`**, WebUI-toggleable) *before* `ApprovalPolicy` and org constraints.
- Impact: an organization's policy constraints can be silently bypassed by a default-on user setting. This is the most severe item — a default-permissive flag undermining downstream guards.
- Fix PR: **None.**

**🔴 High — #8179: `builtin.trace_commons.onboard` exempted from approval gate, trusts model-controlled `confirmed=true`**
- [nearai/ironclaw#8179](https://github.com/nearai/ironclaw/issues/8179)
- **CWE-862 (Missing Authorization)**
- `builtin_capability_policy.toml:50-60` and `trace_commons.rs:81-109,516-563` exempt a capability declared `PermissionMode::Ask` (with filesystem/network write scope) from the approval gate, relying on a model-controlled `confirmed=true` flag. A model can self-assert confirmation, making the `Ask` declaration effectively unenforced.
- Fix PR: **None.**

**🟠 Medium — #8181: Single-quote backslash escape mismatch in `shell_core.rs`**
- [nearai/ironclaw#8181](https://github.com/nearai/ironclaw/issues/8181)
- **CWE-636, CWE-863**
- `crates/kernel/ironclaw_host_runtime/src/first_party_tools/shell_core.rs:306-314,418,448` treats `\` as an escape inside `ShellQuote::Single`, contrary to POSIX `sh` where backslashes are literal inside single quotes. This parsing divergence can mis-tokenize arguments and potentially defeat quote-based sanitization.
- Fix PR: **None.**

**Summary:** Three security regressions/correctness bugs in a single day, all unaddressed by PRs. Two are authorization-bypass class. Overall stability posture today is **concerning**.

---

## 6. Feature Requests & Roadmap Signals

No explicit feature requests today. However, the three security reports strongly imply near-term roadmap pressure:
- **Fail-closed approval semantics** — reorder policy evaluation so `ApprovalPolicy`/`OrgPolicyConstraints` cannot be pre-empted by user flags (directly from #8180).
- **Exemption-list hardening** — stop trusting model-controlled `confirmed` booleans for gated capabilities (#8179).
- **POSIX-conformant shell quoting** — align `shell_core.rs` single-quote handling with `sh` (#8181).

These are likely to appear as **security hardening patches** in the next release rather than features.

---

## 7. User Feedback Summary

Real user visibility is limited today — all three items are security researcher filings rather than end-user feedback, with **no comments, reactions, or PR discussions**. The implied pain point is a **trust gap in the permission model**: users (and their organizations) cannot rely on org-level constraints when a default-on user flag or an exemption list can bypass them. There is no positive/negative sentiment data from broader users in this window.

---

## 8. Backlog Watch

Because all three issues are brand-new (created 2026-12-14) and there are **zero open/merged PRs**, nothing here is yet "long-unanswered." However, the following warrants **immediate maintainer attention** due to severity and lack of any assigned fix:

- [#8180](https://github.com/nearai/ironclaw/issues/8180) — default-permissive auto-approve bypassing org constraints (critical)
- [#8179](https://github.com/nearai/ironclaw/issues/8179) — gated capability exempted, model-controlled confirmation (high)
- [#8181](https://github.com/nearai/ironclaw/issues/8181) — shell quote/escape parsing mismatch (medium)

**Watch criterion:** if any of these remain open with no maintainer response or linked PR for 48–72 hours, they should be escalated — especially #8180 and #8179, given their authorization-bypass character.

---

**Project health note (data-driven):** Development velocity is **flat today** (0 PRs, 0 releases), while inbound security pressure is **elevated** (3 same-commit reports). The key risk indicator is the gap between 3 open security issues and 0 open fix PRs. Recommended next-day focus: maintainer acknowledgment and fix branches for #8180 and #8179.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-14

## 1. Today's Overview

QwenPaw shows **high-velocity, stability-focused activity** on 2026-12-14: 31 issues were updated (22 open, 9 closed) and 29 PRs were touched (24 open, 5 merged/closed). No new releases shipped, but the project is mid-cycle on the **v2.3.1-beta.3** pre-release verification (Issue #9208), which is generating a concentrated wave of regression reports — particularly around the Desktop/Console chat composer, session persistence after the 100-iteration cap, and security governance rules. Activity is heavily skewed toward **bug triage and fix PRs** rather than feature work, with several same-day "report → fix PR" pairs (e.g., #9258/#9260, #9256/#9261), indicating a responsive maintainer/contributor loop. The overall health signal is mixed: strong community engagement and fast patching, but a beta release that appears to have introduced multiple regressions and long-standing security/installation issues that remain unaddressed.

## 2. Releases

**None.** No new releases in the last 24 hours.

Note: Issue #9208 tracks the **v2.3.1-beta.3** beta installation verification (deadline 2026-12-11, still active as of 12-14). Given the volume of regressions filed against this beta, a stable release should not be expected until these are resolved.

## 3. Project Progress

**Merged / Closed PRs today (5):**
- **#9262 [CLOSED]** `chore: update the release notes for v2.3.1` — release documentation prep. [Link](https://github.com/agentscope-ai/QwenPaw/pull/9262)
- **#9263 [CLOSED]** `fix(agents): keep a session usable after a persisted hint block breaks Msg validation` — directly addresses the critical session-lockup bug in Issue #9257. **High-value fix.** [Link](https://github.com/agentscope-ai/QwenPaw/pull/9263)
- **#9261 [CLOSED]** `fix(console): load the memory model picker once per open` — resolves the ReMeLight picker request loop (#9256). [Link](https://github.com/agentscope-ai/QwenPaw/pull/9261)

**Closed issues of note:**
- **#8560** Desktop always-on-top window bug (`WS_EX_TOPMOST`) — long-standing UX blocker, now closed.
- **#6775** MalwareBytes trojan false-positive report — closed (community confidence restored).
- **#4704** macOS Tahoe 26.5 SIGSEGV on Feishu channel.
- **#6380** 1.5-hour update time on HDD/NAS users — closed (likely deferred, not necessarily fixed).

**In-flight feature work:** Pluggable session storage (#9154), reranker model center (#8472), local engine/GPU/auto-update controls (#8648), and PowerContext artifact APIs (#8376) are all still open and under review.

## 4. Community Hot Topics

| Item | Comments | Link |
|---|---|---|
| #7660 [CLOSED] Installation failed | 4 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/7660) |
| #8560 [CLOSED] Desktop forced always-on-top | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8560) |
| #6775 [CLOSED] Trojan in Windows desktop build | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/6775) |
| #9125 [OPEN] StreamIdleTimeoutError terminates turn, no retry | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/9125) |
| #9172 [OPEN] QQ channel silently drops image attachments | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/9172) |
| #9077 [OPEN] ValidationError on null token usage fields | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/9077) |
| #9215 [OPEN] Orphan transcript row bricks entire workspace | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/9215) |
| #9231 [OPEN] Configurable continuation-summary model | 3 | [Link](https://github.com/agentscope-ai/QwenPaw/issues/9231) |

**Underlying needs analysis:** The hot topics cluster around three themes — (1) **reliability of long-running/multi-provider turns** (stream idle timeout, token validation, iteration caps), (2) **silent failures** where the user gets no diagnostic signal (QQ media download, workspace startup, iteration gate), and (3) **installation/trust concerns** (failed installs, AV false positives). Users are clearly running QwenPaw in production-ish contexts (NAS, Feishu/QQ channels, multiple providers) and expect enterprise-grade observability and fault isolation.

## 5. Bugs & Stability

Ranked by severity (🔴 critical / 🟠 high / 🟡 medium):

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| 🔴 | [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) | Session **permanently stuck** after 100-iteration cap; persisted hint block breaks `Msg` validation for all future requests (`UNKNOWN_AGENT_ERROR`). | ✅ #9263 (closed) |
| 🔴 | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | Single orphan row in `transcript_catalog.db` makes the **entire workspace fail to start** (HTTP 500). | ❌ None |
| 🔴 | [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) | **Four security settings silently ineffective** — cron jobs skip governance, `denied_tools` ignored, `agent.json security` ignored, broken `policy.yaml`. Security-relevant. | ❌ None |
| 🔴 | [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) | Tool Guard / governance rules lose effect; HIGH findings overridden; custom rules miss `append_file`. | ❌ None |
| 🟠 | [#9258](https://github.com/agentscope-ai/QwenPaw/issues/9258) | Composer keeps submitted text until response arrives (regression from #9033). | ✅ #9260 |
| 🟠 | [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) | Desktop composer keeps submitted text after sending (regression). | ✅ #9260 |
| 🟠 | [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | `StreamIdleTimeoutError` after partial output terminates turn with **no retry** (30s idle watchdog). | ❌ None |
| 🟠 | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | Memory-writing model picker loops `/api/models` every ~100ms, never loads. | ✅ #9261 (closed) |
| 🟠 | [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | `ValidationError` on `input_tokens`/`output_tokens` when usage fields are null (agent2api provider). | ❌ None |
| 🟠 | [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | QQ channel silently swallows attachment download failures; empty messages enter session with **zero logs**. | ❌ None |
| 🟡 | [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253) | SiliconFlow providers hard-code `api_key_prefix="sk-"`, rejecting official `pk-` keys. | ❌ None |
| 🟡 | [#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249) | Same chunk loaded via two URLs causes full-page crash on history sessions (platform-hosted console). | ❌ None |
| 🟡 | [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188) | Repeat-until schedules reject UTC deadline paired with local start. | ❌ None |
| 🟡 | [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) | `IterationGate` bypasses final summary; only emits "Max iterations reached". | ❌ None |

**Assessment:** The most concerning cluster is the **security governance failures (#9243, #9244)** — these are not regressions but documented protections that don't work, filed against the stable `v2.3.0.post1`. Combined with #9257 and #9215, there is a pattern of **fail-closed vs. fail-open ambiguity** and **single-point-of-failure data corruption**. The beta regressions (#9258, #9259, #9256) are being fixed rapidly, which is a positive signal.

## 6. Feature Requests & Roadmap Signals

- **#9231** — Make scroll continuation-summary model configurable (`summary_model` or reuse `decision_model`). *Strong candidate for next minor release* — small surface area, clear user need.
- **#9236** — Offline `image-edit` tool plugin (resize/crop/rotate/convert/compress). Aligns with the "offline-first" theme; likely a community-contributed plugin.
- **#4086** (closed today) — Scheduled/automatic backup. Closure suggests either implementation or deferral; worth watching.
- **#9154** (open PR) — Pluggable session storage backend. Architectural, likely landing in a 2.4.x cycle.
- **#8472** (open PR) — Reranker model center with multi-query precision history. Memory/retrieval is clearly a roadmap priority.
- **#8648** (open PR, XL) — Local engine + GPU + auto-update controls for Console. Significant UX/ops investment.

**Prediction:** v2.3.2 (patch) will focus on the security governance fixes and session-stability bugs. v2.4.0 is likely to bundle pluggable session storage, configurable summary models, and the reranker model center.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Installation and trust friction**: failed installs (#7660) and AV false positives (#6775) erode first-run confidence.
- **Silent failures**: Users repeatedly report "the bot just doesn't respond" with no logs (#9172, #9215, #9125) — a consistent complaint about diagnosability.
- **Update cost on slow storage**: NAS/HDD users face ~1.5h updates (#6380), effectively locking them out during fixes.
- **Platform-specific breakage**: macOS Tahoe SIGSEGV (#4704), macOS ffmpeg PATH exclusion (#6831), Windows verbatim path issues (PR #9197).
- **Security expectations unmet**: Users explicitly cite docs and expect governance rules to work (#9243, #9244).

**Positive signals:**
- Users express affection for the project even while reporting bugs ("PS. I love your work" — #6775).
- Fast turnaround on beta regressions (#9258 → #9260 same day) builds trust.
- Active feature ideation from the community (#9231, #9236) indicates investment in the platform.

## 8. Backlog Watch

Long-unanswered or repeatedly-resurfacing items needing maintainer attention:

| Item | Age | Concern |
|---|---|---|
| [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) macOS ffmpeg PATH exclusion (Whisper) | ~4 months | Still open; PR #9212 attempts a fix but not merged. |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) StreamIdleTimeout no-retry after partial output | ~6 days | No fix PR; affects any long-generation turn. |
| [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) QQ silent attachment drop | ~5 days | No fix PR; zero-observability failure mode. |
| [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) Orphan transcript row bricks workspace | ~2 days | Critical, no fix PR yet. |
| [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) / [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) Security governance ineffective | 1 day | Security-critical, no fix PR; needs priority triage. |
| [#8786](https://github.com/agentscope-ai/QwenPaw/pull/8786) Bump reme-ai to 0.4.2.3 | ~27 days | Under review; unblocks Windows memory tag rebuild (#8580). |
| [#8467](https://github.com/agentscope-ai/QwenPaw/pull/8467) Bump agentscope to 2.0.11 | ~47 days | Stale dependency bump; may be blocking other fixes. |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) PowerContext prepared context + Artifact APIs | ~53 days | First-time contributor, XXXL size; risk of abandonment without review. |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) Console local engine/GPU/auto-update | ~35 days | XL stacked PR; stalled. |

**Recommendation:** The two security governance issues (#9243, #9244) and the workspace-bricking bug (#9215) warrant immediate maintainer assignment given their severity and lack of a fix PR. The stale dependency bumps (#8467, #8786) should be triaged or closed to reduce backlog noise.

---

*Digest generated from GitHub activity data for 2026-12-14. All links point to `github.com/agentscope-ai/QwenPaw`.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-14

## 1. Today's Overview

ZeroClaw remains in a high-velocity pre-1.0 phase: 31 issues and 50 PRs were touched in the last 24 hours, with a single closed issue (#12173) and one closed PR (#13286) against 30 active issues and 49 open PRs — an open/closed ratio that signals a review bottleneck rather than a development stall. The v0.9.1 release (533 commits, 77 contributors) has shipped, and attention has already shifted to v0.9.2 (schema V4) targets, including live model switching (#13258, #13336). Security and correctness work dominates the queue: emergency-stop enforcement, MCP environment inheritance, credential masking, and shell sandbox escapes all have active threads. Overall project health is strong on contribution volume but strained on merge throughput and maintainer review load, with several high-risk PRs sitting in `needs-maintainer-review` / `needs-author-action` states.

## 2. Releases

**v0.9.1** (released within the reporting window)
- **Highlights:** Turn steering in ZeroCode; Telegram group trust; eight new model and web search providers.
- **Scale:** 533 commits from 77 contributors.
- **Security fix:** Shell path check vulnerability — [GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc).
- **Known release-process issue:** Per [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332), the Stable workflow initially published v0.9.1 as a verification-only release when the notes job output was missing — worth watching for future tags. No explicit breaking changes or migration notes were published in the release excerpt; downstream consumers should treat the shell path check fix as behavior-affecting for sandboxed command execution.

## 3. Project Progress

Merge throughput today was minimal (1 closed PR), but substantive work is in flight:

- **Closed:** [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) — `feat(security): bind device OIDC grants to provider incarnations` (slice 5 of daemon-held device refresh work; closed after review cycle).
- **Closed issue:** [#12173](https://github.com/zeroclaw-labs/zeroclaw/issues/12173) — Lark card chunking panic on multi-byte UTF-8 boundaries (channel stability fix landed).
- **Advanced (open, active):**
  - [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) — switch V4 agent models between turns (v0.9.2 candidate).
  - [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) — enforce emergency stop in the daemon (phase 1 of #9390).
  - [#12878](https://github.com/zeroclaw-labs/zeroclaw/pull/12878) — stop MCP stdio servers inheriting the daemon environment (fixes #12143).
  - [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363) — pass alias URI when probing model providers (fixes #13361).
  - [#13317](https://github.com/zeroclaw-labs/zeroclaw/pull/13317) — keep autosaved input from consuming recall slots (fixes #13182).

## 4. Community Hot Topics

1. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** (8 comments) — Write-only WebUI credential management and scoped secret references. Underlying need: operators want credentials usable by the agent without ever being readable back through the UI. Blocked on secret backend/catalog + scoped grant foundation per the development dependency map.
2. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** (8 comments, 👍1) — Roadmap to v1.0.0 tracker. Signals community appetite for release-date commitments and a stable target; serves as the coordination spine for everything else.
3. **[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)** (7 comments, 👍1) — Split `zeroclaw-runtime` into smaller crates. Reflects contributor pain with a monolithic runtime crate (compile times, ownership boundaries); tied to the composition refactors in #13334 and #11187.
4. **[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)** (7 comments, P1, risk:high) — Emergency stop is a CLI-only state file no runtime path reads. The most consequential trust issue open: a documented safety control that does nothing. Partial enforcement is landing via #12797 and RFC [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802).
5. **[#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)** (6 comments) — Replace unmaintained `chrono`/`chrono-tz` (RUSTSEC-2026-0543/0555). Supply-chain hygiene concern flagged by `cargo-deny`; no safe upgrade path yet, so this needs a planned migration.

## 5. Bugs & Stability

Ranked by severity:

- **S1 — [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143):** MCP stdio servers inherit the daemon's full environment (provider keys, channel tokens, audit signing key) — credential disclosure to third-party code. **Fix PR exists:** [#12878](https://github.com/zeroclaw-labs/zeroclaw/pull/12878).
- **S1 — [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333):** Cross-Platform Build retries reject archives from successful sibling targets (CI workflow blocked). No fix PR yet.
- **S2 — [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331):** OTP `gated_actions`, estop `tool-freeze`/`domain-block`, and `forbidden_commands` have no effect; shell path check is raceable. Compounds the #9390 family of enforcement gaps; no dedicated fix PR yet (related: #12797).
- **S2 — [#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324):** Parallel delegate workers continue running after channel turn timeout (uncancelled cancellation token). No fix PR yet.
- **S2 — [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305):** Forgejo channel silently drops mentions in PR conversation comments. No fix PR yet.
- **S2 — [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361):** `models refresh` cannot probe anthropic-family aliases with custom URI. **Fix PR exists:** [#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363).
- **S2 — [#13182](https://github.com/zeroclaw-labs/zeroclaw/issues/13182):** Autosaved CLI input displaces the only matching memory at recall limit 1. **Fix PR exists:** [#13317](https://github.com/zeroclaw-labs/zeroclaw/pull/13317).
- **S2 — [#13319](https://github.com/zeroclaw-labs/zeroclaw/issues/13319):** OTel LLM metrics carry high-cardinality per-call attributes (`turn_id`, `duration_s`) — observability cost/instability risk. No fix PR yet.
- **S2 — [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332):** Stable can publish verification-only release when notes output is missing. No fix PR yet.
- **Fixed today:** [#12173](https://github.com/zeroclaw-labs/zeroclaw/issues/12173) — Lark chunking panic (closed).

## 6. Feature Requests & Roadmap Signals

Clear v0.9.2 candidates (explicitly tagged or aligned with the V4 schema track):
- [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) — switch agent models / update live settings on schema V4 (v0.9.2 target; PR #13336 in flight).
- [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) — OpenAI-compatible images endpoint for `image_gen` (self-hosted image servers).
- [#12891](https://github.com/zeroclaw-labs/zeroclaw/issues/12891) — per-agent opt-out of automatic memory recall.
- [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) — opt-in masking of personal identity numbers in provider requests (privacy).
- [#13301](https://github.com/zeroclaw-labs/zeroclaw/issues/13301) — optional `objective` parameter for Keenable search; [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268)/[#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) — memory consolidation controls/logging per WebSocket turn; [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) — IANA timezone for SOP cron triggers.

Longer-horizon themes: scoped-secret credential UX (#12373), Wazuh SIEM integration (#12447), persistent session prompt attachments (#10407), dashboard plan-event rendering (#9336).

## 7. User Feedback Summary

- **Trust gap in safety controls** is the loudest signal: #9390 and #13331 describe documented security controls (estop, OTP gating, command blocking) that do not actually act — users are auditing code against docs and finding divergence. This is the most reputation-sensitive feedback in the queue.
- **Credential exposure anxiety:** both #12143 (MCP env inheritance) and #12373 (write-only credential management) come from operators who want agents to *use* secrets without ever *seeing* them.
- **Operational friction:** alias/URI probe mismatch (#13361), release-pipeline fragility (#13332, #13333), and memory recall slot contention (#13182) are small but confidence-eroding papercuts for daily users.
- **Contributor experience:** tracker #12697 (crate splitting) and assignment-permission friction noted in #12518 suggest infrastructure-level contributor ergonomics work is due.
- Satisfaction signals are implicit but positive: 533 commits/77 contributors in one release cycle and steady RFC-quality issue authoring indicate a healthy engaged community.

## 8. Backlog Watch

- **[#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)** (open since 2026-07-26, P1) — emergency stop unenforced; partially addressed by #12797 but the contract remains incomplete pending RFC #9802.
- **[#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)** (since 2026-08-07, `status:blocked`) — RFC for complete estop enforcement (in-flight cancellation + network-kill/domain-block at egress). Needs unblocking decision.
- **[#9827](https://github.com/zeroclaw-labs/zeroclaw/pull/9827)** (since 2026-08-07, risk:high) — shell children escaping validated confinement; long-lived security PR awaiting maintainer review.
- **[#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)** (since 2026-08-27, XL) — persistent session prompt attachments; large feature PR with no comments, at risk of bit-rot.
- **[#11187](https://github.com/zeroclaw-labs/zeroclaw/pull/11187)** (since 2026-09-26, XL, `needs-author-action`) — DefaultCapabilities composition; stacked and repeatedly refreshed, needs author follow-up.
- **[#11388](https://github.com/zeroclaw-labs/zeroclaw/pull/11388)** (since 2026-10-01, XL) — mask credentials embedded in configured URLs; directly relevant to the credential-security theme and still unmerged.
- **[#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)** — chrono/chrono-tz replacement tracking; no owner assigned and RUSTSEC advisories remain open.

**Bottom line:** ZeroClaw's contribution funnel is healthy, but the merge/review funnel and the safety-enforcement debt (estop, OTP gating, sandbox escapes, MCP credentials) are the two constraints that will determine whether v1.0.0 lands on the schedule set out in #12712.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*