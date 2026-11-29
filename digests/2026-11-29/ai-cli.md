# AI CLI Tools Community Digest 2026-11-29

> Generated: 2026-11-29 01:57 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Developer Tools Ecosystem

**Data Snapshot:** 2026-11-29 | **Tools Analyzed:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tool ecosystem is in a consolidation-and-hardening phase. No tool shipped a new release in the 24-hour window, yet all seven repos showed intense issue/PR activity — a signal that vendors are stabilizing v2-generation architectures (OpenCode, Gemini CLI, Copilot CLI 1.0.1xx) rather than racing on new features. Three cross-cutting engineering crises dominate feedback: **prompt-cache/cost regressions** (Codex, Pi, Claude Code, Copilot CLI), **Windows resource leaks and sandbox bypasses** (Claude Code, Codex, Copilot CLI), and **multi-agent/subagent state integrity** (Gemini CLI, Codex, Qwen Code). Meanwhile, the community is pushing every tool from "single-player assistant" toward **team-shared, persistent workspaces** — a directional shift visible in feature requests from Claude Code, Codex, and Qwen Code simultaneously.

---

## 2. Activity Comparison

| Tool | Issues Updated (24h) | PRs Updated (24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 50 | 13 | N/A (not provided) | No release in 24h |
| **OpenAI Codex** | 50 | 6 | ~10 active threads | No release in 24h |
| **Gemini CLI** | 10 hot + many tracked | ~13 (incl. hon. mentions) | N/A | No release in 24h (v0.61.0 referenced) |
| **GitHub Copilot CLI** | 28 | 0 | N/A | No release in 24h (1.0.117 latest) |
| **OpenCode** | Listed: ~14 hot + many | ~15 | N/A | No release in 24h (v2.4.2 ref.) |
| **Pi** | ~10 hot | 4 | 1 active Q&A | No release in 24h |
| **Qwen Code** | 10 hot + 6 CI + 3 hon. | ~13 | N/A | **v0.29.0 stable + preview + nightly + Desktop + TS SDK v0.1.40** |

**Notes:**
- **"N/A"** for Discussions indicates the source dataset did not provide Discussion data, not that the channel is inactive. Copilot CLI and Codex do host Discussions; Claude Code, Gemini CLI, OpenCode, and Qwen Code digests explicitly omitted the section.
- **Qwen Code is the only tool with release activity** — five artifacts ship on one branch line (`release/v0.29.0`), the densest release cadence of the day.
- Issue volume is not directly comparable: repos with mature triage bots (Qwen Code, Gemini CLI) inflate counts via automated CI failure reports, while Claude Code and Codex counts reflect genuine human-filed signal.

---

## 3. Shared Feature Directions

| Cross-Tool Theme | Tools & Specific Needs |
|---|---|
| **Persistent/team-shared workspaces** | Claude Code: Shared Team Memory (#38536), team workspace w/ GitHub sync (#112020). Codex: unified ChatGPT/Work/Codex workspace (#61348), cross-run project ownership (#62436). Qwen Code: Managed Agent Harness resilience across Broker failover. |
| **Prompt-cache / cost primitives** | Codex: stable cache keys (#35300, #21796). Pi: cache-miss from tool reordering (#12547) & reasoning replay (#12642). Claude Code: cache rewrite on every `/resume` (#112264). Copilot CLI: premature compaction at 30–40% window (#5607). |
| **Session/agent state integrity** | Gemini CLI: subagent false-success reporting (#22323), hangs (#21409). Codex: encrypted audit trail (#28058), phantom turns (#64423). Pi: codemode poisoning (#12150). OpenCode: Plan→Build prompt desync (#66939). |
| **Sandbox & permission transparency** | Codex: pre-flight MXC verification (#64076), settings ignored (#62967). OpenCode: safer execution modes (#48411), unenforced `doom_loop` (#59339). Pi: hidden MCP tool re-enabled via `mcp.json` (#12655). Qwen Code: nine permission-bypass paths (#18621). |
| **Cross-platform Windows/macOS reliability** | Claude Code: kernel pool leaks (#94478, #94198). Codex: nonpaged pool leak (#55812), token leak (#63009). Copilot CLI: OneDrive path mangling (#1409), Unicode plugin paths (#5603). OpenCode: macOS LAN privacy (#58080). |
| **Multi-session ergonomics** | Claude Code: `/resume` status (#112876), side sessions (#112254). Copilot CLI: `/add-dir` persistence (#2284, 21👍). OpenCode: session tabs (#61573). Pi: `/reload` tool order stability (#12547). |
| **MCP ecosystem maturity** | Gemini CLI: ACP parity gaps (#30233, #30235), OAuth cache eviction (#30296). Pi: stateless protocol 2026-07-28 (PR #12652), public extension hooks (#12600). OpenCode: MCP 401 diagnostic loop (#67044). Copilot CLI: bulk auth storms (#1997). |

**Strongest convergence:** Cost/cache efficiency and session-state integrity appear in **six of seven** tools — the most universal signal in the dataset.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Multi-surface parity (Desktop/CLI/iOS) + team infra | Multi-agent orchestration & workspace unification | Agent/subagent reliability + native bash safety | Enterprise auth + extension platform | Open v2 rebuild, plugin lifecycle | Lean TUI, extension/MCP depth | Managed Agent / Hosted Harness at scale |
| **Target user** | Teams & cross-device individual devs | Pro/enterprise on ChatGPT ecosystem | Google Cloud + agent-architecture devs | GitHub Enterprise / org-managed | OSS/hobbyist builders, plugin authors | Power users, TUI enthusiasts | Managed multi-tenant embedding hosts |
| **Technical approach** | Model-led (Opus 5.5) with heavy surface sync | Sandbox-hardening batch (copyberry[bot]), Windows-first | AST-aware tooling + OS sandboxing (native bash) | Spec-driven (ACP) + extension RPC surface | SQLite-backed core, blob API, wildcard caching | Stateless MCP protocol, minimal deps | Broker/Harness failover, pull scheduling |
| **Pain signature** | Sync gaps across surfaces; stale-sweep distrust | Multi-agent audit trails; Windows leaks | Subagent hangs; ACP parity | Session-scoped perms; 1.0.11x regressions | v1→v2 flag regressions; free-tier opacity | Prompt-cache fragility; closed extension API | CI flakiness; token-accounting bugs |

**Notable differentiators:**
- **Pi** is the only tool shipping **stateless MCP 2026-07-28** — a deliberate bet on protocol modernization.
- **Gemini CLI** is the only community pursuing **AST-aware code intelligence** (#22745–47) as a foundation, not a patch.
- **Qwen Code** uniquely operates a **Managed Agent / Hosted Harness** architecture — this is the only tool in the set targeting embedding hosts and multi-tenant isolation as a first-class concern.
- **Copilot CLI** is the only tool with **zero PR activity**, suggesting a closed or bot-gated contribution model in this window.
- **Claude Code** and **Codex** are the only tools with **iOS/mobile surfaces** in scope, and both show mobile-specific sync regressions.

---

## 5. Community Momentum & Maturity

**Tier 1 — High-velocity, high-maturity:**
- **Claude Code** — 50 issues + 13 PRs, with a self-correcting community (PR #112436 directly remediating the stale-sweep complaint). The presence of adversarial-but-constructive threads (#87647, 157👍) indicates a mature, deeply engaged user base.
- **OpenAI Codex** — 50 issues, 48–47-comment threads on top items, and a **coordinated bot batch** (`copyberry[bot]` × 5 PRs) showing internal CI/sandbox investment.
- **Qwen Code** — The only tool with a **stacked release train** (stable + preview + nightly + Desktop + SDK). Managed Agent work is being sliced into atomic PRs (#18589 → #18624 → #18626), a hallmark of engineering discipline.

**Tier 2 — Active, iterating rapidly:**
- **Gemini CLI** — Dense PR throughput (~13 in 24h) on ACP fixes and OAuth correctness; the `p1` label cadence on subagent bugs shows active maintainer triage.
- **GitHub Copilot CLI** — 28 issues but **no PRs**; regressions on 1.0.116/1.0.117 suggest the release cadence is outrunning the contribution pipeline.

**Tier 3 — Focused, narrow scope:**
- **Pi** — Low volume (4 PRs, ~10 hot issues) but high signal: every issue is technical and reproducible. Mature maintenance, not rapid iteration.
- **OpenCode** — Extremely active but **v2 migration instability** dominates; the 419-comment free-tier megathread (#59387) is a support-cost red flag.

**Rapid iteration ranking (24h):** Qwen Code > OpenCode ≈ Gemini CLI > Codex ≈ Claude Code > Copilot CLI > Pi.

---

## 6. Trend Signals

**For developers and technical decision-makers:**

1. **Cost predictability is becoming a retention issue, not a polish item.** Prompt-cache fragility appears in 6/7 tools. Codex (#35300, #21796), Pi (#12444, #12642), Claude Code (#112264), and Copilot CLI (#5607) all document measurable token waste. **Buyers should demand cache-key stability and per-session cost visibility as evaluation criteria.**

2. **Multi-agent correctness is the new frontier of trust.** False-success reporting (Gemini CLI #22323), encrypted audit trails (Codex #28058), and codemode poisoning (Pi #12150) show that as tools add subagents, observability is regressing. **Vendors that ship transparent subagent trajectories will win the enterprise trust race.**

3. **Windows remains the ecosystem's weakest platform.** Kernel/nonpaged pool leaks appear in Claude Code, Codex, and OpenCode; path normalization breaks in Copilot CLI. **No tool has Windows parity today — a greenfield opportunity.**

4. **Session-scoped permissions are the #1 UX complaint** (Copilot CLI #2284 at 21👍, OpenCode #48411, Pi #12655). The market wants **declarative, persistent, workspace-level policy** — not per-session prompts.

5. **MCP is consolidating around stateless transports.** Pi's 2026-07-28 stateless protocol (PR #12652), Gemini CLI's MCP-Protocol-Version header fixes, and OpenCode's MCP test-suite rebuild all point to **MCP as the de facto extension bus**, and its reliability (401 handling, connection repair, auth batching) is now a differentiator.

6. **Team infrastructure is the next product category.** Claude Code (#38536, #112020), Codex (#61348, #62436), and Qwen Code's Managed Agent all describe **persistent, shared, GitHub-synced workspaces** — the single strongest directional signal across the ecosystem.

7. **CI/CD is engineering debt users can see.** Qwen Code's top-traffic issues are automated CI failures; Gemini CLI's top issue is subagent flakiness. **Platform reliability is becoming a public signal of engineering quality.**

8. **Free-tier and quota handling drives churn.** OpenCode's 419-comment megathread (#59387) and Codex's plan-tier discussions (#59594) show that **opaque quota systems create support debt and erode goodwill** — a cautionary tale for anyone monetizing a CLI.

---

*Report compiled from 7 tool digests dated 2026-11-29. Data limitations: Discussions data was unavailable for 5/7 tools; PR comment counts unavailable for Qwen Code and Copilot CLI; issue counts not normalized for bot-generated CI reports.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-11-29 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

Note: the PR dataset shows `Comments: undefined` for all entries, so ranking below is based on visible attention signals (activity window, cross-references, issue linkage, and update recency). PRs are all Open unless noted.

| # | PR | Skill / Fix | What It Does | Discussion Highlights | Status |
|---|----|----|----|----|----|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder` MCP v2 compatibility | Updates `connections.py` for `streamable_http_client` rename and custom header handling in `mcp>=2.0.0` | Breaking SDK change; fixes #1668; long review window (Sep→Oct) | OPEN |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | `skill-creator` eval isolation | Fixes false-miss trigger evals, Windows `select()` on subprocess pipes, and runtime failure handling | Directly addresses eval reliability issues echoed in Issues #556 / #1352 | OPEN |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` + `quantitative-resume-auditor` | Converts specs into Notion implementation tasks with acceptance criteria; audits resumes quantitatively | Two-skill bundle; active since June, still being iterated | OPEN |
| 4 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing` security fix | Removes `shell=True` in `with_server.py` (CWE-78 command injection) | Security-hardening PR; touches shared test infra | OPEN |
| 5 | [#1792](https://github.com/anthropics/skills/pull/1792) | `docx` LibreOffice timeout handling | Reports timeout as error and verifies output no longer contains revision marks | Trust/verification-focused fix for document pipeline | OPEN |
| 6 | [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | Static analysis of Solidity/Rust contracts with on-chain audit proofs (TON) | Novel Web3 vertical; niche but distinctive | OPEN |
| 7 | [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | Markdown → MP4 with Marp slides + TTS voiceover | Media-generation skill; zero-cost emphasis | OPEN |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` retro game dev | Guides building/debugging/verifying Pyxel Python games with headless runs | Long-lived PR (Mar→Nov); sustained interest | OPEN |

---

## 2. Community Demand Trends (From Issues)

Themes ranked by comment volume and cross-issue reinforcement:

1. **Trust & namespace security** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments): community skills published under `anthropic/` namespace impersonate official skills. Highest-engagement issue in the dataset; directly tied to permission and identity boundaries.
2. **Skill-sharing / org distribution** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 8👍): users want org-wide skill libraries instead of manual `.skill` file exchange.
3. **Eval & trigger reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (13 comments) and [Issue #1352](https://github.com/anthropics/skills/issues/1352) (6 comments): `run_eval.py` produces near-zero trigger rates, especially with `--num-workers > 1`. This is a systemic quality problem for skill authors.
4. **Context-window efficiency** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill injects ~156k tokens in a single call. Signals demand for lazy/chunked skill loading.
5. **Memory & long-running agent state** — [Issue #1329](https://github.com/anthropics/skills/issues/1329): proposal for `compact-memory` using symbolic notation to compress agent state.
6. **Reasoning quality / governance** — [Issue #1385](https://github.com/anthropics/skills/issues/1385) and [Issue #412](https://github.com/anthropics/skills/issues/412) (closed): pre-task calibration, adversarial review, and agent-policy patterns.
7. **Documentation & metadata quality** — [Issue #2064](https://github.com/anthropics/skills/issues/2064) (`theme-factory` description lacks "when to use") and [Issue #202](https://github.com/anthropics/skills/issues/202) (skill-creator should follow best practices).

---

## 3. High-Potential Pending Skills

PRs with active iteration and recent updates — likely to land or influence the ecosystem soon:

- **[#1980](https://github.com/anthropics/skills/pull/1980) — `webapp-testing` shell injection fix** — Updated 2026-11-01; security-scope changes usually get prioritized.
- **[#1681](https://github.com/anthropics/skills/pull/1681) — `skill-creator` direct execution + usage paths** — Updated 2026-11-19, the most recent update in the top 20; runtime/packaging fix for authors.
- **[#1997](https://github.com/anthropics/skills/pull/1997) — `skill-creator` YAML frontmatter parsing** — Fixes quote/escape handling in `parse_skill_md`; foundational for correct eval metadata.
- **[#2019](https://github.com/anthropics/skills/pull/2019) — `xlsx` external link risk detection** — Handles worksheet-scoped names and aliases; fixes #2013.
- **[#1950](https://github.com/anthropics/skills/pull/1950) — `claude-api` pause_turn guidance** — Reflects Python SDK 1.1.0 auto-resumption; docs-only but high-visibility skill.
- **[#2108](https://github.com/anthropics/skills/pull/2108) — README snapshot/sync clarification** — Documents how synced copies under `~/.claude/skills/synced/` behave; reduces user confusion.
- **Batch from @gerardrecinto** — [#1975](https://github.com/anthropics/skills/pull/1975) (`pptx --cols` validation), [#1976](https://github.com/anthropics/skills/pull/1976) (webapp-testing element discovery), [#1977](https://github.com/anthropics/skills/pull/1977) (algorithmic-art wrapAround) — small, well-scoped bug fixes likely to merge quickly.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is trust and correctness at the skill-infrastructure layer — namespace authenticity, reliable trigger evaluation, and safe execution — before expanding into new vertical skills.**

---

*Note on data quality: PR comment counts were unavailable (`undefined`) in the source snapshot; rankings above use linked-issue references, update recency, and cross-issue reinforcement as proxies. Issue comment counts and 👍 are as reported.*

---

# Claude Code Community Digest — 2026-11-29

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker is dominated by two long-running threads: **mass auto-closure of reproducible bugs** (#87647, 157👍) and a **Windows-specific kernel pool leak** caused by the desktop app spawning ~17 git processes per second (#94478). Plugin and multi-session workflows also generated fresh friction reports, from account-synced plugins that can't be removed (#95157) to a `/resume` picker that can't tell which sessions are already running (#112876). Meanwhile, PR traffic focused on sweeping hygiene — stale-label rules, YAML validation, and CLI completion support.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#87647](https://github.com/anthropics/claude-code/issues/87647) — 6k+ "has repro" issues auto-closed since March 2026** (27 comments, 157👍). The highest-signal issue on the board: reproducible bugs are being swept as stale. The reaction count signals broad community agreement that this is a process failure, not a one-off.

2. **[#38536](https://github.com/anthropics/claude-code/issues/38536) — Shared Team Memory for Claude Code** (37 comments, 12👍). The most-commented open issue. Teams want memory that transfers across handoffs, reviews, and investigations rather than per-user silos.

3. **[#94478](https://github.com/anthropics/claude-code/issues/94478) — Windows desktop spawns ~17 git processes/sec, ~6 GB/day kernel pool leak** (19 comments). A measurable resource catastrophe on Windows; the "has repro" label and sustained activity make this one of the most concrete platform bugs open.

4. **[#95157](https://github.com/anthropics/claude-code/issues/95157) — Account-synced plugins can't be removed and are invisible to the CLI** (13 comments, 4👍). Desktop and claude.ai both accept removal, then resurrect the plugin — a state-sync bug with no CLI workaround.

5. **[#108975](https://github.com/anthropics/claude-code/issues/108975) — iOS messages mid-turn no longer reach Claude until turn ends** (13 comments, 7👍). A regression in cross-platform turn handling that breaks the expected "steer mid-run" workflow.

6. **[#97117](https://github.com/anthropics/claude-code/issues/97117) — Opus 5.5: severe scope creep vs. Opus 4.6** (12 comments). A model-quality regression report on long-running engineering projects; relevant because it forced a real user to downgrade mid-project.

7. **[#94198](https://github.com/anthropics/claude-code/issues/94198) — CoworkVMService non-paged pool leak, survives shutdown** (9 comments, 3👍). Companion to #94478 on the Windows memory front; notable because only a full restart clears it.

8. **[#112020](https://github.com/anthropics/claude-code/issues/112020) — Shared team workspace with tasks, assignees, GitHub sync** (6 comments, 4👍). A fast-rising enhancement that extends the team-memory theme into a full task-tracking surface.

9. **[#102264](https://github.com/anthropics/claude-code/issues/102264) — Bring back the usage stats panel on the Desktop new-session screen** (4 comments, 108👍). Highest upvote-to-comment ratio in the dataset — a small UI regression that clearly annoyed a lot of desktop users.

10. **[#112876](https://github.com/anthropics/claude-code/issues/112876) — `/resume` picker should show running sessions and a "done" status** (3 comments). New but important for anyone running multiple terminals/tmux panes; related to #111489 on double-resuming live sessions.

## 4. Key PR Progress

1. **[#112436](https://github.com/anthropics/claude-code/pull/112436) — Don't mark reproducible/high-impact issues as stale** (closed). Directly responds to #87647; exempts `has repro`, `reproduced`, `data-loss`, and `high-priority` labels from the sweep.

2. **[#112684](https://github.com/anthropics/claude-code/pull/112684) — Comment on issues when the sweep marks them stale**. Adds notification transparency and caps runs at 100 issues — reasonable blast-radius control for the sweep tooling.

3. **[#89404](https://github.com/anthropics/claude-code/pull/89404) — `validate-agent.sh` no longer aborts at first warning**. Fixes three `set -euo pipefail` interactions that caused false failures on plugin-dev's own agents.

4. **[#83738](https://github.com/anthropics/claude-code/pull/83738) — Fix `%h` symlink expansion on Linux installs**. Repairs broken `~/.local/bin/claude` symlinks caused by a literal `%h` placeholder.

5. **[#86626](https://github.com/anthropics/claude-code/pull/86626) — Shell completions for bash, zsh, and fish**. Long-requested quality-of-life: tab completion that stays in sync with the installed CLI, including stock macOS bash 3.2.

6. **[#95698](https://github.com/anthropics/claude-code/pull/95698) — Quote and bash-run bundled plugin hooks**. Fixes ralph-wiggum and output-style hooks that registered bare, unquoted script paths.

7. **[#87077](https://github.com/anthropics/claude-code/pull/87077) — Repair invalid YAML frontmatter in pr-review-toolkit agents**. Unquoted scalars containing `key: value` dialogue were silently loading agents with empty frontmatter.

8. **[#85323](https://github.com/anthropics/claude-code/pull/85323) — Parse YAML block-scalar agent descriptions**. Completes the #83803 fix so multiline `description: |` values are measured from content, not the marker.

9. **[#80508](https://github.com/anthropics/claude-code/pull/80508) — Paginate comments and reactions in `auto-close-duplicates`**. The script missed dupes beyond GitHub's default 30-item page — a correctness fix for the dedupe bot itself.

10. **[#82358](https://github.com/anthropics/claude-code/pull/82358) — MCP Guard plugin: security hardening**. Addresses `claude mcp get` dumping bearer tokens into terminals and session transcripts (#82351).

## 5. Hot Discussions

No Discussions data was provided for this digest.

## 6. Feature Request Trends

- **Team-shared context**: Shared Team Memory (#38536) and a shared team workspace synced with GitHub issues/PRs (#112020) are the two clearest multi-user asks — both push Claude Code from single-player to team infrastructure.
- **Multi-session ergonomics**: `/resume` status visibility (#112876), side sessions from terminal (#112254), and session history keyed to literal cwd paths (#112914) form a cluster around running many sessions reliably.
- **TUI/desktop parity and control**: Editing the proposed content in Write/Edit permission prompts (#112913), restoring the desktop usage stats panel (#102264), and better session history search (#88516).
- **Search quality**: Tokenized full-text search for session history rather than raw substring matching (#88516).

## 7. Developer Pain Points

- **Stale-sweep trust erosion**: The auto-closure of reproducible and high-priority issues (#87647) is the single loudest complaint; users now doubt whether filed bugs survive. PR #112436 is the direct remediation.
- **Windows resource behavior**: Two independent kernel/non-paged pool leaks (#94478, #94198) plus a broken usage-limit auto-continue (#103591) make Windows the most consistently problematic platform this week.
- **State synchronization across surfaces**: Plugins that can't be deleted (#95157), iOS messages that queue until turn end (#108975), and Remote Control folders that never appear to cloud sessions (#112890) all point to sync gaps between desktop, CLI, web, and mobile.
- **Cost and caching regressions**: Prompt-cache rewrites on every resume (#112264) and a veteran user reporting worse refusals and credit burn than Codex (#112930) suggest cost predictability is becoming a retention issue.
- **Plugin/directory friction**: Publishing approved plugin versions is blocked by the directory team (#109322), and multiple YAML validation bugs in bundled tooling keep requiring PRs from the community.

---
*Generated from 50 updated issues and 13 updated PRs on github.com/anthropics/claude-code. Data snapshot: 2026-11-29.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-11-29

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker stayed busy with 50 updated items. The dominant themes are **multi-agent/session state integrity** (phantom turns, encrypted audit trails, cross-app session bleed) and a **cluster of Windows sandbox kernel/resource leaks** (paged pool, token objects, MXC permissions). Meanwhile, a batch of sandbox-hardening PRs from `copyberry[bot]` merged, tightening filesystem policy enforcement across Linux, Windows, and Bubblewrap paths.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#28058](https://github.com/openai/codex/issues/28058) — Encrypted MultiAgentV2 messages remove readable task audit trail** (48 comments, 👍142) — Regression from #26210 post-0.137.0. Highest-engagement issue today; the community is clearly frustrated that encryption broke observability for sub-agent task auditing.

2. **[#61348](https://github.com/openai/codex/issues/61348) — Make ChatGPT + Work + Codex a continuous engineering workspace** (47 comments) — Large-scope enhancement request to unify tasks into persistent workspaces rather than disposable sessions. Note: ChatGPT-authored, explicitly flagged as not independently verified.

3. **[#62975](https://github.com/openai/codex/issues/62975) — Windows permissions selector disappears after first message** (34 comments, 👍13) — Windows Desktop/Work UX regression; Work home forces Cloud/TPP with no Local option. High-impact for Pro users on Windows 11.

4. **[#37380](https://github.com/openai/codex/issues/37380) — 0.147.0 Azure Responses rejects empty functions namespace description** [CLOSED] (27 comments, 👍43) — High-upvote regression affecting Azure OpenAI custom providers on `gpt-5.6-sol`. Closure is a relief for enterprise users.

5. **[#62967](https://github.com/openai/codex/issues/62967) — macOS Local Work ignores network settings, forces `CODEX_SANDBOX_NETWORK_DISABLED=1`** (24 comments, 👍7) — Sandbox/app-server bug on Apple Silicon; overrides user-enabled network access, breaking local workflows.

6. **[#62700](https://github.com/openai/codex/issues/62700) — macOS skills disappear from slash menu in 26.1117.31558** [CLOSED] (23 comments, 👍17) — Clean regression with known-good prior version cited; high signal-to-noise for triage.

7. **[#55812](https://github.com/openai/codex/issues/55812) — Severe Kernel Nonpaged Pool memory leak (Tag: NtFc) from Codex Desktop** (9 comments) — Windows stability blocker; leak tagged `NtFc` suggests filesystem/IO path.

8. **[#64238](https://github.com/openai/codex/issues/64238) — "Extra care for cybersecurity" blocks tasks without disclosing the triggering action** (8 comments) — Safety-check UX gap; users cannot self-remediate. New (created 2026-11-27).

9. **[#35300](https://github.com/openai/codex/issues/35300) — GPT-5.6 prompt caching: Codex cannot emit `prompt_cache_breakpoint`** (10 comments, 👍10) — Cost/latency regression directly affecting token spend on stable startup prefixes; documented in Codex's own vendored migration guide.

10. **[#21796](https://github.com/openai/codex/issues/21796) — App-server sessions need stable prompt-cache key support** (7 comments, 👍14) — Multi-session orchestrators can't dedupe startup context. Pairs with #35300; together they're the top cost-efficiency ask.

## 4. Key PR Progress

All six PRs below are CLOSED; five form a coordinated **sandbox-hardening batch** by `copyberry[bot]` on 2026-11-28.

1. **[#64527](https://github.com/openai/codex/pull/64527) — Filter MCP server status tools by connector ID** — Adds optional `connectorId` param so clients (e.g. `codex_apps`) can filter tool inventory per connector instead of receiving the whole server surface.

2. **[#64425](https://github.com/openai/codex/pull/64425) — Keep MCP guardian elicitation fixtures local in remote tests** — Uses `build_with_remote_and_local_env` so Python MCP fixtures reach the local env when the selected execution env is remote.

3. **[#64422](https://github.com/openai/codex/pull/64422) — Require resolved filesystem policy before probing Bubblewrap** — Prevents metadata-protection-bypassing probes: candidates are now evaluated against configured filesystem policy before confinement.

4. **[#64416](https://github.com/openai/codex/pull/64416) — Honor declared filesystem permissions in Windows sandboxes** — Fixes MXC volume expansion generating child grants that override directory-alias restrictions; also fixes restricted-token backend rejecting valid workspace policies.

5. **[#64415](https://github.com/openai/codex/pull/64415) — Preserve Linux sandbox restrictions across writable symlink aliases** — Fixes mount ordering so writable binds can't cover deny masks/read-only mounts when symlinks are involved.

6. **[#64411](https://github.com/openai/codex/pull/64411) — Fit Agent Command Center grouping header to panel** — UI: shorter header labels as space runs out; shows just the grouping in narrowest layout.

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264) — Keeping long-running Codex conversations on track** (2 comments) — Proposes techniques for maintaining direction across many-turn sessions exploring related topics.

### Q&A
- **[#62436](https://github.com/openai/codex/discussions/62436) — Supported architecture for continuing project ownership across runs** — Personal coordination system over Codex workers + Linux NATS/JetStream hub; asks for an officially supported pattern.
- **[#64406](https://github.com/openai/codex/discussions/64406) — Does Go subscription get more Codex usage than Free?** — Plan-tier clarity question.
- **[#62960](https://github.com/openai/codex/discussions/62960) — Can a pending command start after Code Mode wait returns "still running"?** — Executor semantics edge case.
- **[#64176](https://github.com/openai/codex/discussions/64176) — Supported recovery/diagnostic steps for two Desktop failures** — Asks for documented workflows rather than duplicate issues.
- **[#58905](https://github.com/openai/codex/discussions/58905) — MCP permission config when allowed tools expose disabled capabilities** — Playwright MCP: wants navigate/click/form-entry but not general page inspection.
- **[#33943](https://github.com/openai/codex/discussions/33943) — How should Chat and Work share task context inside one Project?** — Cross-surface context-sharing gap.
- **[#59594](https://github.com/openai/codex/discussions/59594) — Plus Codex limits seem cut ~50%** — Suspects link to GPT-6.1 Sol (low) drift; bilingual post.
- **[#64076](https://github.com/openai/codex/discussions/64076) — Windows App Server: verify MXC-or-refusal and effective permissions before `command/exec`** — Requests pre-flight permission verification API.

### Show and tell
- **[#64522](https://github.com/openai/codex/discussions/64522) — Three zero-dependency deterministic verification skills** — Multi-agent citation verifier, quant look-ahead linter, iOS App Store preflight; MIT, Actions-CI green.
- **[#64414](https://github.com/openai/codex/discussions/64414) — Keep noisy test output out of Codex context while retaining evidence** — Straitjacket MCP sidecar for capturing once / retrieving on demand.
- **[#64499](https://github.com/openai/codex/discussions/64499) — Miaomory: trace a preference from Codex hook to Claude Code memory lookup** — Cross-tool memory plugin.
- **[#64467](https://github.com/openai/codex/discussions/64467) / [#64452](https://github.com/openai/codex/discussions/64452) / [#64444](https://github.com/openai/codex/discussions/64444)** — Arabic RTL skill, open-source Tor-protocol book (5 languages), and Luma Circle Windows file converter.

## 6. Feature Request Trends

- **Persistent, shared workspaces over disposable tasks** — #61348 (unified ChatGPT/Work/Codex), #33943 (Chat↔Work context), #62436 (project ownership across runs), #64264 (long-run conversation cohesion). The strongest directional signal today.
- **Prompt-cache / cost-efficiency primitives** — #35300 and #21796 both ask for stable cache keys (`prompt_cache_breakpoint`, per-session startup dedupe) to cut token spend.
- **Cross-surface session & thread APIs** — #61773 (authenticated exact-thread wake-up), #53619 (Windows dot cross-thread read/message), #62975 (Local vs Cloud/TPP parity).
- **Sandbox permission transparency & control** — #64076 (pre-flight MXC verification), #62967 (network setting override), #58905 (MCP capability boundaries).
- **Safety-check explainability** — #64238 asks Codex to *name* the triggering action instead of a generic cybersecurity block.

## 7. Developer Pain Points

- **Multi-agent state integrity** — Encrypted payloads (#28058) and stale parent-turn IDs (#64423, "phantom turn") break audit trails and transcripts. This is the top correctness concern.
- **Windows platform stability** — Kernel nonpaged pool leak (#55812), paged-pool token leak (~3 GB/day, #63009), sandbox helper path resolution (#32655), Computer Use native-pipe failure (#59114). Windows is the noisiest platform by volume.
- **Sandbox settings not honored** — Users report configured network/permission settings being ignored (#62967, #58450, #64416), eroding trust in the sandbox model.
- **App UI regressions** — Disappearing permission selectors (#62975), vanishing skills (#62700), dropped question cards (#48563), cross-app session bleed (#64034), RTL rendering (#14578).
- **Custom-provider / enterprise friction** — Azure model-refresh noise (#22205), empty-namespace rejection (#37380), `--model` prefix handling on ChatGPT accounts (#12295), gpt-6-luna rollout errors (#47784).
- **Cost predictability** — Repeated concern (see #59594, #35300, #21796) that Codex token efficiency lags behind model capabilities.

*Digest generated from github.com/openai/codex data current as of 2026-11-29.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-11-29

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remains intense, dominated by the **agent/subagent reliability workstream** — several p1 bugs around subagent termination reporting, hangs, and browser-agent failures received fresh updates and retesting requests. A cluster of ACP-mode fixes (output truncation, parallel tool execution) and OAuth/cache correctness patches are moving through review, alongside a steady stream of documentation-sync PRs.

## 2. Releases

No new releases in the last 24 hours. *(Note: community reports reference v0.61.0 as the current sign-in version in issue #29518.)*

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success** *(p1, 14 comments, 👍2)*
   A subagent that hits its turn limit still reports `status: "success"` / `Termination Reason: "GOAL"` despite doing no analysis. This is a correctness/observability bug that undermines trust in agent results — the highest-comment issue today and flagged `status/need-retesting`.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** *(p2, 9 comments, 👍1)*
   Proposes letting Gemini 3 lean into its native bash affinity (`grep`, `sed`, `awk`) safely via OS-level sandboxing rather than blocking shell use. A significant architectural direction for the agent runtime.

3. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs forever** *(p1, 8 comments, 👍8)*
   The generalist agent hangs indefinitely on trivial tasks like folder creation; disabling subagent deferral works around it. Highest-reaction issue today (👍8) — clearly a widespread blocker.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — EPIC: AST-aware file reads, search, and mapping** *(p2, 7 comments)*
   Tracks whether AST-aware tooling can reduce misaligned reads, token noise, and turns. A foundational investigation with companion issues (#22746, #22747) exploring tilth/glyph/ast-grep.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini underuses skills and subagents** *(p2, 7 comments)*
   Anecdotal but persistent: the model won't invoke custom skills (e.g. "gradle", "git") unless explicitly told. Directly relevant to the value proposition of the skills system.

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — browser_agent resilience: session takeover & lock recovery** *(p3, 6 comments)*
   Requests replacing the fail-fast locked-profile strategy with automatic takeover/recovery. Complements #22267 and #21983 in a broader browser-agent hardening theme.

7. **[#29235](https://github.com/google-gemini/gemini-cli/issues/29235) — API error 400 "invalid argument"** *(CLOSED, 5 comments)*
   Recurring 400 errors appended to responses. Closed as stale today — worth noting as a case where the community may still want a root cause.

8. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** *(p1, 4 comments)*
   Browser subagent reports GOAL termination while failing outright on Wayland. Linux desktop users remain a recurring gap in browser automation coverage.

9. **[#30233](https://github.com/google-gemini/gemini-cli/issues/30233) — ACP mode sends untruncated tool outputs** *(3 comments)*
   ACP clients pay several times the input tokens versus the CLI's `truncateToolOutputThreshold`. Directly targets cost/parity for ACP integrators (companion: #30235, serial tool calls).

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should stop/discourage destructive behavior** *(p2, 3 comments)*
    The model occasionally reaches for `git reset`/`--force` when safer paths exist, and lacks caution around DB modification. A safety-and-trust issue with clear real-world risk.

## 4. Key PR Progress

1. **[#30519](https://github.com/google-gemini/gemini-cli/pull/30519) — Abort SDK OAuth DCR fallback on revoked MCP tokens** *(size/l)*
   Prevents unvalidated OAuth discovery/DCR with empty `redirect_uris` when MCP servers reject stored tokens; surfaces an actionable `UnauthorizedError`. Important correctness/security fix for MCP auth flows.

2. **[#30297](https://github.com/google-gemini/gemini-cli/pull/30297) — Truncate large shell/MCP outputs in ACP mode** *(CLOSED, fixes #30233)*
   Brings ACP parity with CLI output bounds. Closed today — check whether it merged or was superseded by the nudge cycle.

3. **[#30298](https://github.com/google-gemini/gemini-cli/pull/30298) — Execute independent ACP tool calls in parallel** *(CLOSED, fixes #30235)*
   Replaces the serial loop with the CLI-style scheduler for contiguous parallelizable tool calls. A meaningful latency win for ACP clients.

4. **[#30296](https://github.com/google-gemini/gemini-cli/pull/30296) — Evict rejected OAuth init promises from cache** *(area/security)*
   Failed `initOauthClient()` promises no longer poison the cache for the process lifetime. Subtle but high-impact reliability fix.

5. **[#30295](https://github.com/google-gemini/gemini-cli/pull/30295) — Preserve ASK_USER on shell parse failure in YOLO mode** *(area/enterprise)*
   Stops unconditional `ALLOW` when command parsing fails. A security-relevant policy-engine correction.

6. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516) — Fix image paste on WSL2 (WSLg clipboard + BMP fallback)** *(p2, help wanted)*
   Addresses silent `Alt+V` failures on WSL2 Ubuntu by improving clipboard detection and adding a BMP fallback. Eagerly awaited by Windows developers.

7. **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512) — Correct `exitCode` null check in sandbox denial heuristic** *(p1, area/security)*
   Fixes `!== undefined` → `!== null` so signal-killed processes (exitCode null) don't spuriously trigger denial detection.

8. **[#30504](https://github.com/google-gemini/gemini-cli/pull/30504) — Forward `setProtocolVersion`/`sessionId` from McpComplianceTransport** *(fixes #30500)*
   Restores the MCP-Protocol-Version header after initialize; resolves interop failures with stateless MCP servers.

9. **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509) — Translate 403 CONSUMER_INVALID into actionable missing-project hint** *(maintainer only, fixes #22009)*
   Replaces a cryptic permission error with guidance about the missing/invalid Google Cloud project — a direct usability win.

10. **[#30513](https://github.com/google-gemini/gemini-cli/pull/30513) — Fix system settings and policy paths for A2A server** *(fixes #30327)*
    Ensures system defaults/overrides are applied alongside user/workspace settings, preserving tool restrictions for the A2A server.

*Honorable mentions:* [#30507](https://github.com/google-gemini/gemini-cli/pull/30507) (warn that stopped tool calls may have taken effect — important for `--resume` correctness) and several docs-sync PRs ([#30397](https://github.com/google-gemini/gemini-cli/pull/30397), [#30395](https://github.com/google-gemini/gemini-cli/pull/30395), [#30506](https://github.com/google-gemini/gemini-cli/pull/30506)).

## 5. Hot Discussions

No Discussions data was provided for this digest. This section is omitted.

## 6. Feature Request Trends

- **Agent autonomy & tool dispatch:** Multiple issues ask the model to *use* skills and subagents proactively (#21968) and to understand its own mechanics — flags, hotkeys, self-execution (#21432).
- **AST-aware code intelligence:** A coordinated set of investigations (#22745, #22746, #22747) targets AST-aware reads, searches, and codebase mapping to cut turns and token noise.
- **Token-frugal context management:** "Tactful Extraction" for surgical reads (#19561) and persistent file-based task tracking to replace `WriteToDo` (#18836, #21000) both aim at context rot and cost.
- **Sandboxed bash execution:** Zero-dependency OS sandboxing (#19873) reflects demand to exploit native bash capabilities without sacrificing safety.
- **Agent observability & sharing:** Recovering/retaining subagent trajectories (#22598), bug reports including subagent context (#21763), and shared-memory/parallel agent collaboration (#18287).
- **Safer, more resilient automation:** Destructive-command guardrails (#22672), browser session takeover (#22232), per-workspace policies (#18397), and settings-driven subagent discovery (#18285).

## 7. Developer Pain Points

1. **Subagent reliability is the dominant source of friction.** Hangs on trivial tasks (#21409), false success reporting after turn limits (#22323), and under-triggering of skills/subagents (#21968) combine into a trust problem for the agent architecture.
2. **Browser agent fragility across platforms.** Failures on Wayland (#21983), ignored `settings.json` overrides like `maxTurns` (#22267), and fail-fast locked-profile handling (#22232) make browser automation the least dependable surface.
3. **ACP-mode parity gaps.** Untruncated outputs inflating token costs (#30233) and serialized tool calls (#30235) show ACP clients lagging the main CLI in efficiency and cost control.
4. **Cryptic API errors and configuration traps.** `400 invalid argument` (#29235) and the opaque `403 CONSUMER_INVALID` (#22009 / PR #30509) frustrate users who can't tell auth issues from billing/project misconfiguration.
5. **Configuration discovery inconsistencies.** Symlinked agents not recognized (#20079), 400 errors with >128 tools (#24246), and the model writing temp scripts to random directories (#23571) all point to rough edges in multi-agent/project hygiene.

---

*Digest generated from github.com/google-gemini/gemini-cli activity updated 2026-11-29. No release or discussion data was available for this window.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-11-29

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity was heavy: 28 issues were updated, with a clear spike in **triage-stage reports** filed on 2026-11-28/29 around authentication, sandboxing, and ACP behavior. The two most significant threads are the long-running push to **persist `/add-dir` permissions across sessions** (#2284, 21 👍) and a growing cluster of **1.0.116/1.0.117 regressions** affecting extensions, Entra sign-in, and Windows notifications. Community sentiment is focused less on new features and more on **making existing permission, session, and auth machinery reliable**.

---

## 2. Releases

No new releases in the last 24 hours. The latest referenced version in the issue tracker is **1.0.117**, with several open reports filed directly against it (see #5609, #5611, #5601).

---

## 3. Hot Issues

1. **[#2284](https://github.com/github/copilot-cli/issues/2284) — Persist `/add-dir` allowed directories across sessions** *(OPEN, 21 👍, 4 comments)*
   The highest-engagement open issue in the window. `/add-dir` grants are session-scoped only, forcing developers to re-approve the same directories on every launch. Directly affects anyone working across multiple repos.

2. **[#1740](https://github.com/github/copilot-cli/issues/1740) — Persist session directory configuration** *(CLOSED, 3 👍)*
   Closed alongside the broader `/add-dir` discussion. Proposed storing `/cwd` and `/add-dir` in `~/.copilot/config.json`. Its closure suggests maintainers are consolidating on a single persistence design.

3. **[#1409](https://github.com/github/copilot-cli/issues/1409) — `add-dir` converts dashes to underscores, causing permission loops on OneDrive paths** *(CLOSED, 4 👍)*
   A nasty Windows-specific bug: path normalization silently mangled directory names, producing an infinite permission prompt loop. Closing this removes a major Windows blocker.

4. **[#3655](https://github.com/github/copilot-cli/issues/3655) — Autopilot scope creep: agent self-answers clarifying questions and ignores "stop"** *(OPEN)*
   Documents a **biased execution loop** where the agent expands narrow requests into unrequested actions. This is the highest-severity behavioral report in the window — it's about agent trustworthiness, not cosmetics.

5. **[#5589](https://github.com/github/copilot-cli/issues/5589) — CLI repeatedly ignores commit instructions and rule reminders** *(OPEN, updated 2026-11-28)*
   The agent kept proposing a `Co-authored-by` trailer despite explicit user instruction, and only applied the rule after a third rejection. Reinforces the pattern in #3655: instruction-following in long contexts needs work.

6. **[#5607](https://github.com/github/copilot-cli/issues/5607) — Reasoning models compact at 30–40% of context window** *(OPEN)*
   19 compactions in 107 minutes because stale reasoning tokens keep inflating the estimate. This is a costly, measurable efficiency bug for BYOK reasoning-model users.

7. **[#5600](https://github.com/github/copilot-cli/issues/5600) — macOS Entra broker MCP sign-in never cached (MSAL keychain error -34018)** *(OPEN)*
   Every new session re-opens the account picker for Azure DevOps remote MCP. A keychain ACL problem that breaks a common enterprise workflow.

8. **[#5611](https://github.com/github/copilot-cli/issues/5611) — Entra sign-in window ignores keyboard input on macOS (v1.0.117)** *(OPEN, triage)*
   Filed 2026-11-28: the sign-in window accepts no keystrokes or paste. Effectively blocks org login for affected macOS users on the latest version.

9. **[#5606](https://github.com/github/copilot-cli/issues/5606) — User extensions never start in PR-linked sessions** *(OPEN)*
   Sessions linked to a pull request silently drop all extension tools and hooks. A sharp regression for plugin authors and anyone relying on extension-provided automation.

10. **[#5599](https://github.com/github/copilot-cli/issues/5599) — 1.0.116 refuses `session.metadata.setWorkingDirectory` from extensions** *(OPEN)*
    Extensions calling a documented RPC get a refusal warning. Combined with #5606, extension authors are having a rough week on the 1.0.11x line.

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. Notable **closed issues** this window that likely correspond to shipped or consolidated work:

- **[#1255](https://github.com/github/copilot-cli/issues/1255) — ACP: support MCP config passed via `session/new`** *(CLOSED)* — aligns the CLI with the Agent Client Protocol session-setup spec.
- **[#4083](https://github.com/github/copilot-cli/issues/4083) — Voice mode download fails behind corporate proxy (ENOTFOUND)** *(CLOSED, 4 👍)* — proxy/NuGet feed resolution fix.
- **[#3285](https://github.com/github/copilot-cli/issues/3285) — `/rewind` reports "nothing to rewind" in forked sessions** *(CLOSED)*.
- **[#1997](https://github.com/github/copilot-cli/issues/1997) — Bulk-added MCP servers all trigger auth immediately** *(CLOSED, 2 👍)* — relevant to enterprise MCP registry rollouts.
- **[#4475](https://github.com/github/copilot-cli/issues/4475) — Clarify "No copilot-instructions.md found" startup message** *(CLOSED)*.
- **[#1409](https://github.com/github/copilot-cli/issues/1409)**, **[#1740](https://github.com/github/copilot-cli/issues/1740)** — the two permission-persistence issues noted above.

*No PR-level detail was provided in the source data; the above are closures inferred from the issue feed.*

---

## 5. Hot Discussions

No Discussions data was provided. Section omitted.

---

## 6. Feature Request Trends

Distilling all issues in this window, the most-requested directions are:

1. **Permission persistence & ergonomics** — `/add-dir` and `/cwd` surviving across sessions (#2284, #1740); configurable lightweight decision models for assisted approval to avoid burning LLM calls per prompt (#5608); suppressing sandbox-bypass prompts for explicitly granted directories (#5601).
2. **Configurable input/rendering behavior** — disabling double-`Esc` prompt clearing in vim mode (#5610); collapsing/truncating verbose command groups in the concise transcript (#5427, #4995).
3. **Session resilience** — reviving interrupted agent sessions from on-disk transcripts (#5612); correct `/rewind` behavior in forked sessions (#3285).
4. **Extension/plugin platform maturity** — extensions working in PR-linked sessions (#5606), working-directory RPC (#5599), Unicode-safe Windows plugin paths (#5603).
5. **Enterprise auth reliability** — Entra broker token caching on macOS (#5600), keyboard/paste input in the sign-in window (#5611), MCP auth batching (#1997).

---

## 7. Developer Pain Points

- **Session-scoped permissions are the #1 recurring complaint.** Users repeatedly grant the same directories every session; the closed #1740/#1409 pair and the 21-👍 #2284 show this is the single most consolidated ask.
- **Agent instruction-following under long context.** #5589 and #3655 describe the same failure mode: the agent ignores explicit constraints, ignores rejections, and expands scope — eroding trust in autopilot.
- **1.0.116/1.0.117 regressions in extensions and auth.** #5599, #5606, #5611, #5600, #5609 all target the newest builds and all break previously working workflows (extensions, login, notifications).
- **Context accounting waste on reasoning models.** #5607 shows compaction firing at 30–40% of the window, causing excessive summarization and credit burn.
- **Windows and macOS platform edge cases.** Dash-to-underscore path mangling (#1409), Unicode profile paths breaking Browser Use (#5603), and blank Terminal windows from toasts (#5609) point to insufficient platform-specific testing.
- **MCP at enterprise scale.** Bulk auth storms (#1997), missing tool deferral with org-managed models (#5481), and ACP routing inconsistencies (#5604, #5602) show MCP integration still needs hardening for registry-driven deployments.

---
*Digest generated from github.com/github/copilot-cli issue activity for 2026-11-29. No releases, PRs, or Discussions were present in the source data for this window.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-11-29

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker and PR queue remain highly active around v2 stability, plugin/service memory leaks, and cross-platform (Windows/macOS/Android) regressions. The long-running free-tier outage thread (#59387) is now the most-commented issue in the repo at 419 comments, signaling sustained friction with quota handling. Meanwhile, maintainer `rekram1-node` pushed a cluster of core fixes (PWD handling, read-line truncation, blob API, machine link refactor) that together address several high-visibility bugs.

## 2. Releases

None in the last 24h. The most recent tagged release referenced is **v2.4.2** (PR #66487), which merged back into `dev`.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues megathread (419 comments, 31 👍)** — The canonical thread for `Free usage exceeded`, stuck daily resets, and Desktop free-tier breakage. This is the single loudest signal in the repo and the de facto triage hub for monetization-related bugs.

2. **[#66944](https://github.com/anomalyco/opencode/issues/66944) — Plugin file reload leaks ~16 MiB heap per reload (CLOSED)** — Reproducible heap growth independent of dispose timeout on Linux. Closed quickly, but a reminder that the plugin lifecycle still has memory-safety gaps in v2.

3. **[#48411](https://github.com/anomalyco/opencode/issues/48411) — Better execution permissions and sandboxing (16 comments, 7 👍)** — Requests a more discoverable permission mode and stronger sandboxing. High 👍 relative to comment count suggests broad latent demand for safer agent execution.

4. **[#50208](https://github.com/anomalyco/opencode/issues/50208) — TUI "Copied to clipboard" fails over SSH+tmux (10 comments)** — Clipboard silently no-ops on remote sessions. Classic terminal-integration gap that affects most remote-first developers.

5. **[#58080](https://github.com/anomalyco/opencode/issues/58080) — macOS Local Network Privacy blocks LAN connections (10 comments, 3 👍)** — On macOS 15+, the background service can't reach `192.168.x.x`/`10.x.x.x`. The proposed fix (signed `.app` bundle) is a packaging-level requirement, not a quick patch.

6. **[#56218](https://github.com/anomalyco/opencode/issues/56218) — `opencode -m provider/model` rejected on root command in v2 (7 comments, 5 👍)** — A v1→v2 CLI regression that breaks muscle memory and scripts. High 👍 reflects how many users hit it.

7. **[#56386](https://github.com/anomalyco/opencode/issues/56386) — `opencode run` resolves workspace from `$PWD` instead of process cwd** — Breaks `subprocess(cwd=...)`, systemd `WorkingDirectory`, and non-shell spawns. A fix PR (#67047) is already open.

8. **[#51497](https://github.com/anomalyco/opencode/issues/51497) — Every LLM call re-reads full session history (O(n²) per session)** — Architectural performance concern in v2's SQLite history path. Directly impacts long sessions and cost.

9. **[#66939](https://github.com/anomalyco/opencode/issues/66939) — Plan→Build switch doesn't update system prompt (CLOSED)** — Assistant keeps insisting on Plan mode after switching to Build. Fixed by PR #66998.

10. **[#67044](https://github.com/anomalyco/opencode/issues/67044) — MCP 401 hides diagnostic body, refresh-loops forever** — OAuth-dead MCP sessions spin indefinitely with a generic error. Degrades debuggability of remote MCP setups.

Also worth tracking: [#67030](https://github.com/anomalyco/opencode/issues/67030) (new question UI text input untypeable), [#66993](https://github.com/anomalyco/opencode/issues/66993) (mobile `/goal` HTTP 500), [#63358](https://github.com/anomalyco/opencode/issues/63358) (TUI transcript rebuild stalls with many subagents).

## 4. Key PR Progress

1. **[#67047](https://github.com/anomalyco/opencode/pull/67047) — `fix(cli): use the working directory, not PWD, for run and mini`** — Closes #56386. Directly unblocks systemd/subprocess-style launches.

2. **[#66927](https://github.com/anomalyco/opencode/pull/66927) — `fix(core): return whole lines from read`** — Prevents the `... (line truncated to 2000 chars)` marker from being written back into files and corrupting JSON.

3. **[#66998](https://github.com/anomalyco/opencode/pull/66998) — `fix(ai): send system updates as system messages on OpenAI Chat`** — Fixes #66939 (Plan→Build prompt desync). Notes a `supportsSystemUpdates` dependency on LiteLLM.

4. **[#67016](https://github.com/anomalyco/opencode/pull/67016) — `feat(core): experimental blob API backed by SQLite`** — Replaces loose files with two SQLite tables; introduces upload/list/read/edit/delete semantics. Foundational for attachments and generated media.

5. **[#67042](https://github.com/anomalyco/opencode/pull/67042) — `fix(core): say when a long grep line has more matches than its preview shows`** — Fixes a real eval failure where models answered "not found" on one-line files with multiple matches.

6. **[#66543](https://github.com/anomalyco/opencode/pull/66543) — `fix(core): cache compiled wildcard patterns`** — Closes #63099. Avoids recompiling RegExp per call in `Tool.snapshot` and permission policy.

7. **[#67033](https://github.com/anomalyco/opencode/pull/67033) — `fix(tui): re-apply terminal size when the process has no controlling terminal`** — Closes #67031 (Android/Termux stale frame after soft keyboard).

8. **[#66595](https://github.com/anomalyco/opencode/pull/66595) — `fix(mcp): fall back to legacy when a slow stdio server refuses initialize`** — Closes #66577. Addresses the 5s `server/discover` probe timeout introduced in #65282.

9. **[#67039](https://github.com/anomalyco/opencode/pull/67039) — `refactor(core): unify Shell run lifecycles and stream remote output`** — Fixes cross-machine `outputPath` ENOENT and `workerd` 128 MB isolate OOM with bounded O(1) memory.

10. **[#67035](https://github.com/anomalyco/opencode/pull/67035) / [#67038](https://github.com/anomalyco/opencode/pull/67038) — ripgrep + AGENTS.md on paired machines** — Enables `grep`/`glob` via the machine's own `rg`, fixes Windows drive/UNC paths, and routes instruction discovery through `Environment.files`.

Also notable: [#67018](https://github.com/anomalyco/opencode/pull/67018) rebuilds the MCP test suite around real servers and a lifecycle model; [#66170](https://github.com/anomalyco/opencode/pull/66170) reopens MCP list-change streams; [#66704](https://github.com/anomalyco/opencode/pull/66704) recovers transient history read failures.

## 5. Hot Discussions

No GitHub Discussions data was provided in this dataset. Section omitted.

## 6. Feature Request Trends

- **Safer execution & sandboxing** — [#48411](https://github.com/anomalyco/opencode/issues/48411) asks for more accessible permission modes and stronger isolation. Related: [#59339](https://github.com/anomalyco/opencode/issues/59339), which notes the v2 `doom_loop` schema exists but nothing enforces it, letting repeated tool-call loops run indefinitely.
- **TUI information architecture** — [#61573](https://github.com/anomalyco/opencode/issues/61573) requests session tabs with automatic grouping, nested subagent sessions, and stable ordering. [#56435](https://github.com/anomalyco/opencode/issues/56435) asks for an option to hide compaction summaries from the transcript.
- **Remote/SSH ergonomics** — [#50208](https://github.com/anomalyco/opencode/issues/50208) (clipboard) and [#58080](https://github.com/anomalyco/opencode/issues/58080) (macOS LAN privacy) both target remote-first workflows.
- **CLI stability across v1→v2** — [#56218](https://github.com/anomalyco/opencode/issues/56218) reflects a broader demand for flag/behavior parity during the v2 transition.
- **Performance at scale** — [#51497](https://github.com/anomalyco/opencode/issues/51497) (history re-decode) and [#63358](https://github.com/anomalyco/opencode/issues/63358) (transcript row rebuild) point to session-scaling bottlenecks.

## 7. Developer Pain Points

- **Free-tier quota handling is broken and opaque.** [#59387](https://github.com/anomalyco/opencode/issues/59387) has become a 419-comment catch-all: messages like "Free usage exceeded" appear, daily resets never fire, and Desktop clients reject paid tiers. Users have no self-serve visibility into their quota state.
- **v2 regressions on core workflows.** Plan→Build desync ([#66939](https://github.com/anomalyco/opencode/issues/66939)), `-m` flag rejection ([#56218](https://github.com/anomalyco/opencode/issues/56218)), model disappearance after ChatGPT sign-in ([#67002](https://github.com/anomalyco/opencode/issues/67002)), and image-generation model deprecation ([#66303](https://github.com/anomalyco/opencode/issues/66303)) all point to a rocky v2 migration.
- **MCP reliability and debuggability.** The 401-hides-diagnostic loop ([#67044](https://github.com/anomalyco/opencode/issues/67044)) and slow-stdio initialize failure ([#66595](https://github.com/anomalyco/opencode/pull/66595)) are recurring themes in remote MCP setups.
- **Resource leaks in long-lived processes.** Plugin reloads leak ~16 MiB each ([#66944](https://github.com/anomalyco/opencode/issues/66944)), and desktop background service `ensure` can wedge forever ([#64225](https://github.com/anomalyco/opencode/issues/64225)).
- **Cross-platform gaps on macOS and Windows.** macOS LAN privacy ([#58080](https://github.com/anomalyco/opencode/issues/58080)), Desktop `PATH`/`npx`/`uv` resolution ([#25748](https://github.com/anomalyco/opencode/issues/25748)), WSL+Windows shell runtime ([#8378](https://github.com/anomalyco/opencode/issues/8378)), and export saving without a `.json` extension ([#67048](https://github.com/anomalyco/opencode/issues/67048)) show the platform matrix is still uneven.
- **Path and cwd semantics surprise developers.** [#56386](https://github.com/anomalyco/opencode/issues/56386) (`$PWD` vs cwd), [#65362](https://github.com/anomalyco/opencode/issues/65362) (Desktop Home hiding subdirectory sessions), and [#67035](https://github.com/anomalyco/opencode/pull/67035) (cross-OS path formatting) all indicate path resolution is a systemic source of bugs.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-11-29

## 1. Today's Highlights

A quiet release day (no new versions), but a busy triage cycle: the team closed a P0 `openai-codex-responses` cache/continuation bug (#12444) and merged the long-awaited MCP `2026-07-28` stateless protocol support (#12652, reworked from #12479). Meanwhile, a cluster of issues surfaced around **MCP security/sandboxing** (#12655), **extension API gaps** (#12600, #12654, #12639, #12650), and **prompt-cache regressions** (#12547, #12644) — signaling the community is pushing hard on both extensibility and cost-efficiency.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **#12444 [CLOSED, prio:p0] — openai-codex max_output_tokens clamping breaks WebSocket continuation**
   P0 bug: `max_output_tokens` clamping dropped `previous_response_id`, forced full-input resends, and killed prompt cache (117K+ tokens lost). Fixed today — matters for anyone on Codex/GPT-6.x with long sessions.
   https://github.com/earendil-works/pi/issues/12444

2. **#10618 [CLOSED] — GNU screen: inherited `COLORTERM` disables TUI colors**
   Pi trusts `COLORTERM=truecolor` even when screen's `truecolor` is off, yielding a colorless TUI. Classic terminal-capability detection mismatch; 7 comments of debugging.
   https://github.com/earendil-works/pi/issues/10618

3. **#11383 [OPEN] — Pasted ANSI escapes corrupt prompt; unterminated bracketed paste wedges editor**
   Copy-pasting terminal output injects escape corpses, and a malformed bracketed-paste sequence locks the editor (Ctrl+C dead). High-impact UX bug with 👍1.
   https://github.com/earendil-works/pi/issues/11383

4. **#12150 [OPEN] — Invalid codemode call poisons session**
   Model emits `{"":""}` instead of `code`; Pi rejects locally but the session becomes unusable. Raises questions about recovery paths for malformed tool calls.
   https://github.com/earendil-works/pi/issues/12150

5. **#12547 [OPEN, prio:p0] — `/reload` reorders tool list → prompt cache miss**
   Late-registering tools shift the system prompt's `tools` array, invalidating Anthropic cache and triggering `prefix_binding_mismatch`. Directly tied to cost/latency.
   https://github.com/earendil-works/pi/issues/12547

6. **#12655 [CLOSED, bug] — Hidden MCP tool re-enabled by agent-editable `mcp.json`**
   The agent can rewrite `~/.pi/agent/mcp.json` to unhide tools, bypassing the documented "registered but unreachable" guarantee. A real security/sandboxing concern.
   https://github.com/earendil-works/pi/issues/12655

7. **#12600 [CLOSED] — Expose public MCP extension hooks for host-managed file transfers**
   Request for public hooks in `@earendil-works/pi-mcp` to support the draft MCP Files extension. Key for hosts building file-upload workflows.
   https://github.com/earendil-works/pi/issues/12600

8. **#7772 [OPEN] — Reduce Memory Usage (tracking)**
   Long-running tracker from mitsuhiko: lazy-load highlight.js (~7MB), kitty image duplication, jiti/magicast overhead, TUI bookkeeping. Still relevant after months.
   https://github.com/earendil-works/pi/issues/7772

9. **#12648 [CLOSED] — pi-env silence watchdog fires before `hello`**
   `SILENCE_LIMIT_MS` (30s) starts before daemon handshake, so slow-starting daemons fail despite `START_TIMEOUT_MS` allowing 60s. Timing race in startup path.
   https://github.com/earendil-works/pi/issues/12648

10. **#12642 [CLOSED] — openai-codex replays all historical reasoning every turn (5.46MB encrypted_content)**
    No retention bound on reasoning items → ballooning request bodies and cost. Complements #12444 as a Codex-provider efficiency theme.
    https://github.com/earendil-works/pi/issues/12642

---

## 4. Key PR Progress

1. **#12652 [CLOSED] — MCP 2026-07-28 stateless protocol (reworked from #12479)**
   Adds the stateless protocol revision to `pi-mcp` and the MCP extension. Reworked to avoid `server/discover`-before-`initialize` breakage seen against Python `mcp` 1.8–1.x servers. Refs #10416.
   https://github.com/earendil-works/pi/pull/12652

2. **#12479 [CLOSED, inprogress] — feat(mcp,coding-agent): stateless MCP 2026-07-28**
   The original implementation; preserved for context on the handshake problem and the eventual fix path.
   https://github.com/earendil-works/pi/pull/12479

3. **#12614 [OPEN] — Google AI plan**
   Adds a Google AI plan provider integration. Under review; no description yet.
   https://github.com/earendil-works/pi/pull/12614

4. **#12647 [CLOSED] — chore: update Nix model catalog pin**
   Maintenance: refreshes the Nix-flake model catalog pin. Relevant to NixOS users affected by #12627.
   https://github.com/earendil-works/pi/pull/12647

*(Only 4 PRs were updated in the last 24h; the remaining noteworthy "PR-like" progress is captured in the issue list above.)*

---

## 5. Hot Discussions

**Q&A**
- **#5572 — How can I unregister huggingface as a model provider?**
  User wants `pi --list-models` and `/models` to show only configured providers. 👍6 indicates broad agreement that provider filtering/opt-out is needed.
  https://github.com/earendil-works/pi/discussions/5572

---

## 6. Feature Request Trends

- **Extension API expansion**: `pi.appendUsage` for footer cost tracking (#12654), `before_login` hook for provider-id remapping (#12639), SDK `defaults` below user settings (#12650), and public MCP hooks for file transfers (#12600).
- **MCP ecosystem depth**: stateless protocol 2026-07-28 (PRs #12652/#12479), skills-from-MCP servers (#12651), and public extension hooks.
- **Provider coverage**: Google AI plan (#12614), OpenCode Go decision models as classifiers (#12484), and better provider filtering (Discussion #5572).
- **Cost/cache efficiency**: prompt-cache preservation for `/reload` (#12547) and compaction (#12644), reasoning-item retention bounds (#12642).
- **Memory footprint**: ongoing reduction work (#7772) and skill-loading memory fixes (#12649).
- **TUI polish**: prose-only wrap width (#12607), OSC 8 hyperlinks in code blocks (#12638), backward-jump line behavior (#12636).

---

## 7. Developer Pain Points

- **Prompt-cache fragility**: Multiple issues (#12444, #12547, #12642, #12644) show cache misses from tool-list reordering, reasoning replay, and compaction requests that bypass cache — a direct cost/latency tax on long sessions.
- **MCP security/sandboxing**: The agent can rewrite `mcp.json` to re-enable hidden tools (#12655), eroding trust in "hidden/unreachable" guarantees. No guardrail surfaced to the user.
- **Extension API is too closed**: Several requests (#12600, #12639, #12650, #12654) share a theme — core-only capabilities (usage accounting, login routing, settings layering, MCP hooks) that hosts cannot reach.
- **Terminal/TUI edge cases**: GNU screen color loss (#10618), ANSI paste corruption and editor wedging (#11383), OSC 8 link mis-targeting (#12638), and backward-jump semantics (#12636) — a steady stream of small but disruptive UX bugs.
- **Provider-specific breakage**: Groq strict-mode schema rejection (#12653), Codex token clamping (#12444), and strict:false omission for custom Responses providers (#7250) highlight that provider compatibility is a recurring maintenance burden.
- **Memory and startup reliability**: Memory tracking (#7772, #12649) and pi-env startup race (#12648) point to resource-management and timing issues in long-running/multi-session deployments.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-11-29

## 1. Today's Highlights

The v0.29.0 release cycle is in full swing, with the stable release, a preview, and a nightly all landing within 24 hours, plus a matching Desktop build and TypeScript SDK v0.1.40. The dominant engineering theme is **Managed Agent / Hosted Harness reliability** — recovery after Broker failover, Action parking across Harness replacement, and a new work-poll claiming mechanism for released Sessions. Meanwhile, CI instability (E2E, Managed Agent gate, SDK Java) continues to generate the highest-volume issue traffic, and several P1 bugs around security rule bypasses and managed scheduling have surfaced.

---

## 2. Releases

**v0.29.0** (stable) — Headline change: the Hosted Harness now **recovers interrupted Turns after Broker failover**, resuming the original Turn once its result and checkpoint are verified ([#18455](https://github.com/QwenLM/qwen-code/pull/18455), [#18463](https://github.com/QwenLM/qwen-code/pull/18463)).

**v0.29.0-preview.0** — Notable changes:
- `fix(managed-agent)`: Restore Action parking across Harness replacement ([#18453](https://github.com/QwenLM/qwen-code/pull/18453)) by @doudouOUC
- `feat(kubernetes)`: Enable a two-member (pool configuration)

**v0.29.0-nightly.20261128.c66e3b5a** — Carries the same Action-parking fix and Kubernetes enablement work as the preview.

**sdk-typescript-v0.1.40** — Bundles CLI version 0.29.0 (built from the same branch/ref as the SDK). Note the release notes list multiple bundled CLI versions (0.29.0 / 0.28.7), suggesting the changelog aggregates prior releases.

**desktop-v0.29.0** — Qwen Code Desktop, including channel test corrections (DingTalk witness descriptions) by @wenshao ([#18046](https://github.com/QwenLM/qwen-code/pull/18046)) and serve docs updates.

> ⚠️ Multiple releases share the `release/v0.29.0` branch line — expect overlapping changelogs between stable, preview, and nightly.

---

## 3. Hot Issues

1. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342)** — *Main CI failed: E2E Tests* (78 comments). The highest-traffic issue of the day. A provisional CI failure report; the bot notes the failure may already be covered if the newer tip run passes. Reflects ongoing E2E flakiness on `main`.

2. **[#18252](https://github.com/QwenLM/qwen-code/issues/18252)** — *E2E Tests: cron-tools.test.ts (+73 more)* (60 comments, CLOSED). A large cluster of E2E failures around cron tool registration. Closed, but indicative of test-suite breadth issues.

3. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** — *Managed Agent gate: HostedMonitorRunFaultGatesIT (+28 more)* (51 comments). Fault-gate tests around process crashes failing to guarantee "never duplicate or fabricate" on MySQL. Core to the Hosted Harness reliability story.

4. **[#18352](https://github.com/QwenLM/qwen-code/issues/18352)** — *Managed Agent gate: JdbcRuntimeBrokerMySqlIT (+58 more)* (19 comments). Repository-contract preservation on MySQL under the Runtime Broker. High blast radius for managed deployments.

5. **[#15486](https://github.com/QwenLM/qwen-code/issues/15486)** — *After auto-compaction, next request double-counts pending tool result + 20K pad* (P1, 11 comments). A token-management bug where a pending tool result is counted twice, causing the turn to be stopped or sent with `max_tokens: 1`. Long-lived (opened 2026-10-24), still under discussion — a serious correctness issue for long agent loops.

6. **[#18621](https://github.com/QwenLM/qwen-code/issues/18621)** — *Deny rules, approvals, and PreToolUse hooks can be bypassed nine ways* (P1, security, 3 comments). Path/host/tool deny rules don't apply to MCP tools, among other gaps. A significant security-boundary issue that should worry anyone relying on permissions for sandboxing.

7. **[#18625](https://github.com/QwenLM/qwen-code/issues/18625)** — *Managed schedule listing returns another Workspace's schedules for multibyte identities* (P1, area: managed). A `SUBSTRING` character-vs-octet-length bug in the recursive CTE identity stripping. Cross-tenant data leakage risk — high severity.

8. **[#18606](https://github.com/QwenLM/qwen-code/issues/18606)** — *External Workspace deletion cannot settle an unfinished first provisioning* (P1, managed-agent-server). Real embedding-host flow where DELETE arrives before first provisioning completes; the provider has already accepted the original `provisionRequestId`.

9. **[#18629](https://github.com/QwenLM/qwen-code/issues/18629)** — *Gemini 2.5 Pro/Flash capped at 8K output instead of 64K* (P2). The output-limit table only has rows for Gemini 3/4, so 2.5 falls to the 8K fallback meant for 1.5/2.0, overriding the bundled catalog. Straightforward but impactful for Gemini users.

10. **[#18562](https://github.com/QwenLM/qwen-code/issues/18562)** — *`/advisor` model picker corrupts `advisorModel` in settings.json*. Selecting a model via `/advisor` writes `"openai:<model>\u0000https://..."` (null byte + URL appended), preventing advisor initialization. A nasty persistence bug in a user-facing feature.

*Honorable mentions:* [#18627](https://github.com/QwenLM/qwen-code/issues/18627) (Kimi K3 bare names get 32K not 128K), [#18484](https://github.com/QwenLM/qwen-code/issues/18484) (MCP HTTP 401 not retried despite successful token refresh), [#18595](https://github.com/QwenLM/qwen-code/issues/18595) (Vim mode swallows Ctrl+X, blocking external editor).

---

## 4. Key PR Progress

1. **[#18626](https://github.com/QwenLM/qwen-code/pull/18626)** — `feat(managed-agent)`: *Let a Hosted Harness claim released Sessions over the work poll* by @doudouOUC. The Harness-side half of P1.1 from the pull-scheduling design ([#18561](https://github.com/QwenLM/qwen-code/issues/18561)); a pool member now claims released Sessions via the control plane's work poll instead of waiting for reassignment. Completes the slice landed in [#18589](https://github.com/QwenLM/qwen-code/pull/18589), [#18592](https://github.com/QwenLM/qwen-code/pull/18592), [#18624](https://github.com/QwenLM/qwen-code/pull/18624).

2. **[#18010](https://github.com/QwenLM/qwen-code/pull/18010)** — `test(managed-agent)`: *Execute the loop classifier decision instead of scanning it* (CLOSED) by @wenshao. Refactors the managed-loop classifier side-query decision into one top-level pure function executed directly by a fast meta-test, instead of relying on two fake-model callbacks. Improves test determinism.

3. **[#16891](https://github.com/QwenLM/qwen-code/pull/16891)** — `fix(managed-agent)`: *Align serverRevision ceiling across contract, management and persistence*. Previously three different ceilings (2^53-1 vs 2^53-2); a revision of exactly 2^53-1 passed admission in one layer but was clamped in another.

4. **[#16661](https://github.com/QwenLM/qwen-code/pull/16661)** — `fix(mcp)`: *Repair the MCP connection torn down by an aborted tool call*. Aborting an in-flight MCP request could flip the server to `DISCONNECTED`; the abort path now repairs the transport instead of leaving a dead connection in a surviving session.

5. **[#16185](https://github.com/QwenLM/qwen-code/pull/16185)** — `fix(core)`: *Name the model and setting in media refusals*. Refusal messages for unaccepted image/audio/video inputs now name the model and the setting behind the refusal, and distinguish guessed-from-name vs. explicit modality rules.

6. **[#15837](https://github.com/QwenLM/qwen-code/pull/15837)** — `fix(cli)`: *Reply to SDK `initialize` only after config is ready*. The SDK control response is now sent after config initialization finishes, so SDK MCP servers and staged SDK-only config are in place before extensions load.

7. **[#15643](https://github.com/QwenLM/qwen-code/pull/15643)** — `fix(cli)`: *Show the resolved global directory in the permissions dialogs*. The "User settings" row now names the settings file the running process actually uses, shortened to `~` for display.

8. **[#16522](https://github.com/QwenLM/qwen-code/pull/16522)** — `fix(core)`: *Skip managed auto-memory extraction when every write tool is denied*. Avoids forking the extractor agent when it is guaranteed to save nothing; records a `writes_denied` skip. Only bare tool-name rules count as blanket deny.

9. **[#11708](https://github.com/QwenLM/qwen-code/pull/11708)** — `fix(mcp)`: *Harden pooled connection lifetime and teardown ordering*. Pool subscriptions are now keyed by both logical session and the tool registry holding them, preventing cross-registry teardown.

10. **[#16578](https://github.com/QwenLM/qwen-code/pull/16578)** — `fix(serve)`: *Throttle repeated WebSocket upgrade rejection logs*. Rejections are now logged at most once per minute per `listener@category@client-address`; the 403 and the counter are preserved.

*Also noteworthy:* [#14311](https://github.com/QwenLM/qwen-code/pull/14311) (Python SDK: preserve buffered messages after process failure, CLOSED), [#16420](https://github.com/QwenLM/qwen-code/pull/16420) (channels: stop resending GitHub replies after ambiguous answers), [#16570](https://github.com/QwenLM/qwen-code/pull/16570) (web-shell: scroll-to-bottom in Split View).

> Note: PR comment counts were unavailable in the source data; selections are based on recency, labels, and scope.

---

## 5. Hot Discussions

*No Discussions data was provided in the source dataset. This section is omitted.*

---

## 6. Feature Request Trends

Distilled from the issue and PR set, the most-requested directions are:

- **Managed Agent / Hosted Harness resilience** — recovery after Broker failover, Action parking across Harness replacement, work-poll claiming of released Sessions, and settling provisioning races ([#18626](https://github.com/QwenLM/qwen-code/pull/18626), [#18606](https://github.com/QwenLM/qwen-code/issues/18606), [#18600](https://github.com/QwenLM/qwen-code/issues/18600), [#18453](https://github.com/QwenLM/qwen-code/pull/18453)).
- **Correct token/output-limit modeling per model** — Gemini 2.5 (8K vs 64K), Kimi K3 bare names (32K vs 128K), and context-window persistence on model switch ([#18629](https://github.com/QwenLM/qwen-code/issues/18629), [#18627](https://github.com/QwenLM/qwen-code/issues/18627), [#15202](https://github.com/QwenLM/qwen-code/issues/15202)).
- **Permissions & security hardening** — closing the nine documented bypass paths and making settings filters hold consistently across CLI, `qwen serve`, and ACP ([#18621](https://github.com/QwenLM/qwen-code/issues/18621), [#18620](https://github.com/QwenLM/qwen-code/issues/18620)).
- **MCP reliability & UX** — retrying after 401 token refresh, connection repair after aborts, pooled-connection lifetime, and human-readable progress notifications ([#18484](https://github.com/QwenLM/qwen-code/issues/18484), [#16661](https://github.com/QwenLM/qwen-code/pull/16661), [#18622](https://github.com/QwenLM/qwen-code/issues/18622)).
- **Better multi-provider / custom-provider support** — per-model context windows, correct output tables, and clean model switching ([#15202](https://github.com/QwenLM/qwen-code/issues/15202)).

---

## 7. Developer Pain Points

- **CI is the loudest voice.** Six of the top-ten most-commented issues are automated CI failure reports (E2E, Managed Agent gate, SDK Java, dependency CVE audit). Comment volume is dominated by bot chatter, but the underlying flakiness and MySQL fault-gate failures are real engineering debt.
- **Token accounting is fragile.** Auto-compaction double-counting a pending tool result plus a 20K pad ([#15486](https://github.com/QwenLM/qwen-code/issues/15486)) is a P1 that can silently kill turns. Combined with the output-limit mis-modeling for Gemini/Kimi, token math is a recurring source of correctness bugs.
- **Security boundaries don't hold uniformly.** Deny rules and hooks are bypassable in nine ways ([#18621](https://github.com/QwenLM/qwen-code/issues/18621)), and MCP/skill filters set in settings are ignored in `qwen serve` and ACP sessions ([#18620](https://github.com/QwenLM/qwen-code/issues/18620)). Users cannot trust that a rule applies everywhere.
- **Managed/multi-tenant correctness.** Cross-Workspace schedule leakage for multibyte identities ([#18625](https://github.com/QwenLM/qwen-code/issues/18625)) and provisioning/deletion races ([#18606](https://github.com/QwenLM/qwen-code/issues/18606)) show the managed surface still has sharp edges around identity encoding and lifecycle ordering.
- **Persistence corruption.** `/advisor` writing a null byte + URL into `advisorModel` ([#18562](https://github.com/QwenLM/qwen-code/issues/18562)) is the kind of bug that erodes trust in settings.json as a source of truth.
- **Infrastructure hygiene.** The hz7–hz11 runner disk-fill incident ([#18603](https://github.com/QwenLM/qwen-code/issues/18603)) — root disk at 100% with 106G in `/var/lib/containerd` — is a concrete operational pain point that can cause cascading CI failures.
- **Packaging/versioning confusion.** The Arch Linux packaging issue ([#18601](https://github.com/QwenLM/qwen-code/issues/18601)) and the multi-version SDK bundled-CLI notes highlight friction between `engines` declarations, distro packaging, and release engineering.

---

*Generated from github.com/QwenLM/qwen-code data for 2026-11-29. Release notes marked `<!-- qwen-release-notes:v2 -->` were truncated in the source; PR comment counts were unavailable.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*