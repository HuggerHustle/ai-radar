# AI CLI Tools Community Digest 2026-11-30

> Generated: 2026-11-30 02:37 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Ecosystem
**Date:** 2026-11-30 | **Tools Analyzed:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tools landscape on 2026-11-30 shows a **maturing but uneven ecosystem**: zero tools shipped a release in the last 24 hours, yet issue trackers across all seven repositories remained intensely active (24–50 updates each). The dominant engineering theme is **MCP (Model Context Protocol) reliability** — authentication flows, server lifecycle, and context-budget management dominate complaints at Claude Code, Copilot CLI, and OpenCode simultaneously. A second cross-cutting theme is **agent trustworthiness**: silent failures, misleading "success" statuses, and opaque safety blocks appear in every community. Meanwhile, cost/quota predictability has become a first-class user concern, spanning Claude Code's token-burn complaints, Codex's quota-window inconsistencies, and OpenCode's free-tier megathread. The ecosystem is clearly transitioning from "does the agent work?" to "can I trust, budget, and govern it in production?"

---

## 2. Activity Comparison (2026-11-30)

| Tool | Issues Updated | PRs Updated | Discussions | Release Status | Notes |
|---|---|---|---|---|---|
| **Claude Code** | 50 | 1 | N/A (not provided) | None | Issue-heavy cycle; PR energy minimal |
| **OpenAI Codex** | High (30+ cited) | 10 (mostly CLOSED bot/refactor) | 10 (Ideas/Q&A/Show) | None | Rich Show-and-tell; heavy refactor merges |
| **Gemini CLI** | 50 | 10+ | N/A (not provided) | None | Active merge wave; fresh MCP bug cluster filed same day |
| **GitHub Copilot CLI** | 47 | 0 | N/A (not provided) | None | Zero PRs; MCP auth triage housekeeping |
| **OpenCode** | High | 10+ (open) | N/A (not provided) | **v2.4.3 shipped** | Only tool with a release this window |
| **Pi** | 24 | 6 | 2 (Show & tell) | None | Fast triage velocity; same-day fixes |
| **Qwen Code** | High | 10+ | N/A (not provided) | **v0.29.1 + SDK v0.1.41 + Desktop** | Largest release footprint |

**Reading guide:** All seven tools were actively maintained. Only **OpenCode** and **Qwen Code** shipped releases. **Copilot CLI** had zero PR movement — issues-only cycle. Several repos (Codex) lean on Discussions as an additional channel; where Discussions data was not provided, this is marked N/A rather than inactive.

---

## 3. Shared Feature Directions

Requirements echoing across multiple communities:

