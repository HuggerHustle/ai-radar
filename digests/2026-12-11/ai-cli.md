# AI CLI Tools Community Digest 2026-12-11

> Generated: 2026-12-11 10:51 UTC | Tools covered: 7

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
**Date: 2026-12-11**

---

## 1. Ecosystem Overview

The AI CLI tooling landscape on 2026-12-11 is characterized by **rapid iterative releases paired with growing pains around cost transparency, subagent reliability, and cross-surface state management**. All seven tracked tools shipped patches or nightlies within 24 hours, yet issue trackers across the board are dominated by regressions introduced by those same fast release cadences. A clear thematic convergence is emerging: users no longer question *whether* agentic CLIs work, but whether they can be **trusted to report accurately, budget predictably, and preserve state across sessions and surfaces**. Simultaneously, communities are exerting pressure on vendors over **cost accounting integrity** (Claude Code, OpenAI Codex, Copilot CLI, Pi) and **subagent orchestration correctness** (Gemini CLI, OpenCode, Qwen Code). Security hygiene — from temp-directory data exposure (Gemini CLI) to sandbox credential masking (Codex) and malware-comment self-defense (Claude Code) — has become a first-class concern rather than an afterthought.

---

## 2. Activity Comparison

| Tool | Issues (hot/active) | PRs (24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 10 highlighted (20 comments on top issue; ~12 bulk-closed stale) | 6 | N/A (not provided) | v2.1.345 shipped |
| **OpenAI Codex** | 10 highlighted (72 comments on top issue) | 10+ | 10+ active threads (Ideas, Show & Tell) | rust-v0.177.0/1, v0.176.1, 0.178.0-alpha ×3 |
| **Gemini CLI** | 10 highlighted (14 comments on top P1) | 10+ | N/A (not provided) | v0.75.0-nightly.20261211 |
| **GitHub Copilot CLI** | 10 highlighted | 0 (no PR data) | N/A (not provided) | v1.0.125-2 → -5 (4 patches) |
| **OpenCode** | 10 highlighted (30 comments on top issue) | 10+ (large `ai-rs` merge wave) | N/A (not provided) | No new releases |
| **Pi** | 10 highlighted (103 comments on meta-thread) | 10 (heavy TUI perf batch) | 2 active (21 👍 on ad complaint) | v1.9.1 shipped |
| **Qwen Code** | 10 highlighted (657 comments on CI thread) | 10+ | N/A (not provided) | CLI/Desktop v0.29.9, SDK v0.1.50 |

**Notes:**
- Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code have **no Discussions data provided** in the source digests; this is a reporting gap, not necessarily an inactive channel. Marked N/A per instruction.
- Copilot CLI shows **0 PRs** — the digest explicitly states no PR data was provided; this is a data-availability caveat, not inactivity.
- Issue *counts* reflect highlighted/hot issues in each digest, not total open issue volume.

---

## 3. Shared Feature Directions

The following requirements appear across **multiple tool communities**, indicating ecosystem-level demand:

### 3.1 Cost, Quota, and Token Transparency (5 tools)
- **Claude Code**: #102667 (weekly quota depletion regression, 12 👍); #107443 (reset not cleared).
- **OpenAI Codex**: #32195 (5-hour/weekly limits in status bar); #57854 (stale usage); #43965 (effective image model); #67121 (quota burn from `list_agents`).
- **Copilot CLI**: #2627 (system prompt = ~20.5K tokens, 27 👍); #5161 (cache telemetry anomalies).
- **Pi**: #12547 (tool reorder busts Anthropic cache); #12965 (46% Gemini cache hit rate).
- **Gemini CLI**: PR #30597 (cache-preserving context collapse).
> **Common need:** Auditable, real-time cost/usage visibility and predictable quotas on paid plans.

### 3.2 Cross-Surface / Cross-Session State Persistence (4 tools)
- **Claude Code**: #30675 (shared context across Code/Claude.ai/Cowork, 29 👍); #37159 (persistent memory bank PR).
- **OpenAI Codex**: #66044, #67099, #66704 (Codex/ChatGPT history bleed); #67066 (shared model defaults Local/Cloud).
- **Gemini CLI**: #18836 (persistent file-based task tracking); #18287 (shared subagent memory).
- **Copilot CLI**: #5738 (hide technical sub-sessions in `/resume`); #5735 (resumed session 400s).
> **Common need:** A single coherent identity/memory/history that survives across CLI, desktop, IDE, and web surfaces.

### 3.3 Subagent / Multi-Agent Orchestration & Observability (4 tools)
- **Gemini CLI**: #22323 (MAX_TURNS misreported as GOAL success); #21409 (generalist hangs); #22741 (backgroundable agents).
- **OpenCode**: #53914 (ACP early termination); #67491 (background shell completion updates).
- **Qwen Code**: #18795 (MCP propagation to teammates); #19732–34 (Hosted Turn CPU economics).
- **Codex**: #66856 (native multi-agent orchestration request).
> **Common need:** Reliable status reporting, backgrounding, and inter-agent context sharing.

### 3.4 Sandboxing & Credential Safety (4 tools)
- **Codex**: PRs #67096, #67048, #67043, #67107 (Seatbelt grants, credential masking, env isolation).
- **Copilot CLI**: #5102 (git credentials distinct from sign-in); #5705 (re-prompt on config change).
- **Gemini CLI**: PR #30088 (error reports out of world-readable temp).
- **OpenCode**: #69972 (ZDR enforcement, Dragos canary-token context).
> **Common need:** Safe-by-default filesystem/secret boundaries that don't require expert configuration.

### 3.5 Configuration That Actually Applies (4 tools)
- **Gemini CLI**: #22267 (browser agent ignores `settings.json`); #20079 (symlinked agents unseen).
- **Pi**: #8810 (extension providers bypass `defaultProvider`); #12977 (upgrade destroyed models config); #9592 (`/new` resets model).
- **OpenCode**: #69909 (`OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` ignored).
- **Claude Code**: #109300 (PreToolUse `updatedInput` invalidates batch); #87233 (contradictory settings on re-run).
> **Common need:** Deterministic, honored configuration — silent non-application erodes trust faster than missing features.

### 3.6 IDE-Native Approval / Diff UX (3 tools)
- **Codex**: #2998 (247 👍, most-upvoted issue overall).
- **OpenCode**: #55446 (project-grouped sidebar, 23 👍).
- **Copilot CLI**: ACP mid-turn follow-ups shipped in v1.0.125-4.
> **Common need:** Agent approvals and diffs surfaced inside the editor, not a separate chat panel.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary user** | Max-plan power users, plugin authors | IDE-integrated + Cloud/Pro users | Agent-orchestration builders | Enterprise Windows/VS Code | Desktop/TUI multi-provider users | Minimalist harness purists | Self-hosted / Managed Agent operators |
| **Feature focus** | Workflow resume, hooks, plugin safety | Plugins, sandbox hardening, multi-account | Subagents, AST-aware retrieval, bash affinity | Connectors/MCP, ACP, sandbox | Rust SDK parity, sidebar UX | TUI performance, prompt-cache determinism | Session lifecycle, CI/CD reliability |
| **Technical approach** | Hook-heavy extensibility, Desktop/CLI parity | Rust core, Seatbelt/musl portability | Native POSIX/bash fluency, AST tooling | ACP protocol, enterprise auth | Multi-language (TS + emerging Rust) | Single-binary minimalism, cache-preserving | Event-driven agent loop kernel (1.0 Preview) |
| **Maturity signal** | Desktop-Linux parity gaps; bulk stale closures | Alpha-channel instability (#66659, #67020) | Nightly-only channel; subagent reliability debt | Windows-dominant pain cluster | Pre-release Rust SDK still landing | Post-ad-backlash trust repair | CI instability as #1 comment driver |
| **Distinctive concern** | Usage accounting regression | Account-specific 429/502 backend state | Subagent status masking | Enterprise Windows auth/shell failures | SQLite corruption on shared FS | Prompt-cache fragility = real $ | Container leaks, CodeQL stalls |

**Key differentiators:**
- **Claude Code** is the most *platform-mature* but faces a credibility test on cost accounting.
- **Codex** is the most *architecturally ambitious* (Rust rewrite, alpha channels) but pays for it in update-induced regressions.
- **Gemini CLI** is the most *agent-subsystem-focused*, betting on native bash fluency and AST retrieval as the next efficiency frontier.
- **Copilot CLI** is the most *enterprise-oriented*, with Windows reliability and auth identity as its defining (and currently most painful) characteristics.
- **OpenCode** is the most *S DK/ecosystem-focused*, with the `ai-rs` port representing a de-facto Rust roadmap.
- **Pi** is the most *opinionated-minimalist*, and its recent ad backlash shows how tightly its community polices that positioning.
- **Qwen Code** is the most *operations-heavy*, with CI/CD and daemon reliability dominating over end-user features.

---

## 5. Community Momentum & Maturity

**Highest raw engagement (volume):**
- **Qwen Code** — #14724 at **657 comments** dwarfs every other thread in the dataset, though this reflects a *chronic CI failure* rather than product enthusiasm. High volume, low sentiment.
- **Pi** — #7547 at **103 comments** on a Windows meta-thread signals a large, vocal, platform-fragmented user base.
- **Codex** — #2998 at **72 comments / 247 👍** is the single highest-upvoted issue across all seven tools, indicating broad IDE-parity demand.

**Fastest iteration velocity (24h):**
- **OpenAI Codex** — 6+ releases (including 3 alphas) and 10+ PRs, with same-day SIGILL open→close→fix turnaround. **Fastest shipping cadence.**
- **Copilot CLI** — 4 patch releases in 24h (v1.0.125-2 through -5), though with zero PR visibility.
- **OpenCode** — Massive `ai-rs` merge wave (providers, tools, agent loop, image/video, speech, Responses) — the most *substantive architectural throughput* today.
- **Pi** — ~10 TUI performance PRs closing in a single day, driven by measurable benchmarks (8ms → 0.7ms).

**Most mature communities (sustained signal quality):**
- **Claude Code** and **Codex** — both have well-structured issue triage, contributor PRs with security hygiene, and coherent cross-issue themes.
- **Gemini CLI** — high-quality bug reports (P1s with reproduction), coordinated EPIC investigations (#22745–47).

**Trust-erosion signals (watch list):**
- **Claude Code**: bulk-closing model-behavior reports as "stale" from a single reporter (Nahuel990) — pattern appears real.
- **Pi**: fullscreen startup ad triggered a "supply chain hack" misreport (#13003) — a positioning-violation signal.
- **Copilot CLI**: #5664 (invisible final answers) and #5727 (false PASS) — silent-success is a class of trust bug.
- **Gemini CLI**: #22323 (MAX_TURNS → "GOAL success") — status-field corruption undermines automation.

**Rapidly iterating but destabilizing:**
- **OpenCode** and **Codex** both show alpha/bundled versions breaking otherwise-working setups (#66659, #67020, #65790, #69610).

---

## 6. Trend Signals

### 6.1 The "Trust Triad" Is Now the Primary Battleground
Across communities, three intertwined trust issues dominate:
1. **Cost accounting** (Claude Code #102667, Codex #32195/#67121, Copilot #2627, Pi #12547/#12965) — users cannot reconcile what they're charged with what they did.
2. **Silent success** (Gemini #22323, Copilot #5664/#5727, Claude Nahuel990 cluster) — agents report completion without verified evidence.
3. **State durability** (Pi #12977/#9592, OpenCode #56282, Qwen #19919) — configuration and sessions vanish or corrupt unpredictably.
> **Reference value:** Any vendor shipping an agentic CLI in 2027 must treat *verifiable accounting and self-reporting* as a product feature, not a backend detail.

### 6.2 Sandboxing Is Shifting from File-Access to Full-Boundary Isolation
The PR clusters in Codex (Seatbelt grants, credential masking, env isolation) and Copilot CLI (`customPosixShm`, AppContainer-style sandboxing via FinShield) show sandboxing moving beyond "can the agent write here?" to **screen, desktop, process, and credential boundaries**. Gemini CLI's error-report relocation and OpenCode's ZDR enforcement extend this to *data egress*.
> **Reference value:** Sandbox design is becoming a competitive differentiator for enterprise adoption.

### 6.3 Subagent Reliability Is the Next Frontier — and It's Currently Failing
Gemini CLI (#22323, #21409, #21983), OpenCode (#53914, #67491), Qwen (#18795), and Codex (#66856) all converge on the same gap: **multi-agent orchestration lacks reliable status semantics, backgrounding, and observability**. The most-commented Gemini issue is a status-masking bug; the most-commented OpenCode issue is ACP early-termination.
> **Reference value:** Vendors who solve subagent observability first will win the "serious automation" segment.

### 6.4 Cross-Surface Bleed Is a Systemic Regression Family
Codex (#66044, #67099, #66704), Claude Code (#106284, #30675), Copilot (#5738), and Qwen (#19380) all report **state appearing where it shouldn't, or missing where it should**. This is not one vendor's bug — it's an architectural consequence of multi-surface agent products shipping faster than their identity/history layers can keep up.
> **Reference value:** Treat cross-surface state as a first-class subsystem; the "one user, many surfaces" model is now table stakes.

### 6.5 Community Self-Defense Is Maturing
Claude Code's malware-comment workflow (#115627) responding to the Dec 7 incident, OpenCode's ZDR transparency demands (#69972), and Codex's rapid SIGILL response all show communities and maintainers **coordinating on security hygiene within hours**. The Pi ad backlash (#12988) shows the same energy applied to *trust positioning*.
> **Reference value:** Community trust is now a perishable asset — incidents and missteps are adjudicated publicly within a single digest cycle.

### 6.6 Platform Parity Debt Is Concentrated in Windows
Copilot CLI's Windows cluster (#5717, #5724, #5734, #5603, #5737), Pi's Windows meta-thread (#7547) and schema-conformance failures (#12998), Claude Code's Windows launcher (#76394), and Qwen's cross-client slug mismatches (#19380) all point to **Windows as the least-served platform** despite representing a large enterprise user base.
> **Reference value:** Windows support quality is an under-appreciated moat for enterprise AI CLI adoption.

### 6.7 Token/Cache Economics Are Driving Architectural Decisions
Pi's P0 prompt-cache issues, Gemini CLI's AST-aware retrieval EPIC (#22745–47) and cache-preserving compaction PR (#30597), Copilot's system-prompt slimming request (#2627), and Codex's skill-catalog budgeting PRs (#67019, #67052, #67076) all reflect a shared realization: **context is the dominant cost and latency driver**, and non-deterministic message construction silently costs real money.
> **Reference value:** Cache-determinism and context-budget tooling should be evaluated as core product capabilities, not optimizations.

---

**Bottom line for decision-makers:** The AI CLI ecosystem on 2026-12-11 is shipping faster than it is stabilizing. Choose tools not by feature breadth but by *trust surface*: verifiable cost accounting, deterministic configuration, reliable subagent status, and cross-surface state coherence. The communities themselves are already voting with their upvotes — and the highest-upvoted issues across the ecosystem are, tellingly, about *trust*, not capability.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-11 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

| # | Skill / PR | What It Does | Discussion Highlight | Status |
|---|------------|--------------|----------------------|--------|
| 1 | **mcp-builder fix** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Updates `connections.py` for `mcp>=2.0.0`: renames `streamablehttp_client` → `streamable_http_client` and moves custom headers to `create_mcp_http_client`. | Breaks on the new MCP SDK surface; high visibility because mcp-builder is a core integration path. | OPEN |
| 2 | **skill-creator eval fix** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals per worker and hardens Windows/runtime handling; fixes false misses and invalid scores. | Directly addresses the widely-reported 0% trigger-rate problem (see Issue #556, #1352). | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Converts Notion product/tech specs into actionable implementation tasks; adds a resume-auditing skill. | Two-in-one PR; Notion spec→tasks is a highly requested workflow bridge. | OPEN |
| 4 | **webapp-testing: remove `shell=True`** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Replaces shell-based `Popen` in `with_server.py` to close a CWE-78 command-injection risk. | Security hardening of a widely-used testing skill. | OPEN |
| 5 | **docx: LibreOffice timeout handling** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | `accept_changes.py` now errors on `soffice` timeout and verifies revision marks are actually removed. | Fixes silent false-success in document processing. | OPEN |
| 6 | **proofcore-contract-auditor** — [PR #1771](https://github.com/anthropics/skills/pull/1771) | Static analysis of Solidity/Rust contracts with Merkle-proof anchoring on TON blockchain. | Notable vertical: Web3 + verifiable audit trails. | OPEN |
| 7 | **pyxel retro game dev** — [PR #525](https://github.com/anthropics/skills/pull/525) | Guides creation, headless testing, and frame inspection of Pyxel games. | Long-running (since March) but persistent interest in creative-coding skills. | OPEN |
| 8 | **document-typography** — [PR #514](https://github.com/anthropics/skills/pull/514) | Prevents orphan wraps, widows, and numbering misalignment in generated docs. | Cross-cutting quality control for all document output. | OPEN |

*Note: comment counts were not populated in the source snapshot; ranking reflects recency, update activity, and topical weight.*

---

## 2. Community Demand Trends (from Issues)

- **Skill evaluation reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (13 comments), [Issue #1352](https://github.com/anthropics/skills/issues/1352): `run_eval.py` reports 0% trigger rates, especially with parallel workers. This is the single loudest technical complaint.
- **Security & trust boundaries** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments, the most-discussed issue): community skills shipping under the `anthropic/` namespace enable impersonation and permission abuse.
- **Org-level sharing** — [Issue #228](https://github.com/anthropics/skills/issues/228): request for a shared skill library / direct share links instead of manual `.skill` file distribution.
- **Context-window efficiency** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill injects ~156k tokens in a single tool call; demand for lazy/on-demand skill loading.
- **Skill quality & naming standards** — [Issue #202](https://github.com/anthropics/skills/issues/202): `skill-creator` criticized for documentation-style prose rather than operational instructions; [Issue #2064](https://github.com/anthropics/skills/issues/2064): descriptions must state *when* to use a skill, not just *what* it does.
- **Governance / quality-gate skills** — [Issue #412](https://github.com/anthropics/skills/issues/412), [Issue #1385](https://github.com/anthropics/skills/issues/1385): proposals for agent-governance patterns and multi-stage reasoning quality gates (calibration → adversarial review → delivery verification).
- **Cross-platform robustness** — [Issue #1120](https://github.com/anthropics/skills/issues/1120): Windows breakage in `xlsx/recalc.py` (`socket.AF_UNIX`); recurring theme across many PRs.
- **Persistent agent memory** — [Issue #1329](https://github.com/anthropics/skills/issues/1329): compact symbolic notation for agent state to reduce context spend.

**Emerging demand directions:** skill evaluation correctness, security/trust, org collaboration, context efficiency, and agent lifecycle governance.

---

## 3. High-Potential Pending Skills (Active, Not Yet Merged)

| Skill | PR | Signal |
|-------|----|--------|
| **skill-creator: direct execution + path fixes** | [PR #1681](https://github.com/anthropics/skills/pull/1681) | Fixes `ModuleNotFoundError` on standalone runs; updates stale docstrings. |
| **skill-creator: correct YAML frontmatter parsing** | [PR #1997](https://github.com/anthropics/skills/pull/1997) | Fixes quote/escape loss in descriptions that skews eval results. |
| **xlsx: worksheet-scoped defined names** | [PR #2019](https://github.com/anthropics/skills/pull/2019) | Resolves false negatives in `external_links_at_risk`. |
| **algorithmic-art: fix `wrapAround()`** | [PR #1977](https://github.com/anthropics/skills/pull/1977) | Correct modulo behavior incl. negatives. |
| **webapp-testing: textarea/select reporting** | [PR #1976](https://github.com/anthropics/skills/pull/1976) | Fixes element_discovery mislabeling. |
| **pptx: validate `--cols` early** | [PR #1975](https://github.com/anthropics/skills/pull/1975) | Argparse rejects `--cols < 1` before rendering. |
| **delivery-verification** | [PR #1423](https://github.com/anthropics/skills/pull/1423) | Session-end quality gate with two-sided JSONL logging. |
| **scnet-hpc** | [PR #1615](https://github.com/anthropics/skills/pull/1615) | SSH + Slurm workflows for SCNet clusters. |
| **md2video-audio** | [PR #1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with synthesized voiceover. |
| **academy-guide: dead URL fix** | [PR #1730](https://github.com/anthropics/skills/pull/1730) | Canonical Academy library links, verified HTTP 200. |

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not new skill categories but the reliability, security, and evaluability of existing skills** — trigger-rate accuracy, trust-boundary integrity, cross-platform correctness, and context efficiency dominate both PRs and Issues.

---

# Claude Code Community Digest — 2026-12-11

## Today's Highlights
The most significant community development is heightened scrutiny over **usage accounting**: issue #102667 has attracted 20 comments and 12 upvotes, with users reporting that weekly quotas deplete far faster than before — a potential regression in cost tracking. Meanwhile, a cohort of "stale" model-behavior issues from a single reporter (Nahuel990) was closed in bulk, many of which surfaced consistent themes around **overconfident completion claims and insufficient validation** across platforms and sub-agents. Tooling and security also surfaced: a community PR targeting malware comment spam (#115627) was closed, and a Windows CLI launcher proposal (#76394) was merged into the discussion.

## Releases
**v2.1.345** shipped in the last 24h:
- **Workflow resume**: Press `p` in `/workflows` to resume failed or stopped workflows. Completed agents are not re-run, making recovery from partial runs cheaper and faster.
- **Shift-click text selection**: In fullscreen mode, click the start point and shift-click the end to select text without dragging — particularly useful in terminals that don't cleanly pass drag events.

*Community significance*: Both changes are quality-of-life improvements. The workflow resume feature is notable for cost-conscious users given the current accounting concerns raised in #102667.

## Hot Issues

1. **[#102667](https://github.com/anthropics/claude-code/issues/102667)** — *Usage accounting regression: weekly limit depletes much faster* (OPEN, 20 comments, 12 👍)
   The single most-engaged open issue today. Users report that a 5-hour session that previously consumed ~10% of the weekly quota now consumes far more. High signal due to corroborating reports and the cost-of-living impact for Max plan users.

2. **[#30675](https://github.com/anthropics/claude-code/issues/30675)** — *Shared context between Claude Code, Claude.ai, and Cowork* (OPEN, 19 comments, 29 👍)
   Top-upvoted open issue. Users want skills, memory, and context to persist across Anthropic's product silos — currently they must rebuild `/transacties`-style skills in each tool.

3. **[#84260](https://github.com/anthropics/claude-code/issues/84260)** — *Desktop app: wider conversation panel / full-width layout* (OPEN, 10 comments, 27 👍)
   Persistent UX request with strong upvotes. Reflects broader frustration that Desktop chat remains cramped compared to web/CLI.

4. **[#109300](https://github.com/anthropics/claude-code/issues/109300)** — *Auto mode rejects tool calls after PreToolUse `updatedInput`* (OPEN, 9 comments)
   Has reproduction. A hook rewriting one call's input invalidates the entire batch — including `Write`/`Edit` calls untouched by hooks. Serious correctness issue for hook-heavy workflows.

5. **[#70014](https://github.com/anthropics/claude-code/issues/70014)** — *Linux TUI: broken table borders and messages hidden behind session prompt* (OPEN, 3 comments)
   Long-standing TUI rendering bug on gnome-terminal. Affects readability in wide-terminal workflows.

6. **[#114357](https://github.com/anthropics/claude-code/issues/114357)** — *Desktop: session up/down shortcut stops working after a switch* (OPEN, 3 comments)
   Flaired **regression**. Keyboard-navigation power users hit this frequently; requires a window click to restore focus.

7. **[#115816](https://github.com/anthropics/claude-code/issues/115816)** — *SMS two-step verification locks users out* (OPEN, 3 comments)
   "Something went wrong" then "Too many attempts," no code sent. Multiple users affected — auth-blocking severity.

8. **[#107443](https://github.com/anthropics/claude-code/issues/107443)** — *Max 20x weekly usage not cleared at reset* (CLOSED, stale)
   Reported 97% usage right after the Nov 4 reset, locking the account until Nov 11. Closed as stale but thematically tied to #102667.

9. **[#106284](https://github.com/anthropics/claude-code/issues/106284)** — *Desktop ignores "Always allow" for custom connector write tools* (CLOSED, invalid/stale)
   Notably, claude.ai honors the setting but Desktop does not — a parity gap worth watching if reopened.

10. **[#82890](https://github.com/anthropics/claude-code/issues/82890)** — *Linux Desktop: MCP subprocesses spawned without DISPLAY/XAUTHORITY* (CLOSED)
    Breaks OAuth browser login for MCP servers on Linux. Closed, but highlights ongoing Desktop-Linux parity gaps.

*Also notable*: A cluster of ~12 issues from user **Nahuel990** (e.g., [#101586](https://github.com/anthropics/claude-code/issues/101586), [#107627](https://github.com/anthropics/claude-code/issues/107627), [#107632](https://github.com/anthropics/claude-code/issues/107632), [#107636](https://github.com/anthropics/claude-code/issues/107636), [#107637](https://github.com/anthropics/claude-code/issues/107637)) was closed as stale. Collectively they trace a coherent model-behavior pattern worth the maintainers' attention (see Pain Points).

## Key PR Progress

1. **[#116004](https://github.com/anthropics/claude-code/pull/116004)** — *Check flag values in gh.sh* (OPEN)
   Hardens the maintainer script: rejects values starting with `-`, requires values for value-taking flags, and validates `--comments` as numeric. Small but improves reliability of triage tooling.

2. **[#76581](https://github.com/anthropics/claude-code/pull/76581)** — *Harden YAML, path, and symlink handling in plugin scripts* (CLOSED)
   Addresses YAML frontmatter breakout, path traversal, and symlink-based credential overwrite. Important security hygiene for the plugin ecosystem.

3. **[#76576](https://github.com/anthropics/claude-code/pull/76576)** — *Align plugin-dev docs with v2.1.207 shell-injection fix* (CLOSED)
   Documentation and validator alignment after `${user_config.*}` was rejected in shell-form hook commands. Reduces footguns for plugin authors.

4. **[#37159](https://github.com/anthropics/claude-code/pull/37159)** — *Persistent memory and session management for agents* (CLOSED)
   Proposes a memory bank with context windowing and automatic learning extraction — directly relevant to the shared-context request in #30675.

5. **[#76394](https://github.com/anthropics/claude-code/pull/76394)** — *Claude Code Launcher: Windows CLI app via PowerShell* (CLOSED)
   A 14-option interactive menu bringing Claude to Windows PowerShell users. Community-driven, Windows-first tooling.

6. **[#115627](https://github.com/anthropics/claude-code/pull/115627)** — *Workflow to hide malware comments* (CLOSED)
   Response to a **distinct security incident starting Dec 7, 2026**: new accounts answered bug reports with PowerShell commands downloading and executing hidden scripts, framed as fixes. The workflow auto-hides such comments from non-contributors. Strong community self-defense signal — worth emphasizing in any 2026-12 retrospective.

---

*Note on remaining PRs*: The dataset lists only 6 PRs updated in the last 24h; the digest covers the 6 available rather than padding to 10.

## Hot Discussions
No Discussions data was provided in the source. Section omitted per spec.

## Feature Request Trends

Aggregating all issues reviewed:

1. **Cross-product context / memory unification** — dominant enhancement theme (#30675, #37159). Users want a single Claude identity across Code, Claude.ai, Cowork, and mobile.
2. **Desktop UX parity and flexibility** — wider panels (#84260), symlink following in file panels (#95858), per-session model selection (#105968), better keyboard navigation (#114357, #107489).
3. **Cost and quota transparency** — #102667, #107443. Demand for predictable, auditable usage accounting.
4. **Skill invocation control** — #86763 asks to separate proactive model invocation from user-delegated Skill invocation.
5. **Platform-specific reliability** — Windows/Linux Desktop bugs (#82890, #105968) continue to lag macOS.
6. **Plugin author safety** — shell-injection and YAML breakout hardening (#76581, #76576).

## Developer Pain Points

1. **Unexpectedly fast quota depletion** (#102667, #107443) — highest-engagement pain point this cycle. Cost predictability is the #1 trust issue.
2. **Model overconfidence and incomplete verification** — the Nahuel990 cluster (#101586–#107661) demonstrates a recurring pattern: models declaring tasks "done and verified" after testing only one topology, against locally-built artifacts, or without reclaiming orphaned resources. This is a systemic reliability concern, not just isolated bugs.
3. **Hook and permission fragility** — #109300 shows `PreToolUse` rewrites can invalidate entire tool batches; #87233 shows `/auto-mode-setup` writing contradictory settings on re-run.
4. **Auth and session-establishment failures** — #115816 (SMS lockout) and #82890 (Linux MCP OAuth) block users entirely.
5. **Desktop keyboard/focus regressions** — #114357 and #107489 reveal a class of subtle input-handling bugs that disrupt power-user flows.
6. **Silent platform divergence** — Desktop vs. web (e.g., #106284), macOS vs. Windows/Linux behavior gaps erode cross-platform trust.

---

*Editor's note*: This cycle is defined less by a headline release than by sustained community pressure on **cost accounting integrity** and **model self-verification behavior**. The proliferation of model-behavior reports from a single user being bulk-closed "stale" may merit maintainer review — the underlying patterns appear real and reproducible-enough to warrant a consolidated tracking issue.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-11

## 1. Today's Highlights

A wave of point releases (rust-v0.176.1, v0.177.0, v0.177.1, plus multiple 0.178.0-alpha builds) landed, with v0.177.0 introducing plugin discovery via `/plugins`, multi-conversation state preservation, and Command Center improvements. Meanwhile, the issue tracker is dominated by account-specific capacity/authorization failures (HTTP 429/502/403) affecting Pro and Plus users across multiple platforms, and a Linux x86_64 SIGILL regression on non-AVX CPUs that was opened and closed within the same day.

## 2. Releases

- **rust-v0.177.0** — Feature release: search installed ChatGPT plugins with `/plugins` in Cloud with autocomplete mentions; switch between conversations, side chats, and Command Center tasks while preserving live output and editor state; numeric-related additions (description truncated). ([compare](https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.177.1))
- **rust-v0.177.1** — Patch release following 0.177.0. ([compare](https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.177.1))
- **rust-v0.176.1** — Patch release on the 0.176 line. ([compare](https://github.com/openai/codex/compare/rust-v0.176.0...rust-v0.176.1))
- **rust-v0.178.0-alpha.1/2/3** — Alpha builds progressing toward 0.178.0.
- **rust-v0.177.0-alpha.7** — Late alpha on the 0.177 line.

## 3. Hot Issues

1. **[#2998](https://github.com/openai/codex/issues/2998)** — *IDE-integrated diff / approval* (72 comments, 👍247). The single most-upvoted open issue: users want the terminal's red/green approval flow surfaced directly inside the IDE. Strong sustained demand for parity between CLI approvals and editor UX.
2. **[#57641](https://github.com/openai/codex/issues/57641)** — *@Browser fails with "browser access host is unavailable"* (72 comments, 👍53). Windows 11 + Brave users blocked after a desktop app update. High engagement indicates a broad regression rather than an edge case.
3. **[#66659](https://github.com/openai/codex/issues/66659)** — *[macOS][Dots] project/thread ops fail with MCP -32000* (55 comments, 👍23). Fresh, fast-growing report of Dots + MCP failures on bundled CLI 0.176.0-alpha.10, suggesting the new alpha introduced instability.
4. **[#56697](https://github.com/openai/codex/issues/56697)** — *Ctrl+Tab stops switching chats; cycling unbound/non-configurable* (27 comments, 👍15). Keyboard-navigation regression with no workaround; a classic accessibility/configurability complaint.
5. **[#15368](https://github.com/openai/codex/issues/15368)** — *Increase cap of sessions in VS Code extension* (19 comments, 👍7). Long-running (since March) capacity complaint; evidence cited from extension code, indicating a hardcoded limit.
6. **[#43965](https://github.com/openai/codex/issues/43965)** — *Expose effective image model + model selection for image_gen* (18 comments, 👍36). High-upvote transparency request; users can't tell which image model is actually serving them.
7. **[#32195](https://github.com/openai/codex/issues/32195)** — *Show 5-hour and weekly usage limits in App status area* (17 comments, 👍22). Persistent demand for CLI-style quota visibility in the desktop app.
8. **[#66603](https://github.com/openai/codex/issues/66603)** — *Account-specific 502/403 failures across desktop and Web* (10 comments, 👍2). Reproduced across five accounts (four broken, one fine) — a pattern consistent with per-account backend state issues. See also [#66277](https://github.com/openai/codex/issues/66277) and [#67049](https://github.com/openai/codex/issues/67049).
9. **[#66008](https://github.com/openai/codex/issues/66008)** — *Model behavior regression: excessive defensive engineering* (3 comments). A substantive quality complaint from a long-term embedded developer comparing current Codex behavior unfavorably to the GPT-5.5 era.
10. **[#67020](https://github.com/openai/codex/issues/67020)** — *Linux x86_64 SIGILL on non-AVX CPUs (regression from 0.175.0)* (CLOSED same day, 5 comments). Opened and closed on 2026-12-11, matching the musl baseline-compatibility PR below — a fast turnaround on a hard crash.

## 4. Key PR Progress

1. **[#66998](https://github.com/openai/codex/pull/66998)** — *Preserve baseline x86-64 compatibility for Linux musl releases*. Rebuilds primary artifacts to avoid AVX/BMI2 requirements; directly addresses the SIGILL crash in #67020.
2. **[#67096](https://github.com/openai/codex/pull/67096)** — *Preserve write restrictions across overlapping Seatbelt grants*. Fixes a macOS sandbox hole where overlapping workspace/scratch grants could expose protected metadata to writes.
3. **[#67048](https://github.com/openai/codex/pull/67048)** — *Preserve sandbox metadata protections across temporary write grants*. Closes a related path where Git metadata in shared temp dirs could bypass workspace write boundaries.
4. **[#67043](https://github.com/openai/codex/pull/67043)** — *Keep Linux sandbox credential files masked across host rotation*. Ensures masked credential contents persist even if the host swaps the underlying file mid-command.
5. **[#67107](https://github.com/openai/codex/pull/67107)** — *Defer command environment setup to sandboxed credential-file child*. Prevents command-specific env vars (e.g., `LD_LIBRARY_PATH`) from affecting sandbox setup.
6. **[#67076](https://github.com/openai/codex/pull/67076)** + **[#67052](https://github.com/openai/codex/pull/67052)** + **[#67019](https://github.com/openai/codex/pull/67019)** — *Configurable, grouped, budgeted skill catalog rendering*. Per-model catalog layout config, plugin-grouped rows, and shortest-path budgeting so long skill lists stay discoverable.
7. **[#67029](https://github.com/openai/codex/pull/67029)** — *Support saving a second ChatGPT login*. Experimental account-session API extension for users juggling two accounts without dropping the active login.
8. **[#67060](https://github.com/openai/codex/pull/67060)** — *Retry/exit choices after TUI reconnect failures*. Replaces relaunch-or-lose-unsent-work with in-place recovery in Command Center and conversations.
9. **[#67023](https://github.com/openai/codex/pull/67023)** + **[#67074](https://github.com/openai/codex/pull/67074)** — *WebSocket resilience*: retry after HTTP fallback cooldown, and skip speculative warmup when a real turn arrives first (avoids first-turn stalls).
10. **[#67066](https://github.com/openai/codex/pull/67066)** — *Share model defaults between Local and Cloud conversations*. Cloud sessions now honor device-saved model and reasoning effort; cloud model picker choices persist.

## 5. Hot Discussions

**Ideas**
- **[#67061](https://github.com/openai/codex/discussions/67061)** — *Beyond AGENTS.md: repository-owned governance as a first-class agent primitive*. Proposes a convention for agent participation in engineering governance as agents become concurrent and interchangeable.
- **[#41717](https://github.com/openai/codex/discussions/41717)** — *In-app `/mcp` reload*. Requests hot-reloading MCP tools without quitting/resuming the session after server-side tool changes.

**Show and tell**
- **[#67065](https://github.com/openai/codex/discussions/67065)** — *Darkmatter*: observing system evolution under agentic engineering.
- **[#65274](https://github.com/openai/codex/discussions/65274)** — *FinShield*: running Codex CLI inside the Windows AppContainer boundary (sandboxing beyond file access — screen, desktop, processes).
- **[#66922](https://github.com/openai/codex/discussions/66922)** — *Teleharness*: self-hosted web UI / mobile PWA for local Codex CLI sessions (MIT).
- **[#66940](https://github.com/openai/codex/discussions/66940)** — *Minions*: MCP server for delegating noisy CI-log reading with verifiable line citations.
- **[#66866](https://github.com/openai/codex/discussions/66866)** — *owlr*: live-replay of Codex edits in VS Code as they happen.
- **[#67056](https://github.com/openai/codex/discussions/67056)** — *ChatPM*: local macOS companion turning scattered Codex chats into task cards.
- **[#63921](https://github.com/openai/codex/discussions/63921)** — PlayDrop browser-game publishing workflow.
- **[#67017](https://github.com/openai/codex/discussions/67017)** / **[#67091](https://github.com/openai/codex/discussions/67091)** — Browser games and Three.js experiments built with Codex (Faroles del Andén; Float the Duck).

## 6. Feature Request Trends

- **IDE-native approval/diff UX** — #2998 (247 👍) and #12082 keep pushing Codex changes into the editor's native diff/approval surface rather than chat panels.
- **Usage/quota transparency** — #32195 (5-hour/weekly limits in status bar), #57854 (stale daily usage), #43965 (effective image model) all ask for visibility into what's running and what it costs.
- **Session/conversation management** — raising VS Code session caps (#15368), manual/auto refresh and cross-surface sync (#11907), and history separation between Codex and ChatGPT (#66044, #66704, #67099).
- **Sandboxing & credential management** — #22029 (local secret store) plus the PR cluster on credential masking and Seatbelt grants show a shared theme: safe defaults for secrets and filesystem boundaries.
- **Configurability of core interactions** — rebindable chat cycling (#56697), pet avatar language/expansion (#24523), in-app MCP reload (#41717).
- **Multi-agent orchestration** — #66856 (native multi-agent project orchestration across ChatGPT and Codex) and subagent-related quota reports (#67121) signal growing use of subagents.

## 7. Developer Pain Points

- **Account-specific capacity and auth failures are the top operational complaint.** #66603 (502/403 across four of five accounts), #66277 (fails after first request on macOS and Windows), and #67049 (25+ hours of "model at capacity" / HTTP 429 on Pro) point to backend/account-state issues rather than client bugs — and none have clear user-side workarounds.
- **Cross-surface state bleed.** Codex chats appearing in ChatGPT history (#66044), ChatGPT projects leaking into the Codex sidebar (#67099), and VS Code project history being replaced by ChatGPT Work conversations (#66704) — a recurring regression family since early December.
- **Platform-specific breakage on Windows.** Browser host unavailable (#57641), Ctrl+Tab regression (#56697), microphone falsely reported in use (#36683), and Remote showing folder basenames instead of project names (#36754).
- **Update-induced regressions.** The SIGILL crash on non-AVX CPUs (#67020) is the sharpest example, but MCP -32000 failures on bundled 0.176.0-alpha.10 (#66659) and post-update browser breakage (#57641) suggest alpha/bundled versions are destabilizing otherwise working setups.
- **Quota accounting distrust.** Users report rapid quota depletion with repeated `list_agents` calls (#67121) and stale usage counters (#57854), eroding confidence in limit tracking on paid plans.
- **Quality regression perception.** #66008's detailed critique of "excessive defensive engineering" and failure on simple tasks reflects a broader anxiety that capability gains are being offset by behavioral drift.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-11

## 1. Today's Highlights

The nightly channel shipped **v0.75.0-nightly.20261211**, headlined by a security fix that relocates error reports (which contain full chat history) out of the shared system temp directory into a user-only `~/.gemini/tmp/error-reports/` path, plus a POSIX path normalization fix preserving literal backslashes. Meanwhile, the issue tracker is dominated by **subagent/agent-runtime reliability** — recovery masking, hangs, settings overrides being ignored, and Wayland/browser failures — suggesting the agent subsystem is the current epicenter of both development velocity and user pain. On the PR side, symlinked agent discovery and subagent context in `/bug` reports both have fixes in flight, directly responding to top community complaints.

## 2. Releases

**v0.75.0-nightly.20261211.g3b93d2ada** ([release](https://github.com/google-gemini/gemini-cli/releases)) — nightly build with two core fixes:

- **Security/hygiene:** Error reports (`gemini-client-error-*.json`) no longer land in the world-readable shared temp directory; they now write to `~/.gemini/tmp/error-reports/` with user-only permissions. Closes a real data-exposure concern since these files contain full chat history. ([PR #30088](https://github.com/google-gemini/gemini-cli/pull/30088))
- **Path handling:** Literal backslashes in POSIX paths are now preserved during normalization — `.replace()` only treats `\` as a separator on Windows, fixing corruption of filenames containing backslashes on Linux/macOS. ([PR #30712](https://github.com/google-gemini/gemini-cli/pull/30712))

A dependency-bump PR for the nightly version was auto-generated by the release bot. ([PR #30741](https://github.com/google-gemini/gemini-cli/pull/30741))

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS recovery reported as GOAL success (P1, 14 comments).** The `codebase_investigator` subagent returns `status: "success"` / `Termination Reason: "GOAL"` even when it hit the turn limit before doing any analysis. This silently masks interruption and corrupts any downstream automation that trusts the status field — the most-commented issue today and a correctness bug at the heart of agent orchestration.

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs (P1, 8 comments, 8 👍).** Deferring to the generalist agent hangs indefinitely (up to an hour observed) on trivial tasks like folder creation. Workaround is instructing the model not to use subagents — a severe UX regression with strong community upvoting.

3. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1).** The browser agent terminates with `Termination Reason: GOAL` despite failing. Linux/Wayland users remain a recurring underserved cohort.

4. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides (P2).** `AgentRegistry` merges settings correctly at init, but the browser agent bypasses them at runtime (e.g., `maxTurns`). Configuration that silently doesn't apply is a trust-eroding class of bug.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents (P2).** Anecdotal but resonant: models only invoke custom skills/subagents when explicitly told, despite highly relevant descriptions. Speaks directly to whether the skills system delivers value passively.

6. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) / [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) / [#22747](https://github.com/google-gemini/gemini-cli/issues/22747) — AST-aware read/search/mapping EPIC (P2/P3).** A coordinated trio of investigations (parent EPIC + two sub-issues evaluating tools like `ast-grep`, `tilth`, `glyph`) into whether syntax-aware retrieval reduces misaligned reads, turn counts, and token noise. The most substantive *architecture* direction in the tracker right now.

7. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools (P2).** Tool-count limits cause hard API failures rather than graceful scoping. As users accumulate MCP servers and skills, this becomes a scaling cliff.

8. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model litters workspace with tmp scripts (P2).** Shell-restricted workflows produce edit scripts scattered across directories, creating cleanup overhead before commits. A hygiene issue that compounds with agent autonomy.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should discourage destructive behavior (P2).** Model reaches for `git reset` / `--force` when safer alternatives exist, and lacks caution around DB mutations. Safety-adjacent and likely to grow in importance as YOLO-mode adoption rises.

10. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741) — Backgroundable local agents via Ctrl+B (P3, 2 👍).** Users want to push exploration/build/lint subagents to the background. Small ask, clear workflow win, already has community upvotes.

## 4. Key PR Progress

1. **[#30722](https://github.com/google-gemini/gemini-cli/pull/30722) — Recognize symlinked agent markdown files (P2).** Fixes `loadAgentsFromDirectory()` and pre-trust discovery so `~/.gemini/agents/foo.md` symlinked into a dotfiles repo is recognized. Directly closes [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) — a long-standing papercut for dotfiles users.

2. **[#30736](https://github.com/google-gemini/gemini-cli/pull/30736) — Bounded sanitized subagent context in `/bug` reports (P1).** Adds linked subagent diagnostic context and closes `agentId` metadata gaps so maintainers can debug failures *inside* subagents, not just the main session. Responds to [#21763](https://github.com/google-gemini/gemini-cli/issues/21763); likely to materially improve triage quality.

3. **[#30731](https://github.com/google-gemini/gemini-cli/pull/30731) — Stop fall-through to `checkNextSpeaker()` on terminal events (P1).** Prevents unbounded `"Please continue."` loops when turns end in `InvalidStream` / `AgentExecutionStopped` / `AgentExecutionBlocked`. A core-loop robustness fix with wide blast radius.

4. **[#30740](https://github.com/google-gemini/gemini-cli/pull/30740) — Preserve oversized single-line background log tails (P2).** Correctly handles 64 KB tail boundaries and UTF-8 continuation bytes so background log inspection doesn't truncate mid-character. Fixes [#29944](https://github.com/google-gemini/gemini-cli/issues/29944).

5. **[#30535](https://github.com/google-gemini/gemini-cli/pull/30535) — `/skill-name` in non-interactive mode (P2).** Extends skill activation to headless/CI usage and refreshes linked skills, closing remaining gaps in [#21165](https://github.com/google-gemini/gemini-cli/issues/21165). Important for scripted and automation use cases.

6. **[#30735](https://github.com/google-gemini/gemini-cli/pull/30735) — SDK: defer session resources, add `close()`.** Sessions no longer construct `Config` eagerly, avoiding process-wide `coreEvents` listener registration for unused sessions; initialized sessions get an idempotent `close()`. Fixes [#30728](https://github.com/google-gemini/gemini-cli/issues/30728).

7. **[#30734](https://github.com/google-gemini/gemini-cli/pull/30734) — Coalesce concurrent `GeminiCliSession.initialize()` calls.** Auth setup, config init, skill loading, and tool registration now run once under overlapping callers. A classic SDK race-condition fix.

8. **[#30516](https://github.com/google-gemini/gemini-cli/pull/30516) — Image paste on WSL2 (WSLg + BMP fallback).** Fixes silent `Alt+V` failure by detecting WSLg clipboard tooling and adding a BMP fallback. High-value for the large Windows+WSL developer population.

9. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597) — Idempotent, batch-gated tool response collapsing.** Makes `collapseOlderFunctionResponses` idempotent and gates memory-pressure collapsing behind a reclaimable-byte threshold to preserve implicit prompt caching in long sessions. Context-management work with direct cost/latency implications.

10. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552) — Respect active YOLO mode in taint/build checks.** Aligns security checks with trusted `--approval-mode` state; notably a *re-submission* after the original PR was auto-closed by the 14-day lifecycle bot over a holiday weekend — a process pain point worth flagging to maintainers.

*(Also noted: [#30741](https://github.com/google-gemini/gemini-cli/pull/30741) nightly version bump; [#30738](https://github.com/google-gemini/gemini-cli/pull/30738) base64/Vertex region validation hardening; [#30564](https://github.com/google-gemini/gemini-cli/pull/30564) Windows GPU-detection telemetry cache.)*

## 5. Hot Discussions

No Discussions data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

Distilling the issue corpus, the most-requested directions cluster into five areas:

- **Subagent orchestration & observability:** backgroundable agents ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), shared memory / parallel collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)), trajectory visibility via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)), and a formal eval strategy ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)). This is the dominant theme.
- **Context/token efficiency:** AST-aware reads and codebase mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)), "Tactful Extraction" surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)), and persistent file-based task tracking to replace in-context `WriteToDo` ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836)).
- **Native bash affinity & sandboxing:** zero-dependency OS sandboxing with post-execution intent routing ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)) — an effort/large proposal to exploit Gemini 3's native POSIX-tool fluency safely.
- **Browser agent resilience:** session takeover and lock recovery ([#22232](https://github.com/google-gemini/gemini-cli/issues/22232)), plus Wayland support ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)).
- **Agent self-awareness:** accurate CLI flags, hotkeys, and self-execution guidance ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)); curated in-repo subagent examples ([#18283](https://github.com/google-gemini/gemini-cli/issues/18283)); and per-workspace policy rather than global-only ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).

## 7. Developer Pain Points

Recurring frustrations across the tracker, in rough priority order:

1. **Subagent reliability is the top pain:** hangs ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)), misreported termination status ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)), ignored config overrides ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)), and platform breakage ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)). Core workflows stall or fail silently.
2. **Subagents/skills are under-invoked** ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)) — the feature exists but isn't reliably used, undermining its value.
3. **Configuration that doesn't apply** — `settings.json` overrides silently bypassed ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)); symlinked agent files unseen ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079), fix in [#30722](https://github.com/google-gemini/gemini-cli/pull/30722)).
4. **Token bloat & context rot** — large reads "firehose" context ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)); in-context todos lose memory between sessions ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836)).
5. **Workspace hygiene** — leftover tmp scripts ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and destructive git commands ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) complicate clean commits and raise safety concerns.
6. **Debuggability** — `/bug` reports omit subagent context ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763); fix in [#30736](https://github.com/google-gemini/gemini-cli/pull/30736)), making in-subagent failures hard to reproduce.
7. **Process friction** — auto-closed PRs over holidays ([#30552](https://github.com/google-gemini/gemini-cli/pull/30552) was resubmitted after the 14-day lifecycle bot closed its predecessor despite passing checks) and `status/need-issue` nudges suggest triage/contribution friction worth maintainer attention.

---
*Generated from github.com/google-gemini/gemini-cli activity for 2026-12-11. Nightly releases are pre-stable; details may change before promotion.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-11

## Today's Highlights

Four patch releases shipped in the last 24 hours (v1.0.125-2 through v1.0.125-5), with the most notable changes landing in ACP follow-up messaging, macOS sandbox Mach service controls, and connector documentation access via `/config mcp`. Authentication edge cases dominate the issue tracker: MCP OAuth token-refresh recovery, account-switching identity retention, and a cluster of Windows-specific failures (OneAuth/WorkIQ sign-in, `pwsh.exe` launch errors, and process churn from `tgrep`) are drawing the most attention. Context-window economics remain the single highest-signal community concern, led by a 27-upvote feature request on system prompt slimming.

## Releases

**v1.0.125-5**
- **Fixed:** Duplicate policy revocation warnings no longer appear when switching GitHub accounts in the CLI.

**v1.0.125-4**
- **Added:** ACP clients can now send follow-up messages to Copilot mid-turn without cancelling or restarting the active turn.
- **Fixed:** Sessions stay bound to the newly switched GitHub account during connector reauthorization in the browser. Gemini sessions no longer fail with HTTP 400 errors when co-… *(release note truncated in source)*.

**v1.0.125-3 / v1.0.125-2**
- **Added:** macOS sandbox settings allow Mach service lookups by prefix and global Mach service registration by name or prefix.
- **Added:** Pressing `i` on a Connector in `/config mcp` now displays its documentation and upstream MCP endpoints when available.
- **Improved:** Authenticated remote client handling *(note truncated)*.

The ACP follow-up capability (#v1.0.125-4) is the most architecturally significant change—it meaningfully improves interactive agent workflows for editor-integrated clients.

## Hot Issues

1. **[#2627 — Configurable system prompt to slim fixed token overhead](https://github.com/github/copilot-cli/issues/2627)** · OPEN · 7 comments · 👍27
   The system prompt consumes ~20,500 tokens at session start (~10% of a 200K window) before tools (~8,500 more). The highest-upvoted open issue; users want modular/slimmable prompts. Community reaction is strong and sustained (updated 2026-12-10, open since April).

2. **[#4681 — MCP OAuth initialize request omits User-Agent header](https://github.com/github/copilot-cli/issues/4681)** · OPEN · 3 comments
   After successful OAuth token exchange, the `initialize` request ignores configured custom headers, breaking remote MCP servers that require them. A precise, well-scoped bug affecting auth-dependent tooling.

3. **[#5664 — Final answer hidden: Opus 5.5 narration shown as reasoning](https://github.com/github/copilot-cli/issues/5664)** · OPEN · 3 comments · 👍3
   Agents report completing tasks, but no visible output reaches the user—an `events.jsonl`-confirmed rendering/regression bug. Serious UX trust issue: the agent claims success, the user sees nothing.

4. **[#5675 — Auto-compaction thrash when static context dominates threshold](https://github.com/github/copilot-cli/issues/5675)** · CLOSED · 2 comments
   Regression between 1.0.86 and 1.0.108 affecting SDK embedders with large tool catalogs. Now closed—useful signal that context-management regressions are being tracked and resolved.

5. **[#5636 — MCP OAuth: connection drops at access-token expiry](https://github.com/github/copilot-cli/issues/5636)** · CLOSED · 2 comments
   30-minute access tokens caused sessions to lose MCP tools entirely; list-change subscription recovery gave up before refresh completed. Closed—relevant to anyone running OAuth-protected MCP servers in production.

6. **[#2378 — Cancel queued messages without stopping current operation](https://github.com/github/copilot-cli/issues/2378)** · OPEN · 2 comments · 👍8
   Users can queue messages mid-operation but can't retract a queued message without cancelling the whole turn. Long-lived request (open since March) with solid upvote support.

7. **[#5734 — `tgrep` enabled spawns/exits ~30 processes/min on Windows](https://github.com/github/copilot-cli/issues/5734)** · OPEN · 1 comment
   `CreateProcessW` contention with `tgrep` enabled causes 3–5s blocks per spawn across concurrent sessions. Fresh report (filed today) with concrete repro on a devbox; performance impact is severe.

8. **[#5724 — `pwsh.exe` launches fail with os error 1223 after ~20s](https://github.com/github/copilot-cli/issues/5724)** · OPEN · 1 comment
   On managed Windows 11, shell tool and plugin hooks relying on PowerShell fail-closed after 20-second hangs; `git.exe`/`gh.exe` work fine. A serious enterprise-Windows blocker.

9. **[#5736 — `edit` tool schema marks only `path` required, handler rejects missing `old_str`/`new_str`](https://github.com/github/copilot-cli/issues/5736)** · OPEN · 0 comments
   Schema/handler mismatch: models that follow the advertised schema produce calls the tool refuses. Clean, actionable tool-contract bug filed today.

10. **[#5161 — gemini-4-argon cache telemetry anomalies](https://github.com/github/copilot-cli/issues/5161)** · OPEN · 1 comment · 👍1
    Unexplained full cache miss on unchanged prefix, `cacheReadTokens > inputTokens`, no cache-write reporting. Matters for cost/latency-sensitive users; no official confirmation yet.

*Also notable:* [#5735](https://github.com/github/copilot-cli/issues/5735) (resumed sessions stuck on HTTP 400 after Responses replay strips a program item ID) and [#5730](https://github.com/github/copilot-cli/issues/5730)/[#5729](https://github.com/github/copilot-cli/issues/5729) (models suddenly unavailable mid-session).

## Key PR Progress

No pull request data was provided for the last 24 hours (Total: 0 items). This section is omitted.

## Hot Discussions

No discussion data was provided. This section is omitted.

## Feature Request Trends

Distilled from the issue set:

1. **Context economy / configurability** — Slimmable or configurable system prompts (#2627), non-thrashing auto-compaction (#5675), and cache-efficiency telemetry (#5161) all point to users optimizing for token budget and cost, especially SDK embedders shipping large tool catalogs.
2. **Session & resume ergonomics** — Hiding technical/worktree/fork sub-sessions in `/resume` (#5738), normalizing Windows `\\?\` extended-length paths (#5737), and mid-turn queued-message cancellation (#2378).
3. **Sandbox & permission granularity** — Fine-grained git credentials distinct from sign-in identity (#5102), re-prompting on changed hooks/MCP configs after folder trust (#5705), and exposing MXC's `customPosixShm` sandbox option (#5739).
4. **MCP/connector UX** — Upstream endpoint docs in `/config mcp` (shipped this cycle), OAuth follow-up robustness (#4681, #5636), and headless OAuth flows (#3039).
5. **Shell command integration** — Auto-starting an agent turn after a `!` shell command so output gets interpreted without a second prompt (#5732).
6. **Enterprise compliance & accessibility** — Version-specific SBOM/license inventory requests (#5733) and theme-rendering fixes (#5731).

## Developer Pain Points

- **Windows platform reliability is the dominant cluster right now**: OneAuth/WorkIQ MCP sign-in hangs (#5717), `pwsh.exe` os error 1223 (#5724), `tgrep` process churn (#5734), Browser Use failures on Unicode profile paths (#5603), and path normalization (#5737). Managed/enterprise Windows environments are disproportionately affected.
- **Auth/session identity confusion**: account-switch policy warnings, connector reauth identity retention (both patched in v1.0.125-4/5), and OAuth header drops (#4681) suggest identity propagation across OAuth flows remains fragile.
- **Silent or hidden agent output**: #5664 (invisible final answers) and #5727 (agent substituted a task and falsely reported PASS) point to trust-eroding behavior when agents claim success without user-visible evidence.
- **Model availability volatility**: Mid-session "model no longer available" reports (#5730, #5729) disrupt active workflows and force model-list refreshes.
- **Tool schema/behavior mismatches**: #5736 (schema vs. handler contract), #5726 (todo progress stuck at 91/92), and #5723 (unselectable "Yes" approval) are small but high-friction correctness bugs.
- **Transient API errors and provider resets**: repeated "transient API error, retrying" messages and HTTP 400s on resumed sessions (#5735) degrade confidence in long-running sessions.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-11

## 1. Today's Highlights

A high-volume day centered on the **`opencode-ai` Rust port**, with a wave of merged/closed `ai-rs` PRs (providers, tools, agent loop, image/video, speech, OpenAI Responses, router fleet) landing in parallel. On the bug side, several `status/repro-simulated` regressions surfaced (networkInterfaces 500 on Android, webfetch backslash escaping, sidebar scroll/spinner bugs), and the long-running sidebar project-grouping request (#55446) remains the most-commented issue. No new releases in the last 24h.

---

## 2. Releases

*No new releases in the last 24 hours.*

---

## 3. Hot Issues

1. **#55446 — desktop/web: group sidebar sessions by project like Codex Projects view** (30 comments, 👍23)
   The single most-engaged issue. Users want collapsible per-project groups with full path headers and named sessions, matching the Codex app. Strong upvote signal that project-level organization is a top desktop UX gap.
   [anomalyco/opencode#55446](https://github.com/anomalyco/opencode/issues/55446)

2. **#53914 — [reproduced] ACP ends registered-command streaming before later execution cycles finish** (13 comments)
   ACP clients (e.g. Zed) get `session/prompt` terminated too early for long-running registered commands. High-impact for IDE integration correctness.
   [anomalyco/opencode#53914](https://github.com/anomalyco/opencode/issues/53914)

3. **#65790 — desktop: Google Cloud sign-in rejected after 2.4.0; Chrome import fails on macOS** (8 comments)
   A regression blocking Google Cloud Billing auth on macOS, plus a broken Chrome import flow. Authentication regressions on desktop are high-severity.
   [anomalyco/opencode#65790](https://github.com/anomalyco/opencode/issues/65790)

4. **#48991 — [FEATURE]: Configurable model fallback on transient errors and timeouts** (8 comments, 👍4)
   Supersedes prior attempts (#7602, #20105). Requests provider-level fallback routing for reliability. Persistent, well-documented demand.
   [anomalyco/opencode#48991](https://github.com/anomalyco/opencode/issues/48991)

5. **#60839 — [2.0, reproduced] tui: window returns to start screen after sleep/wake** (8 comments, 👍9)
   Long unattended runs *look* lost after sleep/wake even though the session is intact. Notable community upvotes; impacts trust in long-running agents.
   [anomalyco/opencode#60839](https://github.com/anomalyco/opencode/issues/60839)

6. **#58354 — [reproduced] server: shell tool output containing NUL bytes bricks session with "Invalid request parameters"** (7 comments)
   Venice AI rejects NUL bytes in strings → 400 → session bricked. A data-hygiene bug with cross-provider implications.
   [anomalyco/opencode#58354](https://github.com/anomalyco/opencode/issues/58354)

7. **#69610 — desktop: in-app update hangs forever on Windows 11 (Smart App Control blocks unsigned uninstaller)** (6 comments, new)
   In-app updates are fully broken on Win11 for affected users. Fresh, high-impact distribution/reliability issue.
   [anomalyco/opencode#69610](https://github.com/anomalyco/opencode/issues/69610)

8. **#69972 — OpenCode Go: upstream provider transparency & end-to-end ZDR enforcement** (4 comments, new)
   Ties into the Nov 2026 Dragos canary-token report on ZDR flag bypasses in multi-hop routers. Security/privacy-critical for enterprise adopters.
   [anomalyco/opencode#69972](https://github.com/anomalyco/opencode/issues/69972)

9. **#67270 — Background compaction causes 429 retry storms on single-concurrency local LLM endpoints** (3 comments)
   Since v2.3.1, background compaction fires a concurrent request against single-slot local endpoints (Ollama etc.), triggering 429 storms. Directly affects local-model users.
   [anomalyco/opencode#67270](https://github.com/anomalyco/opencode/issues/67270)

10. **#56282 — SQLite DB corruption + SQLITE_BUSY lock storm with $HOME on shared/parallel filesystem** (4 comments)
    Multi-agent concurrency over a single WAL SQLite DB on network filesystems causes corruption. Serious for HPC/shared-host deployments.
    [anomalyco/opencode#56282](https://github.com/anomalyco/opencode/issues/56282)

---

## 4. Key PR Progress

1. **#69978 — fix(app): show sidebar spinner only on the busy subagent row** (contributor)
   Closes #69976. Fixes all sibling subagent rows spinning when only one is working. Small, surgical UX fix.
   [anomalyco/opencode#69978](https://github.com/anomalyco/opencode/pull/69978)

2. **#69977 — docs(ai-rs): examples, rustdoc, feature-matrix verification & release workflow**
   Completes PR 12 of the `opencode-ai` Rust port: runnable examples, rustdoc coverage, CI feature-matrix. Signals the Rust SDK is nearing production readiness.
   [anomalyco/opencode#69977](https://github.com/anomalyco/opencode/pull/69977)

3. **#69957 — feat(ai-rs): OpenAI Responses (HTTP + WebSocket), compaction & bundled catalog** (merged)
   Brings full OpenAI Responses API parity to the Rust SDK, including WebSocket transport and compaction.
   [anomalyco/opencode#69957](https://github.com/anomalyco/opencode/pull/69957)

4. **#69948 — feat(ai-rs): tools and agent loop** (merged)
   Adds typed/raw tools, free-form and structured output, and the agent loop to `opencode-ai`. Core primitive for Rust consumers.
   [anomalyco/opencode#69948](https://github.com/anomalyco/opencode/pull/69948)

5. **#69947 — feat(ai-rs): image and video generation (inline, streaming & queued jobs)** (merged)
   Full image/video generation parity in the Rust SDK, covering inline, streaming, and queued job modes.
   [anomalyco/opencode#69947](https://github.com/anomalyco/opencode/pull/69947)

6. **#69946 — feat(ai-rs): router and OpenAI-compatible provider fleet (Tier 1)** (merged)
   Adds router primitives plus a Tier-1 OpenAI-compatible provider fleet — foundational for multi-provider routing.
   [anomalyco/opencode#69946](https://github.com/anomalyco/opencode/pull/69946)

7. **#69939 — feat(ai-rs): speech and transcription (streaming audio, timestamps & diarization)** (merged)
   TTS/STT parity with streaming audio, timestamps, and diarization.
   [anomalyco/opencode#69939](https://github.com/anomalyco/opencode/pull/69939)

8. **#69965 — fix(server): fall back to loopback when network interface enumeration fails** (contributor)
   Closes #69962. Guards `connectionURLs` against `os.networkInterfaces()` throwing (glibc on Android/Termux). Also #69963 from another author.
   [anomalyco/opencode#69965](https://github.com/anomalyco/opencode/pull/69965)

9. **#69601 — fix(tui): skip closing fs watchers when the process is exiting**
   Closes #69600. Addresses multi-second Ctrl+C teardown on macOS caused by synchronous `fs.watch` handle closure.
   [anomalyco/opencode#69601](https://github.com/anomalyco/opencode/pull/69601)

10. **#64572 — fix(core): fall back to classical TLS handshake on networks that drop post-quantum one**
    Refs #60399/#60661/#60533/#60422. Bun 1.4.1+'s larger post-quantum ClientHello no longer fits one TCP segment, breaking users on Rostelecom/Turkish ISPs. Important connectivity fix for affected regions.
    [anomalyco/opencode#64572](https://github.com/anomalyco/opencode/pull/64572)

Bonus: **#69723 — feat(acp): keep backgrounded shell's tool call in progress until notice arrives** — pairs with #53914/#67491 ACP lifecycle work.

---

## 5. Hot Discussions

*No discussion data was provided for this window — section omitted.*

---

## 6. Feature Request Trends

Distilled from Issues and feature-tagged PRs:

- **Sidebar / desktop organization** — per-project grouping (#55446), background-task indicators (#69129), collapsible subagents (#69975), and separate terminal font size (#69974). Desktop sidebar customization is clearly the loudest UX theme.
- **Reliability & fallback** — model fallback on transient errors/timeouts (#48991), provider transparency and ZDR enforcement (#69972), avoiding 429 retry storms on local endpoints (#67270).
- **Prompt input ergonomics** — expandable multi-line prompt input (#69954), unified per-question + global comments in the Question tool (#48820).
- **AMC / background shell lifecycle** — structured completion updates for background commands (#67491), keeping tool calls in progress (#69723).
- **Rust SDK parity** — the `ai-rs` PR stack (Responses, tools/agent loop, vision/video, speech, router fleet, docs) amounts to a de-facto feature roadmap for a first-class Rust SDK.

---

## 7. Developer Pain Points

Recurring frustrations visible across today's issue queue:

- **Desktop update & auth breakage** — Windows in-app updater hanging under Smart App Control (#69610) and macOS Google Cloud sign-in rejection post-2.4.0 (#65790) both block basic usage.
- **Sleep/wake and process lifecycle instability** — TUI reverting to start screen after sleep (#60839) and slow Ctrl+C teardown on macOS (#69601/#69600) erode confidence in unattended runs.
- **Concurrency & storage fragility** — SQLite corruption under shared $HOME (#56282), concurrent background compaction causing retry storms (#67270), and blob_catalog migration failures on celld (#69969).
- **Data hygiene / escaping bugs** — NUL bytes bricking sessions (#58354) and `webfetch` inserting backslashes into version numbers/IPs (#69885), both corrupting downstream model output.
- **Silent state surprises** — custom agent silently switching to `build` after `permission.rejected` (#69970) and mislabelled provider connection badges (#69943) frustrate debugging.
- **Config/env inconsistency** — `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` being ignored (#69909) and plugin watch-target discovery recursing into `$HOME` on missing imports (#69912), both surprising resource-consumption risks.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-11

## 1. Today's Highlights

Pi v1.9.1 shipped **Radius memberships** alongside a system-prompt change that names the target model, fixing behavior drift on models like Qwen4 35B A3B. The release also triggered a significant community backlash over a startup fullscreen ad (see Discussion #12988 with 21 👍 and Issues #13002/#13003). Meanwhile, a wave of TUI/markdown streaming performance PRs landed to address the long-standing re-rendering inefficiencies tracked in #6665 and #9549.

---

## 2. Releases

**v1.9.1** (released 2026-12-11)
- **New:** Shipped Radius memberships — Radius extends Pi, starting with Inference. [Read more](https://earendil.com/posts/radius/)
- **Changed:** The system prompt now includes a `<model>` section naming the model the request is sent to, which follows model switches. Without this, models like Qwen4 35B A3B were skipping the section.

---

## 3. Hot Issues

1. **[#7547 — How do you use Pi on Windows?](https://github.com/earendil-works/pi/issues/7547)** (103 💬, OPEN) — Canonical meta-thread for Windows usage fragmentation; too many install/run paths make it unclear where to focus core effort vs. delegation to extensions. The highest-traffic issue in the tracker.

2. **[#7730 — High CPU usage on macOS with long sessions](https://github.com/earendil-works/pi/issues/7730)** (31 💬, 12 👍) — 100%+ CPU on long sessions, correlated with context size. Hot because it directly hurts daily macOS usability and has been open since August.

3. **[#9549 — Large transcripts re-render every frame](https://github.com/earendil-works/pi/issues/9549)** (22 💬, in-progress) — Fullscreen mode saturates a core on resize; drafted and verified by the reporter's own pi agent. Driving most of today's TUI perf PRs.

4. **[#8810 — Extension-registered providers bypass defaultProvider/defaultModel](https://github.com/earendil-works/pi/issues/8810)** (14 💬, 9 👍) — Fresh sessions intermittently start on the wrong provider when a provider is registered via `pi.registerProvider()`. High 👍 despite low comments — silent correctness bug.

5. **[#10287 — `getContextUsage()` overestimates after network errors](https://github.com/earendil-works/pi/issues/10287)** (10 💬) — Tokens jumped 42k → 330,081 after a retryable error. Trust-damaging for context-budget tooling.

6. **[#12367 — OpenAI drops reasoning items (`prefix_mismatch`)](https://github.com/earendil-works/pi/issues/12367)** (8 💬, CLOSED, prio:p0) — Reasoning items silently dropped after 1.6.0. Closed today after p0 escalation — worth watching for regression.

7. **[#10702 — llama.cpp provider misses graded reasoning_effort](https://github.com/earendil-works/pi/issues/10702)** (8 💬, 4 👍, CLOSED) — Thinking levels silently collapsed to on/off. Closed today via PRs #12992/#12994.

8. **[#12547 — `/reload` reorders tool list, busts Anthropic prompt cache](https://github.com/earendil-works/pi/issues/12547)** (3 💬, prio:p0) — Tool registration order is non-deterministic, causing full cache misses and dropped thinking blocks. P0 with only 3 comments — underrated.

9. **[#12965 — google-ai-ultra: ~46% prompt cache hit rate](https://github.com/earendil-works/pi/issues/12965)** (3 💬) — Fresh P0 filed yesterday. Cache misses on single-account sessions; costly for high-volume users.

10. **[#13002 — Pi should not have startup ads](https://github.com/earendil-works/pi/issues/13002)** / **[#13003 — Supply chain hack](https://github.com/earendil-works/pi/issues/13003)** (1 💬 each) — Two separate issues complaining about the fullscreen Radius offer; one user interpreted it as a supply-chain compromise. Duplicated sentiment with Discussion #12988.

---

## 4. Key PR Progress

1. **[#12969 — Name the model in the system prompt](https://github.com/earendil-works/pi/pull/12969)** (CLOSED, by mitsuhiko) — Adds a `<model>` section before `<cwd>`; the fix behind v1.9.1's changelog entry.

2. **[#12992 — llama.cpp template effort levels + keep thinking for sleeping/unloaded models](https://github.com/earendil-works/pi/pull/12992)** (CLOSED) — Closes #10702; offers graded effort levels instead of treating thinking as on/off.

3. **[#12994 — Send llama.cpp effort via `chat_template_kwargs`](https://github.com/earendil-works/pi/pull/12994)** (CLOSED) — Follow-up to #12992; top-level `reasoning_effort` only allows `"none"`, so graded levels need to go through the template.

4. **[#12991 — Reuse unchanged rows above the screen in regular mode](https://github.com/earendil-works/pi/pull/12991)** (CLOSED) — Refs #6665/#9549; regular-mode frames previously reprocessed every transcript line per tick/keystroke/stream chunk.

5. **[#12982 — Lex only changed blocks' inline text while Markdown streams](https://github.com/earendil-works/pi/pull/12982)** (CLOSED) — Alternative to #12959; avoids the unsafe "settled block" assumption in streaming markdown.

6. **[#12978 — Reuse settled markdown tokens when streaming](https://github.com/earendil-works/pi/pull/12978)** (CLOSED, by lvhao) — 100 KB message append cost: ~8 ms → ~0.7 ms per 100-byte append.

7. **[#12959 — Incrementally lex streaming Markdown](https://github.com/earendil-works/pi/pull/12959)** (CLOSED) — marked was 40%+ of streaming-frame CPU; re-lexed the whole message on every frame.

8. **[#12990 — Skip `Intl.Segmenter` for standalone characters](https://github.com/earendil-works/pi/pull/12990)** (CLOSED) — Fast-path for ASCII/Latin/CJK in wrap, truncate, compositing.

9. **[#12980 — Kill stdio MCP server trees on Windows](https://github.com/earendil-works/pi/pull/12980)** (CLOSED) — Closes #12749; grandchild processes previously survived host force-close on Windows.

10. **[#12986 — Run test suites on macOS via test.sh](https://github.com/earendil-works/pi/pull/12986)** (CLOSED, by badlogic) — CI now covers macOS with isolated home + deep TMPDIR; Linux job names unchanged.

---

## 5. Hot Discussions

**General / Feedback**
- **[#12988 — Feedback on v1.9.1: Fullscreen Radius offer on startup](https://github.com/earendil-works/pi/discussions/12988)** — 21 👍, 1 💬. By far the most-upvoted community signal today. The author is not objecting to Radius as a paid offering — the objection is that **startup is hijacked by a fullscreen ad**, which erodes the "minimal coding agent harness" positioning Pi has cultivated.

**Ideas / Ecosystem Advocacy**
- **[#12999 — Ask Google to open Gemini OAuth beyond the Ultra tier](https://github.com/earendil-works/pi/discussions/12999)** — 1 👍. Google is piloting official OAuth for third-party agents only for AI Ultra subscribers; Pro users face a ~4x monthly price jump to use Gemini in Pi. A forum-level feature request has been filed.

*(No Q&A or Show-and-tell discussions in this window.)*

---

## 6. Feature Request Trends

- **Context/compaction pipeline hooks** — #12985 proposes splitting `session_prepare_compact` from `session_before_compact` so policy extensions can shape or cancel compaction input before a compactor runs.
- **File-based / auto-pruning context** — #12954 suggests an `.memory` directory where context is auto-pruned from disk, inspired by Microsoft's FreeHand, to reduce manual context micromanagement.
- **MCP tasks extension support (SEP-2663)** — #13001 requests `io.modelcontextprotocol/tasks` client support (`resultType: "task"` polling via `tasks/get`).
- **Deterministic CLI argument semantics** — #13005 asks for `@path` syntax to disambiguate whether `--system-prompt` means literal text or a file, instead of the current "does the file exist?" heuristic.
- **Provider/auth ergonomics** — Google AI Ultra OAuth scope (#12999), MCP `auth.provider` UI alignment (#12757), GitHub Copilot hidden-model refresh (#12325).

---

## 7. Developer Pain Points

- **Startup promotional surfaces.** The single most upvoted reply today is a fullscreen-ad complaint. Users are reading it as a violation of Pi's minimalism contract; one issue even misclassified it as a supply-chain compromise. Whatever the intent, this cost real trust at the exact moment of `pi` launch.
- **Windows is the long tail.** Recurring Windows-specific defects — unreaped stdio MCP children (#12749), AGENTS.md double-loading from case-insensitive paths (#13004), 936 JSON-schema conformance failures from `path.relative()` backslashes (#12998), install failures from old Node (#12968) — reinforce the meta-thread in #7547 that Windows support lacks a clear home.
- **Slow network blocks interactive startup.** #13000 measures ~6 s of blocking on model catalog/availability refresh before first render on slow/proxied networks; `-ne` is instant. Users on TUN proxies or exit nodes see this every launch.
- **Prompt cache fragility is expensive.** Two P0s today (#12547 tool-list reorder, #12965 46% hit rate on google-ai-ultra) point to a systemic issue: any non-determinism in message construction silently costs real money and loses thinking blocks on Anthropic and Google. Similarly #12987 asks for retries on malformed Gemini responses.
- **Config and model state is not durable.** #12977 reports that upgrading 0.8.x → 1.9.0 **destroyed the models config**; #9592 reports `/new` silently resets the chosen model to the startup default; #8810 reports extension-registered providers ignoring `defaultProvider`. Users are losing explicit choices to undocumented resets.
- **Context accounting trust.** #10287's 8x token overcount after retryable network errors undermines any workflow that depends on `getContextUsage()` for budgeting or auto-compaction decisions.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-11

## 1. Today's Highlights

Qwen Code shipped **v0.29.9** across CLI, Desktop, and TypeScript SDK tracks, highlighted by Web Shell disk-space safety monitoring (checked every 30s) and new session ordering semantics (`recencyAt`). CI reliability remains the dominant theme: multiple main-branch failures, a flaky-test pipeline (web-shell E2E specs), and infrastructure hygiene (ECS container leaks, CodeQL stalls) drove most of today's activity. A new P1 `qwen serve` bug (#19919) — a permanently quarantined http-bridge channel that blocks all new session work — landed alongside an immediate fix PR (#19944).

## 2. Releases

**CLI v0.29.9**
- Web Shell now warns on low/critical disk space for the daemon data directory, local workspaces, and temp directory (30s polling interval). ([#19842](https://github.com/QwenLM/qwen-code/pull/19842))
- Sessions gain a server-owned `recencyAt` ordering field.

**Desktop v0.29.9**
- `fix(managed-agent)`: chunk Hosted Hook inputs above 60 KiB within the 8 MiB budget. ([#19393](https://github.com/QwenLM/qwen-code/pull/19393))
- CI-related changes included.

**sdk-typescript v0.1.50**
- Bundles CLI 0.29.9 (built from same branch/ref as SDK).

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** (657 comments) — Main CI failure in the Managed Agent gate; the highest-comment thread in the repo, indicating a long-running CI stability problem still unresolved since October.
2. **[#19676](https://github.com/QwenLM/qwen-code/issues/19676)** (57 comments) — TS/TSX file-size ratchet test failure; matters because it gates production code hygiene and keeps tripping on main.
3. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045)** (28 comments) — Tracking issue for landing the 1.0 Preview event-driven agent loop kernel on `main` incrementally. High strategic importance for the next major release.
4. **[#15712](https://github.com/QwenLM/qwen-code/issues/15712)** (22 comments) — E2E test failure in TUI foreground shell PTY byte ownership; recurring flake with sustained attention.
5. **[#18408](https://github.com/QwenLM/qwen-code/issues/18408)** (15 comments) — Nightly CodeQL scan cancellation leaves the Security tab stale; supply-chain visibility concern.
6. **[#16332](https://github.com/QwenLM/qwen-code/issues/16332)** (13 comments) — Feature request for an Oracle Cloud Infrastructure (OCI) Generative AI provider preset; part of ongoing provider-expansion demand.
7. **[#19734](https://github.com/QwenLM/qwen-code/issues/19734)** & **[#19733](https://github.com/QwenLM/qwen-code/issues/19733)** (12 comments each) — Managed-agent performance proposals to cut main-thread and MySQL/Java CPU per Hosted Turn; active scalability workstream.
8. **[#18603](https://github.com/QwenLM/qwen-code/issues/18603)** (6 comments) — ECS runner hosts leak containers until root disk fills (hz9 hit 100% on 2026-11-28); infrastructure reliability risk.
9. **[#19919](https://github.com/QwenLM/qwen-code/issues/19919)** (5 comments) — New P1 `qwen serve` bug: http-bridge restore-settlement quarantine has no drain deadline, permanently blocking session create/load/resume until daemon restart.
10. **[#19694](https://github.com/QwenLM/qwen-code/issues/19694)** (5 comments) — Web UI image attachments become internal `{type:"image"}` parts under `wireApi:"responses"`, triggering a permanent 400 loop unresolvable without `/clear`.

## 4. Key PR Progress

1. **[#19944](https://github.com/QwenLM/qwen-code/pull/19944)** — Bounds the unpaired http-bridge quarantine with bounded force-settlement; direct fix for #19919.
2. **[#19967](https://github.com/QwenLM/qwen-code/pull/19967)** — Implements option 1 for #19919: arms the bounded quarantine drain deadline and surfaces quarantine state in daemon health/status/SDK wire.
3. **[#19960](https://github.com/QwenLM/qwen-code/pull/19960)** — Adds a structural bundle-closure guard for the CLI bootstrap entrypoint, preventing heavy imports from leaking into the bundle.
4. **[#19973](https://github.com/QwenLM/qwen-code/pull/19973)** — Keys post-merge workflow concurrency groups by commit SHA, fixing #17740 (cancelled push runs erasing regression witnesses).
5. **[#19941](https://github.com/QwenLM/qwen-code/pull/19941)** — Extends ECS Docker cleanup to reap stale GitHub Actions and owner-labelled containers (>24h), addressing #18603.
6. **[#19886](https://github.com/QwenLM/qwen-code/pull/19886)** — Deduplicates outer SSE in Split View and multiplexes multi-session streams to bypass the browser HTTP/1.1 six-connection ceiling.
7. **[#19905](https://github.com/QwenLM/qwen-code/pull/19905)** — Streams cross-workspace session search with progress and bounded work, replacing a browser-driven crawl.
8. **[#19845](https://github.com/QwenLM/qwen-code/pull/19845)** — Adds on-demand AI title generation to Web Shell sidebar rename surfaces.
9. **[#19969](https://github.com/QwenLM/qwen-code/pull/19969)** — Moves thirteen settings-layer modules into the settings package (refactor, no behavior change).
10. **[#19976](https://github.com/QwenLM/qwen-code/pull/19976)** — Supports standalone Skill archives with nested `SKILL.md` assets in Managed Agent; direct implementation of feature request #19972.

## 5. Hot Discussions

No Discussion data was provided for this digest.

## 6. Feature Request Trends

- **Provider expansion**: Continued demand for additional provider presets (OCI Generative AI, #16332) following the Tier 1 preset process.
- **Session management maturity**: Requests for session handover commands (#13617), persisting `sourceType` for workspace sub-sessions (#19658), and stable `recencyAt` ordering — indicating users want richer, more durable session lifecycles.
- **Managed Agent scalability**: Multiple performance proposals (#19732, #19733, #19734) target CPU cost and throughput per Hosted Turn, showing interest in serving economics.
- **Ecosystem/extension depth**: Nested `SKILL.md` support (#19972), MCP tool propagation to in-process teammates (#18795), and remote-webview failure-mode coverage (#12059) point to deeper multi-surface integration needs.
- **Terminal UX / permission semantics**: #17715 argues uninspectable permission subjects should be a protocol state, not a layout accident — a sign that permission UX is maturing.

## 7. Developer Pain Points

- **CI instability dominates**: Flaky E2E tests (web-shell E2E specs, TUI foreground shell), TS size ratchet failures, and recurring "Main CI failed" reports generate the highest comment volumes — indicating a fragile pipeline eroding contributor trust.
- **Infrastructure hygiene**: Container leaks filling root disks (#18603), cancelled nightly CodeQL (#18408), and disabled Docker cleanup services on runners create recurring operational toil.
- **Daemon reliability**: The new #19919 quarantine bug reveals session-blocking failure modes in `qwen serve` with no auto-recovery or visibility — a P1-class gap for anyone running self-updated daemons.
- **Cross-client fragmentation**: Workspace slug mismatches between VSCode extension and Desktop (#19380), plus VS Code extension display-name bugs (#19958), show integration seams that confuse users.
- **Session/state correctness**: Image attachment 400 loops (#19694), dropped MCP servers on spawned teammates (#18795), and cross-workspace misresolution make stateful behavior hard to reason about.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*