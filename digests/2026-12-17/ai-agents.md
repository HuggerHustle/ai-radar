# OpenClaw Ecosystem Digest 2026-12-17

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-17 01:45 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-17

## 1. Today's Overview

OpenClaw remains a high-velocity project: **500 issues** and **500 PRs** were updated in the last 24 hours (roughly a 50/50 open/closed split for both), plus **2 new releases** in the last 48 hours. The activity mix shows a project actively paying down debt — a large batch of docs-consolidation PRs from a core maintainer (`vincentkoc`) and a wave of test-fixture refactors (`hannesrudolph`) landed today alongside functional fixes. However, the issue tracker reveals persistent stability friction: a P0 Windows update hang, multiple crash-loop reports, and cross-platform update/install failures remain open, several with `needs-maintainer-review` or `needs-product-decision` tags. Overall project health is **strong in throughput, strained in triage latency** — many high-quality reports (>30 comments, detailed reproductions) are marked `stale` while awaiting maintainer decisions.

---

## 2. Releases

Two releases were published in the window:

### v2026.12.15-beta.2
- **Fix:** Delivery checks now wait for an in-flight retry result instead of sending a duplicate copy of a reply ([#201525](https://github.com/openclaw/openclaw/pull/201525), thanks @etzelm).
- **Fix:** Scheduled jobs running in a named session now route results and failure alerts back to the originating chat.

### v2026.12.13 (stable)
- Large release: **162 commits · 121 PRs · 49 contributors**.
- Release notes and changelog are published in two formats at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases).
- No breaking changes or migration notes were called out in the provided release text; the changes are presented as a rolling changelog rather than a breaking-change list.

**Assessment:** The beta line is focused on delivery/reply-deduplication correctness and scheduled-job routing — small, targeted reliability fixes rather than new surface area. No deprecations or migration steps were announced.

---

## 3. Project Progress

**Merged/closed PRs today: 229** (of 500 updated). Notable closed items:

- **[PR #225457](https://github.com/openclaw/openclaw/pull/225457) — fix: keep command-binding messages private** (CLOSED, ready for maintainer look). Resolves a scheduled-main CI failure: two command-binding denial messages were exported without consumers and failed unused-export checks.
- **[PR #225446](https://github.com/openclaw/openclaw/pull/225446) — test(lmstudio): context-aware instance routing across transports** (CLOSED). Adds coverage proving which LM Studio instance receives inference requests after a hook replaces the payload — guards against sending a 16K context to an 8K instance.
- **Docs consolidation program (open, advancing):** [PR #224898](https://github.com/openclaw/openclaw/pull/224898) (merge logging pages, ~17,900 words deduplicated), [PR #224875](https://github.com/openclaw/openclaw/pull/224875) (trim Control UI offline + macOS webchat docs), [PR #224910](https://github.com/openclaw/openclaw/pull/224910) (merge database engines into PostgreSQL page), [PR #224406](https://github.com/openclaw/openclaw/pull/224406) (move 53,673 words of internal design notes off the public docs site). This is a sustained maintainer-led effort to shrink the public docs surface.
- **Test-fixture refactor series (hannesrudolph):** [PR #225472](https://github.com/openclaw/openclaw/pull/225472), [#225471](https://github.com/openclaw/openclaw/pull/225471), [#225470](https://github.com/openclaw/openclaw/pull/225470), [#225469](https://github.com/openclaw/openclaw/pull/225469), [#225467](https://github.com/openclaw/openclaw/pull/225467) — consolidating duplicated native command/Codex/hook/migration test setup (66+ lines removed in one case). Low-risk maintenance.

**Closed issues of note:**
- [#41201](https://github.com/openclaw/openclaw/issues/41201) (CLOSED) — Control UI avatar broken-image regression.
- [#172031](https://github.com/openclaw/openclaw/issues/172031), [#173599](https://github.com/openclaw/openclaw/issues/173599), [#182467](https://github.com/openclaw/openclaw/issues/182467), [#210520](https://github.com/openclaw/openclaw/issues/210520), [#192496](https://github.com/openclaw/openclaw/issues/192496), [#188377](https://github.com/openclaw/openclaw/issues/188377), [#189206](https://github.com/openclaw/openclaw/issues/189206) — a batch of long-running bugs closed today, including the iMessage edit-selector issue, project-parent `sessions_spawn` model validation, the orphaned "running" session window, and the stale CLI device token loop.

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|------|------|----------|--------|
| 1 | [#164294](https://github.com/openclaw/openclaw/issues/164294) — Gateway state DB WAL auto-checkpoint never completes | 47 | 🦐 gold shrimp, P2 |
| 2 | [#191944](https://github.com/openclaw/openclaw/issues/191944) — `gateway stop`/`--force` fail on macOS (process ancestry) | 41 | 🦪 silver shellfish, P2 |
| 3 | [#150635](https://github.com/openclaw/openclaw/issues/150635) — Dreaming deep phase never promotes (recall eviction) | 36 | 🦞 diamond lobster, P2 |
| 4 | [#192547](https://github.com/openclaw/openclaw/issues/192547) — Reduce Gateway startup memory on constrained ARM64 | 33 | 🦪 silver shellfish, P2, crash-loop |
| 5 | [#181662](https://github.com/openclaw/openclaw/issues/181662) — npm update keeps Gateway stopped ~19 min | 23 | crash-loop, P2 |

**Underlying needs analysis:**
- **#164294 (WAL checkpoint)** is the top-discussed issue and points at a fundamental SQLite state-management design tension: an in-process long-lived reader pins the WAL so auto-checkpoint can never complete (866 frames checkpointed vs 17,091 pending). This is a *architectural* complaint about durability and disk growth, not a one-off bug.
- **#150635 (dreaming/recall eviction)** and **#179698** (cron rollover pinned by `usageFamilySessionIds`) reveal a cluster of **memory/session lifecycle retention bugs** where caches are pinned or evicted incorrectly, causing data loss and unbounded disk usage. Users are effectively stress-testing the long-session path and finding it fragile.
- **#192547 (ARM64 memory)** reflects a real deployment class: users running OpenClaw on 1 GiB cgroup constrained hosts (Raspberry Pi-class, small VPS) where the Gateway becomes ready then OOMs before the first model response. This is a **resource-footprint roadmap signal**.

The recurring theme across hot topics: **long-running, self-hosted single-user deployments expose state/retention/resource bugs that short-lived CI testing misses.**

---

## 5. Bugs & Stability

Ranked by severity (P0 → P2), with fix-PR status:

**P0 / Release-blocking**
- **[#169844](https://github.com/openclaw/openclaw/issues/169844)** — *Control UI Gateway update on Windows hangs at "Activating"*, leaves Scheduled Task disabled and gateway stopped, package not updated. Tagged `bug:crash`, `impact:ux-release-blocker`, `P0`. **No linked fix PR.** This is the single most severe open report and blocks Windows users from updating at all.
- **[#219387](https://github.com/openclaw/openclaw/issues/219387)** (P1) — 2026.12.10 lean profile: each background usage-refresh failure replaces the shared worker host, failing unrelated turns with "The database connection was lost." Regression, `impact:message-loss`. **No fix PR.**

**P1 / Data-loss & crash-loop**
- **[#182369](https://github.com/openclaw/openclaw/issues/182369)** — Gateway RSS grows ~0.1 GiB/h off-heap until restart; internal `rss_threshold` monitor never fires. P1, message-loss + crash-loop. **No fix PR.**
- **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — Plugin loads during agent runs recopy every package + dependency closure synchronously on the main thread (2.5–11.7 s stalls). P1. **No fix PR.**
- **[#179698](https://github.com/openclaw/openclaw/issues/179698)** — Since 2026.10.1, isolated cron rollovers pinned by `usageFamilySessionIds`, so `maxDiskBytes` can never reclaim cron history. P1, session-state + crash-loop. **No fix PR.**

**P2 / Stability & UX**
- **[#192547](https://github.com/openclaw/openclaw/issues/192547)** — ARM64 startup OOM. Mitigation PR open: **[#225464](https://github.com/openclaw/openclaw/pull/225464)** ("give the first turn time before plugin updates on lean Gateways") — a partial fix targeting the update-during-first-message memory overlap.
- **[#171831](https://github.com/openclaw/openclaw/issues/171831)** — Windows 2026.10.2 performance regression (startup 320s vs 55s; 112s event-loop block per turn).
- **[#165663](https://github.com/openclaw/openclaw/issues/165663)** — Gateway-spawned workers (Codex app-server, MCP service groups) not cleaned up → high CPU/RSS, SQLite lock contention.
- **[#191944](https://github.com/openclaw/openclaw/issues/191944)** — macOS gateway stop fails on process ancestry inspection. `needs-security-review` flagged.
- **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — npm update leaves Gateway stopped ~19 min, growing each release.
- **[#211218](https://github.com/openclaw/openclaw/issues/211218)** — GitHub publication fails after 2026.12.1 upgrade: missing `verified_email_json` column (schema migration gap).
- **[#191855](https://github.com/openclaw/openclaw/issues/191855)** — False EACCES on writable npm prefix; state capture refuses on root-owned `.fseventsd` (macOS 26.3).

**Fix PRs open today (stability-relevant):**
- **[#225468](https://github.com/openclaw/openclaw/pull/225468)** — bound checkpoint history by the active model window (fixes fallback-receives-oversized-history class of bug).
- **[#225448](https://github.com/openclaw/openclaw/pull/225448)** — bound partial sandbox cleanup with a timeout (prevents indefinite blocking on stalled `rm`).
- **[#225450](https://github.com/openclaw/openclaw/pull/225450)** — add a note when approving/denying a command (UX safety).
- **[#225456](https://github.com/openclaw/openclaw/pull/225456)** — keep failure alerts working when recurring reports move channels.

**Assessment:** A significant share of P1 stability bugs are **long-lived (created Oct/Nov) and still without fix PRs**, many tagged `needs-maintainer-review`. The project has strong diagnostic throughput (detailed repros from power users) but appears triage-constrained on the fix side.

---

## 6. Feature Requests & Roadmap Signals

**Likely near-term (active linked PRs / maintainer engagement):**
- **Memory search quality:** [#170997](https://github.com/openclaw/openclaw/issues/170997) — add a CJK bigram tokenizer (current trigram yields 0 matches for 2-char Chinese queries). [PR #225451](https://github.com/openclaw/openclaw/pull/225451) (voyage embedding dimensions) and [PR #225459](https://github.com/openclaw/openclaw/pull/225459) (knowledge semantic search, per-store opt-in) show memory/embedding is a **hot investment area**.
- **Managed secrets in MCP HTTP headers:** [PR #217315](https://github.com/openclaw/openclaw/pull/217315) — operators currently must inline credentials; this would enable structured SecretRefs.
- **Cross-device chat parity:** [PR #224889](https://github.com/openclaw/openclaw/pull/224889) — run chats on paired devices/cloud workers with the same semantics as Gateway chats (compaction, `exec`). Large (XL), `P1`, security-sensitive.

**Strong user demand, no fix yet:**
- **Per-agent scoping:** [#59149](https://github.com/openclaw/openclaw/issues/59149) — `tools.sessions.visibility` and `agentToAgent` are global-only; multi-agent deployments want per-agent scoping (2 👍, linked PR open).
- **Cron job lifecycle:** [#130247](https://github.com/openclaw/openclaw/issues/130247) — no `--until`/`--max-runs` and no cumulative run counter; cron jobs cannot end.
- **Configurable failure copy:** [#167341](https://github.com/openclaw/openclaw/issues/167341) — operators cannot override classified model-request failure messages.
- **Contextual reaction feedback:** [#191203](https://github.com/openclaw/openclaw/issues/191203) — interpret reactions as conversational feedback without an emoji-to-command table.
- **Voice-call language:** [#164965](https://github.com/openclaw/openclaw/issues/164965) — classic calls hardcode en-US.
- **Active Memory escalation provider:** [#151178](https://github.com/openclaw/openclaw/issues/151178) — plugin-decided deep recall escalation.
- **Onboarding memory setup:** [#16670](https://github.com/openclaw/openclaw/issues/16670) — `openclaw setup` omits embedding provider config, so `memory_search` silently fails for new users (2 👍).

**Roadmap prediction:** The next stable (post-2026.12.13) is most likely to include memory/embedding fixes (voyage dimensions, knowledge search, CJK tokenizer if merged), the checkpoint-history bound, and the constraint-host update-timing mitigation. Per-agent scoping and cron lifecycle are larger product decisions that have lingered for months and are unlikely to ship without a maintainer decision packet.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction signals):**
- **Update/install reliability is the loudest theme.** Windows P0 hang (#169844), macOS false EACCES (#191855), 19-min npm update downtime (#181662), update-failure reports (#210520 just closed), and false permission denials. Users on non-Linux or multi-user hosts are repeatedly blocked from upgrading.
- **Resource footprint on small hosts.** ARM64 1 GiB OOM (#192547) and off-heap RSS growth (#182369) mean the always-on personal-assistant use case — the project's core value — is brittle on cheap hardware.
- **Memory/session retention correctness.** Nightly eviction that never promotes (#150635), unattributable child-run costs (#130257: parent turn $0.04 vs child $14.14), cron history that can never be reclaimed (#179698). Power users are auditing cost and data retention and finding gaps.
- **Silent degradation.** Compaction idle-timeout caps the configured budget with no surfaced reason (#197374); empty final in group turn posts "couldn't finish this request" instead of staying silent (#192688).

**Positives:**
- Contributors are engaged and thorough — many issues carry gold/diamond-lobster quality ratings and precise repros, and the maintainers ship frequent point releases.
- The docs-consolidation and test-refactor efforts suggest the team is investing in maintainability, which should improve contributor experience.

**Net sentiment:** Frustration is concentrated in **operational reliability (updates, constrained hosts, long sessions)** rather than feature gaps. The product's ambition (multi-agent, memory, channels, voice) exceeds its current operational robustness in edge environments.

---

## 8. Backlog Watch

Items needing maintainer attention (high quality / high impact, long-unanswered or blocked on decisions):

| Item | Age (created) | Blocker |
|------|---------------|---------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) WAL checkpoint never completes | 2026-10-03 (75d) | `needs-maintainer-review`, `needs-info`, 47 comments — top of backlog |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) Dreaming deep phase never promotes | 2026-09-17 (91d) | `linked-pr-open`, diamond lobster — fix exists but stalled |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) ACP child-run costs unattributable | 2026-08-26 (113d) | `fix-shape-clear`, `needs-product-decision` — over 3 months open |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) Cron jobs cannot end | 2026-08-26 (113d) | `needs-product-decision` |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) Per-agent visibility scoping | 2026-04-01 (260d) | `needs-security-review`, `linked-pr-open` — 8+ months old |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) Enforceable checkpoints for foreground runs | 2026-09-05 (103d) | `needs-product

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant / Agent Open-Source Ecosystem
**Data window: 2026-12-17 | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw**

---

## 1. Ecosystem Overview

The personal AI assistant open-source landscape has stratified into two distinct camps: a **high-velocity core** (OpenClaw, Hermes Agent, QwenPaw, ZeroClaw) shipping daily and processing hundreds of issues/PRs per week, and a **low-throughput architectural outlier** (IronClaw, effectively idle this window). Across all active projects, the dominant engineering concern has shifted from *new capability* to *operational reliability* — update/install integrity, context/memory lifecycle correctness, long-session stability, and mobile-client parity. A clear convergence is underway on **pluggable memory backends (typically via MCP)** and **context compaction**, signaling that the ecosystem is transitioning from demo-grade assistants toward always-on, persistent personal infrastructure.

---

## 2. Activity Comparison

| Project | Issues (updated/24h) | PRs (updated/24h) | Merged/Closed PRs | Releases (48h) | Health Score* | Phase |
|---|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | 229 | 2 (v2026.12.15-beta.2, v2026.12.13) | **B** (high throughput, triage-constrained) | High-velocity / debt paydown |
| **Hermes Agent** | 50 (46 open / 4 closed) | 50 (46 open / 4 merged) | 4 | 4 (v1.0.5, v1.0.6, 2 canaries) | **B+** (stable cadence, mobile friction) | Release-and-stabilize |
| **QwenPaw** | 44 (30 open / 14 closed) | 39 (21 open / 18 merged) | 18 | 0 | **B−** (active, upgrade breakage cluster) | Bug-fix sprint |
| **ZeroClaw** | 23 | 50 | 4 (1 issue closed) | 0 | **C+** (backlog-heavy, review bottleneck) | Pre-release hardening |
| **IronClaw** | 1 | 0 | 0 | 0 | **D** (stalled) | Quiet period |

\* **Health Score** is a qualitative composite of throughput, merge ratio, open-severity-bug density, and maintainer responsiveness derived from the digests (A = excellent → D = dormant).

**Key data notes:**
- OpenClaw's raw numbers are ~10× peers, but a large share of high-quality P1 bugs remain unfixed (created Oct/Nov, tagged `needs-maintainer-review`).
- Hermes Agent shows the healthiest inflow/outflow balance despite lower absolute volume; QwenPaw leads in merge ratio (18/39) but its 2.3.x upgrade cluster is displacing feature work.
- ZeroClaw's 50 PRs vs. 4 merges signals **reviewer saturation** on the `vrurg` Goal V1 stack (9+ interlinked draft PRs).
- IronClaw's single issue update is a ~4-month-old tracking ticket (pluggable memory via MCP) tied to a still-draft PR.

---

## 3. OpenClaw's Position

**Advantages over peers:**
- **Scale of ecosystem:** 500 issues + 500 PRs/day is an order of magnitude above every peer. OpenClaw has transcended "project" into "platform" — it defines the reference architecture (Gateway, sessions, channels, dreaming/recall, MCP) that others implicitly target.
- **Contributor diversity:** 49 contributors on a single stable release (v2026.12.13, 162 commits); competitors' most-changed releases hover in the single-to-low-double-digit contributor range.
- **Systematic maintainability investment:** The docs-consolidation program (~71K words deduplicated across PRs #224898/#224406) and test-fixture refactor series (`hannesrudolph`) are unusual discipline for a project this size; peers are not visibly doing this.

**Technical approach differences:**
- OpenClaw is **Gateway-centric and self-hosted-first**, with a heavy state layer (SQLite/WAL), a "dreaming" memory subsystem, and cross-channel routing. It treats the *runtime* as the product.
- Hermes Agent is **client-ecosystem-first** (Desktop redesign, iOS/Android GA, Hermes Cloud push), treating distribution surfaces as the product.
- ZeroClaw is **provider-portability-first** (Gemini, Telegram, Signal, Qdrant/SQLite/Markdown/Hindsight backends), treating backend-agnosticism as the product.
- QwenPaw is **skills/plugin-first** (89-skill catalog, PawApps, plugin runtime), treating extensibility budget as the product.

**Community size comparison:**
OpenClaw's engagement is structurally different — its hottest issue (#164294, WAL checkpoint) drew 47 comments, and multiple P1 threads exceed 20+ comments with gold/diamond-lobster quality ratings. Peer hot topics peak at 19 comments (Hermes #163051), 10 (ZeroClaw #8794), 7 (QwenPaw #7363). **OpenClaw is the de facto upstream reference for the category**, and its bugs are consequently the ecosystem's shared bugs.

**The vulnerability:** OpenClaw's throughput masks a **triage latency problem**. P0 #169844 (Windows update hang) has no fix PR; P1 items (#182369 off-heap RSS growth, #211588 plugin main-thread stalls, #179698 cron history unfreeable) are 1–2 months old without fixes. A platform of this scale cannot remain "strong in throughput, strained in triage" indefinitely without ceding the reliability narrative to leaner competitors.

---

## 4. Shared Technical Focus Areas

Five requirements now recur across **three or more** projects — these are the ecosystem's true roadmap:

| Theme | Projects | Specific Shared Need |
|---|---|---|
| **Context / memory lifecycle correctness** | OpenClaw, Hermes, ZeroClaw, QwenPaw | Compaction that actually fires and preserves state. OpenClaw: checkpoint history unbounded by model window (#225468 open); Hermes: expired confirmations resurfacing (#171031) and lost in-flight conversations on unclean restart (#166028); ZeroClaw: both compaction PRs (#12038, #13123) closed without merge, leaving #10780 unresolved; QwenPaw: CJK context undercounted 5–7× (#9295, 3.49M-token session). |
| **Pluggable / external memory backends via MCP** | IronClaw, ZeroClaw, QwenPaw, Hermes | IronClaw: `ironclaw_memory_mcp` + Mnesis Core (#7664); ZeroClaw: Hindsight backend (#13369) + Qdrant/SQLite hardening; QwenPaw: plugin-form external memory (#4439) + pluggable session storage (#9154); Hermes: public `call_mcp` for memory providers (#152373). |
| **Update / upgrade integrity** | OpenClaw, QwenPaw, ZeroClaw | OpenClaw: Windows P0 hang (#169844), 19-min npm downtime (#181662), schema migration gaps; QwenPaw: 2.3.0 `hub.yaml` rejection (#9318), plugin dep wipe on rebuild (#9283), runtime/console skew (#9316); ZeroClaw: Scoop bucket downgrade risk (#13453). |
| **Security controls that actually enforce** | QwenPaw, OpenClaw, ZeroClaw | QwenPaw: four settings have no effect, deny rules ignored (#9243/#9244); OpenClaw: `needs-security-review` on macOS process-ancestry inspection (#191944), managed MCP secrets (#217315); ZeroClaw: Telegram approval callback integrity (#13427). |
| **Mobile / cross-device parity** | Hermes, QwenPaw, OpenClaw | Hermes: iOS Tailscale timeout (#171269), untranscribed voice (#171237), duplicate pushes (#171171); OpenClaw: paired-device chat parity XL PR (#224889); QwenPaw: mobile-driver MCP ext from Desktop (#5442). |

**Signal:** The ecosystem is converging on the belief that a personal assistant's value is dominated by **state durability and connectivity correctness**, not by model capability. Every top engagement thread in every project except QwenPaw's is a state or connectivity problem.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Feature focus** | Full-stack runtime (memory, voice, channels, multi-agent) | Desktop + mobile UX, cloud push, plugin marketplace | Skills/plugins, provider catalog, console UI | Provider-agnostic agent core, private webapp | Pluggable memory (MCP) |
| **Target user** | Self-hosting power users, multi-agent operators | Phone-native assistant users, cross-device consumers | Plugin authors, China-market provider users | Operators running multi-channel deployments | Integrators embedding memory |
| **Architecture** | Gateway-centric, SQLite/WAL state, dreaming memory | Client-ecosystem-first, Hermes Cloud relay | Skills-first, PawApp plugin runtime | Backend-agnostic, multi-memory-provider | MCP-host-first, memory as external contract |
| **Release cadence** | Rolling + beta line | Daily patches + canaries | Patch-driven, upgrade-sensitive | v0.9.x pre-release line | None in window |
| **Distinctive signal** | Reference architecture; defines ecosystem bugs | Mobile GA surfacing real edge cases TestFlight missed | 2.3.x upgrade cluster = weakest migration QA | Reviewer bottleneck on one XL PR stack | Architectural outlier, low community traction |

**Sharpest contrasts:**
- **OpenClaw vs. Hermes** — OpenClaw optimizes for *runtime depth* (multi-agent scoping #59149 open 260 days, cron lifecycle #130247 open 113 days); Hermes optimizes for *surface breadth* (Desktop redesign fallout #163051 is its hottest thread). OpenClaw's bug backlog is architectural; Hermes's is regression-driven.
- **QwenPaw vs. ZeroClaw** — both are in bug-fix sprints, but QwenPaw's is *post-release regression* (2.3.x broke working deployments), while ZeroClaw's is *pre-release hardening* (memory backend integrity before v0.9.2). QwenPaw's risk is user trust; ZeroClaw's is merge throughput.
- **IronClaw** is the ecosystem's cautionary case: a well-scoped enhancement (`enhancement` label, tracking-issue format, draft provider crate) with 3 comments and 0 reactions over 4 months. **Good architectural ideas do not ship themselves** — community traction requires a maintainer actively driving the contract.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — Platform-scale (OpenClaw):** 1000 items/24h, 49 contributors on latest stable, mature triage process but backlog latency on P1s. *Maturity: high; momentum: sustained but triage-bound.*
- **Tier 2 — Release-stabilize (Hermes Agent):** 100 items/24h, 4 releases/48h, healthy inflow/outflow ratio, mobile GA generating fresh bug class. *Maturity: medium-high; momentum: fast and controlled.*
- **Tier 3 — Bug-fix sprint (QwenPaw):** 83 items/24h, 18 merges, zero releases, upgrade cluster dominating. *Maturity: medium; momentum: reactive (regression recovery).*
- **Tier 4 — Pre-release hardening (ZeroClaw):** 73 items/24h but only 4 merges, 9+ draft PRs on one contributor's Goal V1 stack. *Maturity: medium; momentum: **reviewer-constrained**, risk of stalling.*
- **Tier 5 — Dormant (IronClaw):** 1 issue update, 0 PRs, 0 releases. *Maturity: low; momentum: none.*

**Who is rapidly iterating:** Hermes Agent (daily patch cadence, canary discipline), QwenPaw (18 merges/day clearing long-standing bugs #7363, #8115, #4678).
**Who is stabilizing:** OpenClaw (docs consolidation, test refactors — investing in maintainability), ZeroClaw (memory backend hardening before v0.9.2).
**Who is at risk:** ZeroClaw (merge bottleneck could starve the Goal V1 roadmap), QwenPaw (upgrade regressions eroding trust with each 2.3.x patch).

---

## 7. Trend Signals

**For AI agent developers, five signals from this window:**

1. **Context compaction is the ecosystem's unsolved problem.** Four projects report it independently, and the two competing ZeroClaw compaction PRs were both closed *without merge* — meaning the field lacks an accepted design. A clean, model-window-aware compaction primitive (as OpenClaw's #225468 attempts) would be high-leverage shared infrastructure.

2. **MCP is becoming the memory bus.** IronClaw, ZeroClaw, QwenPaw, and Hermes all route memory through MCP or MCP-adjacent contracts. Memory is transitioning from a runtime-internal subsystem to an **externally bindable interface** — a strong sign the category expects interchangeable, third-party memory backends.

3. **Silent degradation is the most damaging failure mode.** QwenPaw (#9172 four silent `return None` paths; #9243 denials that do not deny), Hermes (#166028 work silently lost; #171321 fallback silently skipped), OpenClaw (#197374 undocumented idle-timeout cap), ZeroClaw (#12767 `/health` green while MCP tools are dead). Users consistently state they cannot self-diagnose. **Observability is now a first-class feature request**, not a nice-to-have.

4. **Update/upgrade integrity is a competitive differentiator.** A P0 Windows update hang (OpenClaw), a 2.3.x upgrade cluster (QwenPaw), and a Scoop downgrade bug (ZeroClaw) show that **release engineering is where users churn**. The project that solves incremental, resumable, migration-safe updates will win the always-on deployment class.

5. **Mobile is no longer secondary.** Hermes ships 1.0 to App Store/Play and immediately surfaces six P2 mobile bugs; OpenClaw and QwenPaw both have mobile-parity PRs in flight. The user expectation is explicit: **the assistant is phone-native, not desktop-adjunct**, and voice-handoff reliability (GPT-Live, dictation, CarPlay) is the next frontier.

**Bottom line for decision-makers:** The category has matured past feature competition. The differentiators in 2026-Q4 are **state durability, upgrade integrity, and observability** — and the projects investing in those (OpenClaw's maintainability program, Hermes's canary discipline) are better positioned than those treating reliability as reactive bug-fixing. Developers building on this ecosystem should treat **memory/compaction contracts and MCP memory interfaces as the integration seams most likely to stabilize**, and should budget explicit engineering for upgrade and mobile-connectivity resilience.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest: 2026-12-17

## 1. Today's Overview

Hermes Agent is in a high-velocity release-and-stabilize phase. The project shipped **four releases in 24 hours** (v1.0.5, v1.0.6, plus two canaries), with v1.0.5 rolling up **358 PRs** merged since v1.0.4 — a substantial consolidation ahead of the promised curated v1.1.0 notes. Activity is balanced across Issues (50 updated: 46 open, 4 closed) and PRs (50 updated: 46 open, 4 merged/closed), indicating a healthy open-inflow/merge-outflow ratio rather than backlog accumulation. The dominant theme today is **post-redesign stabilization**: the Desktop redesign tracker (#163051, 19 comments) is the most active thread, and mobile clients (iOS/Android) are generating a cluster of fresh bugs now that 1.0 builds are in App Store/Play distribution. Security hardening is also visible — a coordinated batch of CodeQL-driven fix PRs from one contributor (c2h5oh) landed across MCP, dashboard, CLI, and TLS logging paths.

---

## 2. Releases

### v1.0.6 — Mobile push notifications on Hermes Cloud
- **Fix**: Team Gateway pairing could succeed while push notifications remained disconnected; restarting the gateway did not help.
- Hermes now keeps outgoing push notifications available in **relay mode** and persists restart outcomes, so pairing state survives gateway restarts.
- **Breaking changes / migration**: None noted.

### v1.0.5 — Rollup patch (Release Date: December 16, 2026)
- Rolls up **358 PRs** merged since v1.0.4 across CLI, desktop apps, Microsoft Store, Docker, and Hermes Cloud.
- Ships the Desktop download matrix (macOS Apple Silicon DMG, etc.).
- **Note**: Full curated notes deferred to **v1.1.0** — users should not expect detailed per-fix changelogs in this release.
- **Breaking changes / migration**: None explicitly flagged; given the volume of merged changes, users on pre-1.0.4 builds should validate plugin and profile configuration after upgrading.

### Canaries
- `canary.20261216T232433Z-v1.0.6` and `canary.20261216T064443Z-v1.0.4` — standard pre-stable channel snapshots.
- ⚠️ Health signal: canary `canary.20261216T133113Z-v1.0.5` was reported **red (5 failed jobs)** in Issue #170943 (now closed, presumably after re-run/supersession).

---

## 3. Project Progress

Only 4 PRs were merged/closed in the last 24h — modest relative to the v1.0.5 rollup, suggesting today was dominated by review/inflow rather than merge throughput.

**Closed/merged PRs:**
- **#170147** — `fix(persistence)`: resume, reopen, and session search no longer skip a chat's markerless worker rows. This is a follow-up to #159582 closing three P1 findings — a meaningful reliability fix for session persistence. [Link](https://github.com/NousResearch/hermes-agent/pull/170147)

**Notable in-flight work advancing features:**
- **#163977** — `feat(plugins)`: expose **secret-free provider metadata** to plugins (auth pool stays behind `auth.json`, catalogue Rule 11 compliant). Enables plugins to report provider presence and usage/pricing capability without credential access. P2, area/auth + billing. [Link](https://github.com/NousResearch/hermes-agent/pull/163977)
- **#171393** — Desktop: marks routine-run history entries as **"From Run now"** to disambiguate user-triggered vs. scheduled runs. [Link](https://github.com/NousResearch/hermes-agent/pull/171393)
- **#171440** — `feat(doctor)`: adds a **"Mobile App Connection"** readiness section to `hermes doctor` covering SSH/Mosh LAN and gateway-tunnel modes. Directly addresses mobile onboarding friction. [Link](https://github.com/NousResearch/hermes-agent/pull/171440)
- **#171441** — Plugin catalog addition: `chat-wallpapers` (per-profile Desktop chat backgrounds). [Link](https://github.com/NousResearch/hermes-agent/pull/171441)
- **#171031** — `fix(compaction)`: prevents expired confirmations from resurfacing via resumed chat summaries. [Link](https://github.com/NousResearch/hermes-agent/pull/171031)

**Security batch (c2h5oh, all P3, CodeQL-driven):** #171370 (MCP token file permissions), #171377 (CSS bundle containment), #171350 (blueprint deep-link backslash escaping), #171384/#171382 (probe URL/exception log redaction), #171371/#171380 (CLI saved-key preview removal), #171400 (gateway dial log injection), #171406 (prototype-free unread buckets), #171392 (TLS warning URL omission). This is a clean, systematic hardening sweep worth noting for its discipline.

---

## 4. Community Hot Topics

| Rank | Thread | Signal | Underlying Need |
|---|---|---|---|
| 1 | **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — Desktop redesign tracker (OPEN, P2) | 19 comments, 4 👍 | Post-redesign regression management. The redesign became default 2026-12-02; users need a single source of truth for what broke. High engagement = broad impact. |
| 2 | **[#94018](https://github.com/NousResearch/hermes-agent/issues/94018)** — Restore safe `@bot` handoffs from regular Desktop sessions (OPEN, P2, needs-decision) | 11 comments, 4 👍 | Architectural gap: `message_agent` is injected only into canonical Bot Chat, breaking multi-agent workflows in normal sessions. `needs-decision` label = blocked on design call. |
| 3 | **[#170752](https://github.com/NousResearch/hermes-agent/issues/170752)** — Transcript stops auto-following bottom in long sessions (OPEN, P2) | 8 comments | Repeat regression: persists past three prior fixes (#38221, #40433, #45663). Users are frustrated that the same class of bug keeps returning — signals test coverage gap in the transcript viewport. |
| 4 | **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167)** — iOS GPT-Live sign-in: audio works but no agent handoff (OPEN, P3) | 7 comments | Voice-first mobile UX promise breaking at the handoff boundary between live audio and agent execution. |
| 5 | **[#141822](https://github.com/NousResearch/hermes-agent/issues/141822)** — Human messages starve behind background-process wakes (CLOSED, P2) | 6 comments | Gateway queue fairness under load — resolved, a notable stability win. |

**Analysis**: The community's attention is concentrated on **Desktop redesign fallout** and **multi-agent/mobile handoff reliability**. The `needs-decision` tag on #94018 since August (nearly 4 months) is a backlog risk worth flagging to maintainers.

---

## 5. Bugs & Stability

Ranked by severity (P2 = high, P3 = moderate), with fix-PR status:

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| **P2** | [#170752](https://github.com/NousResearch/hermes-agent/issues/170752) | **Regression (repeat)**: Desktop transcript auto-follow fails in long sessions, survives 3 prior fix attempts. Windows 11, main `f40cda1702`. | No |
| **P2** | [#161134](https://github.com/NousResearch/hermes-agent/issues/161134) | Desktop drops active todo list at turn end while delegated subagents still running — plan state lost mid-execution. | No |
| **P2** | [#171321](https://github.com/NousResearch/hermes-agent/issues/171321) | Gateway turn fails in 0.1s (0 API calls) when local session's frozen policy has no `fallback_providers` — despite fallback being configured and `hermes fallback check --live` passing. Fallback resolution logic bug. | No |
| **P2** | [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) | **Data loss risk**: power loss / unclean restart does not reliably resume in-flight conversations; work silently lost or fenced behind unusable pause gate. Labeled `cause/fallout`. | No |
| **P2** | [#171269](https://github.com/NousResearch/hermes-agent/issues/171269) | iOS mobile times out connecting to self-hosted gateway over Tailscale Serve, while Safari on same iPhone works — client TLS/networking stack issue. | Related: #171440 (doctor readiness rows) improves diagnosis |
| **P2** | [#171237](https://github.com/NousResearch/hermes-agent/issues/171237) | Android app sends voice messages untranscribed despite host STT working — mobile lacks outgoing transcription path. | No |
| **P2** | [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) | iOS App Store 1.0 installed over TestFlight beta → **duplicate push notifications**. Likely token re-registration bug. | Related: v1.0.6 push-notification relay fix may partially address |
| **P2** | [#171368](https://github.com/NousResearch/hermes-agent/issues/171368) | Android beta: composer disappears after scroll/send; typing a newline restores panel — layout/render bug. | No |
| **P2** | [#171404](https://github.com/NousResearch/hermes-agent/issues/171404) | SSH-workspace profiles: `/api/fs/download` 404s for attachments → broken image previews on mobile. | No |
| **P2** | [#171420](https://github.com/NousResearch/hermes-agent/issues/171420) | Desktop Market agent selector omits existing SSH profile shown on Agents page/CLI — config UI inconsistency. | No |
| **P2** | [#131993](https://github.com/NousResearch/hermes-agent/issues/131993) | Anthropic listed only in `fallback_providers` skipped as "credential pool exhausted" (borrowed `claude_code` row never filled). Provider/fallback bug, open since Oct 3. | No |
| **P3** | [#169015](https://github.com/NousResearch/hermes-agent/issues/169015) | Idle messaging session leaves ModelPill/ReasoningPill spinning indefinitely (Web App/Desktop v1.0.2). | No |
| **P3** | [#143643](https://github.com/NousResearch/hermes-agent/issues/143643) | MiniMax picker never shows live model catalog (`models_url` unset, `/anthropic/models` 404) — stale static list. | No |
| **P3** | [#123130](https://github.com/NousResearch/hermes-agent/issues/123130) | Bot Screen never starts on WSL2 mirrored networking — launcher readiness probe falls back to TCP and hangs. | No |
| **P3** | [#159035](https://github.com/NousResearch/hermes-agent/issues/159035) | Ark tamper alarm loops forever after v0.23.3 — secret present in `.env` but reported "removed" on every reload. | No |

**Closed today (stability wins):**
- [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) — Gateway queue starvation of human messages (P2).
- [#171376](https://github.com/NousResearch/hermes-agent/issues/171376) — `browser-use` unavailable to cron-triggered sessions (P2).
- [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) — Parked secondary profile broke shared gateway connectivity (P3).

**Assessment**: The bug profile skews toward **P2 mobile-client and session-persistence issues**, with several `P2` items lacking fix PRs. The recurring transcript bug (#170752) is the single clearest quality signal — repeated regressions in one component suggest insufficient regression testing there.

---

## 6. Feature Requests & Roadmap Signals

| Issue | Feature | Likelihood for v1.1.0 |
|---|---|---|
| [#143113](https://github.com/NousResearch/hermes-agent/issues/143113) | Interactive session resume picker + slash autocomplete for CLI/TUI (P3) | Medium — contained UX scope, recurring CLI friction |
| [#148341](https://github.com/NousResearch/hermes-agent/issues/148341) | Mobile i18n — ship the same 17-language UI as Desktop/web (P3) | Medium — parity feature, backend strings already exist |
| [#148447](https://github.com/NousResearch/hermes-agent/issues/148447) | Mobile: outbound voice bubbles, livelier agent avatar, cleaner chat (P3) | Low-Medium — requires new `hermes_mobile` audio path |
| [#167877](https://github.com/NousResearch/hermes-agent/issues/167877) | Mobile background-recording dictation button into composer (P3) | Low-Medium — UX-specific, iOS/Android native work |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | CarPlay support for iOS companion app (P3) | Low — depends on iOS 26.4 voice-conversational APIs; long-horizon |
| [#152373](https://github.com/NousResearch/hermes-agent/issues/152373) | Public `call_mcp` for memory providers + portable MCP server read (P2) | **High** — P2, clear plugin-API gap; pairs naturally with #163977 metadata PR already open |
| [#171442](https://github.com/NousResearch/hermes-agent/issues/171442) | Desktop: model selector available when right sidebar hidden (P3, filed today) | Low-Medium — small UI fix, easy win |
| [#171440](https://github.com/NousResearch/hermes-agent/pull/171440) (PR) | `hermes doctor` mobile-connection readiness rows | **High** — PR already open, addresses multiple live mobile bugs |

**Prediction**: The most probable v1.1.0 inclusions are the **plugin/MCP API work** (#152373 + #163977), **`hermes doctor` mobile diagnostics** (#171440), and a **Desktop chat-UI batch** (model selector + routine-run labeling). Mobile i18n is a strong parity candidate but likely a minor-version item rather than a patch.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Regression fatigue on Desktop**: Users explicitly note bugs "persist past" prior fixes (#170752), eroding trust in the redesign rollout. The tracker #163051 being the top-engagement thread underscores users want accountability.
- **Mobile is the friction frontier**: Six of today's top bugs are iOS/Android (Tailscale timeout, duplicate pushes, untranscribed voice, vanishing composer, broken image previews, unread-count errors). The 1.0 mobile GA is surfacing real-world network/auth edge cases that TestFlight missed.
- **Data-safety worry**: #166028 (work lost on unclean restart) is the highest-stakes report — silent loss is the most damaging class of bug for an agent platform.
- **Configuration/fallback confusion**: #171321 and #131993 both describe fallback chains silently failing or misreporting "credential pool exhausted," which undermines trust in cost/rate management.

**Use cases driving requests:**
- **Mobile-first voice interaction** (dictation, CarPlay, voice bubbles) — users clearly treat Hermes as a phone-native assistant, not a desktop adjunct.
- **Multi-agent workflows** (`@bot` handoffs, delegated subagents) — users chain agents and expect state to survive turn boundaries (#161134, #94018).
- **Self-hosted + remote access** (Tailscale, SSH workspaces) — the power-user segment routes through private tunnels and expects parity with Safari/browser access.

**Satisfaction signals:**
- Rapid patch cadence (v1.0.5 → v1.0.6 in one day) and a transparent canary-red process are viewed positively.
- Users report clean in-place upgrades (iOS App Store over TestFlight kept server + sign-in), praising continuity.
- Plugin ecosystem traction: independent authors filing catalog PRs (#171441 wallpapers, #171162 amd-tokenlab bump) shows a living extension community.

---

## 8. Backlog Watch

Items needing maintainer attention, ranked by risk:

1. **[#94018](https://github.com/NousResearch/hermes-agent/issues/94018)** — `@bot` handoff regression, P2, `needs-decision`, **open since 2026-08-24 (~4 months), 11 comments, 4 👍**. Architecturally blocked on a design decision. Highest-priority stale item; the multi-agent workflow it breaks is a core differentiator.
2. **[#131993](https://github.com/NousResearch/hermes-agent/issues/131993)** — Anthropic-only-in-fallback skipped with false "credential pool exhausted", P2, open since **2026-10-03**. Misleading error + silent fallback failure; likely a small fix with outsized trust impact.
3. **[#123130](https://github.com/NousResearch/hermes-agent/issues/123130)** — WSL2 mirrored-networking Bot Screen hang, P2, open since **2026-09-25**. Platform-specific but blocks an entire Windows-on-WSL user class.
4. **[#143113](https://github.com/NousResearch/hermes-agent/issues/143113)** — CLI session resume picker, P3, open since **2026-10-22**, 5 comments. Low risk, high-frequency UX friction; good "good-first-issue" candidate.
5. **[#159035](https://github.com/NousResearch/hermes-agent/issues/159035)** — Ark tamper alarm infinite loop, P3, open since **2026-11-22**. Plugin-ecosystem trust issue: a false-positive security alarm trains users to ignore real ones.
6. **[#43139](https://github.com/NousResearch/hermes-agent/pull/43139)** — `fix(bedrock)`: respect `config.yaml bedrock.profile` for

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-17

## 1. Today's Overview

IronClaw shows **very low activity** over the last 24 hours: no pull requests were created, merged, or closed, no new releases were published, and only a single pre-existing issue (#7664) received an update. That issue is a long-running tracking ticket originally opened on 2026-08-14, suggesting the project is currently in a **stalled or low-throughput phase** rather than an active development sprint. With zero PR activity and zero releases, there is no evidence of code landing today. The project's open-source momentum currently rests almost entirely on one architectural enhancement thread around pluggable memory.

## 2. Releases

None. No new releases were published in the last 24 hours, and the repository shows no release history activity in this window. Nothing to report on changes, breaking changes, or migration notes.

## 3. Project Progress

No merged or closed pull requests today. No features were advanced or bugs fixed via merged code in the last 24 hours.

The only forward-looking signal is mentioned *inside* Issue #7664: the draft PR **#7661** (`ironclaw_memory_mcp`, the provider crate) is referenced as the implementation vehicle for pluggable memory. However, since no PR data (open, merged, or closed) is reported today, this PR appears not to have moved in the last 24 hours.

- Related reference: [nearai/ironclaw Issue #7664](https://github.com/nearai/ironclaw/issues/7664)

## 4. Community Hot Topics

**Issue #7664 — Pluggable memory over MCP: wire the provider, land Mnesis as first consumer, publish the contract**
- Status: OPEN, labeled `enhancement`
- Author: `serrrfirat`
- Created: 2026-08-14 | Updated: 2026-12-16
- Comments: 3 | Reactions: 0
- Link: [nearai/ironclaw Issue #7664](https://github.com/nearai/ironclaw/issues/7664)

This is the *only* active thread in the reporting window and thus by default the community's focal point. The issue is a tracking ticket for making IronClaw's memory layer externally bindable by configuration, using [Mnesis Core](https://github.com/neo-sky/mnesis-core) as the first consumer, with the `ironclaw_memory_mcp` crate (draft PR #7661) as the MCP-based provider. The underlying need is architectural: users and integrators want **pluggable, swappable memory backends** exposed through the Model Context Protocol, rather than a memory system hard-wired into the agent runtime. The low engagement (3 comments, 0 reactions over four months) suggests either a niche audience or a maintainer-driven design effort rather than broad community demand.

## 5. Bugs & Stability

No bugs, crashes, or regressions were reported or updated in the last 24 hours. There are no open bug issues in today's data window and no fix PRs pending. Stability indicators are neutral due to absence of activity rather than confirmed health.

## 6. Feature Requests & Roadmap Signals

The single signal available is **pluggable memory over MCP** (Issue #7664). Given its `enhancement` label, its tracking-issue format, and the existence of a draft provider crate, this is the most likely candidate for the next substantial capability to land — contingent on PR #7661 being finalized and merged and on the Mnesis Core integration being validated as the first consumer. The explicit mention of "publish the contract" implies a public interface/API commitment, which would be a notable roadmap milestone if completed. Absent any other issues or PRs, no additional features can be predicted from this data.

## 7. User Feedback Summary

The available data is too sparse to derive meaningful user pain points or satisfaction signals. The only observable input is the memory-plugin request thread, which implies a user/integrator desire for **configurable, external memory providers** in agent deployments. No dissatisfaction reports, use-case discussions, or sentiment indicators appear in the 24-hour window.

## 8. Backlog Watch

**Issue #7664** warrants maintainer attention as a backlog item: it has been open since **2026-08-14** (roughly four months), received its most recent update on **2026-12-16**, and has only **3 comments and 0 reactions**. It is a tracking issue tied to a still-draft PR (#7661), meaning progress depends on code that has not yet landed. If the project intends to ship pluggable memory, this thread is the critical path and the one item in this digest that needs active owner follow-through.

- Watch item: [nearai/ironclaw Issue #7664](https://github.com/nearai/ironclaw/issues/7664)

---

**Health note:** With 1 issue update, 0 PR activity, and 0 releases in 24 hours, IronClaw is in a quiet period. The project is not showing regressions or churn, but it is also not demonstrating delivery velocity; the single active architectural thread (pluggable memory via MCP) is the main determinant of near-term progress.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-17

## 1. Today's Overview

QwenPaw shows **very high maintenance velocity** today: 44 issues updated (30 open/active, 14 closed) and 39 PRs touched (21 open, 18 merged/closed), with **zero new releases**. The activity is dominated by bug-fix work rather than feature delivery, with a strong cluster of **v2.3.1 / 2.3.0.post1 regression and upgrade-path issues** (Hub/runtime version skew, plugin dependency loss, security rule enforcement gaps). Several long-standing performance complaints (desktop cold start, memory index concurrency, streaming tool-call parsing) are now matched with open fix PRs, indicating the maintainers are actively converting reports into patches. Overall project health is **active but strained**: the volume of upgrade-related breakage suggests release QA and migration documentation are the weakest links right now.

## 2. Releases

**None.** No new releases in the last 24h. Note for context: the currently dominant deployed versions referenced across today's issues are `2.3.1`, `2.3.1b2/b3`, and `2.3.0.post1`, and a large share of today's reports are **regressions or upgrade failures introduced between 2.2.2.post1 → 2.3.0.post1 → 2.3.1**.

## 3. Project Progress

**Merged/Closed PRs (18 total, notable):**

- [#8398 [CLOSED] fix(desktop): speed up cold start and recover frozen WebView](https://github.com/agentscope-ai/QwenPaw/pull/8398) — addresses desktop cold-start blocking, degraded view, and frozen WebView from #8115.
- [#5417 [CLOSED] fix(server): patch uvicorn get_remote_addr/get_local_addr for Windows ProactorEventLoop](https://github.com/agentscope-ai/QwenPaw/pull/5417) — long-lived Windows Python 3.12 HTTP 500 crash fixed.
- [#7794 [CLOSED] feat(providers): add DeepSeek V4 Flash capabilities](https://github.com/agentscope-ai/QwenPaw/pull/7794) — provider catalog now advertises image input, 1M-token window, reasoning effort.
- [#7795 [CLOSED] fix(skills): expand multi-agent collaboration trigger keywords](https://github.com/agentscope-ai/QwenPaw/pull/7795) — fixes #3113 (skill not selected on first turn).
- [#9266 [CLOSED] fix(plugins): keep register() from changing the parsed plugin manifest](https://github.com/agentscope-ai/QwenPaw/pull/9266) — fixes `DEPENDENCY_ORIGIN_INVALID` on plugin reinstall/update.
- [#8687 [CLOSED] docs(plugins): keep mutable plugin state in plugin-data, not the install directory](https://github.com/agentscope-ai/QwenPaw/pull/8687) — documentation fix for a root cause of plugin data loss during updates.

**Closed issues today** include #7363 (sync-call event-loop freeze / timeout never fires), #9172 (QQ inbound attachment silently dropped), #8115 (desktop cold start / frozen WebView2), #9095 (all `pull_request_target` workflows failing with `startup_failure`), #9279 (mypy `arg-type` errors breaking `pre-commit`), #9270 (task rename auto-cancelled), #9293 (sent message not cleared from console composer), #4678 (slow full-backup).

**Net progress:** performance/desktop stability, CI hygiene, and plugin lifecycle correctness advanced; provider catalog expanded.

## 4. Community Hot Topics

Ranked by comment count:

1. [#7363 [CLOSED] Sync calls freeze the event loop and timeout never fires](https://github.com/agentscope-ai/QwenPaw/issues/7363) — 7 comments. Windows desktop unresponsive 118–135s at startup and ~126s per message. **Underlying need:** blocking I/O on the event loop; users need responsiveness guarantees, not just a timeout parameter.
2. [#8882 [OPEN] Reference-counted archival for long-term memory](https://github.com/agentscope-ai/QwenPaw/issues/8882) — 4 comments. Ties the "Never forgets" README promise to #7571 ("agent keeps forgetting"). **Underlying need:** memory lifecycle semantics (TTL, refcounts, decay) rather than append-only storage.
3. [#9172 [CLOSED] QQ channel inbound attachment download silently swallowed](https://github.com/agentscope-ai/QwenPaw/issues/9172) — 4 comments. Four silent `return None` paths, zero logs. **Underlying need:** observability — users cannot distinguish permission/network/proxy/payload failures.
4. [#9259 [OPEN] Desktop composer keeps submitted text after sending (regression)](https://github.com/agentscope-ai/QwenPaw/issues/9259) — 4 comments. localStorage restore on session route change.
5. [#8092 [OPEN] Content-inspection false positives classified as `bad_request`](https://github.com/agentscope-ai/QwenPaw/issues/8092) — 3 comments. `data_inspection_failed` kills the turn with no retry/fallback across a 12-model chain.
6. [#8115 [CLOSED] Desktop cold start ~11s + WebView2 silent death](https://github.com/agentscope-ai/QwenPaw/issues/8115) — 3 comments.
7. [#9253 [OPEN] SiliconFlow built-in providers reject official `pk-` keys](https://github.com/agentscope-ai/QwenPaw/issues/9253) — 3 comments. Hard-coded `api_key_prefix="sk-"`.
8. [#9285 [OPEN] Show links to modified files when updated multiple times](https://github.com/agentscope-ai/QwenPaw/issues/9285) — 3 comments. Reviewability of evolving specs/designs.

**Hot PRs:** [#9052 streamed tool calls split across deltas](https://github.com/agentscope-ai/QwenPaw/pull/9052), [#9154 pluggable session storage](https://github.com/agentscope-ai/QwenPaw/pull/9154), [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306) / [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) outbound target error classification and replayable reply targets.

## 5. Bugs & Stability

Ranked by severity:

**Critical — security controls silently ineffective**
- [#9243 [OPEN] Four security settings have no effect](https://github.com/agentscope-ai/QwenPaw/issues/9243) — cron jobs skip governance, `denied_tools` ignored, `agent.json` `security` ignored, broken `policy.yaml`. Deny rules and File Guard do not stop tool calls. **No fix PR visible.**
- [#9244 [OPEN] Tool Guard and governance rules lose effect](https://github.com/agentscope-ai/QwenPaw/issues/9244) — HIGH findings overridden, custom rules miss `append_file`, saved rule paths move. **No fix PR visible.**

**High — unbounded context growth / turn-killing**
- [#9295 [OPEN] Compact trigger undercounts CJK-heavy context 5–7×](https://github.com/agentscope-ai/QwenPaw/issues/9295) — 3.49M-token session (42 msgs), 68 consecutive failed requests, 120s first-token timeouts. #7965's media reclamation is gated behind a trigger that the estimator defeats. **No fix PR visible.**
- [#8092 [OPEN] `data_inspection_failed` → `bad_request`, no retry/fallback](https://github.com/agentscope-ai/QwenPaw/issues/8092) — turn killed on benign DevOps content. **No fix PR visible.**
- [#9310 [OPEN] MCP stdio driver: first-connection timeout permanently disables client](https://github.com/agentscope-ai/QwenPaw/issues/9310) — no auto-retry/self-heal; tools silently missing per session. **No fix PR visible.**

**High — upgrade/version-skew breakage (cluster)**
- [#9318 [OPEN] 2.3.0 rejects existing `hub.yaml` (`runtime.docker.gpu` extra input not permitted)](https://github.com/agentscope-ai/QwenPaw/issues/9318) — GPU passthrough silently removed.
- [#9319 [OPEN] Runtime image upgrade recreates `workspace/plugin_runtime`](https://github.com/agentscope-ai/QwenPaw/issues/9319) — installed PawApps stuck at `status=failed`.
- [#9283 [OPEN] Container rebuild wipes `qwenpaw-creator` plugin dependencies](https://github.com/agentscope-ai/QwenPaw/issues/9283) — plugin permanently `failed`.
- [#9316 [OPEN] Hub 2.3.0 console calls `/api/agents/backends`, older runtimes error](https://github.com/agentscope-ai/QwenPaw/issues/9316) — "Agent 'backends' not found in config".
- [#9317 [OPEN] PawApp loader imports plugin before `window.QwenPaw` host API ready](https://github.com/agentscope-ai/QwenPaw/issues/9317) — false "did not register its app route".
- [#9320 [OPEN] `qwenpaw update` hard-coded 8088 probe false positives; uv venvs lack pip](https://github.com/agentscope-ai/QwenPaw/issues/9320) — **fix PR exists: [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322)**.

**Medium — UI/UX regressions**
- [#9259 [OPEN] Composer keeps submitted text (regression)](https://github.com/agentscope-ai/QwenPaw/issues/9259); [#9293 [CLOSED] same symptom on Console](https://github.com/agentscope-ai/QwenPaw/issues/9293).
- [#9302 [OPEN] Legacy migration appends pre-retention history after recent turns](https://github.com/agentscope-ai/QwenPaw/issues/9302) — chat appears to end weeks in the past (no data loss). **Fix PR exists: [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308).**
- [#9249 [OPEN] Same chunk loaded via two URLs crashes history sessions](https://github.com/agentscope-ai/QwenPaw/issues/9249) — `Cannot destructure property 'v'`.
- [#9256 [OPEN] ReMeLight model picker loops `/api/models` every ~100ms](https://github.com/agentscope-ai/QwenPaw/issues/9256).
- [#9303 [OPEN] Message during turn-startup window rejected with raw `no_active_turn` toast](https://github.com/agentscope-ai/QwenPaw/issues/9303).
- [#7841 [OPEN] Console UI loads before backend ready](https://github.com/agentscope-ai/QwenPaw/issues/7841) — **fix PR exists: [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305)**.
- [#9253 [OPEN] SiliconFlow `pk-` keys rejected](https://github.com/agentscope-ai/QwenPaw/issues/9253).

**Fix PRs open for stability:** #9322 (update probe), #9305 (plugin readiness), #9308 (migration order), #9197 (Windows verbatim paths), #9272 (Windows plugin startup stalls), #9313 (memory index single-flight), #9052 (streamed tool calls).

## 6. Feature Requests & Roadmap Signals

- [#8882 Reference-counted archival for long-term memory](https://github.com/agentscope-ai/QwenPaw/issues/8882) — TTL/refcount/decay for distilled memory. Strong candidate for a memory-focused release; pairs with #7571.
- [#9323 Skill catalog budget, diagnostics, and on-demand loading](https://github.com/agentscope-ai/QwenPaw/issues/9323) — 89 skills ≈ 22.6k chars injected every turn, exceeding all workspace prompt files combined. Likely near-term: budget stats + description lint are low-risk.
- [#4439 Plugin-form integration of external memory systems (e.g. hindsight)](https://github.com/agentscope-ai/QwenPaw/issues/4439) — open since May, aligns with the pluggable-storage direction in [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154).
- [#9285 Persistent links to repeatedly-modified files](https://github.com/agentscope-ai/QwenPaw/issues/9285) — reviewability of evolving artifacts.
- [#4678 [CLOSED] Full-backup optimization](https://github.com/agentscope-ai/QwenPaw/issues/4678) — parallelization for 800MB+ workspaces; closed today, worth tracking whether it lands as a PR.

**Prediction:** the next minor version is most likely to carry (a) session storage pluggability (#9154), (b) memory lifecycle/archival semantics (#8882), and (c) skill catalog budgeting (#9323) — all three reduce fixed per-turn overhead, which is the recurring theme.

## 7. User Feedback Summary

**Pain points, in users' own framing:**
- *"The agent keeps forgetting what matters while stale entries pile up."* — memory has no lifecycle; the "Never forgets" promise is unmet.
- *"The robot goes silent — I sent an image and it received an empty message."* — silent failure paths with zero logs make self-diagnosis impossible.
- *"I have to scroll up to find the file."* — long sessions lose artifact traceability.
- *"My security rules are configured but tool calls still run."* — trust erosion; four documented protections are inert.
- *"A 42-message session hit 3.49M tokens and failed 68 requests in a row."* — context accounting is broken for CJK-heavy workloads, and the compact trigger cannot save you.
- *"Upgrading broke my deployment."* — repeated across Hub, runtime image, container rebuild, and PawApp loading; users are effectively beta-testing upgrade paths.

**Satisfaction signals:** fast closure of long-standing reports (#7363, #8115, #5417, #4678) and a healthy stream of community PRs (multiple first-time and external contributors: `lumpen-mya`, `pulkitchowdry`, `aiyili`, `hongxicheng`, `zhangkom`).

**Dissatisfaction signals:** regression density in 2.3.x, silent-failure design patterns, and security features that do not enforce.

## 8. Backlog Watch

Long-open or under-attended items needing maintainer attention:

- [#4439 External memory system plugin integration](https://github.com/agentscope-ai/QwenPaw/issues/4439) — open since **2026-05-16**, only 2 comments, no maintainer response visible.
- [#4678 Full-backup optimization](https://github.com/agentscope-ai/QwenPaw/issues/4678) — open since 2026-05-26, closed today but no linked optimization PR; risk of the underlying slowness persisting.
- [#8882 Reference-counted memory archival](https://github.com/agentscope-ai/QwenPaw/issues/8882) — open since 2026-11-24, well-argued, 4 comments, **no linked PR**.
- [#8092 `data_inspection_failed` misclassification](https://github.com/agentscope-ai/QwenPaw/issues/8092) — open since **2026-10-03**, 3 comments, no fix PR; kills turns in production.
- [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) / [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244) Security enforcement gaps — filed 2026-12-13, security-relevant, **no fix PR**.
- [#9310 MCP stdio permanent client disable](https://github.com/agentscope-ai/QwenPaw/issues/9310) — no self-heal; silently degrades agent capability across sessions.
- [#9154 Pluggable session storage](https://github.com/agentscope-ai/QwenPaw/pull/9154) — `size/XXXL`, under review since 2026-12-08; large surface area, likely needs sustained reviewer bandwidth.
- [#9052 Streamed tool-call recovery](https://github.com/agentscope-ai/QwenPaw/pull/9052) — open since 2026-12-03, `size/XL`, fixes a real streaming correctness bug; awaiting review.

**Health note:** the ratio of open security/correctness issues without linked fix PRs (#9243, #9244, #9295, #8092, #9310) is the main risk indicator. Upgrade-path breakage (#9316–#9320) is a cluster that would benefit from a single coordinated migration/compat fix rather than per-issue patches.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-17

## 1. Today's Overview

ZeroClaw remains in a high-activity, pre-release hardening phase with **23 issues** and **50 PRs** touched in the last 24 hours, but **zero new releases**. The day's activity is dominated by a large, long-running **Goal V1 PR stack** by `vrurg` (9+ interlinked draft PRs) and a cluster of **memory subsystem bugs** (Qdrant, SQLite, Markdown backends) that together suggest the memory layer is the project's current stability weak spot. Only **1 issue** closed and **4 PRs** merged/closed, so the merge-to-activity ratio is low — most work is still in review or draft. Two S1 (workflow-blocking) issues are open, and at least one S0 (data-loss) issue is unresolved, indicating stability work is not yet keeping pace with feature development. Overall project health is **active but backlog-heavy**, with high reviewer load concentrated on a few large XL PRs.

---

## 2. Releases

**No new releases in the last 24 hours.** The latest line in flight is **v0.9.2** (schema V4), referenced in [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258), with v0.9.1 and v0.8.7 still receiving backported bug reports. No migration or breaking-change notes to report today.

---

## 3. Project Progress

Only **4 PRs were merged/closed** and **1 issue closed** in the last 24h — a light merge day relative to the 50 PRs touched.

**Closed:**
- [#11944](https://github.com/zeroclaw-labs/zeroclaw/issues/11944) — *forget SOP `run_revisions` entries when a run's start is rolled back* (runtime integrity fix). ✅
- [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) — *feat(agent): summarize older turns when the context window fills up* — closed (not merged; marked `needs-author-action`/`needs-maintainer-review`). This is significant: it is the second attempt to restore context compaction after the feature was ripped out in #8196, paralleling open issue [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780).
- [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) — *feat(runtime): opt-in turn-end summary compaction* — closed. Together with #12038, **both competing context-compaction PRs were closed today**, leaving the token-budget compaction gap unresolved in the merge queue.

**Advanced (still open):**
- Memory backend hardening: [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) (prevent reindex restoring cleared memories) and [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) (allow in-place SQLite updates at quota limits).
- New **private webapp chat channel** MVP and follow-ons: [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313), [#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330) (PWA), [#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316) (history retention), [#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315) (Markdown rendering).
- New **Hindsight memory backend**: [#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369) with scheduled retention.

---

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) — stopping agent mid-work erases tool calls/thinking from context | 10 | Highest-engagement issue; P1, `risk:high` |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) — restore proactive token-budget context compaction | 6 | Long-running architecture gap, now in-progress |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) — reliable split inbound message merging | 4 | Cross-channel UX reliability |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) — OpenAI-compatible `image_gen` endpoint | 3 | Self-hosted/operator demand |

**Underlying needs analysis:** The top two hot topics are both **context-continuity** problems — users are frustrated that agent state (tool calls, reasoning, compaction behavior) is either discarded on interruption (#8794) or not preserved at all across long sessions (#10780). This points to a systemic gap: ZeroClaw's context management is currently message-count-based and lossy, and the community is actively coalescing around fixing it. The high comment count on a July issue (#8794, created 2026-07-07) still open in December signals a **persistent, unresolved user pain point**, not a fresh report.

On the PR side, `vrurg`'s **Goal V1 proposal stack** ([#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885), [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886), [#11887](https://github.com/zeroclaw-labs/zeroclaw/pull/11887), [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888), [#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889), [#13371](https://github.com/zeroclaw-labs/zeroclaw/pull/13371), [#13373](https://github.com/zeroclaw-labs/zeroclaw/pull/13373)) is the single largest review surface, spanning nearly every component and all providers. These are all `draft` and densely dependency-chained — a **maintainer review bottleneck risk**.

---

## 5. Bugs & Stability

Ranked by severity (data from issues updated 2026-12-16/17):

**S0 — Data loss / security:**
- [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) — **Qdrant memory update deletes old note before writing new one; failed write loses it.** `store_with_agent` does delete-then-write as two requests. No fix PR referenced. ⚠️ Critical.

**S1 — Workflow blocked:**
- [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) — stopping agent mid-work erases tool calls/thinking from context. `risk:high`, 10 comments, still open since July.
- [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) — **Gemini top-level tool arguments silently discarded** (new today, 0 comments). Provider-fragmentation bug.

**S2 — Degraded behavior (new or updated today):**
- [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) — `zeroclaw` shell commands ignore `--config-dir`, fall back to `~/.zeroclaw`.
- [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) — concurrent memory stores exceed `max_entries_per_category`/`namespace` (race condition). Fix PR: [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393).
- [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) — `memory reindex` restores cleared SQLite entries. Fix PR: [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399). ✅
- [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) — transient MCP failure at channel startup leaves agent without MCP tools; `/health` stays green (observability gap).
- [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) — PairingDialog caps at 6 digits while policy defaults to 32.
- [#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) — shell policy refuses valid quoted heredocs.
- [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) — retrying older release can **downgrade** Scoop bucket.
- [#13427](https://github.com/zeroclaw-labs/zeroclaw/issues/13427) — Telegram approval callback honors action never presented on card (approval-integrity).
- [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) — Streamable HTTP MCP treats notification as response.

**Memory subsystem pattern:** 4 of today's bugs (#13377, #13379, #13390, #13389, #13412) are memory-backend issues, three by the same reporter (`yakumo-hx`). Two already have fix PRs. The memory layer is clearly the **most active stability battleground** this week.

---

## 6. Feature Requests & Roadmap Signals

**Likely candidates for v0.9.2 / near-term:**
- **Model switching & live settings on schema V4** — [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) explicitly targets **v0.9.2**, with PRs in review. *(Strong signal)*
- **Self-hosted OpenAI-compatible `image_gen`** — [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217), operator/self-hosting demand.
- **Context compaction restoration** — [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) is `in-progress`/`accepted`; but with both compaction PRs (#12038, #13123) closed today, timeline is uncertain.
- **Private webapp chat channel + PWA** — large active PR cluster (#13313/13330/13316/13315); likely a headline v0.9.x feature.
- **Per-channel inbound message debouncing** — [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553), accepted.
- **Copy button for code blocks** — [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452), low-cost dashboard UX.

**Prediction:** The next release will most likely highlight **model switching (schema V4)**, the **Ghost/private webapp channel**, and **memory backend fixes**. Context compaction may slip to a later cycle given today's double PR closure.

---

## 7. User Feedback Summary

**Pain points:**
1. **Context/state loss on interruption and overflow** — dominant theme (#8794, #10780). Users lose tool calls, reasoning, and history; the documented compaction surface (#8196 removal) has been inert.
2. **Memory backend fragility** — multiple data-integrity failures (delete-before-write, reindex restoring cleared data, quota races, encoding failures with UTF-16LE logs, Markdown backend not showing workspace entries). Users are clearly *relying* on memory for real workflows.
3. **Config/observability gaps** — shell tool ignoring `--config-dir` (#13259); `/health` green while MCP tools are dead (#12767); pairing dialog UX mismatch (#12783).
4. **Provider fragmentation** — Gemini tool-call argument handling (#13458); Telegram approval integrity (#13427).

**Use cases surfacing:** self-hosted deployments (Kubernetes containers, self-hosted image servers, private web chat for E2EE-conscious users), multi-channel operation (Signal, Telegram, WhatsApp, Matrix, webapp), and long-running agent workflows with memory persistence.

**Satisfaction signal:** Users are engaged and contributing detailed, well-structured bug reports (especially `yakumo-hx`, `JordanTheJet`, `evanjrowley`), and feature PRs are arriving from the community (`nicois`, `Nicfox77`) — a healthy contributor base. Dissatisfaction is concentrated on **reliability of context and memory**, not on missing features.

---

## 8. Backlog Watch

Items needing maintainer attention (aged, high-impact, or stalled):

- [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) — **Open since 2026-07-07**, P1, `risk:high`, 10 comments, still unfixed. The single oldest high-severity active bug; deserves a status update or owner.
- [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) — Open since 2026-09-11; `in-progress` but both attempted PRs (#12038, #13123) closed today. Risk of stalling — clarify the accepted approach.
- [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) & the **Goal V1 stack** ([#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885), [#11887](https://github.com/zeroclaw-labs/zeroclaw/pull/11887), [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888), [#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889)) — open since **2026-10-19**, all drafts, densely chained, touching every subsystem. High merge risk and a significant reviewer burden; needs maintainer triage or a phased merge plan.
- [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) and [#11829](https://github.com/zeroclaw-labs/zeroclaw/issues/11829) — open since 2026-10-17, low-comment CI/plugin tasks (drop fragile release-workflow digest assertion; confirm plugins work in notarized macOS app). Small but gate-quality items.
- [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) — open since 2026-10-22, CI safety guard (refuse Docker Publish of non-release refs). Zero comments; quick win for release safety.
- [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) — **S0 data-loss bug with no fix PR yet**; should be prioritized despite being only 3 days old.

---

*Digest generated from GitHub activity metadata for zeroclaw-labs/zeroclaw on 2026-12-17. All links point to the public repository.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*