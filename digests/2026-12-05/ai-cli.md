# AI CLI Tools Community Digest 2026-12-05

> Generated: 2026-12-05 02:51 UTC | Tools covered: 7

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

# Cross-Tool AI CLI Comparison Report — 2026-12-05

## 1. Ecosystem Overview

The AI CLI tool landscape is now clearly bifurcated between **rapid iteration** (OpenAI Codex shipping nine alphas in 24 hours; Copilot CLI three releases; Qwen Code continuous nightlies) and **stabilization/regression-management** phases (Claude Code on an incremental TUI-patch cadence; Gemini CLI shipping a single slimmed nightly). Across every project, the dominant engineering theme has shifted from "can the agent do the task?" to **"can we trust, govern, and afford it?"** — subagent reliability, cost/rate-limit control, permission correctness, and enterprise observability now dominate issue trackers. Windows and enterprise (AppLocker, GHEC, MDM) friction is a recurring, cross-cutting tax. Meanwhile, community PR velocity is disproportionately low relative to issue volume in the largest repos, confirming that most meaningful feature work still ships from maintainers, not external contributors.

---

## 2. Activity Comparison

| Tool | Issues (updated/active today) | PRs (updated today) | Discussions | Release Status (24h) |
|---|---|---|---|---|
| **Claude Code** | ~50 updated; 10 highlighted | **1** | N/A (not provided) | Patch v2.1.337 |
| **OpenAI Codex** | 10 highlighted (high comment counts; several 20–38 comments) | **~10 merged/active** | 1 Ideas + 4 Show-and-tell (5 total items) | **9 alphas** (`rust-v0.176.0-alpha.2`–`.14`) |
| **Gemini CLI** | 10 highlighted + honorable mentions | **~10+** (incl. 65-package dep bump, zod 3→4) | N/A (not provided) | Nightly `v0.73.0-nightly` |
| **Copilot CLI** | 10 highlighted; ~45 open total | **1** (dependabot, closed) | N/A (not provided) | **3 releases** (v1.0.120–1.0.122-1) |
| **OpenCode** | 10 highlighted; #59387 at 440 comments | **~10+** (high, human + bot) | N/A (not provided) | v2.4.5 |
| **Pi** | 10 highlighted; #7547 at 101 comments | **10** (incl. `robopipi[bot]` fixes) | 1 Show-and-tell | **None in 24h** |
| **Qwen Code** | 10 highlighted; #14724 at **546 comments** | **10** (mix open/closed) | N/A (not provided) | Nightly `v0.29.4-nightly` |

**Notes on interpretation:**
- **N/A vs. inactive:** Discussions are marked N/A where the source digest provided none — this reflects a reporting gap, not confirmed absence of a channel. No repo in this set is confirmed as Issues/PRs-disabled.
- **Comment counts ≠ engagement quality:** Qwen Code's 546-comment top issue is bot-driven CI noise (zero upvotes), whereas Pi's 101-comment Windows thread and OpenCode's 440-comment free-tier thread reflect genuine user demand. Issue *volume* and issue *signal* diverge sharply.
- **PR counts** are "updated in last 24h" as reported, not total throughput.

---

## 3. Shared Feature Directions

Requirements appearing across **multiple** communities:

