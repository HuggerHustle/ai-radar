# AI CLI Tools Community Digest 2026-12-18

> Generated: 2026-12-18 00:24 UTC | Tools covered: 7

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
**Date: 2026-12-18**

---

## 1. Ecosystem Overview

The AI CLI developer tools landscape on 2026-12-18 is characterized by **intense release velocity and a clear split between stability-driven and architecture-driven work**. Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code all shipped patches or nightlies within the 24-hour window, indicating mature, fast-moving CI/CD pipelines. A dominant cross-cutting theme is **context economy and cost transparency** — every community is discussing token bloat, usage limits, and compaction behavior, driven by the industry-wide shift to token-based billing. Simultaneously, **platform-specific regressions** (Windows, Linux/Wayland, Intel Macs, ChromeOS) are the most common bug class, suggesting that rapid feature expansion is outrunning cross-platform hardening. Trust and observability have emerged as first-class concerns: silent failures, opaque safety classifiers, and non-verifiable sandbox denials appear in nearly every tracker.

---

## 2. Activity Comparison

| Tool | Issues (active today) | PRs (active today) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~10 hot issues (#114233 at 255 comments) | 1 (closed, unrelated) | N/A (not provided) | v2.1.352 — stacked-branch review, MCP parameter permissions |
| **OpenAI Codex** | ~14 hot issues (#58530 at 218 comments) | 10+ merged (`copyberry[bot]` batch) | Active — Ideas/Q&A/Show-and-tell/General | 4 builds: rust-v0.179.0 stable, 0.180.0-alpha.3, 0.179.0-alpha.5.1/5.2 |
| **Gemini CLI** | ~10 hot issues (#22323 P1) | 10+ (subagent hardening, MCP OAuth, CI) | N/A (not provided) | v0.74.1 stable, v0.75.0-preview.1, v0.76.0-nightly |
| **GitHub Copilot CLI** | ~10 hot issues (#970 at 24 👍) | 0 (no data) | N/A (not provided) | 3 patches: v1.0.129-2/-3/-4 (persistent dir access) |
| **OpenCode** | ~10 hot issues (#59387 at 481 comments) | 10+ (perf/correctness, mostly Hona) | N/A (not provided) | v2.6.3, v2.6.1, v2.6.0 (Rune/Electron replacement) |
| **Pi** | ~10 hot issues (#8643, #5363 at 20 comments each) | ~15 (heavy `p4`/pi-roam wave) | 2 active (Show-and-tell, General) | No release (latest pi-ai 1.10.0, 2026-12-11) |
| **Qwen Code** | ~10 hot issues (#14724 closed at 811 comments) | 10+ (serve/web-shell/ACP) | N/A (not provided) | v0.30.6 (CLI), sdk-typescript-v0.1.57 |

*Note: "Active today" reflects issues/PRs updated or created within the 24-hour window. Where upstream repos disable Issues/PRs and rely solely on Discussions, they would be marked "N/A" — no such case appears in this dataset, but Pi's discussion-only signals (#13275, #12829) are noted.*

**Reading the table:** Codex has the highest *release cadence* (4 builds/day); Qwen Code shows the highest *triage load* (an 811-comment CI thread); OpenCode has the highest *single-thread engagement* (#59387 at 481 comments); Claude Code shows the highest *concentration on a single issue* (255 comments on one safety regression).

---

## 3. Shared Feature Directions

These requirements appear independently across multiple communities, indicating industry-wide rather than vendor-specific demand:

| Direction | Tools | Specific Needs |
|---|---|---|
| **Cost & usage transparency** | Claude Code (#117796), Codex (#58530, #62938, #68967), Qwen Code (#20565) | Fixed budgets, absolute metering, dynamic windows, remaining-cost display in TUI |
| **Context economy / token efficiency** | Claude Code (#116934, #97733, #106802), Gemini CLI (#19561, #22747), Codex (#68967), OpenCode (#65524) | Compaction tuning, head/tail truncation, AST-aware reads, context-editing strategies |
| **Session/workspace management** | Codex (#341, #1442), OpenCode (#55446, #72463), Claude Code (#108202) | Named/switchable sessions, project grouping, permanent deletion, cross-session continuity |
| **Fine-grained permissions & safety control** | Claude Code (#112247, #114233, #114127), Codex (#64238, #56663), Copilot CLI (#5777) | Owner-defined rules over auto classifiers, verifiable sandbox denials, explicit-mode indicators |
| **Subagent observability & orchestration** | Gemini CLI (#22323, #22741, #22598), Codex (#68961), Claude Code (#97733) | Backgroundable agents, trajectory visibility, turn-limit reporting, shared memory |
| **MCP reliability & ergonomics** | Copilot CLI (#3015, #2107, #5793), Gemini CLI (#30835, #30910), Claude Code (v2.1.352), Pi (#10737) | Auth header persistence, discovery fail-fast, token binding, stable host detection env var |
| **Cross-session/agent handoff** | Codex (#68893, #68788, #64264), Gemini CLI (#18287) | Durable context, MCP bridges, direction preservation in exploratory sessions |
| **Non-interactive/scripted correctness** | Pi (#13270, #13294), Gemini CLI (#22465), Qwen Code (#21067) | Silent-failure elimination, exit-code correctness, tool visibility in headless mode |

---

## 4. Differentiation Analysis

**Claude Code** — *Enterprise/team-focused, safety-conservative.* Emphasis on stacked-PR workflows, parameter-level MCP permissions, and structured review flows. Target: professional engineering teams. Its pain points skew toward safety-classifier overreach, suggesting a mature product wrestling with policy calibration rather than core capability. **Chrome/Amazon blockade (#114233) is the highest-engagement single issue in the dataset.**

**OpenAI Codex** — *Highest release cadence, TUI-polish and infrastructure-heavy.* Vim motions, cursor behavior, transcript routing, and gRPC hardening suggest an engineering culture iterating on developer ergonomics. But it is *bleeding community goodwill* over the December usage-limits merge (#58530, #62938) — a product-policy crisis, not a bug. Target: power users on ChatGPT plans.

**Gemini CLI** — *Agent-reliability and architecture-driven.* AST-aware code intelligence, OS sandboxing proposals, and subagent hardening show investment in deeper agent capability. Its signature pain point — **"GOAL success despite failure"** (#22323, #21983) — is a correctness/trust problem unique to its orchestration model. Target: developers wanting Gemini-3-native agentic workflows.

**GitHub Copilot CLI** — *Distribution- and enterprise-integration-focused.* Persistent folder access, sandbox correctness, and account-switching hygiene reflect its role inside GitHub's ecosystem. Its top pain point is **upgrade fragility** (Gatekeeper #970, Intel Mac #5782) — a distribution/notarization issue rather than a logic bug. Target: GitHub-native teams.

**OpenCode** — *Performance-obsessed, mid-migration.* The Electron→Rune (Rust) rewrite delivers dramatic gains but has introduced a **broad keyboard/input regression cluster** (#72376, #72295, #72412). Its top pain point is **free-tier reset reliability** (#59387, 481 comments). Target: cost-sensitive individual developers and self-hosters.

**Pi** — *Provider-abstraction and extension-surface focused.* The strongest architectural theme: decoupling "provider" from "API protocol" (#5363, #13267), structured error contracts (#11071), and durable run-boundary hooks (#13258). Smaller community but *high contributor intent* (multiple competing fixes for the same bug, e.g., #13299 vs #13268). Target: developers building on a composable core.

**Qwen Code** — *Daemon/scale-focused with heavy CI churn.* Managed Agent Server locking (#20962, #21129), package separation (#19476), and Web Shell productization. Its dominant pain point is **CI noise** (an 811-comment thread retired today; 5 active "Main CI failed" issues). Target: teams deploying managed agent infrastructure.

**Differentiation summary:**
- *Product-policy tension:* Codex (limits merge) — no peers match this scale of frustration.
- *Correctness/trust bugs:* Gemini CLI (silent success), Pi (silent exit-0) — a shared but distinct class.
- *Migration pain:* OpenCode (Rune) — unique to a platform rewrite.
- *Distribution pain:* Copilot CLI (Gatekeeper/Intel Mac) — unique to signed-distribution ecosystems.

---

## 5. Community Momentum & Maturity

**Momentum tiers (by engagement intensity and iteration speed):**

1. **Highest raw engagement:** OpenCode (#59387 at 481 comments; #55446 at 47 👍) and Claude Code (#114233 at 255 comments, 355 👍). These communities have the loudest voices — but OpenCode's volume is *frustration-driven* (free-tier), while Claude Code's is *safety-classifier-driven*.

2. **Fastest iteration:** OpenAI Codex — 4 builds in 24 hours plus a 10+ PR batch, with alpha churn signaling pre-0.180 stabilization. Release velocity here is unmatched.

3. **Most architecturally ambitious:** Pi (provider decoupling, extension hooks) and Gemini CLI (AST-aware intelligence, subagent orchestration). Both are investing in *foundations* rather than surface polish.

4. **Highest triage load / lowest signal-to-noise:** Qwen Code — 5 active "Main CI failed" bot issues and an 811-comment retired thread. High activity, but much of it is maintenance overhead rather than community value.

5. **Steady/mature:** Copilot CLI (3 patches, focused UX) and Claude Code (single release, deep issue concentration). These are mature products iterating deliberately.

**Maturity assessment:**
- **Most mature (stable release cadence, clear target):** Claude Code, Copilot CLI.
- **Rapidly iterating (feature velocity > stability):** Codex, Gemini CLI, OpenCode, Qwen Code.
- **Emerging (smaller but high-intent):** Pi.

---

## 6. Trend Signals

**For developers and technical decision-makers:**

1. **Cost governance is now a product feature, not a preference.** Codex's limits-merge backlash (#58530, 236 👍) and Claude Code's budget requests (#117796) show that *usage transparency is a retention lever*. Tools that surface absolute metering and predictable budgets will win price-sensitive users. Codex's own `persistent_cost_budget` PR (#68967) is a direct response.

2. **"Silent success" is the new critical bug class.** Gemini CLI's GOAL-despite-failure (#22323), Pi's exit-0-with-no-output (#13270), and Qwen Code's exit-0 sandbox failures (#19272) all break scripted/CI trust. Expect **structured error contracts** (Pi #11071) and **explicit failure signaling** to become table-stakes.

3. **Provider/API decoupling is the next architectural refactor.** Pi's #5363/#13267 and the broader Bedrock discussions signal that "provider" and "protocol" must become independent axes. Vendors that hard-couple them will accumulate technical debt as new model APIs (Responses, Converse, Chat Completions) proliferate.

4. **Cross-platform hardening is a competitive moat.** Windows (Copilot CLI, Codex, OpenCode), Wayland (Gemini CLI, OpenCode), Intel Mac (Copilot CLI), and ChromeOS (OpenCode) all show regressions. **Platform coverage breadth will differentiate enterprise readiness.**

5. **Subagent orchestration is maturing but observability lags.** Gemini CLI's subagent trends (#22741, #22598, #22601) and Codex's history-snapshot PR (#68961) show demand for *visibility into* and *control over* multi-agent execution — a prerequisite for production trust.

6. **MCP is the integration battleground — and its weakest link.** Auth header drops (Copilot CLI #3015), token cross-server reuse (Gemini CLI #30910), and discovery hangs (Gemini CLI #30835) recur across vendors. **MCP reliability is a shared infrastructure problem**; standardization efforts here would lift the entire ecosystem.

7. **Safety classifiers need user override semantics.** Claude Code's two Chrome regressions (#114233, #114127) and Codex's opaque safety blocks (#64238) point to a recurring demand: **explicit user intent should outrank opaque auto-classifiers** (#112247). This is a governance question as much as an engineering one.

**Bottom line for decision-makers:** The ecosystem is in a *feature-expansion phase* where capability is outpacing stability and cross-platform polish. Tools differentiate on cost transparency (Codex, Claude Code), architectural depth (Pi, Gemini CLI), and platform coverage. The highest-leverage investments for any team adopting these tools today are: (1) pinning versions to avoid upgrade regressions, (2) instrumenting usage/cost independently (e.g., `cacheburn`-style auditing), and (3) treating MCP integrations as fragile dependencies requiring health checks.

---

*Report compiled from community digests dated 2026-12-18. All issue/PR references link to upstream repositories as cited in source data.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights Report
*Data as of 2026-12-18 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|-----------|---------------|----------------------|--------|
| 1 | **mcp-builder fix** ([#1742](https://github.com/anthropics/skills/pull/1742)) | Fixes MCP SDK v2 breaking change (`streamablehttp_client` → `streamable_http_client`) and custom header configuration via `create_mcp_http_client`. | Longest-lived open PR; addresses critical upstream API migration blocking all MCP-builder users. | OPEN (since 2026-09) |
| 2 | **skill-creator eval isolation** ([#1298](https://github.com/anthropics/skills/pull/1298)) | Isolates trigger evals per worker, fixes Windows `select()` on subprocess pipes, and handles runtime failures correctly. | Fixes false-negative trigger scores; high impact on skill quality tooling. | OPEN (since 2026-06) |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | Transforms Notion specs into executable Claude tasks; audits resumes quantitatively. | Dual-skill PR bundling two unrelated workflows; sparks debate on PR scope discipline. | OPEN (since 2026-06) |
| 4 | **pyxel retro game dev** ([#525](https://github.com/anthropics/skills/pull/525)) | Builds, debugs and playtests retro Python games (pixel art, sprites, tilemaps, sound). | Longest-running PR (Mar→Dec); sustained maintainer review cycles. | OPEN (since 2026-03) |
| 5 | **document-typography** ([#514](https://github.com/anthropics/skills/pull/514)) | Prevents orphan word wrap, widow paragraphs, and numbering misalignment in generated docs. | Broad applicability; positions typography QC as a universal post-processing layer. | OPEN (since 2026-03) |
| 6 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | Compiles Markdown → MP4 with Marp slides and human-like voiceovers, zero-cost. | High novelty; multi-modal pipeline (docs → video) attracts cross-domain interest. | OPEN (since 2026-09) |
| 7 | **webapp-testing shell injection fix** ([#1980](https://github.com/anthropics/skills/pull/1980)) | Removes `shell=True` in `with_server.py` to eliminate CWE-78 command injection. | Security-hardening PR; part of a cluster of webapp-testing fixes by same author. | OPEN (since 2026-10) |
| 8 | **proofcore-contract-auditor** ([#1771](https://github.com/anthropics/skills/pull/1771)) | Static analysis of Solidity/Rust contracts with Merkle-proof anchoring on TON blockchain. | Web3 vertical expansion; raises questions on third-party infra dependency in official skills. | OPEN (since 2026-09) |

---

## 2. Community Demand Trends (from Issues)

The Issues tracker reveals **six dominant demand vectors**:

1. **Security & Trust Boundaries** — [Issue #492](https://github.com/anthropics/skills/issues/492) (47 comments, highest engagement) flags community skills impersonating official `anthropic/` namespace skills. Trust/verification is the #1 systemic concern.

2. **Skill Tooling Reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate in `run_eval.py`) and [Issue #1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-matching UUIDs) show deep dissatisfaction with the eval/validation harness — a prerequisite for all skill quality.

3. **Enterprise Skill Distribution** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) demands org-wide skill sharing without manual `.skill` file exchange; [Issue #189](https://github.com/anthropics/skills/issues/189) flags duplicate plugin content.

4. **Context Economy** — [Issue #1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` eagerly injecting ~156k tokens, exhausting the window. Demand for lazy-loading / progressive disclosure skill design.

5. **Platform Parity** — [Issue #1143](https://github.com/anthropics/skills/issues/1143) (22 👍, highest upvote ratio) requests account email changes; [Issue #1120](https://github.com/anthropics/skills/issues/1120) and Windows failures show cross-platform robustness is a recurring theme.

6. **Meta-Reasoning Skills** — [Issue #1385](https://github.com/anthropics/skills/issues/1385) proposes a three-gate reasoning quality pipeline (calibration → adversarial review → delivery verification); [Issue #1329](https://github.com/anthropics/skills/issues/1329) proposes symbolic compact-memory for agent state. Both signal appetite for **agent self-governance** skills.

---

## 3. High-Potential Pending Skills (active, not yet merged)

| Skill | PR | Why It May Land Soon |
|-------|-----|---------------------|
| **scnet-hpc** | [#1615](https://github.com/anthropics/skills/pull/1615) | Fills HPC/Slurm vertical gap; profile-based SSH + job generation is production-ready. |
| **academy-guide URL fix** | [#1730](https://github.com/anthropics/skills/pull/1730) | Trivial, verified (HTTP 200) documentation fix; low-risk merge. |
| **skill-creator YAML parser fix** | [#1997](https://github.com/anthropics/skills/pull/1997) | Corrects metadata drift affecting eval/description optimization; high-value, contained scope. |
| **algorithmic-art wrapAround fix** | [#1977](https://github.com/anthropics/skills/pull/1977) | One-function correctness fix with linked issue (#1897); fast-track candidate. |
| **xlsx external-links fix** | [#2019](https://github.com/anthropics/skills/pull/2019) | Resolves false negatives in worksheet-scoped defined names; touches core recalc pipeline. |
| **skill-creator packaging fix** | [#1796](https://github.com/anthropics/skills/pull/1796) | Fixes self-inclusion bug in archives; simple, well-scoped. |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for new skills, but for a trustworthy, cross-platform, and context-efficient skill *infrastructure* — reliable evaluation harnesses, verified namespacing, and lazy-loading skill design — without which the growing catalog of vertical skills (Web3, HPC, retro gaming, video) cannot be safely adopted.**

---

# Claude Code Community Digest — 2026-12-18

## 1. Today's Highlights

The most explosive topic remains the **Claude in Chrome Amazon blockade** (#114233), which has accumulated 255 comments and 355 👍 as affected advertisers and sellers report a full-day regression window starting Dec 5. Meanwhile, a separate **VS Code extension context-inflation bug** (#116934) is drawing attention for causing tool results to balloon 3–7× in size since 2.1.346. On the release front, **v2.1.352** ships stacked-branch code review and finer-grained MCP tool permissions.

## 2. Releases

**v2.1.352** (last 24h)
- Added `/code-review --stack` to review a branch plus its stacked parents in a single run, with findings grouped by branch. Combined with `--comment`, each finding is routed to its own branch's pull request — a meaningful workflow win for teams using stacked PRs.
- Added support in settings files for **deny and ask rules scoped to a single parameter of an MCP tool**, tightening fine-grained permission control over third-party tool integrations.

## 3. Hot Issues

1. **#114233 — Claude in Chrome blocks all of amazon.com** (OPEN, 255 comments, 355 👍)
   Highest-engagement issue of the week. Every amazon.com address (Ads, KDP, product pages) returns "not allowed due to safety restrictions" since Dec 5, after working on Dec 4. Both a functional regression and a broad false-positive safety classifier. Huge community reaction given Amazon sellers depend on it.
   [anthropics/claude-code#114233](https://github.com/anthropics/claude-code/issues/114233)

2. **#116934 — VS Code extension tool results 3–7× larger since 2.1.346** (OPEN, 17 comments, 52 👍)
   Bash tool results bloat and context grows ~2.4× faster per call; rolling back to 2.1.339 restores normal behavior. Directly impacts cost and context window, with a clean repro and bisected version range.
   [anthropics/claude-code#116934](https://github.com/anthropics/claude-code/issues/116934)

3. **#59974 — Chrome extension "blocked by your organization's policy" on personal machines** (CLOSED, 14 comments)
   Now stale-closed, but a long-standing signal that unmanaged personal machines falsely inherit managed-policy blocks.
   [anthropics/claude-code#59974](https://github.com/anthropics/claude-code/issues/59974)

4. **#101957 — Cloud sessions: upload screenshots to GitHub issues/PRs** (OPEN, 7 comments, 39 👍)
   Requests `gh --attach` / user-attachments parity so cloud sessions can embed images in issues and PRs. High 👍 shows strong demand for CI-friendly visual reporting.
   [anthropics/claude-code#101957](https://github.com/anthropics/claude-code/issues/101957)

5. **#117796 — Fixed weekly usage budget & absolute usage transparency** (OPEN, 5 comments)
   Asks for a fixed weekly budget and a dynamic 5-hour window with absolute usage reporting on Pro/Max plans. Motivated by unpredictable spend.
   [anthropics/claude-code#117796](https://github.com/anthropics/claude-code/issues/117796)

6. **#108202 — Desktop Code sessions can't reconnect MCP servers** (OPEN, 4 comments)
   `/mcp reconnect` is unavailable in desktop Code sessions even though #54136 was "completed." Tracks the unresolved gap between CLI and desktop MCP management.
   [anthropics/claude-code#108202](https://github.com/anthropics/claude-code/issues/108202)

7. **#112247 — Owner-defined rules/hooks should gate over auto mode classifier** (OPEN, 4 comments)
   Requests that explicit user permissions and hooks take precedence over the auto-mode classifier. Themes around user control vs. opaque safety decisions.
   [anthropics/claude-code#112247](https://github.com/anthropics/claude-code/issues/112247)

8. **#114127 — Chrome refuses claude.ai Settings pages under any permission** (OPEN, 4 comments)
   A second Chrome safety-classifier regression, blocking the assistant from editing claude.ai settings even when previously permitted.
   [anthropics/claude-code#114127](https://github.com/anthropics/claude-code/issues/114127)

9. **#97733 — Session-scoped `/autocompact` with separate main/subagent windows** (OPEN, 3 comments)
   Asks for runtime-only context-window tuning with distinct values for main vs. subagents. Highlights growing sophistication in context management.
   [anthropics/claude-code#97733](https://github.com/anthropics/claude-code/issues/97733)

10. **#106802 — Expose context editing (`clear_tool_uses`, `clear_thinking`) in settings/frontmatter** (OPEN, 3 comments)
    Requests surfacing API context-editing strategies (`keep`, `clear_at_least`, `exclude_tools`) in `settings.json` and subagent frontmatter. Pairs with the cost/context concerns above.
    [anthropics/claude-code#106802](https://github.com/anthropics/claude-code/issues/106802)

## 4. Key PR Progress

Only **one** PR was updated in the last 24 hours, and it is closed with no summary — so this section is effectively empty:

- **#51395 — Claude/arrowhead gps logging pe arx** (CLOSED) — no description provided; appears unrelated to core tooling.
  [anthropics/claude-code#51395](https://github.com/anthropics/claude-code/pull/51395)

*No active PR activity to report today.*

## 5. Hot Discussions

No Discussion data was provided in the source set — **section omitted.**

## 6. Feature Request Trends

Distilled from open Issues:

- **Cost & usage transparency** — Fixed weekly budgets, absolute usage metering, and dynamic 5-hour windows (#117796); context editing controls (#106802). Cost is the dominant theme.
- **Context & token efficiency** — Session-scoped autocompact tuning (#97733), context-editing strategies (#106802), and the VS Code context bloat bug (#116934) all point to context economy as a top priority.
- **Fine-grained permissions & safety control** — Parameter-level MCP deny/ask rules (shipped in v2.1.352), owner-defined rules/hooks gating auto mode (#112247), and requests to make safety classifiers less opaque (#114233, #114127).
- **Desktop/CLI parity** — Desktop sessions still lack CLI capabilities: MCP reconnect (#108202), stacked review flows (newly addressed in the CLI), and remote-control sidebar issues (#118303).
- **Accessibility & voice** — Karaoke-style read-along (#107501), auto read-aloud while streaming (#112929), and Hebrew voice dictation (#111172).

## 7. Developer Pain Points

- **Over-aggressive safety/permission classifiers.** Two separate Chrome regressions (#114233, #114127) plus desktop re-prompting on already-approved work (#117555) show a recurring complaint: the model blocks or double-asks on legitimate user-authorized actions.
- **Context inflation driving cost.** The VS Code tool-result bloat (#116934) and `/context` accounting quirks (#111175) directly raise spend and degrade long sessions.
- **Session resume reliability.** Power-loss transcripts lagging on-disk edits (#117685) and interleaved tool_use/tool_result corruption on `--resume` (#117997) risk re-running commands and losing history.
- **Cross-platform stability.** Bun/JSC `Illegal instruction` crashes on Windows (Bun 1.4.6, #113032) and mid-session crashes on desktop remain recurring stability concerns.
- **Feature-parity gaps** between desktop, VS Code, CLI, and Chrome continue to fragment the user experience (MCP reconnect, IDE session warnings #110831, sidebar duplication #118303).

*Note: Discussion data was not provided, so Section 5 was omitted and Feature Request Trends were derived from Issues only.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-18

## 1. Today's Highlights

The dominant theme today is the **December 2026 merge of ChatGPT and Codex usage limits**, which is driving an unusually heated wave of issues and discussions from paying subscribers reporting 75–90% effective reductions in usable capacity. On the engineering side, a large batch of `copyberry[bot]` PRs landed focused on TUI polish (Vim-style motions, cursor behavior, transcript link routing) and infrastructure hardening (gRPC status validation, Windows sandbox override consolidation, MCP live progress). Several long-standing Windows-specific bugs and strict third-party Responses API incompatibilities continue to accumulate confirmations.

## 2. Releases

Four builds shipped in the last 24 hours:

- **rust-v0.179.0** (stable) — [`Ctrl+X` `o`](https://github.com/openai/codex/pull/68006) hides both sidebars while preserving the draft; [Vim-style motions for transcript copy and link-opening in select mode](https://github.com/openai/codex/pull/67780) (#67780, #67667); pinned Cloud tasks in the agents overview with device-level sync.
- **rust-v0.180.0-alpha.3** — routine alpha cut.
- **rust-v0.179.0-alpha.5.1 / 5.2** — patch iterations on the 0.179 alpha line.

The rate of alpha churn relative to stable releases suggests active stabilization work ahead of 0.180.

## 3. Hot Issues

1. **[#58530 — December 2026 usage limits: preserve ChatGPT High and Codex/Work on Plus](https://github.com/openai/codex/issues/58530)** — 218 comments, 236 👍. The single most-engaged issue in the dataset. Requests that the token-based merger preserve access to high-reasoning tiers for Plus subscribers. Effectively the community's flagship thread on the limits change.

2. **[#62938 — Stop the December shared ChatGPT/Codex limits](https://github.com/openai/codex/issues/62938)** — 21 comments, 20 👍. A deliberately separate customer-impact filing arguing the merged allowance penalizes heavy Codex users who also use ChatGPT. Notable for framing itself as distinct from #58530 rather than piling on.

3. **[#25220 — [Windows] Bundled plugins unavailable; copyfile fails on EFS-encrypted WindowsApps](https://github.com/openai/codex/issues/25220)** — 60 comments. Computer Use, Browser, Chrome, and LaTeX all show unavailable when Codex is installed from the Microsoft Store with EFS-encrypted app directories. Long-running with no resolution.

4. **[#62732 — CLI local file links open in sidebar viewer, `file_opener` ignored](https://github.com/openai/codex/issues/62732)** — 33 comments, 68 👍. High-signal UX regression on macOS/Ghostty: local file links no longer reach the OS default app, and the `file_opener` config key is inert.

5. **[#26011 — config.toml MCP paths stale after Windows auto-update](https://github.com/openai/codex/issues/26011)** — 24 comments. Auto-update leaves `node_repl` pointing at deleted bin directories, producing `os error 3`. Classic Windows installer hygiene problem that keeps resurfacing.

6. **[#64238 — "Extra care for cybersecurity" blocks with no actionable detail](https://github.com/openai/codex/issues/64238)** — 22 comments. Safety-check stops are opaque; users can't identify which action tripped the filter. Zero 👍 but high comment volume signals frustration rather than endorsement.

7. **[#42088 — `function_call_output` emitted without `call_id`, breaks strict upstreams](https://github.com/openai/codex/issues/42088)** — 19 comments, 9 👍. Same class of bug as #45914 and #63549: Codex's Responses serialization is loose where third-party providers (DeepSeek, GoModel) are strict. Now a cluster, not an isolated report.

8. **[#44449 — Remote Control threads held by iOS viewer lock desktop with "already has an active writer"](https://github.com/openai/codex/issues/44449)** — 15 comments, 10 👍. Multi-client session ownership bug affecting the remote-control daemon.

9. **[#32714 — [Windows][GPT-5.6 Sol] Turn hangs indefinitely after successful tool result](https://github.com/openai/codex/issues/32714)** — 14 comments. No post-tool continuation; turn never terminates. Reproducible on a specific model/effort combination.

10. **[#56663 — Windows "Full access" silently falls back to workspace-write](https://github.com/openai/codex/issues/56663)** — 13 comments. `permission_profile: "managed"` sent for an undefined local profile, downgrading the user's explicit choice. A silent correctness/security-relevant behavior change.

Honorable mentions trending today: [#65773 (SHA-256 git repos break Cloud provisioning)](https://github.com/openai/codex/issues/65773), [#68524 (rapid GPT-6.2 Sol High depletion, controlled reproduction)](https://github.com/openai/codex/issues/68524), [#68660 (25% of allowance in 2 minutes)](https://github.com/openai/codex/issues/68660), and [#68860 (GPT-6.3 Astra listed but rejected for native subagents)](https://github.com/openai/codex/issues/68860).

## 4. Key PR Progress

All items below are `copyberry[bot]` PRs, most recently closed and updated 2026-12-17/18:

1. **[#68993 — Unify turn input recording and centralize worker task execution](https://github.com/openai/codex/pull/68993)** — Fixes a failure mode where an interrupted hosted turn could leave prompt/follow-up recording in an inconsistent state.

2. **[#68992 — Retire cloud client connections on invalid gRPC status](https://github.com/openai/codex/pull/68992)** — Validates status metadata before `tonic` parses it, preventing panics from malformed status details and masking of read errors.

3. **[#68987 — Route local TUI transcript file links by file type](https://github.com/openai/codex/pull/68987)** — Directly addresses the class of complaint in #62732: HTML/document/media links open in desktop apps; archives and installers are revealed instead.

4. **[#68986 — Extend TUI transcript file links beyond Rex](https://github.com/openai/codex/pull/68986)** — Uses OSC 8 links with the current host so multiplexers forwarding to a remote client still resolve correctly.

5. **[#68989 — Steady block cursor in Vim Normal mode](https://github.com/openai/codex/pull/68989)** — Normal mode previously used the terminal default cursor and was indistinguishable from Insert. Pairs with the new Vim motions in 0.179.0.

6. **[#68975 — Centralize Windows sandbox filesystem override resolution](https://github.com/openai/codex/pull/68975)** — De-duplicates permission-profile validation and deny-read path expansion between elevated and restricted-token backends. Relevant to the #56663 family of Windows sandbox issues.

7. **[#68972 — Live progress for MCP tool calls backed by tasks](https://github.com/openai/codex/pull/68972)** — Surfaces server-side status and input-needed signals during long MCP calls instead of a silent wait.

8. **[#68961 — Share tool-start history snapshot with MCP metadata contributors](https://github.com/openai/codex/pull/68961)** — Gives `mcp_tool_request_meta` the same `ConversationHistorySnapshot` available to `on_tool_start`, unblocking extensions that need history-aware metadata.

9. **[#68976 — Prevent TUI transcript exports from silently omitting messages](https://github.com/openai/codex/pull/68976)** — `/export` now checks for gaps across all item pages before writing, fixing partial exports.

10. **[#68967 — Show remaining cost units in persistent turn reminders](https://github.com/openai/codex/pull/68967)** — Adds an advisory `persistent_cost_budget` balance visible to root agents and V2 workers, which is timely given the limits debate.

Also notable: [#68969 (reuse git checkout discovery for project trust)](https://github.com/openai/codex/pull/68969), [#68970 (concurrent `.codex` directory checks, up to 256 lookups)](https://github.com/openai/codex/pull/68970), [#68988 (hide unsupported `--worktree` from help)](https://github.com/openai/codex/pull/68988).

## 5. Hot Discussions

### Ideas
- **[#341 — Multi-Session Management for Codex CLI](https://github.com/openai/codex/discussions/341)** (13 comments, 35 👍) — Save/name/list/switch between named sessions from the CLI. One of the oldest high-vote requests still open.
- **[#64264 — Keeping long-running conversations on track while exploring tangents](https://github.com/openai/codex/discussions/64264)** (5 comments) — Proposal for direction-preservation mechanics in multi-turn exploratory sessions.
- **[#65704 — Preserve the "Worked for 54s • 12:47" completion timestamp across CLI updates](https://github.com/openai/codex/discussions/65704)** (1 comment, 2 👍) — Small, concrete regression request.
- **[#68838 — New Idea](https://github.com/openai/codex/discussions/68838)** — Low-content; noted only as filler.

### Q&A
- **[#68340 — How to independently verify explicit filesystem sandbox denials in Codex CLI 0.177.4 on macOS?](https://github.com/openai/codex/discussions/68340)** — Seatbelt backend, custom permission profile, network off, escalation off. No answer yet; reflects missing verifiability tooling for sandbox denials.

### Show and tell
- **[#68949 — Ruvo Guard: Codex plugin blocking destructive shell commands](https://github.com/openai/codex/discussions/68949)** — `PreToolUse` hook that blocks destructive commands and explains why. Includes a Windows caveat for hook authors.
- **[#68899 — cacheburn: audit prompt cache hit rates and wasted spend](https://github.com/openai/codex/discussions/68899)** — Zero-dependency Node CLI reading `~/.codex/sessions/**/*.jsonl`. Directly relevant to the limits conversation.
- **[#68900 — Dockazor: 73.4% Claude, 14.6% Codex, 11.7% Antigravity](https://github.com/openai/codex/discussions/68900)** — Mac app for parallel coding agents; self-hosting data point on multi-agent mix.
- **[#68796 — starfall: drive desktop apps via codex app-server on your ChatGPT plan](https://github.com/openai/codex/discussions/68796)** — Open-source Windows/macOS automation layer on top of the signed-in Codex session.
- **[#68893 — App Weft: Codex ↔ Claude Code review handoff over MCP](https://github.com/openai/codex/discussions/68893)** and **[#68788 — Bridge on Gemini](https://github.com/openai/codex/discussions/68788)** — Cross-agent MCP bridges for second-opinion workflows.
- **[#68808 — OpenDive MCP server](https://github.com/openai/codex/discussions/68808)** — Screenshot-based native-app verification after UI changes.
- **[#68901 — Codex Desktop hook that keeps skipped updates pending across threads](https://github.com/openai/codex/discussions/68901)** — Cross-thread reminder persistence for corrections like changed upload limits.

### General (limits fallout)
- **[#68533](https://github.com/openai/codex/discussions/68533)**, **[#68946](https://github.com/openai/codex/discussions/68946)** — Both argue the merged allowance delivers roughly 10% of prior value at the same price; #68946 explicitly frames it as a reason not to upgrade to Pro.
- **[#1442 — No way to permanently delete tasks, only archive](https://github.com/openai/codex/discussions/1442)** (23 comments, 99 👍) — The highest-voted discussion in the dataset; workspace hygiene request that has been open since July 2025.

## 6. Feature Request Trends

- **Session and workspace management.** Named/switchable CLI sessions (#341), permanent task deletion (#1442), and multi-chat tabs in the VS Code extension (#53071) all point to users outgrowing the single-thread model.
- **Usage-limit policy.** The strongest signal in the dataset. Requests span preserving high-reasoning tiers (#58530), separating ChatGPT and Codex budgets (#62938), and restoring per-product limits (#68946).
- **Cross-session/agent continuity.** Discussions #64264, #67673, #68901, #68893, #68788 converge on the same need: durable context and handoff between threads, agents, and editors.
- **TUI configurability and polish.** Hide subagent activity (#62999), stable cursor behavior (#68989), Vim motions (0.179.0), and preserved "Worked for" timestamps (#65704).
- **Third-party provider correctness.** Call-ID strictness (#42088, #45914, #63549) and unsigned/orphaned tool-call repair (#67880) are a recurring cluster.

## 7. Developer Pain Points

- **The limits merge is the top frustration by a wide margin.** Users report 25% depletion in two minutes (#68660) and reproducible rapid drain on GPT-6.2 Sol High (#68524). The volume and vote counts on #58530 and #62938 indicate this is a product-policy concern, not an engineering bug — but it is consuming community goodwill disproportionately.
- **Windows remains the most bug-dense platform.** EFS-encrypted WindowsApps blocking plugins (#25220), stale MCP paths after auto-update (#26011), silent "Full access" downgrade (#56663), hung turns after tool results (#32714), missing Live Voice Chat in Projects (#46792), and broken Find-in-Chat for assistant responses (#58648).
- **Opaque failures.** Safety blocks without attribution (#64238), sandbox denials without verification (#68340), and silent behavior changes (#56663) all share a root complaint: the user cannot tell why Codex did what it did.
- **Strict Responses API incompatibility is now a pattern, not an incident.** Four separate issues describe `function_call_output` items persisted without `call_id` and orphaned parallel tool batches after `thread/resume`.
- **Update hygiene.** Both #26011 and the `--worktree` help inconsistency (#68625, now closed) stem from version/installation transitions not cleaning up prior state.
- **Remote/multi-client session ownership.** #44449 and #24951 (7.5-hour `wait_agent` blocks) indicate the remote-control and subagent layers still lack robust liveness and exclusive-writer semantics.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-18

## 1. Today's Highlights

A busy release day: **v0.74.1 (stable)** and **v0.75.0-preview.1** both shipped as cherry-pick patches for a directory-content-signature fix in extension copying, alongside a new **v0.76.0 nightly**. Agent reliability dominates the issue tracker — subagent turn-limit reporting, Wayland browser failures, MCP discovery hangs, and 400 errors with large tool counts are the most active threads, with several hardening PRs landing in response.

## 2. Releases

- **[v0.76.0-nightly.20261217.g34a994f4e](https://github.com/google-gemini/gemini-cli/releases)** — Nightly. Includes `fix(core)`: idempotent, batch-gated collapsing of older tool responses ([#30597](https://github.com/google-gemini/gemini-cli/pull/30597)) and CI linter cache scoping by runtime ([PR by @DavidAPierce](https://github.com/google-gemini/gemini-cli/pulls)).
- **[v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/pull/30907)** — Cherry-picks commit `34a994f` into the preview line (extension copy / integrity verification fix).
- **[v0.74.1](https://github.com/google-gemini/gemini-cli/pull/30908)** — Same cherry-pick promoted to stable, addressing directory content signatures and CLI-managed file filtering during extension copy.

## 3. Hot Issues

1. **[#22323 — Subagent recovery after MAX_TURNS reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)** (P1, 14 comments) — The `codebase_investigator` subagent reports `status: "success"` / `Termination Reason: "GOAL"` even when it hit its turn limit before analyzing anything. Silent failure masking is a serious correctness problem for anyone orchestrating subagents.
2. **[#19873 — Zero-dependency OS sandboxing + post-execution intent routing](https://github.com/google-gemini/gemini-cli/issues/19873)** (P2, 9 comments) — Proposal to lean into Gemini 3's native bash affinity by chaining POSIX tools (`grep`, `sed`, `awk`) safely. A meaningful architectural direction for agent capability without sacrificing security.
3. **[#22232 — Browser agent session takeover / lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232)** (P3, 8 comments) — `BrowserManager.ts` fail-fasts on locked profiles; users want automatic takeover of orphaned persistent sessions instead of manual cleanup.
4. **[#22745 — AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)** (P2, 7 comments) — EPIC investigating precise method-bound reads and reduced token noise. Ties into the token-efficiency theme across the tracker.
5. **[#21968 — Gemini under-uses skills and sub-agents](https://github.com/google-gemini/gemini-cli/issues/21968)** (P2, 7 comments) — Anecdotal but widely felt: the model won't invoke custom skills (e.g., "gradle", "git") unless explicitly told, undermining the extensibility story.
6. **[#21983 — Browser subagent fails on Wayland](https://github.com/google-gemini/gemini-cli/issues/21983)** (P1, 5 comments) — Reports "Termination Reason: GOAL" despite failure. Linux/Wayland users remain blocked on browser automation.
7. **[#23571 — Model creates tmp scripts in random locations](https://github.com/google-gemini/gemini-cli/issues/23571)** (P2, 4 comments) — Shell-restricted runs scatter edit scripts across directories, creating commit-cleanup overhead. A recurring workspace-hygiene complaint.
8. **[#22672 — Agent should discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)** (P2, 4 comments) — Model occasionally reaches for `git reset`/`--force` when safer alternatives exist. Safety-adjacent and likely to grow in priority.
9. **[#24246 — 400 error with >128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)** (P2, 3 comments, needs-info) — Tool-count ceilings break larger MCP/skill configurations; users want smarter scoping of enabled tools.
10. **[#22465 — CLI stuck at interactive prompt when creating Vite app](https://github.com/google-gemini/gemini-cli/issues/22465)** (P2, 2 comments) — Classic non-interactive automation failure; flagged for a behavioral eval fix.

## 4. Key PR Progress

1. **[#30914 — Load `~/.gemini/.env` in untrusted folders](https://github.com/google-gemini/gemini-cli/pull/30914)** (P3, security) — Fixes a login loop where `GOOGLE_CLOUD_PROJECT` in `~/.gemini/.env` was ignored in untrusted directories, contradicting the auth guide.
2. **[#30851 — Harden local subagent execution & failure feedback](https://github.com/google-gemini/gemini-cli/pull/30851)** (P2, XL) — Guards against mid-stream retry history corruption and chat compression failures; replaces raw JSON error dumps with sanitized, actionable feedback to the orchestrator.
3. **[#30691 — Preserve agent `mcp_servers` under overrides](https://github.com/google-gemini/gemini-cli/pull/30691)** (L) — `applyOverrides()` was silently dropping inline MCP server configs (and `runConfig` overrides) by rebuilding from a fixed field list.
4. **[#30894 — Honor `settings.json` overrides for Browser Agent](https://github.com/google-gemini/gemini-cli/pull/30894)** (P2, closed) — `runConfig.maxTurns`, `maxTimeMinutes`, and `modelConfig` were ignored due to hardcoded defaults.
5. **[#30174 — Stop body timeouts from killing/replaying long turns](https://github.com/google-gemini/gemini-cli/pull/30174)** (core) — Fixes undici 5-minute body timeout aborting streamed turns during large `write_file` arguments (fixes #29747).
6. **[#30835 — Fail fast on MCP discovery error, separate timeouts](https://github.com/google-gemini/gemini-cli/pull/30835)** (P1, closed) — Eliminates a 10-minute silent hang on mismatched JSON-RPC response IDs during tool discovery.
7. **[#30910 — Bind stored MCP OAuth tokens to issuing server URL](https://github.com/google-gemini/gemini-cli/pull/30910)** — Security fix (revived after #30475 was auto-closed); tokens were previously usable across servers.
8. **[#30911 — Keep atomic-write temp names within file name limit](https://github.com/google-gemini/gemini-cli/pull/30911)** (S) — Fixes `ENAMETOOLONG` for `write_file`/`replace` on 215–255 byte filenames caused by the `<name>.<uuid>.tmp` suffix (regression from #29499).
9. **[#30900 — Honor file exclusions in Git-backed searches](https://github.com/google-gemini/gemini-cli/pull/30900)** — `grep_search` via Git backend now applies the same exclusions as fallback backends.
10. **[#30897 — CI: migrate pinned GitHub Actions off Node 20](https://github.com/google-gemini/gemini-cli/pull/30897)** — 32 first-party action pins bumped to node24 runtimes after Node 20 removal from runners (2026-09-23).

*Note:* [#30906](https://github.com/google-gemini/gemini-cli/pull/30906) is an explicit security PoC for Google's OSS VRP (workflow secret exposure in the chained E2E pipeline) — do not merge, but worth watching if you fork CI configs.

## 5. Hot Discussions

No Discussion data was provided in this dataset; section omitted.

## 6. Feature Request Trends

- **Subagent observability & control** — Backgroundable local agents (Ctrl+B, [#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), `/chat share` visibility into subagent trajectories ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), and a formal subagent eval strategy ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)).
- **Token-frugal, AST-aware code intelligence** — "Tactful Extraction" surgical read hierarchy ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)), AST-aware reads/search ([#22747](https://github.com/google-gemini/gemini-cli/issues/22747)), and AST CLI mapping ([#22746](https://github.com/google-gemini/gemini-cli/issues/22746)).
- **Persistent, file-based task tracking** — Replacing in-context `WriteToDo` with CRUD-backed state to fight context rot ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Orchestration patterns as first-class examples** — Dev+review loops with parallel specialized personas ([#22600](https://github.com/google-gemini/gemini-cli/issues/22600)), generalist-driven build fixing ([#22602](https://github.com/google-gemini/gemini-cli/issues/22602)), and in-repo example agents ([#18283](https://github.com/google-gemini/gemini-cli/issues/18283)).
- **Parallel subagent collaboration / shared memory** — Explicitly blocked pending parallel execution support ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)).
- **Self-awareness of CLI mechanics** — Accurate flags, hotkeys, and self-execution guidance ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## 7. Developer Pain Points

1. **Silent failures masquerading as success** — The recurring "GOAL success despite failure" pattern ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323), [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) erodes trust in subagent orchestration and automated pipelines.
2. **Timeouts and hangs** — MCP discovery hangs for 10 minutes ([#30835](https://github.com/google-gemini/gemini-cli/pull/30835)) and undici body timeouts aborting long model turns ([#30174](https://github.com/google-gemini/gemini-cli/pull/30174)) are high-impact for large tool/config setups.
3. **Configuration silently ignored** — Multiple fixes this cycle address `settings.json` overrides being dropped for Browser Agent and custom agents ([#30894](https://github.com/google-gemini/gemini-cli/pull/30894), [#30691](https://github.com/google-gemini/gemini-cli/pull/30691)); config-trust is a repeated bug class.
4. **Workspace hygiene** — Random tmp scripts ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and destructive git operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) create cleanup and safety burdens.
5. **Skill/subagent discoverability** — The model not invoking available skills unprompted ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)) makes extensibility investments feel wasted.
6. **Platform friction** — Wayland browser failures ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) and Cloud Shell auth errors ([#18062](https://github.com/google-gemini/gemini-cli/issues/18062)) continue to strand Linux/cloud users.

---
*Generated from github.com/google-gemini/gemini-cli activity for 2026-12-18.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-18

## 1. Today's Highlights

A busy release day: three patch builds (v1.0.129-2, -3, -4) landed, headlined by a new **persistent folder-access** feature (`/add-dir <dir> --save`, `/list-dirs`, `/remove-dir`) and several sandbox correctness fixes across macOS and Windows. Meanwhile the issue tracker shows fallout from the 1.0.128 rollout — Intel Mac startup failures, a plugin/skill frontmatter regression, and Linux/NFSv4 MCP config breakage are the loudest complaints.

## 2. Releases

**v1.0.129-4** (Fixed)
- Switching accounts no longer leaves sandbox settings and `--no-sandbox` warnings tied to the previous account's policy.
- Removed the eMudhra `emSign Root CA - G1` certificate from Copilot CLI's built-in Node.js trust store.

**v1.0.129-3** (Added / Improved)
- **Persistent directory access**: save folder access for future sessions in the same repo via `/add-dir <dir> --save` or eligible permission prompts. Inspect with `/list-dirs`, revoke with `/remove-dir`.
- `copilot sessions list` now renders a terminal-width-fitting table.

**v1.0.129-2** (Fixed)
- macOS: when multiple sandbox-policy paths resolve to the same file, the most restrictive filesystem rule now applies.
- Windows: Deno commands in the sandbox can download and cache remote modules without setting `DENO_DIR`.
- Misc. fix for interrupted management operations.

## 3. Hot Issues

1. **[#970 OPEN — macOS Gatekeeper blocks Copilot after Homebrew upgrade](https://github.com/github/copilot-cli/issues/970)** *(9 comments, 👍24)* — The most-upvoted open issue. Corporate security policies force a manual Privacy & Security allow every upgrade — a painful distribution/notarization gap.
2. **[#5774 OPEN — Plugin skills fail to load with VS Code-documented frontmatter fields](https://github.com/github/copilot-cli/issues/5774)** *(👍7)* — Regression in 1.0.128: skills using `user-invocable` / `argument-hint` are rejected by strict validation. Directly breaks plugin authors who followed official docs.
3. **[#5782 OPEN — 1.0.128 fails to start on Intel Macs](https://github.com/github/copilot-cli/issues/5782)** — `dyld: unsupported thread-local, larger than 4GB`. Older Intel hardware is effectively bricked after update; fresh, high-severity.
4. **[#5794 OPEN — Sandbox CA bundle duplicates credential-proxy CA; macOS git/curl fail](https://github.com/github/copilot-cli/issues/5794)** — "cert already in hash table" when the CA is OS-trusted *and* injected. Sandbox + credentials combo is fragile.
5. **[#5781 OPEN — Linux/NFSv4: all MCP config reads fail (`os_error=9`)](https://github.com/github/copilot-cli/issues/5781)** — `.mcp-writer.lock` flock'd through an `O_RDONLY` fd; regression vs 1.0.116. Makes MCP unusable on NFS home dirs.
6. **[#3015 OPEN — Authorization header dropped on `tools/call` after MCP OAuth](https://github.com/github/copilot-cli/issues/3015)** — Long-standing (since April) MCP auth bug: bearer token sent on `initialize` but omitted later. Blocks any OAuth-protected MCP server.
7. **[#5793 OPEN — 400 "Missing namespace for function_call" with OpenAI Responses API + dynamic MCP tools](https://github.com/github/copilot-cli/issues/5793)** — Mixed-model + dynamic tool registration breaks turns; a fresh, reproducible agent-loop failure.
8. **[#5590 OPEN — Gemini 4 Neon: buffered tool calls >60s hit idle timeout](https://github.com/github/copilot-cli/issues/5590)** — Large single tool calls (~25–30 KB) deterministically fail on `/chat/completions`. Limits real file-writing workflows.
9. **[#5792 OPEN — `ask_user` schema keys sorted alphabetically, breaking question order](https://github.com/github/copilot-cli/issues/5792)** — Subtle but user-visible: elicitation questions arrive in the wrong order. Low friction to fix, high UX impact.
10. **[#5054 / #5292 CLOSED — Automatic compaction timing out at 300s](https://github.com/github/copilot-cli/issues/5054)** — Recurring summarizer timeouts on large contexts; finally closed, a relief for long-session users.

Also notable: **[#4773 CLOSED](https://github.com/github/copilot-cli/issues/4773)** (MCP "Found 0 tools" false negative) and **[#5799 OPEN triage](https://github.com/github/copilot-cli/issues/5799)** (resumed session retains previous MCP/Entra identity after reauth — a security-relevant identity leak).

## 4. Key PR Progress

No pull request data was provided for the last 24h (0 items). This section is omitted.

## 5. Hot Discussions

No discussion data was provided. This section is omitted.

## 6. Feature Request Trends

Distilled from the issue set, the clearest recurring asks are:

- **Terminal-native management of state** — view/manage personal memories from the CLI, especially on headless Linux ([#5797](https://github.com/github/copilot-cli/issues/5797)); richer session/dir listing (partly shipped in 129-3).
- **Better permission/approval UX** — syntax highlighting in approval prompts ([#5796](https://github.com/github/copilot-cli/issues/5796)); visible sandbox vs. non-sandbox indicator for `!` shell commands ([#5777](https://github.com/github/copilot-cli/issues/5777)).
- **MCP host ergonomics** — a stable env var for servers to detect Copilot CLI ([#2107](https://github.com/github/copilot-cli/issues/2107)); startup notice when an MCP server is disabled ([#568](https://github.com/github/copilot-cli/issues/568)); custom redirect path for OAuth/DCR ([#5676](https://github.com/github/copilot-cli/issues/5676)).
- **WebMCP-first browsing** — prefer a page's WebMCP tools over UI clicking ([#5765](https://github.com/github/copilot-cli/issues/5765)).
- **ACP observability** — emit token_usage with resolved model IDs so clients know which model ran ([#5790](https://github.com/github/copilot-cli/issues/5790), CLOSED).

## 7. Developer Pain Points

1. **Upgrade fragility** — Gatekeeper (#970), Intel Mac dyld failures (#5782), and 1.0.128 regressions (#5774, #5781) mean "just update" is frequently a breaking operation.
2. **Sandbox/CA interplay** — duplicate CA entries (#5794) and per-account policy leakage (#129-4 fix) show the sandbox + credential-proxy layer is the top source of environment-specific bugs.
3. **MCP auth & discovery reliability** — dropped bearer headers (#3015), false "0 tools" results (#4773, #5069), and DCR allowlist mismatches (#4906) repeatedly derail integrations.
4. **Long-session stability** — compaction timeouts (#5054/#5292) and context-limit hard stops remain a persistent theme for power users.
5. **Cross-platform rough edges** — NFSv4 Linux (#5781), Windows Deno caching (#129-2), and Intel macOS point to thin coverage on non-mainstream setups.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-18

## Today's Highlights

The Rune migration continues to dominate community attention: v2.6.x delivers dramatic performance gains (up to 100× faster, 40% smaller installers) but has introduced a wave of platform-specific regressions, particularly around keyboard input and text rendering on Linux, Windows, and ChromeOS. Meanwhile, free-tier reset bugs remain the single largest source of frustration, with the main tracking issue now exceeding 480 comments. Contribution velocity stays high, with a notable cluster of desktop performance PRs from Hona targeting compile-time and runtime efficiency.

---

## Releases

**v2.6.3**
- **Home is back**: Home returns to the Desktop sidebar and titlebar, listing every project's sessions by day, grouped by server. `Alt+Home` / `Cmd+B` opens it. Settings now lives on Home instead of the sidebar and titlebar. ([#72242](https://github.com/anomalyco/opencode/pull/72242))

**v2.6.1**
- **Web UI upgrade fixes**: Restores v2.5.1 web tabs and settings, shows the real version and channel, and lazy-loads secondary Wasm chunks. ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078), [#72045](https://github.com/anomalyco/opencode/pull/72045))

**v2.6.0**
- **Goodbye Electron: Native Desktop and Web on Rune**: Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, up to 40% smaller installers. Replaces Electron with Rust on Rune, zero Chromium at launch, automatic v2.5.1 migration.

---

## Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues: read this first** (481 comments, 35 👍)
   The central tracking issue for all free-tier problems: exceeded-limit errors, reset times that never arrive, and desktop version blocks. With 481 comments it's the clear epicenter of user frustration and effectively the community's free-tier support desk.

2. **[#55446](https://github.com/anomalyco/opencode/issues/55446) — Group sidebar sessions by project like Codex Projects view** (43 comments, 47 👍)
   The highest-upvoted open issue in this window. Users want collapsible per-project groups with full paths and named sessions, mirroring Codex's Projects view. Strong signal that session management is a top UX priority.

3. **[#72385](https://github.com/anomalyco/opencode/issues/72385) — Desktop (Rune 2.6.1, Linux/Wayland): UI main thread ~10–20% of a core while idle, continuous Vulkan submission** (10 comments)
   A power-efficiency regression in the new Rune desktop: idle sessions keep Vulkan command buffers recording. Directly undercuts the "up to 100× faster" narrative on Linux/Wayland.

4. **[#60983](https://github.com/anomalyco/opencode/issues/60983) — Desktop remains running in background after closing window** (8 comments, CLOSED)
   Long-standing lifecycle bug where the process lingers after window close. Now closed — worth watching to confirm the fix lands in a release.

5. **[#72449](https://github.com/anomalyco/opencode/issues/72449) — Every digit `6` renders distorted in code text (Windows, Cascadia Code)** (8 comments)
   A bizarre, very visible font-rendering regression in 2.6.3 affecting all code text on Windows. High annoyance factor, low severity — classic Rune text-stack teething issue.

6. **[#72376](https://github.com/anomalyco/opencode/issues/72376) — Keyboard input completely non-functional on ChromeOS Linux container in 2.6.x** (8 comments)
   Total input regression from 2.5.x on ChromeOS. Effectively makes the app unusable for that platform — representative of a broader keyboard-input cluster (see also [#72352](https://github.com/anomalyco/opencode/issues/72452), [#72412](https://github.com/anomalyco/opencode/issues/72412)).

7. **[#72295](https://github.com/anomalyco/opencode/issues/72295) — Text fields lag severely in 2.6.x (Rune build) on Windows** (6 comments)
   Typing feels sluggish with characters trailing keystrokes. A core interaction regression that makes the Windows desktop "effectively unusable for writing" for affected users.

8. **[#72446](https://github.com/anomalyco/opencode/issues/72446) — Compaction: legacy `reserved: 2000` becomes `buffer: 2000`, caps summary output, failing `/compact`** (4 comments)
   A config-migration correctness bug: legacy settings silently change semantics in v2, causing manual compaction to fail on large sessions. Important for power users with long-running sessions.

9. **[#72284](https://github.com/anomalyco/opencode/issues/72284) — Free-tier reset time keeps changing and access remains blocked** (4 comments, CLOSED)
   Concrete repro of the reset-time drift reported across the free-tier mega-thread. Its closure may indicate a fix is in flight.

10. **[#72308](https://github.com/anomalyco/opencode/issues/72308) — Phantom assistant turn fires 10ms after auto-compaction with no user message** (2 comments, CLOSED)
    A serious correctness issue: the model hallucinates a user request immediately after compaction, verified against DB rows. Could produce confusing or unwanted model output in long sessions.

*Also notable:* [#72463](https://github.com/anomalyco/opencode/issues/72463) (carry selected model into new chats, open), [#72453](https://github.com/anomalyco/opencode/issues/72453) (model details no longer show on hover, 2.6.3), [#72473](https://github.com/anomalyco/opencode/issues/72473) (Desktop IPC handler failure blocks app launch, open).

---

## Key PR Progress

1. **[#72479](https://github.com/anomalyco/opencode/pull/72479) — feat(core): answer mid-turn prompts with quick replies** (open)
   Adds a quick-reply path so the session model can answer a pending prompt briefly while a turn is running — a meaningful step toward more fluid multi-turn interaction.

2. **[#65524](https://github.com/anomalyco/opencode/pull/65524) — feat(core): truncate tool outputs head and tail** (open)
   Makes head+tail truncation and Code Mode `execute` per-string trimming default-on, replacing head-only cuts. Improves context economy for large tool outputs.

3. **[#72465](https://github.com/anomalyco/opencode/pull/72465) — perf(desktop): type-erase generated plugin service registrars and outline record encoders** (open)
   De-genericizes Rust plugin registrars and outlines repeated encoding helpers, cutting desktop compile times by shrinking monomorphization in `opencode-desktop`.

4. **[#72457](https://github.com/anomalyco/opencode/pull/72457) — perf(desktop): drop dead story monomorphization and duplicate value visitors** (open)
   Moves example-only `story`/`fixture` modules out of the linked rlib so all native builds stop compiling and optimizing dead code.

5. **[#72461](https://github.com/anomalyco/opencode/pull/72461) — perf(desktop): tune local dev/dev-fast Cargo profiles** (open)
   Cuts cold local compile times for `dev`/`dev-fast` without touching a byte of release profiles — direct quality-of-life for contributors.

6. **[#72447](https://github.com/anomalyco/opencode/pull/72447) — perf(desktop): gate plugin-embedding build-deps behind embed-plugins feature** (open)
   Removes an unused duplicate `psychoscript` + `oxc_*` host build from local dev, further trimming the desktop build graph.

7. **[#68606](https://github.com/anomalyco/opencode/pull/68606) — fix(core): stop agent shell commands waiting on editors and pagers** (closed)
   Fixes a real hang case where git could open an editor and block model-run shell commands indefinitely — an important robustness fix for agentic workflows.

8. **[#72451](https://github.com/anomalyco/opencode/pull/72451) — fix(core): bound artifact uploads and report progress** (open)
   Adds deadlines and progress reporting to console directory publication (prepare, blob upload, publish), fixing silent background stalls.

9. **[#72468](https://github.com/anomalyco/opencode/pull/72468) — fix(desktop): fetch session info and reconcile unloaded child session tabs** (closed, fixes [#72466](https://github.com/anomalyco/opencode/issues/72466))
   Opening an unloaded nested session via `Tabs.Open` now fetches metadata and reconciles the provisional tab into the root session's tab, fixing duplicate "Session" tabs.

10. **[#72259](https://github.com/anomalyco/opencode/pull/72259) — feat(desktop): add Jump to message to session header menu** (closed)
    Adds a "Jump to message…" entry to the session header menu — a frequently requested navigation affordance for long conversations.

*Also in flight:* [#72450](https://github.com/anomalyco/opencode/pull/72450) (⌘V paste shortcut fix on Web/macOS), [#72433](https://github.com/anomalyco/opencode/pull/72433) (non-interactive env defaults for shell commands), [#72476](https://github.com/anomalyco/opencode/pull/72476) (timeline top-fade fix), [#70515](https://github.com/anomalyco/opencode/pull/70515) (Windows session-list pager fix), [#65426](https://github.com/anomalyco/opencode/pull/65426) (wait for Location plugins before serving VCS info).

---

## Feature Request Trends

Distilled from recent Issues and PRs:

- **Project-centric session organization**: The top-voted request ([#55446](https://github.com/anomalyco/opencode/issues/55446)) asks for Codex-style collapsible project groups in the sidebar. The v2.6.3 Home redesign partially addresses this, but demand remains for richer grouping, icons, and naming.
- **Better long-session state handling**: Requests around carrying context forward — e.g., carrying the selected model into a new chat in the same project ([#72463](https://github.com/anomalyco/opencode/issues/72463)), preserving drafts across reloads ([#72416](https://github.com/anomalyco/opencode/issues/72416)), and reliable mid-turn interaction ([#72479](https://github.com/anomalyco/opencode/pull/72479)).
- **Config migration fidelity**: Legacy v1 settings (e.g., `compaction.reserved`) should retain their semantics in v2 ([#72446](https://github.com/anomalyco/opencode/issues/72446)).
- **Richer model metadata in the UI**: Hover details for context window, modalities, and tool support were removed in 2.6.3 ([#72453](https://github.com/anomalyco/opencode/issues/72453)) — users want them back.
- **Web UX polish**: ⌘-click behavior, iframe caret focus, image attachment reloading, and clipboard handling on macOS ([#72440](https://github.com/anomalyco/opencode/issues/72440), [#72427](https://github.com/anomalyco/opencode/issues/72427), [#72415](https://github.com/anomalyco/opencode/issues/72415), [#72442](https://github.com/anomalyco/opencode/issues/72442)).

---

## Developer Pain Points

1. **Free-tier reset reliability**: The dominant pain point by volume. Users report reset timers that drift, never trigger, or re-block access immediately ([#59387](https://github.com/anomalyco/opencode/issues/59387), [#72284](https://github.com/anomalyco/opencode/issues/72284), [#72462](https://github.com/anomalyco/opencode/issues/72462)). The 481-comment mega-thread signals both scale and unmet support expectations.

2. **Keyboard and text-input regressions in Rune desktop**: A cluster of reports — total loss of input on ChromeOS Linux ([#72376](https://github.com/anomalyco/opencode/issues/72376)), severe typing lag on Windows ([#72295](https://github.com/anomalyco/opencode/issues/72295)), broken embedded-browser focus ([#72412](https://github.com/anomalyco/opencode/issues/72412)), and dev-build input failure on Debian ([#72452](https://github.com/anomalyco/opencode/issues/72452)). These undermine the core writing experience the app exists for.

3. **Idle resource consumption on Linux/Wayland**: The Rune desktop burning 10–20% of a core while idle with continuous Vulkan submission ([#72385](https://github.com/anomalyco/opencode/issues/72385)) is a notable efficiency regression for laptop users, in tension with the v2.6.0 performance messaging.

4. **Desktop lifecycle and launch stability**: Background processes surviving window close ([#60983](https://github.com/anomalyco/opencode/issues/60983)) and IPC handler failures preventing the app from opening ([#72473](https://github.com/anomalyco/opencode/issues/72473)) erode trust in the desktop client.

5. **Platform-specific integration friction on Windows**: Reserved-port misreporting ([#66963](https://github.com/anomalyco/opencode/issues/66963)), Punto Switcher shortcut incompatibility ([#72408](https://github.com/anomalyco/opencode/issues/72408)), and font-rendering artifacts ([#72449](https://github.com/anomalyco/opencode/issues/72449)) point to a Windows-specific hardening backlog.

6. **Correctness in long sessions**: Phantom assistant turns after auto-compaction ([#72308](https://github.com/anomalyco/opencode/issues/72308)) and premature "completed" indicators for running subagents ([#72277](https://github.com/anomalyco/opencode/issues/72277)) show that long-session state management still needs attention.

---

*Digest compiled from github.com/anomalyco/opencode activity on 2026-12-18. Links point to the upstream repository.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-18

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity was heavy: a large batch of triage closures from 2026-12-17 (Bedrock provider architecture, MCP OAuth retry behavior, TUI resize/anchor bugs, and several dependency/security bumps) cleared a backlog of untriaged reports. Meanwhile the **pi-roam / p4** frontend stack saw a concentrated run of PRs from a single contributor (@cristinaponcela), pushing Home onboarding, canvas live-text editing, and provider sign-in UX forward as a coordinated wave. The most notable cross-cutting theme is **provider abstraction**: Bedrock, OpenAI-compatible normalization, and per-model API selection are converging into the same architectural discussion.

---

## 2. Releases

No new releases in the last 24 hours. Latest known artifact in the issue stream is `@earendil-works/pi-ai@1.10.0` (published 2026-12-11), which is referenced as the source of stale catalogs in #13293 and #13264.

---

## 3. Hot Issues

1. **[#8643 — Bedrock: OpenAI models reject images nested in toolResult.content](https://github.com/earendil-works/pi/issues/8643)** *(OPEN, 20 comments, 👍12)*
   Long-running fix proposed to hoist tool-result images into sibling user content blocks for OpenAI models on Bedrock — mirroring what `openai-completions.ts` already does. High 👍 count and a ready fork (previously #8642, auto-closed by the contribution gate) signal strong contributor intent and a gate-policy tension.

2. **[#5363 — Add amazon-bedrock-mantle provider for OpenAI-compatible models](https://github.com/earendil-works/pi/issues/5363)** *(OPEN, 20 comments, 👍16)*
   Proposes a new provider because Bedrock Mantle models speak an OpenAI-compatible API, not Converse. Highest 👍 in this batch; clearly a community-priority request.

3. **[#11071 — ai: preserve structured provider failure metadata through AssistantMessage](https://github.com/earendil-works/pi/issues/11071)** *(OPEN, 11 comments, 👍0)*
   Requests a typed contract for HTTP status, provider error code, and explicit retryability on terminal errors. Directly overlaps with #13278 (closed) and #13267, indicating downstream consumers (e.g. Cherry Studio Mobile) need this.

4. **[#7010 — Normalize optional object tool schemas for OpenAI-compatible providers](https://github.com/earendil-works/pi/issues/7010)** *(OPEN, 11 comments, 👍1)*
   Tool JSON Schemas are forwarded without normalizing `required` on object schemas, producing malformed tool definitions. Practical correctness bug affecting any OpenAI-compatible adapter.

5. **[#10737 — MCP OAuth: refresh rejected with access_denied leaves the server failed instead of asking for sign-in](https://github.com/earendil-works/pi/issues/10737)** *(OPEN, 4 comments, 👍1)*
   Repeated morning logouts on MCP servers (Newrelic) with no recovery path. A real reliability pain for daily MCP users.

6. **[#13258 — pi-durable: support durable extension work at run boundaries](https://github.com/earendil-works/pi/issues/13258)** *(OPEN, 0 comments)*
   Requests Durable to wait for extension work at both ends of a run, including failure/Stop. Enables Git-snapshot undo/redo extensions — a clean extension-surface request.

7. **[#13267 — Support per-model APIs in Amazon Bedrock provider](https://github.com/earendil-works/pi/issues/13267)** *(CLOSED)*
   Proposes decoupling "provider" from "API protocol" so Bedrock can default to the best API per model (Responses vs Chat Completions vs Converse). Architecturally important; related to #5363 and #11527/#11221.

8. **[#13255 — Fullscreen mode loses scroll position when the terminal is resized](https://github.com/earendil-works/pi/issues/13255)** *(CLOSED, 3 comments)*
   A user-visible TUI defect that quickly attracted two independent fix PRs (#13299, #13268) — a good indicator of both annoyance level and contributor responsiveness.

9. **[#13270 — `pi -p` prints nothing and exits 0 when an extension message is appended after the final reply](https://github.com/earendil-works/pi/issues/13270)** *(CLOSED)*
   Silent wrong behavior in text mode: exit code 0 with no output. Dangerous for scripting/CI users of `pi -p`.

10. **[#13264 — Bundled opencode-go catalog in pi-ai 1.10.0 is stale](https://github.com/earendil-works/pi/issues/13264)** *(CLOSED)*
    Stale model catalog in a published package (missing deepseek-v4.1-flash-fast, muse-ember-1.1; lists a removed free tier). Also echoed by #13293. Points at the catalog-shipping pipeline, not just data.

---

## 4. Key PR Progress

1. **[#13299 — fix(tui): keep the scroll position when the terminal width changes in fullscreen](https://github.com/earendil-works/pi/pull/13299)** *(CLOSED — fixes #13255)*
   Anchors scroll to the top-visible child component instead of a raw row index when rewrapping occurs. The canonical fix among the two competing PRs.

2. **[#13268 — fix(tui): preserve scroll position on terminal width resize](https://github.com/earendil-works/pi/pull/13268)** *(CLOSED — fixes #13255)*
   Independent fix tracking `contentWidth` and `ChildLineRange` across layout passes, anchoring `scrollTop` when scrolled up. Two solutions to the same bug — reviewer will need to consolidate.

3. **[#13302 — fix(tui): rank a model word followed by its version at that word in fuzzy search](https://github.com/earendil-works/pi/pull/13302)** *(CLOSED)*
   `/model` selector ranks Claude Sonnet 5.5 above Claude Opus 5.5 for queries like `opus55`. A precise, well-traced ranking bug fix.

4. **[#13301 — feat(env,p4): This device on Windows runs its commands through pi-env's daemon](https://github.com/earendil-works/pi/pull/13301)** *(CLOSED)*
   Node's `taskkill /T` misses orphaned child processes on Windows; routing through the daemon fixes process-tree cleanup. Includes measured before/after counts — solid evidence-based change.

5. **[#13274 — feat(p4): home onboarding](https://github.com/earendil-works/pi/pull/13274)** *(CLOSED)*
   Replaces the setup-card launcher with a guided first run, plus a "Build your Pi" owner tour. Includes a demo video. The anchor PR for the pi-roam onboarding wave.

6. **[#13272 — feat(p4): a thing's shared texts by key; canvas text items edited live together](https://github.com/earendil-works/pi/pull/13272)** *(CLOSED)*
   Generalizes the shared-text engine from one text per thing to one text per key, enabling per-item live collaborative editing on canvas.

7. **[#13280 — feat(p4): the base retires a thing's keyed texts with it](https://github.com/earendil-works/pi/pull/13280)** *(CLOSED)*
   Companion to #13272: ensures keyed texts are cleaned up by the base rather than requiring each kind to track and retire them manually.

8. **[#13298 / #13300 — name the file in read's image results (coding-agent + durable + mcp)](https://github.com/earendil-works/pi/pull/13298)** *(CLOSED)*
   After multiple image reads the model couldn't tell which file produced which image. Two follow-up PRs extend file-naming to Durable `read` and MCP image results.

9. **[#13282 — fix(p4): the built-in Radius provider type shows Radius's logo](https://github.com/earendil-works/pi/pull/13282)** *(CLOSED)*
   Regression from #13274 where the generic brain icon replaced RadiusMark. Small but representative of the plugin-boundary churn happening in p4.

10. **[#13279 — feat(p4): the board kind's version 4 drops snapshots and the unused Draw methods](https://github.com/earendil-works/pi/pull/13279)** *(CLOSED)*
    Removes dead snapshot machinery from the kind, store, and agent tools. Type-level cleanup that reduces surface area for future bugs.

---

## 5. Hot Discussions

**Show and tell**

- **[#13275 — Built on Pi: Piⁿ, a desktop workbench for one Pi or a graph of parallel Pi sessions](https://github.com/earendil-works/pi/discussions/13275)** *(👍1)*
  Bundles Pi 1.10.0 as a desktop app that keeps the small core intact while placing diffs, terminal output, and test results next to the conversation. Supports single-session and parallel-session graphs. A notable third-party articulation of the "Pi as core, UI as shell" philosophy.

**General**

- **[#12829 — 2026 Pi year in numbers and charts](https://github.com/earendil-works/pi/discussions/12829)** *(👍1)*
  Community-driven year-in-review thread. No body summary captured, but it's the only other active discussion and likely to accumulate ecosystem stats.

---

## 6. Feature Request Trends

- **Provider/API decoupling.** The strongest architectural undercurrent: #5363 (Bedrock Mantle provider), #13267 (per-model APIs in Bedrock), and #13276 (mittwald built-in provider) all argue that "provider" and "API protocol" should be independent axes. Expect this to become a refactor, not a series of one-off provider additions.
- **Structured error contracts.** #11071 and #13278 both ask for typed HTTP status / provider code / retryability on `AssistantMessage` and terminal error events, driven by downstream consumers (Cherry Studio Mobile). Likely to land as a shared diagnostics contract.
- **OpenAI-compatible schema normalization.** #7010 targets `required` normalization on object tool schemas; a small fix with broad effect across all OpenAI-compatible adapters.
- **Session-scoped configuration.** #13296 asks for `/mcp` toggles that apply to the current session only and survive `/reload`, resume, and fork — a UX shift away from always writing `mcp.json`.
- **Extension surface expansion.** #13258 (durable run-boundary hooks), #12955 (cache-aligned `prepareLlmContext`), and #13269 (amend built-in tool descriptions) all ask for deeper, more principled extension hooks rather than render-only overrides.
- **Model catalog freshness.** #13264 and #13293 both flag stale bundled catalogs — a request for a live or more frequently regenerated catalog path.
- **Reasoning and recovery semantics.** #13065 (persistent reasoning for GPT-6.3 Astra) and #13297 (classify output-length stops and continue/extend rather than compact-and-retry) push toward finer-grained control over model behavior.

---

## 7. Developer Pain Points

- **Silent failures in non-interactive mode.** #13270 (`pi -p` prints nothing, exits 0) and #13294 (stalled stream never ends when keepalives keep the body alive) are both cases where the user gets no signal that something went wrong — the worst class of bug for scripted workflows.
- **MCP authentication fragility.** #10737 (OAuth refresh rejected → permanent failure, daily re-login) and #13285 (Streamable HTTP retries five GETs after a 405 over 31 seconds) show MCP transport and auth are still the least predictable part of the stack.
- **TUI state loss under resize/selection.** #13255 (scroll position lost on resize, with two competing fixes) and #10862 (hardware cursor lands in the wrong column during mouse selection) are recurring TUI correctness issues that directly disrupt reading and editing.
- **Editor input integrity.** #13290 (autocomplete stays stale after word/line edits, then corrupts prompt text) and #11379 (losing in-progress prompts on `Ctrl+Shift+C`) are both cases where user-typed text is damaged or lost — the highest-severity UX category.
- **Contribution gate friction.** #8643's note that a ready fix was auto-closed per the contribution gate (previously #8642) suggests the gate occasionally rejects valid work and forces re-submission, adding latency for motivated contributors.
- **Package hygiene.** #13277 (semver ReDoS bump, GHSA-rfgr-cjwv-66j6), #13265 (cross-spawn v8 ESM migration), and the stale catalogs in #13264/#13293 all point to dependency and artifact drift between releases rather than logic bugs.
- **Search/ranking quality.** #13302 (`opus55` ranks Sonnet 5.5 first) is a small but high-visibility case of fuzzy matching failing on the most natural model-name query pattern.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-18

## 1. Today's Highlights

Qwen Code shipped **v0.30.6** (bundling into **SDK TypeScript v0.1.57**), with context-usage UI improvements and a new in-app PR detail view in Web Shell supporting merge, auto-merge, and draft PR workflows. Meanwhile, CI reliability remains the dominant theme: five "Main CI failed" bot issues were active in the last 24 hours, and a new P1 bug (#21121) describes auto-compaction failing against Qwen wires. Maintainer wenshao drove a large batch of PRs across `serve`, `web-shell`, and ACP bridge, signaling heavy investment in the daemon long-run baseline and Web Shell UX.

---

## 2. Releases

**v0.30.6** (CLI) — Release workflow initially failed on `quality` and was re-run ([#21161](https://github.com/QwenLM/qwen-code/issues/21161), now closed). Highlights:
- Clicking the context-usage ring now toggles a pinned popover with **View details** and **View snapshot** actions; desktop hover still shows a preview ([#20565](https://github.com/QwenLM/qwen-code/pull/20565)).
- Settings → Context now surfaces `context.aut…` (truncated in source) configuration.

**v0.30.5** — Web Shell opens pull requests in an **in-app detail view** with changed files and CI status, plus **Merge / Auto-merge / Draft PR** support ([#20625](https://github.com/QwenLM/qwen-code/pull/20625), [#20790](https://github.com/QwenLM/qwen-code/pull/20790)).

**sdk-typescript-v0.1.57** — Bundles CLI **0.30.6** (built from source, same branch/ref as SDK). **sdk-typescript-v0.1.56** — Bundles CLI **0.30.5** / 0.30.3 lineage.

---

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** *(CLOSED, 811 comments)* — Long-running "Managed Agent gate — no test identified" CI failure issue, finally retired after two months of bot churn. Indicates an unstable managed-agent gate that consumed enormous triage bandwidth.
2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** *(OPEN, 55 comments)* — Main CI failure on the Qwen Code CI workflow; still provisional, awaiting a newer push run.
3. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** *(OPEN, 13)* — Measurement-first proposal to load-test per-Turn Session locks and narrow remaining root/tenant locks on the Managed Agent Server. A signal that concurrency scaling is now the top architectural concern.
4. **[#2596](https://github.com/QwenLM/qwen-code/issues/2596)** *(OPEN, 11)* — "Qwen CLI keeps adding `</…>` at the end" — long-lived P2 bug with verification notes; still no clean closure path.
5. **[#21163](https://github.com/QwenLM/qwen-code/issues/21163)** *(OPEN, 8)* — CI failure on `raw-px-font-size-ratchet.test.ts`; part of a ratchet-gate family that periodically breaks main.
6. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** *(OPEN, P1, 7)* — Tracking issue to move `qwen serve` out of the CLI package into `packages/serve`, with no behavior change. `qwen serve` currently imports 197 other CLI modules — a major maintainability liability.
7. **[#11361](https://github.com/QwenLM/qwen-code/issues/11361)** *(OPEN, P2, 7)* — Zed/ACP `AskUserQuestion` renders as "Raw Input" instead of a multiple-choice UI. Persistent IDE integration gap.
8. **[#17489](https://github.com/QwenLM/qwen-code/issues/17489)** *(OPEN, P2, 6)* — Windows: `.qwen/settings.json` created after startup is never hot-reloaded; bootstrap watcher ignores its own root. Practical Windows papercut.
9. **[#21190](https://github.com/QwenLM/qwen-code/issues/21190)** *(OPEN, 3)* — New flaky-test deflake ticket for `web-shell.goal.spec.ts` narrow-screen smoke; CI Failure Patrol triggered a rerun.
10. **[#21121](https://github.com/QwenLM/qwen-code/issues/21121)** *(OPEN, P1, 3)* — Auto-compaction cannot recover on Qwen wires: cache-sharing path sends `thinking_budget` against a 20,000 output cap (400), single-attempt path refuses fallback, and the 0.85 ratio trigger is unreachable on 1M windows. Two independent defects, reproduced live.

---

## 4. Key PR Progress

1. **[#20096](https://github.com/QwenLM/qwen-code/pull/20096)** — `fix(core)`: preserve ignored deliverables in isolated agent worktrees; keeps worktree/branch when the only deliverable is a Git-ignored file.
2. **[#21151](https://github.com/QwenLM/qwen-code/pull/21151)** — `fix(web-shell)`: address a11y scale review follow-ups and main ratchet, with guard/mutation evidence.
3. **[#20997](https://github.com/QwenLM/qwen-code/pull/20997)** — `feat(serve, acp-bridge, sdk, web-shell)`: harden daemon long-run baseline for TLS discovery, large-volume disk guard, storage inventory, and host resource limits — packaged daemon measurements before/after.
4. **[#20101](https://github.com/QwenLM/qwen-code/pull/20101)** — `fix(serve)`: wait for worker cleanup on workspace revoke/reload; retries report directory-removal errors instead of silently succeeding.
5. **[#20879](https://github.com/QwenLM/qwen-code/pull/20879)** — `feat(web-shell)`: folds Live Monitor into Session Overview as a List/Monitor card view switch; retires the standalone page.
6. **[#21097](https://github.com/QwenLM/qwen-code/pull/21097)** — `perf(serve)`: lazy worktree standby pool + local `hooksPath` fast path; before/after session-create timings attached.
7. **[#21110](https://github.com/QwenLM/qwen-code/pull/21110)** *(CLOSED)* — `fix(serve, core)`: harden PR watch unfinished supplement, no-checks clock, and head-moved pin.
8. **[#20266](https://github.com/QwenLM/qwen-code/pull/20266)** — `fix(core)`: preserve numeric precision when editing notebooks by tracking original JSON representations per object/key.
9. **[#21140](https://github.com/QwenLM/qwen-code/pull/21140)** — `feat(serve)`: persist and restore follow-up suggestions across session loads (desktop + mobile cold-load evidence).
10. **[#21160](https://github.com/QwenLM/qwen-code/pull/21160)** — `refactor(managed-agent)`: lock tenant guards and Session roots before creating them, eliminating upsert-inside-caller-transaction races.

Also worth noting: **[#21188](https://github.com/QwenLM/qwen-code/pull/21188)** (4-stage Watch-and-Fix progress strip), **[#21187](https://github.com/QwenLM/qwen-code/pull/21187)** (autofix-PR orchestration streamlining), **[#21073](https://github.com/QwenLM/qwen-code/pull/21073)** (maintainer PR decision console), **[#21181](https://github.com/QwenLM/qwen-code/pull/21181)** (voice DNS cache + hallucination guard), and **[#21179](https://github.com/QwenLM/qwen-code/pull/21179)** (parallelize voice WebSocket open with mic capture).

---

## 5. Hot Discussions

No GitHub Discussions data was provided in the source. This section is omitted.

---

## 6. Feature Request Trends

- **Managed Agent Server scaling & locking**: recurring proposals from `doudouOUC` (#20962, #21129, #20676) — load-testing per-Turn locks, preserving lock isolation under auto-increment primary keys, and single-transaction journal writes. This is the clearest architectural direction in the repo.
- **Package separation / large-file split**: #19476 (`qwen serve` → `packages/serve`) and #21085 (split the 58k-line `server.test.ts` into domain-scoped suites) — an explicit modularization trend.
- **IDE & protocol integration**: #4227 (upgrade ACP SDK to unlock `resumeSession` / `closeSession` / `unstable_forkSession`) and #11361 (Zed multiple-choice UI) — extending editor-side capabilities.
- **Session lifecycle/config ergonomics**: `follow-up` persistence, prompt links, session-resume behavior — Web Shell-side productization.
- **Web Shell maintainer workflows**: PR decision console, PR status freshness, Watch-and-Fix progress — moving repo workflows into the Shell.

---

## 7. Developer Pain Points

1. **CI noise dominates the tracker**: #20732, #21163, #20106, #20334, #20832 — a stream of bot-filed "Main CI failed" issues, most tagged *Provisional* and dismissed when a later push passes. This consumes significant triage attention (see #14724 at 811 comments).
2. **Flaky/nondeterministic tests**: #21190 (`web-shell.goal.spec.ts`), plus repeated raw-px ratchet failures, indicate gate-level flakiness on main.
3. **Auto-compaction breakage on Qwen wires (#21121)**: P1, reproduced live — a real product-quality problem, not just CI.
4. **Windows hot-reload gaps (#17489)**: settings created after startup never loaded, undermining a common project-setup workflow.
5. **Silent failure modes**: #19272 sandbox startup failures exit 0; #13538 side-query truncation indistinguishable from success — both erode trust in automation.
6. **Security/transport anomalies**: #21176 (injected fake `[System Instructions]` turns never persisted in client logs) and #21173 (endless authentication loop, opening a new login tab every two minutes) — ongoing authentication/transport reliability concerns.
7. **Tool visibility in headless mode (#21067)**: `tool_search`/`tool_call` report disabled tools as "not found," so the model never learns why they are missing — a debugging friction for `qwen -p` users.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*