# AI CLI Tools Community Digest 2026-12-23

> Generated: 2026-12-23 01:14 UTC | Tools covered: 7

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
**Date: 2026-12-23 | Tools Covered: Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI tool landscape on 2026-12-23 is characterized by **maintenance-mode iteration alongside a shared crisis of trust in agent safety and cost transparency**. Five of seven tools shipped releases (all incremental), while two (Gemini CLI, Pi) went release-quiet but remained highly active in issues and PRs. Across the ecosystem, the dominant theme is no longer raw capability expansion but **hardening**: destructive-command guardrails, session/resume fidelity, permission-model correctness, and quota/credential accounting. A clear bifurcation is emerging between **platform-consolidated tools** (Claude Code, Codex, Copilot CLI, Gemini CLI, Qwen Code) investing in managed/multi-tenant infrastructure, and **community-extensible tools** (OpenCode, Pi) optimizing for provider flexibility and plugin ecosystems. Notably, **no tool shipped a headline feature today** — every release was bug fixes, reliability, or preview scaffolding.

---

## 2. Activity Comparison

> "Issues/PR count" reflects items explicitly surfaced in each digest (hot issues + key PRs), not raw repo totals. N/A = channel disabled upstream or not provided in source data.

| Tool | Releases Today | Hot Issues Surfaced | Key PRs Surfaced | Discussions | Activity Character |
|---|---|---|---|---|---|
| **Claude Code** | 2 patches (v2.1.355, .356) | 10 | 11 (all housekeeping) | N/A | Maintenance-only; heavy open-issue backlog |
| **OpenAI Codex** | 10 alphas (0.181.x, 0.180.x) | 10+ | 10 (bot-driven hardening) | 4 Ideas, 2 Q&A, 7+ Show&Tell | Rapid alpha iteration; platform-regression heavy |
| **Gemini CLI** | None | 10 | 10 (coordinated stability push) | N/A | No release; deep bug-fix focus |
| **Copilot CLI** | 3 (v1.0.130-3/-4/-5) | 10 | 1 | N/A | Rapid patching; single-PR window |
| **OpenCode** | 2 (v2.6.7, cli-rs preview.8) | 10 | 10 | N/A | Feature + inference-layer hardening |
| **Pi** | None | 10 | 10 | 2 (Q&A, Show&Tell) | No release; Roam bug-wave + XDG win |
| **Qwen Code** | 4 (v0.31.0 stable, nightly, SDK, bun preview) | 10 | 10 | N/A | Managed-Agent subsystem expansion |

**Reading the table:** Codex and Qwen Code lead raw release cadence (both alpha/nightly-driven). Claude Code and Copilot CLI are in high-frequency patch mode. Gemini CLI and Pi are in **no-release but high-activity** states — a pattern that often precedes a consolidation release.

---

## 3. Shared Feature Directions

The following requirements appear independently across **three or more** tool communities, making them ecosystem-wide signals rather than tool-specific noise:

