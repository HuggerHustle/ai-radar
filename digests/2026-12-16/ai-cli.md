# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-16 09:28 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Ecosystem
**Date: 2026-12-16 | Sources: Community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI tool market is now clearly in a **post-launch consolidation phase**: all seven tracked tools shipped releases or active change within 24 hours, but community conversation has shifted decisively from "does it work?" to **trust, cost predictability, and reliability at scale**. Three cross-cutting fault lines define the landscape today: (a) **provider capacity and rate-limit fallout** (Codex's December quota merge, Claude Code's 5-hour drain reports), (b) **silent-failure and instruction-adherence problems** as agents run longer and more autonomously (OpenCode, Gemini, Qwen, Pi all report variants), and (c) **security/trust-boundary gaps** surfacing as MCP and plugin surfaces expand (Qwen's two P1s, OpenCode's shell permission bypass, Pi's MCP validation holes). Meanwhile, mature differentiators are emerging around **enterprise integrations** (Copilot's Entra/Agent Plugins, Claude Code's plugin frontmatter), **subagent orchestration** (Gemini, Qwen), and **desktop/IDE parity** (Claude Code, OpenCode, Pi p4 work).

---

## 2. Activity Comparison

| Tool | Hot Issues | Notable PRs | Discussions | Release Status (24h) |
|---|---|---|---|---|
| **Claude Code** | 10 flagged (1 at 757 comments) | 1 (docs) | N/A (not tracked in digest) | v2.1.348 shipped |
| **OpenAI Codex** | 10 flagged (top: 153 comments) | 10 | 15+ across Ideas/Q&A/Show-and-tell | rust-v0.178.0 + 2 alphas |
| **Gemini CLI** | 10 flagged (+3 honorable) | 10 (+2 bonus) | N/A (not provided) | v0.74.0 stable + preview + nightly |
| **GitHub Copilot CLI** | 10 flagged | **0** (merge-light cycle) | N/A (not provided) | 4 patches (v1.0.127 → 1.0.128-2) |
| **OpenCode** | 10 flagged | 10 | N/A (not provided) | **No release** |
| **Pi** | 10 flagged (+3 honorable) | 10 | 1 (Show-and-tell) | **No release** |
| **Qwen Code** | 10 flagged | 10 (+1 hardening batch) | N/A (not provided) | v0.30.3 + SDK + desktop builds |

**Notes:**
- **Issues counts are "noteworthy/sampled"**, not full repo totals — digests curate the top items. Treat as *signal density*, not volume.
- **Discussions data is sparse** because most repos route community input through GitHub Issues; only Codex and Pi reported meaningful discussion activity. Marking others N/A rather than inactive.
- **Claude Code's PR channel is effectively dormant** (1 doc PR in 24h) — the repo operates issue-first with release-driven fixes.
- **Copilot CLI's zero-PR window** alongside 4 releases suggests a release-branch pipeline rather than main-branch merges.
- **OpenCode and Pi shipped no releases** but maintained heavy PR throughput — both appear to be in feature-landing windows between cuts.

---

## 3. Shared Feature Directions

The following requirements appear across **≥3 tool communities**:

### 3.1 Undo / Revert / Branching
- **Codex**: `/rewind` or `/revert` — top-voted idea (#9618, 👍161)
- **OpenCode**: Revert/fork from assistant message, not just user (#8689, 👍29)
- **Pi**: Cancelled edit leaves 0-byte files — implies need for transactional writes (#13228)
- **Claude Code**: "Living plan artifact" spanning sessions (#115511)

### 3.2 Cost / Usage Transparency
- **Claude Code**: 5-hour limit drain (#110773), usage ring removed (#116860), fixed weekly budget (#117796)
- **Codex**: December quota merge anxiety (#58530, 👍191), early exhaustion (#67784, #67899)
- **Qwen**: `/usage` for subscription credits, `qwen usage --json` (#19337)
- **OpenCode**: Dedicated `/usage` session report (#41915)

### 3.3 Memory / Context Lifecycle
- **Claude Code**: Auto-memory audit (#117538), cross-project recall (#117787), idle compaction skipped for heavy users (#113407)
- **Gemini CLI**: Persistent file-based task tracking (#18836), AST-aware reads (#22745)
- **Qwen**: Path-conditional rules never re-injected after eviction (#13259), prepared background compaction (#20769)
- **Pi**: Compaction fragility cluster (#13216, #13217, #13206, #12854)

### 3.4 MCP Robustness & Security
- **Gemini CLI**: Discovery timeouts (#30835), `$VAR` preservation (#30690), structuredContent (#30622), pagination bounds (#30572)
- **Pi**: Schema validation hole (#13235), double-reported parse errors (#13236), namespace budget hiding discriminators (#13232)
- **Qwen**: Two P1 trust-boundary issues (#20897 folderTrust bypass, #20751 subagent mcpServers leak)
- **OpenCode**: MCP cache correctness (#71634)
- **Copilot**: WebMCP-first tool selection (#5765)

### 3.5 Subagent Observability & Reliability
- **Gemini**: GOAL-reported-after-MAX_TURNS (#22323), Wayland browser failure (#21983), subagent eval strategy (#22601)
- **Qwen**: `SubagentStart` `additionalContext` silently dropped (#14477)
- **Pi**: `nextTurn` messages lost on exit (#13220)
- **OpenCode**: Silent termination on reasoning-only turns (#55378)

### 3.6 Silent-Failure Elimination
- Reported as the **single most damaging pattern** by Gemini, OpenCode, and Pi reviewers independently. Codex's `server_overloaded` and Claude Code's hook/statusline issues fall in the same family.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary wedge** | Hook/plugin ecosystem, CLI/Desktop parity | Model breadth (GPT-6.3 Astra, 6.2 Sol), persistent `/goal` | Subagents, MCP, AST-aware code intelligence | Enterprise identity (Entra), org policy | Desktop stability, provider breadth | Extensibility (p4 canvas, documents) | Web shell, quota visibility |
| **Target user** | Prosumer devs, plugin authors | Subscribers (Plus/Pro), enterprise ChatGPT users | Linux/DevOps, multi-MCP teams | Enterprise M365 orgs | Desktop-first devs, self-hosters | Embedders, plugin builders | Qwen subscription users, SDK consumers |
| **Distribution** | CLI + Windows Desktop + VS Code | CLI + Desktop + Web | CLI + Docker (Node 22) | CLI + GitHub Mobile bridge | Desktop (Rune) + headless CLI | p4 platform (Tauri-based) | CLI + Web shell + Desktop + TS SDK |
| **Iteration cadence** | Release-driven, dormant PRs | Release + rapid PR batch | **Very high** — 3 releases/24h | Patch-heavy, merge-light | PR-heavy, no release today | PR-heavy, no release today | Release + SDK lockstep |
| **Weakness signal** | Windows Desktop regressions, auth state | Quota fairness, capacity | Config honoring, destructive defaults | Windows Cred Mgr, Entra auth | Silent termination, provider routes | MCP correctness, Windows parity | CI instability, trust boundaries |
| **Governance model** | Anthropic-controlled, `invalid`-labeled mega-issue | OpenAI-controlled, discussion-led | Google-controlled, EPIC-driven | Microsoft/GitHub-controlled | Community fork (anomalyco) | Community/startup (earendil) | Alibaba/Qwen-controlled |

**Key strategic observations:**
- **Claude Code and Codex** compete on **model + UX quality within a walled garden**, and both are currently absorbing **cost-trust damage** from their providers' quota/pricing changes. This is the most acute reputational risk in the ecosystem.
- **Gemini CLI** is the most **engineering-forward** community — its issue tracker reads like a roadmap (AST, sandboxing, subagent eval), not a bug list. It is playing a longer game around autonomous-agent infrastructure.
- **Copilot CLI** is the only tool whose **top pain points are outside the tool itself** (Windows Credential Manager corruption, Entra auth). Its differentiation is enterprise ID integration — and that's also its fragility.
- **OpenCode, Pi, and Qwen** occupy the "extensibility and self-hosting" corridor. They compete on **provider freedom, plugin surfaces, and embeddability** rather than model quality.
- **Qwen Code is the only one shipping a web shell + SDK + desktop + CLI** as coordinated artifacts — a "platform play" rather than a CLI.

---

## 5. Community Momentum & Maturity

### Maturity Tiers

| Tier | Tools | Characteristics |
|---|---|---|
| **Mature, high-traffic** | Claude Code, Codex | Multiple 100+ comment threads, sustained multi-month issues (#34229 at 757c, #28507 at 6 months), Discussions as a formal channel |
| **Mature, engineering-led** | Gemini CLI | High release velocity, EPIC-based issue structure, PR quality bar high, security-focused review |
| **Enterprise-grade, narrow** | Copilot CLI | Patch cadence steady, but zero PR visibility and issue concentration on integration bugs |
| **Rapidly iterating, less mature** | OpenCode, Pi, Qwen | High PR throughput, many same-day closed issues, active Earendil/Qwen maintainer presence |

### Momentum Observations
- **Highest raw engagement**: Claude Code (#34229, 757c/818👍) and Codex (#58530, 153c/191👍) — but both driven by **grievance**, not enthusiasm.
- **Highest PR throughput per issue**: Gemini, Pi, Qwen — all 10/10 sampled PRs active.
- **Highest release velocity**: **Gemini CLI** (3 releases in 24h) and **Copilot CLI** (4 patches in 24h).
- **Most productive PR window**: Pi (10 substantive PRs including 5-slice canvas + p4 docs landing) and Qwen (10 PRs including a coordinated hardening batch).
- **Least PR-visible**: Claude Code (1 doc PR) and Copilot CLI (0).
- **Fastest issue triage**: Pi and Gemini — multiple same-day closures with `has repro` tags.
- **Slowest resolution**: Claude Code's `invalid`-labeled phone verification (#34229, since March) is emblematic of community-maintainer friction.

### Red Flags
- **Codex**: capacity and quota issues are **structurally climbing** — 6-month-old bug (#28507) now compounding with December capacity problems.
- **Claude Code**: Windows Desktop regression cluster dated 2026-12-13/14 is unresolved 2–3 days post-release.
- **Copilot CLI**: silent failures in Agent Merge (#5769) and session-store corruption (#4792) erode the *automation trust* that justifies adoption.

---

## 6. Trend Signals

Reference signals for technical decision-makers and tool builders:

### 6.1 The "Trust Tax" is now the dominant cost
Every major community is documenting distrust of the tools they're using:
- **Quota accounting** (Codex, Claude Code, Qwen)
- **Silent success reports when work failed** (Gemini, OpenCode, Pi)
- **Config that does not take effect** (Gemini #22267, Pi #11223, Qwen #13259)
- **Instruction drift over long sessions** (Copilot #5768, Claude Code #117578)

**Implication**: Tool builders who publish **verifiable usage accounting** and **machine-readable failure telemetry** will have a durable moat over those racing on features.

### 6.2 MCP is the new integration frontier — and the new attack surface
All seven tools reported MCP-related issues or PRs today. The pattern:
- **Security**: Qwen's two P1s, OpenCode's shell-directory bypass, Copilot's WebMCP-vs-UI-automation tension
- **Robustness**: Gemini's discovery hang (#30835), Pi's schema validation (#13235)
- **Ergonomics**: Copilot's WebMCP-first request (#5765)

**Implication**: MCP is moving from "supported" to "trusted" — and the tools that get security semantics right (permission inheritance, namespace budgeting, host allowlisting) will win enterprise deals.

### 6.3 Subagents are graduating from demo to production — and failing loudly
Gemini's `GOAL-after-MAX_TURNS` bug is the clearest example of a pattern spanning ecosystems: subagents are being wired into CI and automation, and their **failure signals are not trustworthy**.
- Gemini: #22323, #21983, #22267
- Qwen: #14477
- Pi: #13220
- OpenCode: #55378

**Implication**: **Subagent eval frameworks** (Gemini #22601) and **share/replay of subagent trajectories** (Qwen #22598) are emerging requirements. Anyone shipping subagents without observability will be replaced by those who do.

### 6.4 Windows remains the perennial second-class citizen
Every tool with a Windows surface reported Windows-specific bugs:
- Claude Code: 3-issue regression cluster
- Codex: sandbox ACL, plugin install, MCP pipe failures
- Copilot CLI: Credential Manager exhaustion (severity: machine-wide)
- Pi: orphaned processes, ConPTY workaround, config paths
- Qwen: update hang
- OpenCode: perf, CJK, `UnsupportedContentType`

**Implication**: Windows parity is a **latent competitive differentiator**. A tool that solves Windows DC/ConPTY/pipe reliability could pull enterprise demand from the leaders.

### 6.5 Fork-and-revert as first-class workflow
Codex (#9618, 👍161), OpenCode (#8689, 👍29), and Claude Code (#115511) all point the same direction: users want **state branching from any turn, not just transaction rollback**.

**Implication**: This mirrors the **git mental model**, and the tools that adopt it (or natively expose worktree-style branching) will reduce friction for power users evaluating autonomous runs.

### 6.6 Rule/instruction persistence is treated as a contract
Users expect saved rules, project memory, and org policy to be **immutable ground truth** — and are reporting failures:
- Claude Code: agents ignoring saved rules (#117578, #117798, #115998)
- Gemini: browser agent ignoring `settings.json` (#22267)
- Qwen: path-conditional rules never restored (#13259)
- Copilot: Korean output preference not honored (#5768)

**Implication**: "Configuration as contract" is a new expectation. Repos that treat config as best-effort will lose to those that treat it as a specification.

---

### Bottom Line for Decision-Makers

1. **For enterprise adoption**: Copilot CLI and Claude Code offer the deepest enterprise hooks, but both currently carry integration-fragility risk (Copilot's Entra/CredMgr; Claude's Windows regressions).
2. **For autonomous agent infrastructure**: Gemini CLI is the most engineering-forward roadmap; Pi is the most extensible runtime; Qwen is the most platform-complete.
3. **For cost-sensitive subscribers**: All three major vendors (Anthropic, OpenAI, Alibaba) are currently receiving **quota-accounting complaints** — treat rate-limit transparency as a live evaluation criterion.
4. **For providers/builders**: The three highest-leverage differentiators in 2026-12 are (a) **honest failure signals**, (b) **MCP security semantics**, and (c) **cross-platform reliability** — not raw model capability.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report

*Data snapshot: 2026-12-16 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking

The following PRs represent the most-discussed Skill submissions in the repository. Note: precise comment counts were not exposed in the dataset (all `undefined`), so ranking reflects overall community attention, revision activity, and update recency.

| Rank | Skill / PR | Functionality | Discussion Highlights | Status |
|------|-----------|---------------|----------------------|--------|
| 1 | **[#525 Add pyxel skill](https://github.com/anthropics/skills/pull/525)** | Retro game development in Python (2D games, pixel art, tilemaps, sound, input timing) | Long-running PR (created 2026-03-05, updated 2026-12-13); sustained community interest in creative/gaming skills | OPEN |
| 2 | **[#1742 fix(mcp-builder): mcp>=2 streamable_http_client](https://github.com/anthropics/skills/pull/1742)** | Fixes MCP client import rename and custom header config for `mcp>=2.0.0` | High-priority infra fix addressing breaking API change; references issue #1668 | OPEN |
| 3 | **[#1298 fix(skill-creator): isolate trigger evals](https://github.com/anthropics/skills/pull/1298)** | Fixes false misses/scores in trigger evaluation; Windows subprocess compatibility | Addresses core eval reliability affecting skill optimization | OPEN |
| 4 | **[#1245 notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245)** | Converts product specs into Notion implementation tasks; audits resumes quantitatively | Dual-skill submission targeting workflow automation | OPEN |
| 5 | **[#1980 webapp-testing: avoid shell=True](https://github.com/anthropics/skills/pull/1980)** | Removes command injection risk (CWE-78) in `with_server.py` | Security-focused fix; part of a cluster of webapp-testing hardening PRs | OPEN |
| 6 | **[#2019 fix(xlsx): worksheet-scoped defined names](https://github.com/anthropics/skills/pull/2019)** | Resolves false negatives in `external_links_at_risk` for indirect external refs | Fixes #2013; part of ongoing xlsx reliability effort | OPEN |
| 7 | **[#1681 fix(skill-creator): package_skill.py direct execution](https://github.com/anthropics/skills/pull/1681)** | Enables standalone execution; fixes `ModuleNotFoundError` and outdated docs | Same author as #1742; recurring skill-creator toolchain friction | OPEN |
| 8 | **[#1796 fix(skill-creator): exclude output archive](https://github.com/anthropics/skills/pull/1796)** | Prevents packager from recursively nesting its own output archive | Long-lived PR (Sep–Dec); packaging correctness | OPEN |

---

## 2. Community Demand Trends

From the Issues, several high-signal demand directions emerge:

- **Trust & Security Boundaries** — [#492](https://github.com/anthropics/skills/issues/492) (46 comments, the most-discussed issue) flags community skills being distributed under the `anthropic/` namespace, enabling impersonation. This is the single loudest community concern.
- **Org-Wide Skill Sharing** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) requests a shared skill library / direct share links, replacing the current manual `.skill` file upload flow.
- **Evaluation Reliability** — [#556](https://github.com/anthropics/skills/issues/556) (13 comments) reports `run_eval.py` producing 0% trigger rates; [#1352](https://github.com/anthropics/skills/issues/1352) confirms parallel-worker UUID cross-matching causes systematic false negatives. Test/eval infrastructure is a recurring pain point.
- **Context Efficiency** — [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` eagerly consuming ~156k tokens; [#1329](https://github.com/anthropics/skills/issues/1329) proposes symbolic `compact-memory` notation for agent state.
- **Reasoning/Quality Governance** — [#1385](https://github.com/anthropics/skills/issues/1385) proposes a three-gate pipeline (calibration → adversarial review → delivery verification); [#412](https://github.com/anthropics/skills/issues/412) proposes agent-governance safety patterns (closed).
- **Cross-Platform Robustness** — [#1120](https://github.com/anthropics/skills/issues/1120) (Windows `AF_UNIX` crash), plus multiple Windows-related skill-creator fixes.
- **Skill Metadata Quality** — [#2064](https://github.com/anthropics/skills/issues/2064) and [#202](https://github.com/anthropics/skills/issues/202) push for descriptions that state *when* to use a skill, not just what it does.

**Most-anticipated new Skill directions:** security/governance, org-level sharing infrastructure, context-compression tooling, and eval/trigger reliability — with documentation-as-skill and workflow automation (Notion, resume) as secondary themes.

---

## 3. High-Potential Pending Skills

Active-comment PRs not yet merged that may land soon:

- **[#514 document-typography](https://github.com/anthropics/skills/pull/514)** — Typographic QC (orphan word wrap, widow paragraphs, numbering alignment). Broadly applicable to every generated document.
- **[#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** — Static analysis of Solidity/Rust contracts with Merkle-proof anchoring on TON. Niche but well-defined Web3 use case.
- **[#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703)** — Compiles Markdown into MP4 videos with AI voiceovers via Marp. Zero-cost media generation.
- **[#1615 scnet-hpc](https://github.com/anthropics/skills/pull/1615)** — Profile-based SSH + Slurm workflows for SCNet HPC clusters.
- **[#1977 algorithmic-art: wrapAround() fix](https://github.com/anthropics/skills/pull/1977)** / **[#1976 webapp-testing: element_discovery fix](https://github.com/anthropics/skills/pull/1976)** — Small correctness fixes from the same contributor; low-risk, likely quick merges.
- **[#2108 docs: clarify document skills snapshot status](https://github.com/anthropics/skills/pull/2108)** — Documentation clarification on sync behavior (`~/.claude/skills/synced/`).

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is trust and reliability infrastructure** — users want verified skill provenance (Issue #492), dependable trigger evaluation (#556, #1352), and context-efficient execution (#1487), signaling that the ecosystem has matured past "what can skills do" into "how do we safely and predictably operate them at scale."

---

# Claude Code Community Digest — 2026-12-16

## 1. Today's Highlights

Release v2.1.348 lands with hook payload enrichment (`attachments` in `UserPromptSubmit`) and fullscreen text-selection/link-opening keybindings. The issue tracker remains dominated by post-2.1.345 Windows Desktop regressions (usage ring, context card, permission mode UI) and a spike in model-behavior complaints filed on Dec 15–16. A long-running phone verification bug (#34229) continues to be the single most-engaged issue with 757 comments and 818 👍.

## 2. Releases

**v2.1.348**
- `UserPromptSubmit` hooks now receive an `attachments` input: images and documents sent with the prompt, including a file path per image.
- Fullscreen mode gains text selection and link opening: `Shift+Left` at an empty prompt surfaces a cursor for selection; `Ctrl+]` opens links.

## 3. Hot Issues (10 noteworthy)

1. **#34229 — [invalid][BUG] Phone verification** ([link](https://github.com/anthropics/claude-code/issues/34229)) — 757 comments, 818 👍. Filed 2026-03-14, still open and updated today. Despite the `invalid` label, it remains the highest-traffic issue in the repo — a strong signal that phone verification friction (or the label itself) is a persistent community grievance.
2. **#22931 — Archived Cowork chats disappear** ([link](https://github.com/anthropics/claude-code/issues/22931)) — 44 comments. Data-loss-adjacent behavior in Cowork archives; long-lived (Feb 2026) and macOS-scoped.
3. **#88502 — Desktop: multiple simultaneous spellchecker languages** ([link](https://github.com/anthropics/claude-code/issues/88502)) — 24 comments, 22 👍. Popular Windows enhancement with a community-documented workaround (manual `Preferences` edit).
4. **#41456 — Add status bar to Desktop App** ([link](https://github.com/anthropics/claude-code/issues/41456)) — 23 comments, 80 👍. High-approval feature request for parity between Desktop and CLI/statusline visibility.
5. **#116860 — Windows Desktop usage ring gone since Dec 13 web update** ([link](https://github.com/anthropics/claude-code/issues/116860)) — 14 comments, regression. Quantified-limit visibility disappearing is a cost-transparency concern for Team-plan users.
6. **#116934 — VS Code 2.1.346: Bash tool results 3–7× larger, context grows ~2.4× faster** ([link](https://github.com/anthropics/claude-code/issues/116934)) — 43 👍, `has repro`. A tightly scoped regression report with a confirmed rollback target (2.1.339) — likely high-priority for maintainers.
7. **#116970 — Windows Desktop: context card missing from session panel** ([link](https://github.com/anthropics/claude-code/issues/116970)) — 8 👍. Another Dec 13–14 Windows Desktop regression clustering around UI removals.
8. **#110773 — 5-hour usage limit consumed faster than token usage suggests** ([link](https://github.com/anthropics/claude-code/issues/110773)) — Cost-per-turn mismatch since mid-Nov on Opus 5.5; compounds the broader cost-transparency theme.
9. **#113407 — Idle compaction skipped when usage is "ahead of pace"** ([link](https://github.com/anthropics/claude-code/issues/113407)) — Data-driven report (14/103 eligible breaks compacted) showing heavy users rarely benefit from idle compaction, forcing full cache rewrites.
10. **#117538 — Four gaps in auto memory (449-entry store audit)** ([link](https://github.com/anthropics/claude-code/issues/117538)) — Methodical audit requesting a documented position on recall, invalidation, index truncation, and compliance. Representative of the growing memory/context-management debate.

## 4. Key PR Progress

Only one PR was updated in the window, so it is listed in full rather than sampled to ten:

- **#27717 [CLOSED] — docs: Add missing frontmatter fields to command reference** ([link](https://github.com/anthropics/claude-code/pull/27717)) — Adds five officially documented frontmatter fields (`name`, `user-invocable`, `context`, `agent`, `hooks`) to the plugin-dev frontmatter reference. Closed on 2026-12-15 after being open since February — documentation for plugin authors.

## 5. Hot Discussions

No Discussions data was provided; section omitted.

## 6. Feature Request Trends

- **Desktop parity & UI configurability**: status bar (#41456), auto-pin prompts as chapters (#111392), living plan artifact spanning sessions (#115511), multi-language spellcheck (#88502).
- **Cost & usage transparency**: fixed weekly usage budget with absolute transparency (#117796), graceful handling of billing-interrupted generations (#116883), plus multiple bug reports on usage limits (#110773, #116860).
- **Memory & context lifecycle**: cross-project memory recall (#117787), and the structured audit of auto-memory gaps (#117538) — invalidation, recall layer, index truncation.
- **Theming & customization**: auto theme switching between custom light/dark themes (#93034); voice mode and read-aloud for Projects (#114332).

## 7. Developer Pain Points

- **Windows Desktop regression cluster (Dec 13–14)**: usage ring (#116860), context card (#116970), and permission-mode dropdown replaced by a chip + "Switch to Auto" toggle (#116785). The permission-mode change is especially disruptive to muscle memory, now requiring `Ctrl+Shift+M`.
- **Cost/usage accounting distrust**: repeated reports that the 5-hour window drains faster than token counts justify (#110773) and that idle compaction is effectively unavailable to heavy users (#113407).
- **Session/agent reliability**: agents acting outside scope and ignoring saved rules (#117578, #117798, #115998) — a theme of long agentic sessions acting on stale remembered state rather than live state.
- **Auth/session state bugs**: `/login` half-switching account shown in other live sessions (#98437) and dropping Remote Control pairing with mis-titled re-pairs (#102553).
- **Hook/resource hygiene**: cancelled `statusLine` runs spawning unbounded `taskkill /T` processes (#102907).
- **Plugin/integration friction**: GitHub plugin failing to register despite appearing connected (#116637, closed as duplicate).

---

*Notable meta-signal: three separate model-behavior complaints were filed on Dec 15–16 alone (#117578, #117781, #117798), suggesting the community's focus is shifting from feature velocity toward output reliability and instruction adherence.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-16

## 1. Today's Highlights

The dominant theme today is **rate-limit and capacity fallout** from the December ChatGPT/Codex quota merge: multiple high-engagement issues report weekly allowances depleting in hours, `server_overloaded` backoffs, and account-specific "model at capacity" failures across CLI, Desktop, and Web. On the product side, `rust-v0.178.0` shipped with GPT-6.3 Astra as the default model plus `/goal` support for persistent tasks. A large batch of PRs landed around feature-policy enforcement, Windows sandbox ACL handling, and new CLI flags (`--effort`, `--verbosity`, `--reasoning-summary`).

## 2. Releases

- **[rust-v0.178.0](https://github.com/openai/codex/releases)** — New chats default to **GPT-6.3 Astra** for eligible consumer/business accounts with no configured model (with a "Try in this thread" switch). Adds `/goal` persistent-task flow. (#67276, #67370, #67380)
- **[rust-v0.179.0-alpha.4](https://github.com/openai/codex/releases)** / **[alpha.5](https://github.com/openai/codex/releases)** — Incremental alpha builds.
- **[rust-v0.180.0-alpha.2](https://github.com/openai/codex/releases)** — Early alpha of the next minor line.

## 3. Hot Issues

1. **[#58530](https://github.com/openai/codex/issues/58530)** (153 comments, 👍191) — Request to preserve ChatGPT High / Codex Work access on Plus amid December 2026 usage limits. Highest-engagement issue by far; reflects subscriber anxiety over quota changes.
2. **[#28507](https://github.com/openai/codex/issues/28507)** (65 comments) — Long-running "Selected model is at capacity" bug affecting Pro 5x users; persisted for ~6 months, now compounding with December capacity issues.
3. **[#25220](https://github.com/openai/codex/issues/25220)** (56 comments) — Windows bundled plugins (Computer Use, Browser, Chrome, LaTeX) unavailable due to EFS-encrypted WindowsApps copy failures. Persistent Windows Store install defect.
4. **[#62975](https://github.com/openai/codex/issues/62975)** (41 comments) — Windows permissions selector vanishes after first message; Work home forces Cloud/TPP with no Local option.
5. **[#24295](https://github.com/openai/codex/issues/24295)** (27 comments, 👍25) — Request for Connection → Project → Thread grouping for remote Codex hosts in the desktop sidebar.
6. **[#67447](https://github.com/openai/codex/issues/67447)** (23 comments) — Account-specific persistent capacity errors with 306–374s `server_overloaded` backoff despite ample credits.
7. **[#67784](https://github.com/openai/codex/issues/67784)** — Weekly allowance exhausted in hours instead of 5–6 days in December; matches a wave of similar reports.
8. **[#67899](https://github.com/openai/codex/issues/67899)** — GPT-6.3 Astra High: 20% of the 5-hour quota consumed in 1 minute after launch.
9. **[#66894](https://github.com/openai/codex/issues/66894)** — Account/workspace-level block: all models stuck in retry loops on CLI/Desktop, Web returns 403 for cloud environment.
10. **[#68344](https://github.com/openai/codex/issues/68344)** — GPT-6.2 Sol consuming Plus five-hour allowance "orders of magnitude faster than before," a recurring rate-limit regression report.

## 4. Key PR Progress

1. **[#68370](https://github.com/openai/codex/pull/68370)** — Add `--effort` to `codex exec` and `codex review`; enables setting reasoning effort directly in cloud turns.
2. **[#68374](https://github.com/openai/codex/pull/68374)** — Add `--verbosity` (`low`/`medium`/`high`) to local `exec` and `review`, rejected in cloud/remote sessions.
3. **[#68378](https://github.com/openai/codex/pull/68378)** — Add `--reasoning-summary` override (`auto`/`concise`/`detailed`/`none`); warns users mixing with `-c model_reasoning_summary`.
4. **[#68372](https://github.com/openai/codex/pull/68372)** — Support MCP tool calls that return **tasks**, allowing Codex to follow a task ID to completion without blocking.
5. **[#68392](https://github.com/openai/codex/pull/68392)** — Opt-in mixed output for direct MCP tool calls (`features.mcp_direct_call_mixed_output`) to avoid hiding text/images behind JSON.
6. **[#68404](https://github.com/openai/codex/pull/68404)** — Introduce `Audience` and `FeaturePolicy` API, separating host permissions from release stages.
7. **[#68431](https://github.com/openai/codex/pull/68431)** — Enforce host feature policy **before merging config layers**, preventing masked `false` values and misleading type errors.
8. **[#68448](https://github.com/openai/codex/pull/68448)** — Gate Windows sandbox profile listing on read access to avoid leaking denied children.
9. **[#68439](https://github.com/openai/codex/pull/68439)** — Fix sharing violations during Windows sandbox profile ACL updates.
10. **[#68384](https://github.com/openai/codex/pull/68384)** — Review HTTPS requests individually on intercepted CONNECT tunnels (proxy policy correctness).

## 5. Hot Discussions

**Ideas**
- **[#9618](https://github.com/openai/codex/discussions/9618)** (👍161, 25 comments) — "How is there not a `/rewind` or `/revert` feature?" Strong demand for undo, matching OpenCode/Claude Code.
- **[#7355](https://github.com/openai/codex/discussions/7355)** (👍42) — Codex team soliciting input on **Plan / Spec mode**.
- **[#64264](https://github.com/openai/codex/discussions/64264)** — Keeping long-running conversations on track while exploring tangents.
- **[#68090](https://github.com/openai/codex/discussions/68090)** — Strong opposition to merged ChatGPT/Codex usage limits (doctoral researcher workflow).
- **[#68484](https://github.com/openai/codex/discussions/68484)** — Allow naming a new branch before starting a worktree chat.

**Q&A**
- **[#66591](https://github.com/openai/codex/discussions/66591)** (22 comments) — Building a reliable autonomous engineering team with Claude Code + Codex.
- **[#59594](https://github.com/openai/codex/discussions/59594)** — Plus Codex limits appear cut ~50%, suspected link to GPT-6.1 Sol (low) drift.
- **[#68340](https://github.com/openai/codex/discussions/68340)** — Independently verifying filesystem sandbox denials on macOS 0.177.4.

**Show and tell**
- **[#68223](https://github.com/openai/codex/discussions/68223)** — 10-second architectural evolution map of `openai/codex` (15,252 commits; 354 Codex-co-authored).
- **[#68214](https://github.com/openai/codex/discussions/68214)** — Non-mathematician + Codex/Astra 6.3 produces new number-theory results in 2 days.
- **[#68174](https://github.com/openai/codex/discussions/68174)** — Agent Doctor checks AGENTS.md for stale npm scripts and broken links.
- **[#68476](https://github.com/openai/codex/discussions/68476)** — Local Xcode build queue giving Codex an exact artifact path.
- **[#68209](https://github.com/openai/codex/discussions/68209)** — SeedTopic MCP v0.1.0: zero-dependency Python stdio server with native Codex CLI config generation.

## 6. Feature Request Trends

- **Undo/revert & session control** — `/rewind`, `/revert`, branch naming before worktree start (#9618, #68484).
- **Planning / spec mode** — Persistent structured planning conversations (#7355, #52564).
- **Remote/multi-host organization** — Sidebar grouping by Connection → Project → Thread (#24295).
- **Persistent supervision** — Project-level supervisor threads overseeing workers (#52564).
- **CLI/TUI ergonomics** — Larger image previews/fullscreen (#58120), configurable app shortcuts and Ctrl+Q quit (#42957), legacy Goal mode preservation (#67707).
- **Rate-limit fairness** — Keep ChatGPT and Codex quotas separate (#58655, #68090).

## 7. Developer Pain Points

1. **December quota merge fallout** — Weekly allowances depleted in hours, five-hour windows draining in minutes, and early resets (#67784, #67899, #68344, #68137, #58530).
2. **`server_overloaded` / "model at capacity"** — Account-specific or workspace-wide outages with 5-minute backoffs despite healthy quotas (#67447, #67404, #66894, #68230, #68440).
3. **Windows platform defects** — Sandbox/approval inconsistencies, missing plugins, MCP named-pipe failures under sandbox, memory bloat from repeated MCP process groups (#25220, #50738, #64173, #23017, #56430, #68301).
4. **App update cadence & auth regressions** — "Updates too frequently" (#30122) and DeviceCheck composer blocks on macOS (#52001).
5. **Model regressions** — GPT-6.3 Astra and 6.2 Sol consuming quota far faster than historical baselines, undermining cost predictability.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-16

## 1. Today's Highlights

Release cadence continues at full speed with `v0.74.0` stable, `v0.75.0-preview.0`, and a fresh `v0.76.0-nightly` all landing within 24 hours. The issue tracker is dominated by **agent reliability** workstreams: subagent turn-limit reporting, browser agent lock/wayland failures, and tooling limits (400 error at >128 tools) are all under active retest. Meanwhile, PR traffic shows a strong push on **MCP robustness** (discovery timeouts, pagination bounds, `structuredContent` support) and **security/polish fixes** around `$VAR` placeholder preservation and path expansion.

---

## 2. Releases

Three releases published in the last 24h:

- **`v0.74.0`** (stable) — Includes a time limit on web search with retry abort (`fix(core)`), and a Docker refactor shipping a bundled CLI on a clean multi-stage Node 22 runtime.
- **`v0.75.0-preview.0`** — Preview cut rolling up changelogs from `v0.73`/`v0.74`.
- **`v0.76.0-nightly.20261216.g92fd5619b`** — Nightly continuing the version bump chain.

No breaking-change callouts in the release notes themselves; the Docker runtime change is the most operationally significant for self-hosted/CI users.

---

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent reports GOAL success after hitting MAX_TURNS** (P1, 14 comments)  
   `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` despite hitting the turn limit before doing any analysis. This is the highest-engagement issue right now and a correctness problem for anyone automating on subagent results.

2. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** (P1, 5 comments)  
   Linux/Wayland users see the browser agent terminate with "GOAL" but no actual work. Blocks a growing slice of the Linux desktop dev population.

3. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (P2, 3 comments)  
   Title says 128, summary says 400 — either way, tool-count scaling is breaking. Directly relevant to teams layering many MCP servers.

4. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides** (P2, 5 comments)  
   `maxTurns` and other config are read by `AgentRegistry` but not honored by the browser agent — a silent config-trust violation.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** (P2, 7 comments)  
   Anecdotal but widely echoed: the model won't invoke `gradle`/`git` skills unless explicitly told. Speaks to orchestration/advertising of capabilities.

6. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should discourage destructive behavior** (P2, 4 comments)  
   Reports of `git reset` / `--force` and risky DB operations where safer alternatives exist. Safety-critical; ties into the OS sandboxing proposal below.

7. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** (P2, 9 comments)  
   Large-scope proposal to lean into Gemini 3's bash affinity while containing risk. High comment count signals real design interest.

8. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads/search/mapping** (P2, 7 comments)  
   EPIC exploring precise method-bound reads to cut turns and token noise. Connected sub-issues #22746 and #22747 (ast-grep, tilth, glyph).

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model litters repo with tmp scripts** (P2, 4 comments)  
   Shell-only restrictions push the model to scatter edit scripts across directories, creating cleanup overhead before commits.

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — Output hook crash near completion** (P1, 3 comments)  
    Crash during `get-shit-done` summary printing. Low comment count but P1 and reproducible — worth watching.

Also notable: **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)** (vite interactive prompt hang), **[#18062](https://github.com/google-gemini/gemini-cli/issues/18062)** (Cloud Shell Lab account API error), and **[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)** (subagent trajectories via `/chat share`).

---

## 4. Key PR Progress

1. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835) — Fail fast on MCP discovery error + separate discovery timeout** (P1)  
   Fixes a 10-minute silent hang when an MCP server returns a mismatched JSON-RPC ID. Introduces `MCP_DEFAULT_DISCOVERY_TIMEOUT` separate from execution timeout.

2. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819) — Persist/restore ACP approvalMode across session load**  
   Prevents a session downgraded to `plan` mode from silently reverting to `yolo` after adapter restart. Security-relevant.

3. **[#30622](https://github.com/google-gemini/gemini-cli/pull/30622) — Preserve MCP `structuredContent`**  
   `transformMcpContentToParts` was dropping `response['structuredContent']` from MCP 2025-06-18 servers.

4. **[#30690](https://github.com/google-gemini/gemini-cli/pull/30690) — Preserve `$VAR` placeholders in other MCP servers on add/remove**  
   `mcp add`/`remove` were rewriting `settings.json` with expanded secrets. Fix prevents persisting credentials to disk.

5. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691) — Preserve agent `mcp_servers` under overrides**  
   `AgentRegistry.applyOverrides()` was silently dropping inline `mcp_servers` when any override was set.

6. **[#30860](https://github.com/google-gemini/gemini-cli/pull/30860) — Forward `GOOGLE_GENAI_API_VERSION` into sandbox**  
   Fixes 404s in Docker/Podman/LXC when `GOOGLE_GEMINI_BASE_URL` depends on the version var.

7. **[#30692](https://github.com/google-gemini/gemini-cli/pull/30692) — Reject `mcp add` when unknown flag precedes command**  
   Was silently writing `command: ""` and exiting 0.

8. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597) — Idempotent older-tool-response collapsing**  
   Protects implicit prompt caching in long sessions; gates memory-pressure collapsing behind a batch threshold.

9. **[#30572](https://github.com/google-gemini/gemini-cli/pull/30572) — Bound MCP resource pagination + propagate abort signal**  
   Adds cycle detection and `AbortSignal` propagation to `listResources`/`discoverResources`.

10. **[#30689](https://github.com/google-gemini/gemini-cli/pull/30689) — Expand `~` to real home dir with `GEMINI_CLI_HOME` set**  
    Fixes `--include-directories ~/projects` resolving under CLI storage root instead of `$HOME`.

Bonus: **[#30686](https://github.com/google-gemini/gemini-cli/pull/30686)** (nested `.gitignore` anchoring) and **[#30683](https://github.com/google-gemini/gemini-cli/pull/30683)** (proxy sign-in troubleshooting docs).

---

## 5. Hot Discussions

No Discussions data was provided in the source. Section omitted.

---

## 6. Feature Request Trends

Distilled from the issue set:

- **AST-aware code intelligence** — Multiple coordinated issues (#22745, #22746, #22747) seek to replace firehose file reads with structural queries (ast-grep, tilth, glyph), tightening method bounds and cutting tokens/turn.
- **Persistent, file-based task tracking** — #18836 proposes deprecating in-context `WriteToDo` for CRUD-backed task files to fight context rot and cross-session amnesia.
- **Subagent observability & eval** — #22598 (`/chat share` for subagent trajectories), #22601 (subagent eval strategy), #22600 (dev/review loop example) form a cluster around making subagents measurable and shareable.
- **Backgroundable local agents** — #22741 requests `Ctrl+B` to background local subagents, mirroring the existing shell-background pattern.
- **Agent self-awareness** — #21432 asks the CLI to accurately describe its own flags, hotkeys, and invocation patterns.
- **Subagent discovery via `settings.json`** — #18285 and #18287 (shared memory / parallel subagent collaboration, currently blocked) point toward richer multi-agent orchestration.

---

## 7. Developer Pain Points

- **Misleading success signals.** Subagents and browser agents report `GOAL`/`success` when they actually hit limits or failed (#22323, #21983, #22232). This is the single most damaging pattern for CI/automation users.
- **Config that doesn't take effect.** `settings.json` overrides silently ignored by browser agent (#22267); MCP placeholders and agent `mcp_servers` clobbered by CLI commands (#30690, #30691). Erodes trust in config as a source of truth.
- **Silent hangs and slow failure.** 10-minute MCP discovery hangs (#30835), interactive prompt deadlocks in `vite` (#22465), and crash-during-output hooks (#22186).
- **Destructive default behaviors.** `git reset`/`--force` and risky DB ops without safer alternatives (#22672); workspace pollution with tmp scripts (#23571).
- **Scaling limits.** Tool-count 400 errors (#24246) and the model's reluctance to invoke skills/subagents (#21968) suggest the orchestration layer isn't keeping pace with what users are wiring up.
- **Platform gaps.** Wayland browser agent failure (#21983) and Cloud Shell Lab account API errors (#18062) leave specific environments unsupported.

*Digest compiled from github.com/google-gemini/gemini-cli — 2026-12-16.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-16

## 1. Today's Highlights

Four patch releases (v1.0.128-0 through v1.0.128-2, plus v1.0.127) landed in 24 hours, headlined by **Agent Plugins 1.1** support with portable hooks/skills, MCP profiles and extensions, plus multimodal prompt attachments (WAV/MP3/M4A/WebM/Ogg) for GPT-6.3 Astra. Meanwhile, a cluster of **Windows Credential Manager exhaustion bugs** (#5591, #5473) and **Entra authentication failures** (#5611, #5771) are dominating the issue tracker, with real-world impact beyond Copilot CLI itself. Issue volume remains healthy (12 updated in 24h), but no PRs were updated — a sign the team is currently in a release-heavy, merge-light cycle.

## 2. Releases

**v1.0.128-2**
- **Added:** Agent Plugins 1.1 — portable hooks and skills, MCP profiles and extensions; audio attachment support (WAV, MP3, M4A, WebM, Ogg) for GPT-6.3 Astra prompts.
- **Improved:** With device policy enabled, Copilot enters the alternate screen only after settings load.

**v1.0.128-1**
- **Fixed:** Automatic fallback to an available model when the current one is retired/disabled; `!` shell commands now complete before background task responses; eliminated duplicate approval prompt in Assisted Permissions for eligible shell commands.

**v1.0.128-0**
- **Added:** Organizations can configure new CLI sessions to prefer a user's saved model over the org default.
- **Improved:** Faster PowerShell startup on Windows; Copilot-launched shells no longer support debugger attachment via the default named pipe on PowerShell 7.6+.

**v1.0.127** (2026-12-15)
- Fixed inflated context usage estimates after hosted tool search loads MCP tools; `--host-environment` restarts preserve workspace project IDs; .NET builds with SourceLink now work in sandboxed shells.

## 3. Hot Issues

1. **[#5591](https://github.com/github/copilot-cli/issues/5591)** — *Copilot CLI floods Windows Credential Manager, causing CredWrite error 8 machine-wide.* Hundreds of `copilot-mcp-oauth`/`copilot-keychain-chunk` entries accumulate and are never cleaned up, breaking `az devops login` and `cmdkey /add` for unrelated apps. Only 1 👍 but severe blast radius — this is a system-level reliability problem, not a CLI nuisance.

2. **[#5473](https://github.com/github/copilot-cli/issues/5473)** — Same root cause as #5591: stale `copilot-keychain-chunk.*` credentials exhaust the per-user vault. Worth tracking as a pair; community reaction is measured but this is the kind of bug that erodes trust in enterprise rollouts.

3. **[#5611](https://github.com/github/copilot-cli/issues/5611)** — *macOS: Microsoft Entra sign-in window ignores keyboard input and paste.* 16 comments and 4 👍 — the most-discussed issue in the window. Blocks org login entirely for affected users; likely a WebView focus bug.

4. **[#5771](https://github.com/github/copilot-cli/issues/5771)** — *Windows Entra login fails with AADSTS65002 when requesting a Microsoft Graph token (v1.0.127).* New today. Cross-platform Entra breakage alongside #5611 suggests the auth path needs coordinated attention.

5. **[#5766](https://github.com/github/copilot-cli/issues/5766)** — *New sessions on auto/Fusion fail first prompt, fall back to retired `gpt-5.5`.* Free-tier users hit "Model not available" on every new session — noteworthy because v1.0.128-1 claims to fix exactly this class of fallback bug. Community will be watching whether the release resolves it.

6. **[#5769](https://github.com/github/copilot-cli/issues/5769)** — *Agent Merge doesn't merge after approval + passing checks.* Flagged `triage:needs-human`. `last_run_at` stays frozen — a silent failure in an automation feature users explicitly delegate trust to.

7. **[#5765](https://github.com/github/copilot-cli/issues/5765)** — *Copilot CLI ignores WebMCP tools on pages, clicks through UI instead.* Feature request with clear architectural implications: browser MCP servers should prefer WebMCP tools over brittle UI automation. No comments yet but high strategic relevance.

8. **[#4792](https://github.com/github/copilot-cli/issues/4792)** — *Steering during in-flight skill-context turns reuses `turn_index`, overwriting persisted user messages.* A session-store data-integrity bug, open since September — the kind of latent corruption that's hard to detect until it bites.

9. **[#5770](https://github.com/github/copilot-cli/issues/5770)** — *GitHub Mobile queues CLI prompts; reopening chat shows feed but disables steering.* Cross-surface session state inconsistency between mobile and CLI.

10. **[#5768](https://github.com/github/copilot-cli/issues/5768)** — *Output language not reliably fixed to Korean despite persistent instructions.* Top complaint pattern: instruction-following drift on configuration state. Also see [#5767](https://github.com/github/copilot-cli/issues/5767) (deepseek thinking-block 400) and [#3410](https://github.com/github/copilot-cli/issues/3410) (VS Code terminal cursor theft, open since May).

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. Nothing to report.

## 5. Hot Discussions

No discussion data was provided for this period; section omitted.

## 6. Feature Request Trends

- **Agent extensibility:** Agent Plugins 1.1 shipping confirms sustained demand for portable hooks/skills and MCP profiles; #5765 (WebMCP-first tool selection) is the next frontier.
- **Multimodal input:** Audio attachments for Astra signal appetite for richer prompt media beyond images.
- **Org/user model governance:** v1.0.128-0's user-preferred-model override shows ongoing tension between IT policy and developer autonomy.
- **Cross-surface continuity:** #5770 and #5473-adjacent reports point to demand for consistent session state across CLI, mobile, and host environments.
- **Instruction persistence:** #5768 (Korean output) is representative of requests for reliable, sticky configuration state.

## 7. Developer Pain Points

1. **Windows Credential Manager exhaustion** (#5591, #5473) — the highest-severity recurring theme; breaks *other* applications, not just Copilot.
2. **Entra/Microsoft 365 authentication** (#5611, #5771) — cross-platform sign-in failures blocking enterprise access.
3. **Model lifecycle churn** (#5766, #5767) — retired models lingering in fallback paths and provider-specific API contract breakage (deepseek thinking blocks).
4. **Instruction-following drift** (#5768) — repeated language/config instructions not honored.
5. **Automation reliability** (#5769 Agent Merge, #4792 turn_index collision) — silent failures in features users delegate trust to; these erode adoption faster than visible bugs.
6. **Long-lived UX irritants:** #3410 (cursor jumps into files from VS Code terminal) has been open since May — a reminder that small daily friction compounds.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-16

## 1. Today's Highlights

Activity today centers on the **OpenCode 2.x "silent termination" bug class** — two separate issues (#55378, #71596) describe assistant turns that end with `finish=stop` but no content or tool call being treated as clean successes, effectively stalling agents without warning. Meanwhile, the desktop team is shipping a wave of diagnostic and crash-provenance improvements (#71636, #71635, #71625), and permission/security gaps continue to surface (#56288: `external_directory` not enforced for shell tools). The provider layer also saw multiple reported regressions across DeepSeek V4.1 Flash, Azure GPT-6.3, and the gateway route.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **[#55378](https://github.com/anomalyco/opencode/issues/55378)** — *Assistant turn ending with reasoning-only is settled silently* (20 comments, 👍4). Re-opened carryover from #49673; the agent halts without surfacing an error. High community engagement because it silently breaks long autonomous runs.

2. **[#8689](https://github.com/anomalyco/opencode/issues/8689)** — *Revert/fork from the AI message, not just the user's* (17 comments, 👍29). Long-standing feature request with the highest reaction count of the day; users want to branch from any assistant turn to explore alternatives.

3. **[#56288](https://github.com/anomalyco/opencode/issues/56288)** — *`external_directory` ask permission is skipped for shell* (8 comments, 👍4). Security-relevant: file tools enforce the rule, but shell does not. Marked `reproduced, severity:high`.

4. **[#68861](https://github.com/anomalyco/opencode/issues/68861)** — *`subq-savant-1.4-free` rejects tool calls on /chat/completions* (6 comments, 👍2). Free-tier gateway model fails whenever the conversation contains an assistant `tool_calls` message. Blocks free users from tool-using workflows.

5. **[#41915](https://github.com/anomalyco/opencode/issues/41915)** — *`/usage` dedicated session token & cost report* (6 comments). Requests a first-class `/usage` (alias `/cost`) command instead of the compact sidebar line.

6. **[#71549](https://github.com/anomalyco/opencode/issues/71549)** — *Desktop dev-1467 laggy on Windows vs Rune dev-611* (6 comments). Closed same-day, but rebooted perf complaints on the native Rune desktop build.

7. **[#71591](https://github.com/anomalyco/opencode/issues/71591)** — *"Unknown finish reason" errors on OpenCode Go / DeepSeek V4.1 Flash 1214* (5 comments). Multiple users hit this starting midday today; looks like a provider-route regression.

8. **[#71600](https://github.com/anomalyco/opencode/issues/71600)** — *Diff view sometimes has no syntax highlighting* (5 comments). Review-tab usability; user cites VSCode git diff as the bar.

9. **[#71585](https://github.com/anomalyco/opencode/issues/71585)** — *Azure gpt-6.3-astra fails with tools + reasoning_effort* (4 comments). No path to use the Responses API from Azure, so reasoning+tools combination is blocked.

10. **[#71587](https://github.com/anomalyco/opencode/issues/71587)** — *Take Desktop off public website listings until reliable* (3 comments). A pointed community request that underscores ongoing desktop stability frustration.

---

## 4. Key PR Progress

1. **[#71636](https://github.com/anomalyco/opencode/pull/71636)** — *Record exit timestamps in `last-exit.bin` and fault provenance in `crash.json`*. Improves post-mortem diagnosis of unexpected desktop exits.

2. **[#71635](https://github.com/anomalyco/opencode/pull/71635)** — *Harden log redaction for spaced paths, shell args, engine versions*. Prevents leaked Windows install paths and engine versions in exported diagnostic bundles.

3. **[#71625](https://github.com/anomalyco/opencode/pull/71625)** — *Finish non-panicking stderr sweep and clear handles before `FreeConsole`* (closed). Follow-up Windows robustness work for the desktop console attach path.

4. **[#71630](https://github.com/anomalyco/opencode/pull/71630)** — *fix(core): fail deterministic AI SDK errors without retrying*. Directly closes #71626; `failure()` now recognizes non-`APICallError` deterministic errors instead of retrying them as unknown.

5. **[#71627](https://github.com/anomalyco/opencode/pull/71627)** — *fix(core): classify deterministic AI SDK errors as non-retryable*. Independent contributor implementation of the same fix — likely a quick consolidation decision for maintainers.

6. **[#71620](https://github.com/anomalyco/opencode/pull/71620)** — *fix(core): escape closing tags in compaction checkpoints*. Closes #71618 — addresses prompt-injection-style leakage through `</summary>`/`</recent-context>` tags during compaction.

7. **[#68557](https://github.com/anomalyco/opencode/pull/68557)** — *persist subagent links before child execution* (closed). Closes #67948; child session IDs survive server restarts, so parents can recover interrupted subagent dispatches.

8. **[#71623](https://github.com/anomalyco/opencode/pull/71623)** — *feat(core): support separate sign-ins for named LiteLLM gateways*. Draft for design review; enables multiple accounts across named LiteLLM providers.

9. **[#71628](https://github.com/anomalyco/opencode/pull/71628)** — *feat(cli): build the headless CLI from source with Thorn*. Pins 2.5.1 source with bun 1.4.4 and committed models snapshot — a reproducible build path for the headless CLI.

10. **[#68154](https://github.com/anomalyco/opencode/pull/68154)** — *feat(core): run shell commands in an experimental MXC sandbox*. Opt-in isolation for `shell` tool and `!` commands, directly relevant to the #56288 security concern.

---

## 5. Hot Discussions

No discussion data was provided in the source payload.

---

## 6. Feature Request Trends

- **Revert/fork from assistant messages** (#8689, 👍29) — the single strongest signal for a granular branching model.
- **Session cost/usage visibility** (#41915) — users want a dedicated `/usage` report, not an inline sidebar line. Related: `/models` footer cost display gap (#60856).
- **Configurable UI ergonomics** — message action layout (#63268), desktop session-row context menu coverage (#66190).
- **Configurable timeouts** — the hardcoded 30-minute `/goal` idle watchdog (#70361) is called out as blocking legitimate long waits.
- **Math rendering completeness** — TUI `\boxed{}` support (#71386) as a small but repeated polish request.
- **MCP cache correctness** (#71634) — stale server `instructions` being injected while a server is unreachable caught new attention.

---

## 7. Developer Pain Points

1. **Silent failure modes at the end of assistant turns** (#55378, #71596) top the list. When `finish=stop` arrives with no text and no tool call, the turn is reported as `succeeded` — losing provider output and stalling agents with no user-visible signal.

2. **"Unknown finish reason" regressions on OpenCode Go / DeepSeek V4.1 Flash** (#71591) appeared across the day, suggesting a provider-route or model-snapshot change.

3. **Permission enforcement inconsistency** (#56288) — the `external_directory: ask` policy is honored by file tools but silently skipped by the shell tool. This is a security posture issue, not just a UX gap.

4. **Desktop stability and performance on Windows** — a cluster of reports (#71549 lag, #71510 `UnsupportedContentType`, #71603 CJK punctuation rendering) is prompting community pushback (#71587) on default download promotion.

5. **Provider integration friction** — Azure GPT-6.3-astra without Responses API (#71585), MiniMax-hosted DeepSeek Flash with no reasoning-effort control (#71609), and Ollama `think: false` still emitting ` thinking` blocks (#3755, now closed).

6. **Diagnostics quality** — the desktop team is actively responding with a coordinated PR wave (#71636/#71635/#71632/#71631/#71625) to make exported bundles safe and informative, a direct acknowledgment that current support workflows are strained.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-16

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker saw a burst of activity — 32 issues updated, with a large batch of `untriaged` bugs filed and triaged on 2026-12-15/16. A cluster of MCP-related correctness bugs (#13235, #13236, #13232) and session/compaction edge cases (#13216, #13217, #13220) dominated the day, alongside a steady stream of p4/canvas/documents feature PRs from the Earendil team.

---

## 2. Releases

None in the last 24 hours.

---

## 3. Hot Issues

1. **[#9129 — Windows bash timeout kill leaves pipeline processes orphaned](https://github.com/earendil-works/pi/issues/9129)** *(OPEN, 8 comments)*
   Longest-running open thread of the day. `killProcessTree` via `taskkill /F /T` fails to reap MSYS2/Git-for-Windows pipeline stages. Still unresolved since September — signals a real gap in Windows process management.

2. **[#13235 — `isMcpInputSchemaDeclarable` accepts invalid schemas, breaking every request](https://github.com/earendil-works/pi/issues/13235)** *(CLOSED, 2 comments)*
   Non-object root types (`"string"`, `["object","null"]`) pass validation and then break every downstream MCP call. Fast-closed but highlights a validation hole in the MCP tool-search path.

3. **[#13236 — MCP stdio double-reports parse errors on chunked oversized lines](https://github.com/earendil-works/pi/issues/13236)** *(CLOSED, 2 comments)*
   A single oversized line produces one error when read whole, two when chunked. Classic streaming-reader bug with a clean repro in the existing test suite.

4. **[#13232 — Multiplexed MCP tools with discriminator enums hidden in large-namespace views](https://github.com/earendil-works/pi/issues/13232)** *(CLOSED, 2 comments)*
   Tools behind `method`/`action`/`operation` discriminators vanish once a namespace exceeds `NAMESPACE_BUDGET` (6000 chars). Directly impacts discoverability in `pi-codemode`.

5. **[#13230 — TUI keystroke latency grows with retained context size](https://github.com/earendil-works/pi/issues/13230)** *(CLOSED, 2 comments)*
   Typing lags in long-lived sessions near the context ceiling, even with `pi -ne`. Performance regression tied to `buildContext` — important for heavy interactive users.

6. **[#12854 — `/compact` during a running turn aborts the turn instead of queueing](https://github.com/earendil-works/pi/issues/12854)** *(CLOSED, 2 comments)*
   `AgentSession.compact()` calls `await this.abort()` first, so manual `/compact` kills foreground tools. A UX regression with an easy fix.

7. **[#13219 — Gateway 429 with text-embedded retry delay never retried, exhausts to silent empty turn](https://github.com/earendil-works/pi/issues/13219)** *(CLOSED, 2 comments)*
   A 429 with `"Try again in 300 seconds"` in the body produces a zero-content assistant turn with no retry. Fleet operators will feel this one.

8. **[#13228 — Cancelled edit/write leaves file empty or truncated](https://github.com/earendil-works/pi/issues/13228)** *(CLOSED, 1 comment)*
   A failed call in a `Promise.all` of edits cancels siblings mid-write, producing 0-byte files. **Data-loss class bug** — worth flagging even though closed.

9. **[#13216 — `prepareCompaction` snapshots branch before `session_before_compact` handlers run](https://github.com/earendil-works/pi/issues/13216)** & **[#13217 — Repeated compaction summary text resolves to first entry](https://github.com/earendil-works/pi/issues/13217)**
   A pair of compaction correctness bugs from the same reporter, both pointing at fragile ordering/lookup logic in `agent-session.ts`.

10. **[#13220 — `nextTurn` custom messages lost on process exit, invisible to `hasPendingMessages`](https://github.com/earendil-works/pi/issues/13220)** *(CLOSED, 1 comment)*
    `pi.sendMessage(..., { deliverAs: "nextTurn" })` messages vanish on process exit but survive `/reload`. Inconsistency that breaks maintenance tooling.

Honorable mentions: [#13233 fdclone hijacks TTY on Debian/Ubuntu](https://github.com/earendil-works/pi/issues/13233) (regression of #2235), [#13206 auto-compaction fails then succeeds](https://github.com/earendil-works/pi/issues/13206), [#13218 Anthropic 5th `cache_control` block 400s](https://github.com/earendil-works/pi/issues/13218).

---

## 4. Key PR Progress

1. **[#13239 — feat(p4): canvas — board kind, store, presence (ERNDL-1863)](https://github.com/earendil-works/pi/pull/13239)** *(OPEN)*
   First of five canvas slices: introduces `pi.canvas` plugin and `pi.canvas.board` server-side. Agents' tools, view, and cursors follow.

2. **[#13237 — feat(p4): notes plugin removed, superseded by Markdown documents](https://github.com/earendil-works/pi/pull/13237)** *(OPEN)*
   Deletes `apps/p4/plugins/notes` and its German catalog. Marks a deliberate consolidation around Markdown documents as the content primitive.

3. **[#13234 — feat(coding-agent): ACPv2 agents as selectable virtual models](https://github.com/earendil-works/pi/pull/13234)** *(CLOSED)*
   Request-scoped streaming, retry suppression, idle-boundary commits exposed to extensions; lets remote agents project thought/text without re-executing tools.

4. **[#13225 — feat(env,p4): Windows terminals via ConPTY with bundled console host](https://github.com/earendil-works/pi/pull/13225)** *(OPEN)*
   Solves the `ENOTSUP` on Windows daemons by shipping a modern console host rather than relying on `conhost.exe`. Part of ERNDL-1782.

5. **[#13224 — feat(coding-agent): decision and image models in `models.json`](https://github.com/earendil-works/pi/pull/13224)** *(CLOSED)*
   Lets `models.json` declare classifier and image models; `modelOverrides` can now target them. Fixes #12140 fallout where every entry became a chat model.

6. **[#13226 — feat(p4): verified Radius people and groups in Share (ERNDL-1622)](https://github.com/earendil-works/pi/pull/13226)** *(CLOSED)*
   Pi owners can grant roles to verified Radius members/groups. First slice of the sharing work.

7. **[#13223 — fix(ai): drop catalog corrections for models upstream no longer lists](https://github.com/earendil-works/pi/pull/13223)** *(CLOSED)*
   Removes dead hand-written catalog entries. No generated catalog change — pure cleanup with a safety note.

8. **[#13222 — feat(ai): add Cloudflare Clef 2 to Workers AI](https://github.com/earendil-works/pi/pull/13222)** *(CLOSED)*
   Adds `@cf/cloudflare/clef-2` and makes the Clef image limit per-model (32 for Clef 2, was hard-capped at 4).

9. **[#13209 / #13201 / #13199 / #13200 / #13195 — p4 markdown documents & Home restyle](https://github.com/earendil-works/pi/pull/13209)**
   A coherent multi-slice landing: rename (#13209), comments on page (#13201), versioned view + edit mode (#13199), agent-write-with-base (#13200), and a Home screen restyle (#13195).

10. **[#13205 — feat(p4): config paths to `~/.config/pi` on all platforms, including Windows](https://github.com/earendil-works/pi/pull/13205)** *(CLOSED)*
    Phase 2 of the config-path rework. Windows joins macOS/Linux in `~\.config\pi`, dropping `APPDATA` lookup.

---

## 5. Hot Discussions

**Show and tell**
- **[#13214 — Kivio Desktop keeps Pi with Claude Code, Codex and other CLIs in one window](https://github.com/earendil-works/pi/discussions/13214)** *(0 comments, 👍 1)*
  A local Tauri workbench that drives the installed Pi CLI alongside Claude Code, Codex, Gemini CLI, and others, with agent-to-agent handoff including into git worktrees. The only discussion updated today — a good signal that the "Pi as a CLI backend in a multi-agent shell" pattern is finding real users.

---

## 6. Feature Request Trends

- **Extension rendering & display hooks.** Multiple requests want extensions to control more of the UI: [#13212 render user messages as components](https://github.com/earendil-works/pi/issues/13212), [#13208 header/gutter around consecutive transcript rows](https://github.com/earendil-works/pi/issues/13208). A clear "give extensions the same primitives Pi uses internally" theme.
- **Provider/model catalog breadth.** [#13227 Hopscotch as built-in provider](https://github.com/earendil-works/pi/issues/13227), [#13204 qwen-token-plan additions](https://github.com/earendil-works/pi/issues/13204), [#13210 Clef 2](https://github.com/earendil-works/pi/issues/13210). Users want provider onboarding to be zero-config, not a hand-written `models.json`.
- **Streaming & retry robustness.** [#13215 `streamIdleTimeoutMs` for OpenAI-compatible streams](https://github.com/earendil-works/pi/issues/13215), [#13219 retry-delay-in-body handling](https://github.com/earendil-works/pi/issues/13219). Requests to make long-running sessions self-healing.
- **Image handling fidelity.** [#13231 image `detail` for OpenAI completions/responses](https://github.com/earendil-works/pi/issues/13231), [#13174 skip unused encodings in resize worker](https://github.com/earendil-works/pi/issues/13174).
- **Durable/embedding hooks.** [#13187 `beforeRequest` on `CompactionTask`](https://github.com/earendil-works/pi/issues/13187), [#13211 `inspect()` preserving running tasks in read-only viewers](https://github.com/earendil-works/pi/issues/13211). Embedders want first-class observability.

---

## 7. Developer Pain Points

1. **MCP correctness under edge conditions.** Three issues in one day (#13235, #13236, #13232) all trace to under-tested paths in schema validation, streaming readers, and namespace budgeting. The MCP surface is growing faster than its tests.
2. **Compaction is fragile.** #13216, #13217, #13206, and #12854 all concern compaction — ordering bugs, text-equality lookups, silent failures, and destructive aborts. This is a high-traffic path with low tolerance for bugs.
3. **Silent failures are the worst kind.** #11223 (modelOverrides silently ignored), #13219 (429 becomes empty turn), #13220 (nextTurn messages silently dropped), #13192 (every `/new` waits for a fetch). Users repeatedly ask for *some* signal.
4. **Windows parity lags.** #9129 (orphaned processes), #13225 (ConPTY workaround), #13205 (config paths). Windows users are consistently second-class.
5. **Data-loss potential in Code Mode.** #13228 (0-byte files from cancelled sibling writes) is a serious class of bug for anyone running parallel edits.
6. **TUI performance at scale.** #13230 (keystroke latency), #13189 (asymmetric reflow on resize). Long sessions and narrow terminals expose layout and rendering assumptions.

---

*Generated 2026-12-16 from github.com/earendil-works/pi. All links resolve to issue/PR/discussion pages as cited.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-16

## 1. Today's Highlights

Qwen Code shipped **v0.30.3** with a notable web-shell/daemon feature: session PR detail cards now support **Update branch** and **Dismiss requested changes** actions, plus single-PR refresh in the conversation header. The TypeScript SDK advanced to **v0.1.55** (bundling CLI 0.30.3), keeping SDK and CLI releases tightly coupled. Meanwhile, the community surfaced two **P1 security issues** — a `folderTrust` bypass (#20897) and an extension-shipped subagent `mcpServers` trust leak (#20751) — signaling that trust-boundary hardening is now a top concern.

## 2. Releases

- **v0.30.3** — Session PR detail cards gain **Update branch** / **Dismiss requested changes** actions and single-PR refresh in the header PR entry (#20346); sessions auto-compact once and retry the pending turn.
- **v0.30.2** — Goal verifier feedback is retained until the continuation carrying it reaches the model, so rejected completions keep their reason (#20597); adds a one-click **Care Mode** preset with high-contrast colors.
- **v0.30.2-preview.0 / v0.30.2-nightly.20261215** — Pre-release snapshots of the above fixes.
- **sdk-typescript-v0.1.55 / v0.1.54** — SDK releases bundling CLI 0.30.3 and 0.30.2 respectively.
- **desktop-v0.30.3** — Desktop build aligned with the web-shell PR detail actions (#20346).

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724) — Main CI failed: Managed Agent gate (786 comments)** — A long-running CI failure thread from the dev bot. Despite `autofix/skip`, it remains the highest-traffic issue, reflecting persistent flakiness in the Managed Agent gate.
2. **[#20878](https://github.com/QwenLM/qwen-code/issues/20878) — CI: `session-route-table.test.ts` route-order mismatch (18 comments)** — Exact 135-route registration order broke. High comment velocity suggests active triage; already closed, indicating fast resolution.
3. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) — Main CI failed: no test identified (13 comments)** — Another dev-bot CI failure, part of a recurring pattern of unattributed main-branch breaks.
4. **[#18601](https://github.com/QwenLM/qwen-code/issues/18601) — Arch Linux packaging pins Node 24, conflicts with Node 26 (9 comments)** — Packaging/distro friction: `engines` says `>=22` but the Arch package pins LTS Krypton, conflicting with rolling `nodejs` 26. Highlights a gap between declared and packaged runtime support.
5. **[#19337](https://github.com/QwenLM/qwen-code/issues/19337) — Show weekly credit usage for Qwen Subscription login (6 comments)** — Users want `/usage` and a machine-readable `qwen usage --json` for subscription credit tracking. Clear demand for billing observability.
6. **[#18984](https://github.com/QwenLM/qwen-code/issues/18984) — Windows deferred standalone update hangs (6 comments)** — `qwen-update.bat` wait loop blocks when the awaited PID is dead, leaving updates stuck. A concrete Windows updater reliability bug.
7. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476) — tracking(serve): move `qwen serve` into its own package (5 comments)** — P1 refactor to decouple `packages/cli/src/serve` (197 module imports) into `@qwen-code/serve`. Architectural cleanup with broad downstream impact.
8. **[#13259](https://github.com/QwenLM/qwen-code/issues/13259) — Path-conditional rules never re-injected after eviction (4 comments)** — Core memory bug: `.qwen/rules/*.md` reminders are injected once, then evicted and never restored. Affects long-session correctness.
9. **[#14477](https://github.com/QwenLM/qwen-code/issues/14477) — SubagentStart hook `additionalContext` never reaches subagent (3 comments)** — Hook output is accepted but silently dropped before the subagent's first model request — a confusing no-op for hook authors.
10. **[#20769](https://github.com/QwenLM/qwen-code/issues/20769) — Prepared compaction: background summary writing (3 comments)** — Proposes off-send-path compaction to cut latency. Indicates growing focus on context-performance engineering.

## 4. Key PR Progress

1. **[#20890](https://github.com/QwenLM/qwen-code/pull/20890) — fix(managed-agent): populate `llmContent`/`returnDisplay` on Hosted PostToolUse** — Aligns Hosted hook payloads with the documented contract used by `coreToolScheduler` and ACP.
2. **[#18215](https://github.com/QwenLM/qwen-code/pull/18215) — fix(serve): recover detached background-shell liveness** — Lets the web shell detect whether detached background shells survive a daemon restart.
3. **[#20463](https://github.com/QwenLM/qwen-code/pull/20463) — feat(core): lossless transcript compaction with read-side 413 self-heal** — Strips attribution snapshots and re-anchor duplicates; read side heals oversized transcripts.
4. **[#20809](https://github.com/QwenLM/qwen-code/pull/20809) — feat(serve): `POST /session/:id/external-records` for native JSONL persistence** — Lets embedding hosts persist remote agent turns directly into a session transcript.
5. **[#20865](https://github.com/QwenLM/qwen-code/pull/20865) — feat(web-shell): standalone embedder APIs** — Five backward-compatible extension points for attachments, capabilities, draft scope, and composer control.
6. **[#20838](https://github.com/QwenLM/qwen-code/pull/20838) — fix(review): resolve fork-draft anchors, recover 422 via re-compose** — Fixes root cause of HTTP 422 in untrusted fork review pipeline with a clean fallback.
7. **[#20609](https://github.com/QwenLM/qwen-code/pull/20609) — feat(cli): align `qwen serve --managed` front-door options with daemon usage** — Adds hostname/TLS parity so `--managed` can be added to existing daemon commands without a reverse proxy.
8. **[#20837](https://github.com/QwenLM/qwen-code/pull/20837) — feat(web-shell): suggest continuing long tasks in a new chat** — Prompts continuation after ten successful full summaries, when the composer is idle.
9. **[#20419](https://github.com/QwenLM/qwen-code/pull/20419) — fix(web-shell): tighten iOS mobile keyboard clearance** — Fixes stacked vertical-space and duplicate hide-keyboard control issues on iPhone/iPad.
10. **[#20902](https://github.com/QwenLM/qwen-code/pull/20902) / [#20903](https://github.com/QwenLM/qwen-code/pull/20903) — hardening batch** — Reject non-string API error messages; anchor GitHub API host rewrite to a host boundary (blocks `api.github.com.evil.com` look-alike attacks).

## 5. Hot Discussions

No Discussion data was provided for this digest period; this section is omitted.

## 6. Feature Request Trends

- **Usage & billing observability** — `/usage`, statusline credit indicators, and `qwen usage --json` for subscription plans (#19337).
- **Context performance / compaction** — Prepared background compaction (#20769), lossless transcript compaction (#20463), and prompt-cache write/read auditing (#20905).
- **Hosted/Managed Agent performance** — Reducing Hosted Hook latency before the first model request (#20843), single-transaction output persistence (#20676).
- **Embedder & SDK extensibility** — Standalone web-shell embedder APIs (#20858), external-record persistence endpoints (#20809), SDK response-body/SSE lifecycle fixes (#20893).
- **MCP interoperability** — Include tool call id in `tools/call` `_meta` (#20830), fix paginated prompt/resource discovery (#20416).
- **Platform packaging & updates** — Node 26 support clarity on Arch (#18601), Windows updater hang fixes (#18984).

## 7. Developer Pain Points

- **CI instability on main** — Repeated dev-bot CI failure reports (#14724, #20878, #20732, #16521) dominate issue traffic, with "no test identified" failures eroding signal quality.
- **Security/trust boundary gaps** — Two P1 issues (#20897 folderTrust bypass, #20751 subagent `mcpServers` trust leak) show `trust: true` and workspace-loading paths still leak across boundaries.
- **Hook system reliability** — `SubagentStart` context silently dropped (#14477), unclear failure-handling semantics across hook types (#20821), Hosted `PostToolUse` contract mismatch (#20890).
- **Terminal/rendering regressions** — CLI leaves terminal modes enabled, breaking arrow keys in `mc` on Konsole (#19430); OpenTUI bold/italic invisible on light themes (#20772).
- **Cross-platform friction** — Windows updater hangs (#18984), iOS keyboard clearance (#20419), Linux terminal state (#19430), Arch packaging conflicts (#18601).
- **Auth & API key reliability** — Token Plan API key rejected with 401 on one device while working on another (#19914).

---
*Generated from github.com/QwenLM/qwen-code activity on 2026-12-16.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*