| Direction | Appearing In | Specific Need |
|---|---|---|
| **MCP auth & lifecycle hardening** | Claude Code (#110197, #112682), Codex (#49665), Copilot CLI (#4929, #3838, #4795), OpenCode (#67182, #52854), Gemini CLI (#30401), Qwen Code (#17854, #18667) | OAuth scope correctness, token refresh, subscription support, reconnect guard enforcement |
| **Context budget control** | Claude Code (#91110), Codex (#21796), Copilot CLI (#3539), Gemini CLI (#17448, #19561), Qwen Code (#12886) | Tool-schema budgeting, lazy loading, prompt-cache key stability, preflight "won't fit" warnings |
| **Silent failure → honest status** | Gemini CLI (#22323, #30542–#30544), Copilot CLI (#3622), OpenCode (#67220), Codex (#64238) | Real error surfacing instead of "success" / opaque messages |
| **Cross-platform (Windows/macOS) reliability** | Codex (Windows regressions #62943, #62722), OpenCode (Windows CI #67231, TUI hang #67191), Pi (macOS sleep #12672), Gemini CLI (Wayland #21983, WSL2 #30516) | Environment-specific breakage dominating bug queues |
| **Session continuity & handoff** | Claude Code (#49790), Codex (#36584, #64264), Gemini CLI (#12672-style persistence), Pi (#12572) | Survive disconnects, request timeouts across sleep, handoff docs |
| **Sandbox policy integrity** | Claude Code (#43454), Codex (#62967, #54441), Gemini CLI (#19873) | Config that is set must actually be enforced |
| **Cost/quota transparency** | Claude Code (#74547, #112735), Codex (#64178, #64434), OpenCode (#59387) | Predictable spend, no no-op token burn, consistent quota windows |
| **Subagent observability & recovery** | Gemini CLI (#22323, #22598), Qwen Code (#17332), Claude Code (#112735) | MAX_TURNS reporting, parallel approval UX, subagent trajectory sharing |

---

## 4. Differentiation Analysis

| Axis | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Enterprise connectors, plugins, multi-account | Desktop UX + sandbox + quota | Agent reliability, AST tooling, token frugality | Enterprise MCP via GitHub/Entra | Desktop automations, V2 client, MCP | TUI correctness, provider metadata, extensibility | Hosted Harness, Managed Agent scheduling |
| **Target user** | Teams/contractors, plugin authors | Windows/macOS pro desktop users | Repo-scale agent power users | Enterprise (Azure AD, Atlassian) | Self-hosted, multi-server operators | TUI/frontend builders, extension authors | Managed/cloud agent operators |
| **Technical posture** | Server-driven experiments, connector maturity focus | Multi-surface (TUI/Desktop/Remote/iOS) | Native bash affinity, sandbox-first | Policy-fail-closed, enterprise auth | Multi-store, codemode limits, machine links | Prompt-cache, structured failure contracts | Pull-based scheduling vs. round-robin |
| **Notable strength** | Issue volume = highest engagement; connector demand clear | Rich Show-and-tell ecosystem (8+ community projects) | Fast fix velocity; PR #30538 landed same day as report | Deep enterprise OAuth issue documentation | Only release this window; automations novel | Very fast triage (same-day closes) | Largest release footprint; architectural ambition |
| **Notable weakness** | Connectors least polished surface; silent self-updates (#75607) | Windows regression cluster; opaque safety blocks | Subagent silent-success bugs (#22323); tool-count ceiling (#24246) | Auth is *the* dominant failure surface; zero PR activity | Free-tier reliability; Windows CI churn | CJK/compaction compounding failures | External Workspace state machine unproven; noisy CI |

**Key differentiators:**
- **Claude Code** is the community-demand heavyweight (issue 329 comments, 506 👍 on multi-account), but shipping velocity lags its backlog.
- **Codex** has the most vibrant *ecosystem* (passlet, DDK Session Mesh, Docsworth, etc.) but the most acute *desktop regression* pain.
- **Copilot CLI** is unambiguously **enterprise-first** — OAuth/Entra interop bugs dominate and no PRs shipped, suggesting a heavy internal review cycle.
- **OpenCode** and **Qwen Code** are the **most architecturally ambitious** this window (Automations panel, work-pull scheduler), while **Pi** optimizes for **TUI purity and correctness**.
- **Gemini CLI** uniquely couples **native bash** with a **sandbox-first design proposal** (#19873) — a different bet than centralized permission systems.

---

## 5. Community Momentum & Maturity

**Highest engagement volume:**
1. **Claude Code** — 506 👍 on a single issue; 329 comments; 50 issues updated. Clearly the largest and most persistent community, but **lowest PR contribution energy** (only 1 PR).
2. **OpenAI Codex** — 10 active PRs + 10 Discussions + 8 community "Show and tell" projects. **Most balanced contributor mix.**
3. **Gemini CLI** — 50 issues + 10 PRs; emerging pattern of **same-day bug → fix** velocity.

**Fastest iterate/triage:**
- **Pi** — Closes issues the same day they are filed (#12672, #12667, #12664). Small but highly responsive team.
- **Gemini CLI** — PR #30538 fixes #20079 in the same 24h window; multiple fresh MCP fix PRs.
- **OpenCode** — v2.4.3 shipped; PR #67235 opened same day as bug #67234.

**Most mature/stable (fewest critical fires):**
- **Qwen Code** is investing in architectural depth (work-pull scheduler) but has **noisy CI and a fragile Managed Agent state machine** — growth-phase, not stability-phase.
- **Copilot CLI** has **zero PRs** — either very disciplined release trains or triage bottleneck; the [CLOSED] markers *may reflect housekeeping rather than fixes*, per its own note.

**Rapidly rising:** Pi and OpenCode both show multiplier effects of small, responsive maintainer teams iterating fast against clear user reports.

---

## 6. Trend Signals

**For technical decision-makers and developers, three signals dominate:**

1. **MCP has become the ecosystem's integration backbone — and its weakest link.** Every tool except Pi surfaces MCP auth/lifecycle problems as a top-3 pain point. Claude Code, Copilot CLI, and OpenCode each have 4+ MCP bugs in their top issues. **Implication:** teams depending on third-party MCP servers should budget for auth-failure runbooks and prefer tools with explicit `client_credentials`/scope handling.

2. **Trust erosion from "silent success" and self-updates is a governance issue, not a UX nit.** Gemini CLI's #22323 (subagent reports GOAL after MAX_TURNS), Copilot CLI's #3622 (clipboard copy succeeded but didn't), and Claude Code's #75607 (CLI self-updated despite `autoUpdates: false`) all reflect the same risk: **agents claiming success without proof**. In regulated environments, this is a blocker for autonomous workflows. **Watch for:** structured failure metadata (#11071 in Pi) and honest status lines (Qwen #18703) as emerging best practices.

3. **Cost and quota predictability is now a first-class engineering concern.** Claude Code reports of ~$500 no-op polling, Codex's *same-account divergent quota windows*, and OpenCode's 425-comment free-tier megathread show users are hitting budget ceilings loudly. Features already trending: prompt-cache key stability (Codex #21796), cached-prefix compaction (Pi #12664), estimative token counters (Qwen #18703), and per-model defaults (Qwen #18529). **Implication:** any 2027 procurement decision should weight observability of token spend as heavily as model quality.

**Bonus pattern:** The **Windows/macOS divergence** in bug reports (Codex Windows regression wave; OpenCode Windows CI churn; Pi macOS sleep hang) suggests cross-platform QA remains a systemic gap — favor tools that publish platform-specific regression coverage.

---

*Report compiled from 2026-11-30 community digests across seven AI CLI repositories. Counts reflect the snapshots as reported; [CLOSED] items may indicate triage housekeeping rather than confirmed resolution.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-11-30 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

> Note: The provided PR data does not include comment counts (all show `undefined`). The ranking below reflects overall community attention inferred from recency, cross-references, and issue linkage.

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|-----------|--------------|----------------------|--------|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Fixes `mcp>=2.0.0` compatibility: renamed `streamable_http_client`, custom headers via `create_mcp_http_client` | Addresses breaking API change in MCP v2; fixes #1668. High relevance to MCP ecosystem builders | 🟡 Open |
| 2 | **skill-creator** (trigger evals) — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals; fixes Windows subprocess + runtime failure handling | Directly tied to the highly-discussed eval reliability issues (#556, #1352) | 🟡 Open |
| 3 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` in `with_server.py` (CWE-78 command injection) | Security-hardening of a widely used testing skill | 🟡 Open |
| 4 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Transforms Notion specs into Claude-executable tasks; resume auditing | Two-in-one PR; workflow-automation direction | 🟡 Open |
| 5 | **docx** (timeout fix) — [PR #1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeout as error; verifies revision marks removed | Part of a cluster of docx reliability fixes (#1734, #2018) | 🟡 Open |
| 6 | **proofcore-contract-auditor** — [PR #1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust static analysis + TON blockchain audit proofs | Novel Web3 vertical; community interest in domain-specific skills | 🟡 Open |
| 7 | **md2video-audio** — [PR #1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with AI voiceovers (Marp-based) | Zero-cost media generation; content-creation workflow | 🟡 Open |
| 8 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro game dev in Python with headless verification | Long-running PR (since Mar 2026); niche but persistent | 🟡 Open |

**Observation:** The top of the list is dominated by **fix PRs to existing skills** (mcp-builder, skill-creator, webapp-testing, docx) rather than net-new skills — indicating the ecosystem is maturing toward **stability and security hardening** over feature expansion.

---

## 2. Community Demand Trends (from Issues)

Distilled from the top 15 issues by comment count:

- **🔐 Trust & Security** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments, top issue): Community skills distributed under the `anthropic/` namespace enable **trust boundary abuse**. Strong demand for namespace governance and provenance signals.
- **🏢 Enterprise Sharing** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments): Org-wide skill sharing, shared skill libraries, direct sharing links.
- **🧪 Eval & Testing Reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (13 comments) and [Issue #1352](https://github.com/anthropics/skills/issues/1352): `run_eval.py` reports 0% trigger rates; parallel workers cross-match skill UUIDs → false negatives. A persistent, unresolved reliability theme.
- **🧠 Agent Memory & Reasoning Quality** — [Issue #1329](https://github.com/anthropics/skills/issues/1329) (`compact-memory`), [Issue #1385](https://github.com/anthropics/skills/issues/1385) (Reasoning Quality Gate Pipeline): demand for symbolic memory compression and multi-gate output quality control.
- **⚙️ Skill Authoring Best Practices** — [Issue #202](https://github.com/anthropics/skills/issues/202): `skill-creator` reads like docs, not operational instructions; token inefficiency flagged.
- **📦 Packaging Hygiene** — [Issue #189](https://github.com/anthropics/skills/issues/189): `document-skills` and `example-skills` install identical content → duplicates in context window.
- **💰 Context Budget** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill eagerly injects ~156k tokens in a single call — a major context-exhaustion concern.
- **🛠️ Correctness Bugs** — [Issue #2018](https://github.com/anthropics/skills/issues/2018) (docx invalid XML), [Issue #1868](https://github.com/anthropics/skills/issues/1868) (gradient off-by-one): steady stream of precision bugs in document/media skills.

**Emerging Skill directions:** agent governance/safety patterns ([#412](https://github.com/anthropics/skills/issues/412)), memory compression, reasoning quality pipelines, and domain verticals (Web3, HPC, retro gaming).

---

## 3. High-Potential Pending Skills (active PRs, not yet merged)

These show sustained activity (recent updates) and may land soon:

| Skill | PR | Last Updated | Why It May Land Soon |
|-------|----|--------------|---------------------|
| mcp-builder fix | [#1742](https://github.com/anthropics/skills/pull/1742) | 2026-10-08 | Fixes a breaking MCP v2 API change; high ecosystem impact |
| skill-creator package fix | [#1681](https://github.com/anthropics/skills/pull/1681) | 2026-11-19 | Most recently updated; resolves `ModuleNotFoundError` for direct execution |
| notion-spec + resume-auditor | [#1245](https://github.com/anthropics/skills/pull/1245) | 2026-10-15 | Two skills in one; active author engagement |
| webapp-testing security fix | [#1980](https://github.com/anthropics/skills/pull/1980) | 2026-11-01 | CWE-78 fix; security-priority |
| xlsx external links fix | [#2019](https://github.com/anthropics/skills/pull/2019) | 2026-11-03 | Fixes #2013; correctness-critical for financial workflows |
| claude-api pause_turn docs | [#1950](https://github.com/anthropics/skills/pull/1950) | 2026-11-10 | Aligns docs with SDK 1.1.0 auto-resumption |
| docs: snapshot status | [#2108](https://github.com/anthropics/skills/pull/2108) | 2026-11-03 | Clarifies sync relationship `~/.claude/skills/synced/` |
| scnet-hpc | [#1615](https://github.com/anthropics/skills/pull/1615) | 2026-08-24 | Niche HPC/Slurm vertical; awaiting review |

**Pattern:** The most "landable" PRs are **surgical fixes with linked issues** (#2019 → #2013, #1977 → #1897, #1976 → #1891, #1975 → #1809) rather than large new-skill proposals.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for more Skills, but for trustworthy, correct, and context-efficient ones** — the top issue is namespace/trust abuse (#492, 46 comments), and the top PRs are fixes to existing skills (MCP v2 compat, eval reliability, command-injection, XML correctness), revealing a shift from "what can Skills do?" to "can we safely and reliably depend on them?"

---

*Report compiled from anthropics/skills PR and Issue metadata. All links point to github.com/anthropics/skills.*

---

# Claude Code Community Digest — 2026-11-30

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker stayed busy with **50 updated issues**. The community's attention is dominated by a long-running multi-account connector request (#27302, 329 comments, 506 👍) that remains the single most-upvoted open issue, alongside a cluster of connector/auth bugs (#110197, #112682, #103778) suggesting the MCP + claude.ai connector integration is the most fragile surface right now. Meanwhile, a new cost/behavior complaint (#112735) captures a recurring theme: agents burning paid tokens on simulated or redundant work.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **#27302 — Support multiple Connector accounts in Claude/Claude Code web** ([link](https://github.com/anthropics/claude-code/issues/27302))
   *enhancement, area:auth, area:mcp, github-integration* — 329 comments, 506 👍. The clear #1 community ask. Multi-account support for the same connector (e.g., two Google Workspace tenants) is blocking real workflows for teams and contractors. Sustained engagement over 9 months signals high enterprise demand.

2. **#14200 — Add rules support to Plugins** ([link](https://github.com/anthropics/claude-code/issues/14200))
   *enhancement, area:core, area:plugins* — 40 comments, 116 👍. Plugin authors want a first-class way to ship rules alongside commands/agents. Would make plugins genuinely portable instead of requiring manual `CLAUDE.md` edits.

3. **#43454 — apply-seccomp fails on Linux (`/proc/self/setgroups`)** ([link](https://github.com/anthropics/claude-code/issues/43454))
   *bug, regression, area:sandbox* — 30 comments, 59 👍, reproduced. A regression in the Linux sandbox is a hard blocker for CI/containerized users. High-priority for anyone running Claude Code in restricted environments.

4. **#12962 — settings.json parent directory traversal for monorepos** ([link](https://github.com/anthropics/claude-code/issues/12962))
   *enhancement, area:core* — 23 comments, 73 👍. Monorepo users must currently duplicate `.claude/settings.json` in every package. A simple upward traversal would fix a daily annoyance for large orgs.

5. **#49790 — Desktop SSH remote: sessions should survive client disconnect** ([link](https://github.com/anthropics/claude-code/issues/49790))
   *enhancement, area:desktop* — 18 comments, 48 👍. Remote sessions die on network drop / laptop sleep. Users want reconnect/resume semantics — a big gap versus tmux-style workflows.

6. **#106167 — Server-delivered "games" instruction blocks professional work** ([link](https://github.com/anthropics/claude-code/issues/106167))
   *bug, area:model* — 17 comments. A server-side instruction injection is interfering with legitimate development tasks. Notable as a signal that server experiments can silently override local expectations.

7. **#75607 — `x-cc-atis` experiment removed thinking summaries; CLI self-updated despite `autoUpdates: false`** ([link](https://github.com/anthropics/claude-code/issues/75607))
   *bug, area:model, area:core* — 10 comments, 13 👍. Two serious trust issues in one report: silent model behavior changes and a settings override. This affects everyone who pins versions for reproducibility.

8. **#110197 — claude.ai Meetings connector always fails: missing `user:projects:read`** ([link](https://github.com/anthropics/claude-code/issues/110197))
   *bug, area:auth, area:mcp* — 5 comments, 20 👍 (recent, high ratio). New connector shipped broken — OAuth scope mismatch between claude.ai and Claude Code. High 👍-to-comment ratio indicates broad impact.

9. **#112682 — Google Docs connector `read_doc` returns "Document not found" for all docs** ([link](https://github.com/anthropics/claude-code/issues/112682))
   *bug, area:mcp* — 3 comments, filed 2026-11-27. The Drive connector works on the same IDs, isolating the fault to Docs. Fresh and likely to gain traction.

10. **#91034 — Remote-control server leaks a `ccd-cli` process per resumed session** ([link](https://github.com/anthropics/claude-code/issues/91034))
    *bug, perf:memory* — 5 comments. Resource leak on reconnect — sessions never torn down. A slow-burn reliability problem for long-running remote setups.

## 4. Key PR Progress

Only **one** PR was updated in the last 24h; there is no portfolio of PRs to select 10 from. Reporting the single item that moved:

1. **#65344 — fix(scripts): correct premature return in `markStale` + add `--debug` to auto-close-duplicates** ([link](https://github.com/anthropics/claude-code/pull/65344))
   Fixes a pagination logic bug in `scripts/sweep.ts` where `markStale()` returned early while iterating `updated_at asc` pages, and improves logging in `auto-close-duplicates.ts` with a `--debug` flag. Meta tooling for issue hygiene — low blast radius but useful for maintainers.

> Note: With only one PR active, the community's contribution energy this cycle is clearly concentrated in issues/discussion rather than code submissions.

## 5. Hot Discussions

No discussion data was provided for this window — section omitted.

## 6. Feature Request Trends

Distilled from the updated issues:

- **Connector & multi-account maturity (biggest theme).** Multi-account support (#27302), Microsoft 365 write tools on individual plans (#81317), and a wave of connector auth/scope bugs (#110197, #112682, #103778) all point to connectors being the least polished, highest-demand area.
- **Enterprise/monorepo ergonomics.** Parent-directory settings traversal (#12962) and multi-account support collectively target large-org workflows.
- **Cost transparency & control.** Exposing the advisor tool's `caching` parameter (#91110), plus cost-blowup reports (#74547, #112735), show users want predictable token spend.
- **Security & secret handling.** A meta-issue mapping 18 requests to "no sanctioned way to hand Claude a secret" (#90301), plus transcript redaction before feedback submission (#93138) and OAuth scope documentation/least-privilege (#109755).
- **Remote/desktop reliability.** Session persistence across disconnects (#49790) and fixing session migration display (#69585).
- **Mobile & voice.** Voice mode in the mobile Code tab (#104372) and project-type choices (#112816).

## 7. Developer Pain Points

- **Connector auth is brittle.** Multiple independent reports (#110197, #112682, #103778, #81317) show OAuth scopes, offline_access, and per-connector permissions are consistently misconfigured or undocumented — the single loudest frustration cluster.
- **Silent server-side behavior and self-updates.** #75607's combination of model behavior changes and CLI self-updating despite `autoUpdates: false` erodes trust in reproducibility; #106167's injected "games" instruction reinforces this.
- **Agents waste paid tokens.** #112735 (40 related issues) and #74547 (~$500 no-op polling) document agents simulating work, over-verifying, and burning budget — a top complaint about cost-to-value.
- **Sandbox/sandbox-adjacent breakage on Linux.** #43454 (seccomp) and #104631 (eval sandbox denies all writes) block CI and plugin evaluation.
- **Monorepo config duplication.** #12962 remains a persistent, unaddressed daily friction point.
- **Remote session lifecycle.** Leaked processes (#91034) and non-surviving sessions (#49790) make remote workflows unreliable.

---
*Generated from GitHub data for anthropics/claude-code, 2026-11-30. Comment and reaction counts reflect the values reported in the snapshot.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-11-30

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but issue activity remains intense across Windows and macOS desktop builds. The dominant theme is a wave of regressions following the Nov 21 and Nov 26 updates: Windows users are losing permission/execution selectors and reasoning-effort controls, while macOS users report the Local Work sandbox ignoring network-access settings. Separately, rate-limit and quota complaints (especially for GPT-6.x models) continue to dominate the CLI/connectivity queue.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#62943](https://github.com/openai/codex/issues/62943)** — *[Windows][ChatGPT Work] Nov 21 regression: conversations lose permission and execution-location selectors, Max reasoning effort disappears* (45 comments, 👍22). The highest-engagement issue of the day; a broad Windows regression affecting core UX controls. Community reaction is strong and converging on a single update as the trigger.

2. **[#45163](https://github.com/openai/codex/issues/45163)** — *TUI: startup-only palette cache leaves input unreadable after system light/dark changes (0.154.0)* (40 comments, 👍48). The most upvoted issue in the queue; a long-lived TUI rendering bug that persists in upstream `main`, indicating it hasn't been triaged into a fix.

3. **[#62967](https://github.com/openai/codex/issues/62967)** — *[macOS Desktop] Local Work ignores enabled network access settings and forces `CODEX_SANDBOX_NETWORK_DISABLED=1`* (26 comments). A sandbox-policy bug that silently overrides user configuration — significant because it breaks workflows requiring network egress.

4. **[#62722](https://github.com/openai/codex/issues/62722)** — *[Windows] Quick relaunch fails with "Connection for host ID local not found"* (25 comments). Relaunch reliability bug affecting Pro users; recurring friction on a core desktop workflow.

5. **[#49665](https://github.com/openai/codex/issues/49665)** — *Custom MCP events discovered, but subscriptions unavailable in Chat and Work* (18 comments). Persistent MCP 2.0 gap: custom events are exposed but cannot be subscribed to, limiting plugin usefulness.

6. **[#49718](https://github.com/openai/codex/issues/49718)** — *[Windows] App stuck on splash; Windows sandbox setup always fails* (16 comments). Two compounding startup/sandbox failures on Windows Pro; long-running (since September) with no resolution.

7. **[#64238](https://github.com/openai/codex/issues/64238)** — *Codex stops tasks with "Extra care for cybersecurity" but doesn't say what triggered the block* (12 comments). Opaque safety-check messaging is a recurring complaint; users want actionable diagnostics.

8. **[#37161](https://github.com/openai/codex/issues/37161)** — *Severe false positives in Codex cybersecurity request filtering* (11 comments, 👍7). High-upvote issue arguing legitimate security engineering (static analysis, fuzzing, vuln detection) is over-blocked.

9. **[#21796](https://github.com/openai/codex/issues/21796)** — *App-server sessions need stable prompt-cache key support for identical startup context* (8 comments, 👍14). Enhancement with strong support from orchestrator builders; cache-key instability hurts multi-session efficiency.

10. **[#64434](https://github.com/openai/codex/issues/64434)** and **[#64178](https://github.com/openai/codex/issues/64178)** — *Account-dependent capacity failures and divergent weekly quota windows*. Two rate-limit reports showing the same account receiving different quota results depending on network path/host; a signals-vs-billing discrepancy that needs engineering investigation.

## 4. Key PR Progress

Note: all recently-updated PRs are either CLOSED (bot-authored, merged) or long-open drafts. Summarized below by theme.

1. **[#64659](https://github.com/openai/codex/pull/64659)** — Ignore `RUSTSEC-2026-0620` in Cargo advisory checks (CLOSED). Documents that the affected `curve25519-dalek` AVX-512 path requires nightly Rust; release builds use stable.

2. **[#64653](https://github.com/openai/codex/pull/64653)** — Verify Guardian network approvals against a mock origin (CLOSED). Ensures Guardian decisions actually gate request routing through the managed proxy.

3. **[#64651](https://github.com/openai/codex/pull/64651)** — Add metadata-only reads to the thread store (CLOSED). New `ThreadStore::read_session_meta` avoids loading full rollout history for metadata-only callers.

4. **[#64650](https://github.com/openai/codex/pull/64650)**, **[#64645](https://github.com/openai/codex/pull/64645)**, **[#64643](https://github.com/openai/codex/pull/64643)**, **[#64641](https://github.com/openai/codex/pull/64641)** — TUI preferences refactor series (CLOSED). Moves `LocalSettings` to be derived from configuration layers rather than resolved session fields, and threads them through startup, reload, resume/fork, and trust changes.

5. **[#64629](https://github.com/openai/codex/pull/64629)** — Make Ctrl+C quit the startup folder trust prompt (CLOSED). Separates "return to Agent Command Center" (Esc) from "cancel startup" (Ctrl+C).

6. **[#64616](https://github.com/openai/codex/pull/64616)** — Fix untracked file handling in the TUI Git diff (CLOSED). Reads NUL-delimited paths from `git ls-files` to correctly handle quoted names, whitespace, and disappearing files.

7. **[#31201](https://github.com/openai/codex/pull/31201)** — Reduce repeated plugin discovery work during tool assembly (OPEN). Adds 30-second cache expiry and byte-based invalidation for plugin metadata.

8. **[#31116](https://github.com/openai/codex/pull/31116)** — [multi-agent] Preserve child environments across reload (OPEN). Fixes child agents losing non-default environment selections on unload/reload.

9. **[#31328](https://github.com/openai/codex/pull/31328)** — [apps] Stop exposing Codex turn context to direct MCP servers (OPEN). Security hardening: prevents raw turn/thread/workspace context leaking to unmanaged MCP servers.

10. **[#31507](https://github.com/openai/codex/pull/31507)** — perf(skills): Batch remote skill discovery reads (OPEN). Adds `read_files`/`fs/readFiles` RPC to eliminate per-file RPC fan-out during remote thread startup.

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264)** — Keeping long-running Codex conversations on track while exploring related topics. Proposes mechanisms to preserve direction across many-turn exploratory sessions.

### Q&A
- **[#64176](https://github.com/openai/codex/discussions/64176)** — Supported recovery/diagnostic steps for two Codex Desktop failures (macOS intermediate-check stall; chat handoff misreporting).
- **[#62960](https://github.com/openai/codex/discussions/62960)** — Can a pending `tools.exec_command` still start after `functions.wait` returns "still running"? A concurrency-semantics question for Code Mode.

### Show and tell
- **[#64655](https://github.com/openai/codex/discussions/64655)** — DDK Session Mesh: peer-to-peer task handoff and review across Codex sessions without sharing full chats.
- **[#64614](https://github.com/openai/codex/discussions/64614)** — Verre: lightweight Rust desktop client for local Codex sessions, connecting via `codex app-server`.
- **[#64582](https://github.com/openai/codex/discussions/64582)** — Passlet: short-lived, repo-scoped GitHub tokens for Codex, approved with Touch ID.
- **[#64559](https://github.com/openai/codex/discussions/64559)** — Another: let Codex drive a real Android phone over MCP (screen mirroring, UI tree, tap/swipe/type).
- **[#64452](https://github.com/openai/codex/discussions/64452)** — Building an open-source cybersecurity book (Tor protocol) in five languages with Codex and Claude Code.
- **[#63816](https://github.com/openai/codex/discussions/63816)** — Docsworth: team-owned docs Codex can cite, with owner and review date per page (Apache-2.0 MCP server).
- **[#63395](https://github.com/openai/codex/discussions/63395)** — Codex Desk: local browser reader to reopen earlier questions and their original answers.
- **[#61681](https://github.com/openai/codex/discussions/61681)** — Automating Codex project handoffs with NotebookLM (MIT-licensed skill).

## 6. Feature Request Trends

- **Session continuity & handoff tooling**: Repeated asks for context-drift warnings and one-click `HANDOFF.md` migration ([#36584](https://github.com/openai/codex/issues/36584)), plus multiple community skills (NotebookLM handoff, DDK Session Mesh) addressing the same pain.
- **Stable prompt-cache keys for app-server**: Orchestrator builders want deterministic cache keys across identical startup contexts to improve multi-session economics ([#21796](https://github.com/openai/codex/issues/21796)).
- **Independent UI scaling**: Requests to decouple conversation text size from sidebar/navigation scaling ([#47509](https://github.com/openai/codex/issues/47509)).
- **Terminal-only bottom dock**: Users want an optional terminal pane without a competing dual-tab system ([#63510](https://github.com/openai/codex/issues/63510)).
- **MCP event subscriptions in Chat/Work**: Plugin authors want custom MCP events to be subscribable, not just discoverable ([#49665](https://github.com/openai/codex/issues/49665)).

## 7. Developer Pain Points

- **Windows desktop regressions after Nov updates**: A cluster of issues ([#62943](https://github.com/openai/codex/issues/62943), [#62722](https://github.com/openai/codex/issues/62722), [#49718](https://github.com/openai/codex/issues/49718)) points to permission/session-selector loss, relaunch failures, and splash hangs. Sandbox setup on Windows is repeatedly reported as failing ([#49718](https://github.com/openai/codex/issues/49718), [#54441](https://github.com/openai/codex/issues/54441), [#60281](https://github.com/openai/codex/issues/60281)).
- **Sandbox policy not respected**: macOS Local Work ignoring network settings ([#62967](https://github.com/openai/codex/issues/62967)) and Windows elevation/UAC prompt churn ([#54441](https://github.com/openai/codex/issues/54441)) undermine trust in sandbox controls.
- **Opaque safety-check blocking**: Multiple reports of cybersecurity filters halting legitimate work without identifying the offending action ([#64238](https://github.com/openai/codex/issues/64238), [#37161](https://github.com/openai/codex/issues/37161)).
- **Quota/rate-limit inconsistency**: Users report the same account getting different weekly windows or `usage_limit_exceeded` depending on host/network path, plus faster-than-expected quota drain on newer models ([#64178](https://github.com/openai/codex/issues/64178), [#64434](https://github.com/openai/codex/issues/64434), [#63630](https://github.com/openai/codex/issues/63630)).
- **Long-lived unresolved bugs**: TUI palette caching ([#45163](https://github.com/openai/codex/issues/45163)) and the 50-image conversation limit lockout ([#31820](https://github.com/openai/codex/issues/31820)) remain open for 2–5 months, signaling triage backlog.
- **Remote/multi-device state divergence**: Desktop, iOS, and Android Remote disagree on project grouping and ordering, and iPad leaks raw project IDs ([#47963](https://github.com/openai/codex/issues/47963), [#63632](https://github.com/openai/codex/issues/63632)).
- **Tool-call protocol fragility**: An app-injected browser-state `function_call_output` missing `call_id` permanently bricks a thread ([#63914](https://github.com/openai/codex/issues/63914)).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-11-30

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but issue activity remains intense (50 issues updated). The dominant theme continues to be **agent reliability**: subagent turn-limit handling, context overflow from overly broad searches, and silent success reporting on failed shell commands are the most active threads. A cluster of fresh MCP/shell bug reports (#30542–#30546) filed today signals growing scrutiny of the headless `stream-json` pipeline.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#17448 — Agent repeatedly runs broad searches causing context overflow](https://github.com/google-gemini/gemini-cli/issues/17448)** (38 comments) — The most-discussed open issue. A single `SearchText` on `./` can pull in thousands of matches from logs and build artifacts, blowing the context window. High community engagement reflects how frequently this breaks real repo-wide workflows.

2. **[#22323 — Subagent recovery after MAX_TURNS reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)** (14 comments, 👍2) — p1 correctness bug: `codebase_investigator` claims `status: "success"` / `Termination Reason: "GOAL"` despite hitting the turn cap with no analysis. Dangerous for trust in automated agent pipelines.

3. **[#19873 — Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873)** (9 comments) — Maintainer-driven proposal to lean into Gemini 3's native bash affinity (`grep`/`sed`/`awk` chaining) while preserving security via sandboxing. A foundational design direction.

4. **[#21409 — Generalist agent hangs indefinitely](https://github.com/google-gemini/gemini-cli/issues/21409)** (8 comments, 👍8) — Highest-reaction issue in this batch. Simple tasks like folder creation hang for up to an hour when deferred to the generalist agent; disabling subagent deferral is the current workaround.

5. **[#22745 — Assess impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)** (7 comments) — EPIC tracking whether AST-awareness reduces misaligned reads and token noise. Complements the slicing/token-frugality work below.

6. **[#21968 — Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)** (7 comments) — Anecdotal but widely echoed: custom skills (`gradle`, `git`) go unused unless explicitly invoked. Directly undermines the value of the skills system.

7. **[#22232 — Browser agent: automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232)** (6 comments) — `BrowserManager.ts` fails fast on locked profiles (common with `sessionMode: 'persistent'`), leaving orphaned processes. Users want graceful takeover instead.

8. **[#22267 — Browser Agent ignores settings.json overrides (e.g. maxTurns)](https://github.com/google-gemini/gemini-cli/issues/22267)** (5 comments) — `AgentRegistry` merges settings correctly at init, but the browser agent discards them at runtime. Config-trust issue.

9. **[#20079 — Symlinked agent files not recognized](https://github.com/google-gemini/gemini-cli/issues/20079)** (5 comments) — `~/.gemini/agents/*.md` symlinks silently fail `isFile()`. Small bug, but a blocker for dotfile-management workflows — a fix PR (#30538) landed today.

10. **[#24246 — 400 error with >128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)** (3 comments) — Reported threshold discrepancy (>128 vs >400 tools) causes hard API failures; needs smarter tool scoping.

Also notable: **[#21983 — browser subagent fails on Wayland](https://github.com/google-gemini/gemini-cli/issues/21983)** (p1, Linux users), and **[#22186 — get-shit-done output hook crashes CLI](https://github.com/google-gemini/gemini-cli/issues/22186)** during summary printing.

## 4. Key PR Progress

1. **[#30538 — fix(core): load symlinked .md files as agents](https://github.com/google-gemini/gemini-cli/pull/30538)** — Directly resolves #20079; accepts symlinks when `fs.stat` confirms a regular-file target.

2. **[#30521 — stream-json tool_result error status for failed shell commands](https://github.com/google-gemini/gemini-cli/pull/30521)** — Fixes the family of bugs where non-zero exits report `"status": "success"` in headless mode. Complements today's issues #30542–#30544.

3. **[#30535 — Manual skill activation via /skill-name](https://github.com/google-gemini/gemini-cli/pull/30535)** — Adds `/<skill-name> [task]` slash commands with non-interactive mode support; addresses #21165 and the "skills are never used" complaint (#21968).

4. **[#30516 — Image paste on WSL2 (WSLg clipboard + BMP fallback)](https://github.com/google-gemini/gemini-cli/pull/30516)** — Fixes silent `Alt+V` failure in WSL2 Ubuntu; detects WSLg when `XDG_SESSION_TYPE` is unset.

5. **[#30533 — Cancel media token counts with the turn](https://github.com/google-gemini/gemini-cli/pull/30533)** — Propagates the turn's abort signal to media token-count HTTP requests so cancellation actually stops pre-generation work.

6. **[#30527 — Propagate underlying errors in headless MCP diagnostics](https://github.com/google-gemini/gemini-cli/pull/30527)** — Stops headless runs from suggesting interactive `/mcp list`; surfaces the real underlying error instead.

7. **[#30405 — Handle rejection of fire-and-forget scheduler.schedule()](https://github.com/google-gemini/gemini-cli/pull/30405)** — Unhandled rejection in a2a-server could terminate the whole process and all running tasks; now caught.

8. **[#30401 — Preserve configured MCP timeout during tool refresh](https://github.com/google-gemini/gemini-cli/pull/30401)** — `tools/list_changed` refreshes were discarding the configured timeout; fix retains it.

9. **[#30404 — Only strip trailing .json from checkpoint names](https://github.com/google-gemini/gemini-cli/pull/30404)** — Fixes `/restore` failures for files like `package.json` caused by `String.replace('.json', ...)` mangling.

10. **[#30400 — Skip piped-stdin read before sandbox hop in ACP mode](https://github.com/google-gemini/gemini-cli/pull/30400)** — `gemini --acp` with sandbox enabled hangs on `initialize`; this unblocks ACP clients.

Also worth watching: **[#30423 — npm-dependencies group bump (69 updates)](https://github.com/google-gemini/gemini-cli/pull/30423)** and the large stale version-bump PR **[#29575](https://github.com/google-gemini/gemini-cli/pull/29575)** from September.

## 5. Hot Discussions

No Discussions data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **AST-aware tooling**: #22745 and #22746 explore AST-based reads/search/mapping (with `tilth`/`glyph` as candidates) to reduce misaligned reads and token noise.
- **Token frugality by design**: #19561 ("Tactful Extraction") proposes a surgical `grep → read` hierarchy to counter the ~36.6k-token baseline per turn.
- **Persistent, file-based task tracking**: #18836 and #21000 push to replace in-context `WriteToDo` with CRUD-on-disk to survive context rot and session boundaries.
- **Proactive subagent/skill usage**: #21968 and #20195 (Local Subagent Sprint 1) target making the model autonomously choose skills and subagents when relevant.
- **Subagent observability**: #22598 requests `/chat share` support for subagent trajectories; #21763 wants `/bug` reports to include subagent context.
- **Parallel/shared-memory subagents**: #18287 (currently blocked) explores shared memory and parallel collaboration.
- **Safer agent behavior**: #22672 asks the agent to avoid destructive commands (`git reset`, `--force`) when safer alternatives exist.
- **Per-workspace policy scoping**: #18397 proposes workspace-level rather than global policy storage.
- **Agent self-awareness**: #21432 wants the model to accurately know its own CLI flags, hotkeys, and self-execution syntax.

## 7. Developer Pain Points

- **Context bloat from naive tool use**: Broad `SearchText` calls (#17448) and firehose file reads (#19561) repeatedly overflow context; users want smarter scoping and surgical extraction.
- **Silent failure / misleading success signals**: Subagents report `GOAL` after hitting MAX_TURNS (#22323), and shell failures/timeouts/signals report `"status": "success"` in stream-json (#30542, #30543, #30544). This erodes trust in headless automation and evals.
- **Agent hangs and stuck interactive prompts**: The generalist agent hangs indefinitely (#21409), and commands like `vite create` deadlock on interactive prompts (#22465).
- **Config that is read but not honored**: Browser Agent ignores `settings.json` (#22267); MCP timeouts were dropped on refresh (PR #30401). Configuration trust is a recurring theme.
- **Workspace hygiene**: The model scatters temporary edit scripts across directories (#23571), complicating clean commits.
- **Platform friction**: Wayland browser-agent failures (#21983), WSL2 image paste (#30516), and symlinked agent files being ignored (#20079).
- **Tool-count limits**: Hard 400 errors above ~128 tools (#24246) with no graceful degradation or automatic scoping.
- **Foundational gaps in the MCP pipeline**: Today's fresh reports (#30545, #30546) show `structuredContent` and `resource.uri`/`mimeType` being dropped in MCP content transformation — a signal that headless/MCP integration is being stress-tested heavily.

---
*Generated from github.com/google-gemini/gemini-cli activity on 2026-11-30. Comment counts and reactions as reported in the source data.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI — Community Digest
**Date:** 2026-11-30 · **Source:** [github.com/github/copilot-cli](https://github.com/github/copilot-cli)

---

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours, but issue triage activity remains very high (47 issues updated). The overwhelming theme is **MCP authentication and lifecycle reliability** — OAuth flows, token refresh, keychain prompts, and server connection churn dominate today's list, with many long-running issues being closed after extended triage.

---

## 2. Releases

*No new releases in the last 24 hours.*

---

## 3. Hot Issues

1. **[#4929 [CLOSED] Process-local auth token stops refreshing; all prompts fail until restart](https://github.com/github/copilot-cli/issues/4929)** — 15 comments, the busiest thread of the day. A long-running process permanently loses auth; `/login` cannot recover it. High severity because it forces a full session restart to restore functionality.

2. **[#3838 [OPEN] Drive MCP OAuth not attached: tools fail with 'missing required authentication credential'](https://github.com/github/copilot-cli/issues/3838)** — 13 comments. OAuth browser flow reports success and cache files are written, yet tool calls go out unauthenticated. A textbook "looks connected but isn't" failure that erodes trust in MCP status indicators.

3. **[#3539 [CLOSED] System/Tools consume 73% of context window (146k/200k)](https://github.com/github/copilot-cli/issues/3539)** — 3 👍, 7 comments. With ~10 MCP servers configured, tool schemas alone trigger auto-compaction on the *first* message. A direct scaling ceiling for power users running many MCP integrations.

4. **[#4847 [CLOSED] Managed-settings refresh breaks IDE MCP reload and disables /allow-all](https://github.com/github/copilot-cli/issues/4847)** — 4 👍. Enterprise policy refresh races with dynamic IDE MCP server reload; failure breaks both the MCP server and the `/allow-all` permission escape hatch.

5. **[#3622 [CLOSED] Copy to clipboard silently fails on Windows](https://github.com/github/copilot-cli/issues/3622)** — 4 👍. A regression from 1.0.48: copy reports success but the clipboard is never updated. Classic silent-failure UX complaint.

6. **[#4795 [CLOSED] Atlassian MCP OAuth fails: callback URL mismatch](https://github.com/github/copilot-cli/issues/4795)** — 9 👍, the highest-reacted issue today. The CLI uses a random callback port against a server expecting the registered port 33418 — a clear interop bug with a concrete fix path.

7. **[#5250 [CLOSED] macOS: Entra-broker MCP servers fail at startup ("sign-in already in progress")](https://github.com/github/copilot-cli/issues/5250)** — Concurrent sign-ins rejected and cached-token rejection not recovered. Impacts enterprise users on macOS connecting to Azure DevOps and WorkIQ MCP endpoints.

8. **[#4582 [CLOSED] MCP OAuth authorize request omits 'scope' for Entra ID](https://github.com/github/copilot-cli/issues/4582)** — Results in `AADSTS900144`. Another enterprise OAuth interop gap, this time in the static-clientId (no DCR) path.

9. **[#4602 [CLOSED] store_memory fails all session; MCP servers stripped — managedSettings fails closed on serverFetchFailed flap](https://github.com/github/copilot-cli/issues/4602)** — A well-documented root-cause analysis linking multiple symptoms to one mechanism: fail-closed policy evaluation when the settings fetch flaps. Valuable triage contribution from the community.

10. **[#4407 [OPEN] Add Chinese (zh-CN) UI localization](https://github.com/github/copilot-cli/issues/4407)** — 12 👍, the top feature request by reaction count in today's set. Signals growing non-English adoption and demand for i18n across the CLI and desktop app.

*Honorable mentions:* [#4850 background subagent hangs indefinitely](https://github.com/github/copilot-cli/issues/4850) · [#4721 JSON-RPC argument corruption in canvas calls](https://github.com/github/copilot-cli/issues/4721) · [#3982 client_credentials-only MCP servers incorrectly forced into auth-code flow](https://github.com/github/copilot-cli/issues/3982)

---

## 4. Key PR Progress

*No pull requests were updated in the last 24 hours.*

---

## 5. Hot Discussions

*No discussion data was provided for this period.*

---

## 6. Feature Request Trends

Distilled from the updated issue set:

- **MCP OAuth interoperability** — Support for the full matrix of OAuth configurations: issuer URLs with path components ([#4662](https://github.com/github/copilot-cli/issues/4662)), correct `scope` emission for Entra ID ([#4582](https://github.com/github/copilot-cli/issues/4582)), `client_credentials`-only grant types ([#3982](https://github.com/github/copilot-cli/issues/3982)), and stable/registered callback ports ([#4795](https://github.com/github/copilot-cli/issues/4795)).
- **Context budget control** — Users want configurable tool-schema budgets, lazy MCP tool loading, and visibility into what consumes the context window ([#3539](https://github.com/github/copilot-cli/issues/3539), [#3542](https://github.com/github/copilot-cli/issues/3542)).
- **Localization / i18n** — Explicit request for zh-CN UI support, with strong community support ([#4407](https://github.com/github/copilot-cli/issues/4407)).
- **Bounded startup and recovery budgets** — Cap MCP connection time so a single unresponsive server cannot block session creation for minutes ([#4678](https://github.com/github/copilot-cli/issues/4678)).
- **Multimodal tooling** — Ensure image pixels from `view` and Playwright screenshots actually reach the model ([#5405](https://github.com/github/copilot-cli/issues/5405)).

---

## 7. Developer Pain Points

1. **MCP authentication is the dominant failure surface.** Token refresh races ([#4472](https://github.com/github/copilot-cli/issues/4472)), stale process-local tokens ([#4929](https://github.com/github/copilot-cli/issues/4929)), OAuth cache/HITL mismatches ([#3838](https://github.com/github/copilot-cli/issues/3838), [#4086](https://github.com/github/copilot-cli/issues/4086)), and macOS keychain prompt loops ([#5434](https://github.com/github/copilot-cli/issues/5434)) account for the majority of high-engagement issues.

2. **MCP server lifecycle is fragile.** Servers silently never connect, vanish mid-session, or churn on reload ([#4598](https://github.com/github/copilot-cli/issues/4598), [#5091](https://github.com/github/copilot-cli/issues/5091), [#4636](https://github.com/github/copilot-cli/issues/4636), [#4772](https://github.com/github/copilot-cli/issues/4772)). `/clear` and `/restart` can leave MCP tools broken until an explicit `/mcp reload`.

3. **Silent failures and freezes undermine trust.** Clipboard copies that don't copy ([#3622](https://github.com/github/copilot-cli/issues/3622)), terminal freezes on stdio MCP crashes ([#3067](https://github.com/github/copilot-cli/issues/3067)), and unresponsive terminals that ignore Ctrl+C force users into hard kills.

4. **Enterprise policy interactions are brittle.** Managed-settings refresh races ([#4847](https://github.com/github/copilot-cli/issues/4847)), fail-closed server-fetch flapping ([#4602](https://github.com/github/copilot-cli/issues/4602)), and allowlist resolution ordering ([#4957](https://github.com/github/copilot-cli/issues/4957)) create hard-to-diagnose lockdowns.

5. **State consistency across UI surfaces.** MCP settings showing "connected" while tools are unavailable ([#4086](https://github.com/github/copilot-cli/issues/4086), [#5208](https://github.com/github/copilot-cli/issues/5208)) is a recurring source of confusion and support burden.

6. **Environmental portability gaps.** glibc version requirements ([#3296](https://github.com/github/copilot-cli/issues/3296)) and Windows terminal rendering regressions during auth flows ([#5234](https://github.com/github/copilot-cli/issues/5234)) continue to generate reports.

---

*Generated from GitHub issue activity on 2026-11-29/30. Note: Items marked [CLOSED] on this date may reflect triage housekeeping (e.g., `more-info-needed` auto-close) rather than confirmed fixes — verify resolution status in the linked threads.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-11-30

## 1. Today's Highlights

OpenCode shipped **v2.4.3** with a new **Automations** desktop panel for viewing and managing scheduled/event-driven automations across servers. The tracker remains dominated by the long-running **free tier megathread (#59387, 425 comments)**, while platform-specific bugs in the V2 web/desktop clients, MCP connection handling, and Windows test/runtime paths saw heavy activity. Contributors also landed a wave of exhaustive-dispatch refactors in core, tightening error handling and session projection.

## 2. Releases

### v2.4.3
- **Automations in Desktop** — A new sidebar/Home entry lets you view scheduled and event-driven automations across your servers, inspect which session each wakes, and pause/resume/delete them.
  - PRs: [#66393](https://github.com/anomalyco/opencode/pull/66393), [#66899](https://github.com/anomalyco/opencode/pull/66899)

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues megathread (425 comments, 👍32)** — The central triage thread for "Free usage exceeded," reset failures, and Desktop version blocks. Highest-traffic issue on the tracker; ongoing community frustration and shared diagnostics.
2. **[#29838](https://github.com/anomalyco/opencode/issues/29838) — Most APIs not working (closed, 9 comments)** — Multi-provider failure on v1.15.12/Arch Linux; closed after investigation into auth/network/config layers.
3. **[#54847](https://github.com/anomalyco/opencode/issues/54847) — Create folder from "Open project" picker (👍5)** — Long-requested UX improvement; paired with an open PR (#66991). Community interest is clear after re-filing following auto-close.
4. **[#63156](https://github.com/anomalyco/opencode/issues/63156) — Firefox Zen: modals vanish on hover (👍5)** — Web client rendering bug in Zen browser affecting Settings > Server interactions; reproducible visual regression.
5. **[#49644](https://github.com/anomalyco/opencode/issues/49644) — Long auth dialogs push Approve/Accept off-screen (closed)** — Serious approval-flow blocker when commands are very long; resolved.
6. **[#56250](https://github.com/anomalyco/opencode/issues/56250) — Step-capped agents fail with assistant prefill 400** — Reproduced; provider-specific failure (GitLab Duo/Anthropic) that breaks multi-step agent flows.
7. **[#66706](https://github.com/anomalyco/opencode/issues/66706) — mcp_skills drops server instructions (closed)** — Experimental flag causes instructions loss once a server offers one skill; meaningful for teams relying on MCP context.
8. **[#67182](https://github.com/anomalyco/opencode/issues/67182) — MCP remote 401 due to codemode query param** — `dialUrl` rewriting breaks auth-free servers; no retry on bare URL. High-impact for MCP remote users.
9. **[#67233](https://github.com/anomalyco/opencode/issues/67233) — Go/deepseek-v4.1-flash 20–65s header latency** — Follow-up to #66987/#63966 with client-side telemetry splitting the gap. Critical for Go inference users on Windows.
10. **[#67234](https://github.com/anomalyco/opencode/issues/67234) — Web refresh leaves app disconnected when update ready** — Self-hosted servers show "Can't reach this server" + "Update ready" simultaneously; fix PR #67235 already open.

## 4. Key PR Progress

1. **[#65261](https://github.com/anomalyco/opencode/pull/65261) — feat(core): agent widgets** — PsychoScript templates + JSON data rendered natively per client; enables interactive agent UI.
2. **[#67235](https://github.com/anomalyco/opencode/pull/67235) — fix(app): reload from server on refresh when update is ready** — Closes #67234; restores connections on manual refresh.
3. **[#67221](https://github.com/anomalyco/opencode/pull/67221) — feat(core): configurable codemode agent/llm limits** — `experimental.codemode_agent_limits` lets workspaces tune concurrency caps (defaults 16/100 agent, 32/500 llm).
4. **[#66991](https://github.com/anomalyco/opencode/pull/66991) — feat(app): New folder action in directory picker** — Closes #54847; draft pending maintainer sign-off on endpoint approach.
5. **[#65009](https://github.com/anomalyco/opencode/pull/65009) — fix(core): preserve session recency on permission sync** — Prevents idle sessions jumping to top of list on attach/detach writes.
6. **[#67230](https://github.com/anomalyco/opencode/pull/67230) — fix(core): home_memory deadlock, watermark retry, session bloat, truncation** — Four bugs fixed in `HomeMemoryPlugin` without changing workspace layout.
7. **[#67231](https://github.com/anomalyco/opencode/pull/67231) — test(core): fix Windows host path/shell assumptions** — Supersedes #67196/#67219/#67229; unblocks `unit (windows)` CI.
8. **[#67237](https://github.com/anomalyco/opencode/pull/67237) — feat(desktop): tear tab out into new window** — Drag-to-detach conversation windows; related to #58985.
9. **[#67111](https://github.com/anomalyco/opencode/pull/67111) — feat(core): recoverable machine links, opt-in relays** — Hardens experimental machine protocol; peer control timeouts and relay opt-in.
10. **[#67228](https://github.com/anomalyco/opencode/pull/67228) — feat(app): decision inbox in Inbox sidebar** — New queue for agent-required decisions; experimental, requested internally.

*Refactor series:* [#67095](https://github.com/anomalyco/opencode/pull/67095) (automation dispatch), [#67088](https://github.com/anomalyco/opencode/pull/67088) (AI error mapping), [#67090](https://github.com/anomalyco/opencode/pull/67090) (session projection), [#67093](https://github.com/anomalyco/opencode/pull/67093) (inbox decode) — all make core switches exhaustive with `assertNever` guards.

## 5. Hot Discussions

No Discussion data was provided in the source. Section omitted.

## 6. Feature Request Trends

- **Project/picker UX**: folder creation in "Open project" picker (#54847, PR #66991).
- **MCP event subscriptions for plugins**: extend core's `Mcp.Service` subscribe/unsubscribe to plugin APIs (#67149).
- **Model/provider discoverability**: prioritize providers in `/model` and `/connect` from detected env vars, with direct env-var use (#67207).
- **Compaction summary improvements**: add Limits section with current/old values and error→fix lines (#67134).
- **Desktop worktree control**: per-session detached-HEAD worktree needs a disable switch; agent commits currently land ref-less (#65784).
- **VSCode standalone mode setting**: avoid startup failures when a server is already running (#67218).
- **Configurability**: codemode limits (PR #67221) and machine-link/relay opt-in (PR #67111) reflect a broader "make experimental behavior tunable" theme.

## 7. Developer Pain Points

- **Free tier reliability**: resets not happening, "Go" upsell blocks, and Desktop version gating — concentrated in #59387 with 425 comments.
- **MCP fragility**: 401s from codemode query rewriting (#67182), ignored `Retry-After` on 429 (#52854), dropped instructions with `mcp_skills` (#66706), and minified `undefined is not a function` errors instead of real tool errors (#67220, #67222).
- **Cross-platform breakage on Windows**: TUI hangs from `cmd.exe` (#67191), Go header latency (#67233), and repeated `unit (windows)` CI failures requiring multiple fix PRs (#67229, #67231, #67232, #67238).
- **Client inconsistency**: tool-result `metadata.diagnostics` renders in TUI but dropped in web (#57180); find misses content beyond mounted window (#67189); desktop Sessions sidebar omits server-listed sessions (#67178).
- **Reasoning/text classification bugs**: replies hidden in `reasoning` and CoT fragments leaking into `text` for opencode-go/deepseek-v4.1-flash (#54861).
- **Agent restriction leaks**: plan/explore modes still change files via MCP, plugins, and Code Mode (#67049) — a security-relevant concern for `--standalone` runs.

---
*Generated from github.com/anomalyco/opencode data for 2026-11-30.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-11-30

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker was highly active with 24 updated issues and 6 PRs. The dominant themes were **terminal/TUI correctness** (ANSI paste corruption, split mouse reports, resize relayout), **provider/compaction reliability** (structured failure metadata, compaction undercounting tokens, macOS sleep hangs), and **extensibility gaps** (VCS providers, transcript scrolling, MCP tool guards). A wave of `[untriaged]` issues from 2026-11-29/30 was triaged and closed quickly, suggesting maintainers are actively clearing the queue.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **[#11071 — ai: preserve structured provider failure metadata through AssistantMessage](https://github.com/earendil-works/pi/issues/11071)** (OPEN, 9 comments)
   Proposes a typed contract for HTTP status, provider error codes, and explicit retryability on terminal error events. Matters because downstream consumers (e.g., Cherry Studio Mobile) need to distinguish retryable vs. fatal failures without string-parsing. Highest comment count of the day signals strong interest.

2. **[#11383 — Pasted ANSI leaves escape-sequence corpses; unterminated bracketed paste wedges editor](https://github.com/earendil-works/pi/issues/11383)** (OPEN, 7 comments, 👍1)
   `handlePaste()` in `pi-tui` 1.4.0 lets escape bodies leak into the prompt, and a broken bracketed paste can lock the editor entirely (Ctrl+C dead). A serious UX regression for anyone pasting terminal output.

3. **[#9448 — `pi auth check` cannot see providers from extensions](https://github.com/earendil-works/pi/issues/9448)** (OPEN, 6 comments, 👍1)
   Extension-registered providers are invisible to `auth check`, breaking the documented scriptable gating path. Blocks non-interactive CI/review pipelines that wrap Pi.

4. **[#11172 — Split mouse report leaves its tail in the prompt](https://github.com/earendil-works/pi/issues/11172)** (OPEN, 5 comments)
   Escape timeout flushes half a sequence and the editor types the remainder. Related to #11383 — both point at `StdinBuffer`/escape-timeout handling as a fragile area.

5. **[#5366 — Support delete branches in session tree](https://github.com/earendil-works/pi/issues/5366)** (CLOSED, 4 comments, 👍2)
   Long-standing request for `shift-d` to delete branches in `/tree`. Closed today; the 👍2 shows real demand for session-tree housekeeping.

6. **[#12572 — Compaction fails permanently when char-based token estimate undercounts](https://github.com/earendil-works/pi/issues/12572)** (OPEN, 3 comments)
   With `deepseek-flash` (1M context, 384k maxTokens) and a CJK transcript, auto-compaction fires at ~984k and then fails hard with a 400. Once it fails, it's permanently broken for the session — a data-loss-adjacent reliability bug.

7. **[#12181 — `pi-durable`: host restart mid-answer can leave a progress delta that makes the LiveDoc permanently unreadable](https://github.com/earendil-works/pi/issues/12181)** (OPEN, 2 comments)
   Durable Object SQLite storage + Cloudflare Workers. A crash mid-stream corrupts the LiveDoc irrecoverably — high-severity for anyone running Durable in production.

8. **[#12672 — Requests hang for hours after macOS sleep because `httpIdleTimeoutMs` never fires](https://github.com/earendil-works/pi/issues/12672)** (CLOSED)
   undici fast timers don't advance during sleep, so a 5-min idle timeout never triggers and the request hangs until OS-level `ETIMEDOUT` 1.5–2.5h later. Retries then hit expired prompt caches. Closed same day — good triage velocity.

9. **[#12667 — `pi auth print-api-key --model` says "Model not found" when key comes from env var or models.json](https://github.com/earendil-works/pi/issues/12667)** (CLOSED)
   `credential-print.ts:46` only reads `auth.json`, so env-var and `models.json` credentials silently fail even though `--list-models` and `--provider` work. Inconsistent credential resolution.

10. **[#12664 — Reuse cached prompt prefix during compaction summarization](https://github.com/earendil-works/pi/issues/12664)** (CLOSED)
    Compaction currently builds a cold summarization request, discarding the session's cached prefix (system prompt, tools, sessionId). Retaining it would cut cost and latency on every compaction.

---

## 4. Key PR Progress

1. **[#12673 — fix(codemode): let scripts shadow tools and console like other globals](https://github.com/earendil-works/pi/pull/12673)** (CLOSED)
   Codemode scripts run as `(async (tools, console) => {...})`, so top-level `const tools` is a SyntaxError. Aligns codemode with documented global-shadowing behavior.

2. **[#5190 — coding-agent: make VCS detection extensible via `VcsProvider`](https://github.com/earendil-works/pi/pull/5190)** (CLOSED)
   Adds `VcsProvider` interface plus `registerVcsProvider`/`unregisterVcsProvider` on `ExtensionUIContext`, with optional `detectAsync`. Enables non-git VCS (e.g., `jj`) support. Renames `getGitBr…` accordingly.

3. **[#12662 — fix(coding-agent): keep transcript's tool order when a tool registers late](https://github.com/earendil-works/pi/pull/12662)** (CLOSED)
   Fixes #12547: `/reload` or resume could reorder the system prompt's tool list when an extension registers a tool late (e.g., in `session_start` after an await). `_applyToolLoadout` now preserves original order.

4. **[#12659 — fix(codemode): guard non-array `promptGuidelines`](https://github.com/earendil-works/pi/pull/12659)** (CLOSED)
   Fixes `guidelines.flatMap is not a function` when an MCP or extension tool supplies a non-array `promptGuidelines`. Normalizes with `Array.isArray(...)` in `createCodemodeExtension`.

5. **[#12657 — Add Google AI Pro support to `google-ai-plan` provider](https://github.com/earendil-works/pi/pull/12657)** (CLOSED)
   Follow-up to #12614, extending sign-in from Ultra-only to both **Google AI Pro** and **Ultra**. Renames labels and updates eligibility/kill-switch/plan-error messaging.

6. **[#12614 — Google AI plan](https://github.com/earendil-works/pi/pull/12614)** (OPEN)
   The original Google AI plan integration PR; still open, with #12657 as its follow-up. Worth watching for provider parity.

7. **[#12662 (context) — #12547 root cause](https://github.com/earendil-works/pi/issues/12547)**
   Late tool registration reordering the system prompt is a subtle prompt-cache invalidation vector; the fix is small but high-impact for cache hit rates.

8. **[#12659 (context) — #12660](https://github.com/earendil-works/pi/issues/12660)**
   The bug report that motivated the guard: MCP servers with non-array `promptGuidelines` crash codemode. Good example of community-reported → same-day fix.

9. **[#5190 (context) — VCS extensibility](https://github.com/earendil-works/pi/pull/5190)**
   Opens the door to `jj`, `hg`, and custom VCS integrations without patching core — a meaningful extension-API expansion.

10. **[#12673 (context) — codemode parameter shadowing](https://github.com/earendil-works/pi/pull/12673)**
    Small but symbolic: codemode's function-parameter injection was the only place where documented global shadowing didn't work.

---

## 5. Hot Discussions

**Show and tell**

- **[#12666 — TokenyTab: AI-native Chrome New Tab workbench powered by pi-ai & pi-agent-core](https://github.com/earendil-works/pi/discussions/12666)** (👍1)
  MIT-licensed, local-first Chrome/Edge extension turning the New Tab page and Side Panel (`Alt+K`) into an AI workbench. Notable as a real-world consumer of both `pi-ai` and `pi-agent-core` outside the TUI.

- **[#12665 — Pi-slate: benchmarked, natively built TUI for Pi Coding Agent](https://github.com/earendil-works/pi/discussions/12665)** (👍1)
  Minimal TUI with Kitty Graphics and personal statistics, benchmarked against the default. Shows the community building alternative frontends on top of the Pi coding agent.

**Ideas / Q&A** — none explicitly categorized today; the two discussions above are both Show-and-tell.

---

## 6. Feature Request Trends

- **Extension API surface expansion**: transcript scrolling / "scroll to entry" for bookmarks ([#12671](https://github.com/earendil-works/pi/issues/12671)), VCS provider registration ([#5190](https://github.com/earendil-works/pi/pull/5190)), file/network isolation controls for Gondolin ([#12669](https://github.com/earendil-works/pi/issues/12669)), Postgres backend for Chord's store ([#12507](https://github.com/earendil-works/pi/issues/12507)).
- **Provider parity & configuration**: Google AI Pro/Ultra support ([#12614](https://github.com/earendil-works/pi/pull/12614), [#12657](https://github.com/earendil-works/pi/pull/12657)), mid-conversation system messages for `deepseek-flash` ([#12658](https://github.com/earendil-works/pi/issues/12658)), structured provider failure metadata ([#11071](https://github.com/earendil-works/pi/issues/11071)).
- **Session-tree management**: delete branches ([#5366](https://github.com/earendil-works/pi/issues/5366)), safe `setModel` across navigation ([#11103](https://github.com/earendil-works/pi/issues/11103)).
- **Performance**: fast-path HStack compositing in `paintBox`/`sliceWithWidth` (~5x faster renders, [#12668](https://github.com/earendil-works/pi/issues/12668)); cached-prefix reuse during compaction ([#12664](https://github.com/earendil-works/pi/issues/12664)).
- **Docs**: clearer `allowed-tools` formatting for skills ([#12675](https://github.com/earendil-works/pi/issues/12675)).

---

## 7. Developer Pain Points

- **Terminal input handling is fragile**: ANSI escapes leaking into the prompt ([#11383](https://github.com/earendil-works/pi/issues/11383)), split mouse reports ([#11172](https://github.com/earendil-works/pi/issues/11172)), and no relayout on window resize ([#12670](https://github.com/earendil-works/pi/issues/12670)) all point at `StdinBuffer`/escape-timeout and layout code needing hardening.
- **Compaction is a reliability cliff**: char-based token undercounting ([#12572](https://github.com/earendil-works/pi/issues/12572)) and cold summarization requests ([#12664](https://github.com/earendil-works/pi/issues/12664)) make long sessions expensive and sometimes permanently broken.
- **Credential resolution is inconsistent**: `auth check` misses extension providers ([#9448](https://github.com/earendil-works/pi/issues/9448)); `print-api-key` ignores env vars and `models.json` ([#12667](https://github.com/earendil-works/pi/issues/12667)).
- **Timeout semantics don't survive OS sleep**: `httpIdleTimeoutMs` never fires after macOS sleep ([#12672](https://github.com/earendil-works/pi/issues/12672)), turning a 5-minute timeout into a 2-hour hang.
- **Durability gaps in `pi-durable`**: crash mid-answer can permanently corrupt LiveDoc ([#12181](https://github.com/earendil-works/pi/issues/12181)).
- **Extension authoring friction**: contributor approval gate auto-closed tested PRs ([#12521](https://github.com/earendil-works/pi/issues/12521)); late tool registration reorders prompts ([#12662](https://github.com/earendil-works/pi/pull/12662)); non-array `promptGuidelines` crashes codemode ([#12660](https://github.com/earendil-works/pi/issues/12660)).
- **Rendering polish**: quoted list items render first line in a different color ([#12663](https://github.com/earendil-works/pi/issues/12663)) — cosmetic but a visible quality signal.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-11-30

## 1. Today's Highlights

Qwen Code shipped **v0.29.1** (with the TypeScript SDK bumping to v0.1.41 and a matching Desktop release), while the biggest architectural story is the **Hosted Harness "work pull" scheduler** landing via PR #18592 and immediately spawning follow-up hardening work in #18618. The Managed Agent server remains the dominant source of P1 bugs, with a cluster of External Workspace provisioning/turn-settlement failures (#18606, #18631, #18648) filed by the same reporter within 48 hours, plus a new MCP security concern (#18667) about reconnect-path guard bypass.

---

## 2. Releases

**CLI v0.29.1** ([release](https://github.com/QwenLM/qwen-code/releases))
- Bundles the same docs/design changes as the nightly (`verify-pr` adversarial & guard gates marked merged, zh-CN wording aligned).

**SDK TypeScript v0.1.41** ([release](https://github.com/QwenLM/qwen-code/releases))
- Bundles CLI 0.29.1 built from the same branch/ref as the SDK.

**Desktop v0.29.1** ([release](https://github.com/QwenLM/qwen-code/releases))
- Release notes still only reference the merged design docs; no distinct desktop-only changes called out.

**Nightly v0.29.0-nightly.20261129.d038c00f** — docs-only delta (PR #18591 by @wenshao).

> Note: Release notes for v0.29.1 are essentially empty aside from the template marker. If you rely on changelogs for upgrade decisions, this is a low-signal release window.

---

## 3. Hot Issues

1. **[#18342 — Main CI failed: E2E Tests — no test identified](https://github.com/QwenLM/qwen-code/issues/18342)** (CLOSED, 97 comments)
   The highest-traffic issue of the period. Auto-filed by `github-actions[bot]`, but the bot itself flags it as *provisional* — main advanced past the reported head. Still, 97 comments shows how noisy the CI-failure bot has become and how much human triage it consumes.

2. **[#18258 — Managed Agent gate: HostedMonitorRunFaultGatesIT fg8c failures](https://github.com/QwenLM/qwen-code/issues/18258)** (OPEN, 64 comments)
   A long-running, still-open Managed Agent fault-gate failure. The `fg8c` test name (`ProcessCrashesNeverDuplicateOrFabricateOnMySql`) is a strong signal that MySQL-backed fault-injection is the flakiest part of the managed stack.

3. **[#18606 — External Workspace deletion cannot settle an unfinished first provisioning](https://github.com/QwenLM/qwen-code/issues/18606)** (OPEN, P1, 14 comments)
   Reproduced against a specific commit. A DELETE during an in-flight first `provisionRequestId` leaves a Session in limbo. This is a correctness bug in the external-workspace state machine, not a cosmetic one.

4. **[#18631 — External Workspace first file turns stall and lose the Harness attachment](https://github.com/QwenLM/qwen-code/issues/18631)** (OPEN, P1, 13 comments)
   Two first-turn Sessions never settle; one stops after `turn.started`, the other completes `glob` but never reaches `write_file`. Combined with #18606, this points to a systemic issue in the external-workspace turn lifecycle.

5. **[#18514 — proposal: Enable pull scheduling for Hosted Harness](https://github.com/QwenLM/qwen-code/issues/18514)** (OPEN, P2, 10 comments)
   The design proposal behind #18592. Switches Harness from round-robin placement to authenticated outbound long-poll claiming. This is the most consequential architecture change in the window.

6. **[#17854 — AUTO mode: server-level MCP trust bypasses the LLM classifier](https://github.com/QwenLM/qwen-code/issues/17854)** (OPEN, P1, security, 4 comments)
   Structural (not dynamic) finding: trusted MCP servers' *newly added* tools skip AUTO-mode review entirely. Low comment count but high severity — this is a security-boundary issue, not a feature gap.

7. **[#18667 — MCP App tools bypass the executor-boundary invocation guard on reconnect](https://github.com/QwenLM/qwen-code/issues/18667)** (OPEN, P3, security, 4 comments)
   Claims the documented "repair and never replay" invariant is declared but not enforced on the App-tool reconnect path. Pairs with #17854 as a second MCP security gap in the same window.

8. **[#18651 — Subagent worktree cleanup deletes gitignored deliverables](https://github.com/QwenLM/qwen-code/issues/18651)** (OPEN, P2, 5 comments)
   A foreground subagent produces `reports/result.csv`, reports success, and the worktree + branch are gone. Data-loss-adjacent and already has a candidate fix in PR #18652.

9. **[#18562 — `/advisor` model picker corrupts `advisorModel` in settings.json](https://github.com/QwenLM/qwen-code/issues/18562)** (OPEN, 5 comments)
   Writes `"openai:<model>\u0000https://..."` — a literal null byte plus URL — into config. Clean, reproducible, breaks advisor init. Classic serializer bug.

10. **[#17332 — Auto mode: multiple parallel approvals render only one dialog](https://github.com/QwenLM/qwen-code/issues/17332)** (OPEN, P1, 4 comments)
    Parallel approval batch → only one dialog renders, the rest orphan and freeze the batch. Long-lived (created 11-15) and still P1, which suggests the multi-agent approval path is under-tested.

---

## 4. Key PR Progress

1. **[#18592 / #18618 — Hosted Harness work-pull (merged) + follow-ups](https://github.com/QwenLM/qwen-code/pull/18592)**
   The P1.1 slice of #18514: Harness instances claim released Sessions over a work poll instead of round-robin, with hardened polling and an opt-in (default off) setting. #18618 collects four deferred review items — notably head-of-line blocking on an unloadable oldest candidate, which the author says should land before work pull is enabled anywhere.

2. **[#18703 — feat(web-shell): make the streaming status line honest and actionable](https://github.com/QwenLM/qwen-code/pull/18703)**
   Marks the live token counter as an estimate (`~268 tokens`) with a hover explanation, and turns the cancel caption into a real stop button. Small but a good example of UI honesty fixes.

3. **[#18702 — feat(web-shell): execute `/pr` directly without queueing](https://github.com/QwenLM/qwen-code/pull/18702)**
   Lets `/pr` run immediately in main chat and split/side-task panes even while a turn or Goal is active.

4. **[#18529 — feat(web-shell): add model defaults to settings](https://github.com/QwenLM/qwen-code/pull/18529)**
   Per-model thinking/effort/context-window defaults with User vs Workspace scope, provenance display, and per-field reset-to-inherit. The daemon applies saved defaults to tasks.

5. **[#18704 — fix(permissions): include AGENTS.md in Auto Mode project intent](https://github.com/QwenLM/qwen-code/pull/18704)**
   Makes the Auto Mode classifier read `AGENTS.md` when judging routine in-project actions, while still requiring scrutiny for network/credential/system changes. Directly relevant to the approver-strictness complaints in #18634.

6. **[#18526 — feat(extensions): single-store multi-version workspace extensions](https://github.com/QwenLM/qwen-code/pull/18526)**
   Different workspaces can install/run different versions of the same-named extension, sharing one user-local store with version reuse.

7. **[#18652 — fix(core): preserve ignored reports in subagent worktrees](https://github.com/QwenLM/qwen-code/pull/18652)**
   Before removing an isolated Agent/Workflow worktree, checks for ignored deliverables (including inside submodules) and keeps the checkout + branch. Directly addresses #18651.

8. **[#18698 — feat(verify-pr): Web Shell iOS browser boundaries + path-gated WebKit](https://github.com/QwenLM/qwen-code/pull/18698)**
   Extends the sandboxed PR-verification skill to state explicit verification boundaries so lower layers aren't over-credited as real iOS Safari coverage.

9. **[#18686 — fix(ci): isolate /tmp inside review scratch via bwrap](https://github.com/QwenLM/qwen-code/pull/18686)**
   Uses bubblewrap to isolate `/tmp` per job inside the NVMe scratch dir on self-hosted ECS runners, plus permission-repair hardening.

10. **[#12958 — fix(core): remove hard-coded temperatures from internal model requests](https://github.com/QwenLM/qwen-code/pull/12958)**
    Long-lived (created 09-28) but still open and relevant: modern providers reject/deprecate `temperature` on reasoning-effort calls. Worth watching as a compatibility fix for GPT-6-class endpoints.

---

## 5. Hot Discussions

No GitHub Discussions data was provided for this window, so this section is omitted.

---

## 6. Feature Request Trends

Distilled from the issue set:

- **Pull-based / scalable scheduling for Managed Agent** — #18514 (proposal) and its slices (#18592, #18618). The community wants Harness capacity to be advertised and claimed, not round-robin'd.
- **Custom-provider context budgeting** — #12886: a documented way to trim initial tool/system payload for a 32K-context OpenAI-compatible provider, or a preflight "won't fit" message.
- **Keyword search over conversation history** — #6824: still open since July, requested for both CLI and VSCode.
- **Richer Web Shell UI** — #14019 (intelligent UI with stateful interactions), #18645 (touch-friendly sidebar follow-ups), #18666 (history draft tags).
- **Extension ecosystem maturity** — #14540 (submission guidance for five third-party media extensions) and #18526 (multi-version workspace installs) both point at the extension store needing governance and versioning.
- **Platform/packaging clarity** — #18601 asks whether Node 26 is supported given Arch's LTS pin and `engines: >=22`.

---

## 7. Developer Pain Points

- **Managed Agent / External Workspace lifecycle is fragile.** #18606, #18631, #18648 all describe Sessions that fail to settle during or shortly after first provisioning. The same reporter filed all three within 48h — this is one person systematically stress-testing the state machine and finding it wanting.
- **CI signal quality is poor.** #18342 (97 comments), #18252, #18287, #18380 are all bot-filed CI failures, several self-flagged as *provisional*. Issue #17085 (stale ECS runner fleet, `qwen update` failed, target 0.27.3) shows the self-hosted fleet itself drifts. #18408 adds a cancelled nightly CodeQL scan.
- **MCP trust and reconnect semantics need enforcement, not documentation.** #17854 and #18667 both allege invariants that are *declared* but not *enforced* — the classifier bypass for new tools on trusted servers, and the invocation guard on the App-tool reconnect path.
- **Config serialization bugs erode trust.** #18562's null-byte-plus-URL corruption of `advisorModel` is the kind of bug that makes users hand-edit JSON and lose confidence in the settings layer.
- **Approval UX is too strict and too broken at once.** #18634 asks how to loosen the approver for routine commands like `grep`/`npm lint`; #17332 shows parallel approvals dropping all but one dialog. Both ends of the same subsystem.
- **Subagent worktree cleanup destroys work.** #18651 (P2) is a data-loss report; the fix in #18652 is already in review, which is a good sign but also indicates the original cleanup logic shipped without this check.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*