| Direction | Tools | Specific Needs |
|---|---|---|
| **Subagent reliability & cost control** | Codex, Gemini, Claude Code, OpenCode, Pi | Codex: runaway model escalation exhausting allowances (#65766); Gemini: false-success GOAL reporting (#22323), unbounded `web_fetch`; Claude: nested-session auto-approval (#105099); OpenCode: auto-compaction model switching (#68181). **The single strongest cross-tool theme.** |
| **OpenTelemetry / observability & provenance** | Copilot CLI, Codex, Qwen Code, OpenCode | Copilot: OTel provenance for hooks/skills/agents (#5658), accurate subagent credit accounting (#5650); Codex: model usage breakdown gaps (#62442); OpenCode: tool-call inspection in web (#55961). |
| **Identity & multi-account management** | Claude Code, Copilot CLI, Codex | Claude: passkey/WebAuthn (#84862, 253👍), multi-account switching (#89785); Copilot: macOS Entra sign-in broken (#5611); Codex: workspace routing timeouts (#48894). |
| **Prompt/cache/token efficiency** | Codex, OpenCode, Pi, Gemini | Codex: explicit skill-catalog compression PRs (#65812/#65791/#65788); OpenCode: cache breakpoint theft (#62554); Pi: idle cache-warming silently stops (#10956); Gemini: AST-aware reads (#22745). |
| **Enterprise/managed configuration** | Pi, Copilot CLI, Codex | Pi: system-level admin overrides/MDM (#12831); Copilot: org-scoped sandbox enforcement (shipped); Codex: managed gateway enrollment (#65810). |
| **Read-only / non-agentic modes** | Copilot CLI, Claude Code, Gemini | Copilot: `/ask` mode (#92, 10👍); Claude: trusted sessions (#105099); Gemini: safety guardrails against destructive git/DB ops (#22672). |
| **Windows as a first-class platform** | Codex, Copilot CLI, Pi, Gemini, Claude Code | Codex: connection/relaunch failures, sandbox logon leaks (#62722, #35940); Copilot: PowerShell ConstrainedLanguage breakage (#4683); Pi: process orphaning (#9129, #12749); Claude: AltGr/IME conflict (#93471). |
| **Silent failures → loud failures** | Copilot CLI, OpenCode, Pi, Qwen Code | Copilot: Agent Plugins 1.0 ignoring rules (#5440), GHEC MCP 401/403 (#4378); OpenCode: AVIF silently dropped (#41722); Pi: JSON mode exits 0 on error (#12208). |

---

## 4. Differentiation Analysis

**Feature focus & target users:**

- **Claude Code** — *Polished TUI + permissions/agentic workflows* for individual pros and teams. Focus: mod-pane TUI polish, plugin onboarding (`/plugin install` from git), passkey auth. Identity and session-lifecycle correctness are its current battleground.
- **OpenAI Codex** — *App-server extensibility + enterprise gateway* for integrators and Plus/Pro power users. Focus: app-server APIs, retrieval backend selection, skill-token compression. Shipped the most releases today.
- **Gemini CLI** — *Containerized sandboxing + agent architecture research* for Linux/DevOps-leaning users. Focus: Node-22 multi-stage Docker sandbox, zero-dependency OS sandboxing, AST-aware codebase navigation.
- **Copilot CLI** — *Governance & supply-chain security* for enterprises. Focus: mandatory sandbox enforcement, SHA-256 plugin verification, OTel file-exporter rollover, `workspaceIndependent` MCP. Strongest enterprise posture.
- **OpenCode** — *Breadth + free-tier accessibility* for hobbyists/OSS. Focus: MCP resilience, provider breadth (Antigravity ACP), i18n, Code Mode. Largest community friction (free-tier).
- **Pi** — *Embedder/SDK extensibility* for tool builders. Focus: hooks around request construction, in-memory model config, durable runtime, long-session performance. Most API-contract-oriented.
- **Qwen Code** — *Provider expansion + CI/CD infrastructure* for multi-cloud/Asia-market users. Focus: MiniMax-M4, OCI Generative AI, memory/perf. Tracker heavily weighted to internal CI ops.

**Technical approach divergences:**
- **Release discipline:** Codex and Qwen ship continuous alphas/nightlies (high churn, expect pinning); Copilot and OpenCode ship discrete, gated versions; Pi ships tactically (none today).
- **Sandboxing:** Gemini doubles down on **Docker/Node 22** isolation; Copilot on **org-enforced sandboxes**; Claude on **permission modes** (`bypassPermissions`, trusted sessions) — three distinct trust models.
- **Extensibility surface:** Pi and OpenCode expose the richest plugin/hook APIs (and pay the API-contract bug tax); Copilot and Codex prioritize **app-server/enterprise** control planes.

---

## 5. Community Momentum & Maturity

**Highest raw activity (volume):**
- **OpenAI Codex** — 9 alphas + ~10 substantial PRs + 5 discussions in 24h. Highest *engineering* velocity.
- **Copilot CLI** — 3 releases + enterprise-credible features; PR throughput quiet (dependabot only), so activity is maintainer-led.
- **Qwen Code** — continuous nightlies + 10 PRs, but the tracker is **noise-dominated** (546- and 229-comment CI threads). High churn, low community signal-to-noise.

**Highest engagement quality (user signal):**
- **OpenCode** — 440-comment free-tier thread; high human + bot PR mix. Active, vocal community.
- **Pi** — 101-comment Windows meta-thread; sustained, technical discussion. Mature embedder audience.
- **Claude Code** — 253👍 passkey and recurring auth threads show engaged but **feature-starved** users; PR velocity (1 PR vs. 50 issues) indicates maintainer-gated contribution.

**Maturity assessment:**
- **Most rapidly iterating:** Codex, Copilot CLI, Qwen Code.
- **Most mature/governed:** Copilot CLI (enterprise controls), Claude Code (TUI stability, though regression velocity is a risk).
- **Highest community-to-maintainer friction:** Qwen Code (review bottlenecks, CI SLO failure), Claude Code (issue/PR imbalance).
- **Best community signal quality:** Pi, OpenCode.

**Regression risk flag:** Claude Code's "regression velocity" (artifact wake broke in 2.1.334) and Pi's 1.8.0 regression wave suggest that fast-shipping tools are accruing UI/behavior debt.

---

## 6. Trend Signals (Industry-Level)

1. **Subagent economics are the new frontier.** Every agentic tool is grappling with runaway delegation — model escalation, unbounded waits, false-success reporting, and allowance burn. **Reference value:** if you build agent orchestration, budget *and instrument* subagent execution now; rate-limit and disk fail-safes are not optional.

2. **Fail-loud is becoming a design principle, not a bug class.** Across Copilot, OpenCode, Pi, and Qwen, communities consistently rank *silent* failures (dropped images, ignored plugins, exit-0-on-error) as worse than loud ones. **Reference value:** design for explicit failure surfaces and provenance in agent outputs.

3. **Enterprise governance is the differentiation battleground.** Copilot (sandbox enforcement, SHA-256, OTel) and Codex (managed gateways) are racing ahead on org controls; Pi is the first OSS tool adding MDM/admin settings. **Reference value:** for regulated environments, evaluate sandbox enforcement + audit provenance before feature breadth.

4. **Token/cache efficiency is now an explicit PR category.** Codex's skill-catalog compression cluster and OpenCode/Pi cache-warming fixes show providers actively fighting prompt overhead. **Reference value:** cache-prefix hygiene and catalog compression materially affect cost at scale.

5. **Platform matrix debt is real.** Windows (native, WSL, Git Bash) and macOS-beta regressions recur across *all* tools. **Reference value:** budget platform-matrix testing; Windows-native users are now a first-class cohort with unresolved architecture questions (Pi #7547).

6. **Provider and cloud breadth is a steady background demand.** MiniMax-M4, OCI Generative AI, Antigravity ACP, Bedrock `fetch` honoring — communities push for multi-provider, multi-cloud parity. **Reference value:** avoid single-provider lock-in in agent infrastructure.

7. **Free-tier reliability and rate-limit transparency are retention risks.** OpenCode's 440-comment thread and Codex's telemetry blind spots show that *usage accounting* is a trust surface. **Reference value:** ship accurate, auditable usage breakdowns before scaling paid tiers.

---

*Report compiled from the 2026-12-05 community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code. Counts reflect last-24h activity as reported; "N/A" denotes a reporting gap, not confirmed inactivity.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
*Data snapshot: 2026-12-05 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

| # | PR | Skill / Fix | Summary | Status |
|---|----|-------------|---------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder** — `streamable_http_client` migration | Adapts the MCP builder script to `mcp>=2.0.0`, where `streamablehttp_client` was renamed and custom headers moved to `create_mcp_http_client` / `http_client`. Addresses breaking API drift in a core integration skill. | OPEN (since 2026-09-08, updated 2026-10-08) |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator** — trigger eval isolation + Windows/runtime robustness | Fixes false trigger misses caused by competing per-worker probes, `select()` pipe failures on Windows, and unrelated tools halting scans. Directly improves the reliability of skill self-evaluation. | OPEN (since 2026-06-10, updated 2026-09-16) |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** + **quantitative-resume-auditor** | Two new skills: one turns product specs into actionable Notion tasks with acceptance criteria; the other audits resumes quantitatively. Notable as a bundled multi-skill submission. | OPEN (since 2026-06-02, updated 2026-10-15) |
| 4 | [#2019](https://github.com/anthropics/skills/pull/2019) | **xlsx** — external link resolution | Fixes false negatives in `external_links_at_risk` by resolving worksheet-scoped defined names and aliases (not just workbook-level names). Fixes #2013. | OPEN (since 2026-10-14, updated 2026-11-03) |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing** — command injection fix | Removes `shell=True` from `with_server.py` (CWE-78), replacing shell chaining with safer process spawning. Security-hardening of official tooling. | OPEN (since 2026-10-06, updated 2026-11-01) |
| 6 | [#1792](https://github.com/anthropics/skills/pull/1792) | **docx** — LibreOffice timeout handling | `accept_changes.py` now reports timeout as an error and verifies revision marks (`w:ins`/`w:del`) are actually gone before claiming success. Correctness fix for a high-traffic skill. | OPEN (since 2026-09-19, updated 2026-11-01) |
| 7 | [#1681](https://github.com/anthropics/skills/pull/1681) | **skill-creator** — standalone `package_skill.py` execution | Fixes `ModuleNotFoundError: scripts.quick_validate` when running the packager directly, and updates stale docstrings/CLI help. | OPEN (since 2026-08-27, updated 2026-11-19) |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** — retro game development | Long-running proposal (since March) for creating, debugging, and verifying retro Python games with headless input-driven runs and frame inspection. Persistent community interest. | OPEN (since 2026-03-05, updated 2026-11-01) |

> Note: comment counts were not populated in the source data feed; ranking reflects ordering by the repository's comment-sorted view plus update recency.

---

## 2. Community Demand Trends (from Issues)

The most-anticipated directions cluster into five themes:

- **Trust & Security of the Skill Supply Chain** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments, highest engagement): community skills distributed under the `anthropic/` namespace enable trust-boundary abuse. Strong demand for provenance, signing, or namespace separation.
- **Skill Evaluation & Trigger Reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate in `run_eval.py`) and [Issue #1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-matching UUIDs). The community wants trustworthy eval harnesses before scaling skill submissions.
- **Org-Level Skill Sharing & Distribution** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) requests an org-wide shared skill library; [Issue #189](https://github.com/anthropics/skills/issues/189) flags duplicate bundled plugins. Distribution UX is a recurring pain point.
- **Context Efficiency / Token Budgeting** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens in one tool call. Demand for lazy-loading and progressive disclosure of skill content.
- **Reasoning Quality & Agent Governance** — [Issue #1385](https://github.com/anthropics/skills/issues/1385) proposes a three-gate reasoning quality pipeline; [Issue #412](https://github.com/anthropics/skills/issues/412) proposed agent-governance patterns. Early-stage but conceptually active.

Adjacent demand: **skill-creator best-practice rewrite** ([#202](https://github.com/anthropics/skills/issues/202)) — the meta-skill should be operational, not educational.

---

## 3. High-Potential Pending Skills (Active PRs, Not Yet Merged)

These have recent activity and are likely to land soon:

| PR | Skill | Why it may land soon |
|----|-------|----------------------|
| [#1730](https://github.com/anthropics/skills/pull/1730) | **academy-guide** URL fix | Trivial, verified fix (dead 404 URLs → canonical Academy URLs); updated 2026-12-02, freshest in the set. |
| [#1975](https://github.com/anthropics/skills/pull/1975) | **pptx** `--cols` validation | Small argparse guard, fixes #1809; low-risk merge. |
| [#1976](https://github.com/anthropics/skills/pull/1976) | **webapp-testing** element discovery | Correct textarea/select reporting, fixes #1891; scoped and testable. |
| [#1977](https://github.com/anthropics/skills/pull/1977) | **algorithmic-art** `wrapAround()` | Modulo fix for negatives, fixes #1897; single-function change. |
| [#1681](https://github.com/anthropics/skills/pull/1681) | **skill-creator** standalone packaging | Fixes a real blocker (`ModuleNotFoundError`); updated 2026-11-19. |
| [#1703](https://github.com/anthropics/skills/pull/1703) | **md2video-audio** (new) | Zero-cost Markdown → MP4 with TTS voiceover; novel workflow, updated 2026-09-15. |
| [#1771](https://github.com/anthropics/skills/pull/1771) | **proofcore-contract-auditor** (new) | Static analysis for Solidity/Rust with TON blockchain proof anchoring; niche but differentiated. |
| [#1615](https://github.com/anthropics/skills/pull/1615) | **scnet-hpc** (new) | HPC cluster ops via SSH + Slurm profiles; fills an infrastructure gap. |

**Pattern:** A cluster of small, surgical bug fixes from the same contributors (e.g., `gerardrecinto` with three PRs across webapp-testing, algorithmic-art, and pptx) suggests a healthy "fix-the-foundation" phase; new-skill PRs skew toward vertical domains (Web3, HPC, media generation).

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is trust and reliability of the skill lifecycle itself — users want verifiable provenance (Issue #492), dependable trigger evaluation (Issues #556, #1352), and safe, correct official tooling — before they scale up new vertical skills.**

---

*Report generated from repository data as of 2026-12-05. Comment counts for PRs were not available in the source feed and are denoted as `undefined`.*

---

# Claude Code Community Digest — 2026-12-05

## 1. Today's Highlights

A new patch (v2.1.337) improves the mod pane/TUI experience and introduces direct `/plugin install` from git addresses. Meanwhile, the community's top-voted requests remain focused on authentication and identity management—passkey login (#84862, 253 👍) and multi-account switching (#89785). A notable cluster of session-lifecycle bugs (implicit forking on resume/background, artifact wake regression in 2.1.334) suggests growing friction as usage of background/remote sessions scales.

---

## 2. Releases

**v2.1.337** (released in last 24h)

- Added `overflowY="scroll"` for mod panes, unbound chords in `ui.key`, a spinner for running `Progress` tasks, and clickable file paths in mod Markdown.
- New: `/plugin install <git address>` in the terminal — accepts `git@`, `https://`, or `owner/repo` formats for direct installation.

This is an incremental release focused on TUI/mod polish and plugin onboarding ergonomics rather than core behavior changes.

---

## 3. Hot Issues

| # | Issue | Why It Matters | Community Reaction |
|---|-------|----------------|--------------------|
| [#84862](https://github.com/anthropics/claude-code/issues/84862) | Passkey (WebAuthn) sign-in across every surface | Fills a major security/UX gap; passkeys are now table stakes for dev tools | **253 👍, 57 comments** — by far the most-engaged issue |
| [#89785](https://github.com/anthropics/claude-code/issues/89785) | Multi-account support and account switching | Critical for users juggling work/personal accounts and hitting usage caps | 19 👍, 15 comments; recurring theme |
| [#93471](https://github.com/anthropics/claude-code/issues/93471) | Desktop Linux: Alt/AltGr auto-shows hidden menu bar, conflicts with IME | Breaks non-Latin input workflows on Linux desktop | 11 comments; marked `invalid` but still active |
| [#20536](https://github.com/anthropics/claude-code/issues/20536) | `bypassPermissions` not working in VS Code extension | Long-standing (since Jan) security/permissions bypass failure | **Closed** after ~11 months, 21 👍 |
| [#111239](https://github.com/anthropics/claude-code/issues/111239) | Desktop Activity panel no longer stays pinned with split pane | Regression in a common multitasking workflow | 15 👍, 6 comments |
| [#102613](https://github.com/anthropics/claude-code/issues/102613) | macOS 27.2 beta: window drag often fails | Native-feel regression affecting all desktop use | 6 comments, low 👍 but persistent |
| [#105099](https://github.com/anthropics/claude-code/issues/105099) | "Trusted sessions" setting for nested child sessions | Blocks unattended/agentic workflows with permission dialogs | 15 👍 |
| [#82886](https://github.com/anthropics/claude-code/issues/82886) | Fullscreen TUI disables mouse text selection | Fundamental TUI usability issue | 7 👍, affects copy/paste workflow |
| [#113251](https://github.com/anthropics/claude-code/issues/113251) | Claude in Chrome permanently disabled; OAuth token scope stuck | Auth state corruption requires deeper fix than re-login | Recent (Dec 1), 5 comments, no workaround |
| [#111027](https://github.com/anthropics/claude-code/issues/111027) | Auto-updater reinstalls same version, restart loop | Daemon supervisor churn + Gatekeeper popups on macOS | Ongoing since 2.1.323 |

---

## 4. Key PR Progress

Only **one PR** was updated in the last 24h:

- [#80195](https://github.com/anthropics/claude-code/pull/80195) — *fix: Instantly hitting usage limits with Max subscription*. An autonomous-agent-submitted PR claiming a verified fix, with static security checks passing. Open since July 2026; no maintainer engagement yet. Treat with caution—automated contributions of this kind are worth scrutinizing.

**Note:** Community PR velocity remains very low relative to issue volume (50 issues updated vs. 1 PR), reinforcing that most feature work arrives via official releases.

---

## 5. Hot Discussions

No Discussions data was provided in the source payload — section omitted.

---

## 6. Feature Request Trends

Distilling patterns across all issues:

1. **Identity & Auth** — Passkeys/WebAuthn (#84862), multi-account switching (#89785), and account-scoped data (Projects not following switches, #102392) dominate. Users want first-class account management.
2. **Permissions & Trust** — Requests for "trusted sessions" (#105099), session-only model picks (#110992), and fixing `bypassPermissions` (#20536) show a desire for finer-grained, persistent permission control.
3. **Agentic/Unattended Workflows** — Voice notifications on session block/completion (#108145), nested session auto-approval, and background task reliability point toward "set it and forget it" usage.
4. **TUI Polish** — Whitespace rendering in diffs (#112984), mouse selection fixes (#82886), and mod pane refinements.
5. **Platform Expansion** — Linux ppc64 big-endian support (#113919) signals a long tail of niche platform demand.
6. **Model Integration** — Native subagent model support (e.g., Mythos for security review, #103493).

---

## 7. Developer Pain Points

- **Session lifecycle confusion:** Multiple reports of implicit forking — left-arrow on empty prompt (#106663), resume/background creating full copies with new IDs (#114125). This corrupts session history in `~/.claude/projects/`.
- **Cross-surface permission inconsistency:** `bypassPermissions` silently ignored in VS Code (#20536); Claude-in-Chrome popups fire repeatedly despite approval (#101654).
- **Auth state fragility:** OAuth scope getting stuck (#113251) and re-login loops wasting developer time.
- **Desktop regressions:** Window dragging (#102613), pane pinning (#111239), plugin pane tabs (#112943) — accumulating UI debt on macOS/Windows desktop.
- **Auto-update instability:** Reinstall loops and daemon restarts (#111027) disrupt long-running sessions.
- **Regression velocity:** Artifact comment wake broke in 2.1.334 (#113677) — rapid patch cycles are introducing new breakages faster than they're fixed.

---

*Digest generated for 2026-12-05. All links reference github.com/anthropics/claude-code.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-05

## 1. Today's Highlights

The Codex team is iterating rapidly on the `0.176.0-alpha` line, shipping nine alpha releases in the last 24 hours, with a heavy cluster of merged PRs focused on app-server extensibility, skill/tool catalog compression, and Guardian/message-board telemetry. Windows remains the dominant source of community friction, with connection/relaunch bugs, sandbox logon leaks, and PATH growth drawing the highest comment counts. A notable new class of reports centers on **rate-limit exhaustion via subagent orchestration** (unexpected model escalation and inherited context), which is emerging as a real cost/UX concern for Plus users.

---

## 2. Releases

Nine alpha releases published in the last 24h — `rust-v0.176.0-alpha.2` through `alpha.14` (alpha.9, .8, .7, .6, .5, .4, .3, .2 shown; no release notes beyond the tag). No stable release. This is an unusually dense alpha cadence, consistent with the large batch of PRs merged into the same window (see §4). No changelog detail was provided, so users on alpha should expect churn and pin versions accordingly.

---

## 3. Hot Issues

1. **[#62722] Windows: Quick relaunch fails with "Connection for host ID local not found"** — 38 comments, 10 👍
   The highest-engagement issue today. Windows users hit an app-server host resolution failure on relaunch, echoing the same root cause in newer reports (#64186). High 👍 indicates broad reproducibility.
   https://github.com/openai/codex/issues/62722

2. **[#62975] Windows: Permissions selector disappears after first message; Work home forces Cloud/TPP** — 37 comments, 15 👍
   Cross-cuts sandbox, Work, and app-server. The "no Local option" forced-Cloud behavior is a serious workflow blocker for enterprise/Work users. The 15 👍 makes this the most-upvoted issue in today's set.
   https://github.com/openai/codex/issues/62975

3. **[#29922] Feature: agent-callable `monitor` tool for background events** — 26 comments, 12 👍
   A long-running enhancement proposal (since June) to move Codex from turn-driven to event-driven. The sustained comment volume signals strong community appetite for a background/long-running agent primitive.
   https://github.com/openai/codex/issues/29922

4. **[#34061] Insane disk usage from subagents** — 25 comments, 6 👍
   macOS Pro users report subagent sessions ballooning disk usage. Given the new subagent rate-limit issues (#65766) this week, subagent resource management is a growing theme.
   https://github.com/openai/codex/issues/34061

5. **[#35940] Windows: `codex sandbox` leaks one logon session per invocation (lsass grows until reboot)** — 23 comments, 4 👍
   A serious Windows sandbox resource leak with security/stability implications (lsass growth). High-severity, still open since July.
   https://github.com/openai/codex/issues/35940

6. **[#62442] GPT-6.2 Astra missing from desktop Codex usage breakdown** — 17 comments
   Rate-limit/telemetry accuracy. Matters because users can't audit model usage — directly relevant to the new allowance-exhaustion complaints.
   https://github.com/openai/codex/issues/62442

7. **[#59686] Reconcile MCP dispatch and one-shot Guardian approval after UNKNOWN outcome** — 17 comments
   A subtle correctness issue: Guardian approvals can be consumed without a retry path, silently blocking later writes. High-value for anyone building MCP write workflows.
   https://github.com/openai/codex/issues/59686

8. **[#48894] Sign-in failed: workspace routing discovery timed out** — 11 comments, 12 👍
   Auth/connectivity regression across stable and older builds on Ubuntu. The 12 👍 signals a real cohort of affected users, not an isolated glitch.
   https://github.com/openai/codex/issues/48894

9. **[#65766] GPT-6 Luna MAX unexpectedly spawns three GPT-6.2 Astra HIGH subagents, exhausting 5-hour allowance in 4 minutes** — 2 comments
   New but important: model escalation on delegation + allowance burn. This is the first of what looks like a cluster of "subagent cost runaway" reports (see also #64133, #56899).
   https://github.com/openai/codex/issues/65766

10. **[#25431] Feature: expose spellcheck toggle in app settings (Windows)** — 30 👍
    Closed today, but the **30 👍** is the highest in the entire set — a clear signal that simple UX toggles (spellcheck, autoscroll #45682) are among the most-wanted quality-of-life changes.
    https://github.com/openai/codex/issues/25431

---

## 4. Key PR Progress

1. **[#65815] Per-thread web search backend selection (app-server)** — Adds experimental `useSearchMcp` to `thread/start`/`resume`/`fork`, letting clients choose Search MCP vs native web search. Useful for host integrations wanting control over retrieval.
   https://github.com/openai/codex/pull/65815

2. **[#65812] Omit skill descriptions from model-facing catalogs by default** — Makes `omit_skill_descriptions` stable/default. Reduces prompt bloat by retaining only name + path; directly addresses the token-budget trend seen in #65791.
   https://github.com/openai/codex/pull/65812

3. **[#65811] Compact standalone web search instructions** — Selects `web.run` description per model slug, keeping examples only for selected models. Tokens-savings + model-adaptive prompting.
   https://github.com/openai/codex/pull/65811

4. **[#65810] Allow approved inference providers with managed gateway enrollment** — Decouples policy retrieval from inference pinning, so admins can offer other providers while keeping the enrolled gateway for policy. Enterprise-relevant.
   https://github.com/openai/codex/pull/65810

5. **[#65807] Preserve client turn IDs in lifecycle events and history** — Fixes loss of `client_turn_id` in turn start/complete/abort, making recovery-time turn matching correct. Important for app-server client correctness.
   https://github.com/openai/codex/pull/65807

6. **[#65808] Move TUI transcript history edits into `ThreadView`** — Refactor consolidating streamed replies, plans, and activity regrouping into one owner. Reduces chat/title state duplication bugs.
   https://github.com/openai/codex/pull/65808

7. **[#65797] Attach live Guardian message board to user reports** — Adds `guardian-message-board.json` to uploaded reports when a live board exists, improving Guardian review evidence for debugging.
   https://github.com/openai/codex/pull/65797

8. **[#65786] Support long Git paths in Windows plugin checkouts** — Passes `-c core.longpaths=true` on Windows to avoid `MAX_PATH` failures during plugin staging under `CODEX_HOME`. Direct Windows fix.
   https://github.com/openai/codex/pull/65786

9. **[#65710] No a11y** — *Not present in the provided list; removing.*
   *(Replaced with:)* **[#65791] Compress reconstructible host skill paths in prompts** — Adds opt-in compression of skill directory names/`SKILL.md` in prompt locators to free metadata budget for more skills. Consistent with the prompt-token-reduction theme.
   https://github.com/openai/codex/pull/65791

10. **[#65782] Allow colons in metric tag values** — Fixes rejection of model IDs like `provider:model:rev`, so session metrics retain full identifiers. Small but important for observability correctness.
    https://github.com/openai/codex/pull/65782

---

## 5. Hot Discussions

### Ideas
- **[#65704] Preserve the "Worked for … • HH:MM" completion timestamp across CLI updates** — Users want the elapsed-duration/completion line to survive upgrades; a small, concrete CLI UX regression.
  https://github.com/openai/codex/discussions/65704

### Show and tell
- **[#64655] DDK Session Mesh: peer-to-peer task handoff across Codex sessions** — Recursive delegation and one-level review between sessions, with context passing. Directly relevant to the subagent-orchestration theme.
  https://github.com/openai/codex/discussions/64655
- **[#63534] Memlayer v0.4.0-beta.1 — cross-session source evidence for Codex** — MCP client that retrieves original excerpts with source references from past conversations. Addresses context provenance.
  https://github.com/openai/codex/discussions/63534
- **[#65732] Siftelo — checking project handoffs against Git before resuming work** — OSS CLI that validates Markdown handoffs against Git evidence to catch stale handoff info when switching agents.
  https://github.com/openai/codex/discussions/65732
- **[#65702] 2026 Codex year in numbers and charts** — Community analytics/statistics for Codex open-source activity in 2026.
  https://github.com/openai/codex/discussions/65702

---

## 6. Feature Request Trends

- **Background / event-driven agent primitives** — The `monitor` tool (#29922) and DDK mesh (#64655) both push Codex from turn-driven to event-reactive, long-running operation.
- **First-class project organization** — Cloud vs Local projects, named grouping, icons in the Desktop sidebar (#58364).
- **Context/skill discovery in the UI** — Surfacing project skills in the Desktop `/` slash menu (#63957) and reducing prompt overhead for skills (#65812, #65791).
- **Prompt/catalog token compression** — A deliberate cluster of PRs (#65812, #65811, #65791, #65788) to shrink model-facing metadata.
- **Simple UX toggles** — Spellcheck on/off (#25431), autoscroll toggle (#45682), draggable title bar (#47341) — high 👍, low effort.
- **Cross-session memory/evidence** — Memlayer (#63534) and Siftelo (#65732) show community demand for provenance and handoff validation.

---

## 7. Developer Pain Points

- **Windows reliability is the #1 theme.** Connection/relaunch failures (#62722, #64186), sandbox logon-session leaks (#35940), permissions UI disappearing (#62975), PATH growth (#64662), and forced-Cloud Work routing (#62975) all cluster on Windows and dominate comment counts.
- **Subagent cost and resource control.** Multiple reports of runaway model escalation and allowance burn (#65766, #64133, #56899) plus disk usage (#34061). Subagents are powerful but under-instrumented.
- **Rate-limit / usage telemetry blind spots.** Missing model breakdowns (#62442) make it hard to explain the exhaustion reports.
- **Auth/connectivity regressions.** Workspace routing timeouts (#48894) and Windows connection failures (#64186) block sign-in and session recovery.
- **Sandbox correctness gaps.** Guardian/MCP approval reconciliation (#59686) and registered-Core identity loss (#60633) can silently block writes.
- **Prompt/token budget pressure.** The team is actively compressing skill and web-search catalogs, implying token overhead is a real ongoing constraint.

*Prepared for technical readers; links point to the source issues/PRs/discussions on `openai/codex`.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-05

## 1. Today's Highlights

A new nightly (`v0.73.0-nightly.20261205`) shipped with a leaner multi-stage Docker sandbox on Node 22, alongside a sweeping 65-package dependency bump. The issue tracker remains dominated by **subagent reliability** — runaway-turn false successes, generalist-agent hangs, and browser-agent configuration gaps — while a fresh report flags unbounded `web_fetch` waits of up to 9 minutes.

## 2. Releases

**v0.73.0-nightly.20261205.g8ba1fdb29** ([release notes](https://github.com/google-gemini/gemini-cli/releases))
- `refactor(docker)`: ships the bundled esbuild CLI artifact on a clean multi-stage Node 22 runtime instead of full workspace tarballs/node_modules — a meaningful sandbox image slimming and reproducibility improvement ([#30601](https://github.com/google-gemini/gemini-cli/pull/30601)).
- `chore(deps)`: workspace dependency and sandbox runtime pin synchronization ([#30594](https://github.com/google-gemini/gemini-cli/pull/30594)).

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS reported as GOAL success (P1, 14 comments)** — The `codebase_investigator` returns `status: "success"` / `Termination Reason: "GOAL"` despite its own output admitting it hit the turn cap before analyzing anything. This silently masks agent failure and corrupts any downstream trust in subagent results — the single most-discussed issue today.
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs forever (P1, 8 comments, 8 👍)** — Simple tasks stall indefinitely when deferred to the generalist subagent; the 8 upvotes (highest here) show wide impact. Workaround: instruct the model not to delegate.
3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + intent routing (P2, 9 comments)** — Proposes letting Gemini 3's native bash affinity run POSIX toolchains safely via sandboxing and post-execution routing. A strategic design discussion for the agent architecture.
4. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1, 4 comments)** — Reported "GOAL" termination but non-functional browser agent on Wayland, echoing the broader false-success pattern.
5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware reads/search EPIC (P2, 7 comments)** — Tracks whether AST-aware tooling reduces misaligned reads, turn waste, and token noise; a potential quality leap for codebase navigation.
6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini underuses skills/subagents (P2, 7 comments)** — Anecdotal but persistent: the model ignores well-described custom skills (e.g., gradle, git) unless explicitly forced.
7. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools (P2, 3 comments)** — Tool-scoping is not smart enough; the agent needs to limit in-scope tools to avoid API failures.
8. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores settings.json (P2, 5 comments)** — `maxTurns` and other overrides read by `AgentRegistry` are never applied at runtime.
9. **[#30623](https://github.com/google-gemini/gemini-cli/issues/30623) — `web_fetch` has no overall time limit (new, 1 comment)** — A single unreachable page can hold the agent ~9 minutes (or forever). Commends the recent 60s `web_search` cap (#30415) and asks for parity.
10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive behavior (P2)** — Flags risky `git reset`/`--force` usage and unsafe DB resource modification; relevant to production trust.

Honorable mentions: [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) (tmp script litter), [#22465](https://github.com/google-gemini/gemini-cli/issues/22465) (stuck on interactive Vite prompts).

## 4. Key PR Progress

1. **[#30601](https://github.com/google-gemini/gemini-cli/pull/30601) — Docker: bundled CLI on multi-stage Node 22** — Ships the self-contained esbuild bundle plus prebuilt `node-pty`, dropping full `node_modules` from the sandbox image.
2. **[#30629](https://github.com/google-gemini/gemini-cli/pull/30629) — Lifecycle-tag superseded sandbox images** — Automatically marks older Artifact Registry digests `update-available` for safer rollbacks.
3. **[#30526](https://github.com/google-gemini/gemini-cli/pull/30526) — Fix `npm ci` on npm 12** — Sets `allow-remote=root` in `.npmrc` to resolve EALLOWREMOTE failures; small but unblocks contributors on newer npm.
4. **[#30491](https://github.com/google-gemini/gemini-cli/pull/30491) — `tool_call_id` in Before/AfterTool hooks** — Lets hooks pair before/after events by ID rather than tool name + argument ordering.
5. **[#30489](https://github.com/google-gemini/gemini-cli/pull/30489) — Normalize CRLF for write_file diffs** — Fixes noisy Windows diffs while preserving original line endings.
6. **[#30496](https://github.com/google-gemini/gemini-cli/pull/30496) — Preserve history when checkpoint restore fails** — Stops CLI replay after restore errors; improves resilience.
7. **[#30609](https://github.com/google-gemini/gemini-cli/pull/30609) — Propagate non-ENOENT session deletion errors** — Fixes silent swallowing of `EACCES`/`EPERM` in session cleanup.
8. **[#30608](https://github.com/google-gemini/gemini-cli/pull/30608) — Fix false-positive untrusted flag warnings** — Handles `/dev/null`, read-only system binaries, and `grep -e` correctly.
9. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516) — Fix image paste in WSL2** — Adds WSLg clipboard detection and BMP fallback for `Alt+V` (help wanted).
10. **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535) — `/skill-name` in non-interactive mode** — Extends skill activation beyond interactive sessions and refreshes linked skills.

Also notable: **[#30628](https://github.com/google-gemini/gemini-cli/pull/30628)** (65 npm updates), **[#30359](https://github.com/google-gemini/gemini-cli/pull/30359)** (zod 3→4 migration, worth watching for breaking changes).

## 5. Hot Discussions

No Discussion data was provided for this period; this section is omitted.

## 6. Feature Request Trends

- **Subagent reliability & observability**: accurate termination reporting, backgroundable local agents via `Ctrl+B` ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), `/chat share` for subagent trajectories ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), and settings-driven subagent discovery ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)).
- **Smarter, cheaper context**: AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and "tactful extraction" surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Persistent task tracking**: migrate `WriteToDo` to file-based CRUD to survive context rot ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Safety guardrails**: curb destructive git/DB operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)).
- **Self-awareness**: accurate CLI flags, hotkeys, and self-execution guidance ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## 7. Developer Pain Points

- **False-success reporting from subagents** — MAX_TURNS surfaced as GOAL success ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323), [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) erodes trust in agent output.
- **Hangs and unbounded waits** — generalist subagent hangs ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)), unbounded `web_fetch` ([#30623](https://github.com/google-gemini/gemini-cli/issues/30623)), and interactive-prompt stalls ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)).
- **Configuration not honored** — browser agent ignores `settings.json` ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)); symlinked agent files unrecognized ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)).
- **Workspace hygiene** — model scatters temp scripts across directories ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)).
- **Low autonomous skill/subagent usage** — capabilities exist but require explicit prompting ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)).
- **Build friction on modern toolchains** — npm 12 `ci` failures ([#30526](https://github.com/google-gemini/gemini-cli/pull/30526)), CRLF diff noise, and WSL2 clipboard gaps.

*Notable theme: the community is converging on the need for agents that fail loudly, respect configuration, and self-limit resource usage — the reliability gap between "demo works" and "production works" remains the central tension.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-05

## 1. Today's Highlights

Three releases landed in the last 24 hours (v1.0.120 through v1.0.122-1), headlined by **mandatory sandbox enforcement for organization-level allow-all mode**, the **Browser Use 0.3.0** upgrade, and **faster cross-workspace MCP tool availability** via `workspaceIndependent: true`. OpenTelemetry observability remains a hot theme, with multiple new issues requesting provenance tracking and more accurate credit accounting. Meanwhile, enterprise Windows environments continue to surface a persistent cluster of PowerShell ConstrainedLanguage failures affecting every shell command.

---

## 2. Releases

**v1.0.122-1** ([release](https://github.com/github/copilot-cli/releases))
- **Added:** Organizations can now permit allow-all mode *only* with mandatory sandbox enforcement; external tools remain separately authorized. This tightens enterprise security posture by preventing unconstrained tool execution.
- **Improved:** Browser Use upgraded to **0.3.0** — browser profile names now surface in prompts, iframe/screenshot handling is more reliable, and back/forward navigation is fixed.

**v1.0.122-0**
- **Added:** `workspaceIndependent: true` in MCP config makes tools from eligible local MCP servers available faster across workspaces — a meaningful win for multi-repo developers.
- **Improved:** New `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` env var enables size-based rollover for local OpenTelemetry exports. Archives are never auto-deleted, giving teams predictable retention control.

**v1.0.121** (2026-12-04)
- New `transparentBackground` setting in `/settings` preserves terminal transparency with the GitHub theme.
- Marketplace plugins can now be installed from HTTPS ZIP archives with optional SHA-256 verification — a supply-chain security improvement.
- Fixes for previously failing follow-up questions.

---

## 3. Hot Issues

1. **[#92 — `/ask` mode](https://github.com/github/copilot-cli/issues/92)** *(9 comments, 👍10)* — Long-standing request for a read-only Q&A mode so Copilot stops editing files when you just want an answer. High engagement signals broad demand for non-agentic interaction.

2. **[#5440 — Agent Plugins 1.0 silently ignores `.instructions.md` and `applyTo`](https://github.com/github/copilot-cli/issues/5440)** *(7 comments)* — Plugin authors following the published Agent Plugins 1.0 schema find their rules silently dropped. Silent failures in a versioned spec erode ecosystem trust.

3. **[#5611 — macOS Entra sign-in window ignores keyboard input](https://github.com/github/copilot-cli/issues/5611)** *(6 comments)* — Enterprise users on macOS cannot type or paste credentials in the Microsoft Entra login window, blocking authentication entirely.

4. **[#5577 — Remote session switch hangs with memory leak and auth-log storm](https://github.com/github/copilot-cli/issues/5577)** *(CLOSED, 6 comments)* — Memory growth until the machine becomes unusable is a severe failure mode; closure suggests a fix landed.

5. **[#4683 — PowerShell ConstrainedLanguage emits spurious errors on every command](https://github.com/github/copilot-cli/issues/4683)** *(5 comments)* — AppLocker/WDAC-managed enterprises see `$host.SetShouldExit()` errors on every shell command. A high-impact enterprise blocker.

6. **[#3518 — Unarchive/restore archived project sessions](https://github.com/github/copilot-cli/issues/3518)** *(5 comments, 👍12)* — Highest-upvoted issue in this batch. Accidental archiving of orchestrator sessions with accumulated context currently has no recovery path.

7. **[#4907 — MCP reconnect notifications flood conversation history](https://github.com/github/copilot-cli/issues/4907)** *(CLOSED, 5 comments)* — Idle sessions fill with lifecycle noise, forcing scrollback hunting. Closure indicates resolution.

8. **[#2644 — Shift+Arrow / Ctrl+A text selection in prompt input](https://github.com/github/copilot-cli/issues/2644)** *(5 comments, 👍3)* — Standard GUI editing shortcuts don't work in the input line — a basic UX gap with steady community pressure.

9. **[#4378 — GHEC data residency: MCP registry policy fetch fails with 401/403](https://github.com/github/copilot-cli/issues/4378)** *(3 comments)* — On `<tenant>.ghe.com` instances, all user-configured MCP servers are silently dropped from cloud agent sessions. Silent degradation in regulated environments is concerning.

10. **[#5675 — Auto-compaction thrashes with large static context](https://github.com/github/copilot-cli/issues/5675)** *(1 comment)* — Regression between 1.0.86 and 1.0.108: apps embedding the CLI with hundreds of tools see compaction thrash. Critical for SDK integrators.

---

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:

1. **[#5680 — build(deps): bump debian from `a72b443` to `8aa5a7b` in /container](https://github.com/github/copilot-cli/pull/5680)** *(CLOSED, dependabot)* — Routine base image refresh for the container build. Low risk, no functional impact.

*Note: PR throughput is quiet today; most engineering activity is visible through the three releases above (sandbox enforcement, Browser Use 0.3.0, MCP workspace independence, OTel rollover).*

---

## 5. Hot Discussions

No discussion data was provided for this digest period, so this section is omitted.

---

## 6. Feature Request Trends

Distilled from Issues and Releases over the period:

- **Read-only / non-agentic modes** — `/ask` (#92) and related calls for Copilot to answer without touching files or running commands.
- **Session lifecycle management** — Unarchive/restore (#3518), `resume_session`/`suspend_session` tools (#5549), and worktree-aware session restoration (#5683).
- **Configuration persistence & granularity** — Preserving `/model` and `/mcp enable` across `/clear` per-process (#5629); disabling `ask_user` on desktop (#4260).
- **Observability depth** — OTel provenance for hooks/skills/agents/plugins (#5658), MCP transport metadata in lifecycle events (#5659), and accurate subagent-aware credit accounting (#5650).
- **Supply-chain verification** — SHA-256 verification for plugin installs (shipped in v1.0.121) and OTel provenance requests reflect growing governance needs.
- **Terminal UX polish** — Auto-collapsing "Thought for…" blocks (#5531), radio-button clarity in `ask_user` (#5087), and GUI-style text selection (#2644).

---

## 7. Developer Pain Points

- **Enterprise Windows friction** — PowerShell ConstrainedLanguage (AppLocker/WDAC) breaks every shell command across multiple reports (#4683, #5679). The wrapper's reliance on `.NET` methods on non-core types and `$Error.RemoveAt` aborts execution when init scripts are present.
- **Silent failures** — Agent Plugins 1.0 ignoring rules (#5440) and GHEC MCP registry 401/403 dropping servers (#4378) both fail without clear diagnostics, which developers consistently flag as worse than loud errors.
- **Memory and resource leaks** — Remote session switching leaks memory until the machine is unusable (#5577); `--server --stdio` accumulates extension-host processes at 4 per session (#4468).
- **Authentication blockers** — macOS Entra sign-in is completely unusable for keyboard input (#5611), blocking enterprise onboarding.
- **Context management regressions** — Auto-compaction thrash (#5675) and wedged sessions after model retirement (#5673) hurt long-running workflows.
- **Permissions inconsistencies** — `--add-dir` ignored under `--acp` mode (#5678) breaks expected trust boundaries.
- **BYOK wire incompatibilities** — Azure BYOK with GPT-5.1 fails on `max_tokens` under Chat Completions; only the Responses wire API works (#5677).

---

*Digest compiled from github.com/github/copilot-cli activity on 2026-12-05. Issue/PR counts reflect last-24h updates; total open issue volume: 45.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-05

## 1. Today's Highlights

OpenCode shipped **v2.4.5**, which fixes MCP server resilience by keeping tools available through dropped connections and reconnecting lazily on the next call. Community attention remains dominated by the free-tier issue thread (#59387, now 440 comments), while a steady stream of quality-of-life fixes landed across the CLI, TUI, ACP, and i18n areas. PR traffic is notably high from both human contributors and agent bots, with several long-standing bugs (branch validation, `--server` error messaging, MCP/strikethrough rendering) receiving closing PRs today.

## 2. Releases

**v2.4.5** — MCP Servers Survive Dropped Connections
- When an MCP server drops, its tools stay listed and reconnect on the next call instead of disappearing from the session.
- New sessions start with each server's **saved tool list** rather than blocking until the server connects.
- Ref: [PR #67926](https://github.com/anomalyco/opencode/pull/67926)

This is a targeted reliability fix for users running multiple MCP servers in long-lived sessions.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — [zen] Free tier issues megathread** (440 comments, 32 👍). The canonical report thread for free-tier errors (`Free usage exceeded`, resets that don't reset, Desktop version blocks). Community reaction: enormous, sustained, and clearly the top friction point in the product right now.
2. **[#51209](https://github.com/anomalyco/opencode/issues/51209) — Expose V2 TUI composer to plugins** (16 comments, 9 👍). V1 plugins could call `client.tui.appendPrompt`; V2 has no equivalent. High reaction because it breaks a whole plugin ecosystem migration path.
3. **[#35882](https://github.com/anomalyco/opencode/issues/35882) — Permission rules match rewritten shell commands after `tool.execute.before`** (5 comments). A security-relevant correctness bug: hooks can rewrite a command after permission rules are evaluated.
4. **[#62554](https://github.com/anomalyco/opencode/issues/62554) — One-off prompts steal the cache breakpoint** (5 comments, reproduced). Goal reminders, keep-alives, and compaction prompts land on the cache boundary, breaking prompt-cache reuse. Silently raises cost and latency.
5. **[#41722](https://github.com/anomalyco/opencode/issues/41722) — AVIF images silently dropped in V2** (5 comments). Attachments show an `[Image N]` label but never make it into the model request — a classic "silent data loss" trust issue.
6. **[#68312](https://github.com/anomalyco/opencode/issues/68312) — Reverting a prompt pastes clipboard contents** (6 comments). Newly filed rapid-fire bug: revert during an active session injects clipboard contents, sometimes multiple times. Concerning for anyone handling secrets.
7. **[#68181](https://github.com/anomalyco/opencode/issues/68181) — Auto-compaction switches session model to `big-pickle`** (5 comments). Compaction summaries are written with the free default model and the session then sticks to it — a surprising state change mid-conversation.
8. **[#54401](https://github.com/anomalyco/opencode/issues/54401) — Title generation has no output limit** (3 comments). On local thinking models, the title request runs away unbounded. Clear waste-of-tokens bug with a trivial fix profile.
9. **[#55961](https://github.com/anomalyco/opencode/issues/55961) — Plugin/MCP tool calls can't be expanded in V2 web** (4 comments, reproduced). Input and output are simply not viewable for non-built-in tools in the web UI.
10. **[#54574](https://github.com/anomalyco/opencode/issues/54574) — `--server` rejects scheme-less hostnames with misleading error** (3 comments). The CLI reports "Could not reach server" for what is actually a client-side URL parse failure — a DX papercut that misdirects debugging.

Other notable open items: [#53914](https://github.com/anomalyco/opencode/issues/53914) (ACP prematurely ends streaming), [#50476](https://github.com/anomalyco/opencode/issues/50476) (browser tool ignores remote proxy config), [#54718](https://github.com/anomalyco/opencode/issues/54718) (branch validation accepts names Git rejects).

## 4. Key PR Progress

1. **[#68414](https://github.com/anomalyco/opencode/pull/68414) — Validate branches with `git check-ref-format` rules** (closes #54718). Aligns `validateBranch` with real Git so errors surface at validation time, not mid-operation.
2. **[#68410](https://github.com/anomalyco/opencode/pull/68410) — Require an http(s) scheme in `--server`** (closes #54574). Fixes the misleading "Could not reach server" message.
3. **[#68412](https://github.com/anomalyco/opencode/pull/68412) — Close terminal in the command palette** (closes #54634). Restores an action that was `hidden`, especially relevant on web where Cmd+W belongs to the browser.
4. **[#68408](https://github.com/anomalyco/opencode/pull/68408) — Patchmark: only strike through double tildes** (closes #51299). Stops `~102.9M XRP (~€135M)` and `3~5` ranges from rendering as strikethrough.
5. **[#66374](https://github.com/anomalyco/opencode/pull/66374) — Translate remaining Simplified Chinese settings copy** (related #51868). Continues cleaning up the zh catalog, including machine-translation errors.
6. **[#67909](https://github.com/anomalyco/opencode/pull/67909) — Store pasted attachments in the blob store and give the agent a path**. Attachments become real files the agent can open, unifying with the media/blob API.
7. **[#68392](https://github.com/anomalyco/opencode/pull/68392) — Run a function's source as an automation's code**. Removes double-escaping of JavaScript inside Code Mode automations.
8. **[#68406](https://github.com/anomalyco/opencode/pull/68406) — Add Antigravity ACP turn backend**. Routes interactive turns through a locally installed `agy acp` agent — new provider surface.
9. **[#68411](https://github.com/anomalyco/opencode/pull/68411) — Stop pending-prompt reads from booting idle Locations**. Follow-up to #59083, reducing cold-start churn on session reads.
10. **[#68405](https://github.com/anomalyco/opencode/pull/68405) — TUI: apply only the newest queued config save** (closes #68403). Prevents superseded theme previews from replaying after the user has moved on.

Also worth tracking: **[#68413](https://github.com/anomalyco/opencode/pull/68413)** (OpenCode Go usage in composer behind `go_usage` flag), **[#68374](https://github.com/anomalyco/opencode/pull/68374)** (Tear restart models for durable Code Mode), and the Code Mode fix series **[#68400](https://github.com/anomalyco/opencode/pull/68400) / [#68401](https://github.com/anomalyco/opencode/pull/68401) / [#68402](https://github.com/anomalyco/opencode/pull/68402)**.

## 5. Hot Discussions

No Discussions data was provided in this dataset.

## 6. Feature Request Trends

Distilled from the issue and PR activity:

- **Observability for non-built-in tools** — Expanding and inspecting plugin/MCP tool calls in the V2 web timeline (#55961, #57180) and exposing the V2 composer to plugins (#51209).
- **Model routing resilience** — Configurable model fallback on transient errors and timeouts (#48991) and stopping auto-compaction from silently switching session models (#68181).
- **Cache and token efficiency** — Protecting the cached prompt prefix from one-off prompts (#62554) and bounding the title-generation request (#54401).
- **Desktop/web parity** — Closing gaps where TUI features exist but web/desktop lacks them (terminal close #54634, diagnostics rendering #57180, mobile layout #7990).
- **Provider breadth** — Antigravity ACP backend (#68406) and continued fixes across Mistral/GLM/OpenAI-compatible paths.

## 7. Developer Pain Points

- **Free-tier reliability is the dominant pain.** Issue #59387 alone has 440 comments, spanning exhausted-usage errors, resets that never execute, and Desktop version blocks. This is the single largest community frustration signal.
- **Silent data loss erodes trust.** AVIF attachments dropped (#41722), tool diagnostics rendered in TUI but not web (#57180), and MCP/plugin tool output unviewable (#55961) all share the same failure mode: the user cannot tell whether something was actually sent.
- **Security-adjacent correctness gaps.** Permission rules evaluated before hook rewrites (#35882), MCP/plugin tools bypassing read-before-edit (#30777), and revert-pastes-clipboard (#68312) each touch paths where surprising behavior has real consequences.
- **Misleading error messages burn debugging time.** The `--server` URL parse failure reported as a network error (#54574) is a small bug with a large diagnostic cost.
- **Local model ergonomics.** Unbounded title generation (#54401), image-in-history wedging sessions against non-vision models (#68346), and text-only models receiving uppercase-MIME images (#68349) all disproportionately affect local-model users.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-05

## 1. Today's Highlights

No new releases dropped in the last 24 hours, but issue activity remains intense: Windows support gaps (process orphaning, MCP cleanup, TUI behavior) dominate the tracker, while a cluster of closed untriaged bugs suggests maintainers are actively triaging a 1.8.0 regression wave. On the PR side, contributors are pushing performance work for long sessions, admin-managed settings, and several fast-turnaround fixes from the `robopipi[bot]` automation.

## 2. Releases

No new releases in the last 24 hours. Omit (nothing to summarize).

## 3. Hot Issues

1. **[#7547](https://github.com/earendil-works/pi/issues/7547) — Windows support meta-thread (101 comments)** — The single most-commented open issue. It asks *how* Pi should be run on Windows and which execution paths (WSL, Git Bash, native) deserve core investment vs. extension delegation. The volume signals Windows is now a first-class user base with unresolved architecture questions.
2. **[#10956](https://github.com/earendil-works/pi/issues/10956) — `cacheWarming: "idle"` silently stops** — A subtle correctness bug: idle cache warming never fires when an extension handles `turn_end` and the context holds a custom/compaction message. 6 👍 and detailed telemetry (507 decision events) make this a high-signal reliability issue for cost-sensitive users.
3. **[#8829](https://github.com/earendil-works/pi/issues/8829) — `wrapUIPromptContext` loses prototype methods** — Spread-copying `ui` drops class prototype methods, breaking SDK embedders who pass class instances. A small but sharp API-contract bug affecting third-party integrations.
4. **[#9129](https://github.com/earendil-works/pi/issues/9129) — Windows bash timeout leaves orphaned processes** — `taskkill /F /T` misses MSYS2 intermediate pipeline processes. Resource-leak class of bug that compounds on long-running CI/dev machines.
5. **[#12749](https://github.com/earendil-works/pi/issues/12749) — MCP stdio servers never reaped on Windows** — Related to the above: force-closing the Pi host leaves MCP servers and grandchildren running with no cleanup path. A real operational hazard.
6. **[#12835](https://github.com/earendil-works/pi/issues/12835) / [#12834](https://github.com/earendil-works/pi/issues/12834) — `undici` pinned to 8.12.4 with 13 advisories** — Security-relevant: the exact pin forces every install onto a version with high-severity TLS advisories. Duplicate filings suggest urgency from the community; both closed quickly.
7. **[#10015](https://github.com/earendil-works/pi/issues/10015) — Truncation notice reports 0B for >50KB last line** — Reproducible with `pi -ne`, so no extension involvement. Minor but erodes trust in output-integrity reporting.
8. **[#10740](https://github.com/earendil-works/pi/issues/10740) — `schemaToType` mishandles `prefixItems`/`items`** — JSON Schema draft 2020-12 tuples render as `Array<never>` in codemode, directly degrading model-generated tool calls for MCP tools.
9. **[#12713](https://github.com/earendil-works/pi/issues/12713) — `/mcp` disable state lost on extension re-register** — OAuth-token-rotating servers resurrect themselves after a user disables them. Fix-available; matters for anyone running short-lived-token MCP servers.
10. **[#12208](https://github.com/earendil-works/pi/issues/12208) — JSON mode exits 0 on agent error** — `--mode json` returns success even with `stopReason: "error"`, while text mode returns 1. A scripting/CI footgun with a fix already available.

## 4. Key PR Progress

1. **[#12837](https://github.com/earendil-works/pi/pull/12837) — Cut per-turn work that grows with session length** — Targets `emitBoundary()` rebuilding a `SessionManager` per handler and per event. Directly addresses long-session latency; high impact for power users.
2. **[#12831](https://github.com/earendil-works/pi/pull/12831) — Managed settings for administrators** — System-level settings (`/etc/pi`, `%ProgramData%`, MDM plist) that override user/project config. First enterprise-fleet-oriented feature; draft status.
3. **[#12814](https://github.com/earendil-works/pi/pull/12814) — Preserve sibling properties beside combinators/`$ref`** — Fixes codemode declaration generation so models see real fields and `$ref` descriptions. Complements issue #10740.
4. **[#12825](https://github.com/earendil-works/pi/pull/12825) — Restore Pi from backup via onboarding** — Adds a restore path in onboarding with a things-layer addition. UX/onboarding milestone work.
5. **[#12822](https://github.com/earendil-works/pi/pull/12822) — Bedrock: reject custom `fetch` instead of ignoring it** — Closes a silent-failure gap where embedders routing/tracing requests via `StreamOptions.fetch` were skipped.
6. **[#12635](https://github.com/earendil-works/pi/pull/12635) — macOS/BSD process locks are kernel locks** — Replaces socket-file ownership with kernel locks so a signal-killed holder no longer leaves a stale lock requiring manual deletion.
7. **[#12819](https://github.com/earendil-works/pi/pull/12819) — Fix examples tsconfig path mapping for `pi-mcp/config-schema`** — Repairs `npm run check` on main after #12706 only mapped the subpath in the root tsconfig.
8. **[#12818](https://github.com/earendil-works/pi/pull/12818) — Warn when `keybindings.json` cannot be parsed** — Converts a silent fallback-to-defaults into a startup warning, matching `settings.json` behavior. Addresses #12739.
9. **[#12817](https://github.com/earendil-works/pi/pull/12817) — Don't install/update-check project `autoload:false` deltas over global packages** — Prevents incorrectly cloning project packages that should only filter a global install.
10. **[#12763](https://github.com/earendil-works/pi/pull/12763) — Exported session header counts all usage** — Aligns export totals with `/session` stats by including cache warming, tool result, compaction, and branch summary usage.

## 5. Hot Discussions

**Show and tell**
- **[#12829](https://github.com/earendil-works/pi/discussions/12829) — 2026 Pi year in numbers and charts** — Third-party analytics (showoffer.tech) posted month-by-month stats comparing Pi's 2026 activity against the prior year. No comments yet, but a nice community-health snapshot for maintainers to reference.

## 6. Feature Request Trends

- **Windows as a first-class platform** — Process lifecycle (killing process trees, reaping MCP stdio servers, handling MSYS2 pipelines), UI input (Ctrl+scroll zoom, devcontainer clipboard), and overall run-mode guidance (#7547, #9129, #12749, #11217, #11273).
- **Embedder/SDK extensibility** — Fine-grained hooks around request construction and fetch (`setRequestTransform`, Bedrock `fetch` honoring), in-memory model config, and exporting extension internals with injectable fetch (#12745–#12748).
- **Managed/enterprise settings** — System-level admin overrides and MDM integration (#12831), plus backup/restore onboarding (#12825).
- **Durable runtime parity** — Hosting coding-agent extensions and holding restored work with admission control (#10386, #12306).
- **Long-session performance & memory hygiene** — Reducing per-turn work scaled to session length, interaction with cache warming (#12837, #10956).

## 7. Developer Pain Points

1. **Windows process orphaning** — Multiple independent reports (#9129, #12749) of child processes surviving host exit or timeout; no shared cleanup mechanism exists.
2. **Silent failures over loud ones** — Invalid `keybindings.json` (#12739), JSON mode exiting 0 on error (#12208), and ignored Bedrock `fetch` (#12746) all violate the principle of failing visibly.
3. **Cache-warming unreliability** — Idle warming silently ceasing under extension/compaction conditions (#10956) undermines cost-saving expectations.
4. **Dependency pinning risk** — The exact `undici` pin (#12835/#12834) forces vulnerable versions onto every install; teams want a range or an upgrade path.
5. **Sparse/TUI edge cases on non-Linux platforms** — Clipboard, zoom, paste markers, and fullscreen typing stalls (#11273, #11217, #12832, #12733) suggest platform-matrix testing gaps.
6. **Schema/codemode correctness** — `prefixItems`/`items` and `$ref` sibling loss (#10740, #12814) directly impact model tool-call accuracy, a core value prop.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-05

## 1. Today's Highlights

The Qwen Code project continues to be dominated by CI/CD infrastructure churn, with the Managed Agent gate and E2E test suites generating the highest-volume issues. A repo-wide `pull_request_target` workflow outage (Issue #19131) was identified and closed, while WebShell UI correctness issues (Issue #19192) surfaced as a new priority/P1 concern. On the feature side, provider expansion (MiniMax-M4, OCI Generative AI) and memory/performance improvements continue to attract contributor attention.

---

## 2. Releases

**v0.29.4-nightly.20261204.dc0f3308** — Nightly release (2026-12-04)

- `docs(design)`: Marked the Rust session scanner design as implemented ([#19117](https://github.com/QwenLM/qwen-code/pull/19117))
- `fix(managed-agent)`: Stopped activation of affected managed-agent paths (truncated in release notes)

This is a routine nightly; no breaking changes or user-facing features are highlighted.

---

## 3. Hot Issues

1. **[#14724 [CLOSED] Main CI failed: Managed Agent gate — no test identified](https://github.com/QwenLM/qwen-code/issues/14724)** — 546 comments. The single highest-traffic issue in the repo, open since October. Illustrates the sustained instability of the Managed Agent CI gate and the firefighting burden on maintainers. *Reaction: heavy bot-driven triage activity, zero upvotes — pure operational noise.*

2. **[#18342 [CLOSED] Main CI failed: E2E Tests — no test identified](https://github.com/QwenLM/qwen-code/issues/18342)** — 229 comments. Another high-volume CI failure thread, marked provisional pending a newer run. Reveals how often main advances past a failing head before triage completes.

3. **[#18258 [OPEN] Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT.fg8c... (+28 more)](https://github.com/QwenLM/qwen-code/issues/18258)** — 168 comments, still open. A multi-test fault-gate failure on MySQL 8.4/Java 21. Persistent flakiness in the Java SDK fault-injection suite.

4. **[#19131 [CLOSED] ci: every pull_request_target workflow fails at startup repo-wide](https://github.com/QwenLM/qwen-code/issues/19131)** — Reported by @wenshao. A repo-wide CI startup failure blocking all automated review and approval for hours. High-severity because it halts the entire PR review pipeline. *Reaction: fast closure, but exposed single-point-of-failure risk in CI infra.*

5. **[#16332 [OPEN] feat(providers): Oracle Cloud Infrastructure (OCI) Generative AI provider preset](https://github.com/QwenLM/qwen-code/issues/16332)** — 8 comments. A Tier-1 provider preset request following CONTRIBUTING.md, opened to gauge maintainer appetite before implementation. Signals demand for multi-cloud LLM provider support.

6. **[#18397 [OPEN] Daily dependency CVE audit failed](https://github.com/QwenLM/qwen-code/issues/18397)** — 10 comments. Scheduled security audit failure, possibly a new high-severity vuln or npm audit endpoint outage. Relevant to supply-chain security posture.

7. **[#19192 [OPEN] [P1] WebShell marks a shell tool as failed when approval resolves before the tool result](https://github.com/QwenLM/qwen-code/issues/19192)** — 3 comments. A real UX/state-ordering bug: the tool card shows "failed" permanently even after the runtime records success. High user-visible impact in embedded WebShell sessions.

8. **[#18724 [OPEN] [P2] Review request: PR #15924 (opt-in stable extraction window)](https://github.com/QwenLM/qwen-code/issues/18724)** — 4 comments. A mergeable performance PR (21 files, +2072/−24) blocked on maintainer review precheck. Illustrates review-bottleneck friction for large contributor PRs.

9. **[#18380 [OPEN] Main CI failed: Qwen Code CI — server.test.ts terminal eviction frame](https://github.com/QwenLM/qwen-code/issues/18380)** — 8 comments. Windows/Node 22 test failure. Highlights cross-platform CI fragility.

10. **[#19211 [OPEN] [P3] Follow-up: overload copy guard expansion deferred from #19134](https://github.com/QwenLM/qwen-code/issues/19211)** — 2 comments, created today by @wenshao. Documents six deferred guard-expansion items after a five-round review convergence — a window into the project's review-debt management process.

---

## 4. Key PR Progress

1. **[#19156 [OPEN] fix(cli): avoid npm startup for standalone update checks](https://github.com/QwenLM/qwen-code/pull/19156)** — Fixes #18983. Standalone Node installs now use direct npm registry lookup, staying within the 5-second update-check budget; npm-managed installs unchanged. Meaningful startup-perf win.

2. **[#19152 [OPEN] feat(providers): add MiniMax-M4 to the MiniMax preset](https://github.com/QwenLM/qwen-code/pull/19152)** — Adds MiniMax-M4 with a 1M-token context window and text/image/video input, mirroring M3-family handling. Keeps provider presets current with upstream model releases.

3. **[#0325... #18858 [OPEN] feat(verify-pr): add host-orchestrated bwrap backend for trusted-shared-kernel rounds](https://github.com/QwenLM/qwen-code/pull/18858)** — Adds an opt-in Bubblewrap sandbox backend for `/verify-pr` on Linux, alongside the container backend. Security-relevant infrastructure for PR verification.

4. **[#19134 [OPEN] fix(web-shell): isolate Arabic thresholds, arbitrate slow-routes table, pin untested arms](https://github.com/QwenLM/qwen-code/pull/19134)** — Closes seven non-blocking review deferrals from #19110, fixing RTL/Arabic threshold reading and slow-route arbitration. Improves i18n correctness.

5. **[#19155 [CLOSED] perf(serve,web-shell): batch autofix-pr watch polling and deduplicate shared clones](https://github.com/QwenLM/qwen-code/pull/19155)** — Adds batch watch-listing, dedupes shared git clones, and optimizes Web Shell polling with background-tab pausing and adaptive cadence.

6. **[#19176 [CLOSED] feat(managed-agent): support approvalMode for extension subagents](https://github.com/QwenLM/qwen-code/pull/19176)** — Stacked on #19169, lets extension subagents declare any recognized approval mode via frontmatter. Expands the managed-agent permission model.

7. **[#19194 [CLOSED] perf(managed-agent): keep the Harness work poll open over claims already loading](https://github.com/QwenLM/qwen-code/pull/19194)** — Hosted Harness now reports in-flight claims so the control plane avoids redundant re-offers. Reduces poll churn.

8. **[#19206 [CLOSED] fix(build): keep Rust helper sources out of the published package](https://github.com/QwenLM/qwen-code/pull/19206)** — Excludes committed `.rs` sources from the npm distribution while retaining runtime binaries. Packaging hygiene fix.

9. **[#17276 [OPEN] fix(web-shell): show the copy menu when a selection boundary lands on row chrome](https://github.com/QwenLM/qwen-code/pull/17276)** — Clamps `getReplySelectionRange` to the body edge so the copy menu appears for full-line selections. Long-running UI polish PR (opened Nov 14).

10. **[#16294 [OPEN] feat(cli): support inclusive date ranges in stats](https://github.com/QwenLM/qwen-code/pull/16294)** — Adds `/stats range <start> <end>` across interactive, headless, and ACP modes. Useful for token-usage reporting; marked stale.

---

## 5. Hot Discussions

No Discussions data was provided in the source dataset. This section is omitted.

---

## 6. Feature Request Trends

Distilled from Issues and PRs:

- **Provider expansion**: OCI Generative AI preset ([#16332](https://github.com/QwenLM/qwen-code/issues/16332)), MiniMax-M4 ([#19152](https://github.com/QwenLM/qwen-code/pull/19152)) — steady demand for broader LLM/cloud provider coverage.
- **Managed-agent permission granularity**: `approvalMode` for extension subagents ([#19176](https://github.com/QwenLM/qwen-code/pull/19176)) and the shared permission-policy foundation (#19169).
- **Memory/performance tuning**: Opt-in stable extraction window for prefix reuse ([#15924](https://github.com/QwenLM/qwen-code/issues/18724), tracked in [#15493](https://github.com/QwenLM/qwen-code/issues/15493)) and cadence-skip regression coverage ([#19041](https://github.com/QwenLM/qwen-code/pull/19041)).
- **CLI ergonomics**: Date-range stats ([#16294](https://github.com/QwenLM/qwen-code/pull/16294)) and faster standalone update checks ([#19156](https://github.com/QwenLM/qwen-code/pull/19156)).
- **Web Shell UI completeness**: Split-view todo panels ([#16612](https://github.com/QwenLM/qwen-code/pull/16612)), pinned read-turn prompts ([#16571](https://github.com/QwenLM/qwen-code/pull/16571)), mobile composer screenshots ([#19122](https://github.com/QwenLM/qwen-code/pull/19122)).

---

## 7. Developer Pain Points

1. **Chronic CI flakiness dominates the issue tracker.** The top issues by comment count are almost entirely auto-generated `Main CI failed` reports (Managed Agent gate, E2E Tests, Java SDK fault gates). Issue #14724 alone has 546 comments. The signal-to-noise ratio in the tracker is very low, and the same fault-gate classes recur (e.g., #14753 is explicitly a recurrence of #14195/#14197/#14201).

2. **CI infrastructure single points of failure.** The repo-wide `pull_request_target` startup failure ([#19131](https://github.com/QwenLM/qwen-code/issues/19131)) blocked all automated review/approval for hours — exposing fragility in the review pipeline.

3. **Provisional/no-test-identified failures.** Many CI issues are filed with "no test identified" and later dismissed as provisional when a newer run passes. This creates wasted triage cycles and suggests a race between report generation and main-branch advancement.

4. **Review bottlenecks on large contributor PRs.** PR #15924 (+2072/−24) is mergeable but blocked on maintainer review ([#18724](https://github.com/QwenLM/qwen-code/issues/18724)), while #19134 required five fix rounds and four review rounds before six items were *deferred* to [#19211](https://github.com/QwenLM/qwen-code/issues/19211) — indicating review throughput is a pain point for substantive contributions.

5. **Supply-chain/security hygiene gaps.** The recurring daily CVE audit failure ([#18397](https://github.com/QwenLM/qwen-code/issues/18397)) and Rust source leaking into the published npm package ([#19206](https://github.com/QwenLM/qwen-code/pull/19206)) point to packaging and dependency-audit processes needing hardening.

---

*Generated for the QwenLM/qwen-code community. All links point to the public GitHub repository.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*