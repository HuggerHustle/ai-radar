# OpenClaw Ecosystem Digest 2026-12-21

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-21 00:21 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-21

## 1. Today's Overview

OpenClaw remains in a high-velocity maintenance phase, with 500 issues and 500 PRs updated in the last 24 hours and no new releases cut. The active/closed issue split (280 open vs. 220 closed) and PR split (281 open vs. 219 merged/closed) indicate healthy throughput but a persistent queue of work in flight. The dominant theme across the day's activity is **resource pressure on constrained hosts** (memory, heap growth, worker isolates) and **prompt-cache/session-state correctness**, alongside a steady stream of Windows/macOS update and uninstall reliability bugs. No release blockers were declared today, but several P1 items (subagent spawn failure, WhatsApp backfill, Talk Mode audio) continue to age without merged fixes. Overall assessment: **stable but strained** — the project is closing issues at a good clip, yet long-lived P1/P2 regressions are accumulating maintainer-review debt.

## 2. Releases

No new releases were published in the last 24 hours. The release index remains at 2026.12.16, with release notes for 2026.12.17 still pending in an open PR (#228272).

## 3. Project Progress

**Merged/Closed PRs (219 total):** Notable closures today include:
- **#204591 [CLOSED]** — `fix(sessions): match retried attachments by content instead of file path` (P1). Fixes redelivered photos being rejected after a failed transcript write.
- **#229091 [CLOSED]** — `perf(ui): skip chip resolution when revealing the full roster` (P3), a small sidebar performance win.

**Closed Issues (220 total):** Several long-running items were resolved:
- **#169844 [CLOSED]** — Windows Control UI Gateway update hang at "Activating" (P0, crash-loop).
- **#138409 [CLOSED]** — Gateway active-work drain deadlock during plugin updates (P0, message-loss).
- **#140085 [CLOSED]** — `ask_user` tool never delivering to Telegram, hanging sessions indefinitely (P0).
- **#225101 [CLOSED]** — Claude CLI pre-tool notes saved as answers.
- **#199697 [CLOSED]** — macOS uninstall cleanup stalling on 8.29M+ Finder items.

**Advancing work (open, ready for maintainer look):** A cluster of `roboclaw-bot` PRs addressing UX friction are queued: #229095 (approval history retry), #228866 (Gateway stall on settings reads), #229092 (Settings scroll/Lobsterdex), #229096 (duplicate-name role assignment), #229093 (Raw editor layout), #229104 (model switch state), #229105 (Doctor header-identity notices).

## 4. Community Hot Topics

Most-commented items in the last 24h:

1. **#192547 [OPEN] — Reduce Gateway startup memory on constrained ARM64 hosts** (36 comments, P2, impact:crash-loop)
   https://github.com/openclaw/openclaw/issues/192547
   *Underlying need:* Self-hosters on 1 GiB ARM64 boxes want a Gateway that survives its first real model response, not just boot.

2. **#185111 [OPEN] — Large-session context reads scan full transcript before applying model-context limits** (35 comments, P1, 🦞 diamond lobster)
   https://github.com/openclaw/openclaw/issues/185111
   *Underlying need:* A 231k-event Telegram session takes 19–25s per context snapshot — users need bounded, incremental reads.

3. **#209231 [OPEN] — System prompt calls docs.openclaw.ai a mirror, but site serves `main`** (34 comments, P2, 🦞 diamond lobster)
   https://github.com/openclaw/openclaw/issues/209231
   *Underlying need:* Agents on a release read docs for settings their install rejects. Users want per-release docs or accurate prompt copy.

4. **#50093 [OPEN] — WhatsApp: Backfill missed messages after reconnection** (23 comments, P1, 🐚 platinum hermit)
   https://github.com/openclaw/openclaw/issues/50093
   *Underlying need:* Messages during 503 outages are silently lost — a message-integrity gap for monitored groups.

5. **#169844 [CLOSED] — Windows update hangs at "Activating"** (17 comments, P0)
   https://github.com/openclaw/openclaw/issues/169844
   *Underlying need:* Windows Scheduled Task updates need a robust activation path; closure is a meaningful stability win.

**Hot PR:** #228272 (docs: 2026.12.17 release notes, size XL) and #227655 (feat: native Mistral Vibe chat runtime, size XL) are the largest in-flight contributions.

## 5. Bugs & Stability

Ranked by severity (fix PR status noted):

| Severity | Issue | Status |
|---|---|---|
| **P0 (closed)** | #169844 Windows update hang at "Activating" | Closed today |
| **P0 (closed)** | #138409 Gateway drain deadlock on plugin updates | Closed today |
| **P0 (closed)** | #140085 `ask_user` never delivers to Telegram, session hangs | Closed today |
| **P1** | #185111 Large-session context reads scan full transcript (19–25s) | Open, no fix PR |
| **P1** | #50093 WhatsApp missed-message backfill | Open, needs product decision |
| **P1** | #159858 Idle worker isolates hold ~650 MB heap | Open, needs product decision |
| **P1** | #218558 Subagent spawn from incognito session dies at storage admission | Open, linked PR open |
| **P1** | #153044 macOS Talk Mode only one turn per launch | Open, needs live repro |
| **P2** | #196505 Memory index aborts with "worker task capacity reached" | Open, needs info |
| **P2** | #198373 prompt-cache history rewritten, cache read ~1% (OpenAI-compatible) | Open, needs info |
| **P2** | #199617 Windows update fails Scheduled Task validation | Closed today |
| **P2** | #198634 Provider request array not append-only (diverges 25–38% of turns) | Open, needs live repro |

**Regression watch:** #198373 (prompt-cache collapse) and #218558 (subagent spawn regression on 2026.12.3/12.8) are the most concerning open regressions. #196505 (memory index never completes on ~864 MiB corpus) has a clear repro but no fix.

## 6. Feature Requests & Roadmap Signals

High-signal requests active today:

- **#116052 — MCP OAuth pre-registered clients (authorization_code)** (12 comments, 3 👍, 🦞 diamond lobster). Needed for vendors without Dynamic Client Registration. Strong candidate for near-term work given enterprise relevance.
- **#72591 — Per-agent MCP server scoping** (8 comments, 1 👍, 🦞 diamond lobster). 12 agents × 10 MCP servers = 120 spawned processes. Process-explosion fix likely prioritized alongside memory-pressure issues.
- **#137110 — Telegram `sendDice` support** (15 comments, P3). Small, self-contained, linked PR open.
- **#167341 — Operator-overridable copy for classified model-request failures** (13 comments, 🦞 diamond lobster). i18n/ops customization.
- **#159858 / #159373 — Idle worker memory release & main-thread heap growth** (P1, crash-loop). These are as much roadmap as bug — likely to drive an "idle reclamation" feature.
- **#194186 — Asterisk provider for Voice Call plugin** (6 comments). Awaiting maintainer decision before PR.

**Prediction:** The next version is most likely to ship: (a) memory/heap reclamation controls for constrained hosts, (b) per-agent MCP scoping, and (c) the Mistral Vibe runtime (#227655) if it clears review. MCP OAuth pre-registration is a plausible follow-on given its security-review label.

## 7. User Feedback Summary

**Pain points dominating feedback:**

- **Constrained-host viability:** Multiple users (#192547, #159858, #159373) report Gateways that boot fine but OOM or require restarts every 12–15h. This is the single loudest theme — self-hosters on ARM64/Raspberry Pi/Home Assistant OS (#200692) feel the product is not yet dependable on small hardware.
- **Update/uninstall reliability on Windows & macOS:** #169844 (closed), #199617, #200610 (MAX_PATH deletion failure), #199697 (8.29M Finder items on macOS). Users describe update and uninstall as the most fragile surfaces.
- **Message integrity:** #50093 (WhatsApp missed messages) and #198388 (WebChat threadId inheritance failure) — silent message loss erodes trust in monitoring/automation use cases.
- **Prompt-cache cost/latency:** #198373, #155868, #198634 — users on OpenAI-compatible routes see cache hit rates collapse to ~1%, directly impacting cost and latency.
- **Docs/install mismatch:** #209231, #228483, #228500 — agents and sandboxed agents cannot read the docs of the release they run; users are filing three related issues, indicating a systemic docs-packaging problem.

**Satisfaction signals:** Several P0 items closed today (#169844, #138409, #140085) drew no negative follow-up, and a batch of polished UX PRs from `roboclaw-bot` suggests responsive maintainership on friction items.

## 8. Backlog Watch

Long-unanswered or aging items needing maintainer attention:

- **#50093 [OPEN since 2026-03-19] — WhatsApp backfill missed messages** (P1, 23 comments, 1 👍, `needs-product-decision`). Nine months old; message-loss severity warrants a decision.
- **#72591 [OPEN since 2026-04-27] — Per-agent MCP server scoping** (8 comments, `dedupe:parent`, `needs-product-decision`). Process-explosion problem with no resolution path.
- **#116052 [OPEN since 2026-07-29] — MCP OAuth pre-registered clients** (12 comments, 3 👍, `needs-security-review`). High-value enterprise feature stalled on review.
- **#130251 [OPEN since 2026-08-26] — `allow-always` argv/file-snapshot-bound re-prompting** (6 comments, `needs-security-review`). Security/UX tension on exec approvals.
- **#137110 [OPEN since 2026-09-03] — Telegram `sendDice`** (15 comments, `linked-pr-open`). Small feature with an open PR awaiting maintainer review.
- **#159858 [OPEN since 2026-09-27] — Idle worker memory release** (P1, 11 comments, `needs-product-decision`). Directly tied to the top community pain point.
- **#153044 [OPEN since 2026-09-19] — macOS Talk Mode one-turn bug** (P1, `needs-live-repro`). A core desktop feature broken per launch; needs a maintainer with macOS hardware.
- **#165532 [OPEN since 2026-10-05] — net-policy credential query-param matching** (P2, `security-review-required`, rebased 2026-12-20). Security-sensitive PR awaiting review.

**Maintainer-debt flag:** A significant share of the top-commented issues carry `clawsweeper:needs-maintainer-review` or `needs-product-decision` — the project's bottleneck appears to be **decision-making capacity, not contributor supply**. Clearing a handful of these (especially #50093, #72591, #159858, #116052) would unblock meaningful roadmap progress.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — AI Agent / Personal Assistant Open-Source Ecosystem
**Date:** 2026-12-21
**Scope:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape on 2026-12-21 is characterized by **high-velocity maintenance rather than feature launches**, with four of five tracked projects shipping no new releases today. The dominant engineering themes are **resource efficiency on constrained hosts**, **memory & context correctness**, **credential scoping/security hardening**, and **session-state reliability across desktop, mobile, and messaging channels**. The ecosystem has clearly bifurcated into a **mature reference implementation** (OpenClaw) with a large, strained maintainer queue, and a **second tier of fast-iterating challengers** (Hermes, ZeroClaw, QwenPaw) competing on polished UX, plugin extensibility, and self-hosted ergonomics. ZeroClaw's credential-scoping RFC (#12422, 29 comments) and OpenClaw's constrained-host memory issues (#192547, #185111) are the two strongest signals that the community has moved from "can it run?" to "can it be trusted and operated affordably?", with security-model overhauls and heap reclamation becoming the gate for enterprise and self-hoster adoption alike.

---

## 2. Activity Comparison

| Project | Issues (updated/24h) | PRs (updated/24h) | Merged/Closed | Release Status | Health Score | Primary Constraint |
|---|---|---|---|---|---|---|
| **OpenClaw** | ~500 | ~500 | 219 closed / merged | Stable @ 2026.12.16; 12.17 notes pending | **8.5 / 10** — Stable but strained | Maintainer **decision** bandwidth (P1 product/security decisions aging) |
| **Hermes Agent** | ~50 | ~50 | 7 merged/closed | **3 releases**: v1.0.8 stable + 2 canaries | **8.0 / 10** — Strong throughput, design debt | Desktop-redesign session/state regression backlog |
| **ZeroClaw** | 33 | 50 | 18 issues, 3 PRs | None (v0.9.1 pending, PR #10600) | **7.5 / 10** — Hardening, review bottleneck | PR review bandwidth (47 open : 3 merged) |
| **QwenPaw** | 13 | 9 | 0 (1 PR closed **unmerged**) | None (v2.3.2b1 pre-release) | **6.5 / 10** — Reactive, weak merge throughput | Merge throughput + contributor bus factor |
| **IronClaw** | 0 | 0 | 0 | None | **N/A** — Dormant | No activity in 24h |

**Reading the table:**
- **OpenClaw** leads in absolute throughput by ~10× but its ratio of open-to-merged PRs (281:219) and the count of `needs-product-decision` tags indicate **decision latency**, not contributor supply, is the bottleneck.
- **Hermes** is the only project with an **active release cadence** (3 in 24h), backed by a maintainer personally authoring both the redesign tracker and fix PRs.
- **ZeroClaw**'s 47:3 open-to-merged ratio is the **most imbalanced** in the set — the strongest evidence of a review-queue drain requirement before the next release.
- **QwenPaw**'s zero merged PRs today, combined with a 4-month contribution closed unmerged, is the weakest merge signal; the Jack4A concentration (5 PRs in one day) raises a bus-factor concern.
- **IronClaw** is dormant and cannot be scored on today's data.

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Scale of community:** OpenClaw's ~1,000 combined issue+PR updates in 24h dwarf the peers (Hermes ~100, ZeroClaw ~83, QwenPaw ~22). This is a 10–45× activity multiplier, indicating it is the de facto reference implementation and the gravitational center for contributors.
- **Breadth of channel integrations:** Windows/macOS update paths, WhatsApp backfill, Telegram delivery, WebChat, plugin updates — the surface area under active maintenance is unmatched.
- **Maturity of infrastructure:** Native Mistral Vibe runtime (#227655), MCP OAuth pre-registration (#116052), and per-agent MCP scoping (#72591) show OpenClaw is tackling **enterprise/security-adjacent** integrations the peers have not reached.

**Technical approach differences:**
- OpenClaw's architecture is **plugin-and-channel-centric**, with Gateway/worker-isolate separation and a distinctive concern with **heap/idle-worker reclamation** (#159858, ~650 MB idle heap) — a large-process model. Hermes and QwenPaw use lighter **per-session shells**; ZeroClaw emphasizes a **self-modifying agent** design (workspace file history, #3672).
- OpenClaw's **prompt-cache correctness** focus (#198373, #198634) reflects a heavier reliance on OpenAI-compatible routing where cache-hit rates directly affect cost.

**Community size comparison:**
OpenClaw functions as the ecosystem's **upstream reference**, while Hermes and ZeroClaw behave like **opinionated derivatives** targeting polish and credential-safety respectively. QwenPaw targets the agent-framework/IM channel niche and is the smallest active participant.

---

## 4. Shared Technical Focus Areas

Five requirements recur across multiple projects, indicating **ecosystem-level gaps** rather than single-project bugs:

| Cross-Cutting Need | Projects | Specific Evidence |
|---|---|---|
| **Memory / context correctness & aging** | OpenClaw, QwenPaw, ZeroClaw | OpenClaw large-session context reads (#185111, 19–25s), memory index abort (#196505); QwenPaw reference-counted archival (#8882), "Never forgets" credibility gap; ZeroClaw `memory list` shows `data_dir` not workspace memory (#13390) |
| **Resource pressure on constrained hosts** | OpenClaw, Hermes, QwenPaw | OpenClaw ARM64 Gateway OOM (#192547), ~650 MB idle heap (#159858); Hermes Pi 3B+ `--tui` OOM (#41354); QwenPaw startup/import perf (#8804) |
| **Credential scoping / secret non-disclosure** | ZeroClaw, Hermes, QwenPaw | ZeroClaw RFC #12422 (29 comments) + write-only WebUI #12373; Hermes macOS borrowed Claude Code login friction (#173804); QwenPaw stale model override bricking (#9377) |
| **Session/state self-healing** | OpenClaw, Hermes, QwenPaw, ZeroClaw | OpenClaw prompt-cache history rewritten (#198373); Hermes Desktop duplicate-tab/session-state regressions (#173782, #173560); QwenPaw stale override (#9377); ZeroClaw hot-reload `data_dir` drop (#13540) |
| **Channel / messaging reliability (silent loss)** | OpenClaw, Hermes, ZeroClaw, QwenPaw | OpenClaw WhatsApp backfill (#50093), WebChat threadId (#198388); Hermes Telegram Topics approval buttons (#167987); ZeroClaw Telegram blackhole wedge (#11608, closed), WeChat heartbeat leak (#13521), false-delivery (#13493); QwenPaw WeChat tight-loop (#9368) |
| **Update / install / uninstall robustness** | OpenClaw, QwenPaw | OpenClaw Windows/macOS update hang, MAX_PATH, 8.29M Finder items; QwenPaw pip <26.2.2 prerequisite (#9379), exFAT SQLite (#9383), Docker 401 (#9390) |

**Key insight:** **Messaging-channel reliability** and **session-state self-healing** are the two most universal pain points — every active project has at least one open issue in each category. **Credential non-disclosure** is emerging as the next frontier, currently led by ZeroClaw but implied by Hermes' Apple Keychain constraints.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **Feature focus** | Breadth: channels, MCP, releases, desktop | **UX polish + Desktop redesign + voice mode** | **Credential scoping + self-modifying agent + ACP/OIDC** | **Agent framework + IM channels (WeChat/Telegram) + memory** |
| **Target users** | Self-hosters (incl. constrained ARM64), enterprise MCP users | Power users, mobile (iOS/Desktop), live-voice users | Security-conscious operators, multi-agent deployments | IM-centric users, mobile (PawApp), agent-framework developers |
| **Architecture** | Gateway + worker isolates, plugin/channel-centric, heavy process model | Desktop shell + gateway, canary release pipeline, monolithic patch releases | Gateway + RPC + ACP webchat, OIDC/principal scoping, self-modifying workspace | Hub/runtime boundary tokens, Creator plugin, Docker runtimes |
| **Release cadence** | Low (release index 12.16, 12.17 pending) | **High** (3 in 24h) | Pending v0.9.1 | Pending v2.3.2 patch |
| **Contributor model** | Large, distributed (`roboclaw-bot` + community) | **Maintainer-led** (teknium1 authors tracker + fixes) | Distributed with heavy PR queue | **Concentrated** (Jack4A authored 5 PRs in one day) |
| **Distinctive bet** | MCP enterprise integration | Desktop-first UX + voice | Capability delegation without secret disclosure | Memory aging + IM channel sessions |

**Notable contrast:** OpenClaw optimizes for **integration surface area**; Hermes for **end-user polish and release velocity**; ZeroClaw for **security-model rigor**; QwenPaw for **IM-native workflows**. None currently overlaps completely — the ecosystem is **complementary rather than head-to-head**, though all four are converging on memory, channel reliability, and credential safety.

---

## 6. Community Momentum & Maturity

**Activity tiers (by 24h combined issue+PR updates):**
- **Tier 1 — Reference (OpenClaw):** ~1,000 updates. Highest absolute velocity, but appears **stabilizing under load**: closing long-lived P0s (#169844, #138409, #140085) while P1s accumulate decision debt. Maturity is high; the risk is *decision throughput*, not code quality.
- **Tier 2 — Rapidly iterating (Hermes, ZeroClaw):** ~100 and ~83 updates respectively. Both in **active hardening phases** (Hermes: Desktop redesign fallout; ZeroClaw: credential-model overhaul). Hermes shows the **healthiest release loop** (three releases, maintainer-authored fixes). ZeroClaw shows the **strongest security ambition** but the **worst merge ratio (47:3)**.
- **Tier 3 — Reactive maintenance (QwenPaw):** ~22 updates. Strong bug-to-fix responsiveness (4 of 7 bugs have companion PRs same-day), but **zero merges today** and a 4-month PR closed unmerged. Best described as **high-reactivity, low-merge-throughput**.
- **Tier 4 — Dormant (IronClaw):** No activity. Unscored.

**Momentum read:**
- **Rapidly iterating:** Hermes (releases + canaries), ZeroClaw (security features in flight: #12653 OIDC, #11286 pairing tokens).
- **Stabilizing:** OpenClaw (P0 closures, release-notes deferred) and QwenPaw (bug-fix batch, no feature merges).
- **At risk:** ZeroClaw (review bottleneck threatening velocity), QwenPaw (contributor concentration, merge stall).

---

## 7. Trend Signals (for AI Agent Developers)

Actionable trends extracted from cross-project community feedback:

1. **"Constrained-host viability" is the new adoption gate.** Multiple projects (OpenClaw #192547/#159858, Hermes #41354) show Gateways that boot but OOM within 12–15h. **Implication:** idle-worker reclamation, bounded context reads, and lazy imports are becoming table-stakes features, not optimizations. Worth designing into agent runtimes from day one.

2. **Credential non-disclosure is the next security frontier.** ZeroClaw's RFC #12422 (the most-commented thread across the entire set) proposes **operator-authorized agent actions without disclosing the underlying secret** to the model or chat. **Implication:** "capability delegation" / scoped secret references are likely to emerge as a standard pattern; developers should architect credential access as a **separate authority layer**, not inline prompt context.

3. **Memory must age, not just accumulate.** QwenPaw's #8882 (reference-counted archival) directly contradicts the "Never forgets" promise that users report failing in both directions. **Implication:** TTL/decay/reference-counting on distilled memory is a likely roadmap item across projects; hard-delete vs. immortal is a false dichotomy.

4. **Silent message loss erodes trust disproportionately.** WhatsApp backfill (#50093), Telegram Topics approvals (#167987), ZeroClaw false-delivery (#13493) — users consistently describe these as **trust-critical**, not merely functional. **Implication:** delivery acknowledgement and backfill semantics deserve first-class treatment in channel plugins.

5. **Prompt-cache correctness is a cost/latency lever.** OpenClaw's #198373 (cache read ~1%, history rewritten) and #198634 (non-append-only provider requests) show that **small correctness regressions in context assembly** have outsized cost/latency impact on OpenAI-compatible routes. **Implication:** append-only, cache-stable context construction should be a runtime invariant, not an optimization.

6. **Docs must match the running release.** OpenClaw's #209231 (+ two related issues, filed same day) shows agents and sandboxed agents reading docs for settings their install rejects. **Implication:** per-release docs packaging is becoming a systemic requirement as agents self-configure from documentation.

7. **Desktop/mobile polish is a competitive differentiator.** Hermes' redesign tracker dominates its community; iOS "New activity" preview bug (#173687) and macOS credential UX (#173804) show users judge assistants heavily on **shell polish**, not model capability. **Implication:** for consumer-facing assistants, session-state consistency across shells is as important as inference quality.

8. **Plugin/observability hooks are forming genuine ecosystems.** Hermes' `pre_compression` hook (#93389), ZeroClaw's workspace change history (#3672), and out-of-tree providers (Hermes websockify screen provider #173814) signal that **extension APIs are the next retention battleground** — the project that ships a stable, documented hook surface first will attract third-party integrations.

**Bottom line for decision-makers:** The ecosystem has moved past "does it run?" into **operational trust** — memory that ages correctly, secrets that never leak to the model, channels that never silently drop, and hosts that survive sustained load. Prioritize these four axes in any new agent runtime; they are where community pain, feature requests, and cross-project convergence all point in late 2026.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-21
**Repository:** [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high sustained activity** with 50 issues and 50 PRs updated in the last 24h, plus three releases (a stable `v1.0.8` patch and two canaries). The project is currently dominated by the **Desktop redesign fallout**: the tracker issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) remains the single hottest thread (23 comments), and a large share of today's new bugs are Desktop/session-state regressions. The merge pipeline is healthy — 7 PRs were merged/closed today, including a long-standing gateway `--replace` SIGKILL bug and several CI-reviewed Desktop fixes carrying the maintainer's `teknium1` handle. Notably, many new bug reports arrive *with* companion fix PRs already open (e.g., Files-tree ownership, Bot Chat recovery), suggesting a mature triage-to-patch loop. Overall health is strong on throughput, but **quality debt from the default-shell migration** is the dominant risk theme.

---

## 2. Releases

### v1.0.8 (stable) — released 2026-12-19
- **Scope:** Patch release rolling up **416 PRs** merged since v1.0.7 across CLI, Desktop apps, Microsoft Store, Docker, and Hermes Cloud.
- **Notes:** Full curated notes are deferred to **v1.1.0**. The release body includes a `HERMES_BUILDS_TABLE` placeholder and Desktop download table (macOS Apple Silicon DMG, etc.).
- **Breaking changes / migration notes:** None stated. Given the volume (416 PRs) and the ongoing Desktop redesign, users on `v1.0.x` should expect behavioral changes in Desktop shell/sessions; the redesign tracker explicitly notes the new interface became default in [#152168](https://github.com/NousResearch/hermes-agent/issues/152168).

### canary.20261220T080916Z-v1.0.8 — 2026-12-20
Canary build published ~08:09 UTC; includes Desktop download matrix.

### canary.20261220T064359Z-v1.0.7 — 2026-12-20
Canary on the v1.0.7 base (~06:43 UTC). Two canaries within ~2 hours indicate active stabilization on the `v1.0.8` line.

**Assessment:** Release cadence is aggressive and healthy; the deferral of curated notes to v1.1.0 implies v1.1.0 is the intended "story" release for the Desktop redesign era.

---

## 3. Project Progress (Merged/Closed Today)

**7 PRs merged/closed** and **6 issues closed**. Highlights:

| Item | Type | Status | Notes |
|---|---|---|---|
| [#142254](https://github.com/NousResearch/hermes-agent/issues/142254) | Bug (P2) | **CLOSED** | Desktop re-ensured a gracefully-draining gateway via `gateway run --replace` (SIGKILL), amputating in-flight turns. Long-standing since Oct 20 — meaningful stability win. |
| [#171068](https://github.com/NousResearch/hermes-agent/issues/171068) | Bug (P2) | **CLOSED** | `kanban.db` timestamps stored exactly 3600s (1h) behind real epoch while `worker_started_at` was correct — timezone handling defect. |
| [#173795](https://github.com/NousResearch/hermes-agent/issues/173795) | Bug (P2) | **CLOSED** | iOS Mobile: "New Project" sheet silently dismissed without creating/selecting a project. |
| [#173562](https://github.com/NousResearch/hermes-agent/issues/173562) | Bug (P2) | **CLOSED** | Desktop Agents sidebar hid named Hermes Cloud bots after restart until window refocus. |
| [#170034](https://github.com/NousResearch/hermes-agent/pull/170034) | Fix PR | **CLOSED** | Closed remaining review findings from #160180: reconnect build ignoring config, removed-bot ownership, boot baseline. |
| [#169044](https://github.com/NousResearch/hermes-agent/pull/169044) | Fix PR (CI-reviewed) | **CLOSED** | GPT-Live voice monologue at call start was answered as if the user spoke it; now only genuine user speech is forwarded. |

**Direction:** The merged set skews toward **session-state correctness** (gateway handoff, cloud-bot visibility, Kanban timekeeping) and **voice-mode hygiene** — consistent with the Desktop redesign hardening phase.

---

## 4. Community Hot Topics

1. **[#163051 — Desktop redesign tracker: bugs, UX problems and regressions since #152168](https://github.com/NousResearch/hermes-agent/issues/163051)** — 23 comments, 4 👍
   *Need:* Users need a single source of truth for post-redesign breakage; every row is validated against current `main` before listing, and rows move to "Resolved" only when the fix lands. This is the community's pressure-release valve for the default-shell switch.

2. **[#112639 — RFC: script-speed computer use via semantic state, runahead execution, and autoresearch](https://github.com/NousResearch/hermes-agent/issues/112639)** — 18 comments
   *Need:* Power users want computer-use to feel like a compiled script once intent is understood — no component idle unless causally required. Long-running architectural RFC; signals appetite for a step-change in agent latency/autonomy.

3. **[#154823 — `drive_preview` always refuses on multiplexed local profile / tiled layout](https://github.com/NousResearch/hermes-agent/issues/154823)** — 10 comments
   *Need:* Browser-action bridge (`drive_preview` / `preview.act`) rejects actions it should accept when multiple sessions exist; read works, act doesn't. Multi-session workflows are being blocked.

4. **[#173421 — fix: keep rolled-back skill edits out of history and patch counts](https://github.com/NousResearch/hermes-agent/pull/173421)** — pre-merge, `ci-reviewed`
   *Need:* Skill-edit ledger integrity; a retried/rolled-back edit was double-counted. Trust in the skills audit trail.

5. **[#159813 — Desktop terminal: ⌘/Ctrl-click a file path to open it](https://github.com/NousResearch/hermes-agent/pull/159813)** — `ci-reviewed`
   *Need:* Terminal ergonomics — make compiler errors/tracebacks/`git status` paths clickable into the preview pane.

**Analysis:** The community's center of gravity is **(a) Desktop redesign regressions, (b) multi-session/browser-action reliability, and (c) agent latency architecture**. The maintainer (`teknium1`) personally authors both the tracker and many fix PRs, indicating tight feedback coupling.

---

## 5. Bugs & Stability (Ranked by Severity)

### P2 — High Priority / Data or Workflow Impact

| Issue | Summary | Fix PR? |
|---|---|---|
| [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) | `drive_preview` deterministically refuses in multiplexed local profiles ("only takes actions in the session the user is looking at"), while read works | No public fix yet |
| [#159167](https://github.com/NousResearch/hermes-agent/issues/159167) | Gateway rebuilds cached `AIAgent` every turn for `key_cmd` providers (cache signature hashes `repr` of `CommandTokenSource`) — perf regression | No |
| [#173097](https://github.com/NousResearch/hermes-agent/issues/173097) | Aux thinking-off (`reasoning_effort: "none"`) dies on HTTP 500 from llama.cpp Jinja chat template; reasoning floor never fires | No |
| [#173635](https://github.com/NousResearch/hermes-agent/issues/173635) | ACP `set_config_option(edit_approval_policy)` refused for CLI-created sessions opened via `session/load`; surfaced as `-32603 Internal error` | No |
| [#173687](https://github.com/NousResearch/hermes-agent/issues/173687) | iOS: replies show "New activity" even when unlocked (privacy/preview delivery bug, App Store build) | No |
| [#173782](https://github.com/NousResearch/hermes-agent/issues/173782) | Desktop sidebar "+" / `startSessionInWorkspace` create duplicate blank tabs instead of reusing untouched draft | No |
| [#173560](https://github.com/NousResearch/hermes-agent/issues/173560) | Desktop Delete clears pending pin edit for same lineage root in another profile | No |
| [#173804](https://github.com/NousResearch/hermes-agent/issues/173804) | macOS: Desktop demands API key when it cannot safely renew a borrowed **Claude Code subscription** login (Keychain constraint) | No |
| [#173825](https://github.com/NousResearch/hermes-agent/issues/173825) | Windows Desktop SSH runs probe twice on failure, losing first auth diagnostic | No |
| [#151683](https://github.com/NousResearch/hermes-agent/issues/151683) / [#173812](https://github.com/NousResearch/hermes-agent/issues/173812) | Desktop auto-speak / Grok live voices replies **twice** (interim + final segments, or status + result lines) | Voice-mode active area; CDN fix [#169044](https://github.com/NousResearch/hermes-agent/pull/169044) closed today addresses related class |
| [#173776](https://github.com/NousResearch/hermes-agent/issues/173776) | `::preview` falls back to file card outside projects (primary view cwd ignores stored session cwd) | Companion PR open: [#173865](https://github.com/NousResearch/hermes-agent/pull/173865) |
| [#173778](https://github.com/NousResearch/hermes-agent/issues/173778) | Desktop 1.0.8 ignores `hideAgentSettings: true` on plugin settings pages | No |

### P2 — With Companion Fix PRs (healthy loop)
- [#173748 — Bot Chat won't open after settings update stalls](https://github.com/NousResearch/hermes-agent/pull/173748) — fix PR open (gateway recovers saved settings without restart).
- [#170900 — Telegram cron reuses dead origin topic forever](https://github.com/NousResearch/hermes-agent/pull/170900) — fix open.
- [#170910 — Secrets `command` helper latching `_APPLIED_HOMES` despite applying nothing](https://github.com/NousResearch/hermes-agent/pull/170910) — fix open.
- [#115369 — CLIProxy/xAI 503 `auth_unavailable` misclassified as overload](https://github.com/NousResearch/hermes-agent/pull/115369) — fix open (marked `duplicate`).

### P3 / Other
- [#41354](https://github.com/NousResearch/hermes-agent/issues/41354) — `hermes dashboard --tui` OOMs on Raspberry Pi 3B+ (`JavaScript heap out of memory`).
- [#164734](https://github.com/NousResearch/hermes-agent/issues/164734) — **Hermes Mobile beta (build 51)** freezes on iPad Pro 12.9" (5th gen); watchdog kill `0x8BADF00D`, main thread stuck in SwiftUI updates.
- [#167987](https://github.com/NousResearch/hermes-agent/issues/167987) — Telegram exec-approval buttons never resolve in Topics DMs; "already resolved" toast and no logging.
- [#173816](https://github.com/NousResearch/hermes-agent/issues/173816) — Live-voice prompt boundary (`live-voice-prompt.ts`) recognizes only English questions/greetings — i18n regression.

**Stability verdict:** No P0/P1 crashes reported today. The risk concentration is **Desktop session/state consistency**, **voice-mode duplication**, and **local-model/AUX edge cases** (llama.cpp `none` reasoning). The volume of P2s opened *with* matching patches suggests the team is keeping pace, but the backlog of unpatched P2s (browser-action drive, ACP config, iOS preview, gateway cache) warrants monitoring.

---

## 6. Feature Requests & Roadmap Signals

| Issue/PR | Signal | Likelihood for v1.1.x |
|---|---|---|
| [#93389 — Add `pre_compression` hook at context-compression boundary](https://github.com/NousResearch/hermes-agent/issues/93389) | Plugin ecosystem wants to journal/observe sessions before compaction discards context. Marked `sweeper:risk-session-state`. | Medium — plugin API expansion pairs well with a "notes" release |
| [#112639 — Script-speed computer use RFC](https://github.com/NousResearch/hermes-agent/issues/112639) | Run-ahead execution + semantic state; ambitious performance architecture | Long-horizon; expect design responses, not shipping |
| [#136691 — pdf skill: optional `col_widths` for tables](https://github.com/NousResearch/hermes-agent/issues/136691) | Low-risk quality-of-life in skills; reportlab auto-widths split evenly, breaking invoices | High — small, isolated |
| [#173210 — Gateway-side embedded tailnet node (tsnet) for remote access](https://github.com/NousResearch/hermes-agent/issues/173210) | Self-hosters blocked by corporate VPNs owning the network; wants userspace Tailscale | Medium-high — strong self-hosting narrative fit |
| [#173814 — Select an additional Bot Screen without replacing managed desktop](https://github.com/NousResearch/hermes-agent/issues/173814) | Multi-display within one profile (remote-browser login); user built a standalone websockify provider | Medium — references external proof-of-concept |
| [#166474 — Native video/YouTube/audio/PDF multimodal attachments + Settings UI](https://github.com/NousResearch/hermes-agent/pull/166474) | Large feature PR synced to `v1.0.4`; preserves #169673 invariants | Medium — cross-provider (Gemini) scope, needs review capacity |
| [#120431 — `/reasoning` via `chat_template_kwargs` for OVMS/vLLM/llama.cpp](https://github.com/NousResearch/hermes-agent/pull/120431) | Same theme as bug #173097 — local-model reasoning plumbing | Medium — directly relieves a P2 bug class |
| [#159813 — Desktop terminal ⌘-click file paths](https://github.com/NousResearch/hermes-agent/pull/159813) / [#136231 — opt-in composer spellcheck](https://github.com/NousResearch/hermes-agent/pull/136231) | Desktop polish backlog | Medium — both `ci-reviewed` or long-open |

**Prediction:** v1.1.0 will likely headline the **Desktop redesign completion + curated release notes**, with local-model reasoning plumbing (`chat_template_kwargs`) and small skills QoL fixes as garnish. The tsnet remote-access request is the most promising *new* roadmap candidate given the self-hosting audience.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Desktop redesign regressions dominate.** The tracker [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) exists precisely because users hit a wave of UX problems/regressions after the redesign became default on 2026-12-02.
- **Multi-session browser actions are unreliable** — [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) blocks users running multiplexed profiles/tiled layouts.
- **Voice mode repeats itself** — two concurrent threads ([#151683](https://github.com/NousResearch/hermes-agent/issues/151683), [#173812](https://github.com/NousResearch/hermes-agent/issues/173812)) on duplicate speech, plus the GPT-Live monologue fix today — a recurring trust issue when the agent "hears" things the user never said.
- **Credential UX friction on macOS** — [#173804](https://github.com/NousResearch/hermes-agent/issues/173804): cautious refusal to refresh a borrowed Claude Code login is correct behavior, but surfaces as "Anthropic rejected your API key," which confuses users.
- **English-only heuristics** in live-voice prompt detection ([#173816](https://github.com/NousResearch/hermes-agent/issues/173816)) frustrate non-English users.
- **Telegram Topics approval buttons** silently fail ([#167987](https://github.com/NousResearch/hermes-agent/issues/167987)) with zero logging — erodes confidence in approval flows.

**Positive signals / use cases:**
- Users are building **out-of-tree plugins and providers** ([#93389](https://github.com/NousResearch/hermes-agent/issues/93389) pre-compression hooks, [#173854](https://github.com/NousResearch/hermes-agent/pull/173854) `hermes-retry-guard`, [#173814](https://github.com/NousResearch/hermes-agent/issues/173814) community websockify screen provider) — a genuine ecosystem forming around the plugin/catalog API.
- Self-hosters want **robust remote access in constrained networks** ([#173210](https://github.com/NousResearch/hermes-agent/issues/173210)).
- Live-streaming and cron users push the **scheduler/telegram** surfaces ([#170900](https://github.com/NousResearch/hermes-agent/pull/170900)).

**Net satisfaction:** Mixed-to-positive. High engagement and community patch contributions offset frustration with Desktop regressions; the maintainer's visible authorship of both tracker and fixes is read as responsiveness.

---

## 8. Backlog Watch (Long-Unanswered, Needs Attention)

| Item | Age | Why it matters |
|---|---|---|
| [#112639 — Script-speed computer use RFC](https://github.com/NousResearch/hermes-agent/issues/112639) | ~3 months (opened 2026-09-16) | 18 comments, zero 👍-noise but deep architectural discussion; no visible maintainer disposition. High strategic value. |
| [#93389 — `pre_compression` hook](https://github.com/NousResearch/hermes-agent/issues/93389) | ~4 months (2026-08-24) | Tagged `sweeper:risk-session-state`; plugin API gap that blocks journaling/observability integrations. |
| [#74361 — Kanban block-recurrence breaker cannot

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-21

## 1. Today's Overview

QwenPaw shows **moderate-to-high activity** over the past 24 hours, with 13 issues and 9 PRs updated, though no new releases were published. The project is in an active maintenance and hardening phase: the bulk of today's changes are bug fixes targeting model-inheritance recovery, background fork cancellation, plugin installer prerequisites, and file-path encoding edge cases. Notably, contributor **Jack4A** authored five PRs in a single day, addressing multiple long-standing bugs. A healthy pattern emerges where nearly every bug filed today already has a corresponding fix PR — a strong signal of maintainer responsiveness. However, the absence of any merged/closed PR today (only one older PR #7054 was closed) suggests review throughput may be a bottleneck.

## 2. Releases

**No new releases in the last 24 hours.** The latest stable reference points in the issue tracker remain v2.3.1 and the v2.3.2b1 pre-release (source commit `b00e36b`). Users on 2.3.1 should be aware of several open bugs (#9377, #9368, #9289) that may be addressed in an upcoming 2.3.2 patch.

## 3. Project Progress

Only **one PR was closed** today, and it was **not merged**:

- **[PR #7054](https://github.com/agentscope-ai/QwenPaw/pull/7054)** `[CLOSED] feat(chrome): support remote bridge endpoint for LAN/network browsers` — Open since 2026-08-15 (~4 months), this first-time-contributor PR was closed without merging. It would have allowed the Chrome plugin to bind a browser on a different host than QwenPaw (non-loopback bridge endpoint). Its closure represents a **lost capability for LAN/multi-host setups**; contributors relying on remote browser binding have no replacement path noted.

No merges occurred, so **no features advanced and no fixes landed** in the codebase today.

## 4. Community Hot Topics

Ranked by comment volume:

1. **[Issue #8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)** — *Reference-counted archival for long-term memory* (7 comments, 0 👍, open since 2026-11-24)
   Proposes replacing deletion with reference-counted decay/TTL for distilled memory entries. Ties directly to the README's "Never forgets" promise being contradicted by user reports of the agent forgetting what matters while stale entries pile up (#7571). **Underlying need:** users want memory that *ages gracefully* rather than being either immortal or hard-deleted.

2. **[Issue #9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — *Stale session-level model override bricks conversation* (4 comments, open since 2026-12-19)
   A saved model slot in `chats.json` becomes a strict override; if the provider is later disabled/removed, the conversation bricks until manually reselected. **Fix PR exists:** [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) adds `/model inherit`. **Need:** self-healing session state, especially critical for IM channels where manual reselection isn't feasible.

3. **[Issue #9289](https://github.com/agentscope-ai/QwenPaw/issues/9289)** — *Uploads lose attachment path with `#`, `?`, `%20` in parent directory* (3 comments, open since 2026-12-15)
   **Fix PR exists:** [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381). Classic URL-encoding bug in the preview/chat path handling.

4. **[Issue #9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)** — *WeChat plugin tight-loop on session timeout* (2 comments, **1 👍** — the only reaction in today's dataset, open since 2026-12-19)
   `errcode=-14` causes ~25 req/s polling per instance, floods logs, and never triggers QR re-auth. **Need:** backoff + re-auth recovery in channel plugins.

5. **[Issue #9376](https://github.com/agentscope-ai/QwenPaw/issues/9376)** — *Decision model compaction never folds* (CLOSED, 2 comments since 2026-12-19)
   A well-documented investigation (3 experimental rounds with real evidence) showing ReMe's question phrasing causes the decision model to always answer "keep." Closed same-day — possibly deemed a ReMe-side issue rather than QwenPaw.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| **High** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | Stale model override bricks conversation; requires manual Console reselection | ✅ [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389) |
| **High** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | WeChat plugin tight-loop (~25 req/s), log flooding, no QR re-auth; affects two agents | ❌ |
| **High** | [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) | Hub Docker runtimes missing `QWENPAW_RUNTIME_API_URL` → HTTP 401 "Invalid runtime boundary token" on sub-agent invocation | ❌ |
| **Medium** | [#9289](https://github.com/agentscope-ai/QwenPaw/issues/9289) | Attachment path corrupted by `#`, `?`, `%20` in parent dirs → 404s / wrong paths | ✅ [#9381](https://github.com/agentscope-ai/QwenPaw/pull/9381) |
| **Medium** | [#9384](https://github.com/agentscope-ai/QwenPaw/issues/9384) | Background fork loses submission response on cancellation; HTTP 409 leaves rejected work pending | ✅ [#9386](https://github.com/agentscope-ai/QwenPaw/pull/9386) |
| **Medium** | [#9379](https://github.com/agentscope-ai/QwenPaw/issues/9379) | Source installs fail to install Creator when `pip < 26.2.2`; error message doesn't reveal the prerequisite | ✅ [#9380](https://github.com/agentscope-ai/QwenPaw/pull/9380) |
| **Low** | [#9383](https://github.com/agentscope-ai/QwenPaw/pull/9383) | SQLite `SQLITE_READONLY_DBMOVED` on exFAT (inode changes after first write) | ✅ (self, PR #9383) |

**Note:** Four of seven tracked bugs have fix PRs already open — an unusually strong fix-coverage ratio. The WeChat tight-loop (#9368) and Docker 401 (#9390) remain unaddressed and are the highest-risk open items.

## 6. Feature Requests & Roadmap Signals

1. **[Issue #9382](https://github.com/agentscope-ai/QwenPaw/issues/9382)** — *Skydive-inspired real-time Computer Use for Windows/macOS/Linux*: incremental actions, keyframe screen capture, on-screen annotations, streamed voice guidance. Opt-in mode. **Prediction:** substantial scope; likely post-2.4 feature if accepted.

2. **[Issue #8710](https://github.com/agentscope-ai/QwenPaw/issues/8710)** — *Per-conversation session binding for messaging channels* (`/chats`, `/switch`, real `/new` rotation). Open since 2026-11-13, still active. **Prediction:** high user value for multi-conversation IM workflows; candidate for near-term roadmap.

3. **[Issue #8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)** — *Reference-counted memory archival*: most-discussed feature request (7 comments). **Prediction:** likely to influence the next memory-architecture milestone.

4. **[Issue #9391](https://github.com/agentscope-ai/QwenPaw/issues/9391)** / **[Issue #9385](https://github.com/agentscope-ai/QwenPaw/issues/9385)** — Documentation contributions: a transaction-conformity shopping/booking example and a zero-auth Remote MCP example. Both are low-effort, high-adoption-friction-reduction asks. **Prediction:** fast to merge if maintainers respond.

## 7. User Feedback Summary

**Pain points observed:**
- **Memory credibility gap:** Users report the "Never forgets" promise is violated in both directions — forgetting important context *and* accumulating stale entries (#8882, referencing #7571).
- **Recovery friction:** Model/provider changes silently brick saved conversations, forcing Console intervention — especially painful in IM channels where there is no Console (#9377).
- **Channel reliability:** The WeChat plugin's tight-loop (#9368) is the only issue to receive a 👍 today, indicating a shared pain among channel-plugin users.
- **Deployment rough edges:** Docker Hub runtime 401s (#9390), exFAT SQLite failures (#9383), and missing pip prerequisites (#9379) suggest gaps in packaging/installation robustness for less-common environments.

**Satisfaction signals:** The rapid turnaround (same-day fix PRs for four bugs) likely reflects positively on maintainer responsiveness. The closure of #7054 without merge, however, may disappoint LAN/remote-browser users.

**Mobile UX:** Closed issue [#8745](https://github.com/agentscope-ai/QwenPaw/issues/8745) documented three PawApp problems (misleading session isolation UI, send errors, IME occlusion) — worth tracking whether fixes actually shipped.

## 8. Backlog Watch

Items needing maintainer attention:

1. **[PR #7054](https://github.com/agentscope-ai/QwenPaw/pull/7054)** — *Chrome remote bridge endpoint.* Open ~4 months, closed **without merge** on 2026-12-20. A first-time contributor's work was declined; the project should clarify whether remote-browser support is out of scope, or provide an alternative, to avoid discouraging contributors.
2. **[PR #8804](https://github.com/agentscope-ai/QwenPaw/pull/8804)** — *perf(startup): speed up first chat reply.* Open since 2026-11-18 (~5 weeks), size/L, lazy-imports Anthropic/Gemini/Playwright. Significant UX win awaiting review.
3. **[Issue #8710](https://github.com/agentscope-ai/QwenPaw/issues/8710)** — *Per-conversation session binding.* Open ~5 weeks with only 2 comments; a substantive feature request that may be stagnating.
4. **[Issue #9382](https://github.com/agentscope-ai/QwenPaw/issues/9382)** — *Real-time Computer Use.* New but large-scope; needs a maintainer triage decision (accept/defer/decline) to set expectations.
5. **Unassigned critical bugs without fix PRs:** [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) (WeChat tight-loop) and [#9390](https://github.com/agentscope-ai/QwenPaw/issues/9390) (Docker 401) — both High severity and currently orphaned.

---

**Health Assessment:** The project demonstrates strong reactive maintenance (rapid fix PRs, active triage) but weak merge throughput (zero merges today, a 4-month PR closed unmerged). The concentration of five PRs from a single contributor (Jack4A) in one day is both a strength (dedication) and a risk (bus factor). Priority for maintainers: land the pending fix PRs, resolve the two High-severity orphaned bugs, and provide closure/roadmap clarity on the Chrome remote-bridge and session-binding requests.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-21

## 1. Today's Overview

ZeroClaw shows **very high activity** across the board: 33 issues and 50 PRs were touched in the last 24 hours, with 18 issues closed and 3 PRs merged/closed. The project is in an active **hardening phase** — the bulk of closed issues today are bug fixes spanning cron scheduling, channel reliability, email HTML safety, and Windows-specific path handling. There is a strong, sustained push around **credential scoping and identity/access** (Issues #12422, #12373, #12707, PRs #11286, #9420, #12653), suggesting an ongoing security-model overhaul. Attrition on open PRs is notable: 47 open versus only 3 closed/merged, indicating a review bottleneck rather than a development bottleneck. No new releases landed today.

## 2. Releases

**None.** No new versions were published in the last 24 hours. The most recent referenced release in the data is `v0.9.0` (build `6c78ba5`), and one open PR (#10600) is tagged `release:v0.9.1`, implying the next patch release is pending.

## 3. Project Progress

Three PRs were merged/closed and 18 issues were resolved today. Highlights:

- **#13525 (CLOSED)** — `docs(runtime): record cron delivery exception` — Adds ADR-016 runtime exception record scoped to `src/cron/scheduler.rs` and cron tool modules. ([link](https://github.com/zeroclaw-labs/zeroclaw/pull/13525))
- **#11553 (CLOSED)** — Per-channel debounce for split inbound messages (Signal forwarded file + comment merging), accepted and closed. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11553))
- **#11703 (CLOSED)** — `perf(runtime)`: deferred tool activation no longer busts the prompt cache. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11703))
- **#10807 (CLOSED)** — MCP connection poisoning after a single failed recovery attempt — P1 workflow blocker resolved. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/10807))
- **#10876 (CLOSED)** — Gateway config writes to auth sections now reach the RPC authorization authority. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/10876))
- **#8800 (CLOSED)** — Windows zombie `LISTENING`/`CLOSE_WAIT` port binding bug resolved. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/8800))
- **#11608 (CLOSED)** — Telegram listener wedge on blackholed HTTP requests fixed. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11608))
- **#11991 (CLOSED)** — Outbound email HTML no longer renders raw markup / arbitrary image URLs. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11991))
- **#12124 (CLOSED)** — Windows `forbidden_paths` defaults hardened with `%APPDATA%\gnupg`, GitHub CLI, DPAPI, and browser profiles. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12124))

Feature work continuing in open PRs: ACP webchat cutover (#12654), OIDC auth + principal scoping for `/acp` (#12653), gateway pairing-token-to-roster binding (#11286), and cron conversation binding (#11441).

## 4. Community Hot Topics

The most-discussed items today cluster around **credential handling and identity**:

- **#12422 [OPEN, RFC]** — *Scoped use of operator-managed outbound credentials* — **29 comments**. This RFC is the single most active thread in the project. It proposes letting operators authorize agents to act against services **without disclosing the underlying credential** to the model, chat, skill text, or general-purpose tools. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)) — *Underlying need:* ZeroClaw's credential model still leaks secret material into prompt-visible contexts; operators want a strict "capability delegation" boundary.
- **#12373 [OPEN]** — *Write-only WebUI credential management and scoped secret references* — 8 comments. Explicitly blocked on the foundation of #12422; the development-dependency map (2026-12-20) shows the shared secret backend/catalog and scoped grants must land first. ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)) — *Underlying need:* web dashboard users need a safe way to enter secrets that the model can *use* but not *read*.
- **#11553 [CLOSED]** — Merging split inbound messages reliably (7 comments). ([link](https://github.com/zeroclaw-labs/zeroclaw/issues/11553))
- **#12181, #3672, #10969 (5 comments each)** — document upload, workspace history/audit, and cron jitter window respectively.

## 5. Bugs & Stability

Ranked by severity (S1 highest):

| Severity | Issue | Status | Fix PR? |
|---|---|---|---|
| S1 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) MCP connection poisoned by one failed recovery | **CLOSED today** | Merged |
| S1 | [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) Telegram listener wedges forever on blackholed request | **CLOSED today** | Merged |
| S2 | [#13540](https://github.com/zeroclaw-labs/zeroclaw/issues/13540) Channel hot reload drops resolved `data_dir` | OPEN (filed 2026-12-21) | **PR [#13542](https://github.com/zeroclaw-labs/zeroclaw/pull/13542) open** |
| S2 | [#13521](https://github.com/zeroclaw-labs/zeroclaw/issues/13521) `HEARTBEAT_OK` sent verbatim on WeChat heartbeat / prompt-cron | OPEN | **PR [#13524](https://github.com/zeroclaw-labs/zeroclaw/pull/13524) open** |
| S2 | [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) Scheduled reminder claims delivery with no destination | OPEN | No |
| S2 | [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) `memory list` shows `data_dir`, not agent workspace memory | OPEN | No |
| S2 | [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) turn-context points agents at an unresolvable cron delivery channel | OPEN | No |
| S2 | [#12489](https://github.com/zeroclaw-labs/zeroclaw/issues/12489) Cron scheduler waits for the whole due batch | **CLOSED today** | Merged |
| S2 | [#11909](https://github.com/zeroclaw-labs/zeroclaw/issues/11909) Channel interruptions lose completed tool results | **CLOSED today** | Merged |
| S2 | [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) UTF-16LE daily log breaks Markdown memory list | **CLOSED today** | Merged |
| S2 | [#11773](https://github.com/zeroclaw-labs/zeroclaw/issues/11773) Regional OS locales fall back to English | **CLOSED today** | Merged |
| S2 | [#11745](https://github.com/zeroclaw-labs/zeroclaw/issues/11745) Email channel does not store inbound attachments as documented | **CLOSED today** | Merged |
| P1 | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) see above | CLOSED | — |

**Notable regression pattern:** Two S2 bugs filed/confirmed today (#13540, #13521) both concern **runtime default propagation** — hot reload dropping `data_dir`, and sentinel text escaping to user-facing channels. Several older S2 bugs (#9940, #13390) remain unfixed and share the theme of **runtime telling agents things that the rest of the system does not honor**.

## 6. Feature Requests & Roadmap Signals

Highest-probability items for an upcoming `v0.9.1` patch or `v0.10`:

1. **Credential scoping stack** (#12422, #12373, #12707) — The most-commented RFC with a published dependency map. Given active PRs #11286 (pairing token → roster user) and #9420 (Anthropic stored OAuth profiles), this is clearly the flagship initiative.
2. **Cron improvements** — jitter window (#10969), conversation binding (#11441), and `zeroclaw cron runs` CLI (#11935) all in flight.
3. **Web chat document upload** (#12181, first #9488 Phase 2 Web slice).
4. **Workspace file & memory change history** (#3672) — accepted, high-risk, persistent request tied to ZeroClaw's self-modifying-agent design; PR #13538 (encrypted before-images of `SOUL.md`/`AGENTS.md`) is a partial step.
5. **Reasoning shown in Telegram/Slack drafts** (#11743) — closed today; likely merged in a channel release.
6. **ACP webchat** (#12654, #12653) — dashboard transport migration with OIDC — a significant architectural direction.

## 7. User Feedback Summary

Real pain points surfaced in the last 24h:

- **Trust erosion from false confirmation:** [#13493](https://github.com/zeroclaw-labs/zeroclaw/issues/13493) — a user reported that ZeroClaw told them two daily reminders were set, then admitted it could not confirm delivery. The reporter explicitly asked "whether I would actually get a message at 8 that evening." This is a **trust-critical** class of bug, echoed by PR [#10600](https://github.com/zeroclaw-labs/zeroclaw/pull/10600)'s description: *"Several send paths told the caller a message had been delivered when it had not."*
- **Satisfaction signals:** Most closed issues today had small comment counts and no upvotes, which is consistent with **quick, uncontroversial fixes** rather than controversial redesigns.
- **Dissatisfaction signals:** The recurring `HEARTBEAT_OK` leak (#13521), the empty-`data_dir` hot-reload regression (#13540), and the memory-list confusion (#13390) all point to a perception that **runtime state and user-facing messaging are not reconciled**.

## 8. Backlog Watch

Long-unanswered items that warrant maintainer attention:

- **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — *Workspace file and memory change history* — filed 2026-03-16, 5 comments, still OPEN, accepted, `risk:high`. Nine months old; a partial answer exists in PR #13538 but the full feature is unresolved.
- **[#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420)** — *fix(anthropic): support stored OAuth profiles* — opened 2026-07-26, still OPEN, `risk:high, size:XL`. Nearly five months without merge; blocks Anthropic users with stored credentials.
- **[#9746](https://github.com/zeroclaw-labs/zeroclaw/pull/9746)** — *per-agent ownership scoping for session tools and discord_search* — opened 2026-08-04, still OPEN, tags `needs-author-action`.
- **[#11301](https://github.com/zeroclaw-labs/zeroclaw/pull/11301)** — *share durable committed-rename recovery across CLI, gateway, and RPC* — opened 2026-10-01, `release-gate`, `needs-author-action`.
- **[#10446](https://github.com/zeroclaw-labs/zeroclaw/pull/10446)** — *reject tool-call envelopes leaked into prose* — opened 2026-08-29, production-reported symptom (`gpt-5.6` via codex provider).
- **[#12197](https://github.com/zeroclaw-labs/zeroclaw/pull/12197)** — *Telegram media captions and voice paths in reply context* — `needs-author-action`, `risk:high`.
- **[#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286)** — *gateway pairing tokens bound to roster users* — open since 2026-09-30, `needs-author-action`, part of the flagship identity work.

**Backlog health note:** Multiple XL, `needs-author-action`, and `release-gate` PRs have been open for 2–5 months. The 47:3 open-to-merged PR ratio today strongly suggests a **maintainer review bandwidth constraint** is now the dominant risk to project velocity, and the next release (`v0.9.1`) should be treated as a queue drain.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*