# AI CLI Tools Community Digest 2026-12-20

> Generated: 2026-12-19 23:49 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Tools Ecosystem
**Date: 2026-12-20 | Tools: Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI tools landscape on 2026-12-20 shows a maturing but unsettled category: no tool shipped a formal release in the standard 24-hour window except OpenCode (v2.6.5) and Qwen Code (v0.30.8), yet issue and PR volume across all seven repos remains extremely high — a sign that the ecosystem is in a *stabilization-and-hardening* phase rather than a feature-land-grab. Three cross-cutting themes dominate: **cost/context observability** (context bloat, cache misses, token accounting), **subagent/session reliability** (false success reporting, silent failures, state corruption), and **security trust boundaries** (sandbox escapes, permission classifier gaps, prompt-injection surfaces). Meanwhile, community engagement is concentrating on a few mega-threads — OpenCode's free-tier saga (488 comments) and Codex's `/rewind` demand (164 👍) — which suggests users are increasingly vocal about workflow fundamentals rather than novel capabilities. Notably, several tools (Pi, Qwen Code, OpenCode) are shipping rapid perf/architecture PRs, while the vendor-backed tools (Claude Code, Codex, Copilot CLI) show heavier triage backlogs and enterprise-identity concerns.

---

## 2. Activity Comparison

| Tool | Issues (updated window) | PRs (updated window) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | High (10+ hot, ~14 notable) | 2 (1 open, 1 closed) | N/A (not provided) | None (24h) |
| **OpenAI Codex** | High (~10 hot + cluster of Windows bugs) | ~12 (mostly `copyberry[bot]`) | High (3 Ideas, 3 Q&A, ~12 Show-and-tell) | None (24h) |
| **Gemini CLI** | High (>10 hot) | 10+ (11 noted) | N/A (not provided) | None (24h) |
| **GitHub Copilot CLI** | High (26 updated) | 1 (low-detail) | N/A (not provided) | None (24h) |
| **OpenCode** | High (10 hot, incl. 488-comment mega-thread) | 10 (mix open/closed) | N/A (not provided) | **v2.6.5 shipped** |
| **Pi** | High (26 updated, 10 hot) | ~50 touched (10 noted) | 1 active (Show-and-tell) | None (24h) |
| **Qwen Code** | High (10 hot, CI-noise heavy) | 10+ (11 noted) | N/A (not provided) | **v0.30.8 shipped** |

**Notes:**
- All tools report "no release in last 24h" except OpenCode and Qwen Code.
- Several repos have GitHub Discussions disabled upstream and rely exclusively on Issues as the community channel; these are marked **"N/A (not provided)"** rather than inactive. Only Codex publishes a meaningful Discussions section in this dataset.
- Copilot CLI's PR count (1, no description, 0 👍) is genuinely low and likely reflects an internal-review bottleneck rather than community inactivity.

---

## 3. Shared Feature Directions

Requirements appearing across **two or more** tool communities:

| Theme | Tools | Specific Needs |
|---|---|---|
| **Undo / rewind / checkpointing** | Codex (#9618, 👍164), OpenCode (session state), Pi (checkpoint restore) | Per-turn revert without manual commits; Codex users call lack of it "almost unusable" for iterative work |
| **Multi-agent cost & context observability** | Claude Code (#106025, #118276), Gemini CLI (#19561, #18836), Pi (#10956, #12242, #12965), Qwen Code (#21271) | Per-subagent token counts, step/context budgets, cache-hit-rate visibility, persistent task tracking vs. context rot |
| **Session/state durability** | Claude Code (#85026, #84508), OpenCode (#63920, #73570, #68981), Gemini CLI (#18836), Pi (#12770), Copilot CLI (#5799) | Sessions vanishing after crash, phantom "running" subagents, identity leakage across reauth, idle sessions jumping list order |
| **Sandbox & permission trust** | Claude Code (#84863, #118331, #84563), Gemini CLI (#30954, #30956, #30950), Copilot CLI (#2284, #5807), Codex (#61769) | Read restrictions, safer auto-mode classifier, WSL2 sandbox reliability, prompt-injection boundary hardening |
| **Plan / spec mode & discoverability** | Codex (#7355 official thread), Gemini CLI (#21968 skills not invoked), Copilot CLI (#5818 autonomous), Pi (#13394 Cmd+K) | Structured plan-then-execute; model should proactively invoke skills/subagents |
| **Headless / ACP / CI parity** | Copilot CLI (#5815, #5812), Gemini CLI (#30846 stream-json), Qwen Code (#19577), Claude Code (#110309 channels) | Non-interactive mode reliability, exit-code propagation, no interactive-only tool gaps |
| **Cross-session / cross-agent handoff** | Codex (#69040, #69002, #69423), OpenCode (#73659 multi-account) | Session-to-session messaging (Codex explicitly cites Claude Code parity), handoff correctness verification |
| **Enterprise/managed policy** | OpenCode (#73236 proxy), Qwen Code (#21519 tenant console), Copilot CLI (#5808 managed hooks) | Proxy settings, tenant isolation, managed-policy refresh noise |

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Feature focus** | Integration parity (Desktop/CLI/VS Code), sandbox model, multi-agent cost | TUI polish, MCP plumbing, Windows Computer Use | Agent subsystem correctness, AST tooling, untrusted-context security | Model/effort plumbing, enterprise auth, terminal theming | Desktop UX, PTY/process daemon, quota reliability | Long-session caching/compaction, Cmd+K discoverability | Managed Agent fleet ops, 1.0 event-driven kernel |
| **Target users** | Prosumer devs on Max subscriptions; multi-surface IDE users | Windows-heavy devs; cross-surface (mobile `Dots`, desktop) | Linux/Wayland users; extensibility-driven devs | Enterprise/GitHub-enterprise users; multi-account orgs | Desktop-centric, free-tier-then-paid funnel | Plugin/extension authors; coding-app users | Java/Spring enterprise embedders; multi-tenant fleets |
| **Technical approach** | Server-side context growth (regression window), hook ecosystem | Bot-driven internal iteration (`copyberry[bot]`), plugin reconciliation | Security-first PR wave (untrusted wrapping, SHA-256 verify) | OneAuth/Entra fast path, ACP protocol | Rune/NEON GPU-accelerated desktop, process daemon | Extension lifecycle API, cache-warming heuristics | Event-bus kernel migration, AOT (Bun) evaluation |
| **Notable divergence** | Only tool with active **sandbox escape** report (#84863) and **data-loss** auto-mode bug (#118331) | Only tool with major **Windows Computer Use** paralysis (dozen+ dupes) | Only tool with a **tie** bug (#11950 concurrent tool calls) and skill non-invocation (#21968) | Only tool with **identity isolation** bug (#5799 cross-account MCP) | Only tool with a **488-comment** community mega-thread (billing trust) | Only tool reporting **588-second** single compaction and 75k-token output | Only tool with dominant **CI-noise** issue pattern (auto-filed, 114 comments) |

---

## 5. Community Momentum & Maturity

**Most active / highest-momentum:**
1. **OpenCode** — v2.6.5 shipped; 488-comment mega-thread on free-tier reliability signals high emotional engagement (positive: users care enough to fight for it). Rapid PR cadence on desktop perf (NEON, SpatialNode) and PTY fixes from contributor pipeline.
2. **Pi** — 26 issues + ~50 PRs touched in one window, heavy Cmd+K feature batch, P0 caching issues actively in progress. Shows mature triage discipline (prio labels, repro-simulated tags).
3. **Qwen Code** — v0.30.8 shipped; major architectural migration (#17045 event-driven kernel, #19476 serve split) landed procedural-loop removal (#21509). This is the most *architecturally ambitious* iteration in the set.
4. **Gemini CLI** — Highest *security PR density* (five PRs closing untrusted-context and trust-dialog gaps in one day). Signals a hardening sprint.

**Most mature / largest, but slower feature velocity:**
- **Claude Code** and **OpenAI Codex** — Largest established user bases (evidenced by absolute comment/👍 counts), but their digests are dominated by *triage of regressions* (context growth, Windows deadlocks, state deletion) rather than forward feature motion. Claude Code's "holiday lull" PR volume (2 PRs) and Codex's bot-dominated PR stream indicate release trains are in maintenance mode for this window.
- **GitHub Copilot CLI** — Mature permission/config surface, enterprise-grade auth — but lowest PR throughput (1) and highest ratio of open permission/identity bugs. Momentum is *backlog-clearing*, not forward.

**Rapidly iterating (feature velocity):** OpenCode, Pi, Qwen Code, Gemini CLI.
**Holding pattern (triage-heavy):** Claude Code, Codex, Copilot CLI.

---

## 6. Trend Signals

Industry signals from community feedback, with reference value for developers:

1. **Cost becomes a first-class UX metric.** Claude Code's context-growth regression, Pi's 46% cache-hit-rate P0, and Codex's unexplained Plus deductions all point to *token economics being visible to end users for the first time*. **Actionable:** tools that expose per-turn/per-subagent cost telemetry (cache hit rate, context delta) will win trust; opaque billing will not.

2. **"Silent failure" is the new reliability frontier.** Gemini CLI's subagent reporting GOAL success after MAX_TURNS, Claude Code's "user refusal" misreporting, Pi's false timeouts, Qwen Code's ranged-read dedup stubs — across all tools, the loudest correctness complaints are about **misreported state**, not crashes. **Actionable:** truthful termination signals and loud failures are becoming table stakes.

3. **Security boundaries are being actively probed.** Three of Gemini CLI's top PRs, Claude Code's sandbox escape, and Qwen Code's agent-handoff injection concern (#21524) show the community finding prompt-injection and permission-classifier edge cases faster than vendors close them. **Actionable:** anyone running agents unattended should assume the permission classifier is *not yet* trustworthy for destructive shell operations.

4. **Session state is the weakest link.** Across six of seven tools, some form of state corruption (phantom subagents, list reordering, retained identities, stale virtual models) appears. **Actionable:** for long-running agent workflows, treat session state as *durable-but-untrusted* and build external checkpoints.

5. **The "team of agents" workflow is arriving before the tooling.** Codex discussions (#66591, #69040, #69423), Claude Code's multi-agent cost issue, and third-party tools (Pairloom, Swarmit, Ovis World, VayliAI) all describe users coordinating *multiple agents across tools* via external scaffolding. **Actionable:** native cross-session/cross-tool handoff (with correctness verification, per #69423) is the next major battleground — and currently unclaimed by any vendor.

6. **Enterprise adoption is outpacing enterprise features.** Proxy settings (OpenCode), tenant console (Qwen Code), managed policy (Copilot CLI), and Entra identity isolation (Copilot CLI) are all *newly surfacing as gaps* — a sign that corporate deployments are now common enough to expose them. **Actionable:** if evaluating for org use, audit identity isolation and managed-policy behavior before rollout.

---

*Report generated from 2026-12-20 community digests across seven repositories. Data reflects GitHub activity updated 2026-12-19 → 2026-12-20.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-20 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking

> Note: All PR comment counts were returned as `undefined` in the dataset. Ranking below reflects the PRs surfaced as most active/visible by the repository's comment-sorted feed, cross-referenced with related Issue traffic.

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|-----------|---------------|----------------------|--------|
| 1 | **[mcp-builder](https://github.com/anthropics/skills/pull/1742)** | Scaffolds MCP servers; fix addresses `mcp>=2.0.0` renaming of `streamablehttp_client` → `streamable_http_client` and custom header config via `create_mcp_http_client` | Breaking API change in MCP SDK; also tied to [#2211](https://github.com/anthropics/skills/pull/2211) (incomplete eval runs) — a cluster of mcp-builder reliability fixes | OPEN |
| 2 | **[skill-creator](https://github.com/anthropics/skills/pull/1298)** | Meta-skill for authoring Skills; isolates trigger evals, fixes Windows subprocess handling and runtime failure modes | Most-patched Skill in the repo: 4 open PRs (#1298, #1681, #1997) + Issues [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383), [#202](https://github.com/anthropics/skills/issues/202) | OPEN |
| 3 | **[pyxel](https://github.com/anthropics/skills/pull/525)** | Retro 2D game development in Python — pixel art, sprites, tilemaps, sound, input timing | Longest-lived active PR (Mar 2026 → Dec 2026); example-skills marketplace addition | OPEN |
| 4 | **[notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** + quantitative-resume-auditor | Transforms product/tech specs into concrete Notion tasks with acceptance criteria and progress tracking | Bundled two-skill submission; spec-to-task workflow demand | OPEN |
| 5 | **[document-typography](https://github.com/anthropics/skills/pull/514)** | Typographic QC for generated docs: orphan/widow control, numbering alignment | Argues quality issues affect *every* generated document — broad horizontal appeal | OPEN |
| 6 | **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Solidity/Rust smart-contract static analysis + Merkle audit proofs anchored to TON Blockchain | Vertical Web3 skill; novel on-chain notarization angle | OPEN |
| 7 | **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | Compiles Markdown → MP4 with Marp slides + human-like voiceover, zero-cost | Content-pipeline automation; multimodal output | OPEN |
| 8 | **[academy-guide](https://github.com/anthropics/skills/pull/1730)** *(maintenance)* | Fixes 2 dead `academy.claude.com/resources` URLs (verified HTTP 200) | Documentation-drift class of fix, recurring across repo | OPEN |

**Cross-cutting pattern:** the highest-attention PRs are *fix PRs to existing official Skills* (mcp-builder, skill-creator, docx, xlsx, pdf, pptx), not net-new Skills — the ecosystem's maintenance backlog is its most-watched surface.

---

## 2. Community Demand Trends

Distilled from Issues:

- **Workflow automation & org collaboration** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): org-wide skill sharing; users currently hand-deliver `.skill` files via Slack/Teams.
- **Security & trust boundaries** — [#492](https://github.com/anthropics/skills/issues/492) (47 comments, top issue): community skills published under the `anthropic/` namespace enable impersonation of official Skills.
- **Skill authoring & eval tooling** — [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383), [#202](https://github.com/anthropics/skills/issues/202): trigger-eval reliability, parallel-worker correctness, and best-practice guidance for `skill-creator`.
- **Context-budget discipline** — [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens, exhausting context in one call — demand for lazy-loading/segmented Skill content.
- **Memory & agent state** — [#1329](https://github.com/anthropics/skills/issues/1329): `compact-memory` symbolic notation for persistent agent notes.
- **Quality gates & governance** — [#1385](https://github.com/anthropics/skills/issues/1385) (reasoning quality pipeline: calibration → adversarial review → delivery verification), [#412](https://github.com/anthropics/skills/issues/412) (agent-governance safety patterns).
- **Cross-platform robustness** — [#1120](https://github.com/anthropics/skills/issues/1120): Windows `AF_UNIX` crash in xlsx; recurring Windows failures in skill-creator evals.
- **Account/platform plumbing** — [#1143](https://github.com/anthropics/skills/issues/1143) (7 comments, **22 👍 — highest upvote count**): change account email to prevent workspace data loss.

*Observed direction:* demand is shifting from "more Skills" toward **Skill reliability, evaluation correctness, security boundaries, and context economy** — i.e., ecosystem hardening over surface expansion.

---

## 3. High-Potential Pending Skills

Active-comment PRs not yet merged that are likely to land:

- **[PR #525 — pyxel](https://github.com/anthropics/skills/pull/525)** — active since Mar 2026, still updated Dec 2026; maintainers engaged via marketplace integration path.
- **[PR #1980 — webapp-testing hardening](https://github.com/anthropics/skills/pull/1980)** — removes `shell=True` from `with_server.py` (CWE-78 command injection); security-clean, low-controversy.
- **[PR #514 — document-typography](https://github.com/anthropics/skills/pull/514)** — broad applicability; strong "every document" framing.
- **[PR #1245 — notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** — spec→task translation fills a visible workflow gap.
- **[PR #1975](https://github.com/anthropics/skills/pull/1975) / [#1792](https://github.com/anthropics/skills/pull/1792) — pptx & docx error-handling fixes** — narrow, well-scoped, tied to filed issues (#1809); typical fast-merge candidates.
- **[PR #2019 — xlsx external-link resolution](https://github.com/anthropics/skills/pull/2019)** — fixes [#2013](https://github.com/anthropics/skills/issues/2013); corrects false negatives in worksheet-scoped defined names.
- **[PR #1703 — md2video-audio](https://github.com/anthropics/skills/pull/1703)** — novel Markdown→video pipeline; zero-cost positioning aids adoption.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not for new Skills but for trust, correctness, and context efficiency in the existing ones — security hardening of the `anthropic/` namespace, reliable trigger evaluation in `skill-creator`, and non-bloated Skill loading, as the official Skill set matures from showcase to production dependency.**

---

# Claude Code Community Digest — 2026-12-20

## 1. Today's Highlights

No new releases landed in the past 24 hours, but issue activity remains intense: a long-running GitHub Connector bug (#32479) has ballooned to 114 comments and 153 👍, making it the most-engaged open thread in the tracker. Meanwhile, a cluster of fresh reports (#118276, #117998, #118331) points to a real regression in context growth and Bash output handling introduced around v2.1.351, with cost implications for subscription users. Security-adjacent concerns also resurfaced, from sandbox escape via `settings.json` (#84863) to an auto-mode `rm -rf` that deleted a sibling repo (#118331).

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#32479](https://github.com/anthropics/claude-code/issues/32479)** — GitHub Connector works in Claude Desktop but is invisible to Claude Code. 114 comments, 153 👍. Still open since March; the highest-signal thread on integration parity between Desktop and Code surfaces.
2. **[#118276](https://github.com/anthropics/claude-code/issues/118276)** — Context grows ~3x faster per call since 2.1.351 due to larger Bash outputs, raising subscription usage. A fresh regression with a clear reproduction; users are correlating it directly with cost.
3. **[#117998](https://github.com/anthropics/claude-code/issues/117998)** — Sudden increase in tool output size and context growth since 2026-12-15 ~02:50 UTC, same CLI version and model. Companion report to #118276, suggesting a server-side or backend change rather than a client one.
4. **[#84863](https://github.com/anthropics/claude-code/issues/84863)** — Sandbox: filesystem reads are unrestricted, and the agent can silently break its own sandbox by editing `settings.json`. Now closed, but the underlying design gap (no `allowRead`) is worth tracking.
5. **[#118331](https://github.com/anthropics/claude-code/issues/118331)** — Auto-mode approved `rm -rf $VAR` with an unquoted path containing a space → deleted an entire sibling repository. Data-loss severity; highlights gaps in the permission classifier for shell-quoting edge cases.
6. **[#106025](https://github.com/anthropics/claude-code/issues/106025)** — Feature request: per-subagent token visibility and step/context limits, citing a 2.4B-token multi-agent run where 98% of tokens were re-sent context. Strong data-backed case for multi-agent cost observability.
7. **[#116895](https://github.com/anthropics/claude-code/issues/116895)** — Desktop app: a tool call interrupted by a new message is reported to the model as "the user's refusal." Misleading tool-result semantics that can derail agent loops; parallels the feature request in #118867.
8. **[#118867](https://github.com/anthropics/claude-code/issues/118867)** — Feature request: a new chat message should never kill a running command, and cancellations should always name their cause. Directly addresses the UX fallout from #116895.
9. **[#88843](https://github.com/anthropics/claude-code/issues/88843)** — Claude Desktop Linux beta: support Fedora/RHEL and atomic distros (Bazzite, Silverblue, Kinoite). 40 👍 — the packaging gap is a top Linux adoption blocker.
10. **[#110309](https://github.com/anthropics/claude-code/issues/110309)** — Channels (`notifications/claude/channel`) are silently dropped in the VS Code extension, with no way to opt in non-interactively. Blocks external wake-up workflows for IDE users.

**Also notable (closed/stale):** [#85053](https://github.com/anthropics/claude-code/issues/85053) bundled workflows not enumerated in model context; [#85075](https://github.com/anthropics/claude-code/issues/85075) stale `MEMORY.md` loaded with no freshness signal; [#84563](https://github.com/anthropics/claude-code/issues/84563) WSL2 sandbox silently downgrading to unsandboxed execution; [#84540](https://github.com/anthropics/claude-code/issues/84540) request to sort sidebar by recency.

## 4. Key PR Progress

Only two PRs were updated in the window, and neither is a feature-landing change; both are maintenance-level.

1. **[#116004](https://github.com/anthropics/claude-code/pull/116004)** (OPEN) — `Check flag values in gh.sh`: stricter value parsing in `scripts/gh.sh`, rejecting values starting with `-`, refusing flags missing their value, and requiring a number for `--comments` in searches. Small but useful hardening of internal tooling.
2. **[#24321](https://github.com/anthropics/claude-code/pull/24321)** (CLOSED) — `fix(hookify): make file rules match Write tool content`: resolves `new_text` matching for `Write` payloads (`tool_input.content`), including legacy `event: file` + `pattern` rules. Fixes a silent hook-matching gap.

*Low PR volume in this window reflects the holiday lull; contribution throughput will be worth watching next week.*

## 5. Hot Discussions

No Discussions data was provided in this dataset. Section omitted.

## 6. Feature Request Trends

Distilling across all issues in the window, the most persistent feature directions are:

- **Multi-agent cost & context observability** — per-subagent token counts, step limits, and context budgets (#106025), plus faster context-growth diagnostics (#118276, #117998).
- **Desktop/CLI/IDE surface parity** — rate limits in hook payloads (#84904), channels in VS Code (#110309), GitHub Connector parity (#32479), consistent code-block rendering across Desktop and Remote Control (#84965).
- **Resilient session semantics** — don't kill running commands on new message, name cancellation causes (#118867, #116895), distinguish "idle" vs "gone" in `isRunning` (#84868).
- **Sandbox & permission model completeness** — read restrictions (#84863), safer auto-mode classifier for shell quoting (#118331), WSL2 sandbox reliability (#84563).
- **Platform packaging & UX** — Fedora/atomic Linux support (#88843), sidebar recency sort and section organization (#84540, #117306), persistent mascot in VS Code (#118873).

## 7. Developer Pain Points

1. **Cost opacity under subscription limits** — users report hitting a high percentage of weekly Max limits without in-run signal, and now a regression is accelerating context growth (#118276, #117998, #106025). The perceived link between tool-output verbosity and billing is the single most emotional theme this week.
2. **Security and sandbox trust** — a closed-but-unresolved read-restriction gap (#84863), an auto-approved `rm -rf` that deleted a sibling repo (#118331), and silent sandbox downgrades on WSL2 (#84563) collectively erode confidence in the permission classifier.
3. **Silent failures and misleading tool results** — headless sessions exiting "success" with orphaned subagents (#85066), interrupted calls reported as "user refusal" (#116895), and sandbox init failing without a hard error (#84563). Developers want failures to fail loudly.
4. **Cross-surface inconsistency** — Desktop vs VS Code vs Remote Control behavior diverges on connectors (#32479), rate-limit hooks (#84904), channels (#110309), and rendering (#84965), forcing users to reason about which client they're in.
5. **Session/workspace state fragility** — Bash cwd drifting across git worktrees (#85026), sessions vanishing from the list after a crash (#84508), and stale auto-memory with no freshness signal (#85075).

*Digest generated from github.com/anthropics/claude-code activity for 2026-12-20.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-20

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue tracker activity remains very high. Windows 10 Computer Use capture deadlocks continue to dominate, with a cluster of closed reports (#35446, #50362, #50749, #59303, #51245, #51358, #59422, #55185, #59089, #57651, #62522, #53252, #60666) all updated on 2026-12-19. Meanwhile, the top-voted open issue is a desktop app gap: archived Codex cloud tasks cannot be permanently deleted (#46182). On the PR side, the batch of `copyberry[bot]` TUI/session PRs indicates active internal iteration on rendering and state management.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#35446 [CLOSED] Windows 10 Computer Use deadlocks awaiting SoftwareBitmap conversion inside FrameArrived** — 71 comments, 👍1. The single highest-activity issue in the window; a frame-capture deadlock in `FrameArrived` that blocks Computer Use on Windows 10 22H2. Its resolution is significant because it likely underpins the many duplicate capture-timeout reports. [Link](https://github.com/openai/codex/issues/35446)

2. **#46182 [OPEN] Desktop app: archived Codex cloud tasks have no Delete action, only Unarchive** — 41 comments, 👍27. Highest-voted open item. Users cannot permanently remove archived cloud tasks; archiving is not deletion. This is a straightforward data-lifecycle/UX gap with clear community demand. [Link](https://github.com/openai/codex/issues/46182)

3. **#61769 [OPEN] [Windows] Elevated sandbox reports ready with missing runner alias and managed accounts Staged** — 29 comments, 👍3. Sandbox readiness is misreported when the runner alias is absent, risking execution under a falsely "ready" state. Relevant to anyone relying on sandbox guarantees for agent execution. [Link](https://github.com/openai/codex/issues/61769)

4. **#50362 [CLOSED] [Windows 10] Computer Use window capture times out while accessibility reads work** — 23 comments, 👍2. Cleanly isolates the failure: UIA reads succeed, screenshots fail, and coordinate-based clicks are impossible without geometry. A useful repro for triage. [Link](https://github.com/openai/codex/issues/50362)

5. **#41399 [CLOSED] [macOS][Desktop] Deleted ChatGPT conversations remain in sidebar after full local profile reset** — 16 comments, 👍15. Second most-upvoted item. Deleted conversations persist in the Codex sidebar even after a full local profile reset, a privacy/state-sync concern. [Link](https://github.com/openai/codex/issues/41399)

6. **#42236 [CLOSED] [bug, app, session] Deleted ChatGPT chats remain in Codex sidebar and cannot be removed** — 15 comments. Cross-platform duplicate of #41399 (Windows 11 this time), reinforcing that the sidebar state bug is not OS-specific. [Link](https://github.com/openai/codex/issues/42236)

7. **#69271 [OPEN] [bug, windows-os, app] Windows desktop app fails to install: AppContainer access denied (0x80073CF6 / 0x80070005)** — 7 comments. Fresh report (created 2026-12-19) that installation fails from both Microsoft Store and offline MSIX. A hard blocker for Windows onboarding. [Link](https://github.com/openai/codex/issues/69271)

8. **#49918 [OPEN] [Dots][iOS] Push notifications stop after deleting and recreating a dot** — 6 comments, 👍4. Notification state is not reset when a dot is recreated, leaving the user silently unsubscribed. Notable for the Dots/iOS surface. [Link](https://github.com/openai/codex/issues/49918)

9. **#59276 [CLOSED] [Linux][Chrome] Page actions fail immediately with undefined timeoutMs; discovery works** — 7 comments, 👍1. Browser control discovers the Chrome extension and lists tabs, but all page actions fail with `Cannot read properties of undefined (reading 'timeoutMs')`. A clean API contract bug. [Link](https://github.com/openai/codex/issues/59276)

10. **#69189 [OPEN] [bug, auth, rate-limits] Plus shared usage: unexplained Unknown deductions, incomplete analytics and repeated sign-outs** — 4 comments. Post-rollout accounting anomalies for Plus shared usage: unknown deductions, analytics gaps, and forced sign-outs (Dec 16–18). Trust-affecting for paying users. [Link](https://github.com/openai/codex/issues/69189)

Also worth noting: **#69416 [OPEN] [model-behavior, CLI, safety-check]** — GPT-6.3 Astra returning `cyber_policy` on five consecutive Unity QA turns, including one that ran over 46 hours. Early but potentially significant model-behavior signal. [Link](https://github.com/openai/codex/issues/69416)

## 4. Key PR Progress

The vast majority of PRs updated in the last 24 hours are `copyberry[bot]` changes targeting the TUI, session lifecycle, and plugin/MCP plumbing. Grouped highlights:

1. **#69475 — Reuse eligible thread connections for full MCP server status requests.** Avoids spawning a second stdio server process when the thread is already connected; passes detail level through to the runtime. [Link](https://github.com/openai/codex/pull/69475)

2. **#69471 — Keep the TUI working row visible while assistant messages stream.** Prevents composer shift and the false impression that a turn has finished while it is still running. [Link](https://github.com/openai/codex/pull/69471)

3. **#18124 — feat: add support for `CODEX_AUTH_HOME`.** Long-lived feature branch finally updated; separates auth storage from `CODEX_HOME` to support read-only/offline agent spawning. [Link](https://github.com/openai/codex/pull/18124)

4. **#69322 — Gate member usage and usage limit warnings independently in the TUI.** `codex-hide-member-usage` now also hides ChatGPT quota rows in `/status` while preserving token/context info; reset redemption still possible for eligible users. [Link](https://github.com/openai/codex/pull/69322)

5. **#69320 — Skip redundant dynamic tool catalog writes to thread history.** Deduplicates catalog writes when clients resend equivalent tool lists in a different order, clearing temporary resume overrides. [Link](https://github.com/openai/codex/pull/69320)

6. **#69310 — Refresh the model catalog on per-model ETag mismatches.** Fixes a cache-freshness bug: a matching per-model ETag no longer renews TTL for other models; reads `x-model-etag` from SSE and WebSocket metadata. [Link](https://github.com/openai/codex/pull/69310)

7. **#69303 — Allow bounded parallel plugin downloads during reconciliation.** New `CODEX_MAX_PARALLEL_PLUGIN_DOWNLOADS` env var, up to 8 concurrent bundles, capped at 16 MiB of declared sizes per batch; serial by default. [Link](https://github.com/openai/codex/pull/69303)

8. **#69301 — Encapsulate the lifecycle of turn environments.** Makes startup/selection/connection states explicit so callers can distinguish "selected but starting" from "ready but offline." [Link](https://github.com/openai/codex/pull/69301)

9. **#69297 — Bound remote metadata lookups during executor and MCP discovery.** Adds per-lookup timeouts so a stalled `environment/info` request can no longer hold up discovery past the MCP config RPC timeout. [Link](https://github.com/openai/codex/pull/69297)

10. **#69288 — Skip unnecessary catalog lookups in `codex plugin list --json`.** Prevents a catalog fetch failure from blocking JSON listing of already-installed plugins. [Link](https://github.com/openai/codex/pull/69288)

Also of note: **#69268 — Enable plugin reconciliation for registered remote executors** (advertises `plugin/reconcile` on `--remote` executors with local ChatGPT auth) and **#69318 — Reveal earlier messages when scrolling to the top of the TUI transcript**. [Link](https://github.com/openai/codex/pull/69268) · [Link](https://github.com/openai/codex/pull/69318)

## 5. Hot Discussions

### Ideas
- **#9618 — How is there not a /rewind or /revert feature?** (26 comments, 👍164). The single highest-engagement thread across the entire dataset. Users compare Codex unfavorably to OpenCode and Claude Code for lack of undo; argues that without per-change commits, Codex is "almost unusable" for iterative work. [Link](https://github.com/openai/codex/discussions/9618)

- **#7355 — Plan / Spec Mode** (29 comments, 👍42). Official OpenAI thread (`etraut-openai`) soliciting community input on a planning/spec'ing mode; directly references the many requests in #2101. High signal for roadmap direction. [Link](https://github.com/openai/codex/discussions/7355)

- **#64264 — Keeping long-running Codex conversations on track while exploring related topics** (9 comments). Proposes conversation-direction management for multi-turn debugging/research sessions that drift. [Link](https://github.com/openai/codex/discussions/64264)

- **#69334 — Skydive для Windows: прямой доступ к системному звуку и звуку приложений.** Request for direct system/app audio capture (rather than microphone-only) in Skydive on Windows. [Link](https://github.com/openai/codex/discussions/69334)

### Q&A
- **#66591 — [ANSWERED] How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex?** (32 comments). The busiest Q&A: coordinating both agents as a collaborating team rather than parallel runners. [Link](https://github.com/openai/codex/discussions/66591)

- **#69040 — How can multiple Codex sessions communicate with each other?** (3 comments). Notes Claude Code has cross-session messaging; asks for the equivalent in Codex. [Link](https://github.com/openai/codex/discussions/69040)

- **#69050 — What do you do while a long agent task is running?** (1 comment). Practical workflow question about side-by-side task execution vs. context loss. [Link](https://github.com/openai/codex/discussions/69050)

### Show and tell
- **#51228 — A user-built continuity architecture for ChatGPT Projects: boot protocol + external canonical state + forced retrieval escalation** (3 comments). Non-programmer-authored workaround for ChatGPT's lack of continuity — notable for how much effort users invest in compensating. [Link](https://github.com/openai/codex/discussions/51228)

- **#69002 — Pairloom: Claude Code drafts a handoff, a person sends it, a fresh Codex session continues in one MCP call** (2 comments). Cross-agent handoff tooling. [Link](https://github.com/openai/codex/discussions/69002)

- **#69423 — A two-worktree test for Codex handoffs that look complete but miss the fix** (2 comments). Demonstrates that two worktrees can report the same commit while only one contains the fix — a real hazard for handoff workflows. [Link](https://github.com/openai/codex/discussions/69423)

- **#69433 — Ovis World: a 3D Godot studio for monitoring and driving live Codex sessions.** Monitors many Codex/Claude sessions across machines; each session gets a desk in a 3D office to surface buried approval prompts. [Link](https://github.com/openai/codex/discussions/69433)

- **#69309 — [Open Source] Evowl 🦉 — A little owl that tests your AI agent in the wild.** Open-source agent evaluation tooling. [Link](https://github.com/openai/codex/discussions/69309)

Additional domain-specific Show-and-tell entries: #69436 (Rhino/Grasshopper site ranker skill), #69296 (Ziwei Doushu MCP with 1986–1991 China DST detection), #69295 (DatumGuard DXF verification), #69280 (FormsFort contact-form preview), #69382 (voice-note-to-prototype flow), #69366 (SWARMIT subagent messaging), #69487/#64869 (data-comparison edge cases).

## 6. Feature Request Trends

- **Undo/rewind/checkpointing is the loudest unmet need.** #9618 (👍164) dwarfs everything else. Users want per-turn revert without manual commits.
- **Native planning/spec mode.** Official #7355 thread plus the historical backlog in #2101 signals strong appetite for a structured plan-then-execute workflow.
- **Cross-session / cross-agent communication and handoff.** #69040, #66591, #69002, #69423, #69299, #69366, #69280 collectively describe a "multi-agent team" workflow that Codex does not yet natively support.
- **Data lifecycle controls in the desktop app.** Permanent deletion of archived cloud tasks (#46182), deletion propagation for ChatGPT conversations (#41399, #42236).
- **Session observability and notification reliability.** #69050 and #69433 point to demand for better visibility into long-running/parallel sessions; #49918 flags broken push notification state.
- **Browser-control API consistency.** #59276 and #61482 both request the same fix: page navigation/actions must not fail on undefined `timeoutMs`.

## 7. Developer Pain Points

- **Windows 10 Computer Use screenshot capture is chronically broken.** At least a dozen issues updated on 2026-12-19 share the signature `FrameArrived timed out` / `window capture timed out`, often with a D3D11 lock or bitmap-conversion deadlock. Discovery and accessibility reads work; only pixels fail. Users repeatedly note that standalone `Windows.Graphics.Capture` probes succeed, indicating a bug in the installed component rather than the OS.
- **State deletion does not actually delete.** Both ChatGPT conversation deletion (#41399, #42236) and cloud task archiving (#46182) leave artifacts behind, and a full local profile reset does not clear the sidebar.
- **Installation and sandbox readiness are unreliable on Windows.** Install fails with `AppContainer access denied` (#69271), and elevated sandboxes can report ready with a missing runner alias (#61769) — the latter undermines trust in sandbox guarantees.
- **Usage accounting and auth stability.** #69189 reports unexplained shared-allowance deductions, incomplete analytics, and repeated sign-outs following the December rollout — an issue class that erodes confidence among paying Plus/Pro users.
- **Long-running turns can silently balloon.** #69416 reports a 46-hour turn and repeated `cyber_policy` terminations on benign Unity QA work, raising concerns about runaway execution and false-positive safety refusals.
- **Small but constant TUI/UX friction** (rate-limit widget readability #20201, non-clickable markdown links #34749, stray PowerShell window flashes #33891) shows that polish debt across surfaces remains a recurring complaint despite ongoing internal PR work.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-20

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remained intense across the agent subsystem. The dominant themes are **subagent reliability** (false success reports, missing skill invocation, browser agent failures) and **security hardening** (untrusted context wrapping, MCP sandboxing, model download verification). A wave of small-to-medium correctness PRs from the community also arrived, fixing everything from float drift in token estimation to `mcp add -e` value corruption.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success** (p1, 14 comments, 👍2)
   `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` even though it hit the turn limit before doing any analysis. This is the highest-traffic issue of the day and a correctness bug in the agent's termination semantics — silent failure masking is the worst class of agent bug. Flagged `need-retesting`.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing & post-execution intent routing** (p2, 9 comments)
   Proposal to lean into Gemini 3's native bash affinity by sandboxing POSIX tool chains rather than restricting them. Large-effort enhancement; sustained maintainer interest suggests this is a strategic direction, not a one-off.

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — browser_agent session takeover & lock recovery** (p3, 8 comments)
   The browser agent's fail-fast behavior on locked profiles (persistent session mode, orphaned processes) makes it fragile in real workflows. Community wants automatic takeover instead of a hard stop.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — Assess AST-aware file reads, search, and mapping** (p2, 7 comments, 👍1)
   EPIC tracking whether AST-aware tooling reduces wasted turns and token noise from misaligned reads. Directly relevant to the token-bloat complaints tracked elsewhere.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini does not use skills and sub-agents enough** (p2, 7 comments)
   Anecdotal but widely felt: the model won't invoke custom skills (gradle, git) unless explicitly told. This undermines the entire extensibility story and is a high-leverage behavioral fix.

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** (p1, 5 comments, 👍1)
   Linux/Wayland users hit a hard failure in the browser subagent. p1 and platform-specific — a meaningful slice of the developer population is blocked.

7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model creates tmp scripts in random spots** (p2, 4 comments)
   Shell-execution-restricted models scatter edit scripts across directories, creating cleanup overhead before commits. A concrete workflow-tax issue that compounds on large repos.

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should stop/discourage destructive behavior** (p2, 4 comments, 👍1)
   `git reset` / `--force` used when safer alternatives exist; same concern for DB mutations. Safety-critical for anyone letting the agent run unattended.

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (p2, 3 comments)
   Tool-count explosion causes hard API failures. As MCP adoption grows, this ceiling will be hit more often; needs smarter tool scoping.

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — Output hook causes crash** (p1, 3 comments)
    Reproducible crash during final summary output in a "get-shit-done"-style workflow. p1 crash on a common pattern.

*Honorable mentions:* [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) (persistent file-based task tracking vs. context-rot-prone WriteToDo), [#21432](https://github.com/google-gemini/gemini-cli/issues/21432) (agent self-awareness of its own CLI flags/hotkeys).

---

## 4. Key PR Progress

1. **[#30883](https://github.com/google-gemini/gemini-cli/pull/30883) — Sandbox stdio MCP servers & enforce extension enablement limits** (size/l)
   Closes silent bypasses where `extensions.disabled`, corrupt enablement entries, or user-scope disables could be circumvented. Security-relevant and broad.

2. **[#30961](https://github.com/google-gemini/gemini-cli/pull/30961) — Show checkpoint names in ACP restore list** (p3, size/s)
   Fixes `/restore` showing identical "Unknown" entries dated 1970 — a small but high-annoyance UX fix.

3. **[#30877](https://github.com/google-gemini/gemini-cli/pull/30877) — Fast-path probes in agent sanitization utilities** (size/m, size/l)
   Cheap substring probes skip regex passes for benign text; redaction output unchanged. Pure performance win on the agent hot path.

4. **[#30878](https://github.com/google-gemini/gemini-cli/pull/30878) — Avoid float drift in `estimateTextTokens`** (size/s, size/m)
   Fixes undercounting for exact multiples of `charsPerToken` caused by accumulating `1/charsPerToken`. Subtle but affects context budgeting correctness.

5. **[#30953](https://github.com/google-gemini/gemini-cli/pull/30953) — Discover skills from `.agents` directory** (size/m)
   Adds `.agents/skills` discovery alongside `.gemini/skills`, including when `.gemini` is absent. Directly addresses skill-discovery friction.

6. **[#30954](https://github.com/google-gemini/gemini-cli/pull/30954) — Case-insensitive escaping of `</untrusted_context>` in `wrapUntrusted`** (size/s)
   Closes a prompt-injection gap where mixed-case closing tags could escape the untrusted boundary. Security hardening.

7. **[#30956](https://github.com/google-gemini/gemini-cli/pull/30956) — Wrap MCP `resource_link` blocks in untrusted_context** (size/s)
   Extends the untrusted boundary already applied to `text` and embedded `resource` blocks to `resource_link` from MCP servers. Consistent trust modeling.

8. **[#30951](https://github.com/google-gemini/gemini-cli/pull/30951) / [#30949](https://github.com/google-gemini/gemini-cli/pull/30949) — Verify Whisper model downloads against pinned SHA-256**
   Two competing PRs fix the same integrity gap: downloads were only length-checked (and only with `Content-Length`). Supply-chain-relevant.

9. **[#30950](https://github.com/google-gemini/gemini-cli/pull/30950) — List symlinked skills in folder trust discovery** (size/m)
   The trust dialog previously omitted symlinked workspace skills that the loader would happily load post-trust. Transparency fix with security overtones.

10. **[#30846](https://github.com/google-gemini/gemini-cli/pull/30846) — Report nonzero shell exits in stream-json tool results** (size/m)
    A command exiting 42 no longer surfaces as a successful `tool_result` in headless `--output-format stream-json`. Important for CI/scripting consumers.

*Also notable:* [#30947](https://github.com/google-gemini/gemini-cli/pull/30947) (Windows YAML lint fix), [#30952](https://github.com/google-gemini/gemini-cli/pull/30952) (`mcp add -e KEY=value` no longer truncates at second `=`), [#30882](https://github.com/google-gemini/gemini-cli/pull/30882) (CRLF `/rewind` fix), [#30955](https://github.com/google-gemini/gemini-cli/pull/30955) (LLMJudge verdict misclassification).

---

## 5. Hot Discussions

No Discussion data was provided in the source dataset; this section is omitted.

---

## 6. Feature Request Trends

- **Subagent orchestration & observability**: backgroundable local agents via Ctrl+B ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), subagent trajectory visibility via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), eval strategy for subagents ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)), and shared memory / parallel subagent collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)).
- **AST-aware codebase tooling**: multiple linked issues ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) investigating AST grep/tilth/glyph for precise reads and searches.
- **Token frugality**: surgical code discovery ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)) and persistent file-based task tracking to combat context rot ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Skill/subagent adoption**: making the model actually use skills and subagents proactively ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), subagent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)), and curated in-repo subagent examples ([#18283](https://github.com/google-gemini/gemini-cli/issues/18283), [#22600](https://github.com/google-gemini/gemini-cli/issues/22600)).
- **Safety guardrails**: discouraging destructive git/DB operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) and per-workspace policy support ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).

---

## 7. Developer Pain Points

- **Silent failures mask real problems.** The top issue (#22323) is a subagent claiming success after hitting MAX_TURNS; #30846 shows shell exit codes lost in stream-json. Developers want truthful termination signals.
- **Agent fragility in real environments.** Wayland browser failures (#21983), locked-profile fail-fast (#22232), interactive-prompt hangs (#22465), and crashes during output (#22186) all break unattended workflows.
- **Workspace pollution.** The model scatters temporary edit scripts across directories (#23571), creating cleanup burden before commits.
- **Scale ceilings.** Tool-count >128 triggers 400 errors (#24246); large file reads firehose context (#19561); skills don't fire when relevant (#21968).
- **Security trust boundaries keep leaking.** Three separate PRs today (#30954, #30956, #30950) close gaps in the untrusted-context boundary and trust-dialog transparency — a sign the community is actively probing these surfaces.
- **Platform rough edges.** Windows shell pipelines (#30947), CRLF rewind failures (#30882), and `mcp add -e` value truncation (#30952) show a steady stream of small platform-specific fixes.

---

*Generated from github.com/google-gemini/gemini-cli activity on 2026-12-19 (digest date 2026-12-20).*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-20

---

## 1. Today's Highlights

The Copilot CLI repo saw no new releases in the last 24 hours, but issue traffic remained intense with **26 issues updated**, including a spike of new triage items opened on 2026-12-19. A notable theme this period is **reasoning-effort handling mismatches** for Gemini models (`xhigh` silently recorded as `medium`) and **session/permission-state inconsistencies** (MCP identity reuse after reauth, `/add-dir` persistence, managed-policy hook overrides). Several long-standing permission and configuration bugs were closed, indicating active triage resolution even amid the high open-issue volume.

---

## 2. Releases

No new releases were published in the last 24 hours. Omit.

---

## 3. Hot Issues

1. **[#2284 [CLOSED] [area:permissions] Feature Request: Persist /add-dir allowed directories across sessions](https://github.com/github/copilot-cli/issues/2284)** — 22 👍, 5 comments. Highest-engagement issue this period; developers want `/add-dir` permission grants to survive session restarts. Closed, signaling a likely fix or acceptance path.

2. **[#5799 [OPEN] [area:sessions, area:mcp] Resumed chat appears to retain the previous MCP identity after reauthentication](https://github.com/github/copilot-cli/issues/5799)** — Security-relevant: a resumed session sent a Dataverse MCP read under a **previous Entra account identity** after reauth. This is a serious isolation concern for multi-account enterprise users.

3. **[#5818 [OPEN] [triage] Repeated permission interruptions and unsupported subagent model block autonomous engineering](https://github.com/github/copilot-cli/issues/5818)** — v1.0.128 on Windows/PowerShell; repeated approval prompts and subagent model gaps defeat Autopilot workflows. Reflects broader friction with autonomous operation.

4. **[#3823 [CLOSED] [area:models] Reasoning effort "xhigh" silently downgraded to "medium"](https://github.com/github/copilot-cli/issues/3823)** — Long-running bug (opened June 2026) finally closed. Impacted `claude-opus-4.6` / `claude-sonnet-4.6` where `xhigh` fell back to model default rather than clamping to `max`.

5. **[#5518 [OPEN] [area:agents, area:models] Gemini 4 Neon and Hydrogen: usage records report medium for xhigh task requests](https://github.com/github/copilot-cli/issues/5518)** — Related to #3823; the `task` tool advertises `xhigh` but usage telemetry records `medium`, creating billing/observability mismatches.

6. **[#5814 [OPEN] [area:agents, area:models] task: gemini-4-carbon xhigh recorded as medium without warning event](https://github.com/github/copilot-cli/issues/5814)** — Fresh (2026-12-19) report: zero warning events emitted while subagent records conflict. Highlights a lack of diagnostics when effort levels are silently coerced.

7. **[#5806 [OPEN] [area:authentication, area:mcp] MCP Entra sign-in ignores advertised authorization server](https://github.com/github/copilot-cli/issues/5806)** — The OneAuth "Entra fast path" ignores RFC 9728 protected-resource metadata and always issues `/v2.0` tokens from the default login host — a standards-compliance and multi-tenant concern.

8. **[#5815 [OPEN] [area:non-interactive] ACP: session/prompt response held until session.idle](https://github.com/github/copilot-cli/issues/5815)** — In `--acp` mode, prompts can hang indefinitely if background work keeps a session non-idle. Blocks ACP client workflows.

9. **[#5801 [OPEN] [area:platform-windows] Windows: high WMI/kernel CPU from recurring AHP discovery](https://github.com/github/copilot-cli/issues/5801)** — Multiple CLI processes each spawn PowerShell `Win32_Process` enumeration ~every 15s, causing measurable CPU overhead on Windows hosts.

10. **[#5805 [OPEN] [area:theming-accessibility] Support live light/dark terminal theme updates](https://github.com/github/copilot-cli/issues/5805)** — Inline code and code blocks don't follow dynamic terminal palette changes (e.g., Ghostty), degrading readability for theme-toggle users.

---

## 4. Key PR Progress

Only **one PR** was updated in the last 24 hours:

- **[#5816 [OPEN] Dariandawnblixtleo hue patch 1](https://github.com/github/copilot-cli/issues/5816)** — No description provided; low community engagement (0 👍). Insufficient detail to assess scope. Monitor for maintainer triage.

No other PRs met the threshold for coverage this period.

---

## 5. Hot Discussions

No discussion data was provided for this digest window. Omit.

---

## 6. Feature Request Trends

Distilled from the 26 updated issues:

- **Persistent permissions/configuration**: Making `/add-dir` grants and `allowed_directories` config durable across sessions (see #2284, #4482).
- **Deeper model support & BYOK flexibility**: Requests to add DeepSeek-V4.1-Flash (#5803), send stable conversation IDs to BYOK providers (#5630), and correct `xhigh` effort plumbing for Gemini family (#5518, #5814, #5813).
- **Headless/ACP parity**: Enable interactive-only tools like `manage_schedule` in `--acp` sessions (#5812) and fix prompt-response semantics (#5815).
- **Terminal accessibility & theming**: Live theme updates (#5805) and correct rendering of non-Latin scripts (#5802).
- **IDE-grade autonomous reliability**: Reduce permission interruptions and support subagent models in Autopilot/Assisted modes (#5818).

---

## 7. Developer Pain Points

- **Silent reasoning-effort coercion**: Multiple issues (#3823, #5518, #5813, #5814) show `xhigh` being silently downgraded to `medium` with little to no visible warning, making behavior and telemetry unreliable.
- **Permission model inconsistencies**: `/add-dir`, `~/.copilot/permissions-config.json`, and managed-policy hooks (#2284, #4482, #5807) each behave differently, forcing manual re-approvals even in pre-authorized environments.
- **Enterprise/identity handling**: MCP identity leakage on resumed sessions (#5799) and Entra auth-server non-compliance (#5806) erode trust in multi-account enterprise setups.
- **Non-interactive/automation fragility**: `-p` mode erroring on successful agent runs (#5574) and ACP prompts hanging on `session.idle` (#5815) break CI/CD and headless workflows.
- **Windows platform overhead**: Recurring AHP discovery driving WMI/kernel CPU (#5801) plus blocking of common apps under Computer Use policy (#5495).
- **Terminal rendering & accessibility gaps**: Overlapping Tamil glyphs (#5802) and stale code-block themes on light/dark toggles (#5805) point to a need for better internationalization and dynamic theming.
- **Noise-on-refresh noise**: Enterprise managed-settings refresh re-displaying "Plugins required by your organization admin are ready." every hour (#5808), adding log/timeline clutter.

---

*Generated for the github.com/github/copilot-cli community digest covering activity updated 2026-12-19 → 2026-12-20.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-20

## 1. Today's Highlights

OpenCode shipped **v2.6.5**, headlined by configurable prompt shortcuts (including the long-requested `Mod+Enter` to send / `Enter` for newline) and new project sidebar actions. Meanwhile, the free-tier reset saga continues to dominate community attention, with the mega-thread **#59387** passing **488 comments**, and a wave of PTY/process-daemon bugs (#73650–#73652) landed alongside matching fix PRs from the bot contributor pipeline.

---

## 2. Releases

### v2.6.5
- **Configurable Prompt Shortcuts** — All five send/newline actions are now rebindable under **Settings › Shortcuts › Prompt**, including `Mod+Enter` to send and `Enter` for newline. ([#73023](https://github.com/anomalyco/opencode/pull/73023))
- **Project Sidebar Actions** — Hover actions added to the project sidebar (details truncated in release notes).

---

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — [zen] Free tier issues mega-thread** (488 comments, 👍35)
   The canonical landing spot for free-tier failures: "Free usage exceeded," reset timers that never fire, and Desktop version lockouts. The volume alone signals a systemic billing/quota problem rather than isolated bugs.

2. **[#72889](https://github.com/anomalyco/opencode/issues/72889) — SIGBUS crash on macOS Intel (x64)** (17 comments, CLOSED)
   `opencode-rune` 2.6.4 crashes before first frame on Intel Macs, regressing from 2.6.3. Closed quickly, but a reminder that Intel macOS remains a fragile platform path.

3. **[#63920](https://github.com/anomalyco/opencode/issues/63920) — Idle sessions gain `time_updated` after service restart** (15 comments, repro-simulated)
   Idle sessions jump to the top of the list after background-service restarts, corrupting list ordering with no user-visible activity. A storage-layer correctness issue with clean reproduction.

4. **[#72109](https://github.com/anomalyco/opencode/issues/72109) — Permission prompt dark pattern** (11 comments, 👍14)
   "Always allow" is the primary button while "Allow once" and "Deny" hide in a dropdown. The community reaction (highest 👍 in this batch) reflects real concern about UX steering toward permanent permission grants.

5. **[#72929](https://github.com/anomalyco/opencode/issues/72929) — Accepted tool call not executed for 101 minutes** (9 comments, CLOSED)
   Tool calls stall while the user is away and flush ~32s after they return. Strongly suggests a focus/interaction-gated execution path — a serious trust issue for long-running agent workflows.

6. **[#68981](https://github.com/anomalyco/opencode/issues/68981) — "Missing function_call_output" wedges session on Responses-API providers** (9 comments)
   After auto-compaction, switching to a Responses-API provider (SubQ) permanently breaks the session with `400 Missing function_call_output`. Provider-protocol state isn't reconciled across compaction.

7. **[#73570](https://github.com/anomalyco/opencode/issues/73570) — Completed background subagents stay "running"** (7 comments, repro-simulated)
   Finished jobs remain `status = running` in the `job` table, so web/desktop UIs show phantom active subagents with ever-growing timers. Child sessions are correctly idle — the job table just never updates.

8. **[#73569](https://github.com/anomalyco/opencode/issues/73569) — Reset time keeps sliding (6pm → 7pm → 8pm → 9pm)** (7 comments, CLOSED)
   A vivid, representative symptom of the free-tier reset problem: every message pushes the reset further out. Closed as pending-close, but emblematic of #59387.

9. **[#64792](https://github.com/anomalyco/opencode/issues/64792) — Anthropic Messages protocol: "reasoning start before end"** (6 comments, repro-simulated)
   Gemini 3.x on Vercel AI Gateway fails most tool-calling turns because overlapping reasoning fragment boundaries aren't normalized. Unrecoverable session stall — a protocol-conformance gap.

10. **[#58245](https://github.com/anomalyco/opencode/issues/58245) — [FEATURE] Sessions split view** (6 comments, 👍7)
    Request for a Claude Code Desktop-style split view to run 2+ sessions side by side. Persistent demand with steady upvotes — a top desktop UX ask.

---

## 4. Key PR Progress

1. **[#73664](https://github.com/anomalyco/opencode/pull/73664) — perf(desktop): double-buffer BatchPool fixture decoding** (CLOSED)
   Follow-up to #73660; cuts load time on the 345.9 MiB / 6,048-message fixture from 141.64 ms on Apple M4 by double-buffering decode and reusing worker scratch memory.

2. **[#73660](https://github.com/anomalyco/opencode/pull/73660) — perf(desktop): 32-byte aarch64 NEON JSON unescaping** (CLOSED)
   Replaces generic unescaping with NEON compaction — previously over a third of total process CPU when opening large transcripts on Apple Silicon.

3. **[#73658](https://github.com/anomalyco/opencode/pull/73658) — perf(desktop): enable SpatialNode fast path** (CLOSED)
   Activates Rune's GPU `SpatialNode` for scrollports (session timeline, code viewer, HTML viewer, panel launcher): 48-byte uniform updates, `O(dirty)` damage rects, `ScrollBlit` hints.

4. **[#73657](https://github.com/anomalyco/opencode/pull/73657) — fix(process-daemon): unblock PTY writer on non-reading program** (OPEN, contributor)
   Closes #73651. Prevents a hung writer thread in `write_all` from wedging `terminate` until the 5s watchdog kills the daemon.

5. **[#73654](https://github.com/anomalyco/opencode/pull/73654) — fix(process-daemon): terminate blocked PTY reader** (OPEN, contributor)
   Closes #73650. Makes the PTY reader respond to termination when a descendant keeps the master open — no more exit-only-via-watchdog.

6. **[#73655](https://github.com/anomalyco/opencode/pull/73655) — fix(process-daemon): publish PTY exit despite lingering child** (OPEN, contributor)
   Closes #73652. Publishes exit once the program exits, instead of waiting forever for reader EOF while a background child holds the terminal open.

7. **[#73236](https://github.com/anomalyco/opencode/pull/73236) — feat(desktop): proxy settings for requests and subprocesses** (OPEN)
   Adds **Settings › Network** with one proxy address and two independent switches (app HTTP/HTTPS vs. subprocesses). Directly addresses corporate/enterprise environments.

8. **[#73659](https://github.com/anomalyco/opencode/pull/73659) — feat(core): run a chat on a chosen Claude Agent account** (OPEN)
   Stacked on #73237; lets users select which Claude Agent account a chat runs under — relevant for multi-account and team setups.

9. **[#73646](https://github.com/anomalyco/opencode/pull/73646) — fix(core): reject `automation.update` calls with no fields** (OPEN)
   Closes #73644. Stops silently dropping unrecognized fields (e.g. top-level `prompt`), which previously made no-op updates look successful.

10. **[#64942](https://github.com/anomalyco/opencode/pull/64942) — fix(mcp): register OAuth client as "OpenCode"** (CLOSED, automated cleanup)
    Lowercase `opencode` caused duplicate OAuth client entries and confusing consent screens. Now registers consistently as `OpenCode`.

---

## 5. Hot Discussions

*No discussion data was provided in the source dataset — section omitted.*

---

## 6. Feature Request Trends

- **Desktop layout & viewport control** — Split view (#58245), resizable output width (#73643/#73647), multi-row tabs (#53881). Users consistently hit fixed-width/multi-pane limits.
- **Session management UX** — Archived sessions tab with restore (#73157), web sidebar parity with desktop (sort/group/actions, #73571). Organization at scale is the theme.
- **Credential & model management** — Discoverable API key add/replace, preset model editing (#64561). Currently three disconnected mechanisms.
- **Enterprise/managed policy** — Proxy settings (#73236), disabling built-in browser pane via managed policy (#71216). Signs of growing corporate adoption.
- **Provider reasoning control** — Reasoning-effort selection for Minimax DeepSeek Flash (#71609). Growing demand for per-model inference tuning.

---

## 7. Developer Pain Points

1. **Free-tier quota/reset reliability** — The single largest pain point. #59387 (488 comments), #73569, #73642, #73665 all describe reset timers that slide, never fire, or lock users out after updating. High frustration, low trust.
2. **PTY/process-daemon hangs on Linux** — A cluster of three related bugs (#73650–#73652) where background children or non-reading programs wedge `terminate`, forcing the 5s watchdog. A hung agent in raw mode is effectively unstoppable.
3. **macOS desktop stability & performance** — SIGBUS on Intel (#72889), ~1 fps UI stutter in fullscreen Spaces after turns (#73663), broken Reload/`Cmd+R` (#73434). The recent NEON/SpatialNode perf PRs target this, but regressions keep landing.
4. **Session/state corruption across restarts & compaction** — Idle sessions jumping the list (#63920), phantom running subagents (#73570), wedged sessions after Responses-API switch (#68981). State durability remains a recurring weak point.
5. **Permission UX steering** — #72109's dark-pattern concern (👍14) shows users are watching permission ergonomics closely, especially where defaults nudge toward permanent grants.

---

*Generated for the OpenCode community from github.com/anomalyco/opencode data, 2026-12-20.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-20

## 1. Today's Highlights

A heavy triage day: 26 issues updated, 50 PRs touched, and one active discussion. The most consequential threads center on **cache-warming regressions** (#10956), **runaway compaction growth** (#12242), and **endless auto-compaction loops** (#12483), all of which point to reliability problems in Pi's long-session behavior. Meanwhile, the Pi Roam team landed a large batch of Cmd+K command additions and UX fixes, signaling active investment in the coding app's discoverability layer.

## 2. Releases

No new releases published in the last 24 hours. All changes discussed below remain on `main` or in open/closed PRs against version 1.10.0-era builds.

## 3. Hot Issues

1. **[#10956 — cacheWarming "idle" silently stops after extension handles turn_end](https://github.com/earendil-works/pi/issues/10956)** — 23 comments, 9 👍. The highest-engagement issue of the day. Idle warming never fires when a custom/compaction message is present, with 507 logged `cache_warming_decision` events all at `continuationProbability: 1`. High community interest because it silently degrades cost efficiency without any visible error.

2. **[#12242 — Compaction summary grows on every update (17k → 164k chars over nine compactions)](https://github.com/earendil-works/pi/issues/12242)** — 10 comments. The update prompt's "PRESERVE all existing information" instruction causes monotonic growth, culminating in a 588-second, 75k-token compaction. A structural failure of the compaction design rather than a one-off bug.

3. **[#12965 — google-ai-ultra: ~46% prompt cache hit rate on single-account sessions](https://github.com/earendil-works/pi/issues/12965)** — 10 comments, `prio:p0`, in progress. Frequent 0% misses on `google-interactions`. Marked P0, so it is actively being worked.

4. **[#11950 — Tool calls in one message run concurrently, so `read` can beat `bash`](https://github.com/earendil-works/pi/issues/11950)** — 8 comments. A correctness bug: the model issues `bash` + `read` in one turn, both start at once, and the read returns stale content. Classic concurrency hazard with real consequences for build-log workflows.

5. **[#10928 — final-settlement hook receives no cancellation signal](https://github.com/earendil-works/pi/issues/10928)** — 8 comments. `ctx.signal` exists in `agent_end` but is `undefined` in `agent_before_settle`, so `session.abort()` cannot interrupt a verification hook. Blocks safe extension authoring.

6. **[#12483 — Failed auto-compaction resumes work and retries indefinitely](https://github.com/earendil-works/pi/issues/12483)** — 6 comments, `prio:p0`. An endless loop where each failed compaction triggers more work that triggers another compaction. The reporter had to manually stop it.

7. **[#12770 — Disposing a session sharing ModelRuntime breaks virtual models](https://github.com/earendil-works/pi/issues/12770)** — 5 comments. Subagents re-register extensions, overwriting the parent's virtual models; disposing the child leaves the parent with a stale `ctx`. A sharp edge for anyone building model-alias extensions.

8. **[#11613 — bash reports timeout for a command that already exited](https://github.com/earendil-works/pi/issues/11613)** — 6 comments, closed. A descendant holding the inherited stdout/stderr pipe open causes a false "timed out" report despite a real exit code. Fixed.

9. **[#13190 — Full prompt cache miss on first follow-up when MCP connects late](https://github.com/earendil-works/pi/issues/13190)** — 2 comments, 1 👍, closed. Particularly painful for subagents that fire the first message before the MCP server is ready. Closed quickly.

10. **[#13400 — Preserve `response.error` when terminal event reports `status: "failed"`](https://github.com/earendil-works/pi/issues/13400)** — 2 comments, closed. Error-code loss in `pi-ai` for OpenAI-compatible providers; a small but important observability fix.

## 4. Key PR Progress

1. **[#13397 — Cmd+K: Open inbox](https://github.com/earendil-works/pi/pull/13397)** — Adds inbox access from the command palette, including via the rail's Inbox button and the shared phone bar.

2. **[#13396 — Cmd+K: Show things / Hide things](https://github.com/earendil-works/pi/pull/13396)** — Exposes the rail's things switch through Cmd+K, working even when the sidebar is collapsed or the phone drawer is closed.

3. **[#13399 — Cmd+K: Set default thinking level](https://github.com/earendil-works/pi/pull/13399)** — Mirrors the existing "Set default model" flow, allowing per-place default thinking levels with a picker UI.

4. **[#13395 — Cmd+K: New Thing](https://github.com/earendil-works/pi/pull/13395)** — Opens the add sheet at the current place, integrating with the session composer's "+".

5. **[#13394 — Cmd+K: Delete session](https://github.com/earendil-works/pi/pull/13394)** — Adds a confirm-gated delete flow, gated on the reader's Move permission at the session's parent.

6. **[#13393 — Cmd+K: New project](https://github.com/earendil-works/pi/pull/13393)** — Opens the project make form at the rail root and navigates to the created project.

7. **[#13384 — Cmd+K: search terms and priority](https://github.com/earendil-works/pi/pull/13384)** — Adds `searchTerms` and `priority` to the `Command` type, fixing cases like "change session" returning nothing and disambiguating tie-broken results.

8. **[#13378 — Keep answered request card in place while reread](https://github.com/earendil-works/pi/pull/13378)** — Fixes transcript cards jumping during Submit, caused by Inbox revisions collapsing cards to one-line previews.

9. **[#13388 — Keep transcript drafts and reading position stable](https://github.com/earendil-works/pi/pull/13388)** — Retains visible controls across remeasurement, batches empty rows without dropping subscriptions, and scopes tool results to the issuing answer.

10. **[#13391 — Keep overlay scrollbars off trailing controls](https://github.com/earendil-works/pi/pull/13391)** — Fixes macOS overlay scrollbars drawing over Settings switches and values.

## 5. Hot Discussions

**Show and tell**

- **[#13049 — VayliAI: automatic model & thinking-level routing for Pi](https://github.com/earendil-works/pi/discussions/13049)** — 1 comment, 3 👍. The author (with upfront disclosure) is building a provider-neutral router for Pi on macOS, Linux, and Windows, currently in early preview. Motivation: flagship models are overkill for simple edits while weaker models underperform on hard tasks. Suggests the community is actively looking at cost-aware routing layers as an external plugin rather than waiting for core support.

## 6. Feature Request Trends

From this window's Issues and Discussions, the following feature directions recur:

- **Provider-agnostic model routing and Code Mode** — #13401 asks to extend Code Mode beyond hardcoded Claude Opus/Sonnet/Haiku 5.5 IDs to any model Pi connects to (local models, other providers). #13049's VayliAI addresses the same gap externally.
- **Per-turn reasoning budget policy** — #13367 requests a documented extension example for selecting reasoning budgets per task on a single local model, preserving manual overrides.
- **Queue manipulation RPCs** — #13364 requests `queue_remove` and `queue_move` acting on individual queued messages, returning the same snapshot shape as `clear_queue`.
- **Trust API export** — #13376 asks to export `resolveProjectTrusted` and `getProjectTrustOptions`, since every headless host currently re-derives them.
- **Warning suppression settings** — #13380 proposes `warnings.modelScope` (default `true`) to mute no-match model scope warnings.
- **Managed Node runtime override** — #13365 asks for documentation on overriding the Node runtime for POSIX managed installs.

## 7. Developer Pain Points

The dominant frustration cluster this cycle is **long-session reliability**:

- **Cache and compaction economics are fragile.** #10956 (idle warming never fires with custom context), #12242 (compaction summaries grow unboundedly, one taking 588 seconds and 75k output tokens), #12483 (failed auto-compaction retries in an endless loop until manually stopped), #12965 (46% cache hit rate on Google, marked P0), and #13190 (full cache miss when MCP connects late) are five different symptoms of the same underlying tension: Pi's caching and compaction machinery is highly sensitive to session shape and extension behavior.

- **Concurrency and lifecycle bugs bite extensions.** #11950 (concurrent tool calls produce stale reads), #10928 (no cancellation signal in the settlement hook), and #12770 (child session disposal corrupts parent virtual models) all surface when extensions or subagents interact with core lifecycle guarantees that turn out not to hold.

- **Error visibility is weak.** #11613 (false timeout for an already-exited command), #13400 (provider error codes dropped on `status: "failed"`), #13366 (mid-stream SSE `server_error` drops the error body and skips auto-retry), and #13402 (untruncated output has no completeness signal, so a 10KB single line reads like a cut dump) collectively make debugging failed turns harder than it should be.

- **Platform-specific test and TUI noise.** #13371 (module-mocking tests open real browser tabs on Windows, failing 140–260 tests), #13369 (seven compile-count tests fail on SQLite 3.54.1), #13362 (`applyCompletion` crash on label-less autocomplete items), and #13357 / #13377 (fullscreen drag-selection and urxvt wheel-scroll anomalies) suggest the surface area exposed by cross-platform support continues to generate friction.

- **Discoverability of settings and trust decisions.** #13380 (mute warnings), #13365 (Node runtime override docs), and #13376 (export trust resolution) point to configuration and policy APIs that host developers keep reimplementing because core does not export them.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-20

## 1. Today's Highlights

Qwen Code shipped **v0.30.8**, headlined by an official Spring Boot Starter for the embedded Managed Agent and a nightly build that hardens historical external binding settlement. The community is heavily focused on **Managed Agent stability** — CI gate failures around MySQL locking, workspace admission, and fault injection dominated issue traffic, while maintainers landed a wave of performance PRs (fewer Store calls, single-UPDATE phase timing writes, reduced copying in the model statistics path). Meanwhile, two architectural tracking issues advanced: the **1.0 Preview event-driven loop kernel** migration to `main` and the **`qwen serve` package split** (block U nearly complete).

---

## 2. Releases

**v0.30.8** ([PR #21527](https://github.com/QwenLM/qwen-code/pull/21527))
- **Features:** Adds an official **Spring Boot Starter for embedded Managed Agent**. It stays inert until explicitly enabled and validates deployment configuration — a notable step toward making Managed Agent embeddable in standard Java/Spring enterprises.
- No known breaking changes.

**v0.30.6-nightly.20261219.ae885622**
- `fix(managed-agent)`: settle historical external bindings safely ([#18023](https://github.com/QwenLM/qwen-code/pull/18023)), plus admission-path fixes.

---

## 3. Hot Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) — Main CI failed: "no test identified" (114 comments, CLOSED).** The single highest-traffic issue of the day; a recurring auto-filed CI report pattern that the bot itself flags as "provisional." Signals possible noise in CI failure triage.

2. **[#21499](https://github.com/QwenLM/qwen-code/issues/21499) — Main CI failed: workspace-settings worktree-clean-archived test (28 comments, CLOSED).** Representative of a cluster of worktree/workspace-settings flakes in the serve route tests.

3. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045) — tracking(core): land the 1.0 Preview loop kernel on main (28 comments, OPEN, P1).** The flagship architectural migration: moving the event-driven agent kernel to `main` slice-by-slice with fallback switches. High strategic importance for 1.x.

4. **[#21250](https://github.com/QwenLM/qwen-code/issues/21250) — Managed Agent gate: WorkspaceCreationAdmissionLockMySqlIT locking test (25 comments, OPEN).** MySQL admission-lock test failing intermittently under concurrency — core to multi-tenant safety.

5. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962) — proposal(managed-agent): load-test per-Turn Session locks (19 comments, OPEN).** A measurement-first plan to characterize row-lock and connection-pool saturation under high concurrency. Strong community engagement; directly motivated the latency issue below.

6. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783) — E2E Tests failed (16 comments, CLOSED).** Ongoing E2E flake footprint across the repo.

7. **[#21268](https://github.com/QwenLM/qwen-code/issues/21268) — Evaluate Bun AOT for faster CLI and ACP cold starts (13 comments, OPEN, P3).** Follow-up to #11607 exploring Bun's AOT compiler for startup latency and memory gains — a likely future performance headline.

8. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476) — tracking(serve): move `qwen serve` into its own package (11 comments, OPEN, P1).** Currently entangled with 197 CLI modules; the refactor (block U) is progressing via PRs #21493, #21503, and more.

9. **[#21254](https://github.com/QwenLM/qwen-code/issues/21254) — perf(managed-agent): >1s pause between streamed replies when queued input joins a Turn (7 comments, OPEN, P2).** A concrete UX regression surfaced by the #20962 load test; users feel the stall. Addressed in part by PR #21516.

10. **[#21297](https://github.com/QwenLM/qwen-code/issues/21297) — Unchanged-read dedup stubs ranged re-reads and can't be disabled (5 comments, OPEN, P2).** Since 0.28.3, `read_file` returns placeholders even for ranged re-reads; non-thinking models loop on it. A sharp, well-diagnosed behavior regression from a community user.

*(Honorable mentions: [#19584](https://github.com/QwenLM/qwen-code/issues/19584) WebRouter keyless MCP proposal; [#21139](https://github.com/QwenLM/qwen-code/issues/21139) MCP Events SEP-3415 tracking; [#19266](https://github.com/QwenLM/qwen-code/issues/19266) Windows monitor stdout/stderr loss.)*

---

## 4. Key PR Progress

1. **[#21527](https://github.com/QwenLM/qwen-code/pull/21527) — chore(release): v0.30.8.** Automated version sync and changelog.

2. **[#21519](https://github.com/QwenLM/qwen-code/pull/21519) — feat(managed-agent,web-shell): dual-surface multi-tenant service status + fleet ops console.** Separates tenant observability inside Web Shell from an internal platform fleet API, with strict tenant isolation.

3. **[#21509](https://github.com/QwenLM/qwen-code/pull/21509) — refactor: remove the procedural agent loop path and both loop switches.** Headless, ACP, both TUIs, and AgentCore now run *only* on the event-bus kernel. A major milestone for the #17045 migration.

4. **[#21495](https://github.com/QwenLM/qwen-code/pull/21495) — fix(cli): run JavaScript workers with the bundled interpreter in AOT installs.** Resolves helper resolution from the physical AOT installation; reports missing interpreters instead of recursing.

5. **[#21496](https://github.com/QwenLM/qwen-code/pull/21496) — fix(cli): keep standalone AOT updates on the preview channel.** Detects compiled installs by executable + manifest, pins updates, and preserves rollback directories.

6. **[#21516](https://github.com/QwenLM/qwen-code/pull/21516) — perf(serve): drop two Store calls when queued input joins a Hosted Turn.** Directly targets the #21254 latency complaint — five Session Store calls instead of seven.

7. **[#21508](https://github.com/QwenLM/qwen-code/pull/21508) — perf(managed-agent): write Turn phase timings with one conditional UPDATE.** Eliminates transaction + locking read on the timing hot path.

8. **[#21504](https://github.com/QwenLM/qwen-code/pull/21504) — perf(core): stop copying model statistics that are only checked.** Removes redundant deep copies on every Hosted Turn publish.

9. **[#21505](https://github.com/QwenLM/qwen-code/pull/21505) — fix(serve): settle inflated manual hosted compression as noop.** Prevents failure codes when compression would increase token count.

10. **[#21439](https://github.com/QwenLM/qwen-code/pull/21439) — fix(core): scan the whole comment query window so noise cannot hide a human comment.** Fixes a saturation-flag bug where a buried human comment was lost among bot noise — with mutation-witness tests.

*(Also notable: [#21503](https://github.com/QwenLM/qwen-code/pull/21503) and [#21493](https://github.com/QwenLM/qwen-code/pull/21493) continuing the serve package extraction.)*

---

## 5. Hot Discussions

No GitHub Discussions data was provided for this window — section omitted.

---

## 6. Feature Request Trends

Distilled from Issues and PRs over this period:

- **Managed Agent production hardening** — the dominant trend: multi-tenant status consoles (#21519), per-Turn session lock load testing (#20962), streaming latency fixes (#21254), and MySQL fault-injection gates (#21296). The project is clearly preparing Managed Agent for real fleet operations.
- **1.x architecture migration** — the 1.0 Preview event-driven kernel (#17045) and the `qwen serve` package split (#19476) are the two structural tracks, with the procedural loop now removed (#21509).
- **Performance & startup latency** — Bun AOT evaluation (#21268), AOT install correctness (#21495, #21496), reduced Store calls and metadata copying — a broad "make it faster and lighter" push.
- **MCP ecosystem expansion** — MCP Events / SEP-3415 support (#21139) and opt-in keyless web search via WebRouter MCP (#19584).
- **Memory & context management** — "Dream" prioritization of oversized memory files (#21271) and general compaction improvements (#21505).
- **Benchmarking Qwen Code's own features** — the "harness SWE" feature-type benchmark suite proposal (#14011), still open and upvoted.

---

## 7. Developer Pain Points

Recurring frustrations visible across this window:

1. **CI flakiness and triage noise.** An overwhelming share of top issues are auto-filed CI failures (`Main CI failed`, `Managed Agent gate failed`, `tui-parity failed`). Issues like #20732 (114 comments) and the "no test identified" reports highlight that maintainers spend significant effort distinguishing real regressions from flakes — several bots explicitly advise "if it passes on rerun it is nondeterministic."

2. **Managed Agent concurrency and DB locking.** MySQL admission locks, per-Turn Session locks, and connection-pool waits surface repeatedly (#21250, #20962, #21254), pointing to a shared concern: scaling multi-tenant Managed Agent under load.

3. **Behavior regressions without opt-outs.** #21297 (dedup stubbing ranged re-reads with no disable switch) and #19577 (executionSandbox unsupported in `qwen serve`/ACP) show users hitting features that behave inconsistently between TUI and serve/IDE surfaces, with limited escape hatches.

4. **Cross-platform and IDE-integration gaps.** Windows `monitor` output loss with detached `cmd.exe`/SSH (#19266) and the VS Code companion failing to reach the daemon under code-server (#15747) remain unresolved for remote/browser-based workflows.

5. **Security of agent handoffs.** #21524 flags that the bugfix skill writes untrusted issue bodies into files treated as source of truth, with no untrusted-content rule — an emerging class of prompt/skill-injection concern.

---

*Sources: [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) — releases, issues, and PRs updated 2026-12-19/20.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*