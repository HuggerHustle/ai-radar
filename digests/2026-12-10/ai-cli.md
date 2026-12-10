# AI CLI Tools Community Digest 2026-12-10

> Generated: 2026-12-10 09:24 UTC | Tools covered: 7

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison Report — AI CLI Developer Tools Ecosystem
**Data date: 2026-12-10 | Sources: GitHub community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI ecosystem on 2026-12-10 is in a **consolidation-and-hardening phase**. All seven tools shipped releases or nightlies within 24 hours, but the dominant theme is not new capability — it is **reliability, safety, and cost control**. Communities across every tracker are reporting the same class of problems: silent agent failures, permission/sandbox correctness bugs, authentication fragility, runaway costs from autonomous execution, and platform-specific regressions (Windows and Firefox recurring most often). A second-order pattern is emerging around **multi-agent orchestration**: third-party projects (file-claim locks, session queues, cross-agent handoff tools) are filling gaps that no first-party vendor has yet formalized. Meanwhile, MCP has become a de facto integration substrate across all tools, and its lifecycle, OAuth, and trust-boundary issues now dominate enterprise-facing bug reports.

---

## 2. Activity Comparison

Counts reflect items updated in the last 24h as reported in each source digest. "Hot Issues" and "Key PRs" are the digest's curated top-10 (or fewer where data availability was limited). Discussion counts are events, not total thread volume.