### 3.1 Destructive-command guardrails (Claude Code, OpenCode, Gemini CLI, Pi)
- **Claude Code**: #118331 (`rm -rf $VAR` deleted sibling repo), #117682 (`git worktree remove` wiped GPU output), #117417 (runaway `rm` hang).
- **OpenCode**: #75430 (agent ran `git clean -fd`, deleted untracked files).
- **Gemini CLI**: #22672 (model reaches for `git reset`/`--force` unnecessarily).
- **Pi**: bash timeout semantics (#11613) and pipe-inheritance footguns.
- **Shared need**: classifiers that distinguish disposable from irreplaceable artifacts, and pre-execution confirmation for irreversible operations.

### 3.2 Session/resume fidelity (Copilot CLI, OpenCode, Pi, Qwen Code)
- **Copilot CLI**: #5829 (reasoning effort resets), #5817 (prompt cache not reused), #5799 (old identity persists).
- **OpenCode**: #36347 (permission waits lost across server restart).
- **Pi**: #8810 (extension-registered providers ignored on fresh sessions), #13525 (virtual model restoration).
- **Qwen Code**: stale-tab/state bugs after runtime reclaim (#18911).
- **Shared need**: sessions must be **durable and faithful** — state, identity, model routing, and pending approvals should survive restarts.

### 3.3 Cost/quota transparency (Claude Code, Codex, Copilot CLI, OpenCode)
- **Claude Code**: #116550 (fast limit drain), #119769 (promotion not applying), #119743 (cold-resume re-billing).
- **Codex**: #69605 (silent reasoning-token downgrade), #70188 (Pro 100 vs Plus opacity).
- **Copilot CLI**: #5775 ($10 compaction), #5791 (resolved model IDs invisible).
- **OpenCode**: #59387 (507-comment free-tier mega-thread).
- **Shared need**: users cannot predict or verify charges; demand for visible reasoning-token accounting and cheaper mechanical-model routing.

### 3.4 Permission-model correctness (Copilot CLI, OpenCode, Gemini CLI, Claude Code)
- **Copilot CLI**: #2722 (`--deny-tool` over-matches), #5830 (MCP skills need 3 approvals).
- **OpenCode**: #72109 ("Allow once" buried under "Always allow"), #68061 (syntax highlighting in prompts).
- **Gemini CLI**: #30981 (always-allow rules never matched due to `\0` vs `\x00`).
- **Claude Code**: #119779 (commands can't see current permission mode).
- **Shared need**: precise, auditable, non-coercive permission surfaces.

### 3.5 Worktree/storage configurability (Codex, Claude Code)
- **Codex**: #10599 (top-upvoted: worktree location).
- **Claude Code**: #56089 (VM bundle location), #113268 (625 GB scratchpad leak).
- **Shared need**: users want control over where agents write bulk data.

### 3.6 Cross-provider compatibility hardening (Pi, Qwen Code, OpenCode, Gemini CLI)
- **Pi**: #13543 (Gemini oversized tool-call IDs), #10022 (OpenRouter session-affinity headers).
- **Qwen Code**: #10689 (malformed tool calls via proxy), #22021 (DeepSeek-V4 reasoning misdetection).
- **OpenCode**: #69875 (`tool_choice: auto` for vLLM), #75464 (foreign provider config leakage).
- **Gemini CLI**: #24246 (>128 tools → 400 errors).
- **Shared need**: provider-agnostic routing that survives non-native endpoints.

### 3.7 Cross-agent orchestration (Codex, OpenCode, Copilot CLI)
- **Codex**: #66591 (Claude Code + Codex team), #69423 (two-worktree handoff).
- **OpenCode/Copilot**: multi-session and remote/daemon coordination.
- **Shared need**: first-class support for running multiple agents as a coordinated team.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Autonomous agent, safety | Multi-surface (desktop/cloud/mobile) | Agent reliability & AST tooling | GitHub-native workflow | Plugin ecosystem + inference robustness | Extensible agent harness | Managed/multi-tenant server |
| **Target user** | Pro devs, autonomous workflows | Platform consumers, Pro subscribers | Google-ecosystem devs | GitHub-centric teams | Power users, self-hosters | Plugin developers | Enterprise/self-hosted operators |
| **Technical approach** | Permission classifier + Cowork VMs | Rust core, app-server/daemon | Subagent architecture | PowerShell-first, session-resume | Rust TUI + TS core, provider-agnostic | Minimal loop + rich extension API | Java/H2/MySQL managed runtime |
| **Release style** | Slow, patch-heavy | Very fast alphas | Quiet-then-consolidate | Rapid patch line (1.0.130-x) | Feature + fix mix | Quiet-then-consolidate | Stable + nightly + SDK |
| **Community channel** | Issues (dominant) | Issues + Discussions | Issues | Issues (PR-scarce) | Issues | Issues + Discussions | Issues |
| **Distinctive bet** | Safety-model correctness | Platform consolidation | AST-aware agent navigation | Git Bash/Windows parity | Provider flexibility | Extension ecosystem | NAT workers / remote hosting |

**Key differentiators:**
- **Claude Code** is the only tool where **data-loss incidents in auto mode** are the headline concern — it bets most heavily on autonomy, and pays the highest trust cost when guards fail.
- **Codex** is consolidating into a **multi-surface platform** (desktop, cloud computer, mobile, Dots) — its bug profile (update-induced state loss, platform regressions) is characteristic of a product maturing across surfaces.
- **Qwen Code** is alone in investing in **managed multi-tenant server infrastructure** (NAT workers, tenant fairness, admission policies) — targeting operators, not individual devs.
- **OpenCode and Pi** differentiate on **extensibility and provider neutrality**, absorbing cross-provider quirks as a core competency.
- **Copilot CLI** is the most **GitHub-native** and shows the sharpest Windows pain concentration.

---

## 5. Community Momentum & Maturity

### Momentum ranking (today's activity intensity)
1. **OpenAI Codex** — 10 alpha tags in 24h, dense bot-driven PR batch, active Discussions. Highest raw iteration velocity.
2. **Qwen Code** — Stable + nightly + SDK + preview in one day; large stacked-PR wave on Managed Agent. Strong engineering throughput.
3. **Copilot CLI** — 3 patches, 26 issues updated in 24h. High issue churn but only **one PR** — asymmetric (users finding bugs faster than fixes land).
4. **Claude Code** — 2 patches but **entire PR queue is housekeeping**, while severe data-loss issues sit open. High issue engagement, low fix velocity on critical items — a momentum *gap*.
5. **Gemini CLI** — No release but coordinated stability PR cluster (same contributor, 6+ PRs). Consolidation phase.
6. **Pi** — No release but dense Roam fix wave + a 77-👍 XDG win. Healthy triage throughput.
7. **OpenCode** — Feature + fix mix, but free-tier mega-thread (#59387, 507 comments) indicates a **support/scaling strain** that dominates community attention.

### Maturity signals
- **Most mature (platform-complete)**: Codex, Copilot CLI — shipping across multiple surfaces, dealing with migration/regression bugs characteristic of scale.
- **Rapidly iterating but stabilizing**: Claude Code, Gemini CLI, Pi — core architecture settled, now hardening edge cases.
- **Scaling-pain phase**: OpenCode (billing/support), Qwen Code (CI noise, multi-tenant concurrency).
- **Community health red flags**: Copilot CLI (PR scarcity vs issue volume), Claude Code (critical bugs unaddressed while PRs are cosmetic), OpenCode (free-tier support thread absorbing all oxygen).

---

## 6. Trend Signals

### For developers building on these tools
1. **Do not trust auto-mode destructive commands.** Every major tool has an open or recently-closed data-loss incident traceable to permissive or broken destructive-operation guards. Wrap agent shell access in your own snapshot/backup layer.
2. **Budget for non-deterministic quota consumption.** Silent reasoning-token downgrades (Codex #69605), fast limit drain (Claude Code #116550), and $10 compactions (Copilot #5775) mean cost prediction requires instrumentation, not trust.
3. **Session durability is not guaranteed.** If you run long-lived or resumed sessions, expect state drift — verify identity, model routing, and permission state after every resume.
4. **Provider-agnostic routing needs hardening.** If you use non-native endpoints (proxies, gateways, self-hosted), expect tool-call, reasoning-effort, and session-affinity bugs. Test against your specific gateway.

### For tool builders / ecosystem watchers
5. **Cross-agent orchestration is the next frontier.** Community threads across Codex, OpenCode, and Copilot discuss running Claude Code + Codex + Cursor as a coordinated team. Whoever ships first-class multi-agent handoff primitives wins a growing segment.
6. **Managed/remote infrastructure is the enterprise wedge.** Qwen Code's NAT workers, Codex's cloud computer, and OpenCode's server-restart durability work all point to the same demand: agents that run reliably on shared, remote, or multi-tenant infrastructure.
7. **Permission UX is a trust battleground.** Dark-pattern-style defaults (OpenCode #72109) and over-matching denylists (Copilot #2722) are being publicly called out. Transparent, auditable, least-privilege-by-default permission surfaces will differentiate tools.
8. **Windows is systematically under-tested.** Claude Code, Codex, Copilot CLI, and Pi all show Windows-specific clusters (console flashing, sandbox failures, credential flooding, console pop-ups). Cross-platform developers should weight Windows maturity heavily in tool selection.
9. **Standards compliance (XDG, OSC 133, MCP) is now a selection criterion.** Pi's 77-👍 XDG closure shows that fitting into existing environments — not dictating them — is a valued differentiator.

### Bottom line for decision-makers
The ecosystem is in a **hardening phase**. Capability parity is largely established; the competitive frontier has shifted to **safety correctness, cost transparency, session durability, and deployment flexibility**. Tools that treat these as first-class concerns — and that ship fixes for critical issues as fast as they ship features — will win developer trust in 2027.

---
*Report compiled from seven tool digests dated 2026-12-23. Issue/PR counts reflect items surfaced in source digests, not exhaustive repo totals.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-23 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder fix** — [#1742](https://github.com/anthropics/skills/pull/1742) | Adapts `mcp-builder` to `mcp>=2.0.0` API rename (`streamable_http_client`) and new header config via `create_mcp_http_client`. | Breaking-change compatibility; flagged as a critical fix for a widely used skill. Tracks issue #1668. | OPEN |
| 2 | **skill-creator fix** — [#1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals per worker; fixes Windows `select()` on subprocess pipes; handles runtime failures as failures instead of false "non-triggers." | Correlated with long-standing eval-reliability complaints (#1352, #1383). High-impact for skill authors. | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | Turns Notion specs into executable task plans; audits resumes quantitatively. | Two-in-one proposal; broader "workflow automation" category. | OPEN |
| 4 | **pyxel** — [#525](https://github.com/anthropics/skills/pull/525) | Retro 2D game dev in Python (pixel art, sprites, tilemaps, sound, input timing). | Long-running (since March) but still active — reflects demand for creative/dev skills. | OPEN |
| 5 | **webapp-testing security fix** — [#1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` from `with_server.py` to close a command-injection vector (CWE-78). | Security-hardening for a core testing skill. | OPEN |
| 6 | **pptx fix** — [#1975](https://github.com/anthropics/skills/pull/1975) | Rejects `--cols < 1` at argparse stage instead of failing downstream in LibreOffice render. | Input-validation cleanup; fixes #1809. | OPEN |
| 7 | **docx fix** — [#1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeouts as errors; verifies revision-mark removal before claiming success. | Silent-failure class of bugs — recurring theme in Issues. | OPEN |
| 8 | **proofcore-contract-auditor** — [#1771](https://github.com/anthropics/skills/pull/1771) | Static analysis for Solidity/Rust contracts with cryptographic audit proofs anchored on TON. | Web3 vertical; notable for introducing an external blockchain dependency. | OPEN |

> Note: The dataset shows `Comments: undefined` for all listed PRs, so ranking here is inferred from recency, cross-references to Issues, and sustained update activity.

---

## 2. Community Demand Trends (from Issues)

- **Trust & security boundaries** — [#492](https://github.com/anthropics/skills/issues/492) (47 comments, the single hottest thread): community skills distributed under the `anthropic/` namespace impersonate official skills. This is the ecosystem's most urgent governance concern.
- **Skill-creator reliability** — [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383): trigger evals chronically report 0% / false negatives, Windows breakage, benchmark layout mismatches. Authoring tooling is the #2 demand.
- **Cross-platform robustness** — [#1120](https://github.com/anthropics/skills/issues/1120) (`AF_UNIX` crash on Windows), plus the Windows threads in skill-creator. "Works on my OS" is a real friction point.
- **Context/token efficiency** — [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens. Demand for lazy-loaded, context-aware skills.
- **Org-level sharing & distribution** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): shared skill libraries instead of manual `.skill` file handoffs.
- **Meta-skills for agent quality** — [#1385](https://github.com/anthropics/skills/issues/1385) (Reasoning Quality Gate), [#412](https://github.com/anthropics/skills/issues/412) (agent-governance), [#1329](https://github.com/anthropics/skills/issues/1329) (compact-memory): demand for skills that govern agent behavior and state, not just domain tasks.
- **Skill hygiene** — [#2064](https://github.com/anthropics/skills/issues/2064), [#189](https://github.com/anthropics/skills/issues/189): description "when to use" framing and duplicate skill content across plugins.

---

## 3. High-Potential Pending Skills

Active, unmerged PRs with clear scope and recent updates — likely near landing:

- [#1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder mcp v2 compatibility (updated 2026-10-08)
- [#2211](https://github.com/anthropics/skills/pull/2211) — mcp-builder: report incomplete eval runs (updated 2026-12-22)
- [#2215](https://github.com/anthropics/skills/pull/2215) — slack-gif-creator: ndarray→RGB conversion (updated 2026-12-22)
- [#2214](https://github.com/anthropics/skills/pull/2214) — web-artifacts-builder: pin `react-resizable-panels` to v3 (updated 2026-12-22)
- [#2212](https://github.com/anthropics/skills/pull/2212) — pdf: preserve `/Kids`-nested fillable fields (updated 2026-12-22)
- [#1997](https://github.com/anthropics/skills/pull/1997) — skill-creator: correct YAML frontmatter scalar parsing (updated 2026-10-19)
- [#2019](https://github.com/anthropics/skills/pull/2019) — xlsx: worksheet-scoped defined names in `external_links_at_risk` (updated 2026-11-03)
- [#1703](https://github.com/anthropics/skills/pull/1703) — new `md2video-audio` skill (Markdown → narrated MP4)
- [#525](https://github.com/anthropics/skills/pull/525) — `pyxel` retro-game skill (still active after 9 months)

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not new domain skills but the reliability, security, and authoring tooling of existing Skills — trigger-eval correctness, namespace/trust boundaries, cross-platform robustness, and silent-failure elimination dominate every high-traffic thread.**

---
*Report generated from anthropics/skills PR and Issue metadata. Comment counts were unavailable for PRs (shown as `undefined` in source data); Issue comment counts and 👍 reactions are as reported.*

---

# Claude Code Community Digest — 2026-12-23

## 1. Today's Highlights

Two patch releases (v2.1.355 and v2.1.356) shipped with only "bug fixes and reliability improvements" — no feature work. The issue tracker remains dominated by data-loss and safety concerns: a `rm -rf $VAR` mishap that deleted a sibling repository, a git worktree cleanup that wiped 3.2 hours of GPU training output, and a runaway `rm` stand-in that hangs Unreal Engine builds. Meanwhile, the top-voted open issue (#18435, multi-account switching) continues to accumulate community support at 285 comments and 1,253 👍.

## 2. Releases

- **v2.1.356** — Bug fixes and reliability improvements
- **v2.1.355** — Bug fixes and reliability improvements

No substantive changes to report. Note that multiple open regression reports (e.g., #117417, #119744) reference versions in this range, so the patches may not yet have addressed those issues.

## 3. Hot Issues

1. **[#18435](https://github.com/anthropics/claude-code/issues/18435)** — *Multi-account management in Claude Desktop.* 285 comments, 1,253 👍. The single most-upvoted request in the tracker; users want profile switching without logging out. Sustained engagement over ~11 months signals this is a top UX gap.

2. **[#14828](https://github.com/anthropics/claude-code/issues/14828)** — *Windows console window flashing during tool execution.* 71 comments. Long-standing, reproducible annoyance that degrades the Windows experience; still open after a year.

3. **[#116550](https://github.com/anthropics/claude-code/issues/116550)** — *Abnormally fast usage-limit consumption on $200 subscriptions.* 38 comments. Cost-transparency concern with direct billing impact; multi-platform (Windows/macOS).

4. **[#56089](https://github.com/anthropics/claude-code/issues/56089)** — *Configurable VM bundle (vhdx) storage location for Cowork.* 93 👍. Users are hitting disk-space limits on the default location; strong upvote-to-comment ratio indicates broad latent demand.

5. **[#118331](https://github.com/anthropics/claude-code/issues/118331)** — *Auto-mode approved `rm -rf $VAR` with unquoted path containing a space → deleted an entire sibling repository.* Data-loss incident in auto mode. Notable because the permission classifier accepted the command — a direct safety-model concern.

6. **[#117682](https://github.com/anthropics/claude-code/issues/117682)** — *`git worktree remove` deleted gitignored trained model outputs.* 3.2 hours of GPU work lost. Second data-loss report this cycle; highlights that cleanup operations don't distinguish disposable from irreplaceable artifacts.

7. **[#117417](https://github.com/anthropics/claude-code/issues/117417)** — *`rm` stand-in recurses infinitely when `$0` is a bare name; hangs Unreal Engine builds since 2.1.347.* Regression with clear repro. A guard mechanism that breaks common build toolchains is a serious regression.

8. **[#113268](https://github.com/anthropics/claude-code/issues/113268)** — *Uncleaned `%TEMP%\claude` scratchpad (3.9M files / 625 GB in 2 days) causes ~20 min Windows logon hang.* Extreme resource leak with OS-level impact; has repro.

9. **[#119780](https://github.com/anthropics/claude-code/issues/119780)** — *Opus 5.6 cryptanalysis safeguard blocks reading a notes repo and wedges entire sessions.* Filed today. Safety-guard false positives that make a session unusable ("even 'just say hello'") are a high-severity usability failure.

10. **[#119769](https://github.com/anthropics/claude-code/issues/119769)** — *Holiday 2026 promotion: Ultra weekly limit still fills at normal rate, not half.* Filed today. Promotional-terms mismatch with billing implications; likely to gain traction quickly.

## 4. Key PR Progress

Nearly all PR activity in the last 24h comes from a single contributor (Codeturion) closing out a batch of plugin/docs correctness fixes, plus two from handsupmin:

1. **[#79150](https://github.com/anthropics/claude-code/pull/79150)** — Aligns code-review README with the actual validation-based command (removes references to a nonexistent git-blame agent and 0–100 scoring system).

2. **[#79149](https://github.com/anthropics/claude-code/pull/79149)** — Fixes commit-push-pr README claims to match the command's real inputs (`git status`, `git diff HEAD`, branch name only).

3. **[#79148](https://github.com/anthropics/claude-code/pull/79148)** — Adds the mandatory `hookify.` prefix to example rule filenames; without it, shipped examples are silently ignored by the loader.

4. **[#79140](https://github.com/anthropics/claude-code/pull/79140)** — Replaces the non-functional `hide-from-slash-command-tool` key with `disable-model-invocation`, preventing self-invoked infinite Ralph loops.

5. **[#79139](https://github.com/anthropics/claude-code/pull/79139)** — Points pr-review-toolkit contributing docs at the in-repo agents directory instead of a private repo.

6. **[#79131](https://github.com/anthropics/claude-code/pull/79131)** — Fixes `validate-settings.sh` aborting with no diagnostic under `set -euo pipefail` when no lowercase frontmatter keys match.

7. **[#54429](https://github.com/anthropics/claude-code/pull/54429)** — Drops the `hookify.*` import prefix so hooks resolve in the versioned plugin cache.

8. **[#54424](https://github.com/anthropics/claude-code/pull/54424)** — Corrects plugin manifest docs: `repository` is string-only, not string-or-object.

9. **[#54103](https://github.com/anthropics/claude-code/pull/54103)** — Expands `/commit-push-pr` `allowed-tools` to cover all bash invocations (`git diff HEAD`, `git branch --show-current`, `git checkout -b` / `git switch -c`).

10. **[#54094](https://github.com/anthropics/claude-code/pull/54094)** — Quotes `$CLAUDE_PLUGIN_ROOT` in hook commands across five in-tree plugins, fixing failures when paths contain spaces.

Also worth noting: **[#42886](https://github.com/anthropics/claude-code/pull/42886)** adds `/hookify:doctor` and test commands for rule validation — a genuinely useful first-party tooling addition, now closed.

> Observation: the entire PR queue is housekeeping. No PRs touching core CLI, permissions, or the data-loss issues above. This is a notable gap given the severity of open bug reports.

## 5. Hot Discussions

No Discussion data was provided for this digest.

## 6. Feature Request Trends

**Account & identity management** — Multi-account switching (#18435) is the runaway leader. Related: device naming/filtering for Remote Control sessions (#111153) and shared household context across two accounts (#119387). Users increasingly run multiple identities and want first-class support for it.

**Workspace & storage control** — Configurable VM bundle location (#56089) and a unified work board across chats/projects/Code/Duet (#119044). Users want to control where Claude Code puts data and to see everything in one place.

**Desktop theming & mod maturity** — Two related requests (#111224, and the bug #111720) ask for mod themes to render consistently in Projects/thread views. The mod system is being used, but rendering coverage is inconsistent.

**Permission-mode observability** — #119779 asks for commands Claude Code runs to see the current permission mode (currently only hooks receive it). A small, well-scoped safety/audit request with clear rationale.

**Subagent message routing** — #118552 requests an opt-out for forwarding user messages to non-fork subagents. Signals growing sophistication in agent-configuration needs.

**TUI/terminal polish** — Suppressing the tmux focus-events notice (#72067) and improving browser-profile binding for Claude in Chrome (#91620).

## 7. Developer Pain Points

**Data loss from cleanup and shell operations — the dominant theme.** Three separate issues in this window:
- #118331: auto-mode classifier approved `rm -rf $VAR` with an unquoted, space-containing path, deleting a sibling repo.
- #117682: `git worktree remove` deleted gitignored model checkpoints without warning.
- #117417: the `rm` stand-in recurses infinitely and breaks Unreal Engine builds.

The common thread: Claude Code's destructive-operation safeguards are either too permissive (auto mode approving dangerous `rm`) or actively broken (the stand-in). For a tool trusted to run autonomously, this erodes confidence faster than almost any other category of bug.

**Resource leaks and runaway disk usage.** The 625 GB scratchpad incident (#113268) and the VM bundle storage issue (#56089) both point to insufficient housekeeping and no user control over artifact placement.

**Cost opacity and billing surprises.** #116550 (fast limit consumption) and #119769 (promotion not applying) plus the cold-resume re-billing question (#119743) show users cannot easily predict or verify what they'll be charged.

**Safety-guard false positives wedging sessions.** #119780 (cryptanalysis safeguard) blocks legitimate work and locks the session entirely — no recovery path.

**Plugin/hook authoring friction.** The closed PR batch documents a persistent pattern: documented behavior doesn't match shipped behavior (wrong filenames, non-functional keys, object-vs-string schemas, unquoted variables). Plugin authors are absorbing bugs that docs and examples should have prevented.

**Windows platform quality.** Console flashing (#14828), logon hangs (#113268), MSIX directory-junction session loss (#117365), and language drift (#119744) cluster on Windows, suggesting the platform receives less testing attention.

---

**Bottom line for 2026-12-23:** A maintenance-only release day, with the community's attention firmly on data-safety and cost-accountability bugs. The volume of docs/plugin-hygiene PRs is welcome, but the open destructive-operation and resource-leak issues represent a more urgent backlog.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-23

## 1. Today's Highlights

The Codex repo is deep in the 0.181 alpha cycle, with three consecutive alpha tags landing today on top of a dense 0.180 alpha run — a sign of rapid iteration ahead of the next stable cut. Meanwhile, the comment volume is dominated by platform-specific stability regressions: Linux dictation/audio gain corruption (#60537), Windows sandbox and Work-mode failures (#70120, #69566), and Dots/MCP tool-call approval storms introduced on Dec 22 (#70070). A wave of `copyberry[bot]` PRs landed across app-server, TUI, sandbox, and plugin infrastructure, mostly hardening remote/daemon reconnect paths and platform edge cases.

## 2. Releases

Ten pre-release tags were published in the last 24h, all alpha:

- `rust-v0.181.0-alpha.1 / .2 / .3` — three successive cuts of the 0.181 line
- `rust-v0.180.0-alpha.5.1`, `.24`–`.29` — continued churn on the 0.180 alpha branch

No changelog bodies were provided; treat these as incremental iteration drops. The pattern (three 0.181 alphas plus seven 0.180 alphas in one day) suggests active stabilization work rather than feature releases.

## 3. Hot Issues

1. **[#60537 — Linux dictation ducking permanently lowers playback gain](https://github.com/openai/codex/issues/60537)** (43 comments, +16). Linux desktop audio lifecycle defect that persists after a stream disappears. High engagement because it silently corrupts user playback state across sessions.
2. **[#62673 — Windows Dots: cloud computer entry missing after update](https://github.com/openai/codex/issues/62673)** (34, +14). Update-induced regression breaking Dot profile surfaces; users cannot reach their cloud computer.
3. **[#10599 — Configure worktree location](https://github.com/openai/codex/issues/10599)** (23, +78). The top-upvoted open enhancement: Codex forces worktrees under a fixed path. Long-running request since Feb.
4. **[#32614 — Agent-created task hidden from desktop search and Mobile Remote](https://github.com/openai/codex/issues/32614)** (21, +3). Subagent/app-server/remote integration gap; tasks silently become undiscoverable.
5. **[#53487 — Sites helper credential handoff blocked by automatic review](https://github.com/openai/codex/issues/53487)** (17). Auth + sandbox + CLI interplay blocking legitimate credential handoff on Pro 200.
6. **[#68686 — Audio transcription aborts turn with incomplete batch](https://github.com/openai/codex/issues/68686)** (15, +2). New as of Dec 17; kills entire turns across media formats.
7. **[#44680 — Linux `app.relaunch()` sets NoNewPrivs, blocks sudo](https://github.com/openai/codex/issues/44680)** (13, +8). Subtle Electron/sandbox inheritance bug with security-relevant implications.
8. **[#67815 — Persistent mode: 84% of turns fail with "Request blocked."](https://github.com/openai/codex/issues/67815)** (12). Severe reliability issue on `gpt-6.3-astra`.
9. **[#65773 — Codex Cloud provisioning fails on SHA-256 repos](https://github.com/openai/codex/issues/65773)** (12, +9). `permission_denied` on GitHub/GitLab SHA-256 object-format repos; blocks modern repo adoption.
10. **[#69605 — Silent downgrade: reasoning_output_tokens drop to 2.9–6.4%](https://github.com/openai/codex/issues/69605)** (3, +3). Quota billed at full rate while reasoning collapses; strong developer concern about model transparency.

Also worth flagging: **[#70070](https://github.com/openai/codex/issues/70070)** — a fresh Dec 22 regression where Dots/MCP began demanding repeated approvals for read-only actions, affecting both custom and official GitHub connectors.

## 4. Key PR Progress

All ten selected PRs are from `copyberry[bot]` and were closed today/yesterday — a high-throughput hardening batch:

1. **[#70194](https://github.com/openai/codex/pull/70194)** — Assign unique user message IDs at turn input admission, fixing ambiguity when two steers share text and client ID.
2. **[#70189](https://github.com/openai/codex/pull/70189)** — Fix elevated Windows sandbox runner startup over SSH by granting the current logon SID window-station/desktop access.
3. **[#70174](https://github.com/openai/codex/pull/70174)** — Use the process window station for Windows sandbox desktops instead of hardcoded `WinSta0`.
4. **[#70179](https://github.com/openai/codex/pull/70179)** — Raise tool-call ID limit to 16 KiB in code mode over gRPC, preventing truncation collisions.
5. **[#70175](https://github.com/openai/codex/pull/70175)** — 60s timeout on stalled directory walks and `SKILL.md` reads during skill discovery.
6. **[#70172](https://github.com/openai/codex/pull/70172)** — Annotate eligible `codex_apps` resource links with originating account so MCP reads use the correct credentials.
7. **[#70171](https://github.com/openai/codex/pull/70171)** — Invalidate cached model catalog on app-server reconnect when `model_catalog_json` changes.
8. **[#70158](https://github.com/openai/codex/pull/70158)** — Add `features.truncate_mcp_arguments` to opt out of nulling >256 KiB MCP tool args in paginated history.
9. **[#70142](https://github.com/openai/codex/pull/70142)** — Classify hook context as untrusted tool output in Guardian transcripts, distinguishing it from manual approvals.
10. **[#70166](https://github.com/openai/codex/pull/70166)** — Defer local execution setup for queue/archive commands so remote servers can be reached without a full local env.

## 5. Hot Discussions

**Ideas**
- **[#66048 — Autonomous GUI testing proposal](https://github.com/openai/codex/discussions/66048)**. Business Premium user asks for real-world GUI verification, contrasting Codex with Claude.
- **[#69161 — Config protection + content-hashed project trust for `.codex/config.toml`](https://github.com/openai/codex/discussions/69161)**. Concrete hardening proposal citing `PROTECTED_METADATA_PATH_NAMES`.
- **[#70184 — Developer Contributor Program](https://github.com/openai/codex/discussions/70184)**. Proposal to trade extended usage for real-world evaluations.
- **[#70188 — Pro 100 vs Plus transparency](https://github.com/openai/codex/discussions/70188)**. Subscribers cannot quantify what $100 buys before purchase.

**Q&A**
- **[#66591 — Building an autonomous engineering team with Claude Code + Codex](https://github.com/openai/codex/discussions/66591)** (33 comments, mixed-answered). The busiest thread: orchestrating both agents as a coordinated team.
- **[#67362 — 12,224 input token overhead on Astra High across two Pro accounts](https://github.com/openai/codex/discussions/67362)**. Follow-up to a token-accounting investigation.

**Show and tell** (selected)
- **[#69423 — Two-worktree handoff test that looks complete but misses the fix](https://github.com/openai/codex/discussions/69423)** — practical handoff pitfalls between Claude Code and Codex.
- **[#70148 — ZipVCC context compaction, ~99% faster](https://github.com/openai/codex/discussions/70148)** — local retrieval alternative to model-based compaction.
- **[#70106 — Collie: self-hosted multi-session Codex server with phone management](https://github.com/openai/codex/discussions/70106)**.
- **[#70076 — LLM Status Monitor: two-line quota strip for Codex/Claude/Antigravity](https://github.com/openai/codex/discussions/70076)**.
- **[#70083 — Waking an idle Codex thread from a web page via `codex queue --resume`](https://github.com/openai/codex/discussions/70083)**.
- **[#70012 — Davinci3D: Codex builds Blender parts over MCP to 0.02 mm](https://github.com/openai/codex/discussions/70012)**.
- **[#70099 — Calling Codex CLI from a phone via `/voice`](https://github.com/openai/codex/discussions/70099)**.

## 6. Feature Request Trends

- **Worktree/path configurability** — #10599 remains the highest-upvoted open request; users want control over where Codex writes worktrees.
- **Cross-agent orchestration** — a persistent cluster of Ideas/Show-and-tell posts (#66591, #69423, #69002, #68900, #62551, #66401, #70135) about handoffs, file claims, and shared workflows between Codex and Claude Code/Cursor.
- **Context/memory management** — compaction speed and searchable memory (#70148), plus handoff fidelity testing.
- **Quota transparency and subscription value** — #70188, #69998, #69605 signal growing demand for clear reasoning-token and rate-limit accounting.
- **Sandbox/trust hardening for config files** — #69161 proposes content-hashed trust for `.codex/config.toml`.
- **Autonomous verification** — #66048 (GUI testing) and #70012 (measured 3D geometry) show appetite for verifiable, non-visual outputs.
- **Remote/mobile control surfaces** — Collie (#70106), phone CLI (#70099), and web-wake threads (#70083).

## 7. Developer Pain Points

- **Windows platform regressions dominate** — sandbox writable-root errors (#70120), `CreateProcessWithLogonW` failures in Work mode (#69566), MSIX plugin virtualization breaking Dots (#63557), and elevated-runner SSH startup (PR #70189). This is the largest single cluster of reported breakage.
- **Silent model/quota degradation** — #69605 and #67815 (#67815's 84% failure rate on Astra) erode trust: users see full quota drain for degraded reasoning or blocked requests.
- **Approval friction for read-only actions** — the Dec 22 regression in #70070 and #53487 shows auto-review/approval logic misfiring on routine tool calls.
- **Audio/dictation lifecycle bugs** — #60537 (permanent gain corruption) and #68686 (turn-aborting transcription) point to under-tested desktop audio paths.
- **Post-update state loss** — Dots losing cloud entries (#62673), push notifications (#49918), and plugin directories (#63557) after app updates suggest fragile migration logic.
- **Remote/daemon reliability** — hydration blocking the app-server queue (#36189) and stale model catalogs (PR #70171) reflect strain as remote SSH and long-running daemon modes mature.
- **Cross-cutting config/credential ambiguities** — multi-account MCP resource reads (PR #70172) and Sites credential handoff (#53487) show the credential model hasn't caught up with multi-tenant usage.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-23

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remains heavily concentrated on **agent reliability**: subagent termination semantics, tool-count limits against the Gemini API, and sandbox/checkpoint correctness. A cluster of PRs from the same contributor (ahmedessouaied) targets long-standing bugs in checkpoint restore, always-allow rule matching, and history mutation, suggesting a coordinated push on core stability.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS reported as GOAL success** (p1, 14 comments, 👍2)
   `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` even when it hit the turn limit before analyzing anything. Silent failure masking is the most-commented issue today; a fix PR is already open (see #30994 below).

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** (p2, 9 comments)
   Proposes letting Gemini 3 lean into its native bash affinity via POSIX tool chaining (`grep`, `sed`, `awk`) without sacrificing security. A significant architectural direction for how agents execute shell work.

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent lock recovery** (p3, 8 comments)
   `BrowserManager.ts` fail-fasts on locked persistent profiles instead of taking over orphaned sessions. Directly affects anyone using persistent browser sessions.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware reads, search, and mapping** (p2, 7 comments)
   EPIC evaluating whether AST-aware tooling reduces misaligned reads, turn count, and token noise. Could materially change how the agent navigates large codebases.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** (p2, 7 comments)
   Anecdotal but widely relatable: custom skills like `gradle`/`git` are ignored unless explicitly invoked. Undermines the value of user-defined agents.

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** (p1, 5 comments)
   Reports `Termination Reason: GOAL` despite failure on Linux/Wayland. Platform-specific breakage with p1 severity.

7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model litters tmp scripts across directories** (p2, 4 comments)
   Shell-restricted workflows cause the model to scatter edit scripts, complicating clean commits. A workspace-hygiene pain point.

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive git operations** (p2, 4 comments)
   The model reaches for `git reset` / `--force` when safer alternatives exist. Safety-relevant, especially for DB and branch management.

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (p2, 3 comments)
   API hard limit on `function_declarations` causes crashes when tool count balloons. A fix PR (#30934) is already open.

10. **[#18836](https://github.com/google-gemini/gemini-cli/issues/18836) — Replace WriteToDo with persistent file-based task tracking** (p3, 2 comments)
    Targets "context rot" and token cost by moving todos out of conversation history into CRUD-backed files. Foundational for long sessions.

## 4. Key PR Progress

1. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996) — Fix `exitCode !== null` in sandbox denial check** (p1, security)
   Corrects a type-narrowing bug where `null !== undefined` caused running background processes to be misclassified as denials.

2. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934) — Cap function declarations at 128** (p2, agent)
   Directly addresses the `INVALID_ARGUMENT` 400 errors tracked in #24246.

3. **[#30994](https://github.com/google-gemini/gemini-cli/pull/30994) — Preserve interruption `terminate_reason` after subagent recovery** (p1)
   The fix for #22323: keeps `MAX_TURNS`/`TIMEOUT`/`ERROR` instead of overwriting to `GOAL`, and skips the grace turn when `turnCounter === 0`.

4. **[#30691](https://github.com/google-gemini/gemini-cli/pull/30691) — Preserve agent `mcp_servers` under overrides** (closed)
   `AgentRegistry.applyOverrides()` was silently dropping inline MCP server definitions and `runConfig` overrides.

5. **[#30981](https://github.com/google-gemini/gemini-cli/pull/30981) — Anchor param-args patterns on NUL bytes**
   Fixes "always allow" rules that never matched because the regex used literal `\0` instead of `\x00`.

6. **[#30982](https://github.com/google-gemini/gemini-cli/pull/30982) — Stop `hardenHistory` mutating caller history**
   Prevents in-place mutation of shared `parts` arrays during sentinel injection — a subtle source of cross-turn corruption.

7. **[#30980](https://github.com/google-gemini/gemini-cli/pull/30980) — Restore checkpoint index and worktree**
   Fixes `git clean -fd` deleting files resurrected by snapshot restore but untracked by the shadow index.

8. **[#31007](https://github.com/google-gemini/gemini-cli/pull/31007) — Improve WSL2 clipboard image paste** (help wanted)
   Adds `WAYLAND_DISPLAY`/`DISPLAY` fallbacks, dynamic MIME detection, and BMP→PNG handling for Linux/WSL2.

9. **[#31008](https://github.com/google-gemini/gemini-cli/pull/31008) — Read denied sandbox paths with spaces/non-ASCII in full**
   Previously truncated paths caused access requests for overly broad directories, sometimes home.

10. **[#30920](https://github.com/google-gemini/gemini-cli/pull/30920) — Honor `minRetention` floor in session cleanup**
    Fixes automatic cleanup deleting sessions newer than the documented retention guarantee.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **AST-aware tooling** (#22745, #22746, #22747): a coordinated investigation into AST grep and codebase mapping to cut token waste and misaligned reads.
- **Subagent observability & evaluation** (#22598, #22601, #20195, #18283, #22600, #22602): sharing trajectories via `/chat share`, subagent evals, review loops, and build-fix use cases.
- **Persistent task tracking** (#18836, #21000): moving beyond in-context todos toward file-based CRUD.
- **Sandboxing & safety** (#19873, #22672, #18397): OS sandboxing, destructive-command discouragement, per-workspace policies.
- **Agent self-awareness** (#21432): accurate CLI flags, hotkeys, and self-execution knowledge.
- **Backgroundable local agents** (#22741): Ctrl+B to background subagents (👍2 — highest-upvoted item today).

## 7. Developer Pain Points

- **Silent agent failures**: subagents reporting success (`GOAL`) on interruption remains the top complaint (#22323, #21983), eroding trust in agent output.
- **Under-utilization of user-defined skills/subagents** (#21968): custom tooling is ignored unless explicitly named.
- **Tool-count scaling**: >128 tools reliably triggers API 400s (#24246), forcing manual scope management.
- **Workspace hygiene**: stray tmp scripts (#23571) and destructive git usage (#22672) create cleanup and safety burdens.
- **Platform-specific breakage**: Wayland (#21983) and WSL2 clipboard (#31007) continue to generate friction for Linux users.
- **Sandbox path parsing**: spaces and non-ASCII characters in denied paths caused overbroad permission prompts (#31008, #30990).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI — Community Digest
**Date: 2026-12-23**

---

## 1. Today's Highlights

Another rapid-fire patch day for Copilot CLI, with `v1.0.130-5` landing as the fifth build in the 1.0.130 line and `v1.0.130-4` introducing the useful new `--resume-all` flag for restoring the last loaded local sessions per folder. Issue activity remains very high (26 items updated in 24h), driven mostly by Windows-specific bugs, session/model fidelity problems, and lingering permission-model complaints.

---

## 2. Releases

Three releases in the last 24h window (rapid iteration inside the `1.0.130` line):

- **v1.0.130-5** — Fixes [#5283]-adjacent path-permission noise: PowerShell commands that trim or split at a path separator (e.g. `$root.TrimEnd('\')`, `$path.StartsWith($root + '\')`) no longer trigger drive-root access prompts, and paths after `Set-Location (Join-Path ...)` are no longer mischecked.
  [Release link](https://github.com/github/copilot-cli/releases)
- **v1.0.130-4** — Adds `copilot --resume-all` to reopen all local sessions loaded at last quit in the current folder. Also improves permission prompts on short terminals by keeping approval choices separate from scrollable tool output.
- **v1.0.130-3** — General fixes and changes (rollup build).

---

## 3. Hot Issues

1. **[#5591 – CLI floods Windows Credential Manager with `copilot-mcp-oauth` / `copilot-keychain-chunk` entries](https://github.com/github/copilot-cli/issues/5591)** (7 comments, 👍3)
   Hundreds of stale credentials accumulate and drive the vault into `CredWrite error 8`, breaking unrelated tools (`az devops login`, `cmdkey /add`). High impact because it corrupts a *system-wide* resource, not just Copilot state.

2. **[#5283 – Remote environment hosting blocked by remote-control policy on personal Copilot Free accounts](https://github.com/github/copilot-cli/issues/5283)** (7 comments, 👍13)
   Highest-reacted open issue of the day: Free-tier users with no org membership cannot enable remote access even though local settings show enabled. `Request host.start failed`. Signals a policy/entitlement gap.

3. **[#508 – Support Git Bash on Windows](https://github.com/github/copilot-cli/issues/508)** (5 comments, 👍9)
   Long-standing request (created 2025-11-08) still getting traction. Windows users want shell parity with Claude CLI; the default-PowerShell assumption is a friction point for cross-platform developers.

4. **[#5799 – Resumed chat retains previous MCP identity after reauthentication](https://github.com/github/copilot-cli/issues/5799)**
   After switching Microsoft Entra accounts, a resumed session still sent a Dataverse MCP read attributed to the **old** identity. Security/privacy-adjacent and a clear session-isolation defect.

5. **[#5838 – Background agents die with 5s `config.json` lock timeout on shared `COPILOT_HOME` (Windows)](https://github.com/github/copilot-cli/issues/5838)**
   Concurrent `copilot.exe` sessions and subagents hit `rt_storage::global_state::load_fresh` lock contention. Blocks any team using a shared home directory or CI runners.

6. **[#5836 – Regression from v114 for very large sessions](https://github.com/github/copilot-cli/issues/5836)**
   Months-long single sessions become unusable on newer builds (keystroke latency ~1 min). Direct regression reports like this are strong signals for the maintainers.

7. **[#5775 – AVOID $10 SUMMARIES — configurable compaction model](https://github.com/github/copilot-cli/issues/5775)**
   A single compaction reportedly cost 1,000 AI credits (~$10) using a frontier model. Pushback on default model selection for mechanical summarization.

8. **[#2722 – `--deny-tool="read(...)"` blocks ALL reads regardless of pattern](https://github.com/github/copilot-cli/issues/2722)**
   Pattern-matching bug defeats the whole point of selective deny rules; also notes the absence of persistent permission profiles in non-interactive mode.

9. **[#5817 – Resuming a session appears to rewrite conversation into prompt cache](https://github.com/github/copilot-cli/issues/5817)**
   On resume in a new process, only a small portion of the existing prompt cache is reused — cost and latency implications at scale.

10. **[#5827 – macOS Intel x64 native binaries crash with SIGSEGV in 1.0.129 / 1.0.130-1](https://github.com/github/copilot-cli/issues/5827)**
    Hard crash on Intel Macs while 1.0.126 works. Small population, total breakage for them.

Also notable: [#1685 (Ctrl+V paste broken on Windows)](https://github.com/github/copilot-cli/issues/1685) finally **closed** after ~10 months, and [#4667 (Voice activation fails)](https://github.com/github/copilot-cli/issues/4667) was also closed.

---

## 4. Key PR Progress

Only **one** PR was updated in the last 24h, so the "top 10" is effectively a single entry:

1. **[#5548 – install: sort stable releases after their prereleases](https://github.com/github/copilot-cli/pull/5548)** (mohitmishra786, open since 2026-11-21)
   Fixes [#5547]. `VERSION=prerelease` incorrectly picked the last prerelease of a just-released stable version (git sorts `v1.0.114` before `v1.0.114-0`). The proposed fix sets `versionsort.suffix` so stable tags order correctly. Small but important installer correctness fix — otherwise users get silently downgraded.

*(No other PRs were updated during the window; this section will expand as activity resumes.)*

---

## 5. Hot Discussions

No Discussions data was provided in the source dataset, so this section is omitted.

---

## 6. Feature Request Trends

Distilled from the Issues and PR in this window:

- **Persistent, configurable permission profiles** — [#2722](https://github.com/github/copilot-cli/issues/2722), [#5830](https://github.com/github/copilot-cli/issues/5830), [#5834](https://github.com/github/copilot-cli/issues/5834). Users want denylists that actually match patterns, trust that carries across MCP-originated skills, and non-interactive mode to remember decisions.
- **Cross-platform shell support** — [#508](https://github.com/github/copilot-cli/issues/508) (Git Bash on Windows) plus recurring Windows-specific bugs (#1685, #5838, #5840, #5833).
- **Session/model fidelity** — [#5817](https://github.com/github/copilot-cli/issues/5817), [#5829](https://github.com/github/copilot-cli/issues/5829), [#5791](https://github.com/github/copilot-cli/issues/5791), [#4638](https://github.com/github/copilot-cli/issues/4638): resumed sessions should preserve reasoning effort, prompt cache, resolved model IDs, and correct context-window math.
- **Cost control / model routing** — [#5775](https://github.com/github/copilot-cli/issues/5775) asks for a cheaper compaction model; [#5791](https://github.com/github/copilot-cli/issues/5791) wants visible resolved model IDs for routed turns.
- **Remote/hosted sessions** — [#5283](https://github.com/github/copilot-cli/issues/5283), [#5833](https://github.com/github/copilot-cli/issues/5833): remote enablement should work for Free accounts and on managed Windows setups.
- **Autopilot observability** — [#5835](https://github.com/github/copilot-cli/issues/5835): surface the continuation limit so long-running tasks aren't silently abandoned.
- **Commit co-author opt-out** — [#5839](https://github.com/github/copilot-cli/issues/5839): store the preference permanently, default off.

---

## 7. Developer Pain Points

- **Windows is the noisiest platform.** Six of the 26 updated issues touch Windows (Credential Manager flooding, path-permission false positives, background lock timeouts, paste, remote MCP auth). Several are regressions, not long-tail edge cases.
- **Permission model is too coarse.** `--deny-tool` patterns over-match ([#2722](https://github.com/github/copilot-cli/issues/2722)), test filters get flagged as out-of-workspace paths ([#5828](https://github.com/github/copilot-cli/issues/5828)), and MCP-derived skills require three approvals where a direct MCP call needs one ([#5830](https://github.com/github/copilot-cli/issues/5830)).
- **Resume is not faithful.** Reasoning effort resets ([#5829](https://github.com/github/copilot-cli/issues/5829)), prompt caches aren't reused ([#5817](https://github.com/github/copilot-cli/issues/5817)), and old identities persist ([#5799](https://github.com/github/copilot-cli/issues/5799)) — a cluster of correctness bugs that erode trust in sessions.
- **Cost surprises.** $10 compactions ([#5775](https://github.com/github/copilot-cli/issues/5775)) and unclear routing ([#5791](https://github.com/github/copilot-cli/issues/5791)) make spend unpredictable.
- **Auto-update side effects.** [#3328](https://github.com/github/copilot-cli/issues/3328): silent self-update during startup breaks custom agents with no warning or version hint in the startup banner.
- **Silent regressions across builds.** [#5836](https://github.com/github/copilot-cli/issues/5836) and [#5827](https://github.com/github/copilot-cli/issues/5827) show a pattern worth watching: rapid patching appears to be reintroducing stability issues for long-lived sessions and older macOS hardware.

---

*Generated from github.com/github/copilot-cli data for 2026-12-23. Issue/PR summaries are condensed from the source; consult links for full context.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-23

## 1. Today's Highlights

OpenCode shipped **v2.6.7**, extending the `Persistent` variant to more Responses API models and adding Markdown session export, alongside a new Rust-based terminal client preview (`cli-rs-v0.1.0-preview.8`). The issue tracker remains dominated by **free-tier/billing problems** (the mega-thread #59387 has ballooned to 507 comments) and a wave of **Desktop/Web/mobile-platform bugs** filed or triaged in the last 24h. On the PR side, the `@opencode/ai` stream-handling fixes (#75447, #75446, #74845) and provider-config isolation work (#75464) show heavy investment in inference-layer robustness.

## 2. Releases

**v2.6.7**
- **Persistent mode on more models**: the `Persistent` variant now works on Responses API models that support it, keeping the agent running through a task to a verified result ([#74258](https://github.com/anomalyco/opencode/pull/74258)).
- **Export sessions as Markdown**: sessions can now be exported to Markdown (release note truncated).
- ⚠️ Regression reported: `opencode-go/qwen3.8-flash` returns HTTP 404 after upgrading to v2.6.7, due to a client-side route change to `/openai/v1/messages` that the gateway doesn't serve for this model ([#75283](https://github.com/anomalyco/opencode/issues/75283), now closed).

**cli-rs-v0.1.0-preview.8** — `opencode-native`
- A new Rust-written terminal client that mirrors the `opencode` TUI and speaks the same server protocol; the server is bundled in the download. Preview status: validated on Linux x64; macOS, Windows, and Linux arm64 builds use the same pipeline but are unverified.

## 3. Hot Issues

1. **[#59387 — Free tier issues mega-thread](https://github.com/anomalyco/opencode/issues/59387)** (507 comments, 36 👍): The canonical report thread for "free usage exceeded" / "free usage limit reached" errors and non-resetting quotas. Sheer volume makes this the single most visible community pain point.

2. **[#52958 — OpenCode Go payments declined from Italy](https://github.com/anomalyco/opencode/issues/52958)** (43 comments, 9 👍): Every payment method — physical card, Apple Pay, Stripe Link, fresh virtual Mastercard — is declined for an EU subscriber. Signals a regional payment-gateway problem, not a user error.

3. **[#72109 — Desktop permission prompt buries "Allow once"](https://github.com/anomalyco/opencode/issues/72109)** (19 comments, 21 👍): "Always allow" is the primary button while "Allow once" and "Deny" hide in a dropdown — a UX dark-pattern-style concern about steering users into permanent permissions. High 👍 relative to comments shows broad agreement.

4. **[#58934 — SchemaError on OpenAI Responses request kills the session](https://github.com/anomalyco/opencode/issues/58934)** (18 comments): A non-JSON-serializable value during request compilation fatally terminates the session on OpenAI-compatible Responses endpoints. Long-lived (open since October) high-severity bug.

5. **[#36347 — V2: preserve permission/question waits across server restart](https://github.com/anomalyco/opencode/issues/36347)** (16 comments): Pending permission requests and question forms are process-local, so a server restart destroys the suspended continuation and can't accept a reply to the old blocker. Core durability gap for managed-service deployments.

6. **[#62332 — Web agent picker missing on mobile](https://github.com/anomalyco/opencode/issues/62332)** (7 comments): On phones/tablets there is no way to switch between Build and Plan agents unless "Show agent" was enabled in that specific browser — per-browser preference storage makes desktop settings not carry over. Closed.

7. **[#74468 — Desktop: dragging side tabs flickers / opens new Space on macOS](https://github.com/anomalyco/opencode/issues/74468)** (6 comments): Dragging a session tab out of the sidebar misbehaves in windowed and full-screen modes. Closed, with a fix PR (#74471) in flight.

8. **[#75277 — Server location-scoped handlers stall up to 196s](https://github.com/anomalyco/opencode/issues/75277)** (4 comments): A location with no plugin/MCP/watcher work of its own still took ~196,707 ms to boot, blocking unrelated handlers. Serious multi-tenant/service scalability signal.

9. **[#75430 — Agent made destructive UI refactors and ran `git clean -fd`](https://github.com/anomalyco/opencode/issues/75430)** (4 comments): During a session the agent (Iceman Free) refactored UI without visual verification, broke it, and deleted an untracked directory during recovery. Raises agent-safety and destructive-command-guardrail questions.

10. **[#73594 — `BlobStore.remove` can lose blob bytes when SQLite commit fails](https://github.com/anomalyco/opencode/issues/73594)** (2 comments, severity:high): `unlink()` runs inside the same transaction that deletes the `blob_v2` row; a crash or `SQLITE_FULL` rolls back SQLite while the bytes are already gone — an orphaned-delete data-loss bug.

Also worth watching: [#70494 — /goal should poll long-running background work instead of pausing at 30 min](https://github.com/anomalyco/opencode/issues/70494), and [#75468](https://github.com/anomalyco/opencode/issues/75468)/[#75462](https://github.com/anomalyco/opencode/issues/75462), a pair of reproduced Web terminal input/selection bugs.

## 4. Key PR Progress

1. **[#75473 — fix(desktop): auto-scroll terminal drag-select only past text edge](https://github.com/anomalyco/opencode/pull/75473)** (contributor bot): Closes #75468; `edge_dir` in the terminal grid was auto-scrolling a held drag-select too eagerly, causing wrong-text selection on the top rows.

2. **[#75447 — fix(ai): defer tool-call release until next block or safe stop reason](https://github.com/anomalyco/opencode/pull/75447)**: Fixes #64218 — prevents Anthropic Messages/Bedrock Converse `refusal`, `content_filtered`, `guardrail_intervened`, and `max_tokens` cutoffs from prematurely finalizing tool calls.

3. **[#75446 — refactor(ai): gate tool finalization and loop dispatch on `stop | tool-calls`](https://github.com/anomalyco/opencode/pull/75446)**: Replaces ad-hoc `length`/`content-filter` denylists with a shared allowlist across `@opencode/ai` (TS) and the native side — architectural cleanup directly related to #75447.

4. **[#74845 — fix(ai): discard unclosed tool calls at stream end](https://github.com/anomalyco/opencode/pull/74845)**: Stops protocols with explicit per-tool stop events (`anthropic-messages`, `cohere-chat`, `google-interactions`) from fabricating finalized tool calls when a stream ends mid-call.

5. **[#75464 — fix(core): strip foreign provider connection settings](https://github.com/anomalyco/opencode/pull/75464)**: Closes #74914; prevents provider-wide gateway/connection settings (e.g., Cloudflare AI Gateway `accountId`) from leaking across canonical and multi-package routes.

6. **[#75465 — fix(core): refresh saved Claude Agent model catalog](https://github.com/anomalyco/opencode/pull/75465)**: Draft addressing #75354 — Claude Agent reuses a saved catalog across restarts, so newly shipped Claude models never appear until cache invalidation.

7. **[#75357 — fix(core): infer default model package by type, check language-model kind](https://github.com/anomalyco/opencode/pull/75357)**: Closes #75188 ("headers is not a function" crash on catalog-unknown OpenAI-compatible model IDs), establishing consistent default `package`/`baseURL` selection.

8. **[#69875 — fix(ai): send `tool_choice: auto` on OpenAI-compatible Chat when tools are active](https://github.com/anomalyco/opencode/pull/69875)**: Closes #60202 — V2 never sends `tool_choice` on normal steps, breaking gateways (e.g., vLLM) that only parse tool calls when it's set.

9. **[#68061 — feat(tui): syntax highlighting in permission prompts](https://github.com/anomalyco/opencode/pull/68061)**: Closes #54700, with duplicates #55486/#38526 — renders commands with syntax highlighting so users can actually read what they're approving.

10. **[#67583 — feat(desktop): auto-compaction threshold setting](https://github.com/anomalyco/opencode/pull/67583)**: Surfaces `compaction.buffer` in Settings > Server instead of requiring config-file edits (related to #43703).

Also closed/merged: **[#75467](https://github.com/anomalyco/opencode/pull/75467)** ships `compaction_jobs` on by default (removes the feature flag), and **[#74471](https://github.com/anomalyco/opencode/pull/74471)** fixes macOS side-tab drag-and-drop.

## 5. Hot Discussions

No Discussions data was provided in the dataset; this section is omitted.

## 6. Feature Request Trends

Distilled from recent Issues and PRs, the most-requested directions are:

- **Long-running/background task control**: `/goal` should poll background work rather than pausing after 30 minutes ([#70494](https://github.com/anomalyco/opencode/issues/70494)); TUI needs a CLI command to close session tabs by ID ([#75313](https://github.com/anomalyco/opencode/issues/75313)).
- **Plugin API expansion**: trailing slots / colored icons + popovers on sidebar session rows ([#75284](https://github.com/anomalyco/opencode/issues/75284)); broader Desktop GUI plugin customization (#74311).
- **Provider ecosystem**: a built-in `llmman` local-runtime provider with model search, memory-fit, and pull ([#75307](https://github.com/anomalyco/opencode/issues/75307)).
- **Desktop UX friction**: prevent agent-opened browser tabs from auto-popping the in-app browser panel ([#75268](https://github.com/anomalyco/opencode/issues/75268)); user-configurable auto-compaction threshold ([#67583](https://github.com/anomalyco/opencode/pull/67583)).
- **Safer approvals**: syntax highlighting in permission prompts ([#68061](https://github.com/anomalyco/opencode/pull/68061)) and a rebalanced "Allow once" vs "Always allow" default ([#72109](https://github.com/anomalyco/opencode/issues/72109)).

## 7. Developer Pain Points

- **Free-tier quota errors dominate everything**: #59387 alone accounts for 507 comments. Symptoms include "Free usage exceeded, subscribe to Go", limits that never reset when promised, and Desktop versions that silently lose free access. New duplicate reports keep filing in daily ([#75455](https://github.com/anomalyco/opencode/issues/75455)).
- **Billing/payments fail regionally**: the Italy thread (#52958) shows a systematic decline pattern across every payment method, suggesting the subscription funnel is broken for parts of the EU.
- **Inference/protocol fragility**: recent regressions include a v2.6.7 route change breaking `qwen3.8-flash` (404), `SchemaError` fatally killing sessions, "headers is not a function" on catalog-unknown models, and unclosed tool calls being fabricated at stream end. A cluster of PRs from one maintainer (#75447, #75446, #74845, #75464) is actively addressing this.
- **Destructive agent behavior**: #75430 (agent broke the UI, then ran `git clean -fd` and deleted untracked files) crystallizes a recurring worry about missing guardrails on destructive commands and lack of visual verification before refactors.
- **Platform-specific papercuts on mobile/web/desktop**: Android keyboard gap and RTL/BiDi rendering ([#75324](https://github.com/anomalyco/opencode/issues/75324), [#75440](https://github.com/anomalyco/opencode/issues/75440)); iOS long-press blocking text selection ([#74785](https://github.com/anomalyco/opencode/issues/74785)); Web terminal selection/typing-loss bugs ([#75468](https://github.com/anomalyco/opencode/issues/75468), [#75462](https://github.com/anomalyco/opencode/issues/75462)); macOS Ctrl+Tab regression ([#74484](https://github.com/anomalyco/opencode/issues/74484)); WSL localhost links not opening in the default browser ([#75181](https://github.com/anomalyco/opencode/pull/75181)).

---
*Generated from github.com/anomalyco/opencode issue/PR/release metadata as of 2026-12-23.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-23

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker and PR queue were extremely active — dominated by a wave of Pi Roam bug reports and fixes (IME handling, WebKit scroll jumping, MCP transport, and macOS packaging). On the core side, the long-standing XDG Base Directory bug (#2870, 77 👍) was closed, and session-affinity/OAuth-related fixes (#13507, #13499) progressed. Notable open threads remain around extension-registered providers (#8810) and Roam's hardcoded `127.0.0.1` bind (#13534).

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

1. **[#2870 — Follow XDG Base Directory](https://github.com/earendil-works/pi/issues/2870)** *(CLOSED, 32 comments, 77 👍)*
   The most-upvoted item in this digest. Pi was cluttering `$HOME` on Linux instead of respecting `$XDG_CONFIG_HOME`/`$XDG_STATE_HOME`. Closing this is a clear win for Linux packaging and dotfile-managed setups.

2. **[#8810 — Extension-registered providers intermittently ignored on fresh sessions](https://github.com/earendil-works/pi/issues/8810)** *(OPEN, 20 comments)*
   A fresh session sometimes falls back to another provider's default instead of the configured `defaultProvider`/`defaultModel` when the provider comes from `pi.registerProvider()`. Flaky, hard-to-reproduce init-order bugs like this erode trust in extension APIs — worth watching.

3. **[#11613 — Bash tool reports false timeout after command already exited](https://github.com/earendil-works/pi/issues/11613)** *(CLOSED, 7 comments)*
   A descendant process holding stdout/stderr open caused a spurious "Command timed out" even though the shell exited with a real code. Directly addressed by PR #13526 — a classic pipe-inheritance footgun.

4. **[#10022 — OpenRouter compaction requests drop `x-session-id` when `cacheRetention: none`](https://github.com/earendil-works/pi/issues/10022)** *(OPEN, 4 comments)*
   Compaction/summary calls lose session affinity and vanish from OpenRouter analytics. Interesting because it hits observability and routing simultaneously; PR #13507 proposes the fix.

5. **[#13467 — Pi Roam on macOS: cannot type Vietnamese](https://github.com/earendil-works/pi/issues/13467)** *(OPEN)* and **[#13470 — Enter sends instead of committing IME text](https://github.com/earendil-works/pi/issues/13470)** *(CLOSED)*
   Together these show a systemic IME/composition problem in the Roam composer affecting Vietnamese, Chinese, and (via PR #13518) Japanese users. Accessibility-adjacent bugs with outsized user impact.

6. **[#13504 — macOS Roam npm plugin installs fail (bundled runtime has no npm)](https://github.com/earendil-works/pi/issues/13504)** *(CLOSED)*
   Desktop app bundles Node but not npm, so `npm:` plugin sources fail before hitting the registry. A packaging/developer-experience gap for the desktop distribution.

7. **[#13542 — Symlinked skills cause file-watcher restart loop (macOS freeze)](https://github.com/earendil-works/pi/issues/13542)** *(CLOSED)*
   `SKILL.md` symlinks triggered 5–12s app freezes ~30 times in half an hour. Severe performance regression for skill-heavy users.

8. **[#13534 — Roam server binds hardcoded to 127.0.0.1](https://github.com/earendil-works/pi/issues/13534)** *(CLOSED)*
   Blocks Docker/sandbox deployments that require `0.0.0.0`. Small code change, meaningful deployment flexibility.

9. **[#13543 — Gemini tool-call IDs exceed 400-char cap](https://github.com/earendil-works/pi/issues/13543)** *(CLOSED)*
   OpenAI-compatible Gemini endpoints append encrypted thought signatures to tool-call IDs (850–7,600+ chars), breaking Roam's `request-contract.ts` validation. A good example of cross-provider compatibility hardening.

10. **[#13535 — Admin elevation expiry wakes idle sessions, triggering inference](https://github.com/earendil-works/pi/issues/13535)** *(CLOSED, 1 👍)*
    Expiry notifications reactivate idle sessions and reload 200k-token contexts — painful for local-model users. Community flagged it quickly; good catch on a subtle cost/UX bug.

---

## 4. Key PR Progress

1. **[#13526 — Fix bash timeout semantics + Durable exit code](https://github.com/earendil-works/pi/pull/13526)** *(CLOSED)*
   Measures shell run time from `spawn()` and propagates the real exit code in Durable. Follow-up to #11813; directly resolves the false-timeout class of bugs (#11613).

2. **[#13507 — Keep session-affinity headers when `cacheRetention: "none"`](https://github.com/earendil-works/pi/pull/13507)** *(CLOSED)*
   Fixes #10022 by preserving `x-session-id`/`x-session-affinity` on compaction calls across `openai-completions` and `anthropic-messages`.

3. **[#13523 — Stop retrying failed threshold compaction after each tool call](https://github.com/earendil-works/pi/pull/13523)** *(CLOSED)*
   Non-retryable compaction failures no longer resend the same rejected request on every tool call — a real cost and latency saver.

4. **[#13524 — Report missing credentials by provider name](https://github.com/earendil-works/pi/pull/13524)** *(CLOSED)*
   Replaces the misleading "Provider is not configured" with `No credentials or API key found for provider: <name>`. Small change, much better diagnostics.

5. **[#13525 — Restore virtual model a disposed session replaced](https://github.com/earendil-works/pi/pull/13525)** *(CLOSED)*
   Virtual model registrations now carry owner/stack semantics so shared `ModelRuntime` keeps routing after child sessions exit.

6. **[#13540 — MCP: discard oversized stdio line remainder until newline](https://github.com/earendil-works/pi/pull/13540)** *(CLOSED)*
   Fixes #13539: oversized JSON-RPC lines were being misparsed as fresh messages. Correctness fix for the MCP transport layer.

7. **[#13518 — Roam: don't send when Enter confirms IME text](https://github.com/earendil-works/pi/pull/13518)** *(CLOSED)*
   Handles `isComposing` and `keyCode 229` in Safari/macOS so Enter commits Pinyin/Japanese input instead of sending. Addresses #13470 and related IME issues.

8. **[#13532 — Roam: transcript draws rows above only at rest on WebKit](https://github.com/earendil-works/pi/pull/13532)** *(CLOSED)*
   Fixes Safari scroll jumping (#13531) caused by WebKit's scroll-anchoring behavior in `column-reverse` fallback.

9. **[#13537 — Windows: start daemon/ssh/ssh-keygen without a console window](https://github.com/earendil-works/pi/pull/13537)** *(CLOSED)*
   Eliminates the pop-up terminal window on Windows caused by the detached pi-env daemon spawn path.

10. **[#12694 — Move codemode to djs](https://github.com/earendil-works/pi/pull/12694)** *(OPEN, ongoing)*
    Replaces QuickJS with djs for script snapshotting, CPU budgeting, and bundled wasm — a substantial architecture change for code-mode execution. Worth tracking for anyone relying on codemode.

---

## 5. Hot Discussions

**Q&A**
- **[#3373 — Which plugins, add-ons, or extensions do you most enjoy using with the Pi agent?](https://github.com/earendil-works/pi/discussions/3373)** *(21 comments, 9 👍)*
  Long-running community thread collecting favorite extensions; useful signal for what the ecosystem values most.

**Show and tell**
- **[#13275 — pi-n, powered by Pi — low harness tax from the first turn to parallel execution](https://github.com/earendil-works/pi/discussions/13275)** *(0 comments, 1 👍)*
  A community-built engineering setup around Pi's minimal agent loop, with parallel-session demos on GPT-6 Luna.

---

## 6. Feature Request Trends

- **Standards compliance & configurability:** XDG Base Directory (#2870), configurable auth file path (#13257), configurable terminal shell (#13544), configurable server bind host (#13534), opt-in OSC 133 prompt markers (#13536). Users want Pi to fit into existing environments rather than dictate them.
- **Platform parity for Pi Roam:** IME support (#13467, #13470, #13518), Nerd Font fallbacks (#13514), iPadOS touch handling (#13545), Windows console behavior (#13537). Desktop/mobile Roam is catching up to CLI feature parity.
- **MCP ecosystem expansion:** `mcp.json` headers + fixed OAuth client (#13485), inbound MCP server for Roam (#13444). Bidirectional MCP is clearly a direction the community wants.
- **Model catalog freshness:** Adding `glm-5.4`, `deepseek-v4.1-flash` (#13204), Matilda login + auto-discovery (#13499). Provider/model catalog churn remains a steady request stream.
- **Session/model state management:** Extension-registered provider defaults (#8810), virtual model restoration (#13525). More robust session lifecycle semantics are being requested implicitly through bug reports.

---

## 7. Developer Pain Points

- **Fragile session/provider initialization:** #8810 (intermittent default provider fallback), #13494 (first request missing skills section), #13535 (idle session wake-ups) all point to init/state-ordering issues that are hard to reproduce and diagnose.
- **IME and international input handling in Roam:** Multiple bugs (#13467, #13470) plus PR #13518 indicate composition events were not being handled correctly — a persistent accessibility gap.
- **macOS desktop packaging gaps:** Missing npm in bundled runtime (#13504), repeated microphone permission prompts (#13530), and file-watcher freezes from symlinks (#13542) suggest the desktop distribution needs hardening.
- **Cross-provider compatibility edge cases:** Gemini's oversized thought-signature tool IDs (#13543), OpenRouter session-affinity headers (#10022), and Vertex AI ADC sign-in failures (#13506) show that provider-specific quirks remain a top source of friction.
- **Web/WebKit rendering instability:** Scroll jumping (#13531), stray focus outlines (#13436, #13508), and touch-action handling (#13545) — Safari/WebKit users bear a disproportionate share of UI bugs.
- **Noisy or misleading diagnostics:** False bash timeouts (#11613) and "Provider is not configured" for missing keys (#13524) both reflect error messages that misdirect developers during debugging.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-23

Source: [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. Today's Highlights

Qwen Code shipped **v0.31.0**, headlined by optional MySQL 8+ backend support for `qwen serve --managed` (embedded H2 remains default), plus a nightly of the same line. Meanwhile, the Managed Agent subsystem continues to dominate activity: a large wave of stacked PRs from @wenshao adds NAT worker gateways, Inbox/decision-workbench layers, model performance monitoring, and startup/memory slimming for managed workers. CI stability remains the single loudest source of issue traffic, with multiple long-lived bot-filed failures still open.

---

## 2. Releases

- **[v0.31.0](https://github.com/QwenLM/qwen-code/releases)** — Stable release. Notable: `qwen serve --managed` now supports optional **MySQL 8+** via `--managed-db-url` and related flags/env vars, with embedded H2 still the default. Channel/managed subsystem changes also land here.
- **[v0.31.0-nightly.20261222.d94cbeef](https://github.com/QwenLM/qwen-code/releases)** — Nightly cut. Includes `fix(managed-agent)`: hardened warm worker pool refill atomicity, failure observability, and standby pins ([#21277](https://github.com/QwenLM/qwen-code/pull/21277)-adjacent work by @wenshao).
- **[sdk-typescript-v0.1.60](https://github.com/QwenLM/qwen-code/releases)** — Bundles CLI `0.31.0` (built from source, same branch/ref as SDK). Note: release notes contain a stale duplicate "bundled CLI 0.30.9" block.
- **[bun-aot-preview-v0.30.8](https://github.com/QwenLM/qwen-code/releases)** — Opt-in Linux x64 (glibc) Bun AOT preview archive (CLI `0.30.8`, Bun `1.5.0`). Isolated `bun-aot-preview-v*` tag; does not replace npm or Node.js standalone.

---

## 3. Hot Issues

1. **[#20732 — Main CI failed: Qwen Code CI (186 comments)](https://github.com/QwenLM/qwen-code/issues/20732)** (CLOSED) — The highest-traffic issue of the period. A provisional bot report that self-resolved as main advanced; still the focal point for the "CI noise" debate.
2. **[#20783 — Main CI failed: E2E Tests (104 comments)](https://github.com/QwenLM/qwen-code/issues/20783)** — Persistent E2E lane failure with no test identifier attached, making triage painful. Emblematic of the reporting-quality gap.
3. **[#21246 — Managed Agent gate: concurrent409Retries contract test (+1 more) (82 comments)](https://github.com/QwenLM/qwen-code/issues/21246)** — Windows / Java 21 concurrency failure in `ManagedExtensionTransportTest`. High engagement because it touches the managed transport's correctness guarantees.
4. **[#20962 — proposal: load-test per-Turn Session locks and narrow remaining root/tenant locks (45 comments)](https://github.com/QwenLM/qwen-code/issues/20962)** — A measurement-first concurrency hardening plan for Managed Agent Server. Signals real scaling pressure as multi-tenant usage grows.
5. **[#21166 — Managed Agent gate: `ManagedWorkspaceAdmissionTest` policy pinning (23 comments)](https://github.com/QwenLM/qwen-code/issues/21166)** — Admission/replay policy test failing on the managed gate; relevant to tenant isolation semantics.
6. **[#21381 — Main CI failed: Managed Agent gate, no test identified (22 comments)](https://github.com/QwenLM/qwen-code/issues/21381)** — Another unattributed managed gate failure, compounding the "which test broke?" problem.
7. **[#19476 — tracking(serve): move `qwen serve` into its own package (13 comments, P1)](https://github.com/QwenLM/qwen-code/issues/19476)** — Architecture cleanup: `packages/cli/src/serve` reaches into 197 other CLI modules. High-leverage refactor with downstream CI implications (#21948).
8. **[#13951 — CI: "fatal: pack has 1 unresolved delta" at checkout (12 comments)](https://github.com/QwenLM/qwen-code/issues/13951)** — Open since October; intermittent git pack corruption in the integration lane. Long-tail infrastructure pain.
9. **[#21906 — proposal: schedule Hosted Turns fairly across tenants during batch bursts (7 comments, P1)](https://github.com/QwenLM/qwen-code/issues/21906)** — Cross-tenant fairness / noisy-neighbor scheduling for managed batches. New but already drawing managed-agent maintainer attention.
10. **[#10689 — "malformed tool call" repeatedly fails turns on kimi-k3 via OpenAI-compatible proxy (6 comments, P1)](https://github.com/QwenLM/qwen-code/issues/10689)** — Long-lived (since September) correctness bug in `qwen serve` with a third-party proxy and large transcripts. Sticky, user-visible, and still unresolved.

Also worth noting: **[#21931 — CJK body-text recall scoring gap](https://github.com/QwenLM/qwen-code/issues/21931)** (closed same day) — structured memory recall never scores CJK bigram body text, silently dropping the documented low-weight fallback for Chinese/Japanese/Korean.

---

## 4. Key PR Progress

1. **[#22022 — feat(worker-gateway): standalone out-of-process NAT worker gateway](https://github.com/QwenLM/qwen-code/pull/22022)** — Lets personal machines behind residential/corporate NAT connect to Managed Agent Server via the external-workspace runtime contract, without embedding pairing/outbound logic.
2. **[#22023 — feat(serve,cli): Personal NAT Worker runtime + worker-gateway client](https://github.com/QwenLM/qwen-code/pull/22023)** — The client half: outbound WebSocket pairing with HTTPS long-poll fallback, enabling users to host external workspaces securely from behind NAT.
3. **[#21921 — feat(web-shell,serve): new-session model and reasoning effort policies](https://github.com/QwenLM/qwen-code/pull/21921)** — Preview/apply/safe-clamp flow for per-session model + reasoning effort, with before/after evidence on a loopback gateway fixture.
4. **[#21520 — feat: Daemon + Managed Agent model performance monitoring](https://github.com/QwenLM/qwen-code/pull/21520)** — Adds per-route model performance comparison in the Daemon Status Metrics tab and persists recent metrics across daemon restarts.
5. **[#22020 — perf(serve): drop Express from managed worker, lazy-load tools, bound V8 memory](https://github.com/QwenLM/qwen-code/pull/22020)** — Second wave of startup slimming: replaces Express with native Node HTTP on the loopback worker, lazy tool loading, worker memory governance.
6. **[#21781 — perf(serve,core): replace O(W×P) worktree retention scans with shared runtime index](https://github.com/QwenLM/qwen-code/pull/21781)** — Targets worktree retention hot path with a shared index and idle backoff; includes before/after benchmark imagery.
7. **[#22011 — perf(serve): widen Hosted answer refresh window after 2 seconds](https://github.com/QwenLM/qwen-code/pull/22011)** — Keeps 200 ms publish window for the critical first two seconds, widening to 500 ms after; reduces DB/journal load on long streams (pairs with #21907).
8. **[#21919 — feat(web-shell): opt-in child session cascade delete and tree multi-select](https://github.com/QwenLM/qwen-code/pull/21919)** — Additive cascade-delete option on daemon + SDK, plus sidebar multi-select. Notable for being correctly opt-in.
9. **[#22021 — fix(core): recognize DeepSeek-V4 reasoning on non-native Anthropic routes](https://github.com/QwenLM/qwen-code/pull/22021)** — Fixes silent drift to Extra High/Default and clamping of `max` → `high` for DeepSeek-V4 behind non-native Anthropic proxies.
10. **[#21206 — feat(serve,sdk,web-shell): bounded daemon log viewer in Diagnostics](https://github.com/QwenLM/qwen-code/pull/21206)** — Read-only, bounded log tail endpoint + SDK client + Web Shell surface. Practical debugging win for daemon operators.

Also: **[#21372 — feat(autofix-ci): generic branch CI guard + automated Draft fix PR workflow](https://github.com/QwenLM/qwen-code/pull/21372)** — repo-agnostic branch CI watching wired through CLI, core, settings, daemon, SDK, and Web Shell.

---

## 5. Hot Discussions

No Discussions data was provided in the source payload; this section is omitted.

---

## 6. Feature Request Trends

Distilled from the issue and PR stream:

- **Managed Agent scalability & fairness** — Per-Turn session lock contention, root/tenant lock narrowing, cross-tenant batch scheduling, and journal/streaming cost reduction are now a coherent cluster of performance proposals ([#20962](https://github.com/QwenLM/qwen-code/issues/20962), [#21906](https://github.com/QwenLM/qwen-code/issues/21906), [#21907](https://github.com/QwenLM/qwen-code/issues/21907)).
- **NAT / remote worker hosting** — A clear push toward letting user-owned machines behind NAT participate in the managed runtime ([#22022](https://github.com/QwenLM/qwen-code/pull/22022), [#22023](https://github.com/QwenLM/qwen-code/pull/22023)).
- **Multi-modal generation in-core** — Requests to add built-in video generation/editing/extension (`video_gen`) to both CLI and Web Shell, with independently configurable model/endpoint/credentials ([#21691](https://github.com/QwenLM/qwen-code/issues/21691)).
- **Tool coverage under sandbox** — Bringing `web_search` / `web_fetch` into `tools.executionSandbox` so confined sessions aren't limited to a fixed allowlist ([#19255](https://github.com/QwenLM/qwen-code/issues/19255)).
- **Channel/extension breadth** — Microsoft Teams extension and hosted integration remains a requested provider gap in the channel plugin API ([#15618](https://github.com/QwenLM/qwen-code/issues/15618)).
- **Web Shell UX polish** — Artifact cards with download+preview actions, session tab reconciliation after runtime reclaim, and mobile layout fixes ([#21987](https://github.com/QwenLM/qwen-code/issues/21987), [#18911](https://github.com/QwenLM/qwen-code/issues/18911), [#21995](https://github.com/QwenLM/qwen-code/issues/21995)).

---

## 7. Developer Pain Points

- **CI failures are unattributed and noisy.** Multiple failure issues ([#20783](https://github.com/QwenLM/qwen-code/issues/20783), [#21381](https://github.com/QwenLM/qwen-code/issues/21381), [#21246](https://github.com/QwenLM/qwen-code/issues/21246)) land as "no test identified," forcing humans to dig through job logs. Combined with self-superseding provisional reports ([#15470](https://github.com/QwenLM/qwen-code/issues/15470)) and checkout-level git corruption ([#13951](https://github.com/QwenLM/qwen-code/issues/13951)), this is the top recurring frustration.
- **Build-artifact handoff timeouts** — The build-to-shard artifact download in PR CI expires on both attempts, reddening ~58 jobs without running a single test ([#16927](https://github.com/QwenLM/qwen-code/issues/16927), P1).
- **Refactor/CI coupling** — Moving `qwen serve` to its own package will silently stop AutoFix and repo hygiene from running dependent CLI tests, because package ownership resolution (`resolve-owning-packages.sh`) doesn't follow the dependency ([#21948](https://github.com/QwenLM/qwen-code/issues/21948), [#19476](https://github.com/QwenLM/qwen-code/issues/19476)).
- **Stale-tab / stale-state bugs after runtime reclaim** — Session runtime idle-unload leaves Web Shell artifact tabs pointing at gone state, producing raw ENOENT on click ([#18911](https://github.com/QwenLM/qwen-code/issues/18911)). Same class as the now-closed input-queuing bug in active Goals ([#15686](https://github.com/QwenLM/qwen-code/issues/15686)).
- **Internationalization correctness gaps** — CJK body text was silently unscored by structured memory recall ([#21931](https://github.com/QwenLM/qwen-code/issues/21931)), and Web Shell mobile styling issues persist ([#21995](https://github.com/QwenLM/qwen-code/issues/21995)). Non-English and mobile users continue to find rough edges.
- **Proxy/provider compatibility fragility** — Malformed tool calls on OpenAI-compatible proxies ([#10689](https://github.com/QwenLM/qwen-code/issues/10689)) and reasoning-effort misdetection on non-native Anthropic routes ([#22021](https://github.com/QwenLM/qwen-code/pull/22021)) show that provider-agnostic routing still needs hardening.

---

*Digest generated for 2026-12-23 from the QwenLM/qwen-code GitHub activity window.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*