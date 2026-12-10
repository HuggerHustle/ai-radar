# OpenClaw Ecosystem Digest 2026-12-10

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-10 09:24 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-10

## 1. Today's Overview

OpenClaw remains in a high-velocity but stability-strained phase. In the last 24 hours, 500 issues and 500 PRs were touched, with 385 issues still open/active and 326 PRs open — a healthy merge throughput (174 merged/closed) but a growing backlog of unresolved crash and performance reports. Two releases shipped (v2026.12.7 stable and v2026.12.9-beta.2), both focused on reinstall/update resilience rather than new features. The dominant theme across today's activity is **startup and lifecycle reliability**: Gateway event-loop blocking, `doctor` hangs, memory bloat, and SQLite session-state stalls recur across many top-commented issues, several of which are P0/P1 and date back to September–October with no fix PR yet. Overall project health is **active but regression-heavy** — maintainers are landing fixes, but the volume of long-lived P0/P1 crash-loop reports suggests stability debt is outpacing resolution.

## 2. Releases

**v2026.12.9-beta.2** (beta)
- **Git reinstall preserves unpushed commits** when reinstalling from a branch (#216574, #216559) — credits @RomneyDa, @daniel-lxs.
- **Package update rollback**: if the system service cannot start the new Gateway, the previous version is restored (#215144) — credits @obviyus.
- Backup-related improvements (release note truncated in source data).
- No explicit breaking changes or migration steps documented.

**v2026.12.7** (stable)
- 209 commits · 178 pull requests · 50 contributors.
- Release notes and changelog published at `docs.openclaw.ai/releases/...`; no breaking changes noted in the provided excerpt.

**Assessment:** Both releases are conservative — they harden the install/update path rather than introduce features. The rollback-on-failed-start behavior in beta.2 is a meaningful reliability improvement, likely motivated by the many "update keeps Gateway stopped" reports (e.g., #181662).

## 3. Project Progress

Today's merged/closed activity (174 PRs merged/closed; selected highlights):

- **#217494 [CLOSED]** `fix(google): distinguish Ultra plan refusals from spent allowance` — improves Google AI Ultra error clarity (#217063). Closed same day.
- **#217512 [CLOSED]** `fix(auth): live Gateway auth reads, profile-id API-key updates, and 401 provenance` — addresses auth-profile/env-var conflicts on shared Gateways.
- **#215467 [CLOSED]** `fix: stop ChatGPT Code Mode turns from stalling on blank exec input` — resubmission of #214982; fixes stalled turns on `openai-chatgpt-responses`.
- **#170261 [CLOSED]** Matrix draft-streaming final-reply delivery feature request — closed (stale).
- **#210913 [CLOSED]** Google AI Ultra OAuth 403 `access_denied` bug — closed after Google verification handling.
- **#210736 [CLOSED]** memory-provenance "sticky latch" (untrusted MEMORY.md/USER.md can't be re-trusted) — closed, though the underlying concern persists in open issues (#205456, #209164, #210881).

**Advancing areas:** Google/Gemini auth recovery, auth-profile reads, Control UI sidebar polish (multiple PRs from @vyctorbrzezowski and @roboclaw-bot), and Codex/ChatGPT turn handling. Memory provenance remains a contested area — several related issues closed but replacements opened.

## 4. Community Hot Topics

Ranked by comment count (last 24h):

1. **#160959 [OPEN, P0]** — *Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression)* · 90 comments · [link](https://github.com/openclaw/openclaw/issues/160959). The single hottest thread. Root cause: plugin generation capture blocks the event loop at startup and on model-runtime republish. Labeled `diamond lobster`, `crash-loop`, needs maintainer review.
2. **#178359 [OPEN, P1]** — *`doctor --fix --non-interactive` idles 15+ min with no output, never reaches agent DB repair (macOS)* · 38 comments · [link](https://github.com/openclaw/openclaw/issues/178359).
3. **#192547 [OPEN, P2]** — *Reduce Gateway startup memory on constrained ARM64 hosts* · 32 comments · [link](https://github.com/openclaw/openclaw/issues/192547). 1 GiB cgroup OOM before first model response.
4. **#168955 [CLOSED, P2]** — *Startup regression 2026.10.1: ready ~1030s vs ~410s (Windows)* · 25 comments · [link](https://github.com/openclaw/openclaw/issues/168955).
5. **#205456 [OPEN, P2]** — *How to re-trust MEMORY.md/USER.md after memory provenance marks them untrusted* · 21 comments · [link](https://github.com/openclaw/openclaw/issues/205456).
6. **#187900 [OPEN, P1]** — *`doctor` hangs indefinitely at startup on Linux (all modes)* · 21 comments · [link](https://github.com/openclaw/openclaw/issues/187900).

**Underlying needs:** The community is signaling two systemic problems — (a) **startup/lifecycle blocking** (event loop, plugin capture, doctor hangs) that makes the Gateway feel unreliable on self-hosted and constrained hosts, and (b) **memory-provenance UX** where a single untrusted write silently quarantines core files with no documented recovery. Both are high-engagement because they block daily use, not edge cases.

**Notable PRs:** #216651 (`feat(acp): support Google Antigravity CLI` — XL, compatibility/session-state risk), #216815 (`keep personal-profile media working through Tailscale` — security-sensitive), #217526 (`accept bounded provider retry schedules`).

## 5. Bugs & Stability

Ranked by severity; fix-PR presence noted where visible.

**P0 / crash-loop / release-blocker:**
- **#160959** — Gateway event-loop block for minutes on large plugins. No new fix PR (`no-new-fix-pr`). *Top priority.*
- **#152981** — Gateway startup hangs ~17 min at `sidecars.model-runtime`, then times out (workspace plugins). `needs-live-repro`.
- **#162211** — Startup blocks event loop 40–200s; health monitor misreads stall as disconnect → restart loop.
- **#141413** — macOS app omits token for local Gateway using SecretRef (auth-provider). No fix PR.
- **#148307** — `database is locked` on agent DB; 464 MB DB, session reclamation exceeds 5s busy timeout.
- **#138409** — `gateway-active-work` drain counts controller session as blocker → deadlock on plugin updates.
- **#203134** — Session wedged on "SQLite session entry changed before lifecycle upsert"; only restart clears.
- **#216472** — Doctor refuses FTS tables (`SqliteSchemaMismatchError`); `not-repro-on-main`, fix shape clear.
- **#195030** — `claude-cli` conversation wedged after in-process Gateway restart.

**P1:**
- **#178359** — `doctor --fix` idles 15+ min (macOS). `needs-info`.
- **#187900** — `doctor` hangs indefinitely on Linux, all modes.
- **#182369** — Gateway RSS grows ~0.1 GiB/h off-heap; internal monitor never fires.
- **#144336** — Deferred config-reload restart (SIGUSR1) fails shutdown step.
- **#148789** — Model fallback chain exhausts all candidates on harness-level session failure, misattributes to last model.
- **#159858** — ~650 MB worker heap resident at steady state on small hosts; no idle release.
- **#183802** — Agent SQLite transaction completion stalls 35–61s.
- **#193150** — memory-core "Dreaming Promotion" cron emits no progress → false stuck-session aborts nightly.
- **#211784** — Cold transcript selection takes 5–130s per pass on 2026.12.1.
- **#134446** — exec SecretRef rejects root-owned commands → `/usr/bin/security` (macOS keychain) unusable.

**P2 (notable):** #181662 (npm update keeps Gateway stopped ~19 min), #166526 (idempotent Doctor ~473s vs 60s budget), #216656 (iOS Mermaid renders as source), #216827 (Control UI "unknown session catalog: pi"), #216203 (CLI ignores `~/.config/openclaw/gateway.env` unless `~/.openclaw/.env` exists).

**Pattern:** A large share of top bugs trace to **blocking synchronous work** (plugin capture, doctor preparation, transcript reads, Git subprocesses) and **SQLite contention/lifecycle races**. Several have PRs in flight (e.g., #217541 keeps baseline prep responsive during Git input; #217542 repairs legacy session entries on PostgreSQL; #217538 releases disk after archived session scans), but the P0 event-loop/plugin issues (#160959, #162211, #152981) lack fix PRs.

## 6. Feature Requests & Roadmap Signals

High-signal requests:

- **#6615** — *Denylist support for exec-approvals* (16 comments, 👍8). "Allow everything except X." Strong demand for policy flexibility.
- **#76493** — *Allow SecretRef objects in `mcp.servers[].env` schema* (👍6). Security best-practice blocked by schema.
- **#209164 / #209747 / #210901** — memory-provenance cluster: quarantine the *change* not the file; per-MCP-server taint opt-out; non-owner turns recorded untrusted. These read as a coordinated design push.
- **#217189** — *Configure and preview model catalogs by role or person* (11 comments). Shared-Gateway admin need.
- **#137110** — *Telegram sendDice support* for the message tool. Small, self-contained, likely a good first-fix candidate.
- **#143387** — Android notification QoL (session-aware alerts, cross-device suppression) — proposal only, not being pursued.
- **#187972** — Codex native replay: preservation-safe pre-relay image budget (33.5 MB relay limit).

**Prediction for next version:** Given the beta.2 focus and PR pipeline, the most likely near-term landings are auth-recovery fixes (#217537, #217536), provider retry schedules (#217526), Control UI/sidebar polish (#217544, #217547, #216971), and possibly the memory-provenance design changes if maintainers reach product decision. The exec-approval denylist (#6615) and SecretRef-in-MCP-env (#76493) are long-standing, high-upvote items that *could* be batched into a security/config release.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update/reinstall anxiety** — multiple reports of Gateways left stopped ~19 min during `activating` (#181662), slow `npm update`, and macOS app aborting on its own pending update trial (#214279). The beta.2 rollback feature directly responds to this.
- **`doctor` is a liability, not a tool** — hangs on Linux (#187900), idles 15+ min on macOS (#178359), takes ~473s idempotently (#166526), never exits after finishing (#196210). Users describe rehearsing upgrades on clones because they don't trust it.
- **Startup is slow and memory-hungry** — 40s–17min startup stalls, ARM64 OOM (#192547), off-heap RSS growth (#182369), ~650 MB idle worker heap (#159858).
- **Memory provenance is confusing and destructive-feeling** — users lose MEMORY.md/USER.md from context after one untrusted write and cannot restore trust (#205456, #210881, #210736). One commenter notes the docs' restore path doesn't work.
- **Session deadlocks** — `database is locked`, wedged sessions requiring full restart, `ask_user` never delivering on Telegram (#140085).

**Positive signals:** Users are deeply engaged (detailed repros, environment specs, AI-agent-assisted reports), and maintainers are responsive on auth/Google issues (same-day closes). The community clearly runs OpenClaw in real production (family gateways, cron-heavy setups, Discord/Telegram/WhatsApp at scale), which is why stability regressions hit hard.

## 8. Backlog Watch

Long-unanswered or stalled items needing maintainer attention:

- **#160959 (P0, since 2026-09-29, 90 comments)** — Top-voted crash-loop issue with `no-new-fix-pr` and `needs-maintainer-review`. This is the clearest candidate for a maintainer-owned fix or an explicit roadmap commitment.
- **#152981 (P0, since 2026-09-19)** — 17-min startup hang; `needs-live-repro`. Needs reproduction help or a targeted instrumentation patch.
- **#6615 (👍8, since 2026-02-01)** — exec-approvals denylist; `needs-product-decision` + `needs-security-review`. Nearly 10 months old with strong support.
- **#76493 (👍6, since 2026-05-03)** — SecretRef in MCP env; `needs-security-review`. Blocks security-conscious deployments.
- **#134446 (P1, security, since 2026-08-31)** — macOS keychain SecretRef unusable; `needs-product-decision` + `needs-security-review`. Gateway won't start for affected users.
- **#84865 (since 2026-05-21)** — user-switched model has no fallback chain → session deadlock on provider outage. `fix-shape-clear` but unassigned.
- **#159858 (P1, since 2026-09-27)** — idle worker memory release on small hosts; `fix-shape-clear`, `needs-product-decision`.
- **#138409 (P0, since 2026-09-04)** — plugin-update deadlock via `gateway-active-work` drain; marked `blocked-by-design`, which itself warrants a design review.

**Recommendation:** The maintainer team should triage the P0 event-loop/startup cluster (#160959, #162211, #152981) as a single workstream, since they likely share a root cause (synchronous plugin/runtime capture). The memory-provenance design cluster (#205456, #209164, #209747, #210901, #210881) also needs a single product decision rather than piecemeal fixes, as closing individual issues keeps spawning replacements.

---
*Digest generated from GitHub activity data for 2026-12-10. Comment counts and labels reflect the provided snapshot; some release-note text was truncated in the source data.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent OSS Ecosystem
**Date: 2026-12-10** | Projects analyzed: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent OSS landscape is bifurcated between **high-velocity, community-driven projects** (OpenClaw, QwenPaw, ZeroClaw) and **projects exhibiting maintenance fatigue** (IronClaw, and to a lesser degree Hermes Agent which is gated behind heavy CI/stabilization work). Across the active cohort, the dominant engineering themes have shifted from feature accretion to **runtime reliability, session-state integrity, and lifecycle hardening** — a classic signal that the ecosystem is moving from "can it do X?" to "can I trust it in production?". The presence of four distinct Claw-family derivatives (OpenClaw, IronClaw, QwenPaw, ZeroClaw) plus Hermes Agent suggests consolidation pressure is imminent; differentiation is currently via **channel coverage, provider breadth, deployment topology (local vs. multi-tenant), and session/memory durability**. Security posture and migration fidelity have emerged as first-class concerns in every active project this cycle.

---

## 2. Activity Comparison (24h snapshot, 2026-12-10)

| Project | Issues touched | PRs touched | Open backlog | Merged/Closed | Releases | Health Score¹ | Trajectory |
|---|---|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | 385 issues / 326 PRs | 174 | v2026.12.7 (stable), v2026.12.9-beta.2 | **6.5 / 10** | Active but regression-heavy |
| **Hermes Agent** | 50 | 50 | Moderate | 12 PRs | 2 canaries (**both red CI**) | **6.0 / 10** | Stabilizing, CI-blocked |
| **QwenPaw** | 35 | 47 | Moderate | 19 PRs / 13 issues | None | **7.5 / 10** | High-velocity maintenance |
| **ZeroClaw** | 36 | 50 | Moderate | 7 PRs / 11 issues | None | **7.0 / 10** | Active hardening, high-sev backlog |
| **IronClaw** | 2 | 1 | 1 open PR | 0 | None (last: 2026-09-29) | **2.0 / 10** | Stalled (~91 days no commit) |

¹Health score is a composite of merge throughput, unresolved P0/S1 issues, release cadence, and contributor responsiveness. Scores are relative, not absolute.

**Key observations:**
- **OpenClaw operates at ~10× the raw activity** of peers but carries the largest absolute backlog of P0/P1 crash-loop issues — high throughput masking stability debt.
- **Hermes Agent** is the only project cutting canaries today, but both are red (8 failing CI jobs) — a release-process maturity concern.
- **QwenPaw and ZeroClaw** show the cleanest activity-to-resolution ratios; both are closing bugs with fix PRs at healthy rates.
- **IronClaw** has effectively exited active development; the community is now publicly questioning governance (Issue #8177).

---

## 3. OpenClaw's Position

**Advantages vs. peers:**
- **Ecosystem gravity.** OpenClaw functions as the de-facto reference implementation; peer projects (ZeroClaw, QwenPaw) build **migration tooling from OpenClaw** (e.g., ZeroClaw `migrate openclaw`), confirming it as the incumbent.
- **Release cadence.** Only OpenClaw shipped a stable release in this window; peers either cut red canaries (Hermes) or no releases (QwenPaw, ZeroClaw, IronClaw).
- **Contributor throughput.** 174 merged PRs/day versus 7–19 for peers — ~10–25× peer merge volume.
- **Channel and provider breadth.** Matrix, Telegram, Discord, WhatsApp, Google AI Ultra, Anthropic, Codex/ChatGPT endpoints — the widest integration surface in the cohort.

**Technical approach differences:**
- Centralized **Gateway architecture** with plugin/runtime capture at startup — the root cause of its dominant P0 event-loop blocking bugs (#160959, #162211, #152981).
- **Memory provenance subsystem** (MEMORY.md/USER.md trust state) is unique to OpenClaw; no peer replicates this, and its UX is currently the second-largest pain cluster.
- SQLite-backed session state with observable contention (`database is locked`, #148307, #203134) — ZeroClaw uses a comparable SQLite model but with better-scoped session reclamation.

**Community size comparison:** OpenClaw's 90-comment P0 thread (#160959) alone exceeds the total daily comment volume of QwenPaw and ZeroClaw combined. OpenClaw operates at **roughly 5–10× the community scale** of peers, but so does its unresolved-defect surface.

---

## 4. Shared Technical Focus Areas

Requirements emerging across **multiple independent projects** — the strongest signal that these are ecosystem-level, not project-specific, problems:

| Theme | OpenClaw | Hermes | QwenPaw | ZeroClaw | IronClaw | Specific Need |
|---|---|---|---|---|---|---|
| **Session-state integrity** | #203134, #148307 (SQLite wedges) | #166351, #164553, #162011 (Desktop transcript loss, silent model switch) | #8979 (orphaned chats) | #8794 (context erased on stop) | — | **Context must survive interruption, restart, and compression.** |
| **Silent failure modes** | #210881, memory provenance | #167354 (`storage_unavailable`) | #9100, #9184 (errors reported as success) | #13133 (Slack 28h silent outage), #12035 (ignored config) | — | **Errors must be surfaced distinctly from success.** |
| **Migration / upgrade fidelity** | #181662 (update leaves Gateway stopped) | #156874 (backups become `.incomplete.zip`) | #9061 (30× DB bloat post-upgrade) | #13172 (memory split), #13152 (channels dropped) | — | **Upgrades must not silently reshape state.** |
| **Provider parity / fallback** | #76493 (SecretRef in MCP env) | #159735 (429 retry hints ignored) | #9183 (403 not treated as fallback), #9052 (tool-call ID collision) | #13217 (image endpoint parity) | #8178 (MiniMax discovery) | **Provider abstraction must be complete and uniform.** |
| **Security posture** | #134446 (macOS keychain unusable), #6615 (exec denylist) | #167162 (Skills Guard false positive) | #8880 (skill scanner warn-mode fail-open) | #12126 (Windows UNC credential leak), #13233 (RUSTSEC scan fail) | — | **Security controls must default safe, not fail open.** |
| **Storage / resource growth** | #182369 (off-heap RSS ~0.1 GiB/h), #159858 (650 MB idle heap) | — | #9061 (6 GB DB), #9181 (OOM misclassified) | #10073 (log rolling across segments) | — | **Long-lived instances must not leak or bloat.** |
| **Non-English / i18n parity** | — | #105163 (English-only stall guard) | — | — | — | **Core reliability logic must be locale-independent.** |

**Cross-cutting insight:** *Silent failure* appears in **all four active projects** as a top user complaint. This is the defining UX anti-pattern of the current agent ecosystem.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|---|---|---|---|---|---|
| **Feature focus** | Widest integration surface; memory provenance as differentiator | Context/doc-chain durability; Desktop-first | Enterprise runtime separation; multi-channel deployment | Runtime modularity; Goal Mode; plugin webhooks | Minimal — maintenance stalled |
| **Target users** | Power users, multi-channel self-hosters, family/cron gateways | Desktop-centric prosumers, mobile beta users | Enterprise/team deployments (Feishu, WorkMate, Platform-Worker) | Developer-forward, plugin extensibility seekers | Unclear; legacy self-hosters |
| **Architecture** | Centralized Gateway + plugins + SQLite session state | Desktop client + gateway; session/route persistence layer | Pluggable session storage (in review) | Rust modular crates (`zeroclaw-runtime` split tracker) | Rust-based; unclear current direction |
| **Language / stack** | TypeScript/gateway-centric | Multi-surface (Desktop, Ink TUI, Classic CLI) | Python-based | Rust (Clippy-enforced hygiene) | Rust |
| **Enterprise readiness** | Medium (auth headaches) | Low-medium (multi-tenant OIDC in flight) | **High** (WorkMate, Platform-Worker, universal remote tool exec) | Medium (Azure identity auth pending 6 months) | — |
| **Distinctive bet** | Memory provenance & plugin ecosystem | Context durability through compression | Runtime/tool-environment separation | Rust safety + rewrite of Claw lineage | None declared |

**Strategic read:** QwenPaw is the only project explicitly targeting **enterprise team deployment** (#9143, #9130, #9154). OpenClaw owns the prosumer mind-share. ZeroClaw is positioning as the **Rust-safety alternative** to OpenClaw, including a migration path. Hermes is betting on **context/memory as the product** — the same bet as OpenClaw, but from a Desktop-first angle.

---

## 6. Community Momentum & Maturity

**Activity tiers (24h):**

- **Tier 1 — Hyper-scale, regression-strained:** OpenClaw (500/500 touch volume). Mature feature set, **eroding stability trust**. Trending: burnout risk among maintainers given P0 dormancy since September.
- **Tier 2 — High-velocity, stabilising:** QwenPaw (35 issues / 47 PRs), ZeroClaw (36/50). **Healthy merge discipline**, evidenced by fix-PR-to-bug ratios. ZeroClaw shows the fastest architectural maturation (crate splits, lint gates, config-schema hygiene). QwenPaw shows fastest bug-closure velocity.
- **Tier 2.5 — Stabilising, CI-blocked:** Hermes Agent (50/50). Mature codebase with heavy dead-code cleanup today (#167323 deleted 624 lines), but **release process is not green** — a maturity gap relative to QwenPaw/ZeroClaw.
- **Tier 3 — Stalled / governance-questioned:** IronClaw (2/1). Effectively dormant.

**Maturity signals:**
- **Highest maturity:** OpenClaw (feature-complete, but strained), ZeroClaw (disciplined engineering process).
- **Fastest iteration:** QwenPaw and ZeroClaw (bug closure within 24–72h).
- **Highest risk:** IronClaw (abandonment), OpenClaw (P0 dormancy), Hermes (red canaries shipped publicly).

---

## 7. Trend Signals (Value for AI Agent Developers)

1. **Session/state durability is the new moat.** Every active project's top user-engagement issue touches context loss, hidden messages, or unrecoverable session wedges. **Build idempotent, observable, resumable session state from day one.** OpenClaw (#203134), Hermes (#166351), QwenPaw (#8979), ZeroClaw (#8794) all pay the price for retrofitting this.

2. **Silent failure is the ecosystem's dominant UX anti-pattern.** Errors surfacing as success (QwenPaw #9100, #9184), silently dead sockets (ZeroClaw #13133), ignored config (ZeroClaw #12035), discarded model switches (Hermes #164553). **Design for loud failure by default.** This is the single highest-leverage differentiator a new entrant can adopt.

3. **Migration fidelity is now table-stakes for adoption.** ZeroClaw is actively building OpenClaw migration tooling, and its migration bugs (#13172, #13152) are top-priority reliability issues. **If you're a derivative, migration fidelity is your first impression.**

4. **Provider abstraction is a correctness surface, not plumbing.** Tool-call deltas split across streams (QwenPaw #9052), 403s not treated as fallback (QwenPaw #9183), 429 retry hints ignored (Hermes #159735), SecretRef unsupported in MCP env (OpenClaw #76493). **Treat providers as hostile and incomplete; encode fallback chains and capability probes.**

5. **Configuration must fail-closed and validate at use.** Skill scanners defaulting to `warn` on CRITICAL (QwenPaw #8880), never-consumed config keys (ZeroClaw #12035), fail-open timeouts — security-relevant failures are accumulating across all projects. **Default to deny, validate both schema and runtime consumption.**

6. **The Claw lineage is fragmenting — differentiation is now about deployment topology.** OpenClaw (prosumer multi-channel), ZeroClaw (Rust safety), QwenPaw (enterprise runtime separation), IronClaw (stalled). **New entrants should pick a vertical (enterprise, safety, or vertical channel) rather than compete on general capability.**

7. **Long-run resource discipline is under-served.** Off-heap growth (OpenClaw #182369), 6 GB transcript DBs (QwenPaw #9061), 650 MB idle heaps (OpenClaw #159858). **Agents are long-lived daemons now; memory and disk must have explicit reclamation budgets, not implicit GC hope.**

8. **Update paths are the highest-trust operation.** OpenClaw's v2026.12.9-beta.2 rollback-on-failed-start feature is a **direct response** to #181662-class failures — and it is the most consequential reliability change shipped this cycle. **Treat the updater as a first-class, tested subsystem with rollback semantics.**

9. **CI-green is a product signal.** Hermes shipping two red canaries publicly (#163973) sits in tension with its otherwise-mature engineering process. **For adopters: red-tagged releases are a maturity red flag; for developers: gate canary publication on green CI to preserve trust.**

10. **Public governance questions will not be resolved by silence.** IronClaw's #8177 — with zero maintainer response — is likely already irrecoverable. **A single timely reply is materially cheaper than reputational decay.**

---

*Prepared from 2026-12-10 community digests; health scores and tier rankings are the analyst's synthesis and should be treated as directional rather than precise.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-10** | Repository: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** with 50 issues and 50 PRs updated in the last 24 hours, plus two canary releases cut (06:55Z and 02:24Z). The project is in a **stabilization phase for v1.0.0**: the bulk of the day's issue flow is Desktop/gateway bug reports rather than new feature work, and both canary cuts are flagged **red** by CI (Issue #163973, 8 failing jobs). A strong maintenance reflex is visible — a large batch of dead-code removal, refactor, and config-cleanup PRs landed or advanced today (e.g., #167323, #167346, #167320, #167010), which is healthy for a v1.0.0 codebase. However, **WebUI/Desktop session handling and streaming reliability are the dominant pain clusters**, and several are cross-cutting (session mutation, resume, model switching) rather than isolated. Sentiment is constructive: many reports are detailed, reproducible, and made by long-term beta users.

---

## 2. Releases

Two canary releases were published today; **both are marked red** in CI:

- **[canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases)** — release date Dec 10, 2026; includes a Hermes Desktop download table (macOS Apple Silicon DMG, etc.).
- **[canary.20261210T022429Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases)** — same format, earlier cut.

**No stable release and no changelog/breaking-change notes** accompany these canary tags. The release notes are largely a build/download manifest with a `<!-- HERMES_BUILDS_TABLE -->` placeholder. **Notable caveat:** the 06:55Z canary failed 8 CI jobs (see "Bugs & Stability"), so users on canary should expect instability until the red build is resolved.

---

## 3. Project Progress

12 PRs were merged/closed today. Key closed/merged work:

**Merged / closed PRs (representative):**
- **#167323** — Removed 4 dead modules with zero production callers (624 lines deleted) — cleanup.
- **#167346** — Removed duplicate hosted-room work-record SQL modules and a `tools.approval` shim; dead circular code off the core path.
- **#167348** and **#167343** — Auto-format `pnpm run fix` lint/formatting PRs (bot-generated, auto-merged).
- **#166770** — MCP: launch diff, update/disable/remove copy, and `tool_count` across Desktop, Ink TUI, and Classic CLI (feature closed).
- **#104988** — Fixed silent loss of tool results and accepted steering in Responses (OpenAI provider) — important correctness fix.
- **#142145** and **#141856** — Config cache performance: stopped global config lock contention and re-parsing config on every call (closed).
- **#167010** — Perf: served session listing/insights/resume reads from a side reader in TUI gateway.

**Advanced (open) work:**
- **#167320** — Refactor: dumped and provider-checked `.env` readers onto `load_env_file`.
- **#167350** — Fix: served SSH profiles' retained native inputs from the host.
- **#159735** — Fix: honors "retry shortly (after N s)" capacity hints instead of ignoring them (429 handling).

**Theme:** the day's merges skew toward **technical debt reduction, dead code removal, and gateway/response-path correctness** rather than net-new features.

---

## 4. Community Hot Topics

| Item | Link | Comments | Why it matters |
|---|---|---|---|
| **#143379** RFC: Doc-Chain Substrate's Network — read, governance, compaction | [Issue #143379](https://github.com/NousResearch/hermes-agent/issues/143379) | **142** | Long-running design RFC about durable context surviving session compression. The most-discussed issue by far; indicates the community is deeply engaged with **memory/context durability**, arguably the project's core differentiator. |
| **#163973** Canary release is red (8 jobs) | [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973) | 46 | Bot-tracked CI failure. High comment count reflects automation + repeated re-cuts, not user debate. |
| **#147269** Android beta at Firebase tester limit | [Issue #147269](https://github.com/NousResearch/hermes-agent/issues/147269) | 21 | Real user demand: the public Android beta is **full**. Indicates strong mobile adoption and a friction point. |
| **#102540** `hermes update` takes very long | [Issue #102540](https://github.com/NousResearch/hermes-agent/issues/102540) | 13 | Long-standing update-path performance issue. |
| **#105163** Stall-guard intent detector is English-only | [Issue #105163](https://github.com/NousResearch/hermes-agent/issues/105163) | 12 | i18n gap that disables anti-stall logic for non-English users. |

**Underlying needs:** The community is most energized by **context/memory durability** (#143379) and **reliability of the agent loop** (#105163, #167188). The mobile tester limit and update slowness are capacity/UX signals, not architecture debates.

---

## 5. Bugs & Stability

Ranked by severity (all P2 unless noted):

**P2 (High)**
- **#167188** — Agent ends its turn on a plan announcement instead of acting (silent mid-task stall); ack guard doesn't fire once turn has tool results; tool-use enforcement not applied when the model name is an alias. *No fix PR linked.* — [Issue #167188](https://github.com/NousResearch/hermes-agent/issues/167188)
- **#167353** — Desktop "Worked for" fold hides a multi-paragraph mid-turn report. — [Issue #167353](https://github.com/NousResearch/hermes-agent/issues/167353)
- **#164553** — Switching a session's model from Desktop doesn't take effect (route not persisted). — [Issue #164553](https://github.com/NousResearch/hermes-agent/issues/164553)
- **#166351** — Desktop transcript drops persisted assistant messages; rows remain in `state.db` and stay missing after restart. — [Issue #166351](https://github.com/NousResearch/hermes-agent/issues/166351)
- **#166435** — Desktop in-flight assistant replies collapse when background-process completion re-enters mid-turn. — [Issue #166435](https://github.com/NousResearch/hermes-agent/issues/166435)
- **#162011** — Desktop stops showing a turn after a compression folds away the just-delivered reply. — [Issue #162011](https://github.com/NousResearch/hermes-agent/issues/162011)
- **#159232** — Desktop bundled app eagerly starts a local gateway and symlinks `~/.local/bin/hermes` even when primary is SSH remote (macOS). — [Issue #159232](https://github.com/NousResearch/hermes-agent/issues/159232)
- **#156874** — Pre-update backup: a file rotated mid-archive turns a complete backup into `*.incomplete.zip`. — [Issue #156874](https://github.com/NousResearch/hermes-agent/issues/156874)
- **#167162** — Skills Guard false positive: flags a static HTML filename label as a shell redirect. — [Issue #167162](https://github.com/NousResearch/hermes-agent/issues/167162)

**P2/P3 (CI/Release)**
- **#163973** — Canary release red with 8 failing jobs (bot-tracked). — [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)

**P3 (Notable)**
- **#144128** — Assistant replies render twice in Desktop transcript (storage has one copy).
- **#147600** — `session.resume` returns `not_found` for any WebUI-sourced session.
- **#145154** — Desktop stale session owner hints spawn a full local runtime on a remote-primary desktop.
- **#166785** — Desktop on Windows re-seeds a stale local Windows path as `cwd` on every new chat.
- **#167354** — Desktop sessions created under a profile namespace can't be mutated (503 `storage_unavailable`, "route mismatch"). — [Issue #167354](https://github.com/NousResearch/hermes-agent/issues/167354)
- **#92819** — `check_systemd_timing_alignment()` false "Stale systemd unit" warning.

**Trend:** Desktop session-integration bugs (model switch, resume, transcript loss, profile namespaces, cwd) form a clear **reliability cluster** around v1.0.0 Desktop. Some have P2 fix PRs in flight (#167350 for #167310; #167342 for headless/background behavior).

---

## 6. Feature Requests & Roadmap Signals

- **#167312** — Tool/desktop bridge to spawn a new independent interactive Desktop session with a handoff prompt. *High-signal roadmap candidate.* — [Issue #167312](https://github.com/NousResearch/hermes-agent/issues/167312)
- **#167247** — Gmail OAuth gateway for delegated, thread-scoped email tasks. — [Issue #167247](https://github.com/NousResearch/hermes-agent/issues/167247)
- **#162676** — Bot Chat should start in the profile's `terminal.cwd`, not home. — [Issue #162676](https://github.com/NousResearch/hermes-agent/issues/162676)
- **#152998** — Kanban board: draw dependency edges between cards. — [Issue #152998](https://github.com/NousResearch/hermes-agent/issues/152998)
- **#164561** — Read-only `GET /api/pty/status` for attach-only clients (PR open, likely to land). — [PR #164561](https://github.com/NousResearch/hermes-agent/pull/164561)
- **#161084** — Keycloak OIDC login + per-request MCP credential routing (multi-tenant RBAC). — [PR #161084](https://github.com/NousResearch/hermes-agent/pull/161084)

**Prediction:** The next release window is likely to include **session-bridge spawning (#167312)** and **headless/background reliability improvements (#167342)**, plus possibly the dashboard-auth OIDC work (#161084). The email/oauth gateway (#167247) is more speculative and may need a design RFC first.

---

## 7. User Feedback Summary

**Pain points:**
- **Desktop session integrity** — the single largest theme. Users report messages vanishing, replies rendering twice, model switches silently ignored, and sessions un-mutable under fresh profile namespaces (#166351, #164553, #147600, #167354, #144128). This is the most credibility-damaging class of bug in a desktop agent.
- **Context/compression edge cases** — turns disappearing after a compression folds away the just-delivered reply (#162011), and the "Worked for" fold hiding reports (#167353).
- **Update path** — `hermes update` taking 6+ minutes and backups silently skipped (#102540, #156874).
- **Non-English parity** — the stall-guard is English-only, degrading anti-stall behavior for non-English users (#105163).
- **i18n and safety-guard false positives** — Skills Guard blocking benign content (#167162).

**Satisfaction indicators:** Users are clearly deeply invested — issues are detailed, include exact commits, and span many months of iterative engagement. The community is providing high-quality reproductions, which suggests product-market fit despite the rough edges.

**Dissatisfaction:** concentrated in Desktop reliability; a v1.0.0 that loses conversation content or silently ignores a model change is the biggest risk to user trust.

---

## 8. Backlog Watch

Long-open issues/PRs that need maintainer attention:

- **#143379** (since Oct 23) — RFC on the doc-chain substrate; 142 comments, still open. Has been in discussion for ~7 weeks. *Priority:* the ideas likely feed a major version; needs a decision, not just discussion.
- **#92819** (since Aug 23) — `check_systemd_timing_alignment()` false-positive warning. Stale for ~3.5 months, low effort to fix, affects service health reporting.
- **#102540** (since Sep 3) — update slowness; 3 months old, only 13 comments.
- **#104430** (since Sep 6) — Orchestrator can't clear a task stuck in triage or unlink stale parent edge; blocks downstream cards. 3 months old.
- **#122952** (since Sep 25) — `fix(status)`: report plugin-backed image/video backends as configured. Open PR waiting on review.
- **#144701** (since Oct 25) — gateway: keep bounded control reads off the serial queue. Open PR, seems stalled.
- **#159560** (since Nov 24) — clamp MCP connect backoff exponent to avoid `int`-to-`float` overflow. Small, safety-relevant fix; reviewer needed.
- **#161084** (since Nov 28) — large multi-tenant auth feature; high value but needs reviewer bandwidth.

**Recommendation:** Triage the **Desktop session cluster** (#166351, #164553, #167354, #162011, #147600) as a single v1.0.0 reliability epic. These are individually small but collectively define the Desktop experience; several appear to share a root cause in the session/route persistence layer. The canonical **#163973 canary-red** issue should be resolved before any further canary cut is treated as a release candidate.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-10

## 1. Today's Overview

IronClaw shows minimal day-to-day activity: only 2 issues and 1 PR were updated in the last 24 hours, with **no merged PRs, no new releases, and no code commits to `main`**. The most significant signal is Issue #8177, which publicly documents a **91-day gap since the last commit** (2026-09-10) and a **72-day gap since the last release** (`ironclaw-v1.4.1`, 2026-09-29) — a pattern consistent with stalled or deprioritized open-source maintenance. The single open PR (#8178) is a small settings-level fix, not a roadmap-level contribution. Overall, project health today reads as **low activity / maintenance-questionable**, with community concern now surfacing explicitly rather than implicitly.

## 2. Releases

None. No new releases in the reporting window. (Note: the last known release remains `ironclaw-v1.4.1` from 2026-09-29, per Issue #8177.)

## 3. Project Progress

- **No merged or closed PRs today.**
- One issue was closed: **#365 "[CLOSED] Simplify installers"** ([link](https://github.com/nearai/ironclaw/issues/365)) — a proposal to switch README/scripts to `install.cat` (Cloudflare-backed installer). It was closed with **0 comments**, suggesting closure without visible maintainer discussion; whether it was accepted, rejected, or auto-closed is not evident from the data. No linked merged PR indicates the change was likely **not implemented**.

Net: **no forward feature progress, no merged fixes** in this window.

## 4. Community Hot Topics

| Item | Type | Comments | 👍 | Link |
|---|---|---|---|---|
| #8177 Did NEAR.com Kill the opensource maintenance of ironclaw? | Issue | 0 | 0 | [link](https://github.com/nearai/ironclaw/issues/8177) |
| #8178 fix(llm): enable MiniMax model discovery | PR | n/a | 0 | [link](https://github.com/nearai/ironclaw/pull/8178) |
| #365 Simplify installers | Issue | 0 | 0 | [link](https://github.com/nearai/ironclaw/issues/365) |

Although raw comment counts are zero, **#8177 is the community focal point today**: it presents a data table (last commit, last release, PR merge cadence) implicitly asking whether NEAR has abandoned open-source stewardship. The underlying need is **transparency about project governance and long-term viability** — users want to know if IronClaw is safe to depend on. PR #8178 reflects a secondary but concrete need: **provider parity/feature completeness** (MiniMax model discovery being hidden in settings).

## 5. Bugs & Stability

- **No crashes, regressions, or new bug reports filed today.**
- **PR #8178** ([link](https://github.com/nearai/ironclaw/pull/8178)) addresses a **UX/functional defect**: the settings page hides "Fetch models" for the built-in MiniMax provider, despite MiniMax serving an OpenAI-compatible model list and IronClaw already having the adapter. Severity: **low–medium** (missing functionality, not instability). Fix PR exists and is open.
- Separately, the **stalled `main` branch** (documented in #8177) is a **project-level stability risk** — dependency drift, unpatched vulnerabilities, and unaddressed upstream changes accumulate without commits. This is not a code bug but is the highest-severity health concern today.

## 6. Feature Requests & Roadmap Signals

- **#365 (installer simplification via `install.cat`)** — a setup/DX improvement request; closed without visible follow-through, so unlikely to land unless reopened.
- **#8178 (MiniMax model discovery)** — a provider-parity enhancement; the most concrete candidate for the *next* release **if** maintenance resumes, given a PR already exists.
- Prediction: with no merges and a 3-month commit gap, **no near-term release should be assumed**. If anything ships, #8178 is the most likely included change.

## 7. User Feedback Summary

- **Pain points:** (a) uncertainty about whether NEAR.com has killed open-source maintenance of IronClaw (#8177); (b) friction in installation/setup (#365); (c) incomplete LLM provider UX (MiniMax discovery hidden, #8178).
- **Satisfaction/dissatisfaction:** Predominantly **dissatisfaction/caution** — the community is now publicly questioning project viability rather than requesting features. The tone of #8177 is measured ("Not a judgement") but the underlying sentiment is concern about dependability.
- **Use cases implied:** local/self-hosted personal AI assistant deployment, multi-provider LLM integration (MiniMax and others), lightweight installer-based setup.

## 8. Backlog Watch

| Item | Status | Concern | Link |
|---|---|---|---|
| **#8177** Maintenance question | OPEN, 0 comments, created & updated 2026-12-10 | **Highest priority for maintainer response.** A public viability question with zero replies damages trust; silence will be read as confirmation of abandonment. | [link](https://github.com/nearai/ironclaw/issues/8177) |
| **#8178** MiniMax discovery fix | OPEN, 0 comments, untouched | Needs review/merge to demonstrate the project still accepts contributions. | [link](https://github.com/nearai/ironclaw/pull/8178) |
| **#365** Installer simplification | CLOSED, 0 comments | Closed without explanation; if rejection was procedural, a rationale would help contributors. | [link](https://github.com/nearai/ironclaw/issues/365) |

**Bottom line:** IronClaw's technical debt today is less about code and more about **governance and responsiveness**. A single maintainer reply on #8177, plus a review decision on #8178, would materially change the project's perceived health — far more than any feature work in the current backlog.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-10

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 35 issues and 47 PRs updated in the last 24 hours, though no new releases shipped. The project is currently in a **stabilization phase** for the 2.3.x beta line — a large share of closed issues today were bug reports against `2.3.1b2`/`2.3.1b3`, and several fix PRs are queued or under review. Community engagement is strong on Windows-specific path handling, channel reload reliability, and agent iteration/budget semantics. However, several **unfixed regressions and open bugs** remain (streaming timeouts, tool-call ID collisions, video fallback failure), suggesting the 2.3.x line still needs another hardening pass before a stable release.

---

## 2. Releases

**No new releases in the last 24 hours.**

The latest activity targets `2.3.1b3` and `main`, indicating the team is iterating toward a 2.3.1 stable without having cut a release yet.

---

## 3. Project Progress

**Merged/closed PRs and issues today (19 PRs merged/closed, 13 issues closed):**

| Item | Type | Significance |
|---|---|---|
| [#9110](https://github.com/agentscope-ai/QwenPaw/pull/9110) — `refactor(website): migrate from Vite SPA to Next.js static export` | Closed PR (size/XXXL) | Major website infrastructure migration; output moves from `website/dist` to `website/out` for GitHub Pages |
| [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) — `chats.json has no registered chats` | Closed issue | Session/chat registration bug resolved |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) — `Transcript store bloats legacy history ~30x` (203 MB → 6.0 GB) | Closed issue | Serious storage regression investigated |
| [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) — `Saving channel config fails to hot-reload` | Closed issue | Channel hot-reload partially addressed (but see #9099, still open) |
| [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962) — `QQ channel reconnect supervisor exits permanently` | Closed issue | Fixed via minimal QQ-only repair in PR #8963 |
| [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) — `pre-1980 skill file prevents backup` | Closed issue | ZIP timestamp clamping fix |
| [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) — `steer + tool call share cur_iter` | Closed (invalid) | Iteration budget semantics disputed |
| [#8579](https://github.com/agentscope-ai/QwenPaw/issues/8579), [#8696](https://github.com/agentscope-ai/QwenPaw/issues/8696), [#8674](https://github.com/agentscope-ai/QwenPaw/issues/8674), [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) | Closed issues | Provider disable staleness, `#` in workspace paths, temp-dir bloat, Browser SDK timeout=0 — all resolved |

**Key advancing features (open PRs with significant scope):**
- [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) — `feat(chats): support pluggable session storage` (size/XXL, Under Review)
- [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) — `fix(channels): scope channel config reloads and relax runtime SHA checks` (size/XXXL)
- [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) — `fix(providers): recover streamed tool calls split across deltas` (Under Review)

---

## 4. Community Hot Topics

**Most-discussed issues (by comment count):**

1. **[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)** — 5 comments · *steer 续接与工具调用共用 cur_iter，达到迭代上限时强制收尾* (closed/invalid)
   - Underlying need: users want **predictable iteration budgeting** when combining steer messages with tool calls. The "invalid" closure suggests a design-intent disagreement rather than a pure bug — likely to resurface.

2. **[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)** — 5 comments · *chats.json has no registered chats*
   - Users need **robust session registration** and better diagnostics when a session file is orphaned.

3. **[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)** — 4 comments · *Transcript store bloats legacy history ~30×*
   - A 203 MB DB exploding to 6.0 GB is a **severe storage/UX problem** for long-lived instances; users want a migration/compaction path.

**Most active PRs:**

- [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) — channel config reload + runtime SHA check relaxation (high-risk, XXXL)
- [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) — pluggable session storage extension point (roadmap-relevant)
- [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) / [#9187](https://github.com/agentscope-ai/QwenPaw/pull/9187) — Windows path preservation and chat navigation stabilization

**Overall signal:** the community is heavily focused on **Windows reliability, channel/config reload correctness, and storage growth** — all indicators of a maturing product being deployed for real, long-running use.

---

## 5. Bugs & Stability

**Ranked by severity:**

### 🔴 Critical
- **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** *(OPEN)* — Agent over-explores (~25 steps) before executing, burning free-tier model quotas and triggering 429s; AGENTS.md discipline is ignored at least once. **No fix PR yet.** High impact on free-tier and OpenRouter/NVIDIA users.
- **[#9183](https://github.com/agentscope-ai/QwenPaw/issues/9183)** *(OPEN)* — Provider 403 `video_not_available` not recognized as fallback → session permanently stuck. **Fix PR exists: [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186).**
- **[#9180](https://github.com/agentscope-ai/QwenPaw/issues/9180)** *(OPEN)* — `<tool_call>` text recovery assigns all calls ID `text_call_0`, so only the first executes. **Fix PR exists: [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052).**

### 🟠 High
- **[#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)** *(OPEN)* — `StreamIdleTimeoutError` after partial output terminates turn; 30s watchdog does not retry. **No fix PR.**
- **[#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137)** *(OPEN)* — Failed channel delivery drops subsequent queued requests for the same session. **No fix PR.**
- **[#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100)** *(OPEN)* — `send_file_to_user` on Windows: `\\?\` corrupted to `/?/`; error reported as success. **Related fix: [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189).**
- **[#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)** *(OPEN)* — Graceful reload after `agent.json` change fails (`SOURCE_REVISION_MISMATCH`/`CHANNEL_DRAIN_TIMEOUT`). **Fix PR: [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171).**
- **[#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)** *(OPEN)* — Skill scanner default `warn` mode proceeds on CRITICAL findings; timeout fails open. Security-relevant.

### 🟡 Medium
- **[#9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)** — Backup can succeed after staging worker fails to write workspace file.
- **[#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)** — Re-truncating old tool result can skip part of a line.
- **[#9181](https://github.com/agentscope-ai/QwenPaw/issues/9181)** — Local server OOM misreported as "context length exceeded", never retried.
- **[#9135](https://github.com/agentscope-ai/QwenPaw/issues/9135)** — Cancelling cron registration can desync scheduler with `jobs.json`.
- **[#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188)** — Repeat-until schedules reject UTC deadline + local start combination.

### 🟢 Low / Tooling
- **[#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178)** — Two app unit tests require symlink privilege on Windows (`WinError 1314`).
- **[#9176](https://github.com/agentscope-ai/QwenPaw/issues/9176)** — All-files mypy fails on Windows shutdown parent PID narrowing.

**Positive:** Most closed bugs today had accompanying fix PRs, showing a responsive maintenance cadence.

---

## 6. Feature Requests & Roadmap Signals

**Strong roadmap signals (enterprise/architecture direction):**
- **[#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)** — *Universal remote tool execution for QwenPaw Runtime* — split from enterprise Platform-Worker proposal #8959. Suggests an emerging **Runtime/tool-environment separation** architecture.
- **[#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** — *Migrate shared-space capability to Hub team Runtime* — also from #8959; team ownership model for agents/sessions/files.
- **[#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)** — *Pluggable session storage* (PR in review) — likely to land soon and enables the above.

**UX / product features:**
- **[#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)** — MCP Tools & Permissions panel UX: panel auto-closes on each toggle, forcing repeated re-navigation.
- **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** — Request for official "direct execute" / no-pre-exploration agent mode.
- **[#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179)** — Harden skill scanner against disguised prompt injection (invisible/look-alike chars, remote-payload scripts).

**Prediction for next version (2.3.1 stable or 2.4):** pluggable session storage (#9154), hardened channel reload (#9171), and the wave of Windows path fixes (#9189, #9186, #9052). Enterprise Runtime separation is a **longer-horizon (2.4+)** theme.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Free-tier quota burn** (#9119): agents waste 20–30 exploration steps on trivial commands, exhausting per-minute limits (NVIDIA ~40/min, OpenRouter free ~20/min).
- **Windows path fragility**: extended paths (`\\?\`) broken in chat attachments (#9189), `send_file_to_user` (#9100), workspace paths with `#` (#8696), symlink tests failing (#9178). Windows is clearly a first-class-but-fragile target.
- **Storage bloat** (#9061): 6 GB transcript DB for a single chat is alarming for long-lived deployments.
- **Silent failures reported as success** (#9100, #9184): users explicitly flag that errors are surfaced to the model as success — eroding trust.
- **Reload failures requiring restart** (#9099, #8969): config changes silently not applied.

**Use cases visible:**
- Long-running desktop instances (Windows 11 26H2, build 26300.x) with high `max_iters=100`.
- Channel-heavy deployments (Feishu/DingTalk/WeCom/WeChat/QQ).
- Enterprise integrations (WorkMate) and Platform-Worker architectures.
- Free-tier / hobbyist users sensitive to request quotas.

**Satisfaction signals:** rapid closure of reported bugs and existence of fix PRs for most critical issues — community contributors (e.g., `0204zll`, `yan-debuger`, `xiaoyesoso`) are actively filing precise, reproducible reports, indicating a healthy, engaged user base.

---

## 8. Backlog Watch

Items needing maintainer attention (open, important, limited or no fix PR):

| Item | Age | Concern |
|---|---|---|
| [#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) — Skill scanner `warn` mode on CRITICAL + fail-open timeout | Since 2026-11-24 | **Security**. Default posture allows unsafe skills. |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) — Over-exploration burns quota; AGENTS.md ignored | Since 2026-12-08 | **UX/quota**. No fix PR; affects free-tier trust. |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) — StreamIdleTimeout terminates turn without retry | Since 2026-12-08 | **Reliability**. No fix PR; mid-turn data loss. |
| [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137) — Failed delivery drops queued session requests | Since 2026-12-08 | **Data loss**. No fix PR. |
| [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148) — Re-truncation skips part of line | Since 2026-12-08 | Correctness of context reconstruction. |
| [#9181](https://github.com/agentscope-ai/QwenPaw/issues/9181) — OOM misclassified as context-length, no retry | Since 2026-12-09 | Affects local-model users. |
| [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933), [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932), [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917), [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915), [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911), [#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909), [#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907), [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905) — batch of small `qwenpaw-creator` fixes by `passionworkeer` | Since 2026-11-25/26 | **~15 days without review.** Several are XS/S and low-risk; risk of contributor fatigue. |

**Recommendation:** prioritize reviewing `passionworkeer`'s creator-plugin fix batch (low-risk, clears backlog) and assign owners to the high-severity stream/delivery bugs (#9125, #9137) which currently lack fix PRs.

---

*Data source: github.com/agentscope-ai/QwenPaw — snapshot for 2026-12-10. All links resolve to the project repository.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-10

## 1. Today's Overview

ZeroClaw showed very high activity on 2026-12-10: 36 issues and 50 PRs were updated in the last 24 hours, with 11 issues closed and 7 PRs merged/closed, though no new releases were cut. The project is in an active hardening and refactoring phase—the dominant theme today is a project-wide Clippy lint rollout (`reasoned #[expect]`), coupled with architectural trackers (splitting `zeroclaw-runtime`, Goal Mode, plugin webhooks over RPC). Stability work is visible in several targeted bug fixes (OpenClaw memory migration, WhatsApp mentions, Gemini timeouts, web dashboard state), but a cluster of high-severity bugs (P1 context-loss on agent stop, S1 Windows UNC SMB/WebDAV auth disclosure, Slack socket-mode silent outage) remains unresolved. A new advisory-scan failure (5 RUSTSEC IDs) was filed today, adding supply-chain/security pressure. Overall health: **active and productive, but carrying meaningful backlog of high-risk, security- and runtime-relevant bugs.**

## 2. Releases

No new releases today. (Latest referenced in issue traffic: v0.9.0, with `main` at `47967f1`, 2026-12-08.)

## 3. Project Progress

Merged/closed PRs today:

- **#13232 [CLOSED]** `refactor(lint): require reasoned #[expect] in zeroclaw-tools` — https://github.com/zeroclaw-labs/zeroclaw/pull/13232
- **#13231 [CLOSED]** `refactor(lint): require reasoned #[expect] in zeroclaw-config` — https://github.com/zeroclaw-labs/zeroclaw/pull/13231
- **#13191 [CLOSED]** `refactor(lint): require reasoned #[expect] in zeroclaw-gateway` — https://github.com/zeroclaw-labs/zeroclaw/pull/13191

Closed issues today (11 total; notable):

- **#11696 [CLOSED]** `perf(runtime): system prompt rebuilt from disk every turn busts prompt cache` (S2 cost bug) — https://github.com/zeroclaw-labs/zeroclaw/issues/11696
- **#12043 [CLOSED]** `glob_search silently drops authorized matches outside the workspace` (S2) — https://github.com/zeroclaw-labs/zeroclaw/issues/12043
- **#13088 [CLOSED]** `Telegram: topic-only trusted_groups entries` (feature) — https://github.com/zeroclaw-labs/zeroclaw/issues/13088
- **#13107 [CLOSED]** `Retire runtime.kind = "cloudflare" and refuse unknown runtime kinds` — https://github.com/zeroclaw-labs/zeroclaw/issues/13107
- **#12932 [CLOSED]** `Config responsiveness test mutates environment inside multi-thread Tokio runtime` — https://github.com/zeroclaw-labs/zeroclaw/issues/12932
- **#11492 [CLOSED]** `Improve action discovery in ZeroCode client settings` — https://github.com/zeroclaw-labs/zeroclaw/issues/11492
- **#13204 [CLOSED]** `RFC: Merge-gate rules for diff-scoped checks` — https://github.com/zeroclaw-labs/zeroclaw/issues/13204

**What advanced:** A coordinated lint-refactor program (#12674/#12905 lineage) is landing crate-by-crate across `zeroclaw-tools`, `zeroclaw-config`, and `zeroclaw-gateway`, with `zerocode` queued (#13234). Prompt-cache disk-rebuild performance fix closed. Config schema hygiene advanced (retiring unimplemented runtime kinds). Plugin webhook ingress (#11319, #11320, #11322) and Goal Mode (#12995, #13092) remain open, large, and staged.

## 4. Community Hot Topics

| Item | Type | Comments | Link |
|---|---|---|---|
| #8794 — Stopping agent mid-work erases tool calls/thinking from context (web dashboard) | Bug (P1) | 7 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) |
| #12697 — Split `zeroclaw-runtime` into smaller crates | Architecture tracker | 6 (👍1) | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) |
| #10073 — Retire `StoragePolicy::Rolling`; extend `/api/logs` across segments | Enhancement (P2) | 6 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/10073) |
| #10976 — WhatsApp Web mentions broken both ways | Bug (P2) | 6 | [link](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) |

**Analysis:** The highest-engagement issue (#8794) reflects a **state-integrity/UX expectation**: users expect a mid-turn interruption to preserve reasoning context, not silently discard it. The architecture tracker (#12697) and logging/storage issue (#10073) show internal investment in **modularity and log performance under sustained event volume**. WhatsApp mention breakage (#10976) is a **channel-parity** concern—cross-platform messaging robustness. Top open PRs by breadth (not comment count, which was unavailable) are the plugin-webhook RPC stack (#11322/#11320/#11319) and Goal Mode stack (#13092/#12995), both large, high-risk, multi-crate efforts.

## 5. Bugs & Stability

Ranked by severity (fix-PR presence noted):

- **#12126 [OPEN] — S1 / security:** Outbound attachment markers canonicalize model paths *before* workspace check; on Windows a UNC target makes the daemon authenticate to an attacker's SMB/WebDAV server (credential disclosure). **No fix PR visible.** https://github.com/zeroclaw-labs/zeroclaw/issues/12126
- **#8794 [OPEN] — P1 / runtime:** Stopping the agent mid-work erases tool calls and thinking from context (workflow blocked). **No fix PR visible.** https://github.com/zeroclaw-labs/zeroclaw/issues/8794
- **#13133 [OPEN] — Slack Socket Mode:** No client-side liveness detection; silently dead connection parks read loop forever (28h outage observed), present on `main`. **No fix PR visible.** https://github.com/zeroclaw-labs/zeroclaw/issues/13133
- **#10976 [OPEN] — WhatsApp Web:** Mentions broken inbound (bare JID digits) and outbound (no `mentionedJid`). **Fix PR #13185 open.** https://github.com/zeroclaw-labs/zeroclaw/issues/10976 / https://github.com/zeroclaw-labs/zeroclaw/pull/13185
- **#13172 [OPEN] — Memory:** `zeroclaw migrate openclaw` imports memory under agent `default`, unreadable by the user's agent. **Fix PR #13183 open.** https://github.com/zeroclaw-labs/zeroclaw/issues/13172 / https://github.com/zeroclaw-labs/zeroclaw/pull/13183
- **#13152 [OPEN] — Config:** V2 config with `[channels_config]` loses all channels on `config migrate`. https://github.com/zeroclaw-labs/zeroclaw/issues/13152
- **#13192 [OPEN] — Config:** `config schema --path` prints whole 2 MB schema instead of fragment. https://github.com/zeroclaw-labs/zeroclaw/issues/13192
- **#13175 [OPEN] — Web:** Dashboard lazy assets/device requests omit `gateway.path_prefix`. https://github.com/zeroclaw-labs/zeroclaw/issues/13175
- **#13198 [OPEN] — Runtime:** Every start parses whole trace log for old-format rows (S3). https://github.com/zeroclaw-labs/zeroclaw/issues/13198
- **#12035 [OPEN] — Config:** `knowledge_bundles` validated but never consumed at runtime, silently ignored. https://github.com/zeroclaw-labs/zeroclaw/issues/12035

**Security/supply chain:** **#13233 [OPEN] — CI advisory scan failed** (RUSTSEC-2026-0665…0669), filed by `github-actions[bot]`. https://github.com/zeroclaw-labs/zeroclaw/issues/13233. Related dependency watch: #12505 tracks replacement of unmaintained `chrono`/`chrono-tz` (RUSTSEC-2026-0543, RUSTSEC-2026-0555). https://github.com/zeroclaw-labs/zeroclaw/issues/12505

## 6. Feature Requests & Roadmap Signals

Active feature/roadmap signals:

- **Azure OpenAI identity-based auth** (#7342, P2, accepted) — enterprise security compliance blocker. https://github.com/zeroclaw-labs/zeroclaw/issues/7342
- **Goal Mode roadmap** (#10341 tracker; PRs #12995, #13092) — objective editing, paused start, post-publication fixes. https://github.com/zeroclaw-labs/zeroclaw/issues/10341
- **Receiver-discretionary session messaging** (#11119 tracker, RFC #11027). https://github.com/zeroclaw-labs/zeroclaw/issues/11119
- **OpenAI-compatible images endpoint for `image_gen`** (#13217, new today) — self-hosted image servers + edits, dashboard/Signal support. https://github.com/zeroclaw-labs/zeroclaw/issues/13217
- **RunPod/ComfyUI image generation provider** (#7875, P3, parking-lot). https://github.com/zeroclaw-labs/zeroclaw/issues/7875
- **Web chat "new conversation" deep link** (`/agent/<alias>/new`, #12899). https://github.com/zeroclaw-labs/zeroclaw/issues/12899
- **Microsoft Teams channel** (PR #11194, large, ongoing). https://github.com/zeroclaw-labs/zeroclaw/pull/11194

**Prediction for next version:** Given merge velocity and staging, the **plugin webhook RPC stack (#11319–11322)** and **Goal Mode improvements (#12995/#13092)** are the most likely large features to land next. Smaller, low-risk fixes (Gemini timeout #13229, WhatsApp mentions #13185, web retry states #13228/#13230) are strong near-term merge candidates. Identity-based Azure auth and Teams channel are larger, security-sensitive, and likely slip past the next cut.

## 7. User Feedback Summary

**Pain points:**

- *Context loss on interruption* (#8794): users lose visible reasoning/tool history—perceived as data loss ("like the whole step never happened").
- *Broken cross-channel mentions* (#10976): WhatsApp users get no pings on @-mentions—breaks group coordination.
- *Migration silently splits memory* (#13172) and *drops channels* (#13152): operators migrating from OpenClaw/v0.7 encounter silent data reshaping—trust erosion in upgrade paths.
- *Silent dead connections* (#13133): 28h Slack outage with no detection—reliability concern for production use.
- *Windows security exposure* (#12126): credential disclosure via UNC—high concern for multi-user/server deployments.
- *Config silently ignored* (#12035 knowledge_bundles, #13192 schema path): users configure features that do nothing—frustrating opacity.

**Satisfaction signals:** High contributor throughput (50 PRs/day), fast closing of accepted bugs (#11696 prompt-cache, #12043 glob_search), and responsiveness on new reports suggest an engaged, healthy maintainer/contributor base. Dissatisfaction clusters around **silent failure modes** (migrations, dead sockets, ignored config) rather than crashes.

## 8. Backlog Watch

Long-lived or important items needing maintainer attention:

- **#8794** — P1 runtime bug open since **2026-07-07** (5+ months), 7 comments, no fix PR. Highest-priority unresolved user-facing defect. https://github.com/zeroclaw-labs/zeroclaw/issues/8794
- **#7342** — Azure OpenAI identity auth, open since **2026-06-07** (6 months), accepted but stale. Enterprise adoption blocker. https://github.com/zeroclaw-labs/zeroclaw/issues/7342
- **#7875** — RunPod/ComfyUI image provider, open since **2026-06-17**, parked; blocked on prior PR bundling concerns. https://github.com/zeroclaw-labs/zeroclaw/issues/7875
- **#8828** — Embed Canvas as collapsible chat sidebar, open since **2026-07-08**, iceboxed. https://github.com/zeroclaw-labs/zeroclaw/issues/8828
- **#9336** — Render TodoWrite plan events in dashboard, open since **2026-07-24**, parking-lot. https://github.com/zeroclaw-labs/zeroclaw/issues/9336
- **#11322 / #11320 / #11319** — Plugin webhook RPC stack, open since **2026-10-01** (~2.5 months), labeled `needs-author-action`/`needs-maintainer-review`, size:XL, risk:high. Stalled large feature awaiting review/author response. https://github.com/zeroclaw-labs/zeroclaw/pull/11322
- **#11194** — Microsoft Teams channel, open since **2026-09-27**, size:XL, risk:high. https://github.com/zeroclaw-labs/zeroclaw/pull/11194
- **#12505** — Replace unmaintained chrono/chrono-tz, open since **2026-11-17**, security-relevant dependency debt. https://github.com/zeroclaw-labs/zeroclaw/issues/12505

**Recommendation:** Prioritize #8794 (P1 user-facing), #12126/#13133 (S1/security + reliability), and the newly failed advisory scan #13233. Unblock the `needs-author-action` plugin-webhook stack or explicitly defer it to avoid another multi-month stall.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*