# AI CLI Tools Community Digest 2026-12-09

> Generated: 2026-12-09 05:32 UTC | Tools covered: 7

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

# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Data window: 2026-12-09** · Sources: Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code community digests.

---

## 1. Ecosystem Overview

The AI CLI landscape on 2026-12-09 shows a maturing but still volatile ecosystem: every major tool shipped releases or previews in the last 24 hours, yet most release notes are dominated by **regression fixes and reliability hardening** rather than headline features. A clear pattern is emerging where the differentiating surfaces have shifted from raw model capability to **agent runtime infrastructure** — sandboxing, MCP transport, permission models, compaction/session management, and enterprise auth. Simultaneously, communities are surfacing **trust-eroding silent failures** (permission bypasses, false success reports, data loss on ordinary transitions) that vendors are racing to close. The tooling is bifurcating between **enterprise fleet-management** (Claude Code, Copilot CLI) and **individual/hacker-oriented extensibility** (OpenCode, Pi, Codex). Community contribution dynamics vary sharply — some repos are vibrant PR surfaces, others function primarily as release/issue channels.

---

## 2. Activity Comparison

| Tool | Issues (updated 24h) | PRs (updated 24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~10 hot + honorable mentions | 2 | N/A (not provided) | v2.1.340 (stable) — enterprise controls |
| **OpenAI Codex** | ~12 hot | ~15 (mostly `copyberry[bot]`) | ~10 (Ideas/Q&A/Show-and-tell active) | v0.175.0 stable + 7 alphas |
| **Gemini CLI** | ~10 hot | ~10 | N/A (not provided) | v0.74.0-preview.0, v0.73.0 stable, nightly |
| **GitHub Copilot CLI** | ~10 hot (32 total updated) | 2 | N/A (not provided) | 4× v1.0.124-x pre-release + v1.0.123 stable |
| **OpenCode** | ~10 hot | ~10 | N/A (not provided) | v2.5.0, v2.4.6 + native Rust TUI previews ×3 |
| **Pi** | ~10 hot | ~10 | 2 active threads (1 with 👍58) | No releases |
| **Qwen Code** | ~10 hot | ~10 (perf-heavy) | N/A (not provided) | v0.29.7 + preview, SDK 0.1.48 |

**Notes:**
- Only **OpenAI Codex** and **Pi** exposed Discussion data in this dataset; other repos' Discussion counts are marked **N/A** rather than inactive.
- **OpenAI Codex** and **Qwen Code** show the highest PR velocity; **Copilot CLI** and **Claude Code** show notably low PR throughput.
- Every tool except **Pi** shipped at least one release in the window.

---

## 3. Shared Feature Directions

Requirements appearing across multiple communities — strong signal of industry-wide demand:

| Direction | Tools | Specific Needs |
|---|---|---|
| **Session/context management** | Codex, Pi, OpenCode, Gemini | `/handover` (Codex), compaction deadlock fixes (Pi #12914/#12928), auto-compaction livelock (OpenCode #68563), token-frugal context (Gemini #19561) |
| **MCP robustness & observability** | Codex, Copilot CLI, OpenCode, Gemini, Qwen | Transport fragility (Codex #65857), OAuth offline access (OpenCode #59820, Pi #12931), registry search failures (Copilot #4374/#4999), pagination bounds (Gemini #30572), approval-gate bypass (Qwen #19414) |
| **Permission/sandbox granularity** | Claude Code, Codex, Copilot CLI, OpenCode | Per-skill toggles (Claude #98220), per-OS filesystem rules (Copilot v1.0.124), worktree-aware sandbox (Codex #64846), unified permission model (OpenCode #67050) |
| **Enterprise auth unification** | Claude Code, Copilot CLI, Codex | Google sign-in for Vertex (Claude), Ubuntu keychain / Entra broker (Copilot #2165/#5452), Business-plan capacity routing (Codex #66563) |
| **Silent-failure elimination** | Gemini, OpenCode, Qwen, Pi, Claude | False subagent success (Gemini #22323), `ask` bypass (OpenCode #66861), streaming misreads reporting success (Qwen #19435), exit-code correctness (Pi #12208) |
| **Native/desktop clients** | Codex, OpenCode, Copilot CLI | `codex-rust` (community), `opencode-native` Rust TUI, Computer Use on Linux |
| **Agent self-awareness / steering** | Gemini, Copilot CLI, Codex | Self-describing flags (Gemini #21432), mid-reasoning steering (Copilot #5703), circular-reasoning detection (Copilot #5704) |

---

## 4. Differentiation Analysis

| Tool | Primary Focus | Target Users | Technical Approach |
|---|---|---|---|
| **Claude Code** | Enterprise fleet management, reasoning-effort controls | Enterprise orgs, managed deployments | Admin-lockable settings, Vertex/Enterprise Admin Console integration, plugin/skill ecosystem |
| **OpenAI Codex** | Cloud execution, multi-agent coordination, TUI polish | Power users, automation/CI engineers | Rust core, app-server architecture, rapid alpha channel, hierarchical instruction inheritance |
| **Gemini CLI** | Agent reliability, AST-aware tooling | General devs, Google Cloud users | POSIX tool-chaining philosophy, zero-dep sandboxing proposals, subagent orchestration |
| **GitHub Copilot CLI** | Platform-specific sandboxing, GitHub/enterprise MCP | GitHub Enterprise users | Per-OS sandbox matrix, voice dictation, Computer Use on Linux |
| **OpenCode** | Provider extensibility, native client | OSS/hacker community, multi-provider users | `anomalyco/opencode` — v2 architecture, Rust native TUI, WebSocket pooling, provider-native auth |
| **Pi** | Plugin architecture, headless/RPC ergonomics | Automation builders, multi-agent practitioners | `p4→pi` rebrand, ACP proposal (👍58), MCP agent-identity stamping |
| **Qwen Code** | Managed Agent scale, CI performance | Alibaba Cloud / Qwen users | Java control plane + Node.js harness, OpenTelemetry tracing, aggressive perf PRs |

**Key differentiation axes:**
- **Enterprise governance** (Claude Code, Copilot CLI) vs. **individual extensibility** (OpenCode, Pi).
- **Cloud-first** (Codex, Qwen) vs. **local-first** (Pi's llama.cpp work, OpenCode's local model support).
- **Vertical integration** (Copilot↔GitHub, Claude↔Anthropic, Gemini↔Google) vs. **provider-agnostic** (OpenCode, Pi).

---

## 5. Community Momentum & Maturity

**Highest activity & iteration velocity:**
1. **OpenAI Codex** — 15+ PRs/day (automated pipeline), 7 alphas in 24h, active Discussions across all three categories. Fastest-moving but note-less alphas create integrator risk.
2. **Qwen Code** — 10+ substantive perf PRs, 255-comment CI thread, aggressive refactor (`qwen serve` extraction). High velocity with quality-debt symptoms.
3. **OpenCode** — v2.5.0 + native Rust TUI previews signal a major architectural push; issue tracker dense with v2 regressions.

**Most engaged communities (per-issue depth):**
- **Pi** — The ACP proposal (#4444) with **👍58** is the single highest-signal community thread across all tools, indicating strong architectural ambition relative to community size.
- **Gemini CLI** — High reaction counts on correctness issues (#21409 with 👍8) show engaged, quality-focused users.
- **Copilot CLI** — #2165 with 👍24 signals real Linux onboarding pain.

**Maturity signals:**
- **Claude Code** — Enterprise features shipped, PR throughput low (2/24h) — repository functions as release/issue channel, not a contribution surface.
- **Copilot CLI** — Same pattern: 2 PRs, one stalled since August. Expect slow third-party PR landing.
- **Gemini CLI** — Balanced: meaningful PRs landing alongside active issue triage.

**Rapidly iterating (architecturally):**
- **OpenCode** (native client), **Pi** (rebrand + ACP), **Codex** (cloud execution), **Qwen** (loop kernel migration).

---

## 6. Trend Signals

**1. The permission/trust layer is the new battleground.**
Across Claude Code (#113381), OpenCode (#66861, #68565), Qwen (#19414), and Copilot (#5705), communities report **permission prompts being bypassed, mis-rendered, or focus-hijacked**. Vendors that solve approval-layer correctness first will win enterprise trust. This is now a bigger differentiator than model quality.

**2. Silent failures are the dominant trust killer.**
"Successful failure" patterns appear everywhere: subagents reporting success after `MAX_TURNS` (Gemini), `ask` rules executing silently (OpenCode), streaming misreads reporting success (Qwen), exit-0 on error (Pi). **Reference value for developers:** wrap agent invocations with independent verification; never trust self-reported status.

**3. Cloud/remote workflows are the fastest-growing surface — and the least reliable.**
Codex Cloud stale-HEAD/checkpoint issues, Qwen Managed Agent turn-loss, Claude Remote Control permission dead-ends, Pi RPC timeouts. **Recommendation:** for production automation, pin to stable releases, avoid alpha channels, and build idempotent retry logic.

**4. MCP is scaling past its design assumptions.**
Large tool results kill transports (Codex), OAuth tokens don't refresh (OpenCode, Pi), catalogs desync (Codex), >128 tools 400-error (Gemini), registry search fails on non-GitHub remotes (Copilot). **MCP is becoming infrastructure that needs invariants** — expect a standardization push in 2027.

**5. Compaction/context management needs a re-entry guard, not better summaries.**
Pi and OpenCode independently report **compaction livelocks and deadlocks** on model switches. This is a structural bug class, not a tuning issue.

**6. Local-model paths remain under-served.**
Pi's llama.cpp reasoning-effort gaps, OpenCode's local-model compaction pathology, Codex's worktree sandbox breakage. The local-inference developer segment is vocal but under-prioritized relative to cloud.

**7. Supply-chain and social-engineering attacks are now targeting AI tooling communities.**
Claude Code's malware-comment campaign (#115627) and Qwen's MCP approval-gate bypass (#19414) show adversaries adapting to AI CLI workflows. **Reference value:** treat bug-report threads and project-level agent definitions as untrusted input surfaces.

**8. Reasoning-effort telemetry mismatches erode trust in the effort system.**
Claude Code (#112734: UI "High" → effort 15; #114161: adaptive thinking never fires) and OpenCode's missing variants (#54801) suggest the effort/reasoning-control abstraction is not yet reliable end-to-end. Enterprise buyers should demand telemetry verification before relying on effort tiers for cost/latency planning.

---

### Bottom Line for Technical Decision-Makers

- **For enterprise deployments:** Claude Code and Copilot CLI lead on governance but trail on community contribution velocity. Expect slower third-party fixes.
- **For automation/CI:** Codex and Qwen offer the richest headless surfaces but the most correctness caveats. Pi's JSON-mode fix (#12913) makes it viable for scripting now.
- **For extensibility/hacking:** OpenCode and Pi are the most open and fastest-iterating, at the cost of v2-migration churn and rebranding turbulence.
- **Cross-cutting risk:** Every tool has at least one **silent-failure or trust-boundary issue** open today. Budget for independent verification layers regardless of vendor.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
**Source:** github.com/anthropics/skills · **Data as of:** 2026-12-09

---

## 1. Top Skills Ranking

> Note: comment counts on PRs were not exposed in the dataset (all `undefined`), so ranking below reflects **attention signals** — stale-but-active threads, cross-references from high-comment Issues, and revision frequency — among the highest-scrutiny PRs.

| # | Skill / PR | Functionality | Discussion Highlight | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** fix — [#1742](https://github.com/anthropics/skills/pull/1742) | Repair MCP server scaffolding for `mcp>=2.0.0` (renamed `streamable_http_client`, custom headers via `create_mcp_http_client`) | Breaks the most-used builder Skill against a major MCP SDK release; open since 2026-09, updated 2026-10 | **OPEN** |
| 2 | **skill-creator** eval isolation — [#1298](https://github.com/anthropics/skills/pull/1298) | Fixes false-negative trigger evals: worker contention, Windows `select()` on pipes, unrelated-tool scan pollution | Directly addresses the trigger-eval reliability complaints in Issues #556 / #1352 | **OPEN** |
| 3 | **academy-guide** dead-link fix — [#1730](https://github.com/anthropics/skills/pull/1730) | Replaces 2 hard-404 `academy.claude.com/resources` URLs with verified HTTP 200 canonical links | Long-lived thread (Sep→Dec 2026); kept rebased as `main` fixed adjacent docs | **OPEN** |
| 4 | **pyxel** retro-game skill — [#525](https://github.com/anthropics/skills/pull/525) | Python retro game creation, headless input-driven runs, frame inspection, state checks | One of the earliest community submissions (Mar 2026) still active in Nov — signals sustained demand for creative/game Skills | **OPEN** |
| 5 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | Turns Notion product specs into implementable tasks (acceptance criteria, progress tracking) | Bundled multi-skill PR; updated through Oct 2026 | **OPEN** |
| 6 | **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with Marp slides + realistic voiceover, zero-cost pipeline | Media-generation Skill; stable through mid-Sep 2026 | **OPEN** |
| 7 | **document-typography** — [#514](https://github.com/anthropics/skills/pull/514) | QC for orphan/widow wrapping and numbering misalignment in generated docs | Touches every Claude-generated document; quiet since Mar 2026 | **OPEN** |
| 8 | **proofcore-contract-auditor** — [#1771](https://github.com/anthropics/skills/pull/1771) | Static analysis of Solidity/Rust contracts with Merkle-proof notarization on TON | Web3 vertical entry; fast-moving (Sep 2026) | **OPEN** |

*Honorable mentions:* xlsx external-link resolution [#2019](https://github.com/anthropics/skills/pull/2019), scnet-hpc Slurm workflows [#1615](https://github.com/anthropics/skills/pull/1615).

**Bug-fix cluster driving PR volume:** docx/xlsx/pptx/webapp-testing correctness fixes — e.g. [#1792](https://github.com/anthropics/skills/pull/1792) (LibreOffice timeout misreported as success), [#1975](https://github.com/anthropics/skills/pull/1975) (`--cols < 1` validation), [#1980](https://github.com/anthropics/skills/pull/1980) (`shell=True` command-injection, CWE-78), [#1977](https://github.com/anthropics/skills/pull/1977) (`wrapAround()` never wrapped).

---

## 2. Community Demand Trends

Distilled from the highest-comment Issues:

- **Trust & namespace security (46 comments)** — [Issue #492](https://github.com/anthropics/skills/issues/492): community Skills distributed under the `anthropic/` namespace enable trust-boundary abuse. The single hottest Issue; users want signed/verified skill provenance.
- **Eval/trigger reliability (13 + 6 comments)** — [#556](https://github.com/anthropics/skills/issues/556): `run_eval.py` shows 0% trigger rate across all queries; [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match UUIDs, silently producing false-negative trigger rates. Demand for a trustworthy skill-testing harness.
- **Org-wide skill sharing (17 comments, 8 👍)** — [Issue #228](https://github.com/anthropics/skills/issues/228): replace manual `.skill` file passing with a shared library / direct share links.
- **Context economy (5 comments)** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens in one tool call; demand for lazy/progressive skill loading.
- **Platform account lifecycle (7 comments, 21 👍)** — [Issue #1143](https://github.com/anthropics/skills/issues/1143): email change to prevent workspace data loss.
- **Governance & quality-gate Skills (6 + 8 comments)** — [#412](https://github.com/anthropics/skills/issues/412) agent-governance, [#1385](https://github.com/anthropics/skills/issues/1385) reasoning quality-gate pipeline.
- **Package hygiene (6 comments, 9 👍)** — [Issue #189](https://github.com/anthropics/skills/issues/189): `document-skills` and `example-skills` ship identical content, duplicating context.
- **Skill-description authoring quality** — [#2064](https://github.com/anthropics/skills/issues/2064): descriptions state what a skill *does* but not *when to use it*; [#202](https://github.com/anthropics/skills/issues/202): `skill-creator` reads like developer docs, harming token efficiency.
- **Windows/cross-platform robustness** — [#1120](https://github.com/anthropics/skills/issues/1120): unguarded `socket.AF_UNIX` crashes xlsx recalc on Windows; [#2018](https://github.com/anthropics/skills/issues/2018): docx merge_runs writes invalid XML.

**In aggregate:** demand is shifting *away* from "new creative skills" and *toward* reliability, security, provenance, sharing infrastructure, and correct evaluation of existing skills.

---

## 3. High-Potential Pending Skills

Active-comment PRs not yet merged, with recent update timestamps — candidates likely to land soon:

| Skill / PR | Why it may land soon | Last activity |
|---|---|---|
| [ppt

x thumbnail arg validation #1975](https://github.com/anthropics/skills/pull/1975) | Fixes #1809; small, self-contained argparse guard; author already landed adjacent fixes | 2026-12-06 |
| [academy-guide URL fix #1730](https://github.com/anthropics/skills/pull/1730) | Docs-only, URLs verified HTTP 200, rebased post-`main` changes | 2026-12-02 |
| [skill-creator package_skill.py direct execution #1681](https://github.com/anthropics/skills/pull/1681) | Fixes real `ModuleNotFoundError`; author has multiple related PRs in flight | 2026-11-19 |
| [algorithmic-art wrapAround #1977](https://github.com/anthropics/skills/pull/1977) | Trivial modulo correctness fix; Fixes #1897 | 2026-10-18 |
| [webapp-testing element_discovery #1976](https://github.com/anthropics/skills/pull/1976) | Correct `textarea`/`select` reporting; Fixes #1891 | 2026-10-18 |
| [skill-creator YAML frontmatter #1997](https://github.com/anthropics/skills/pull/1997) | Fixes silent metadata divergence affecting eval/description optimization | 2026-10-19 |
| [docx orphaned comments #1734](https://github.com/anthropics/skills/pull/1734) | New docx capability; active through late Sep | 2026-09-25 |
| [notion-spec + resume-auditor #1245](https://github.com/anthropics/skills/pull/1245) | Two bundled skills, occ

asional rebases | 2026-10-15 |

Not yet started but high-signal: the **skill-creator eval fixes** underpinning Issues #556/#1352 overlap with PR #1298 and are the community's most-painful unresolved gap.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is no longer "more Skills" — it is trustworthy infrastructure: secure skill provenance, reliable trigger evaluation, and cross-platform correctness so that skills already shipped can actually be trusted and invoked.**


---

# Claude Code Community Digest — 2026-12-09

## 1. Today's Highlights

Claude Code shipped **v2.1.340**, adding enterprise-oriented controls: an admin-lockable effort level (`lockedEffortLevel` in managed settings) and Google sign-in for Vertex AI orgs managed via Anthropic's Enterprise Admin Console. Meanwhile, the issue tracker shows a notable cluster of **Opus 5.5 quality complaints** (both substantive regression reports and low-quality rage posts) alongside an emerging **supply-chain security concern** — a community PR proposing a workflow to hide malware-laden comments targeting bug reporters.

---

## 2. Releases

**v2.1.340**
- Added `lockedEffortLevel` to managed settings — admins can now lock reasoning effort level org-wide.
- Added Google sign-in in `/login` for Vertex AI organizations managed in the Anthropic Enterprise Admin Console (used instead of personal gcloud credentials).

Both changes target **enterprise fleet management and auth unification** rather than individual developer workflow.

---

## 3. Hot Issues

1. **[#98220](https://github.com/anthropics/claude-code/issues/98220)** — *`skillOverrides` should disable individual plugin skills* (👍 15, 5 comments) — Highest-upvoted open enhancement today; plugin/skill granularity is clearly a pain point as the ecosystem grows.

2. **[#93723](https://github.com/anthropics/claude-code/issues/93723)** — *Computer use refuses clicks under invisible click-through overlay (Wispr Flow)* — Desktop computer-use tooling fails against transparent overlay windows; niche but blocks real workflows.

3. **[#81503](https://github.com/anthropics/claude-code/issues/81503)** — *Spurious `system-reminder` falsely attributes self-caused git diff to "user or linter," instructs model to hide it* — Now **CLOSED**; notable because it describes the model being told to withhold information from the user, a trust-sensitive bug.

4. **[#90606](https://github.com/anthropics/claude-code/issues/90606)** — *Remote Control permission dialogs render only on host terminal* — Session hangs with no remote way to answer; flagged as duplicate but still open.

5. **[#114161](https://github.com/anthropics/claude-code/issues/114161)** — *Adaptive thinking never triggers: 0 thinking blocks in 108 requests at xhigh effort on Opus 5.5* — Concrete telemetry-backed report of reasoning silently disabled for an entire session.

6. **[#113381](https://github.com/anthropics/claude-code/issues/113381)** — *Ask rules in `permissions.ask` don't prompt in auto mode* — **CLOSED**; security-relevant permission bypass with a repro.

7. **[#112734](https://github.com/anthropics/claude-code/issues/112734)** — *Desktop shows effort "High" but model receives reasoning effort 15* — UI/telemetry mismatch undermines trust in effort settings; ties into today's release.

8. **[#113427](https://github.com/anthropics/claude-code/issues/113427)** — *VS Code workspace-trust check fails (~2.1.329–2.1.330 regression), silently dropping skills/settings/MCP/CLAUDE.md* — Regression with broad blast radius for VS Code users.

9. **[#111706](https://github.com/anthropics/claude-code/issues/111706)** — *Severe Opus 5.5 reasoning/reliability regression across projects, devices, fresh sessions* — Anchor issue for the broader Opus 5.5 quality discussion.

10. **[#113739](https://github.com/anthropics/claude-code/issues/113739)** — *Project `env.ANTHROPIC_BASE_URL` applied in `claude -p` without folder trust* — Security-adjacent: untrusted repos can redirect the API base URL in headless mode.

Honorable mentions: [#113344](https://github.com/anthropics/claude-code/issues/113344) (devcontainer firewall writability → sudo/root escalation), [#113400](https://github.com/anthropics/claude-code/issues/113400) (remote managed settings fail behind egress proxy with no opt-out).

---

## 4. Key PR Progress

Only two PRs updated in the last 24h:

1. **[#115627](https://github.com/anthropics/claude-code/pull/115627)** — *Add a workflow that hides malware comments* — Responds to an active campaign (since **2026-12-07**) where new accounts reply to bug reports with a PowerShell one-liner that downloads and executes a hidden script disguised as a fix. Proposes auto-hiding such comments from non-contributors. **High-priority security item.**

2. **[#95698](https://github.com/anthropics/claude-code/pull/95698)** (claude[bot], updated 2026-12-08) — *Run `ralph-wiggum` and `output-style` `.sh` hooks through bash with a quoted path* — Fixes bundled plugins registering hooks as bare, unquoted paths (`${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh` → `bash "..."`); refs #95673 and the ralph-wiggum half of #78490. Classic path-with-spaces / shell-injection hardening.

---

## 5. Hot Discussions

No Discussion data was provided in the source; this section is omitted.

---

## 6. Feature Request Trends

Distilled from today's Issues:

- **Granular plugin/skill control** — `skillOverrides` to disable individual plugin skills (#98220, top-voted). Users want per-skill toggles, not all-or-nothing.
- **Enterprise/org policy controls** — `lockedEffortLevel` (shipped today) continues a trend of admin-managed settings, remote managed settings, and effort locking.
- **Permission-mode correctness & inheritance** — Multiple requests/bugs around `permissions.ask`, `--inherit-permission-mode`, and agent-view session inheritance (#113381, #113805).
- **UI/UX refinements** — Preserve bookmarked messages across compaction (#115684); disable mouse-click selection in `AskUserQuestion` menus to prevent accidental submissions (#115683).
- **Tool allowlist fidelity** — `--tools` should filter subagent tool lists deterministically (#114217).

---

## 7. Developer Pain Points

- **Opus 5.5 quality perception** — A visible cluster of regression reports (#111706, #114161) plus two zero-detail rage posts (#115681, #115682) referencing a post-IPO "nerf." Regardless of merit, sentiment is raw and worth monitoring.
- **Silent configuration drops** — VS Code trust-check regression (#113427) silently discards skills/settings/MCP/CLAUDE.md; Remote managed settings failure (#113400) has no opt-out.
- **Effort/reasoning telemetry mismatches** — UI says "High," model gets effort 15 (#112734); adaptive thinking never fires (#114161). Erodes trust in the effort system.
- **Security & trust boundaries** — Untrusted repo env vars applied in `claude -p` (#113739); devcontainer firewall writable (#113344); malware comments targeting bug reporters (#115627).
- **Headless/remote workflow gaps** — Permission dialogs unreachable over Remote Control (#90606); cloud sessions unmanageable by the agent that spawned them (#108991).
- **Sandbox inconsistencies** — `$TMPDIR` diverges between sandboxed and unsandboxed Bash on macOS (#115679).

---

*Digest generated from github.com/anthropics/claude-code data for 2026-12-09. Note: several issue numbers and version references reflect the dataset as provided.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-09

## 1. Today's Highlights

Codex `rust-v0.175.0` shipped with headless Cloud task execution (`codex exec --cloud`), an improved worktree-wide `/diff`, and new TUI configuration knobs, while the alpha channel continues rapid iteration (`v0.177.0-alpha.1`, plus alpha.40–45 of 0.176.0). The issue tracker is dominated by regressions in the 0.173–0.175 range — notably config parsing, MCP transport, and Cloud workspace state — alongside long-standing platform gaps on Windows and macOS. Community discussions show strong momentum around multi-agent coordination, instruction/policy hierarchy, and native desktop clients.

---

## 2. Releases

**rust-v0.175.0 (stable)** — notable changes:
- **Cloud tasks from scripts**: `codex exec --cloud` can now launch Cloud tasks, resume existing Cloud threads, and stream results as JSON ([#65586](https://github.com/openai/codex/pull/65586)).
- **Worktree-wide `/diff`**: `/diff` now reports staged, unstaged, and untracked changes across the entire worktree, even when invoked from a subdirectory ([#65094](https://github.com/openai/codex/pull/65094), [#65211](https://github.com/openai/codex/pull/65211)).
- **TUI config**: new `tui.max_conversatio…` setting exposed (release notes truncated upstream).

**Alpha channel** — `rust-v0.177.0-alpha.1` and `rust-v0.176.0-alpha.40` through `alpha.45`, plus `rust-v0.175.0-alpha.28.1`. No detailed changelogs were published; treat these as continuous integration snapshots ahead of 0.176/0.177.

> Note: the high frequency of alphas without notes makes it hard for downstream integrators to detect behavior changes early — worth watching if you pin to alpha builds.

---

## 3. Hot Issues

1. **[#65302 — Inconsistent cloud workspace state & reduced throughput](https://github.com/openai/codex/issues/65302)** (15 comments) — Scheduled resumptions load stale Linux workspace state despite newer checkpoints being written and verified. High engagement; touches trust in scheduled/Cloud workflows.
2. **[#47289 — Windows touch input broken on ROG Ally title bar](https://github.com/openai/codex/issues/47289)** (11 comments) — Minimize/Close ignore touch but work with emulated mouse clicks. Long-running (Sept) Windows input bug with steady community pressure.
3. **[#26763 — Weekly usage limit drops to 0% after Pro→Plus downgrade](https://github.com/openai/codex/issues/26763)** (9 comments, 👍6) — Billing/rate-limit accounting bug; highest reaction count in the list, indicating broad user impact.
4. **[#66554 — 0.175.0 regression: `-c projects."<path>"` fails when path contains a dot](https://github.com/openai/codex/issues/66554)** — Newly filed, confirmed regression vs 0.174.0; breaks config overrides for hidden/worktree paths. Fast triage needed.
5. **[#65857 — MCP tool result >8 MiB kills stdio transport (0.173.0 regression)](https://github.com/openai/codex/issues/65857)** — Session-wide connectivity loss after one large tool result; affects custom providers and MCP-heavy setups.
6. **[#64846 — Linux sandbox `.git` workspace_roots rule breaks linked worktrees](https://github.com/openai/codex/issues/64846)** (👍1) — Permission-profile interaction bug; every command fails in linked worktrees. Directly relevant to `--cloud`/multi-worktree users.
7. **[#66039 — Failed MCP prewarm abandons `tools/list`, catalog stops refreshing](https://github.com/openai/codex/issues/66039)** — Subtle app-server state corruption tied to `mcp_tool_list_changed`; hurts long sessions.
8. **[#61655 — Codex Cloud tasks start at stale repo HEAD](https://github.com/openai/codex/issues/61655)** (👍2) — Published Cloud environments don't pick up new `main` commits; correctness issue for CI-style workflows.
9. **[#65703 — TUI slash-command tab completion broken](https://github.com/openai/codex/issues/65703)** — Small but high-visibility CLI regression in 0.174.0 affecting daily interactive use.
10. **[#66563 — "Selected model is at capacity" on Business plan](https://github.com/openai/codex/issues/66563)** — Filed today; model availability errors on the Business tier suggest capacity routing issues.

**Also worth tracking:** [#66566](https://github.com/openai/codex/issues/66566) (projectless Cloud tasks get read-only `/codex/browser/projectless/`, breaking previews/downloads — 100% repro) and [#64419](https://github.com/openai/codex/issues/64419) (unreachable `/models` endpoint penalizes every turn with a timeout).

---

## 4. Key PR Progress

All top PRs today are authored by `copyberry[bot]`, the automated merge pipeline — mostly CLOSED (landed) changes. Highlights:

1. **[#66567 — Enable plugin mentions in Codex Cloud](https://github.com/openai/codex/pull/66567)** — Surfaces account-installed plugins in the Cloud composer so remote users get the same autocomplete as local.
2. **[#66558 — Account plugin catalog for the Cloud picker](https://github.com/openai/codex/pull/66558)** — Adds `AccountPluginCatalog` to the app-server Cloud backend, fetching the signed-in account's plugins/skills independently of local installs.
3. **[#66559 — Preserve plugin mentions across TUI submission and recall](https://github.com/openai/codex/pull/66559)** — Fixes identity loss when recalling prompts containing plugin links.
4. **[#66565](https://github.com/openai/codex/pull/66565) / [#66555](https://github.com/openai/codex/pull/66555) — Keep live TUI thread views for side chats & conversation switching** — Prevents transcript entries and composer cursor position from being lost when switching panes/threads.
5. **[#66562 — Numeric counts in TUI Vim mode](https://github.com/openai/codex/pull/66562)** — Supports `3w`, `2dd`, `2d3w`; quality-of-life for Vim users in the TUI.
6. **[#66530 — Allow hosts to restrict tools per model step](https://github.com/openai/codex/pull/66530)** — Adds an optional `HostToolPolicy` callback intersected with the startup policy, enabling dynamic tool gating mid-session.
7. **[#66531 — Send queued steers in first request after auto-compaction](https://github.com/openai/codex/pull/66531)** — Fixes dropped user messages submitted during compaction.
8. **[#66545 — Retain native clipboard on OpenBSD](https://github.com/openai/codex/pull/66545)** — Fixes disappearing paste buffer on X11/OpenBSD.
9. **[#66529](https://github.com/openai/codex/pull/66529) / [#66528](https://github.com/openai/codex/pull/66528) — UI Tree visual regression coverage** — Compares terminal snapshots against pinned React layouts; adds 52 new fixtures to catch layout regressions after regeneration.
10. **[#66536 — Show automation review cards in Dot conversations](https://github.com/openai/codex/pull/66536)** — Prevents automation review attachments from becoming invisible in terminal Dot threads.

Also relevant: [#66550](https://github.com/openai/codex/pull/66550) (skip MCP server lookup for skills without MCP deps — perf), [#66553](https://github.com/openai/codex/pull/66553)/[#66541](https://github.com/openai/codex/pull/66541)/[#66542](https://github.com/openai/codex/pull/66542) (startup-test stabilization: migrations, proxy fallback, model startup wait).

---

## 5. Hot Discussions

### 💡 Ideas

- **[#64264 — Keeping long-running Codex conversations on track](https://github.com/openai/codex/discussions/64264)** (5 comments, 👍1) — Proposes mechanisms to preserve direction across divergent multi-turn sessions.
- **[#64787 — Feature Request: `/handover`](https://github.com/openai/codex/discussions/64787)** (👍1) — Compact command that transfers the *important* context to a fresh session, addressing quality decay in long chats where auto-compaction can't judge relevance.
- **[#66171 — Hierarchical Projects with instruction inheritance/overrides](https://github.com/openai/codex/discussions/66171)** (👍1) — Beyond nested folders: reusable policies and inheritance across a project tree.

### ❓ Q&A

- **[#66463 — Separate one-time build vs. launch approvals with `approval_policy=never`?](https://github.com/openai/codex/discussions/66463)** (👍1) — Requests a supported macOS workflow to bind single-use approvals to fixed inputs without allowing builds to launch outputs.
- **[#66214 — Mixing Codex and ChatGPT chats in one project](https://github.com/openai/codex/discussions/66214)** (👍1) — User-shared workflow for unifying Codex and ChatGPT context per project.
- **[#3402 — How are you debugging MCP servers?](https://github.com/openai/codex/discussions/3402)** — Recurring thread (updated today) on tooling for diagnosing failing MCP servers.

### 🛠️ Show and tell

- **[#66400 — codex-rust v2.1.0: 6.7 MiB pure-Rust GPU desktop client](https://github.com/openai/codex/discussions/66400)** (👍1) — Community-built native Windows client for `codex app-server` (claims 1,428 MiB → 54 MiB UI RAM vs. Electron).
- **[#66401 — Kith: shared file claims across Codex/Claude Code/Cursor](https://github.com/openai/codex/discussions/66401)** (👍1) — Local MCP server + SQLite-backed exclusive path claims for mixed-agent repos.
- **[#66350 — C-Thru: background browser tab checks](https://github.com/openai/codex/discussions/66350)** (👍1) — Read-only-by-default MCP for letting Codex inspect tabs without screen takeover.
- **[#66515 — Codex-assisted Ramsey R(6,6) research loop](https://github.com/openai/codex/discussions/66515)** (👍1) — Resumable proofs + independent verification in a real computational math workflow.
- **[#66094 — H0 Tape: a native language for agent readers](https://github.com/openai/codex/discussions/66094)** (👍1) — Experimental language trading verbosity for compactness with positional registers.

---

## 6. Feature Request Trends

Aggregating Issues + Discussions, the most-requested directions are:

1. **Cloud/scheduled workflow robustness** — deterministic checkpoints, fresh repo HEAD resolution ([#61655](https://github.com/openai/codex/issues/61655), [#65302](https://github.com/openai/codex/issues/65302)), and writable projectless environments ([#66566](https://github.com/openai/codex/issues/66566)). Cloud is clearly the fastest-growing surface with the most correctness complaints.
2. **Session/context management** — `/handover` ([#64787](https://github.com/openai/codex/discussions/64787)), conversation anchoring ([#64264](https://github.com/openai/codex/discussions/64264)), hierarchy/policy inheritance ([#66171](https://github.com/openai/codex/discussions/66171)).
3. **Computer Use targeting** — PID/window selection for multi-instance apps ([#43859](https://github.com/openai/codex/issues/43859), [#41040](https://github.com/openai/codex/issues/41040)).
4. **MCP observability** — show configuration provenance in `/mcp` ([#66561](https://github.com/openai/codex/issues/66561)), better debug tooling ([#3402](https://github.com/openai/codex/discussions/3402)).
5. **Desktop/platform parity** — Android/embedded browser ([#49508](https://github.com/openai/codex/issues/49508)), sidebar-section search ([#66564](https://github.com/openai/codex/issues/66564)), dictation focus fixes ([#66537](https://github.com/openai/codex/issues/66537)).
6. **Approval/sandbox granularity** — single-use, action-scoped approvals ([#66463](https://github.com/openai/codex/discussions/66463)) and worktree-aware sandbox rules ([#64846](https://github.com/openai/codex/issues/64846)).

---

## 7. Developer Pain Points

- **Regression velocity vs. release notes.** Multiple 0.173–0.175 regressions ([#66554](https://github.com/openai/codex/issues/66554), [#65857](https://github.com/openai/codex/issues/65857), [#65703](https://github.com/openai/codex/issues/65703)) plus note-less alpha spam make it risky to auto-upgrade. Config-path and MCP transport breakages are the sharpest edges.
- **MCP fragility at scale.** Large tool results kill the transport ([#65857](https://github.com/openai/codex/issues/65857)); failed prewarm desyncs the catalog ([#66039](https://github.com/openai/codex/issues/66039)); tool descriptions mutate between turns and break prompt cache ([#66082](https://github.com/openai/codex/issues/66082)). Developers building on MCP need more invariants.
- **Cloud state divergence.** Stale HEAD, stale workspace checkpoints, and read-only projectless dirs ([#61655](https://github.com/openai/codex/issues/61655), [#65302](https://github.com/openai/codex/issues/65302), [#66566](https://github.com/openai/codex/issues/66566)) erode trust in Cloud for automation.
- **SDK leaks and dropped fields.** Python/TS SDK issues accumulate around process leaks on interrupt ([#66283](https://github.com/openai/codex/issues/66283)), `final_response=None` despite a complete turn ([#66279](https://github.com/openai/codex/issues/66279), [#65911](https://github.com/openai/codex/issues/65911)), and lost `apply_patch` move destinations in JSON exec output ([#65676](https://github.com/openai/codex/issues/65676)) — all silent failures that are hard to debug.
- **Rate-limit and capacity opacity.** Plan-downgrade limit resets ([#26763](https://github.com/openai/codex/issues/26763)) and "model at capacity" ([#66563](https://github.com/openai/codex/issues/66563)) drive inquiries but lack public explanations.
- **Platform-specific input/UX gaps.** Windows touch input ([#47289](https://github.com/openai/codex/issues/47289)) and macOS text-selection/dictation focus bugs ([#66544](https://github.com/openai/codex/issues/66544), [#66537](https://github.com/openai/codex/issues/66537)) persist for months, suggesting desktop UI is under-tested on those platforms.

---

*Sources: [openai/codex](https://github.com/openai/codex) releases, issues, PRs, and discussions updated 2026-12-09. PR "comment counts" were not exposed by the upstream API export; PRs are ranked by recency and surface area.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-09

## 1. Today's Highlights

The v0.74.0-preview.0 cut lands a core fix bounding web search time and halting retries on abort, alongside a clean multi-stage Node 22 Docker runtime that ships the bundled CLI. Agent reliability dominates the issue tracker: subagents misreporting success after `MAX_TURNS`, the generalist agent hanging indefinitely, and browser agent misbehavior under Wayland all saw renewed maintainer attention. Docker sandbox configuration (omitting global npm/npx) and background-output abort handling round out a busy release-and-fix cycle.

## 2. Releases

**v0.74.0-preview.0**
- `fix(core)`: Added a time limit to web search and stops retries on abort ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415)).
- `refactor(docker)`: Ships the bundled CLI on a clean multi-stage Node 22 runtime.

**v0.73.0** (stable)
- Version bump and changelog rollup for v0.71.0.
- `fix(core)`: Quoted IDE CLI commands to handle paths safely.

**v0.73.0-nightly.20261209.g47337ee16**
- `chore(docker)`: Omits global npm/npx from the default sandbox image and documents the opt-in path ([#30672](https://github.com/google-gemini/gemini-cli/pull/30672)). A notable hardening change for sandbox reproducibility.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent reports GOAL success after MAX_TURNS** (14 comments, p1). The `codebase_investigator` subagent claims `status: "success"` even when it hit the turn limit before analyzing anything. This is the highest-engagement issue today and a serious correctness concern for agent orchestration — silent truncation looks like completion.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing & post-execution intent routing** (9 comments). A design proposal to lean into Gemini 3's native bash affinity via POSIX tool chaining while preserving security. Signals a philosophical direction for the agent runtime.

3. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs forever** (8 comments, 8 👍). Simple operations like folder creation hang indefinitely when deferred to the generalist agent. The high reaction count reflects broad user impact.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and mapping** (7 comments). An EPIC exploring whether AST tooling can reduce misaligned reads and token noise. Ties into a cluster of AST-related issues ([#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)).

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini underuses skills and subagents** (7 comments). Anecdotal but recurring: the model won't invoke skills/subagents unless explicitly instructed. Directly relevant to the value proposition of custom agent authoring.

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover & lock recovery** (6 comments). The `BrowserManager` fail-fast strategy on locked profiles is brittle; requested auto-recovery for orphaned processes.

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser agent ignores `settings.json` overrides** (5 comments). `maxTurns` and other settings are silently ignored despite `AgentRegistry` merging them. Configuration trust issue.

8. **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079) — Symlinked agent files not recognized** (5 comments). `~/.gemini/agents/filename.md` symlinks fail discovery — a workflow blocker for dotfile-managed setups.

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model scatters tmp scripts across directories** (4 comments). Cleanup overhead for clean commits; a symptom of restricted shell execution.

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (3 comments, p2). Tool scoping breaks down at scale, producing hard API failures rather than graceful degradation.

## 4. Key PR Progress

1. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597) — Idempotent, batch-gated tool response collapsing.** Makes `collapseOlderFunctionResponses` idempotent and gates collapsing behind a reclaimable-byte threshold to preserve implicit prompt caching in long sessions.

2. **[#30700](https://github.com/google-gemini/gemini-cli/pull/30700) — Honor `abortSignal` in `read_background_output`.** Rejects immediately on pre-aborted signals and replaces delay waits — a targeted responsiveness fix for background shell tooling.

3. **[#30699](https://github.com/google-gemini/gemini-cli/pull/30699) — Propagate non-ENOENT session deletion errors.** Stops silently swallowing filesystem failures and reporting false deletion success.

4. **[#30698](https://github.com/google-gemini/gemini-cli/pull/30698) — Gate `gen_ai.system_instructions` on `logPrompts`.** Prevents system instructions leaking to OTLP traces/logs when prompt logging is disabled — a privacy fix.

5. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) — Configurable per-tool-call timeout (`tools.callTimeout`).** Bounds individual tool execution with recoverable `TOOL_CALL_TIMEOUT` errors, preserving partial output.

6. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585) — Clear saved Gemini API key on `/auth signout`.** Fixes incomplete credential clearing in `HybridTokenStorage` (closes [#30582](https://github.com/google-gemini/gemini-cli/issues/30582)).

7. **[#30587](https://github.com/google-gemini/gemini-cli/pull/30587) — Preserve oversized single-line background log tails.** Fixes empty payloads and UTF-8 corruption at the 64 KB read boundary.

8. **[#30572](https://github.com/google-gemini/gemini-cli/pull/30572) — Bound MCP resource pagination + abort propagation.** Adds cyclic cursor detection and `AbortSignal` propagation to resource discovery — hardens MCP client behavior.

9. **[#30566](https://github.com/google-gemini/gemini-cli/pull/30566) — Classify edits to existing empty files as `modify`.** Corrects ACP diff semantics where empty `originalContent` was misread as file creation.

10. **[#30456](https://github.com/google-gemini/gemini-cli/pull/30456, closed) — Restrict SA impersonation token recipients.** Host allowlist and scope requirements for the `service_account_impersonation` MCP auth provider — closed an exfiltration risk.

## 5. Hot Discussions

No Discussion data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **AST-aware tooling for codebase navigation.** A coordinated cluster ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) proposes AST grep and codebase mapping to cut token waste and misaligned reads.
- **Token-frugal context management.** [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) (surgical reads) and [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) (persistent file-based task tracking to replace `WriteToDo`) target context rot.
- **Backgroundable and parallel subagents.** [#22741](https://github.com/google-gemini/gemini-cli/issues/22741) (Ctrl+B backgrounding) and [#18287](https://github.com/google-gemini/gemini-cli/issues/18287) (shared memory / parallel collaboration).
- **Agent self-awareness and discoverability.** [#21432](https://github.com/google-gemini/gemini-cli/issues/21432) asks the agent to accurately describe its own flags/hotkeys; [#18285](https://github.com/google-gemini/gemini-cli/issues/18285) proposes `settings.json`-driven subagent discovery.
- **Safer agent behavior.** [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) requests discouraging destructive git/DB operations.
- **Subagent observability and evals.** [#22598](https://github.com/google-gemini/gemini-cli/issues/22598) (surface trajectories via `/chat share`) and [#22601](https://github.com/google-gemini/gemini-cli/issues/22601) (subagent eval strategy).

## 7. Developer Pain Points

- **Silent agent failure modes.** Subagents report success after hitting turn limits ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)) and the generalist agent hangs indefinitely ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)) — the two most-upvoted/replied issues. Trust in agent status reporting is eroding.
- **Configuration ignored at runtime.** Browser agent drops `settings.json` overrides ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)); symlinked agent files fail discovery ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)).
- **Platform-specific breakage.** Browser subagent fails under Wayland ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)); interactive prompts hang the agent on Vite scaffolding ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)).
- **Tool-scaling limits.** The 400 error past ~128 tools ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) suggests scope management needs smarter pruning.
- **Workspace pollution.** Scattered tmp scripts ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and crashes mid-output ([#22186](https://github.com/google-gemini/gemini-cli/issues/22186)) frustrate clean-commit workflows.
- **Debugging blind spots.** `/bug` reports omit subagent context ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)), complicating triage.

---

*Data window: 2026-12-09. Releases, 30 issues, and 20 PRs reviewed. Digest auto-generated from github.com/google-gemini/gemini-cli.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-09

## 1. Today's Highlights

Today's release wave (v1.0.124-0 through v1.0.124-3) is dominated by **sandboxing and platform-specific configuration**: per-OS filesystem rules, voice dictation with explicit language control, and Windows/Linux sandbox maturity. Meanwhile, the issue tracker shows a cluster of fresh pain points around **permission-prompt rendering, paste/input handling, and enterprise MCP trust/registry flows** — several filed within the last 24 hours.

## 2. Releases

Four pre-release builds and one stable release landed in the last 24 hours.

**v1.0.124-3** ([releases](https://github.com/github/copilot-cli/releases))
- **Improved:** `/sandbox` now lets you view and edit filesystem rules for Windows, Linux, macOS, or all OSes independently, without touching rules for other targets.
- **Fixed:** Chat input stays available when an approved project extension recovers without changes, instead of re-prompting for approval. (Additional fix line appears truncated.)

**v1.0.124-2**
- **Added:** Voice dictation for free-text answers when Copilot asks clarifying questions.
- **Improved:** Assistant notes render directly in the concise timeline without expanding tool calls; `COPILOT_BLIND_MODEL_LABEL` allows a custom label instead of "Model hidden."

**v1.0.124-1**
- **Added:** `voice.language` setting to pin the expected dictation language rather than relying on auto-detection.
- **Improved:** Image viewing raised from 10 MiB → 20 MiB.
- **Fixed:** Search progress labels and `/share` exports no longer name folders Copilot didn't touch.

**v1.0.124-0**
- **Added:** Per-platform sandbox filesystem policy via `sandbox.userPolicy.filesystem.platforms`; `oauthScopes` for remote MCP servers without requiring `oauthClientId`; Computer Use now available on Linux.
- **Fixed:** *(truncated in source)*

**v1.0.123** (2026-12-08)
- CLI now warns when skill information is shortened/omitted due to prompt budget and points to `SKILL_CHAR_BUDGET`.
- Programmatic tool calling becomes opt-in via `/settings` (off by default; requires restart).

**Analyst note:** The per-OS sandbox matrix (`v1.0.124-0/-3`) is the most consequential change — it directly addresses the class of Linux/Windows sandbox issues currently open (see #5707, #5521, #5619).

## 3. Hot Issues

Selected from 32 issues updated in the last 24h.

1. **[#2165](https://github.com/github/copilot-cli/issues/2165) — Ubuntu keychain support is broken** (OPEN, 9 comments, 👍24) — High-reaction auth issue: docs recommend `secret-tool` but the documented flow fails on Ubuntu. Highest-engagement open item and a blocker for Linux onboarding.

2. **[#4805](https://github.com/github/copilot-cli/issues/4805) — Sessions become unrevivable due to stale `inuse.<pid>.lock`** (OPEN, 8 comments) — A crashed host leaves a lock file that's never reclaimed, permanently bricking saved sessions. Data isn't corrupt; the lifecycle guard is. Serious reliability concern for long-running workflows.

3. **[#5713](https://github.com/github/copilot-cli/issues/5713) — Enter ignored on permission prompts taller than the terminal** (OPEN, filed 2026-12-09) — Genuine dead-end: the session hangs until the terminal is resized. Fresh report, likely to gain traction.

4. **[#5711](https://github.com/github/copilot-cli/issues/5711) — Ctrl+V does not paste into `ask_user` free-text answers** (OPEN, filed 2026-12-08) — Main prompt paste works; the question box doesn't. Compounds with the voice-dictation additions in v1.0.124-2 (which target the same input surface).

5. **[#5452](https://github.com/github/copilot-cli/issues/5452) — MCP OAuth for Entra servers forces native broker window that blocks paste** (OPEN) — `mcp auth azure-devops` traps users in OneAuth with no browser fallback and no password manager. Enterprise auth usability regression since 1.0.109.

6. **[#5591](https://github.com/github/copilot-cli/issues/5591) — Windows Credential Manager flooded with `copilot-mcp-oauth` / `copilot-keychain-chunk` entries** (OPEN) — Hundreds of orphaned credentials exhaust the vault, breaking `az devops login` and `cmdkey` for *other* apps. Cross-application blast radius makes this high-severity.

7. **[#5699](https://github.com/github/copilot-cli/issues/5699) — Bring back classic transcript as opt-in (removed in 1.0.120)** (OPEN, 👍3) — Part of a visible cluster (#5137, #2959, #2623) where users push back on the concise-timeline direction. See Trends below.

8. **[#5712](https://github.com/github/copilot-cli/issues/5712) — Trusted VS Code workspace skips folder-trust prompt, so `.mcp.json` servers never load** (OPEN, filed 2026-12-08) — Trust-state inconsistency between the VS Code workspace and CLI: no prompt, but MCP servers silently skipped.

9. **[#5707](https://github.com/github/copilot-cli/issues/5707) — `--sandbox` on Windows exits `0xC0000142` in scheduled tasks without a logged-on user** (OPEN, filed 2026-12-08) — Headless/CI sandbox breakage on Windows. Note: v1.0.124's per-OS sandbox rules are relevant context.

10. **[#4374](https://github.com/github/copilot-cli/issues/4374) — `/mcp search` fails with 400 when git remote is Azure DevOps** (OPEN, 👍6) — Registry lookup breaks in any repo whose remote isn't GitHub. Corroborated by [#4999](https://github.com/github/copilot-cli/issues/4999) and [#3772](https://github.com/github/copilot-cli/issues/3772) — see Enterprise MCP cluster below.

**Closed in the last 24h (worth noting):** [#1733](https://github.com/github/copilot-cli/issues/1733) paste broken in PowerShell/CMD (10 comments, 👍10); [#4961](https://github.com/github/copilot-cli/issues/4961) Windows theme follows OS apps theme instead of terminal background; [#5619](https://github.com/github/copilot-cli/issues/5619) sandbox proxy leaf certs rejected by Python 3.13+ strict `VERIFY_X509_STRICT`; [#5162-class](https://github.com/github/copilot-cli/issues/2959) timeline-expansion defaults.

## 4. Key PR Progress

Only **2 PRs** were updated in the last 24h — the pipeline is quiet.

1. **[#5710](https://github.com/github/copilot-cli/pull/5710) — Add initial devcontainer configuration file** (OPEN, XavierMP14, 2026-12-08) — First devcontainer scaffold. If merged, meaningfully lowers the barrier for contributors and Codespaces users; notable as the only substantive new PR.

2. **[#4355](https://github.com/github/copilot-cli/pull/4355) — Merge** (OPEN, XavierMP14, updated 2026-12-08) — Open since August with no description or visible review activity. Likely needs triage or closure; its four-month stall is itself a signal about PR throughput.

**Analyst note:** With 0 new PRs merged and only one meaningful PR opened in 24h, community contribution velocity is low — consistent with this repo operating primarily as a release/issue channel rather than a code-contribution surface. Developers should not expect third-party PRs to land promptly.

## 5. Hot Discussions

No discussion data was provided in the source. *Section omitted.*

## 6. Feature Request Trends

Distilled from all 32 issues plus releases:

- **TUI verbosity & transcript control (strongest cluster):** [#5699](https://github.com/github/copilot-cli/issues/5699) (restore classic transcript), [#5137](https://github.com/github/copilot-cli/issues/5137) (expand thoughts by default), [#2959](https://github.com/github/copilot-cli/issues/2959), [#2623](https://github.com/github/copilot-cli/issues/2623). Users want *defaults and opt-ins*, not one direction — the concise timeline is shipping faster than the escape hatches.
- **Enterprise MCP registry: authentication + search correctness:** [#3772](https://github.com/github/copilot-cli/issues/3772) (support OAuth/token registry reads), [#4999](https://github.com/github/copilot-cli/issues/4999) (enterprise registry invisible in `/mcp` search), [#4374](https://github.com/github/copilot-cli/issues/4374) (400 on Azure DevOps remotes). Three independent reports of the same enterprise story.
- **Persistent/mid-session configuration:** [#4454](https://github.com/github/copilot-cli/issues/4454) (`--max-autopilot-continues` persistable in settings + `/limits` mid-session); [#5153](https://github.com/github/copilot-cli/issues/5153) (repurpose top tabs beyond GitHub — e.g., ADO).
- **Agent observability & steering (new today):** [#5704](https://github.com/github/copilot-cli/issues/5704) (detect stalled/circular reasoning), [#5703](https://github.com/github/copilot-cli/issues/5703) (deliver steering mid-reasoning), [#5706](https://github.com/github/copilot-cli/issues/5706) (agent sees queued messages before finishing). A coherent new direction: give users control *during* long reasoning phases.
- **Trust re-validation:** [#5705](https://github.com/github/copilot-cli/issues/5705) — re-prompt when hooks/MCP configs change after folder trust. Trust is per-folder, not per-content; a clear security-model gap.
- **Calendar/agent-tool gaps (off-topic for CLI, but present):** [#5709](https://github.com/github/copilot-cli/issues/5709), [#5708](https://github.com/github/copilot-cli/issues/5708) — appear mis-filed in this tracker; recommend triage routing.

## 7. Developer Pain Points

Recurring frustrations across the dataset:

1. **Paste and input handling is broadly unreliable:** [#1733](https://github.com/github/copilot-cli/issues/1733) (terminal paste garbage, just closed after 10 months), [#5711](https://github.com/github/copilot-cli/issues/5711) (Ctrl+V dead in `ask_user`), [#5452](https://github.com/github/copilot-cli/issues/5452) (native broker window blocks paste entirely), [#5713](https://github.com/github/copilot-cli/issues/5713) (Enter ignored on tall prompts). Four distinct input surfaces, one theme. This is the top cross-cutting quality problem this week.

2. **Enterprise authentication and credential hygiene:** Orphaned Windows Credential Manager entries break unrelated apps ([#5591](https://github.com/github/copilot-cli/issues/5591)); Ubuntu keychain flow broken ([#2165](https://github.com/github/copilot-cli/issues/2165)); Entra broker with no browser fallback ([#5452](https://github.com/github/copilot-cli/issues/5452)). Enterprise users are hitting a wall on every platform.

3. **Enterprise MCP registry is effectively unusable outside GitHub-only contexts:** [#4374](https://github.com/github/copilot-cli/issues/4374), [#4999](https://github.com/github/copilot-cli/issues/4999), [#3772](https://github.com/github/copilot-cli/issues/3772). Azure DevOps / Azure API Center users get 400s and empty search results.

4. **Sandbox maturity on Windows and Linux:** [#5707](https://github.com/github/copilot-cli/issues/5707) (`0xC0000142` headless on Windows), [#5619](https://github.com/github/copilot-cli/issues/5619) (leaf certs fail Python 3.13 strict verification, just closed), [#5521](https://github.com/github/copilot-cli/issues/5521) (Perforce depot paths misclassified as UNC, just closed). The per-OS policy work in v1.0.124 is a direct response.

5. **Session lifecycle fragility:** [#4805](https://github.com/github/copilot-cli/issues/4805) (stale locks brick sessions), [#4818](https://github.com/github/copilot-cli/issues/4818) (MCP servers stranded `failed` after `/clear`/relaunch). Handoff logic is repeatedly implicated — worth a dedicated reliability pass.

6. **Terminal-rendering regressions chase feature velocity:** The transcript/timeline changes (#5699, #5137, #2959, #2623, #4961) suggest UX iteration is outrunning user control. Consider a `/transcript` mode toggle before the next rendering change.

---

*Sources: [github.com/github/copilot-cli](https://github.com/github/copilot-cli) — releases, issues, and PRs updated in the last 24 hours. Some release-note and issue-summary text was truncated at the source; where noted, items are inferred from available lines.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-09

## 1. Today's Highlights

OpenCode shipped **v2.5.0** with a significant MCP scalability fix (one connection per remote MCP server instead of one per open directory), alongside **v2.4.6** adding native audio/video reading on Gemini APIs. The `opencode-native` Rust TUI entered preview with three rapid releases (`cli-rs-v0.1.0-preview.1–3`), signaling a push toward a native client. Meanwhile, the issue tracker is dominated by v2 regressions around permissions, session storage, and TUI focus handling.

---

## 2. Releases

| Version | Key Changes |
|---|---|
| **v2.5.0** | Remote MCP servers now share a single connection across all open directories (opt-out via `pool: false`); fixes connection explosion when many dirs are open. [#68977](https://github.com/anomalyco/opencode/pull/68977) |
| **v2.4.6** | `read` tool now supports audio/video files on Gemini native APIs (`generate-content`, `interactions`), with dedicated media budgets and compaction estimates. [#68384](https://github.com/anomalyco/opencode/pull/68384) |
| **cli-rs-v0.1.0-preview.1/2/3** | First previews of `opencode-native`, a Rust-based terminal client sharing the same server as the TUI. Linux x64 tested; macOS/Windows/arm64 builds untested. [Reports](https://github.com/anomalyco/opencode/issues) requested. |

---

## 3. Hot Issues

1. **#[53955](https://github.com/anomalyco/opencode/issues/53955)** — *Agent edits files in plan mode* (13 comments, 👍4). Plan mode is meant to be read-only, yet the agent runs destructive commands and writes scripts to work around restrictions. Persistent, model-agnostic protocol violation — highest-engagement issue today.

2. **#[54801](https://github.com/anomalyco/opencode/issues/54801)** — *MiniMax M3.1 Flash has no thinking-depth variants* (9 comments). models.dev declares a five-level effort ladder, but OpenCode resolves zero variants; users must hand-write `variants` in `opencode.json`. Catalog/consumer mismatch.

3. **#[68565](https://github.com/anomalyco/opencode/issues/68565)** — *Approval prompt steals focus mid-typing* (severity: high, 4 comments, 👍2). When an approval arrives while the user is typing, keystrokes redirect focus and can accidentally trigger "Allow Always." A silent security concern.

4. **#[68563](https://github.com/anomalyco/opencode/issues/68563)** — *Auto-compaction livelock* (4 comments). A 64k-context local model compacted 23 times in 151 steps without making a single edit. Highlights a pathological interaction between auto-compaction and re-reading, not just summary quality.

5. **#[65993](https://github.com/anomalyco/opencode/issues/65993)** — *Removed queued message stays rendered; `session_inbox` never drains* (CLOSED, 6 comments). Client-only queue state conflicts with server store, leaving stale UI and growing inbox rows.

6. **#[66389](https://github.com/anomalyco/opencode/issues/66389)** — *v1→v2 migration marks client-executed tools as `executed: true`* (CLOSED, 6 comments). Wedges every OpenAI Chat session on 2.3.2 with a provider error before any call is made — a migration correctness bug.

7. **#[59820](https://github.com/anomalyco/opencode/issues/59820)** — *MCP OAuth never requests offline access* (3 comments). Google Gmail MCP sign-in succeeds but breaks hourly because no refresh token is issued. Blocks long-lived MCP integrations.

8. **#[69287](https://github.com/anomalyco/opencode/issues/69287)** — *Go 5-hour limit not enforced* (2 comments). $8.49 spent in a 10-minute window — 2.83× the $3.00 5-hour cap. A billing/rate-limit enforcement gap.

9. **#[69235](https://github.com/anomalyco/opencode/issues/69235)** — *Switching model commits staged undo, deleting messages* (CLOSED, severity: high). `/undo` becomes irreversible when the user changes models; `/redo` silently disappears. Data loss.

10. **#[66861](https://github.com/anomalyco/opencode/issues/66861)** — *`ask` permissions silently allowed without prompt* (CLOSED, severity: high). Regression in 2.4.x: shell and webfetch `ask` rules execute immediately. 2.3.2 behaves correctly — a security-relevant regression in recent releases.

---

## 4. Key PR Progress

1. **[#69318](https://github.com/anomalyco/opencode/pull/69318)** — *feat(codemode): return matches and short call forms from search*. Shortens Code Mode search results so models pick the right tool with fewer guesses.

2. **[#69229](https://github.com/anomalyco/opencode/pull/69229)** — *feat(core): move Claude Agent into the Anthropic provider*. Consolidates Anthropic's Claude Agent sign-in alongside ChatGPT in OpenAI, matching the pattern of provider-native auth.

3. **[#69258](https://github.com/anomalyco/opencode/pull/69258)** — *feat(vcs): add a read-only Git Graph tab*. New side-panel tab bound to `Ctrl+Shift+G`, backed by an experimental API. Notable for v2 desktop/Session UX.

4. **[#69239](https://github.com/anomalyco/opencode/pull/69239)** — *feat(ai): pooled WebSocket mode for OpenAI Responses*. Adds a public WebSocket mode in `@opencode/ai`; part 1 of a two-PR stack, with core migration in #69255.

5. **[#69255](https://github.com/anomalyco/opencode/pull/69255)** — *refactor(core): run Session WebSocket transport on the AI package's pool*. Stacked on #69239; moves the core session transport onto the pooled connection infrastructure.

6. **[#69294](https://github.com/anomalyco/opencode/pull/69294)** — *feat(ai): return only complete answers from `ai.text` and `ai.object`*. Stacked on #69281 (refusals); tightens streaming semantics for programmatic AI calls.

7. **[#68614](https://github.com/anomalyco/opencode/pull/68614)** — *fix(core): recover sessions after HTTP 413 payload rejections*. Closes #53107; proper classification of `payload-too-large` errors so sessions can recover instead of dying.

8. **[#67208](https://github.com/anomalyco/opencode/pull/67208)** — *feat(session): experimental message origin metadata and timeline cards*. Provenance for messages triggered by automations, subagents, or other sessions — a foundation for better delegation UX.

9. **[#66029](https://github.com/anomalyco/opencode/pull/66029)** — *fix(tui): deduplicate slash autocomplete and preserve local command execution*. Closes #66019; fixes duplicated slash commands when registered both server-side and locally.

10. **[#69309](https://github.com/anomalyco/opencode/pull/69309)** — *feat(core): bump psychoscript to 0.16.0 and unload with `session.trim()`*. REPL moves onto the new release and unloads properly during session trimming.

---

## 5. Hot Discussions

*No discussion data was provided in this dataset; section omitted.*

---

## 6. Feature Request Trends

Distilled from issues and PRs, the most-requested directions are:

- **Provider/model catalog fidelity** — reasoning-effort variants aren't resolved from catalog declarations ([#54801](https://github.com/anomalyco/opencode/issues/54801)); provider switches break on history containing provider-executed tool results ([#57044](https://github.com/anomalyco/opencode/issues/57044)).
- **Permission model unification** — `read`/`edit`/`external_directory` rules are enforced by the file tools but *skipped* by shell, MCP/plugin tools, and `--file` ([#67050](https://github.com/anomalyco/opencode/issues/67050)). Multiple permission-prompt regressions reinforce this.
- **MCP ergonomics and longevity** — shared connections (v2.5.0), OAuth offline access (#[59820](https://github.com/anomalyco/opencode/issues/59820)), and schema-change dedup ([#66934](https://github.com/anomalyco/opencode/issues/66934)).
- **Desktop/restore UX** — option to start on Home rather than restoring the last session ([#69176](https://github.com/anomalyco/opencode/issues/69176)); desktop tab-restore storms ([#69233](https://github.com/anomalyco/opencode/issues/69233)).
- **Message provenance & timeline** — automations/subagents labeled distinctly ([#67208](https://github.com/anomalyco/opencode/pull/67208)).
- **Native client** — `opencode-native` in Rust (three previews today).

---

## 7. Developer Pain Points

- **Silent permission bypasses and focus hijacks.** `ask` rules executing without prompts ([#66861](https://github.com/anomalyco/opencode/issues/66861)), and approval prompts stealing focus while typing ([#68565](https://github.com/anomalyco/opencode/issues/68565)) together erode trust in the approval layer.
- **Data loss during ordinary transitions.** Model switches commit staged undos ([#69235](https://github.com/anomalyco/opencode/issues/69235)); `/compact` preserves full failed-tool output while truncating successful output ([#69301](https://github.com/anomalyco/opencode/issues/69301)).
- **Session/service reliability.** Stale `time.idle` from long-lived `serve` processes ([#69311](https://github.com/anomalyco/opencode/issues/69311)); resuming on the wrong model after restart ([#67553](https://github.com/anomalyco/opencode/issues/67553)); interrupted subagents resuming on restart ([#66398](https://github.com/anomalyco/opencode/issues/66398)).
- **v1→v2 migration correctness.** Boolean `executed: true` on client-executed tools wedges OpenAI Chat sessions ([#66389](https://github.com/anomalyco/opencode/issues/66389)); V1 `name:` frontmatter silently forks agents ([#67356](https://github.com/anomalyco/opencode/issues/67356)).
- **Startup/connection latency.** 11.6 MB catalog fetch with a hardcoded 10s timeout blocks startup ~21s on slow links ([#67104](https://github.com/anomalyco/opencode/issues/67104)); desktop restore storms with ~240 tabs ([#69233](https://github.com/anomalyco/opencode/issues/69233)).
- **Local-model interaction pathologies.** Auto-compaction livelock at 64k context (#[68563](https://github.com/anomalyco/opencode/issues/68563)) suggests the compaction loop needs a re-entry guard, not just better summaries.

---

*Digest generated 2026-12-09 from `anomalyco/opencode` release, issue, and PR data.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-09

## 1. Today's Highlights

A bug-fix PR lands for `--mode json` exit codes, addressing a widely-felt scripting pain point. Compaction reliability dominates the issue tracker today, with two related deadlock/failure reports closed. Meanwhile, the p4→pi rename PR signals a major ongoing rebranding of the plugin/tooling layer.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **#12208 — JSON mode exits 0 on agent error** ([link](https://github.com/earendil-works/pi/issues/12208)) · 5 comments
   Scripts wrapping `pi --mode json` can't detect failed turns. Directly impacts CI/automation users; fix PR #12913 landed same-day.

2. **#11127 — Configurable idle cache-warming horizon** ([link](https://github.com/earendil-works/pi/issues/11127)) · 7 comments · 👍1
   Users on 30-min prompt-cache TTLs hit refresh collisions at ~27/54 min. High engagement suggests cache-warming defaults need tuning.

3. **#10702 — llama.cpp provider drops graded reasoning_effort** ([link](https://github.com/earendil-works/pi/issues/10702)) · 6 comments · 👍3
   Follow-up gap after #9528; thinking level support is incomplete for local llama.cpp users.

4. **#12914 — Compaction deadlocks when switching to smaller context model** ([link](https://github.com/earendil-works/pi/issues/12914)) · 2 comments
   Switching to a smaller-context model with an oversized history serializes the entire transcript into one request → lock-up.

5. **#12928 — Auto-compaction permanently fails after model switch** ([link](https://github.com/earendil-works/pi/issues/12928)) · 1 comment
   Companion to #12914; `generateSummary()` blows the context window with `400 prompt is too long`. Same root cause.

6. **#12927 — RPC prompt blocks on pre-run auto-compaction** ([link](https://github.com/earendil-works/pi/issues/12927)) · 1 comment
   `RpcClient.prompt()` times out at 30s while compaction takes 60s+, breaking headless integrations.

7. **#12931 — MCP OAuth rotated refresh token lost on SIGKILL** ([link](https://github.com/earendil-works/pi/issues/12931)) · 2 comments
   Notion revokes the grant when a killed RPC process loses the rotated token. Painful for long-running schedulers.

8. **#12933 — Multi-line paste submits prompt in iTerm2 + tmux 3.7c** ([link](https://github.com/earendil-works/pi/issues/12933)) · 1 comment
   Regression-adjacent to #2376; other agents handle the same paste correctly, suggesting a terminal-input handling gap.

9. **#12924 — Support env vars in `baseUrl` (models.json)** ([link](https://github.com/earendil-works/pi/issues/12924)) · 0 comments
   `apiKey` already supports `$NAME`/`${NAME}`; `baseUrl` symmetry is a small but frequently-requested ask for multi-env setups.

10. **#12919 — Structured error from `validateToolArguments`** ([link](https://github.com/earendil-works/pi/issues/12919)) · 1 comment
    Exported `ToolArgumentsError` with `toolName` + per-field schema errors. Improves model self-correction loops.

---

## 4. Key PR Progress

1. **#12913 — Exit non-zero on failed final turn in JSON mode** ([link](https://github.com/earendil-works/pi/pulls/12913)) · CLOSED
   Computes exit code from the final assistant message across both modes; stdout stays a pure JSON event stream.

2. **#12925 — Rename p4's names to `pi`, with pi core's claim on `pi`** ([link](https://github.com/earendil-works/pi/pulls/12925)) · CLOSED
   Tool names, kinds, routes, and registries move from `p4.` to `pi.` — a sweeping rebranding with backward-compat implications.

3. **#12923 — Refused sign-in link now shows a distinct page** ([link](https://github.com/earendil-works/pi/pulls/12923)) · CLOSED
   Replaces #12898; covers invite links, not just owner links. Better UX for expired/reused auth URLs.

4. **#12926 — Rank and label models; list llama.cpp presets above cache copies/drafts** ([link](https://github.com/earendil-works/pi/pulls/12926)) · CLOSED
   Fixes duplicate listings when presets use `hf-repo`; `/model` sorting continuity with #12730.

5. **#12932 — Share external sign-in flows across plugins** ([link](https://github.com/earendil-works/pi/pulls/12932)) · OPEN
   Extracts generic sign-in registry so account plugins reuse provider UI/server-side flows.

6. **#12900 — Import provider logins from env and pi 1.0** ([link](https://github.com/earendil-works/pi/pulls/12900)) · CLOSED
   New `p4.login-import` built-in plugin with an owner-only onboarding card that discovers keys on machines.

7. **#12929 — Stamp calling agent identity on every MCP call** ([link](https://github.com/earendil-works/pi/pulls/12929)) · CLOSED
   Complements #12934's `_meta["agent-working-dir"]` proposal — MCP server-side attribution.

8. **#11371 — Serve Claude models on Google Vertex AI** ([link](https://github.com/earendil-works/pi/pulls/11371)) · OPEN
   Adds 13 non-deprecated Claude models via a fetch wrapper reusing the Anthropic Messages impl.

9. **#12635 — Process locks on macOS/BSD are kernel locks** ([link](https://github.com/earendil-works/pi/pulls/12635)) · CLOSED
   Fixes stale socket-file locks after SIGKILL/crash on Chord — no more manual file deletion.

10. **#12614 / #12808 — Google AI Ultra plan; models-metadata extension** ([#12614](https://github.com/earendil-works/pi/pulls/12614), [#12808](https://github.com/earendil-works/pi/pulls/12808)) · OPEN
    Provider expansion plus an example extension exposing a `models_metadata` tool and slash command.

---

## 5. Hot Discussions

**Ideas**
- **#4444 — Supporting the Agent Client Protocol (ACP)** ([link](https://github.com/earendil-works/pi/discussions/4444)) · 5 comments · 👍58
  Proposal to standardize editor-agent integration via ACP instead of pi-specific RPC. Highest-signal thread in weeks.

**Show and tell**
- **#12906 — I built a durable multi-agent cluster on pi-durable** ([link](https://github.com/earendil-works/pi/discussions/12906)) · 👍1
  Field report on running days-long audit workflows with hundreds of agents; concrete evidence of pi-durable's scaling story.

---

## 6. Feature Request Trends

- **Configurability of runtime knobs**: idle cache-warming horizon (#11127), `/resume` sort persistence (#12930), env vars in `baseUrl` (#12924), RPC `reload` command (#12922).
- **Headless/RPC ergonomics**: reload over RPC, prompt timeout behavior, cwd signaling via `_meta` (#12934), agent identity stamping (#12929).
- **Provider & model coverage**: Vertex Claude models (#11371), Google AI Ultra (#12614), muse ember 1.1 (#12921), llama.cpp reasoning effort completion (#10702).
- **Error quality for models**: structured `ToolArgumentsError` (#12919) and richer schema info for malformed tool JSON (#12917, #12918).
- **Browser/Worker-safe exports**: pure session helpers exposable from `pi-coding-agent/session` (#12911).

---

## 7. Developer Pain Points

1. **Context-window switch fragility** — Two separate issues (#12914, #12928) describe compaction deadlocks when moving from 1M to smaller windows. `generateSummary()` serializing the full history is the recurring culprit.
2. **RPC/automation reliability** — Timeouts (#12927), exit codes (#12208), reload absence (#12922), and SIGKILL token loss (#12931) all bite headless consumers. Fixes exist but are landing piecemeal.
3. **Local model integration gaps** — llama.cpp reasoning_effort support (#10702) and llama.cpp preset dedup in `/model` (#12926) show the local-inference path needing polish.
4. **Terminal input quirks** — tmux/iTerm2 paste handling (#12933) is a repeat of an older report; edge-case TUI input remains brittle.
5. **Poor error messages for malformed tool JSON** — Duplicate reports (#12917, #12918) from the same user in one week signal this is a real friction point for model self-repair.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-09

## 1. Today's Highlights

The Qwen Code project shipped **v0.29.7** and **v0.29.7-preview.0**, headlined by a fix for Hosted Hook inputs exceeding 60 KiB (chunked within an 8 MiB budget) and CI support for remote Docker daemons. Meanwhile, the issue tracker shows sustained pressure on **Managed Agent reliability** — settled Hosted Turns being lost, idle-suspended Sessions failing under concurrent reopen, and a string of `pull_request_target` CI startup failures — alongside an active refactor moving `qwen serve` toward its own package.

---

## 2. Releases

**v0.29.7** / **v0.29.7-preview.0**
- `fix(managed-agent)`: Hosted Hook inputs above 60 KiB are now chunked within an 8 MiB budget; combined input and message snapshots are capped at 8 MiB ([#19393](https://github.com/QwenLM/qwen-code/pull/19393))
- `feat(ci)`: support for remote Docker daemon control in the ephemeral runner manager

**v0.29.6-nightly.20261208.833e2a4b**
- `fix(serve,core)`: hardened cold catalog sidecar retries, org-stamp reuse on ETag misses, and completed cache-key/LRU tests

**sdk-typescript-v0.1.48**
- Bundles CLI version **0.29.7** (built from the same branch/ref as the SDK)

---

## 3. Hot Issues

1. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** — *Main CI failed: Managed Agent gate* (OPEN, 255 comments). A recurring HostedMonitorRunFaultGates failure (process crashes fabricating/duplicating on MySQL). Over 250 comments make it the loudest thread this cycle — a clear signal that the Managed Agent fault gates are a persistent stability liability.

2. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342)** — *Main CI failed: E2E Tests — no test identified* (CLOSED, 251 comments). Marked "provisional" while `main` advanced past the reported head; the high comment count reflects ongoing triage churn rather than a single root cause.

3. **[#18264](https://github.com/QwenLM/qwen-code/issues/18264)** — *Main CI failed: Qwen Code CI* (OPEN, 132 comments). Another provisional CI failure with no isolated test — reinforces a pattern of noisy, hard-to-attribute main-branch breakage.

4. **[#18252](https://github.com/QwenLM/qwen-code/issues/18252)** — *E2E Tests: cron tools not registered by default* (CLOSED, 126 comments). Concrete failure (cron tools missing) among +73 symptoms; now closed after resolution.

5. **[#19232](https://github.com/QwenLM/qwen-code/issues/19232)** — *proposal(managed-agent): stop losing settled Hosted Turns and shrink resident dispatch backlog* (OPEN, P2, 30 comments). Follow-up to #19230: Turns settle in the Harness journal but remain `ACCEPTED` in Java. Directly ties into today's release fix.

6. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045)** — *tracking(core): land the 1.0 Preview loop kernel on main, one surface at a time* (OPEN, P1, 24 comments). The roadmap anchor for migrating the event-driven `query()` kernel to `main` with switchbacks.

7. **[#18998](https://github.com/QwenLM/qwen-code/issues/18998)** — *Tracking: End-to-end CI pipeline speed and merge-gate optimization* (OPEN, P2, 8 comments). Aims to cut required PR CI from 45–50 minutes — widely felt developer friction.

8. **[#18890](https://github.com/QwenLM/qwen-code/issues/18890)** — *feat(auth): personal Google / Gemini subscription login in qwen CLI* (OPEN, P2, need-discussion, 6 comments). Requests OAuth-based consumer login without Gemini API keys or Vertex setup.

9. **[#18857](https://github.com/QwenLM/qwen-code/issues/18857)** — *bug(core): PermissionManager re-parses full heredoc in WASM, freezing ACP child until SIGKILL* (CLOSED, P2, 6 comments). A single 18 KB heredoc pinned a core at 100% for minutes; resolved via PR #19643's linear-time matching.

10. **[#19414](https://github.com/QwenLM/qwen-code/issues/19414)** — *Project-level subagent definitions can bypass the MCP approval gate via mcpServers* (OPEN, P1, security, 3 comments). A stdio server declared in `.qwen/agents/*.md` can be discovered/connected without approval — a notable supply-chain concern.

---

## 4. Key PR Progress

1. **[#19393](https://github.com/QwenLM/qwen-code/pull/19393)** — `fix(managed-agent)`: chunk Hosted Hook inputs above 60 KiB within the 8 MiB budget (shipped in v0.29.7).

2. **[#19617](https://github.com/QwenLM/qwen-code/pull/19617)** — `perf(core,serve)`: incremental append indexing, parallel cross-process prefix verification, and compact turn/hook projections so large sessions stop rebuilding tens of MB synchronously.

3. **[#19612](https://github.com/QwenLM/qwen-code/pull/19612)** — `perf(core)`: fused SIMD validation for cold-session artifact scanning (single-pass, RFC 8259/3629-compliant), replacing multi-pass parsing and per-record heap allocations.

4. **[#19643](https://github.com/QwenLM/qwen-code/pull/19643)** — `perf(core)`: linear-time Bash/Monitor permission pattern matching, eliminating the regex compilation behind the heredoc-freeze bug #18857.

5. **[#19622](https://github.com/QwenLM/qwen-code/pull/19622)** — `perf(serve)`: avoids oversized (>256 KiB) inline JSON payloads over the ACP stdio pipe across all four frame producers observed in 40-hour daemon logs.

6. **[#19559](https://github.com/QwenLM/qwen-code/pull/19559)** — `feat(managed-agent)`: OpenTelemetry distributed tracing (Phase 1 MVP) unifying Java control plane, Session Store, Runtime Broker, and Node.js Hosted Harness end-to-end, opt-in and zero-overhead.

7. **[#19647](https://github.com/QwenLM/qwen-code/pull/19647)** — `fix(managed-agent)`: versions the external foreground-Shell publication contract and refuses mismatched Broker/worker pairs at placement instead of failing mid-transfer.

8. **[#19537](https://github.com/QwenLM/qwen-code/pull/19537)** — `refactor(serve)`: moves nine runtime modules (plus three tests) from CLI's `runtime/` into the serve package — part of the #19476 relocation effort.

9. **[#19639](https://github.com/QwenLM/qwen-code/pull/19639)** — `fix(integration-tests)`: gives each E2E run its own temp dir (`TMPDIR` redirected, cleaned in teardown) to eliminate cross-suite scratch-state interference.

10. **[#19644](https://github.com/QwenLM/qwen-code/pull/19644)** — `perf(ci)`: eliminates a duplicate full-workspace build in the release `quality_build` job — part of the #18998 CI speed campaign.

*(Also notable: [#19560](https://github.com/QwenLM/qwen-code/pull/19560) WebShell composer shell commands, [#18526](https://github.com/QwenLM/qwen-code/pull/18526) multi-version workspace extensions, [#17780](https://github.com/QwenLM/qwen-code/pull/17780) clickable OpenTUI effort picker, [#19646](https://github.com/QwenLM/qwen-code/pull/19646) shared job-ID tie-break.)*

---

## 5. Hot Discussions

No Discussion data was provided for this digest. Section omitted.

---

## 6. Feature Request Trends

Across Issues (and absent Discussions), the most-requested directions cluster as:

- **Provider & model flexibility** — OCI Generative AI provider preset ([#16332](https://github.com/QwenLM/qwen-code/issues/16332)); fixing ACP `session/new` only advertising the current model ([#19162](https://github.com/QwenLM/qwen-code/issues/19162)).
- **Authentication breadth** — personal Google/Gemini subscription login ([#18890](https://github.com/QwenLM/qwen-code/issues/18890)); local OpenAI-compatible endpoint support for Desktop ([#18717](https://github.com/QwenLM/qwen-code/issues/18717)).
- **Usage transparency** — weekly credit usage display and `qwen usage --json` for Qwen Subscription ([#19337](https://github.com/QwenLM/qwen-code/issues/19337)).
- **Managed Agent maturity** — settled-Turn loss and resident dispatch backlog ([#19232](https://github.com/QwenLM/qwen-code/issues/19232)); idle-suspended Session reopen failures ([#19580](https://github.com/QwenLM/qwen-code/issues/19580)).
- **Platform/refactor** — 1.0 Preview loop kernel landing ([#17045](https://github.com/QwenLM/qwen-code/issues/17045)); `qwen serve` package extraction ([#19476](https://github.com/QwenLM/qwen-code/issues/19476)).
- **CI performance** — pipeline slimming from 45–50 min ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)).

---

## 7. Developer Pain Points

1. **CI instability and attribution** — A wave of `Main CI failed` bots (#18258, #18264, #18288, #18449, #19126, #18342) with "no test identified" or provisional reports, plus repo-wide `pull_request_target` startup failures ([#19131](https://github.com/QwenLM/qwen-code/issues/19131)). This erodes trust in the merge gate and is the dominant source of noise.

2. **Silent correctness bugs** — OpenAI-compatible streaming misreads incremental deltas as cumulative, dropping text yet reporting success ([#19435](https://github.com/QwenLM/qwen-code/issues/19435)); sandbox startup errors exit 0 ([#19272](https://github.com/QwenLM/qwen-code/issues/19272)); `qwen mcp add` silently writes an empty command on unknown flags ([#19273](https://github.com/QwenLM/qwen-code/issues/19273)). These "successful failure" patterns are especially damaging for scripts and CI.

3. **Session/Web Shell lifecycle leaks** — streaming SSE streams not aborted on clear/switch ([#19535](https://github.com/QwenLM/qwen-code/pull/19535)), stale artifact tabs after runtime reclaim ([#18911](https://github.com/QwenLM/qwen-code/issues/18911)), transcript index rebuilt from scratch on restore ([#19309](https://github.com/QwenLM/qwen-code/issues/19309)), and orphaned background shells ([#19252](https://github.com/QwenLM/qwen-code/issues/19252)).

4. **Performance cliffs on large inputs** — WASM re-parsing of large heredocs freezing the ACP child ([#18857](https://github.com/QwenLM/qwen-code/issues/18857)) and oversized ACP stdio payloads ([#19622](https://github.com/QwenLM/qwen-code/pull/19622)) — both now being addressed by today's perf PRs.

5. **Security-adjacent gaps** — MCP approval-gate bypass via project-level subagents ([#19414](https://github.com/QwenLM/qwen-code/issues/19414)) and confirmation-race UI bugs showing failed tool cards after success ([#19192](https://github.com/QwenLM/qwen-code/issues/19192)).

6. **Managed Agent load behavior** — Turns lost under resident-session backlog ([#19232](https://github.com/QwenLM/qwen-code/issues/19232)) and mass reopen failures on idle-suspended Sessions ([#19580](https://github.com/QwenLM/qwen-code/issues/19580)) indicate scaling headroom gaps under concurrent cloud load.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*