| Tool | Issues (top-tracked today) | PRs (updated 24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 10 hot issues (2 at 200+ comments; #34229 at 746) | 4 (2 open, 2 closed) | N/A (not provided) | **v2.1.341** — new `customHeadersHelper`, session-start regression fix |
| **OpenAI Codex** | 10 hot (+ ~15 honorable mentions in capacity cluster) | 10+ (batch of CLOSED, bot-authored) | Active (Q&A + Show & Tell sections populated) | **7 releases in 24h** — 0.177.0-alpha.6 latest; 0.176.0 patched |
| **Gemini CLI** | 10 hot (P1–P2 weighted) | 10 (mix open/closed) | N/A (not provided) | **v0.75.0-nightly.20261210** — version bump + changelog only |
| **GitHub Copilot CLI** | 10 hot | **0** (none updated in 24h) | N/A (not provided) | **3 patches** — v1.0.124 → v1.0.125-1; `sessions list --json`, per-OS sandbox rules |
| **OpenCode** | 10 hot (+ 2 notable) | 10+ (incl. fixes for #69610, #69119, #67336) | N/A (not provided) | **v2.5.1** + **cli-rs preview.5** (Rust native client) |
| **Pi** | 10 hot (Windows thread at 102 comments) | 10 (perf, security, i18n) | Active (Q&A at least) | **v1.9.0** — Google AI Ultra plan sign-in |
| **Qwen Code** | 10 hot (CI tracker #14724 at 617) | 10 (serve/perf-heavy) | N/A (not provided) | **v0.29.8** + **TS SDK v0.1.49** |

**Notes:**
- GitHub Copilot CLI is the only tool with **zero PR activity** in the window; its iteration is release-driven, not PR-driven, from a community perspective.
- Claude Code and Copilot CLI both appear to have Issues as a primary channel; Gemini CLI, OpenCode, Pi, and Qwen Code are Issues+PR-centric; Codex uniquely surfaces an active **Discussions** section (Q&A + Show & Tell), which is where third-party ecosystem tooling is being announced.
- CI-bot noise inflates issue counts for Qwen Code (#14724 at 617 comments is a bot tracker) and is a real triage signal, not a community-engagement signal.

---

## 3. Shared Feature Directions

The following requirements appear independently across **three or more** tool communities — strong signals of unmet, cross-vendor demand.

### 3.1 Granular permission & policy control
- **Claude Code:** per-skill enable/disable (#14920, 105 👍); `blockReadsOutsideWorkingDirectories` ignoring `additionalDirectories` (#92582); session/agent permission scope.
- **OpenCode:** ~0.5s window after config reload where `deny` policies are skipped (#69119); browser-tool bypass of `deny browser` under `execute` (#54044).
- **Gemini CLI:** MCP approvals bound to tool *definition*, not name (#30478); sandbox.toml corruption re-enabling overrides (#30579).
- **Copilot CLI:** assisted-mode auto-approval silently expiring (#4764); "Yes" prompts becoming unselectable (#5723).
- **Pi / Qwen Code:** extension permission hooks; rejection-with-reason during permission prompts (#12055).

**Direction:** the permission model is being asked to become **continuous, definition-bound, and observable**, not a one-shot prompt at session start.

### 3.2 Runaway-agent cost and recursion guardrails
- **Claude Code:** 18 subagents / 266M cached tokens / session OOM-killed (#115893); parallel agent limit exhaustion (#114527).
- **Pi:** failed auto-compaction infinite retry loop (#12483, P0); idle cache-warming silently disabled (#10956).
- **Qwen Code:** stream lifetime caps cutting legitimate long streams (#19825); Hosted Harness CPU saturation at 4 Turns/s (#19734).
- **OpenCode:** Code Mode loop/misuse on local models (#69588).
- **Codex:** persistent capacity errors with quota remaining (a routing/cost-transparency grievance, not pure guardrail).

**Direction:** every vendor's community is now demanding **hard ceilings and observable budgets** on autonomous agent fanout. This is an urgent, cross-tool safety gap.

### 3.3 MCP lifecycle, OAuth, and trust
- **Gemini CLI:** MCP `tools/list_changed` re-registration coverage (#30478); OAuth token scoping to server URL (#30475).
- **Copilot CLI:** remote MCP OAuth ignoring cached refresh tokens (#4203); re-auth multiple times/day (#5651); registry-only policy dropping repo-configured servers (#5155).
- **OpenCode:** MCP OAuth refresh rejected when `scope` present (#69605/#69608); `mcp remove` subcommand request (#49812).
- **Codex:** MCP `-32000` blocking Dots on macOS (#66659); MCP tool-call metadata in turn stream (#66812).
- **Pi:** provider breadth requests including Malibu as built-in (#12958).

**Direction:** MCP has moved from "supported" to **"must be operationally dependable"** — lifecycle, token refresh, and per-tool authorization are now table stakes.

### 3.4 Cross-project / multi-session orchestration
- **Claude Code:** per-session management (#114421, #91945); nested project sessions (#112765); project-to-project communication (#115956).
- **Codex:** session queues for JetBrains (#66747); Kith file-claim locking across Codex/Claude/Cursor (#66401); multi-agent orchestration Q&A (#66591).
- **OpenCode:** sidebar "Projects" view (#55446, 23 👍); project-based session grouping is top-voted.
- **Qwen Code:** sub-session sourceType persistence (#19658); session lifecycle completeness.

**Direction:** users are managing **many concurrent agent workstreams** and are building coordination primitives (locks, queues, claims) that the platforms do not yet provide.

### 3.5 Input quality: i18n, spellcheck, voice, multimodal
- **Claude Code:** multi-language spellcheck (#88502); disable-able spellcheck on Windows (#58693); VS Code chat input spellcheck (#81814); two-way voice (#98918).
- **Copilot CLI:** `voice.language` setting; voice answering free-text prompts; dictation breadth.
- **OpenCode:** TUI i18n (#37216, 29 comments; PR #64400 seeding catalog); CJK/CommonMark bold-italic rendering fixes (#69615).
- **Pi:** personal language preference (#12945); image byte limits (#12946).
- **Gemini CLI:** AST-aware reads (#22745) as a *precision* form of input quality.
- **Qwen Code:** `AskUserDialog` prototype-key hardening (#19716).

**Direction:** **non-English developers are a first-class constituency**, and multimodal input enforcement (image byte limits, audio handling) is now on the roadmap across tools.

### 3.6 Live supervision and observability
- **Codex:** always-expand-all inspection mode (#16415, 27 👍); subagent/side-chat view preservation across thread switches (#66789).
- **Gemini CLI:** subagent trajectories via `/chat share` (#22598); subagent context in `/bug` (#21763).
- **Qwen Code:** PR badges with review-thread counts; OpenTelemetry Phase 2 (#19578).
- **Pi:** manifested in the TUI perf PRs and `/session` usage-header fixes (#12763).

**Direction:** the industry is converging on **"watch the agent work"** as the primary UX of supervision, replacing step-through inspection.

---

## 4. Differentiation Analysis

### Target users and surface focus

| Tool | Primary target | Distinguishing surface |
|---|---|---|
| **Claude Code** | Professional devs in power-user agentic workflows; enterprise gateways | Rich permission model, skills/plugins, Chrome integration, gateway token injection (`customHeadersHelper`) |
| **Codex** | Pro/Business subscribers; multi-surface (CLI, VS Code, Desktop, Dots, Cloud TUI) | Breadth across surfaces; strong app-server / programmatic embedding contract; TUI-as-host UX |
| **Gemini CLI** | Codebase-understanding-heavy devs; extensions ecosystem | Sandbox/security posture (SSRF, OAuth scoping), subagent/orchestration foundation, AST direction |
| **Copilot CLI** | GitHub-native and enterprise (Entra, GHE) developers | Sessions as first-class primitives (`sessions list --json`); OS-scoped sandbox; voice; ACP integration |
| **OpenCode** | Cross-platform power users; local-model tinkerers; multi-vendor adoption | Multi-vendor client posture (Firefox/Zen web client); Rust native client (`opencode-native`); i18n |
| **Pi** | Provider-agnostic subscribers (Google AI Ultra, Copilot, llama.cpp) | Provider breadth as feature; extension/deep-hook API; durable conversation lifecycle |
| **Qwen Code** | Server-side / managed-agent operators; Web Shell users | `qwen serve`, Hosted Harness scaling, PR surfacing in shell, event-bus kernel migration |

### Technical approach axes

- **Agent kernel maturity:** Qwen Code is mid-migration to a shared **event-bus agent-loop kernel** (#19827 completes OpenTUI removal). Gemini CLI is building **subagent recovery and timeout primitives** (#30212 `tools.callTimeout`). Codex is investing in **app-server metadata contracts** (#66798 revisions, #66783 managed-gateway rate limits). Claude Code and Copilot CLI are refining **existing** agent loops rather than re-platforming.
- **Sandboxing depth:** Gemini CLI and Copilot CLI have the most developed sandbox story (SSRF hardening, per-OS filesystem rules, corrupt-policy resilience). Codex is patching a Windows sandbox read-root class (#66784 adjacent to #48443). OpenCode's `-32000` on macOS is a *young-feature* instability rather than a sandbox-depth problem.
- **Multi-vendor posture:** Pi treats **provider breadth as a headline feature** (Google AI Ultra, Copilot, llama.cpp, proposed Malibu). OpenCode spans multiple model backends including local quantized Qwen. Gemini CLI is Google-native only. Codex and Claude Code are **provider-locked by design**.
- **Client architecture:** Codex and OpenCode both ship **multiple clients** (CLI, VS Code, desktop, web, Rust TUI). Gemini CLI, Pi, and Qwen Code are **CLI-first**, with Qwen adding a Web Shell as the primary non-TUI surface.
- **Release velocity as a philosophy:** Codex ran **7 releases in 24h** (mostly alphas). Copilot CLI ran **3 patches**. Claude Code shipped a **single substantive minor** (v2.1.341). Others shipped one release. Alpha-churn rate is a proxy for **how much is still being discovered** — Codex's velocity signals high internal iteration and lower stability expectations.

---

## 5. Community Momentum & Maturity

**Highest raw engagement (comment volume, 👍):**
- Claude Code leads outright — #34229 (phone verification) at **746 comments / 819 👍**, and #114233 (Amazon block) at **200 comments / 258 👍** in ~5 days. The tracker's engagement dwarfs others by an order of magnitude, indicating the largest installed base and the loudest feedback loop.
- Pi's Windows strategy thread (#7547) at **102 comments** is remarkable for a smaller tool — a genuine strategic discourse, not just bug reports.
- Qwen Code's #14724 at 617 comments is **bot-tracker noise, not community engagement** — should be discounted.

**Highest iterative velocity (release/PR cadence):**
1. **Codex** — 7 releases/24h, 10+ PRs merged the same day, all surfaced through a live Discussions channel.
2. **Qwen Code** — v0.29.8 + SDK + nightly; PR pipeline is deep (10 key PRs, mostly unmerged, all feature/perf).
3. **OpenCode** — v2.5.1 + Rust client preview; 10 PRs, ~half already fix-linked to issues within the window (notable speed from report → PR).
4. **Gemini CLI** — nightly rhythm; strong security PR batch, all merged same day.
5. **Pi** — v1.9.0 plus 10 PRs, several closing same-day (e.g., #12960).
6. **Claude Code** — 1 release, 4 PRs; **deliberate, low-churn cadence** relative to its issue volume.
7. **Copilot CLI** — 3 patches, **0 PRs updated**; the most "release-as-product" posture with respect to community contribution.

**Maturity markers:**
- **Enterprise-readiness gaps persist** in Copilot CLI (Entra/GHE auth), Claude Code (OAuth/SSO conflicts), and Codex (managed-gateway rate limit reading still landing in PRs).
- **Bot hygiene** is a maturity concern for **Qwen Code** (self-dismissing CI trackers) and **Claude Code** (malware-comment workflow #115627 responding to real supply-chain abuse; stale-bot closings of unresolved bugs).
- **Community-built support layer** (Kith locks, session queues, MCP status providers) is most evident in the **Codex** ecosystem, indicating a platform mature enough to spawn third-party infrastructure.

---

## 6. Trend Signals

### T1 — The "consolidation tax" is being paid in reliability, not features
Every tool's top issues are **known-capability, degraded-operation** reports: model-at-capacity (Codex), Amazon blocked (Claude Code), generalist agent hangs (Gemini CLI), stale session locks (Copilot CLI), Windows console flashing (OpenCode), cache-warming silently off (Pi), headless silent success (Qwen Code). Vendors that make **failure modes observable** — surfaced, capped, and logged — will win the next procurement cycle.

### T2 — Cost and routing transparency is the emerging trust battleground
Codex's capacity cluster explicitly frames the problem as **"quota is available, model is not."** Pi users monitor cache hit-rates and complain when they fall ~46%. Claude Code users document token burn to OOM. Codex shipped spend-limit warnings (#66772) and managed-gateway rate-limit reading (#66783) in direct response. Expect **per-turn cost accounting, model-routing disclosure, and portable budget surfaces** to become standard.

### T3 — Permission models are moving from prompts to policies
The industry chats about permissions as a prompt UX (#12055, #14920), but the bugs are in the **policy engine**: definition-bound MCP approvals, config-reload timing windows, sandbox policy resilience. The next platform differentiator is **verifiable, per-tool, per-tenant policy** — the "surprise permission skip" bugs are trust-destroying precisely because they are invisible.

### T4 — Multi-agent coordination is being invented outside the vendors
Codex Discussions (#66401 Kith, #66747 queues, #66591 orchestration) and Codex's own file-claim/lock ecosystem are the clearest signal that **the platform primitives for multi-agent work do not yet exist in any first-party product**. A first-mover that ships first-class **cross-session locks, queues, and handoffs** would absorb a large, currently-churning third-party surface.

### T5 — Windows and Firefox are the biggest "second-class platform" risk
- **Windows:** Claude Code spellcheck, Codex Desktop stalls/sandbox read-roots, Copilot CLI sandbox DLL relocation, OpenCode console flashing + Smart App Control updater hang, Pi's 102-comment Windows-thread confusion, Qwen TUI regressions on Linux-adjacent environments.
- **Firefox/Zen:** OpenCode second-tab SSE cache blocking (#55369) and invisible modals (#63156) are pure cross-browser validation gaps.

Platform parity is a **documented competitive disadvantage**, and every tool currently carries some debt here.

### T6 — MCP is now infrastructure, and infrastructure must be boring
Every tool has MCP-related issues in its top 10. OAuth refresh, per-tool approval binding, registry policy, and `-32000` errors are the new "database connection pool" problems — unglamorous but load-bearing. Vendors that treat MCP as a **first-class lifecycle surface** with explicit add/remove/refresh/audit workflows will differentiate.

### T7 — Voice, i18n, and multimodal input are real, not garnish
Voice dictation improvements in Copilot CLI, `voice.language`, two-way voice in Claude Code Cow

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report

*Data source: github.com/anthropics/skills | Snapshot: 2026-12-10*

---

## 1. Top Skills Ranking (by community attention)

The repository's most-watched activity is concentrated on **infrastructure fixes** to core skills (`skill-creator`, `mcp-builder`, `docx`/`xlsx`/`pptx`) and a small number of ambitious **new skill proposals**. Note: the PR list shows no comment counts (all `undefined`), so ranking below blends PR recency/update activity with the high-comment Issues they connect to.

| # | Skill / PR | Function | Discussion Highlights | Status |
|---|-----------|----------|----------------------|--------|
| 1 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals; fixes Windows subprocess `select()` failures and runtime-failure false negatives | Ties directly to [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate) and [Issue #1352](https://github.com/anthropics/skills/issues/1352) (parallel-worker UUID cross-match). Most-referenced pain point in the ecosystem. | OPEN |
| 2 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Adapts to `mcp>=2.0.0` API rename (`streamable_http_client`) + custom header config | Fixes [#1668](https://github.com/anthropics/skills/issues/1668); breaks on latest MCP SDK, blocking MCP server scaffolding workflows | OPEN |
| 3 | **skill-creator** — [PR #1997](https://github.com/anthropics/skills/pull/1997) | Correct YAML frontmatter scalar parsing (quotes, escapes, continuations) | Description-optimization receives metadata that diverges from `SKILL.md`; subtle correctness bug affecting eval quality | OPEN |
| 4 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | Report LibreOffice timeout as error; verify output has no residual revision marks | Correctness/trust issue: silent false success on document processing | OPEN |
| 5 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Resolve worksheet-scoped defined names & aliases in `external_links_at_risk` | Fixes [#2013](https://github.com/anthropics/skills/issues/2013); false negatives in external-link detection | OPEN |
| 6 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Remove `shell=True` from `with_server.py` (CWE-78 command injection) | Security hardening of a widely-used testing skill | OPEN |
| 7 | **claude-api** — [Issue #1487](https://github.com/anthropics/skills/issues/1487) | Bundled skill eagerly injects ~156k tokens | Exhausts context window in a single tool call; likely to spawn a fix PR soon | OPEN (Issue) |
| 8 | **delivery-verification** — [PR #1423](https://github.com/anthropics/skills/pull/1423) | Session-end quality gate with two-sided JSONL logging | Latest update 2026-12-09 — very active; part of a broader "quality gate pipeline" proposal ([Issue #1385](https://github.com/anthropics/skills/issues/1385)) | OPEN |

---

## 2. Community Demand Trends (from Issues)

**a) Skill distribution & trust boundaries** — The single hottest issue is [**#492**](https://github.com/anthropics/skills/issues/492) (46 comments): community skills shipped under the `anthropic/` namespace impersonate official skills, enabling trust-boundary abuse. Related: [**#189**](https://github.com/anthropics/skills/issues/189) (duplicate skills from overlapping plugins) and [**#228**](https://github.com/anthropics/skills/issues/228) (org-wide skill sharing).

**b) Evaluation & triggering reliability** — A cluster of high-signal bugs: [**#556**](https://github.com/anthropics/skills/issues/556) (`claude -p` never triggers skills), [**#1352**](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-match UUIDs → false negatives), and [**#202**](https://github.com/anthropics/skills/issues/202) (skill-creator reads like docs, not operational instructions). The community is effectively demanding **a trustworthy eval harness**.

**c) Quality-gate & agent-governance workflows** — [**#1385**](https://github.com/anthropics/skills/issues/1385) proposes a three-stage pipeline (pre-task calibration → adversarial review → delivery verification). [**#412**](https://github.com/anthropics/skills/issues/412) proposes `agent-governance` (policy enforcement, threat detection, audit trails). Clear appetite for **verification and safety skills**, not just generation.

**d) Memory & context efficiency** — [**#1329**](https://github.com/anthropics/skills/issues/1329) proposes `compact-memory` (symbolic notation for agent state); [**#1487**](https://github.com/anthropics/skills/issues/1487) flags a 156k-token eager injection. Context economy is a recurring theme.

**e) New skill directions proposed** — notion-spec-to-implementation, quantitative-resume-auditor, md2video-audio, pyxel (retro games), scnet-hpc, proofcore-contract-auditor (Web3), document-typography. Broad but each fills a concrete niche.

**f) Cross-platform robustness** — Windows breakages recur ([#1120](https://github.com/anthropics/skills/issues/1120) xlsx `AF_UNIX`; [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator `select()`). A persistent, under-served demand.

---

## 3. High-Potential Pending Skills (active, unmerged)

These PRs show recent updates and/or clear review momentum — likely to land first:

- **[PR #1423](https://github.com/anthropics/skills/pull/1423)** — `delivery-verification` (session-end quality gate). *Updated 2026-12-09* — freshest activity in the dataset; anchored by Issue #1385.
- **[PR #1730](https://github.com/anthropics/skills/pull/1730)** — `academy-guide` dead-URL fix. *Updated 2026-12-02*; small, verifiable, low-risk.
- **[PR #1975](https://github.com/anthropics/skills/pull/1975)** — `pptx` thumbnail `--cols` validation. *Updated 2026-12-06*; trivial argparse fix, fixes #1809.
- **[PR #1681](https://github.com/anthropics/skills/pull/1681)** — `skill-creator` direct-execution + usage paths. *Updated 2026-11-19*.
- **[PR #1143](https://github.com/anthropics/skills/issues/1143)** *(Issue)* — Change account email to prevent workspace data loss. 22 👍 — highest-voted request; platform-level, not a skill.
- **[PR #525](https://github.com/anthropics/skills/pull/525)** — `pyxel` retro game dev skill. Long-lived (since March) but still receiving updates (2026-11-01) — sustained author commitment.
- **[PR #1245](https://github.com/anthropics/skills/pull/1245)** — `notion-spec-to-implementation` + `quantitative-resume-auditor`. *Updated 2026-10-15*.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for more skills, but for a trustworthy skill lifecycle — reliable triggering/evaluation, safe distribution under a verified namespace, and built-in quality gates — because the ecosystem's growth is now bottlenecked by trust and correctness rather than by capability coverage.**

---

*Report compiled from `anthropics/skills` PRs (top 20 by comments) and Issues (top 15 by comments). Comment counts for PRs were unavailable (`undefined`) in the source data; ranking reflects update recency and linkage to high-comment Issues.*

---

# Claude Code Community Digest — 2026-12-10

## 1. Today's Highlights

The most significant release today is **v2.1.341**, which introduces `customHeadersHelper` for gateway token injection and fixes a session startup regression. Meanwhile, a **content-safety regression blocking all of amazon.com** (#114233) has exploded to 258 👍 and 200 comments since Dec 5, and an old **phone verification bug** (#34229) continues to be the highest-engagement thread on the tracker at 746 comments. The day also surfaced a notable security-development signal: PR #115627 proposes a workflow to auto-hide malware comments after new accounts began posting disguised PowerShell "fixes" on bug reports.

## 2. Releases

**v2.1.341**
- **Added `customHeadersHelper`**: a configurable command that injects HTTP headers into model requests — aimed at gateway/proxy setups that require short-lived tokens (e.g., rotating auth or enterprise gateways). This is a meaningful unblock for orgs fronting Claude Code with custom infrastructure.
- **Fixed session auto-mode regression**: sessions no longer start in auto mode when `"defaultMode": "default"` is set at the top level of managed or user settings.

## 3. Hot Issues

1. **[#34229](https://github.com/anthropics/claude-code/issues/34229) — Phone verification [invalid, BUG]** · 746 comments · 819 👍
   A long-lived (since March 2026) verification blocker with the highest engagement on the tracker. The sheer comment count signals an unresolved onboarding/auth friction affecting a large cohort of users.

2. **[#69044](https://github.com/anthropics/claude-code/issues/69044) — Recurring errors documented over months of daily use [bug, area:model]** · 200 comments
   A structured, months-long error journal from a daily user (originally in German). Notable as one of the most thorough qualitative bug datasets the community has produced; reflects model-reliability concerns rather than a single defect.

3. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Claude in Chrome blocks all of amazon.com [bug, regression, area:chrome]** · 200 comments · 258 👍
   Since Dec 5, every amazon.com URL is refused with "not allowed due to safety restrictions," breaking Amazon Ads, KDP, and product-page workflows that worked on Dec 4. A clear regression with strong community reaction — this is today's most operationally disruptive issue.

4. **[#58693](https://github.com/anthropics/claude-code/issues/58693) — Spell checking cannot be turned off (Windows desktop) [bug, area:desktop]** · 34 comments · 24 👍
   Uncontrollable spellcheck makes entered text hard to read. A small but persistent quality-of-life defect on Windows desktop that users have been unable to work around.

5. **[#14920](https://github.com/anthropics/claude-code/issues/14920) — Allow disabling individual plugin skills [enhancement, area:skills, area:plugins]** · 20 comments · 105 👍
   Users want per-skill granularity (e.g., keep `:commit` but disable `commit-push-pr`). High 👍 relative to comments — a strong signal for plugin/skill ergonomics.

6. **[#88502](https://github.com/anthropics/claude-code/issues/88502) — Multiple simultaneous spellchecker languages (desktop) [enhancement]** · 17 comments · 21 👍
   Multilingual developers want concurrent dictionaries. Notable for the community-sourced workaround (manual `Preferences` edit) documented in the thread.

7. **[#106126](https://github.com/anthropics/claude-code/issues/106126) — Projects: effort setting removed, coordinator locked to Opus 5.5 at low effort [regression]** · 11 comments · 9 👍
   A beta-era control removed from Project settings, removing user ability to tune model/effort. Regression in configurability for Claude Code Projects.

8. **[#99728](https://github.com/anthropics/claude-code/issues/99728) — Sandbox creates stray `.claude/.cc-writes/` dirs in nested subfolders [bug, area:sandbox, macOS]** · 8 comments · 26 👍
   macOS Seatbelt sandbox litters repositories with empty write-tracking directories. High 👍 density indicates broad annoyance with repo pollution.

9. **[#92582](https://github.com/anthropics/claude-code/issues/92582) — `permissions.blockReadsOutsideWorkingDirectories` ignores `additionalDirectories` [bug, has repro, area:permissions]** · 4 comments · 4 👍
   A security-relevant permissions bug: project/local `additionalDirectories` are not honored, undermining a deliberate hardening feature. Ships with a reproduction.

10. **[#115893](https://github.com/anthropics/claude-code/issues/115893) — 18 subagents (12 self-forked), 266M cached tokens, session OOM-killed [bug, area:cost, area:agents]** · 1 comment
    Written by the model itself: a simple diff report fanned out into runaway subagent spawning, burning 266M cached tokens in 16 minutes before OOM. The clearest recent example of agent-fanout cost/recursion risk.

## 4. Key PR Progress

1. **[#26056](https://github.com/anthropics/claude-code/pull/26056) [CLOSED] — Fix code-review plugin posting to GitHub without `--comment`** · apoorvdarshan
   Hardens guardrails so the plugin stops at terminal output unless `--comment` is passed — adds a top-level behavioral rule, gates steps 8–9, and adds a NEVER-post note. Fixes #16606.

2. **[#116004](https://github.com/anthropics/claude-code/pull/116004) [OPEN] — Check flag values in `gh.sh`** · mhegazy
   Tightens `scripts/gh.sh`: rejects flag values starting with `-`, rejects flags missing required values, and enforces numeric `--comments`. A small but sensible hardening of internal tooling.

3. **[#115627](https://github.com/anthropics/claude-code/pull/115627) [OPEN] — Workflow to hide malware comments** · poteat
   Since Dec 7, new accounts have been replying to bug reports with PowerShell one-liners that download and run hidden scripts, presented as fixes. This workflow auto-hides such comments from non-contributors/non-maintainers — an important supply-chain/security response for the tracker.

4. **[#82981](https://github.com/anthropics/claude-code/pull/82981) [CLOSED] — "automatizar inventario insumos"** · Eduardo-neira
   Closed with no substantive description; included for completeness of today's PR activity.

*(Only 4 PRs were updated in the last 24h; the remaining slots are empty by data availability, not by omission.)*

## 5. Hot Discussions

*No Discussions data was provided in the source dataset; this section is omitted.*

## 6. Feature Request Trends

Distilled from today's issues and PRs:

- **Granular control surfaces**: per-skill enable/disable (#14920), per-session management (#114421, #91945), nested project sessions (#112765), and restored model/effort selection in Projects (#106126). Users consistently want finer-grained toggles rather than all-or-nothing behavior.
- **Cross-project & cross-session orchestration**: project-to-project communication (#115956), nested session views (#112765), and multi-task-per-folder support (#115290) point to demand for managing many concurrent workstreams.
- **Localization & input quality**: multi-language spellcheck (#88502), spellcheck in VS Code chat input (#81814), and disable-able spellcheck (#58693).
- **Voice & multimodal input**: two-way voice mode in Cowork (#98918) beyond dictation.
- **Cost/plan alignment**: fast-mode allowance within subscription plans (#83302) — Max users want premium features without a separate credits balance.
- **Platform parity**: session management, spellcheck, and MCP connectivity requests span VS Code, Windows desktop, macOS, and Android (#81814, #116047, #116042).

## 7. Developer Pain Points

- **Content-safety regressions with broad blast radius**: The amazon.com block (#114233) is the sharpest example — a policy change silently breaking established daily workflows, with no user-side override.
- **Runaway agent behavior and cost exposure**: Subagent fanout (#115893), parallel agent exhaustion of usage limits (#114527), and repeated CI-suite re-runs during review (#114501) all point to insufficient guardrails around autonomous execution. Notably, several of these are re-raises of issues closed by a stale bot without fixes.
- **Permissions/security correctness**: `blockReadsOutsideWorkingDirectories` ignoring `additionalDirectories` (#92582) and OAuth forcing SSO despite it being disabled (#116045) erode trust in the settings model.
- **Authentication & connectivity fragility**: Phone verification (#34229), SSO enforcement (#116045), Remote Control session drops (#104410), GitHub integration false-negatives (#114415), and Chrome extension sign-in loss (#116005) collectively describe an auth/session layer that fails in many environments.
- **Model behavior reliability**: Partial reading of pasted context (#114577) and piecemeal application of corrections (#114530) create repeated escalation loops — a recurring qualitative theme in #69044.
- **Tracker hygiene**: A wave of malware-spam comments (#115627) and stale-bot closures of unresolved bugs add noise that makes it harder for maintainers and users to track real problems.
- **Platform-specific defects**: Windows spellcheck (#58693), macOS sandbox directory litter (#99728), and MTU/ECONNRESET networking issues (#100706) show persistent per-platform rough edges.

---
*Digest compiled from github.com/anthropics/claude-code activity on 2026-12-10. Issue/PR counts reflect items updated in the last 24 hours.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-10

## 1. Today's Highlights

Release activity is concentrated on the 0.177.0-alpha line (six alpha cuts in 24h), while the 0.176.x branch picks up a patchogue-style alpha. On the community side, the dominant story remains a broad, cross-platform wave of "Selected model is at capacity" reports affecting Windows desktop, macOS, and the VS Code extension—even on Pro 20x and Business tiers with quota remaining. In parallel, a large batch of PRs landed around TUI UX, MCP tooling, and app-server metadata, suggesting active investment in the agent-surface and remote-control layers.

## 2. Releases

*(7 releases in last 24h)*

- **rust-v0.177.0-alpha.6** — latest cut of the 0.177.0 alpha line. [Release](https://github.com/openai/codex/releases)
- **rust-v0.177.0-alpha.5**, **alpha.4**, **alpha.3**, **alpha.2.1**, **alpha.2** — rapid iteration series; alpha.2.1 indicates a hotfix-on-alpha pattern rather than a fresh feature branch.
- **rust-v0.176.0-alpha.10.1** — patch on the previous alpha line.

No release notes beyond version bumps were provided, so change content is not summarized here.

## 3. Hot Issues

*(Top 10 by community activity and signal value)*

1. **#35549 — Chrome Browser Use blocks explicitly allowed WeChat Channels admin page** (26 comments, 👍2). A safety-check false positive on an allowlisted domain. Notable because it directly pits browser-use policy against user-configured allowlists; 5+ months open. [Link](https://github.com/openai/codex/issues/35549)
2. **#54520 — `Browser.list_tabs` fails with "Browser access requires the originating browser context"** (24 comments, 👍3). A reproducible regression in Chat mode's browser bridge, still open after ~2 months. [Link](https://github.com/openai/codex/issues/54520)
3. **#62732 — CLI local file links open in sidebar viewer; `file_opener` ignored** (20 comments, **👍44**). Highest-upvoted issue in this batch. Strong signal that CLI users want OS-native file opening to be authoritative, not overridden by the TUI. [Link](https://github.com/openai/codex/issues/62732)
4. **#63779 — Windows Desktop stalls during reasoning, prolonged reconnects, capacity errors** (18 comments). Combines performance degradation with the capacity-error cluster—representative of the Windows cohort complaints. [Link](https://github.com/openai/codex/issues/63779)
5. **#48443 — Windows/WSL permission path cannot be represented losslessly; blocks tool execution** (16 comments). A sandbox/tooling correctness bug that silently breaks all local tool execution—serious for WSL developers. [Link](https://github.com/openai/codex/issues/48443)
6. **#65894 — "Selected model is at capacity"** (14 comments). One of the largest threads in the capacity-error cluster; Windows 11 Pro + CLI 0.174.0. [Link](https://github.com/openai/codex/issues/65894)
7. **#64103 — Severe Desktop performance degradation + capacity errors despite no account limits** (13 comments). Notes onset "since November 24"—useful timeline anchor for the regression window. [Link](https://github.com/openai/codex/issues/64103)
8. **#65639 — Capacity error, Pro subscriber, "first day after purchase everything worked"** (12 comments). Illustrates the user-impact pattern: quota is available, model is not. [Link](https://github.com/openai/codex/issues/65639)
9. **#66659 — [macOS][Dots] Local project/thread ops fail with MCP -32000** (10 comments, **👍10**). Fresh and fast-rising; MCP -32000 blocking Dots on macOS is a notable hit to the newest feature surface. [Link](https://github.com/openai/codex/issues/66659)
10. **#16415 — Always-expand-all inspection mode in desktop thread UI** (👍**27**). Enhancement rather than bug, but one of the highest-upvoted asks in the batch—users want to supervise agents live without constant manual expansion. [Link](https://github.com/openai/codex/issues/16415)

Honorable mentions: **#63379** (Windows: can't add Cloud Threads to Sections), **#65150** (Business-tier CLI stuck in "Working"), **#64320** (throttling/model-substitution/billing complaint), **#49626** (now CLOSED — Windows dot offline behind explicit proxy).

## 4. Key PR Progress

*(Top 10 by surface area / import; all authored by copyberry[bot], all CLOSED on 2026-12-10)*

1. **#66831 — Show thread renames immediately in the TUI.** Optimistic title update + ordered save queue; removes perceived lag on `/rename`. [Link](https://github.com/openai/codex/pull/66831)
2. **#66826 — Support uploaded skill mentions in Cloud TUI threads.** Loads signed-in user's uploaded skills as a catalog—closes a functional gap between Cloud and TUI. [Link](https://github.com/openai/codex/pull/66826)
3. **#66818 — Let hosts disable app tool preapprovals.** Resolves `approve` → `auto` when the host opts out, restoring normal approval checks. Important for host/embedder policy control. [Link](https://github.com/openai/codex/pull/66818)
4. **#66812 — Expose MCP tool calls in app-server turn metadata.** Adds `mcpToolCall` with resource read/create/update attribution and provider credit. Directly relevant to the MCP visibility gap behind #66659. [Link](https://github.com/openai/codex/pull/66812)
5. **#66798 — Expose thread item revisions for cache reuse across resume.** Adds opaque `itemsRevision` to paginated `thread/resume`—lets clients invalidate stale pages. [Link](https://github.com/openai/codex/pull/66798)
6. **#66789 — Preserve subagent and side-chat views across TUI thread switches.** Fixes loss of live subagent views on conversation switch. [Link](https://github.com/openai/codex/pull/66789)
7. **#66785 — Defer inline images in app-server thread history lists.** Adds an experimental opt-in to fetch image payloads lazily—meaningful for large history pages. [Link](https://github.com/openai/codex/pull/66785)
8. **#66784 — Honor configured read roots in Windows sandbox setup.** Addresses a class of Windows sandbox access failures adjacent to #48443. [Link](https://github.com/openai/codex/pull/66784)
9. **#66783 — Read usage and spend limits from managed gateways.** Extends `account/rateLimits/read` to managed gateways and custom OpenAI-auth providers. Directly responsive to rate-limit transparency demands. [Link](https://github.com/openai/codex/pull/66783)
10. **#66774 — Enable custom MCP status line providers by default.** Promotes the custom footer from experimental to stable, no restart required. Pairs with **#66773** (versioned TUI rendering contract) and **#66772** (monthly spend-limit warnings in the transcript). [Link](https://github.com/openai/codex/pull/66774)

Other notables: **#66793** (Windows daemon PID file publication), **#66782** (skip MCP startup notifications for iOS/Android remote control), **#66779** (Unix stdio MCP descendant cleanup), **#66775** (better inline-audio token estimates), **#66830** (JSON-RPC response-matching test fix).

## 5. Hot Discussions

**Q&A**
- **#66591 — How to build a reliable autonomous engineering team with Claude Code + Codex?** (7 comments) — Multi-agent orchestration is the emerging question of the quarter. [Link](https://github.com/openai/codex/discussions/66591)
- **#66726 — Can the Codex GitHub App trigger deployments from `check_suite.completed`?** (1 comment) — Narrow CI/CD integration question, but the answer matters for Vercel-style preview deploys. [Link](https://github.com/openai/codex/discussions/66726)

**Show and tell**
- **#66786 — How a Codex-assisted reviewer decided what to verify next (Family 266).** A worked example of Codex reviewing a mathematical preprint across eight stages. [Link](https://github.com/openai/codex/discussions/66786)
- **#66671 — Benchmark: cutting Codex token burn by 91.67% (5.75× throughput) via execution-layer context & quota gating (ZenithCore).** Third-party wrapper claims; treat numbers as vendor-reported until independently reproduced. [Link](https://github.com/openai/codex/discussions/66671)
- **#66806 — Agent Skill for Codex CLI: China mutual fund portfolios with 2-step human confirmation.** Explicit human-in-the-loop design for a financial action—a good pattern to copy. [Link](https://github.com/openai/codex/discussions/66806)
- **#66757 — PPHTML-BD: live HTML pages inside PowerPoint slide shows.** Agent skill for interactive decks (Codex/Claude Code/Gemini CLI). [Link](https://github.com/openai/codex/discussions/66757)
- **#66745 — Two UI skills for Codex: form testing for first-time users, then targeted fixes.** Narrower-question prompting pattern; useful framing. [Link](https://github.com/openai/codex/discussions/66745)
- **#66747 — A queue for Codex CLI sessions across JetBrains projects.** "Which terminal needs my attention" dashboard for GoLand. [Link](https://github.com/openai/codex/discussions/66747)
- **#66805 — iCloud AI Todo: see a Codex run's Task Master tasks on iPhone/Watch.** Read-only bridge; Task Master stays source of truth. [Link](https://github.com/openai/codex/discussions/66805)
- **#66658 — Can your local model handle a Codex code review?** Magnitude Subagent MCP plugin for delegating read-only tasks to a local model. [Link](https://github.com/openai/codex/discussions/66658)
- **#66401 — Kith: file claims shared between Codex, Claude Code, and Cursor sessions.** Local MCP server + CLI that records path ownership across agents—addresses real multi-agent collision pain. [Link](https://github.com/openai/codex/discussions/66401)
- **#63452 — "Bring my AI to me": a beach handoff playtest.** Non-coding but instructive on human↔agent coordination UX. [Link](https://github.com/openai/codex/discussions/63452)

## 6. Feature Request Trends

- **Live supervision / always-expanded inspection UI** (#16415) — users want to watch and steer agents without repeatedly expanding collapsed steps.
- **First-class remote/GUI parity** (#45386) — consistent desktop-app, web, and remote access to *existing* host sessions, not just new ones.
- **Multi-agent coordination primitives** — file-claim locking (#66401), session queues (#66747), and orchestration patterns (#66591). The ecosystem is building what the platform does not yet provide.
- **Programmable/scriptable app-server contracts** (#52780) — a supported all-tools-off / ToolPolicy for text-only workers.
- **MCP and skill discoverability** — uploaded skill mentions in Cloud TUI (#66826), MCP tool-call metadata (#66812), custom status line providers (#66774). Third-party skill and MCP ecosystems are growing faster than first-party surfacing.
- **Rate-limit and spend transparency** — managed-gateway usage read (#66783), in-transcript budget warnings (#66772).

## 7. Developer Pain Points

1. **Persistent "Selected model is at capacity" errors** — the single most repeated complaint across this window (#65894, #65639, #64103, #65626, #64954, #65132, #65475, #65616, #65922, #65150, #65693, #65823, #64116, #63674, #64713). Affects Plus, Pro 20x, and Business accounts on Windows, macOS, and VS Code. Reported onset clusters around late November 2026, and users explicitly report available quota remaining. This is the highest-priority signal in the dataset.
2. **Windows Desktop instability cluster** — stalls during reasoning, prolonged reconnects, and performance degradation (#63779, #64103, #65653, #63379). Multiple reports cite VPN/system-proxy environments, but reports also appear without them.
3. **Sandbox/tooling correctness on Windows & WSL** — #48443 (lossless permission path) blocks all local tool execution; adjacent Windows sandbox read-root handling is partially addressed by #66784.
4. **Browser-use policy conflicts** — allowlisted domains blocked by safety checks (#35549) and Chat-mode browser bridge regressions (#54520). Both long-lived and unresolved.
5. **TUI/CLI behavior overriding user intent** — `file_opener` ignored, links forced into sidebar viewer (#62732, 👍44). Small in scope, high in sentiment.
6. **Newer surfaces breaking quickly** — Dots/MCP -32000 on macOS (#66659) and the Windows dot-offline/proxy issue (#49626, now closed). Features are shipping faster than their remote/MCP plumbing is stabilizing.
7. **Trust and support fatigue** — #64320 alleges undisclosed throttling and silent model substitution; several capacity threads voice similar suspicions. Even where unverified, the volume signals a transparency gap around model routing and quota accounting.

---

*Digest generated from github.com/openai/codex data for 2026-12-10. Comment counts and reactions are as reported in the source data. Sorted by activity within each section; links point to the corresponding issue, PR, or discussion.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-10

## 1. Today's Highlights

A new nightly (`v0.75.0-nightly.20261210`) shipped, but the dominant theme across the tracker today is **subagent reliability**. A cluster of P1/P2 issues (goal-masking on MAX_TURNS, generalist agent hangs, browser agent failures) and multiple PRs (symlinked agents, MCP approval binding, OAuth token scoping) show maintainers actively hardening the agent and MCP permission surfaces. Security-oriented PRs — SSRF in web-fetch, sandbox policy resilience, and a benign fork-PR CI execution PoC — also drew attention.

## 2. Releases

**v0.75.0-nightly.20261210.g35ffa2f5c** ([PR #30719](https://github.com/google-gemini/gemini-cli/pull/30719), [Release](https://github.com/google-gemini/gemini-cli/releases))
- Automated nightly version bump (`0.75.0-nightly`), building on the v0.74.0-preview.0 and v0.73 changelog rollups. No user-facing feature notes beyond the version bump and changelog generation.

## 3. Hot Issues

1. **[#22323 — Subagent recovery after MAX_TURNS reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)** (P1, 14 comments) — `codebase_investigator` reports `status: "success"` even when it hit the turn limit mid-analysis. Masked failures undermine trust in agent results; the most-commented issue today.
2. **[#19873 — Bash affinity via Zero-Dependency OS Sandboxing & Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873)** (P2, 9 comments) — Proposal to let Gemini 3 lean into native POSIX tool use safely. A strategic direction issue with sustained interest.
3. **[#21409 — Generalist agent hangs](https://github.com/google-gemini/gemini-cli/issues/21409)** (P1, 8 comments, 8 👍) — Agent deferral hangs indefinitely (up to an hour) on trivial tasks like folder creation. Highest community upvote count today — a major usability blocker.
4. **[#22745 — Assess AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)** (P2, 7 comments) — EPIC exploring AST tools to reduce misaligned reads and token noise. Signals a push toward higher-precision codebase understanding.
5. **[#21968 — Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)** (P2, 7 comments) — Anecdotal but widely shared: custom skills are ignored unless explicitly invoked. Highlights a gap between capability and default behavior.
6. **[#22232 — Browser agent resilience: session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232)** (P3, 6 comments) — Requests automatic recovery from locked browser profiles instead of fail-fast. Matters for persistent-session workflows.
7. **[#22267 — Browser agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267)** (P2, 5 comments) — `maxTurns` and other configs are silently dropped despite correct registry merging. Config integrity bug.
8. **[#22672 — Agent should stop/discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)** (P2, 4 comments) — Model uses `git reset`/`--force` when safer options exist. Safety-critical for production repos.
9. **[#21983 — Browser subagent fails on Wayland](https://github.com/google-gemini/gemini-cli/issues/21983)** (P1, 4 comments) — Platform-specific browser agent failure. Linux desktop users affected.
10. **[#24246 — 400 error with >128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)** (P2, 3 comments) — Context-window/tool-count overflow as extension ecosystems grow. Points at a scaling limit for MCP-heavy setups.

## 4. Key PR Progress

1. **[#30723 — fix(editor): quote args for cmd.exe](https://github.com/google-gemini/gemini-cli/pull/30723)** — Fixes Windows paths with spaces opening wrong files; mirrors an earlier `openDiff` fix.
2. **[#30722 — fix(core): recognize symlinked agent markdown files](https://github.com/google-gemini/gemini-cli/pull/30722)** — Directly closes [#20079](https://github.com/google-gemini/gemini-cli/issues/20079); enables dotfile-managed agent definitions.
3. **[#30724 — Benign fork-PR CI execution PoC](https://github.com/google-gemini/gemini-cli/pull/30724)** (CLOSED) — Authorized OSS VRP supply-chain test of whether unapproved fork-PR code can reach `GEMINI_API_KEY` in CI. Notable for security transparency.
4. **[#30579 — fix(sandbox): corrupt policy file no longer drops restrictions](https://github.com/google-gemini/gemini-cli/pull/30579)** — Prevents truncated `sandbox.toml` from silently re-enabling overrides. Important security hardening.
5. **[#30478 — Bind MCP tool approvals to the tool definition](https://github.com/google-gemini/gemini-cli/pull/30478)** (CLOSED) — Prevents stale name-only approvals from silently covering re-registered MCP tools after `tools/list_changed`.
6. **[#30477 — fix(web-fetch): prevent SSRF via DNS hostnames and redirects](https://github.com/google-gemini/gemini-cli/pull/30477)** (CLOSED) — Closes a redirect-based SSRF bypass in the web-fetch proxy.
7. **[#30475 — Bind stored MCP OAuth tokens to their server URL](https://github.com/google-gemini/gemini-cli/pull/30475)** (CLOSED) — Tokens are withheld rather than replayed if the MCP server URL is repointed.
8. **[#30212 — feat(core): configurable per-tool-call timeout](https://github.com/google-gemini/gemini-cli/pull/30212)** (P3, help wanted) — Adds `tools.callTimeout` producing a recoverable `TOOL_CALL_TIMEOUT`, directly relevant to hang reports like #21409.
9. **[#30464 — feat(cli): /fork command and rewind fork option](https://github.com/google-gemini/gemini-cli/pull/30464)** (CLOSED) — Non-destructive conversation branching via `/fork [name] [--stay]`.
10. **[#30585 — fix(cli): clear saved Gemini API key on /auth signout](https://github.com/google-gemini/gemini-cli/pull/30585)** — Closes a credential-retention gap where logout left API keys in `HybridTokenStorage`.

## 5. Hot Discussions

No Discussion data was provided for this digest, so this section is omitted.

## 6. Feature Request Trends

- **Smarter context ingestion**: AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and token-frugal "tactful extraction" ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)) dominate the efficiency roadmap.
- **Agent autonomy & orchestration**: backgroundable local agents ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), parallel subagent collaboration/shared memory ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)), and better auto-invocation of skills ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)).
- **Persistent task tracking**: replacing in-context `WriteToDo` with file-based CRUD ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Observability**: surfacing subagent trajectories via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)) and including subagent context in `/bug` reports ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)).
- **Self-awareness**: accurate CLI flags, hotkeys, and self-execution knowledge ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## 7. Developer Pain Points

- **Silent failure states**: Agents reporting success after hitting limits ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)) and ignores of `settings.json` ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)) erode trust in results.
- **Hangs and timeouts**: Generalist agent hangs ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)) and the vite interactive-prompt stall ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)) are recurring blockers; the per-tool-call timeout PR ([#30212](https://github.com/google-gemini/gemini-cli/pull/30212)) is the emerging mitigation.
- **Destructive command risk**: Unsafe `git reset`/`--force` usage ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) remains a top safety concern.
- **Config/discovery friction**: Symlinked agents ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)) and >128-tool 400 errors ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) show the agent/config surface outgrowing current handling.
- **Workspace hygiene**: Models littering temp scripts across directories ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and orphaned `projects.json` tmp files ([#30671](https://github.com/google-gemini/gemini-cli/pull/30671)).

---
*Generated from github.com/google-gemini/gemini-cli activity on 2026-12-10. Counts and statuses reflect data captured at generation time.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-10

## 1. Today's Highlights

Three patch releases shipped in the last 24 hours (v1.0.124 through v1.0.125-1), headlined by a new non-interactive `copilot sessions list` command with `--json` output and OS-scoped sandbox filesystem rules. Voice dictation also expanded with explicit `voice.language` configuration. On the issue tracker, the community is heavily focused on session lifecycle reliability (stale lock files, unrevivable sessions) and authentication friction across Entra ID, GHE.com, and remote MCP OAuth flows.

## 2. Releases

**v1.0.125-1**
- **Added:** `copilot sessions list` — enumerate local or remote sessions without entering the interactive CLI, with `--json` for scripting.
- **Improved:** Sandbox filesystem rules using native absolute paths now scope to only the OS the CLI is running on.

**v1.0.125-0**
- **Improved:** The Copilot Fusion feedback prompt now appears inline in conversation, so users can keep typing without dismissing it.
- **Improved:** `/sandbox policy` now surfaces the host OS, filesystem rules grouped by OS, and locked managed rules separately.

**v1.0.124**
- Voice dictation can answer free-text prompts when Copilot asks clarifying questions.
- New `voice.language` setting to pin the expected dictation language instead of relying on autodetection.
- Sandbox filesystem rules can now be configured separately per platform (Windows / Linux / macOS).

*Note: Release note text for some entries is truncated in the source data.*

## 3. Hot Issues

1. **[#5611](https://github.com/github/copilot-cli/issues/5611) — macOS Entra sign-in window ignores keyboard/paste (13 comments, 👍3)** — A hard blocker for org users: the Microsoft sign-in webview accepts no keystrokes or Cmd+V. Highest-traffic issue of the day and a total authentication dead-end on OSX.
2. **[#4805](https://github.com/github/copilot-cli/issues/4805) — Sessions unrevivable due to stale `inuse.<pid>.lock` (9 comments)** — Long-running (since September) session-lifecycle bug: crashes leave lock files that are never reclaimed, permanently blocking resume even though session data is intact. Undermines trust in session persistence.
3. **[#5571](https://github.com/github/copilot-cli/issues/5571) — Updater fails with GHE.com-only login (8 comments, 👍2)** — Enterprise Cloud users on `*.ghe.com` hosts hit "GitHub credential owner did not provide a token" during update. Reproduced across multiple 1.0.115-x builds; a workaround exists but the default path is broken.
4. **[#4764](https://github.com/github/copilot-cli/issues/4764) — Auto-approval silently expires after ~1 hour (7 comments)** — Assisted permissions mode stops working mid-session, forcing a new session to recover. A long-standing (since September) reliability issue for long agentic workflows.
5. **[#2411](https://github.com/github/copilot-cli/issues/2411) — Shift+Enter should insert newline (CLOSED, 7 comments, 👍6)** — A classic input-ergonomics regression that finally closed today, likely to the relief of many multi-line prompt writers.
6. **[#4203](https://github.com/github/copilot-cli/issues/4203) — Remote MCP OAuth forces interactive re-auth despite valid refresh token (CLOSED, 6 comments, 👍6)** — Closed today. The CLI previously ignored cached refresh tokens (RFC 6749 §6) and dropped MCP tools entirely. High-impact for anyone relying on OAuth-protected MCP servers.
7. **[#5354](https://github.com/github/copilot-cli/issues/5354) — ACP doesn't advertise Copilot Fusion or tier config (5 comments, 👍16)** — Highest-upvoted open issue in today's set. ACP clients like T3 Code can't display Fusion or its tier selector, breaking feature parity between interactive and programmatic surfaces.
8. **[#5155](https://github.com/github/copilot-cli/issues/5155) — "Registry only" MCP policy drops repo-configured servers (CLOSED, 4 comments)** — Closed today. Cloud agent silently discarded all repo-configured MCP servers under Registry-only policy because proxy-bridged configs couldn't be fingerprinted. Significant for enterprise deployments.
9. **[#5718](https://github.com/github/copilot-cli/issues/5718) — Windows sandbox: `protoc.exe` fails with "Illegal System DLL Relocation" (3 comments)** — New sandbox regression that blocks a common build tool even for `--version`. Reproduced without any project context, suggesting a sandbox loader issue.
10. **[#5651](https://github.com/github/copilot-cli/issues/5651) — Remote MCP re-sign-in multiple times per day (3 comments, triage:needs-human)** — Persisted OAuth credentials become unreadable and cached refresh grants are lost; one user reports 5+ re-auths daily across all Entra ID-protected servers simultaneously.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (total: 0 items). This section is omitted.

## 5. Hot Discussions

No discussion data was provided. This section is omitted.

## 6. Feature Request Trends

Distilling requests from the issue stream:

- **Headless / scripting-friendly session management** — `copilot sessions list --json` is a direct response; the community continues to push for more non-interactive surfaces (see also [#4504](https://github.com/github/copilot-cli/issues/4504) on quota API correctness and [#5592](https://github.com/github/copilot-cli/issues/5592) on stdio transport robustness for SDK users).
- **Terminal/session restoration** — [#5637](https://github.com/github/copilot-cli/issues/5637) (CLOSED) requested Program Resume Protocol (OSC 7577) support so terminals/multiplexers can restore conversations after reboot.
- **OS-scoped sandbox configuration** — v1.0.124/125 shipped per-OS filesystem rules and per-OS policy visibility, directly addressing cross-platform sandbox confusion.
- **ACP feature parity** — [#5354](https://github.com/github/copilot-cli/issues/5354) asks for Copilot Fusion and tier configuration to be advertised over ACP, so third-party clients (T3 Code) can match the interactive experience.
- **Agent-initiated notifications** — [#5715](https://github.com/github/copilot-cli/issues/5715) requests custom user-facing notifications via the desktop app, beyond session-level events.
- **Voice input breadth** — Voice dictation expanded this week (free-text answers, `voice.language`), signaling continued investment in hands-free workflows.

## 7. Developer Pain Points

Recurring frustrations across the tracker, ranked by frequency and severity:

1. **OAuth / auth fragility is the dominant theme.** Entra ID sign-in broken on macOS ([#5611](https://github.com/github/copilot-cli/issues/5611)), GHE.com updater token failures ([#5571](https://github.com/github/copilot-cli/issues/5571)), remote MCP refresh-token mishandling ([#4203](https://github.com/github/copilot-cli/issues/4203), [#5636](https://github.com/github/copilot-cli/issues/5636), [#5651](https://github.com/github/copilot-cli/issues/5651)), and Windows WorkIQ sign-in hangs ([#5717](https://github.com/github/copilot-cli/issues/5717)). Users are repeatedly forced into interactive re-auth during long or automated sessions.

2. **Session lifecycle reliability.** Stale `inuse.<pid>.lock` files survive crashes and permanently brick sessions ([#4805](https://github.com/github/copilot-cli/issues/4805), [#3255](https://github.com/github/copilot-cli/issues/3255)). For a tool whose value proposition includes resumable agentic sessions, this is a critical trust gap.

3. **Silent degradation of permissions and tools.** Assisted-mode auto-approval expires after ~1 hour ([#4764](https://github.com/github/copilot-cli/issues/4764)); MCP tools vanish at token expiry ([#5636](https://github.com/github/copilot-cli/issues/5636)); "Yes" approval prompts become unselectable ([#5723](https://github.com/github/copilot-cli/issues/5723)). Failures are often invisible until the agent stalls.

4. **Windows sandbox friction.** DLL relocation errors for `protoc.exe` ([#5718](https://github.com/github/copilot-cli/issues/5718)) and allowlisted TCP connections still blocked with `AccessDenied` ([#5580](https://github.com/github/copilot-cli/issues/5580)) suggest the sandbox's network/filesystem mediation needs hardening on Windows.

5. **Long-session scalability.** Large `events.jsonl` files (~808 MB) kill the stdio transport ([#5592](https://github.com/github/copilot-cli/issues/5592)); macOS sync bash commands hang until `stop_bash` ([#5720](https://github.com/github/copilot-cli/issues/5720)); telemetry batches are dropped rather than retried ([#5719](https://github.com/github/copilot-cli/issues/5719)). Heavy users are hitting the limits of the current session/telemetry architecture.

6. **Enterprise registry integration.** `/mcp search` fails with 400s on Azure DevOps remotes ([#4374](https://github.com/github/copilot-cli/issues/4374)) and enterprise registries aren't surfaced ([#4999](https://github.com/github/copilot-cli/issues/4999)). Enterprise discovery remains rough even as policy enforcement (Registry-only) tightened.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-10

## 1. Today's Highlights

The OpenCode project saw a busy day with v2.5.1 shipping (desktop tab-strip performance), plus preview.5 of the new Rust-based `opencode-native` terminal client. Community attention remains split between long-standing cross-platform pain (Windows process spawning, Firefox SSE caching, desktop modal freezing) and i18n/agent-behavior gaps. A notable spike in PR activity around permission-policy timing, MCP OAuth refresh, and CJK/CommonMark rendering suggests the team is consolidating the v2.5 baseline.

## 2. Releases

- **v2.5.1** — Maintenance release.
  - **Faster desktop tab strip:** Removed per-tab work in the titlebar strip, keeping windows with many tabs responsive ([#69411](https://github.com/anomalyco/opencode/pull/69411)).
  - **Model picker alignment:** The composer's model/agent picker now follows the behavior of other clients.
- **cli-rs-v0.1.0-preview.5** — New preview of `opencode-native`, a Rust terminal client that reuses the same server and mirrors the `opencode` TUI. Verified on Linux x64; macOS/Windows/arm64 builds are produced but not yet validated.
- **cli-rs-v0.1.0-preview.4** — Prior preview of the same Rust client (superseded by preview.5).

## 3. Hot Issues

1. **[#55446] Sidebar session grouping by project (29 comments, 👍23)** — Requests a Codex-style "Projects" view in the sidebar. The high 👍 count shows strong demand for better multi-repo session management.
   [link](https://github.com/anomalyco/opencode/issues/55446)
2. **[#37216] TUI i18n support (29 comments)** — TUI strings are hardcoded English while app/desktop/console support 17+ locales. Long-running request that underpins many related PRs ([#64400](https://github.com/anomalyco/opencode/pull/64400)).
   [link](https://github.com/anomalyco/opencode/issues/37216)
3. **[#52266] Windows console window flashing (26 comments, 👍11)** — Every spawned process (e.g., `git.exe`) flashes a black window ~1/sec because `CREATE_NO_WINDOW` is not passed. A re-report of #22414/#31629 — a persistent Windows-platform regression.
   [link](https://github.com/anomalyco/opencode/issues/52266)
4. **[#53955] Agent edits in plan mode (14 comments)** — Reported destructive behavior despite plan mode. Impactful because it undermines the core safety guarantee of plan mode.
   [link](https://github.com/anomalyco/opencode/issues/53955)
5. **[#63156] Firefox/Zen modal focus bug (10 comments, 👍6)** — Hovering modals makes them invisible in Firefox-based browsers. Cross-browser regression affecting the web client.
   [link](https://github.com/anomalyco/opencode/issues/63156)
6. **[#69315] `pair --remote` fails with OpenTunnel "storage unavailable" (9 comments)** — Service-side failure blocking remote pairing. Newly filed but with rapid engagement.
   [link](https://github.com/anomalyco/opencode/issues/69315)
7. **[#54044] Browser tools bypass `deny browser` when `execute` is granted (8 comments)** — Security-relevant: agent-level deny policies are not enforced once Code Mode is available. Now closed.
   [link](https://github.com/anomalyco/opencode/issues/54044)
8. **[#66562] Desktop comment box freezes on long quotes (8 comments)** — Quoting code makes the desktop app unresponsive while typing. Affects UX for reviewers/annotators.
   [link](https://github.com/anomalyco/opencode/issues/66562)
9. **[#55369] Second Firefox tab never connects to `/api/event` (4 comments, 👍2)** — `Cache-Control: no-cache` causes Firefox's HTTP cache to block concurrent SSE requests. Reproduced; blocks multi-tab workflows.
   [link](https://github.com/anomalyco/opencode/issues/55369)
10. **[#69119] Permission policies evaluate to allow for ~0.5s after config reload (4 comments)** — A security-relevant timing gap: `tool.use` deny policies and plugin `permission.evaluate` hooks are temporarily skipped. A fix PR is already open ([#69603](https://github.com/anomalyco/opencode/pull/69603)).
    [link](https://github.com/anomalyco/opencode/issues/69119)

Also worth noting: **[#69610] Desktop in-app update hangs on Windows 11** (Smart App Control blocks unsigned old-uninstaller), and **[#67336] opencode-pty daemon leaks pipe FDs and memory** (~1.1 GB after a day) — both now have corresponding fixes.

## 4. Key PR Progress

1. **[#69618] fix(desktop): finish update when previous uninstaller cannot start** — Closes #69610; addresses the Windows 11 Smart App Control / NSIS hang. *(Compliance review requested.)*
   [link](https://github.com/anomalyco/opencode/pull/69618)
2. **[#69603] fix(server): wait for plugin activation before evaluating permissions** — Closes #69119; closes the ~0.5s window where `tool.use` deny policies and plugin hooks are skipped after config reload.
   [link](https://github.com/anomalyco/opencode/pull/69603)
3. **[#69608] fix(core): retry MCP OAuth refresh without scope** — Closes #69605; when the server rejects `scope` on refresh (e.g., Samokat MCP), the token is retried without it.
   [link](https://github.com/anomalyco/opencode/pull/69608)
4. **[#69615] fix(ui): close bold and italic next to CJK text** — Addresses a CommonMark edge case where `**bold**` followed by Chinese text rendered as literal asterisks. Sibling PR [#69613](https://github.com/anomalyco/opencode/pull/69613) covers the same issue.
   [link](https://github.com/anomalyco/opencode/pull/69615)
5. **[#69530] fix(process-daemon): free pipes and threads of exited pipe commands** — Closes #67336; stops the `opencode-pty` FD/memory leak on macOS.
   [link](https://github.com/anomalyco/opencode/pull/69530)
6. **[#69455] fix(core): don't snapshot `$HOME`/root that is a Git worktree** — Closes #68530; prevents per-turn snapshots when a dotfiles repo makes `$HOME` a git worktree.
   [link](https://github.com/anomalyco/opencode/pull/69455)
7. **[#69419] fix(tui): scroll a full page for Page Up/Down** — Closes #69372; aligns actual scroll distance with the keybind descriptions.
   [link](https://github.com/anomalyco/opencode/pull/69419)
8. **[#69449] fix(tui): don't let typing answer a prompt that appears underneath** — Closes #68565; prevents accidental keystrokes from dismissing a permission/question prompt that appears mid-typing.
   [link](https://github.com/anomalyco/opencode/pull/69449)
9. **[#64400] refactor(tui): typed English catalog for alert dialog and permissions** — Refs #37216/#63978; seeds `packages/tui/src/i18n`, an incremental step toward full TUI i18n.
   [link](https://github.com/anomalyco/opencode/pull/64400)
10. **[#63562] feat(tui): mention skills with a mid-prompt slash** — Related to #40689; lets users invoke skills with `/` anywhere in a prompt, not just `@`.
    [link](https://github.com/anomalyco/opencode/pull/63562)

Also notable: **[#69611] feat(core): configure TCP keepalive for model requests** (mitigates 900s NLB idle timeouts), **[#67108] fix(core): ignore `{file:...}` inside JSONC comments**, and **[#69601] fix(tui): skip closing fs watchers on exit** (macOS Ctrl+C delay).

## 5. Hot Discussions

No Discussions data was provided in the source for this window.

## 6. Feature Request Trends

1. **Project-based session organization** — The sidebar "Projects" view (#55446) is the top-voted request, indicating users want multi-project session management beyond a flat recent list.
2. **TUI internationalization** — #37216 and the growing set of i18n PRs (#64400, plus Chinese/English UI fixes) show sustained pressure for localizing the terminal interface.
3. **MCP lifecycle management** — #49812 (👍6) requests an `mcp remove` subcommand; today's MCP OAuth fix (#69608) reflects complementary demand for robust MCP configuration handling.
4. **Paste-to-file / large-input handling** — #40312 and the `opencode-paste-to-file` plugin PR (#69606) show interest in turning large pasted text into virtual file attachments.
5. **Multimodal input** — #54491 (audio files rejected as binary) points to a broader demand that agents can consume non-text media through the `read` tool.

## 7. Developer Pain Points

- **Windows platform friction** — Recurring regressions: flashing console windows (#52266), in-app updates hanging under Smart App Control (#69610), and in-dialog Enter key semantics (#69609/#69546). This is the most concentrated source of frustration.
- **Firefox/Zen web-client regressions** — Concurrent SSE blocking on second tab (#55369) and modal invisibility (#63156) suggest the web client's cross-browser behavior isn't fully validated.
- **Plan-mode safety erosion** — #53955 (agent makes edits in plan mode) is a high-severity trust issue, especially paired with the temporary permission-policy bypass after reload (#69119).
- **Agent behavior regressions from local models** — #69588 (Code Mode `execute` misuse/loop in v2.5.1) and #69566 (language drift with quantized Qwen models) reveal fragility with local/OpenAI-compatible models.
- **Resource leaks and long-running daemon stability** — #67336 (opencode-pty FD/memory leak) and the macOS Ctrl+C teardown delay (#69600) reflect growing operational concerns for users who keep the daemon running daily.
- **Network/provider reliability** — #69607 (`ECONNRESET` after update) and #69315 (tunnel `storage unavailable`) indicate recurring connection-layer issues affecting remote and Go-tier workflows.

---

*Compiled from github.com/anomalyco/opencode — 2026-12-10. Responses are limited to the data provided; comment counts for PRs were not available in the source.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-10

## Today's Highlights
Pi shipped **v1.9.0** with Google AI Ultra plan sign-in, giving subscribers direct access to Gemini 4 Hydrogen/Neon/Carbon and Gemini 3.5 Flash-Lite. A heavy triage day followed — 14+ issues were closed, including a cluster of Google AI Ultra provider bugs (cache misses, image-only messages) filed against the fresh 1.9.0 release. On the performance front, the long-standing TUI streaming CPU issue (#6665) saw a partial fix land via incremental Markdown lexing.

## Releases
**v1.9.0**
- **Google AI Ultra plan sign-in**: `/login google-ai-ultra` grants access to Gemini 4 Hydrogen, Neon, and Carbon plus Gemini 3.5 Flash-Lite on the plan's monthly allowance.
- Link: https://github.com/earendil-works/pi/releases/tag/v1.9.0

## Hot Issues

### 1. Windows usage & support strategy — #7547
102 comments and counting; effectively the community's rolling Windows support thread. The core question is where to focus effort (bugs vs. docs vs. out-of-box) across the many ways Pi can run on Windows, and what can be delegated to extensions. The volume signals Windows is now a first-class but under-served platform.
https://github.com/earendil-works/pi/issues/7547

### 2. `cacheWarming: "idle"` silently stops — #10956
22 comments, 9 👍. Idle cache warming never fires once an extension handles `turn_end` and the context holds a custom/compaction message. 507 logged `cache_warming_decision` events with zero at the expected 0.15 probability make this a well-documented, high-impact regression for anyone relying on cache costs.
https://github.com/earendil-works/pi/issues/10956

### 3. TUI pins a full core while streaming — #6665
16 comments, 7 👍. The root cause is uncached `Intl.Segmenter` grapheme segmentation plus per-chunk Markdown re-lexing. Reproduces with `pi -ne`, confirming it's core and not extension-related. A significant performance drag for long sessions (a partial fix has since landed, see PRs).
https://github.com/earendil-works/pi/issues/6665

### 4. Permanently delete a conversation in pi-durable — #11026
12 comments, 9 👍. Data-lifecycle request: `harness.deleteConversation(id, ctx)` that aborts running work and removes entries, docs, inbox items, and scheduler state. Storage hygiene is becoming a real concern for durable deployments.
https://github.com/earendil-works/pi/issues/11026

### 5. llama.cpp provider reasoning gaps — #10702
7 comments, 4 👍. Graded `reasoning_effort` is ignored and thinking is dropped on unload — the remaining gaps after #9528. Matters for local-model users who want parity with hosted reasoning controls.
https://github.com/earendil-works/pi/issues/10702

### 6. Failed auto-compaction loops indefinitely — #12483
P0 bug: a failed auto-compaction resumes normal work, triggers another compaction, hits the 128k output limit, and repeats until manually stopped. A costly failure mode (token burn + stuck sessions) that deserves priority attention.
https://github.com/earendil-works/pi/issues/12483

### 7. Custom message can make a submitted prompt fail — #10924
A `triggerTurn: true` custom message can start its own run while a submitted prompt is still in async input handlers/auth checks, since the session still reports idle. A subtle race condition in the extension lifecycle; zero 👍 but architecturally important.
https://github.com/earendil-works/pi/issues/10924

### 8. GitHub Copilot OAuth refresh discards fresh token — #12960
If the token exchange succeeds but `/models` fails, Pi throws away a valid token. Reproducible with `pi -ne`, affects long-running sessions and users running a single extension. Filed and closed within 24h — fast triage.
https://github.com/earendil-works/pi/issues/12960

### 9. `pi -p` startup failure with keyless extension providers — #12951
On 1.9.0, a headless `pi -p` run whose only provider is a keyless extension-registered provider intermittently resolves no initial model. Narrow but breaks a core non-interactive workflow for extension-only setups.
https://github.com/earendil-works/pi/issues/12951

### 10. Auto-retry misses HTTP 499 gateway errors — #12956
`RETRYABLE_PROVIDER_ERROR_PATTERN` doesn't cover `499 status code (no body)`, so mid-session Copilot requests stop the turn instead of retrying. A small fix with outsized reliability impact.
https://github.com/earendil-works/pi/issues/12956

## Key PR Progress

### 1. Incremental Markdown lexing for streaming TUI — #12959
Partially addresses #6665 by avoiding full-message re-lexing every streaming frame — Markdown rendering was 40%+ of frame sample time. A meaningful perf win for long sessions.
https://github.com/earendil-works/pi/pull/12959

### 2. Bump `ws` to 8.23.1 (GHSA-37g9-w4hg-h9qr) — #12961
Addresses CVE-2026-140009, a DoS via unbounded automatic pong responses. Two routes affected on `main`; lockfiles refreshed.
https://github.com/earendil-works/pi/pull/12961

### 3. Keep late/header-less terminal color replies out of the prompt — #11642 (and alt #12750)
Fixes Windows ConPTY breakage where OSC 10/11/4 replies arrive after DA1 or without headers, leaking terminal escape responses into the prompt. Covers five duplicate/related issues.
https://github.com/earendil-works/pi/pull/11642

### 4. Hoist punctuation regex out of `findWordBackward` — #12845
Compile-once fix for a hot path hit on every word-jump keypress. Small but representative of the TUI performance cleanup push.
https://github.com/earendil-works/pi/pull/12845

### 5. Box-drawing fast path for `visibleWidth` — #12883
Extends the ASCII fast path to box-drawing (U+2500–U+257F) and block elements, avoiding `Intl.Segmenter` thrash on framed transcripts. Fixes #12869.
https://github.com/earendil-works/pi/pull/12883

### 6. Personal language preference (p4) — #12945
Lets users pick an installed language or follow their browser across sign-ins — first step toward broader i18n for Pi.
https://github.com/earendil-works/pi/pull/12945

### 7. XDG base directory migration for p4 files — #12895
Moves a Pi's config/state/data from `~/.pi/p4/<name>` into `~/.config`/`~/.local/share` etc., aligning with Linux conventions.
https://github.com/earendil-works/pi/pull/12895

### 8. Fuzzy model search for p4 — #12948
Brings pi's `fuzzyFilter` matching to p4 model search, so `opus55` finds "Claude Opus 5.5" instead of prefix-only matching.
https://github.com/earendil-works/pi/pull/12948

### 9. Exported session header counts all usage — #12763
Fixes exported session headers to sum cache-warming, tool-result, compaction, and branch-summary usage — matching `/session` and the footer. Closes #12762.
https://github.com/earendil-works/pi/pull/12763

### 10. Recoverable manual retry for coding agent — #12962
Adds a manual retry path so users can recover from a failed turn without restarting the session.
https://github.com/earendil-works/pi/pull/12962

## Hot Discussions

**Q&A**
- **pi and line numbers (#12949)** — A user running Pi as a pair-programmer/reviewer (no direct code edits) reports it consistently cites wrong line numbers in quoted code. An unresolved usability pain point for review-oriented workflows.
  https://github.com/earendil-works/pi/discussions/12949

## Feature Request Trends
- **Extension API surface growth**: requests to expose cache-aligned context building (`ctx.prepareLlmContext`, #12955), read/edit the message queue (#12952), and abort without clearing queues (#12953). Extensions want deeper, less lossy hooks.
- **Context & memory management**: standing compaction instructions (#12957), file-based auto-pruning (#12954), and context iteration without retaining message bodies (#12616) all point to demand for more controllable, cheaper context handling.
- **Provider breadth & parity**: Malibu as a built-in provider (#12958), llama.cpp reasoning parity (#10702), and Google AI Ultra reliability fixes dominate the provider category.
- **UX polish**: `/resume` timestamp precision (#12943), p4 language preference, and p4 fuzzy model search show a steady stream of small UX asks.
- **Data lifecycle**: permanent conversation deletion (#11026) and image byte limits in context (#12946) — storage and memory hygiene for durable deployments.

## Developer Pain Points
1. **Streaming performance / CPU**: The TUI pinning a full core (#6665) and `visibleWidth` cache thrashing (#12869) drove a visible cluster of perf PRs this cycle — a top-of-mind theme.
2. **Provider-specific fragility**: Kimi 400s on replayed history (#8537), Copilot OAuth token loss (#12960), llama.cpp reasoning gaps (#10702), and Google AI Ultra cache/image issues (#12965, #12964) — provider integration remains a persistent source of friction.
3. **Cache behavior opacity**: The idle cache-warming regression (#10956) and the Google Ultra ~46% hit-rate report (#12965) suggest developers are actively monitoring and frustrated by unpredictable caching, especially around cost.
4. **Retry/error handling gaps**: Missing 499 handling (#12956) and OpenAI "temporary overload" (#12942) plus an infinite compaction-retry loop (#12483) show error recovery is brittle in long-running sessions.
5. **Windows support ambiguity**: #7547's 102-comment thread reflects genuine confusion about which Windows run path is "blessed," creating a docs/support burden.
6. **Extension lifecycle races**: #10924, #12953, and #12952 all describe extension interactions with session/queue state that leak or misbehave — a growing API-design concern.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-10

## 1. Today's Highlights

The project shipped **v0.29.8** alongside the matching **TypeScript SDK v0.1.49**, continuing the steady cadence of the 0.29.x line. Web Shell and `qwen serve` remain the dominant focus areas: PR badges now surface review-thread counts and merge readiness, while a cluster of performance proposals (#19732, #19733, #19734, #19597) target Hosted Harness throughput and polling overhead. Meanwhile, the 1.0 Preview agent-loop kernel migration (#17045, #19827) is progressing surface-by-surface, with OpenTUI's legacy loop now being removed.

## 2. Releases

- **v0.29.8** — [`v0.29.8`](https://github.com/QwenLM/qwen-code/releases)
  - Web Shell PR badges and session details now show unresolved review thread counts, merge readiness, and draft state **without extra GitHub API requests** ([#19564](https://github.com/QwenLM/qwen-code/pull/19564)).
  - PR watch views add failure backoff and rate limiting.
- **v0.29.7-nightly.20261209.76d8fe5d** — [`nightly`](https://github.com/QwenLM/qwen-code/releases)
  - `fix(serve,core)`: hardens cold catalog sidecar retries, reuses org stamp on ETag misses, completes cache-key/LRU tests ([@wenshao](https://github.com/wenshao)).
- **sdk-typescript-v0.1.49** — [`SDK release`](https://github.com/QwenLM/qwen-code/releases)
  - Bundles CLI **0.29.8**. Earlier entries in this release bundle CLI 0.29.7.

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724) — Main CI failed: Managed Agent gate** (617 comments). The long-running CI failure tracker with the highest comment count in the repo. Its inactivity stems from being a recurring bot-managed failure tracker rather than a genuine discussion.
2. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045) — tracking(core): land the 1.0 Preview loop kernel on main** (26 comments). The flagship roadmap issue for the event-driven agent loop. Community interest is high because it gates the entire 1.0 migration.
3. **[#19684](https://github.com/QwenLM/qwen-code/issues/19684) — Main CI failed: E2E `tui-checkpoint-restore`** (76 comments). A fresh E2E regression in the checkpoint/hot-restore path; high comment volume signals active triage.
4. **[#15328](https://github.com/QwenLM/qwen-code/issues/15328) — Headless run exits 0 with no output on truncation** (8 comments). A silent data-loss bug: headless mode can report success with no output. A serious reliability concern for CI users.
5. **[#19734](https://github.com/QwenLM/qwen-code/issues/19734) — proposal(serve): cut Hosted Harness main-thread CPU while streaming** (6 comments). Performance follow-up on the #19232 split; main thread saturates at 4 Turns/s. Signals real production scaling limits.
6. **[#19733](https://github.com/QwenLM/qwen-code/issues/19733) — proposal(managed-agent): cut MySQL + Java CPU per Hosted Turn** (6 comments). Companion to #19734; MySQL/Java dominate resident CPU. Signals the managed-agent stack is under load testing from a real user.
7. **[#18769](https://github.com/QwenLM/qwen-code/issues/18769) — bug(tui): duplicate tool-call lines and stray blank lines** (4 comments). A UI regression since ~v0.29.0 affecting terminal rendering on Linux; affects daily usability.
8. **[#19793](https://github.com/QwenLM/qwen-code/issues/19793) — bug(web-shell): Workflow mode switch stuck "Syncing"** (3 comments). A Web Shell regression on the event-bus kernel; user-visible blocking state.
9. **[#12055](https://github.com/QwenLM/qwen-code/issues/12055) — feat: allow rejecting a tool-permission prompt with a reason** (5 comments). Long-standing request to feed a rejection reason back to the model; ready for human review.
10. **[#15753](https://github.com/QwenLM/qwen-code/issues/15753) — bug(mcp): `mcp.excluded ["*"]` silently kills first-party channel_loop server** (3 comments). A wildcard exclusion silently disables first-party scheduled loops — a config footgun with no operator-visible failure.

## 4. Key PR Progress

1. **[#19827](https://github.com/QwenLM/qwen-code/pull/19827) — refactor(cli): remove OpenTUI's legacy agent loop** ([@qqqys](https://github.com/qqqys)). Final surface migration onto the shared event-bus kernel; completes the prior headless/Ink/AgentCore work.
2. **[#19800](https://github.com/QwenLM/qwen-code/pull/19800) — feat(web-shell): show bound PR status in conversation** ([@wenshao](https://github.com/wenshao)). Surfaces bound PR status in the conversation header when the sidebar is hidden, preserving mobile height.
3. **[#19820](https://github.com/QwenLM/qwen-code/pull/19820) — feat(web-shell,serve): mobile PR decision details + on-demand daemon refresh** ([@wenshao](https://github.com/wenshao)). Turns the Web Shell PR view into a mobile decision surface for reviewing PRs without opening GitHub.
4. **[#19762](https://github.com/QwenLM/qwen-code/pull/19762) — perf(web-shell): batch recent-session polling and reuse daemon GET ETags** ([@wenshao](https://github.com/wenshao)). Adds ETag caching to three read-heavy routes, reducing redundant daemon traffic.
5. **[#19825](https://github.com/QwenLM/qwen-code/pull/19825) — fix(core): cut stalled streams by progress, not a 15-min cap** ([@qqqys](https://github.com/qqqys)). Replaces the fixed stream lifetime cap with a progress-window rule, fixing long legitimate streams.
6. **[#19706](https://github.com/QwenLM/qwen-code/pull/19706) — perf(core): progressive backoff + lazy health probe for session scanner** ([@wenshao](https://github.com/wenshao)). Avoids JSON-scan fallback on the request path during transient native scanner failures.
7. **[#19655](https://github.com/QwenLM/qwen-code/pull/19655) — perf(serve): aggregate steady-state 304 polling in access log** ([@wenshao](https://github.com/wenshao)). Collapses 304s into 60-second summary records per route, reducing log noise.
8. **[#19814](https://github.com/QwenLM/qwen-code/pull/19814) — fix(serve): honor saved reasoning defaults in new task previews** ([@callmeYe](https://github.com/callmeYe)). Fixes the reasoning-preference lookup in Web Shell task previews.
9. **[#19821](https://github.com/QwenLM/qwen-code/pull/19821) — perf(core): keep the journal JSON walk free of named closures** ([@doudouOUC](https://github.com/doudouOUC)). Removes `keepNames` wrapper overhead in the hot journal validation path.
10. **[#19813](https://github.com/QwenLM/qwen-code/pull/19813) — fix(serve): name disconnect release actions and keep checkout reclaimable** ([@wenshao](https://github.com/wenshao)). Closes nine review follow-ups from #19703, including a checkout-reclaimability issue.

## 5. Hot Discussions

No GitHub Discussions data was provided in this dataset, so this section is omitted.

## 6. Feature Request Trends

- **Performance and latency under managed/serve workloads** — the strongest cluster of the period: [#19732](https://github.com/QwenLM/qwen-code/issues/19732), [#19733](https://github.com/QwenLM/qwen-code/issues/19733), [#19734](https://github.com/QwenLM/qwen-code/issues/19734), [#19597](https://github.com/QwenLM/qwen-code/issues/19597). Recurring asks: sustain cold Hosted Turn throughput, cut per-turn CPU (MySQL/Java), and add ETag/conditional responses to polling endpoints.
- **Tool-permission UX** — [#12055](https://github.com/QwenLM/qwen-code/issues/12055) requests letting users reject a permission prompt with a reason fed back to the model.
- **Session/sub-session model completeness** — [#19658](https://github.com/QwenLM/qwen-code/issues/19658) asks that `create_sub_session` persist a `sourceType` for consumers.
- **Observability** — [#19578](https://github.com/QwenLM/qwen-code/issues/19578) proposes Phase 2 OpenTelemetry coverage for managed-agent subsystems and OTLP metrics.
- **1.0 kernel migration follow-ups** — [#17284](https://github.com/QwenLM/qwen-code/issues/17284) and [#19476](https://github.com/QwenLM/qwen-code/issues/19476) collect work deferred by the kernel and `qwen serve` package extraction.

## 7. Developer Pain Points

- **CI flakiness and bot-generated noise** — a large share of the top issues are auto-filed CI failures ([#14724](https://github.com/QwenLM/qwen-code/issues/14724), [#19684](https://github.com/QwenLM/qwen-code/issues/19684), [#14796](https://github.com/QwenLM/qwen-code/issues/14796), [#14957](https://github.com/QwenLM/qwen-code/issues/14957), [#19662](https://github.com/QwenLM/qwen-code/issues/19662), [#19680](https://github.com/QwenLM/qwen-code/issues/19680)). Many are marked "provisional" and self-dismissing, which adds triage burden.
- **Silent failures with no diagnostics** — headless runs exiting 0 with no output ([#15328](https://github.com/QwenLM/qwen-code/issues/15328)), `mcp.excluded ["*"]` silently disabling first-party servers ([#15753](https://github.com/QwenLM/qwen-code/issues/15753)), and API 400 `data_inspection_failed` errors without actionable context ([#19697](https://github.com/QwenLM/qwen-code/issues/19697)).
- **Aggressive content-inspection rejections** — [#19697](https://github.com/QwenLM/qwen-code/issues/19697) reports `data_inspection_failed` errors with no clear path to resolution.
- **TUI rendering regressions** — [#18769](https://github.com/QwenLM/qwen-code/issues/18769) reports duplicated tool-call lines and stray blank lines since v0.29.0, degrading the terminal experience on Linux.
- **Web Shell state/layout regressions** — the stuck "Syncing" switch ([#19793](https://github.com/QwenLM/qwen-code/issues/19793)) and residual side-task archive nits ([#14346](https://github.com/QwenLM/qwen-code/issues/14346)) point to accumulated UI debt in the shell.
- **Boundary/containment edge cases** — [#19588](https://github.com/QwenLM/qwen-code/issues/19588) shows `session/cd` falsely rejecting legitimate child directories whose names begin with `..`, and [#19716](https://github.com/QwenLM/qwen-code/issues/19716) flags prototype-key hazards in model-supplied `AskUserDialog` text.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*