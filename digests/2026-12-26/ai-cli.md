# AI CLI Tools Community Digest 2026-12-26

> Generated: 2026-12-26 01:03 UTC | Tools covered: 7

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
**Period:** 2026-12-25 → 2026-12-26 | **Sources:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tooling ecosystem is in a **mature-but-fragile operational phase**: the core agentic loop works well enough that users are now building unattended pipelines on top of it, exposing reliability, cost-accounting, and trust gaps that single-turn interactions never surfaced. Across all seven tools, the dominant complaint class is no longer "the model isn't smart enough" but **"I cannot tell what it did, what it cost, or whether it really succeeded."** Model-routing opacity (Codex), silent misclassification of output (Claude Code), and false `GOAL` success from subagents (Gemini CLI) are convergent symptoms of the same architectural immaturity. Meanwhile, holiday-week activity shows the ecosystem has real working populations — several repos are shipping patches, merging security fixes, and debating governance primitives even during a low-staffing window. The maturation trajectory is clear: the next competitive battleground is **verifiability and orchestration**, not raw capability.

---

## 2. Activity Comparison

*All seven repositories have Issues and PRs enabled. No tools in this set rely exclusively on Discussions, so no "N/A" markings are required — but note that Claude Code, Gemini CLI, Copilot CLI, Qwen Code, and OpenCode digests reported **no Discussion data** for this window, which is a reporting gap rather than channel absence.*

| Tool | Issues (hot items / total noted) | PRs updated (24h) | Discussions | Release status (24h) |
|---|---|---|---|---|
| **Claude Code** | 10 hot (traffic 7–33 comments) | 1 (closed, unmerged) | Not reported | None |
| **OpenAI Codex** | 10 hot + 2 HM (traffic 11–64) | 1 (closed, security fix) | 3 categories, 12 threads | **2 alpha builds** (`rust-v0.181.0-alpha.21/.22`) |
| **Gemini CLI** | 10 hot (traffic 3–14, several p1) | 10 (9 open, 1 closed) | Not reported | None |
| **GitHub Copilot CLI** | 10 hot (mostly open/triage) | 0 | Not reported | **3 patches** (`v1.0.130-9` → `-11`) |
| **OpenCode** | 10 hot (megathread #59387: **525 comments**) | 10 (1 merged-to-review, 9 open) | Not reported | None |
| **Pi** | 10 hot (traffic 2–28) | 10 (6 closed, 4 open) | 2 show-and-tell | **1 release** (`v1.12.0`, security patch) |
| **Qwen Code** | 10 hot + notes (bot noise: 306 & 251 comments) | 10 (all open, opened same day) | Not reported | **1 prerelease** (`bun-aot-preview-v0.31.1`) |

**Activity leaders:** OpenCode (raw engagement — 525-comment megathread), Qwen Code (PR/issue throughput), Gemini CLI and Pi (10 substantive PRs each). **Release cadence leaders:** Codex (2 alphas/day), Copilot CLI (3 patches/day). **Quietest:** Claude Code and Gemini CLI shipped nothing; Copilot CLI saw zero PR activity.

---

## 3. Shared Feature Directions

Five cross-cutting requirements appear independently in multiple communities:

### 3.1 Cost / quota transparency and fairness
Present in **Claude Code** (#120439, #120099, #118940 — unnamed limit errors, holiday reset deadline disputes), **Codex** (#68534, #68640, #69759, #70763 — 12% of a 5-hour limit consumed in seconds; broken caching on resumed sessions), **OpenCode** (#59387 megathread; #59674 persistent spend limits), and **Gemini CLI** (#19561 — ~36.6k token context baseline per turn). The common demand: *name the limit that was hit, show reset timing, and make usage accounting auditable.*

### 3.2 Subagent / multi-agent reliability and observability
Present in **Gemini CLI** (#22323 false `GOAL` on `MAX_TURNS`; #21968 agents don't invoke skills spontaneously; #22741 backgroundable agents), **Codex** (#68860 subagent launch rejected; #65305 governance RFC), **Claude Code** (#118940 multi-agent session death on limit hit), and **Qwen Code** (#22357 recovery-blocked Turn stuck indefinitely). Users increasingly run *fleets* of agents and need trustworthy per-agent status.

### 3.3 Sandbox / permission correctness across platforms
Present in **Claude Code** (#44180 Linux bwrap `allowUnixSockets` parity), **Codex** (#65878 Windows Full Access override; #64487 project vs. user deny-rule precedence), **Copilot CLI** (#5849 agent force-killed all PowerPoint processes; #5855 Ctrl+L remap), and **Gemini CLI** (#22672 discourage destructive `git reset`/`--force`). The theme: *autonomy without guardrails is a blast-radius problem, not a UX preference.*

### 3.4 Cross-surface continuity and config parity
Present in **Claude Code** (#15542 app↔CLI chat history, 👍112 — the most-upvoted issue across the entire dataset), **Pi** (#13485 Roam↔CLI `mcp.json` parity), **Codex** (#14482 named threads; discussion #70640/#70641 TUI scroll/state), and **Copilot CLI** (#5852/#5851 BYOK + non-interactive parity). Users treat CLI, desktop, and mobile as **one product with inconsistent surfaces.**

### 3.5 Protocol churn (MCP) and provider compatibility debt
Present in **Pi** (#10416 stateless MCP 2026-07-28, highest-upvoted open request; #13543 Gemini's oversized tool-call IDs), **Gemini CLI** (#24246 400 error above 128 tools), and **OpenCode** (SearXNG provider request; V1→V2 caching loss #65400). MCP and provider-spec evolution is now the **primary interop risk** for every tool.

### 3.6 CJK / IME and internationalization hardening
Present in **Pi** (at least five Roam IME issues; #13595/#13658 CJK search), **Qwen Code** (#22511 `tool_search` splits on spaces only), and **Gemini CLI** context-efficiency work. A Chinese-first project (Qwen) and a Mac-heavy one (Pi) independently hitting the same tokenization/composition gaps suggests **i18n is under-tested ecosystem-wide.**

---

## 4. Differentiation Analysis

| Dimension | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary audience** | Streaming-API builders, app-continuity users | Pro/Plus power users, agentic-loop builders | Subagent/automation users, Linux devs | Enterprise/Windows + GitHub ecosystem | Free-tier + self-hosters | Local-model + Roam desktop users | Chinese-first + Managed Agent ops |
| **Feature focus** | Chat-history continuity, sandbox parity, cost transparency | Model routing, planning/spec mode, governance | Subagent correctness, AST-aware context, sandboxing | Enterprise networking, BYOK parity, Windows reliability | Free-tier fairness, provider extensibility | MCP modernization, IME/data-integrity polish | Managed Agent control plane, web shell, packaging |
| **Technical approach** | Tight CLI↔app integration; stream-json contract | Rust core, alpha-per-day cadence, formal RFCs | AST-aware tool design; policy/workspace config | .NET/AHP agent-host protocol | TS+Rust dual transport, plugin API | Extension/hook system (`{file:}`/`{env:}` expansion) | Bun AOT, ACP/Swarm, OTel telemetry |
| **Differentiator** | Highest single-issue upvote in dataset (👍112 app history) | Fastest release cadence; governance lead | Most p1 correctness bugs owned publicly | Only fully enterprise-network-aware tool | Most honest self-diagnosis of its own pain (megathread) | Strongest extension ecosystem signals | Only Chinese-first tool with Managed Agent depth |

**Key divergences:**
- **Trust posture:** Gemini CLI and Claude Code ship *correctness* bugs that silently corrupt results (false success, misclassified thinking). Codex and OpenCode ship *accounting and routing* bugs that silently drain budgets. The failure modes are different enough to change evaluation criteria per tool.
- **Extension strategy:** Pi and OpenCode invest in plugin/hook APIs; Copilot CLI and Claude Code invest in native feature polish; Qwen Code invests in a control-plane (Swarm/ACP). These are three distinct bets on where value accrues.
- **Release philosophy:** Codex and Copilot CLI favor high-frequency alphas/patches; Gemini CLI and Claude Code favor stability with no releases this window; Pi and Qwen Code ship scoped, documented releases. Cadence correlates with churn tolerance, not quality.

---

## 5. Community Momentum & Maturity

**Momentum (engagement velocity):**
1. **OpenCode** — the 525-comment megathread (#59387) is the single strongest engagement signal in the dataset; users are self-organizing around a shared grievance. High momentum, **low trust.**
2. **Codex** — 64-comment top issue (#68860) plus 3 active discussion categories and 2 alphas/day. Highest *sustained cadence.*
3. **Claude Code** — highest upvote totals (👍112, 👍69, 👍31) on enhancement requests, indicating a large *loyal* user base willing to invest in roadmap influence.
4. **Qwen Code & Gemini CLI** — high throughput but Qwen's traffic is inflated by **bot noise** (issues #20732/#20783 hold 306 and 251 comments). Engagement here is partially artificial.

**Maturity (operational readiness):**
- **Most mature:** GitHub Copilot CLI (enterprise networking handled, though month-old proxy report #5230 shows slow long-tail), Pi (security-patch discipline, data-integrity fixes), Claude Code (large stable base, though silent-failure bugs persist).
- **Rapidly iterating but unstable:** Codex (2 alphas/day with no changelogs is a *velocity-without-verifiability* pattern), Qwen Code (10 same-day PRs, heavy test-gate churn).
- **Highest-risk maturity signal:** Copilot CLI's #5849 (agent killed unrelated PowerPoint processes) is the single sharpest example of a **permission model that permits cross-application blast radius** — a category of failure that will block enterprise adoption until resolved.

**Convergent maturity tell:** Every tool with substantive Windows users reports Windows as its reliability hotspot (Claude Code MSIX hangs, Codex Windows executor rejection, Copilot CLI UNC hangs/WSL desync, OpenCode console flashing, Gemini Wayland failures). **Cross-platform reliability is the ecosystem's most consistent technical debt.**

---

## 6. Trend Signals

**For developers building on or integrating these tools:**

1. **Treat agent success signals as untrusted.** Gemini's false `GOAL`, Claude Code's text-as-thinking, and Qwen's exit-0-with-no-output are three independent confirmations that *exit codes and status strings are not evidence.* Build external verification (file-hash checks, diff inspection) into any automation. **Reference value: high.**

2. **Budget for caching and quota regressions.** Codex's 95.6% uncached input on resumed sessions and OpenCode's V1→V2 caching loss are *silent cost multipliers.* Instrument token accounting per provider before trusting platform-reported usage.

3. **Model routing is not stable — fingerprint it.** Codex reports models fingerprinting as older versions (gpt-6-luna under gpt-6.3-astra) across multiple issues. For reproducibility-sensitive work, **log the actual serving model, not the requested one.**

4. **MCP is mid-migration.** Pi's stateless-MCP request and Gemini's 128-tool ceiling show the protocol is still settling. Pin MCP client/server versions; the interop surface is moving.

5. **Permission blast radius is the enterprise gate.** Copilot CLI's PowerPoint incident and Codex's Windows Full-Access override are previews of the compliance questions CISOs will ask. Tools with explicit, testable deny-rules will win regulated deployments.

6. **i18n is an untested growth vector.** Independent CJK tokenization bugs in Qwen Code and Pi signal that non-English users are a large, underserved segment — an opportunity for tools that invest there early.

7. **Bot-driven CI noise is a real cost.** Qwen Code's 306- and 251-comment bot issues show that *unfiltered* automation creates triage debt. For tool builders: gate provisional reports behind completion state before filing.

**Bottom line for technical decision-makers:** Capability is no longer the differentiator. **Verifiability, transparent accounting, and bounded autonomy** are the axes that will determine which of these tools survive enterprise adoption in 2027. Evaluate accordingly — demand auditable cost trails and testable permission models before committing to unattended workflows.

---

*Report compiled from 2026-12-26 community digests across seven repositories. Comment counts and upvote figures are as reported in source digests and reflect the 24-hour window; cross-tool comparisons are directional, not statistically normalized.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report

*Data source: [github.com/anthropics/skills](https://github.com/anthropics/skills) · Snapshot: 2026-12-26*

---

## 1. Top Skills Ranking

The PR list is sorted by comment count; however, the top entries expose `Comments: undefined` in the dataset, so ranking below is based on the combined attention signals available (comment count where present, recency of activity, and cross-referencing Issues that drive them).

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Scaffolds MCP servers and connections; fixes breaking `mcp>=2.0.0` API rename (`streamablehttp_client` → `streamable_http_client`) and custom header handling via `create_mcp_http_client`. | Part of a wave of MCP-related fixes (#2211, #1668) as the MCP SDK evolves. Author Kuldeeep18 also filed a Windows/runtime fix in the same family. | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Meta-skill that generates new Skills; fixes false-miss trigger evaluations, Windows subprocess `select()` failures, and runtime failure handling. | One of the most contested areas — see Issues [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383). Related PR [#1681](https://github.com/anthropics/skills/pull/1681) fixes standalone execution. | OPEN |
| 3 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro game development in Python: 2D games, pixel art, animated sprites, tilemaps, sound, input timing. | Longest-lived active PR (created 2026-03, updated 2026-12). Author kitao is the Pyxel maintainer — high credibility, slow review cycle. | OPEN |
| 4 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Spawns dev servers for browser testing; removes `shell=True` command injection risk (CWE-78). | Security-hardening PRs are recurring: cf. Issue [#492](https://github.com/anthropics/skills/issues/492) on namespace trust. | OPEN |
| 5 | **pptx / docx / pdf / xlsx (document suite)** — [#1975](https://github.com/anthropics/skills/pull/1975), [#1792](https://github.com/anthropics/skills/pull/1792), [#2212](https://github.com/anthropics/skills/pull/2212), [#2019](https://github.com/anthropics/skills/pull/2019) | Robustness fixes across Office-format skills: timeout error reporting, orphaned comment detection, `/Kids` widget handling, worksheet-scoped defined names. | High-volume maintenance cluster from repeat contributors (gerardrecinto, AdityaxDeore, reginaldalfret). | OPEN |
| 6 | **notion-spec-to-implementation + quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Transforms product/tech specs into Notion tasks with acceptance criteria; audits resumes quantitatively. | Representative of the "vertical workflow skill" trend — domain-specific, opinionated pipelines. | OPEN |
| 7 | **proofcore-contract-auditor** — [PR #1771](https://github.com/anthropics/skills/pull/1771) | Static analysis of Solidity/Rust smart contracts with cryptographic audit proofs anchored to TON blockchain. | Web3 niche entry; raises namespace/integration questions already flagged in Issue #492. | OPEN |
| 8 | **md2video-audio** — [PR #1703](https://github.com/anthropics/skills/pull/1703) | Zero-cost Markdown → MP4 pipeline with Marp slides and human-like voiceover. | Content-generation skill, adjacent to document-typography ([#514](https://github.com/anthropics/skills/pull/514)) in the "output quality" family. | OPEN |

---

## 2. Community Demand Trends (from Issues)

| Trend | Demand Signal | Key Issues |
|---|---|---|
| **Skill quality infrastructure** | Trigger-rate correctness is the single loudest complaint. `run_eval.py` reports 0% triggers, parallel workers cross-match UUIDs, Windows evals shadow skills. Users cannot trust whether a Skill works. | [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 👍7) · [#1352](https://github.com/anthropics/skills/issues/1352) · [#1383](https://github.com/anthropics/skills/issues/1383) |
| **Trust, security & namespace governance** | Community skills distributed under `anthropic/` namespace enable impersonation and elevation-of-privilege abuse. Also duplicate plugin installs inflating context. | [#492](https://github.com/anthropics/skills/issues/492) (48 comments — highest engagement in dataset) · [#189](https://github.com/anthropics/skills/issues/189) (👍9) |
| **Context efficiency** | `claude-api` eagerly injects ~156k tokens in one tool call; compact symbolic memory notation proposed. | [#1487](https://github.com/anthropics/skills/issues/1487) · [#1329](https://github.com/anthropics/skills/issues/1329) |
| **Org-wide skill sharing & lifecycle** | Users want a shared skill library instead of Slack + manual upload; also account-email change to prevent workspace loss. | [#228](https://github.com/anthropics/skills/issues/228) (👍8) · [#1143](https://github.com/anthropics/skills/issues/1143) (👍22 — highest raw upvote) |
| **Governance / reasoning quality skills** | Proposals for agent-governance safety patterns and a three-gate reasoning pipeline (calibration → adversarial review → verification). | [#412](https://github.com/anthropics/skills/issues/412) · [#1385](https://github.com/anthropics/skills/issues/1385) |
| **Skill authoring best practices** | `skill-creator` reads like human docs, not operational instructions — violates its own token-efficiency guidelines. | [#202](https://github.com/anthropics/skills/issues/202) |

---

## 3. High-Potential Pending Skills (active, unmerged)

These PRs show sustained update activity and are most likely to land:

1. **[PR #525 — pyxel](https://github.com/anthropics/skills/pull/525)** — Active for 9 months, updated 2026-12-13; by the upstream Pyxel author. Strong merge candidate once review capacity frees up.
2. **[PR #1298 — skill-creator trigger isolation](https://github.com/anthropics/skills/pull/1298)** — Addresses the most-repeated Issue cluster; updated 2026-09-16.
3. **[PR #2215 — slack-gif-creator RGB conversion](https://github.com/anthropics/skills/pull/2215)** / **[#2214 — react-resizable-panels pinning](https://github.com/anthropics/skills/pull/2214)** / **[#2212 — pdf /Kids fields](https://github.com/anthropics/skills/pull/2212)** — AdityaxDeore's trio, all updated 2026-12-22 with linked fixes (#1886, #1893, #1883).
4. **[PR #1977 — algorithmic-art wrapAround](https://github.com/anthropics/skills/pull/1977)** — Updated 2026-12-24, fixes #1897; last-touched among all sampled PRs.
5. **[PR #1742 — mcp-builder streamable_http_client](https://github.com/anthropics/skills/pull/1742)** — Fixes #1668; blocking users on `mcp>=2.0.0`.
6. **[PR #1980 — webapp-testing shell injection](https://github.com/anthropics/skills/pull/1980)** — Security fix, easy review.

Also worth watching as new capability (not fixes): **[PR #1245 — notion-spec + resume auditor](https://github.com/anthropics/skills/pull/1245)** and **[PR #1703 — md2video-audio](https://github.com/anthropics/skills/pull/1703)**.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for new Skills but for trustworthy Skill infrastructure — reliable trigger evaluation, namespace/security integrity, and context efficiency — because adoption is being throttled by the inability to verify whether existing Skills actually work or are safe to grant permissions to.**

---

# Claude Code Community Digest — 2026-12-26

## 1. Today's Highlights

The repository saw no new releases in the last 24 hours, but issue activity remains intense. The most active thread is a long-running model bug (#74558) where Fable 5's mid-turn assistant text is intermittently delivered as summarized thinking blocks, leaving turns appearing silent. A second cluster of high-engagement issues centers on holiday free-ticket/reset expirations (#120439, #120099), with users reporting that reset windows vanished a minute earlier than the documented deadline.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#74558](https://github.com/anthropics/claude-code/issues/74558)** — *Fable 5 mid-turn text blocks delivered as summarized thinking* (33 comments, 👍31). A reproducible model-layer bug on Linux/WSL2 where assistant output is silently reclassified as thinking, breaking stream-json consumers and transcripts. High engagement because it affects anyone building on the streaming API.
2. **[#120439](https://github.com/anthropics/claude-code/issues/120439)** — *Holiday free ticket expired at 16:59:59 instead of 23:59 PT* (26 comments, 👍7). Users report the reset window disappearing exactly at the stated deadline minute; strong sentiment around "bait-and-switch" billing behavior.
3. **[#120099](https://github.com/anthropics/claude-code/issues/120099)** — *Resets disappeared* (25 comments, 👍4). macOS cost/area bug where usage resets vanished; likely correlated with the holiday ticket issue and driving cost-transparency concerns.
4. **[#15542](https://github.com/anthropics/claude-code/issues/15542)** — *Access Claude App chat history from Claude Code* (24 comments, 👍112). The highest-upvoted open enhancement in this window; users want continuity between the Claude app and the CLI.
5. **[#14027](https://github.com/anthropics/claude-code/issues/14027)** — *Exit Claude with a single Ctrl+D* (22 comments, 👍69). A long-standing TUI ergonomics request; the double-press confirmation is widely disliked.
6. **[#104784](https://github.com/anthropics/claude-code/issues/104784)** — *Two-way voice-to-code* (10 comments, 👍19). Marked duplicate but still active; reflects sustained demand for voice-driven coding workflows.
7. **[#110094](https://github.com/anthropics/claude-code/issues/110094)** — *iOS push notifications never fire for Projects* (9 comments, 👍10). Project thread replies and coordinator posts don't push to iOS, breaking mobile coordination.
8. **[#77026](https://github.com/anthropics/claude-code/issues/77026)** — *Headless --json-schema array serialized as XML text* (8 comments, 👍2). Structured-output reliability bug: retries exhaust or placeholders are silently accepted — critical for CI/automation users.
9. **[#44180](https://github.com/anthropics/claude-code/issues/44180)** — *Linux bwrap: allowUnixSockets equivalent for seccomp BPF* (7 comments, 👍20). Security/sandbox parity gap between macOS and Linux; well-received by the security-conscious crowd.
10. **[#109711](https://github.com/anthropics/claude-code/issues/109711)** — *Scheduled tasks stuck at Medium model/effort* (7 comments, 👍1). Users can't pick model or effort level for desktop/claude.ai scheduled tasks.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:

- **[#54749](https://github.com/anthropics/claude-code/pull/54749)** — *feat(hookify): load rules from `~/.claude` global location* (CLOSED). Extends `hookify` to read `~/.claude/hookify.*.local.md` in addition to the project-local path, so rules can be defined once and reused across projects. Project-local rules take precedence on name collisions. Closed without merge in this window; still worth tracking for anyone maintaining cross-repo hook policies.

*(No other PRs were updated in the last 24h, so the remaining slots are omitted rather than padded.)*

## 5. Hot Discussions

No Discussion data was provided in the source; this section is omitted.

## 6. Feature Request Trends

Distilling from the issues above, the most-requested directions are:

- **Cross-surface continuity** — Access Claude App chat history from Claude Code (#15542, 👍112), and iOS/desktop parity for notifications and file links (#110094, #112106).
- **TUI/CLI ergonomics** — Single Ctrl+D exit (#14027, 👍69), fullscreen prompt pinning (#111670), and richer `AskUserQuestion` options with text fields (#111762).
- **Voice workflows** — Two-way voice-to-code (#104784) and VS Code dictation inside Dev Containers/SSH (#108598).
- **Sandbox/security parity on Linux** — `allowUnixSockets` equivalent for bwrap+seccomp (#44180, 👍20).
- **Cost/limit transparency** — Naming the exhausted limit in errors (#118940), and showing per-model usage in the tooltip (#114270).
- **Desktop UX polish** — Per-window zoom (#114068), Dock unread badge (#100738), mic mute for voice calls (#118724), and sidebar "+ New session" (#109693).

## 7. Developer Pain Points

- **Cost/limit opacity and perceived unfairness.** The holiday reset/ticket cluster (#120439, #120099) plus unnamed limit errors (#118940) and missing per-model usage in tooltips (#114270) form a consistent theme: users cannot tell *which* limit they hit or *when* it resets.
- **Silent or misclassified model output.** #74558 (text-as-thinking) and #77026 (schema violations silently accepted) both erode trust in headless/streaming pipelines — the failure mode is *quiet* rather than loud.
- **Platform parity gaps.** Linux/WSL users lack macOS-equivalent sandbox controls (#44180); Windows users hit Remote Control folder availability (#113433) and MSIX update hangs requiring reboots (#111448); iOS lacks push and link handling (#110094, #112106).
- **Stability of long-running integrations.** Chrome native host drops (#113224) and VS Code Remote Control device-key failures (#109909) force manual intervention and break unattended workflows.
- **Multi-agent session fragility.** #118940 notes that when a limit is hit, every agent in a multi-agent session stops mid-task and in-flight work is lost — a serious concern for orchestration users.
- **Desktop app performance/regressions.** Plugin panes re-rendering dozens of times per second and resetting scroll (#116129) and safety-classifier false positives halting legitimate remediation (#111652) round out the friction list.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-26

## 1. Today's Highlights

The Codex repository remains in a rapid alpha cycle, with two new `rust-v0.181.0-alpha.*` builds published in the last 24 hours. Community attention is dominated by **model routing and capacity problems** (gpt-6.3-astra/gpt-6.2-sol misrouting and fingerprinting issues), plus **accelerated usage depletion** across Plus/Pro tiers. A new security-related PR restricting rollout-log and session-index permissions was also merged in.

## 2. Releases

Two pre-release builds shipped in the last 24h — no detailed changelogs were provided beyond release names:

- **rust-v0.181.0-alpha.22** — `0.181.0-alpha.22`
- **rust-v0.181.0-alpha.21** — `0.181.0-alpha.21`

Given the alpha cadence and lack of release notes, no substantive feature/behavioral analysis is possible from the release data alone. Users should consult corresponding PRs/issues for changes.

## 3. Hot Issues

1. **[#68860](https://github.com/openai/codex/issues/68860)** — *GPT-6.3 Astra listed but native cloud subagent launch rejected.* Model appears selectable but errors out with "not supported when using Codex with a ChatGPT account." **64 comments, 42 👍** — highest-engagement issue; indicates a real break in the subagent product path.

2. **[#50771](https://github.com/openai/codex/issues/50771)** — *Codex stops or loses the task before work is done.* Long-running complaint (since Oct) about turn truncation and "continue" prompts. **36 comments, 41 👍** — points to a core agentic-loop reliability issue.

3. **[#65305](https://github.com/openai/codex/issues/65305)** — *RFC: repository-owned governance as a first-class primitive beyond AGENTS.md.* Proposal for a formal agent-lifecycle governance layer. **35 comments, 0 👍** — high discussion, low vote, suggesting design controversy.

4. **[#67455](https://github.com/openai/codex/issues/67455)** — *Account-specific "Selected model is at capacity" with 300–380s backoff; fingerprint reports gpt-6-luna under gpt-6.3-astra.* Pro account, 57 hits in one day. **26 comments** — routing/capacity bug with notable load impact.

5. **[#68534](https://github.com/openai/codex/issues/68534)** — *12% of 5-hour limit consumed within seconds on GPT-6.2 Sol Medium.* **20 comments, 7 👍** — quota accounting anomaly affecting Plus users.

6. **[#68640](https://github.com/openai/codex/issues/68640)** — *Persistent caching broken on resumed conversations: 95.6% uncached input.* VS Code extension, Plus tier. **17 comments** — directly ties cache regressions to usage depletion.

7. **[#32810](https://github.com/openai/codex/issues/32810)** — *Shared Projects missing from macOS app after update.* Long-standing (since July), **17 comments, 9 👍** — sync/state bug for collaborative features.

8. **[#14482](https://github.com/openai/codex/issues/14482)** — *Allow setting thread name at session start with `codex --name`.* **15 comments, 27 👍** — modest but high-vote UX enhancement request.

9. **[#67815](https://github.com/openai/codex/issues/67815)** — *Persistent mode on gpt-6.3-astra: 84% of turns fail with "Request blocked."* **14 comments** — severe reliability failure limiting Astra usability.

10. **[#65878](https://github.com/openai/codex/issues/65878)** — *Dot-delegated local Codex sessions override Full Access permissions on Windows.* **11 comments** — sandbox/permission inconsistency breaking autonomous workflows.

*Honorable mentions:* **[#70736](https://github.com/openai/codex/issues/70736)** (7 rounds/21 samples consistently fingerprinting as gpt-5.6-luna despite requesting Astra/Sol/Terra) and **[#69710](https://github.com/openai/codex/issues/69710)** (Astra instruction-following and global-config scope-control failures) reinforce the model-routing theme.

## 4. Key PR Progress

Only **one** PR was updated in the last 24 hours; it is already closed:

1. **[#70646](https://github.com/openai/codex/pull/70646)** — *Restrict new rollout logs and the session index to their owner on Unix* (closed, copyberry[bot]). Fixes a local-privilege leak where default `umask 022` allowed other local users to read rollout logs and session names. **Security-relevant hardening** — worth noting that no other PRs are active in the window.

*(No other PRs to report this period.)*

## 5. Hot Discussions

### Ideas
- **[#7355](https://github.com/openai/codex/discussions/7355) — Plan / Spec Mode.** Codex team's official request-for-input on planning mode. **30 comments, 42 👍** — the highest-signal design thread in the repo.
- **[#70641](https://github.com/openai/codex/discussions/70641)** — Fold routine subagent updates into a single expandable summary.
- **[#70640](https://github.com/openai/codex/discussions/70640)** — Keep scroll position when sending a follow-up while scrolled up in the TUI.

### Q&A
- **[#66591](https://github.com/openai/codex/discussions/66591)** — How to build a reliable autonomous engineering team with Claude Code + Codex. **38 comments** — top Q&A by engagement.
- **[#69050](https://github.com/openai/codex/discussions/69050)** — What do you do while a long agent task is running? (workflow/supervision patterns)
- **[#70274](https://github.com/openai/codex/discussions/70274)** — How to safely use Codex CLI on real production projects.
- **[#64076](https://github.com/openai/codex/discussions/64076)** — Windows App Server: verifying MXC/refusal and effective permissions before `command/exec`.
- **[#68340](https://github.com/openai/codex/discussions/68340)** — Independently verifying filesystem sandbox denials on macOS.

### Show and tell
- **[#70421](https://github.com/openai/codex/discussions/70421)** — Dogflooded v1.8.0: zero-dependency MCP server for AST slicing and token reduction.
- **[#70339](https://github.com/openai/codex/discussions/70339)** — MMW: verifying a project decision survives switching MCP clients.
- **[#70206](https://github.com/openai/codex/discussions/70206)** — A read-only prompt to test whether Codex can resume where Claude Code stopped.
- **[#70756](https://github.com/openai/codex/discussions/70756)** — With `[otel]` enabled, tool results carry full commands/outputs even when `log_user_prompt = false`. Privacy-relevant.
- **[#70692](https://github.com/openai/codex/discussions/70692)** — Loomfleet: running Codex CLI on a second computer.

## 6. Feature Request Trends

- **Planning / spec mode** — the most-requested single capability (Discussion #7355, Issue #65305 governance RFC).
- **Repository/agent governance primitives** beyond `AGENTS.md` (#65305).
- **Per-project config control** — e.g., disabling global/user skills while preserving repo skills (#24237); project sandbox/deny-rule isolation from user rules (#64487).
- **Hook-driven approval escalation** via `PreToolUse` `permissionDecision: "ask"` (#28437).
- **UX/ergonomics:** named threads (`codex --name` #14482), scroll preservation and subagent-summary folding (Discussions #70640, #70641).
- **Windows Computer Use improvements** — target-window-only capture, background input, no-overlay (#41323).
- **Usage/rate-limit fairness** — resets, refresh dates, and shared-quota accounting (#70667, #70763, #69759).

## 7. Developer Pain Points

- **Usage depletion and quota accounting**: A recurring cluster (#68534, #68640, #69759, #70763, #70667) reports that allowances drain far faster than expected — compounded by broken prompt caching on resumed sessions (#68640: 95.6% uncached input) and shared-quota interactions across Codex/OWL on Windows.
- **Model routing / capacity failures**: gpt-6.3-astra and gpt-6.2-sol are repeatedly reported as "at capacity," blocked, or silently **fingerprinting as older models** (luna) (#67455, #67815, #70736, #69710) — undermining trust in model selection and reproducibility.
- **Agentic-loop reliability**: Codex truncates turns, agrees to fix but stops, or loses task state mid-run (#50771), and subagent launch paths fail out of the box (#68860).
- **Sandbox / permission inconsistencies**: Platform-specific divergence (Windows Full Access override #65878; project config overriding user sandbox/deny rules #64487; Windows executor rejecting read-only commands #60582).
- **Desktop/app state bugs**: Project/sidebar threads disappearing (#32810, #18640), unsolicited navigation back to New Chat (#55329), and progress/commentary vanishing from durable transcripts (#41729).
- **Observability/privacy tension**: `[otel]` emitting full tool commands and outputs even with `log_user_prompt = false` (#70756) — a compliance risk for teams enabling telemetry.

*Reported from github.com/openai/codex for the 24-hour window ending 2026-12-26.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-26

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remains heavy on the **subagent/agent reliability** front. The most notable signal is a cluster of `priority/p1` bugs: subagents reporting false `GOAL` success after hitting `MAX_TURNS` (#22323), Wayland browser subagent failures (#21983), and a crash triggered by an output hook (#22186). Meanwhile, the maintainer team continues scaffolding longer-term agent architecture work — AST-aware file tools, tool-call timeouts, and backgroundable local agents — with steady community PR contributions arriving over the holiday window.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent reports `GOAL` success after hitting `MAX_TURNS`** *(p1, 14 comments)*
   `codebase_investigator` returns `status: "success"` despite its own output admitting it never did the analysis. This silently masks interruptions and is the highest-traffic issue today — a correctness bug for anyone trusting subagent results in automation.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** *(p2, 9 comments)*
   Proposal to let Gemini 3 lean into its native bash affinity (`grep`, `sed`, `awk`) while containing blast radius via sandboxing. A strategic direction issue for the agent execution model.

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Automatic browser session takeover and lock recovery** *(p3, 8 comments)*
   `BrowserManager` currently fail-fasts on locked profiles; users want automatic recovery. Matters for persistent browser agent workflows where orphaned processes are common.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — Assess AST-aware file reads, search, and mapping** *(p2, 7 comments)*
   EPIC exploring whether AST tooling reduces wasted turns from misaligned reads and context bloat. Ties directly to token-efficiency concerns raised elsewhere.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** *(p2, 7 comments)*
   Anecdotal but widely relatable: the model rarely invokes custom skills/subagents unless explicitly told. A behavioral/orchestration gap with direct UX cost.

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** *(p1, 5 comments)*
   Reproducible failure on Wayland desktops, another case where the subagent claims `Termination Reason: GOAL` while failing. Linux users are hit hardest.

7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model scatters tmp scripts across directories** *(p2, 4 comments)*
   Shell-restricted mode leads to stray edit scripts polluting workspaces before clean commits — a concrete reproducibility and hygiene problem.

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive agent behavior** *(p2, 4 comments)*
   Model occasionally reaches for `git reset`/`--force` when safer paths exist. Safety-adjacent and likely to grow in importance as agents take on more automation.

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** *(p2, 3 comments)*
   Tool-count ceiling breaks the agent at scale. Directly relevant to power users with large MCP/tool surfaces.

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — Output hook crashes CLI near completion** *(p1, 3 comments)*
    Reproducible crash at the end of long `get-shit-done` runs — a reliability blocker for hook-heavy workflows.

## 4. Key PR Progress

1. **[#31064](https://github.com/google-gemini/gemini-cli/pull/31064) — Fix ChatCompressionService deadlock on single-turn tool loops**
   Fixes `NOOP` deadlock and discards truncated history for `[user, functionCall, functionResponse, ...]` sequences. Important for long autonomous runs.

2. **[#31060](https://github.com/google-gemini/gemini-cli/pull/31060) — `/rewind` skips non-successful tool calls**
   Prevents rejected/cancelled/executing edits from inflating rewind stats or corrupting untouched files.

3. **[#31057](https://github.com/google-gemini/gemini-cli/pull/31057) — Preserve `/rewind` edits across chat compression**
   Keeps durable turn IDs post-compression so file edits remain revertible — complements #31064.

4. **[#31061](https://github.com/google-gemini/gemini-cli/pull/31061) — Load symlinked `.toml` policy files**
   Enables dotfile-managed policy dirs while enforcing workspace containment — useful for managed environments.

5. **[#31062](https://github.com/google-gemini/gemini-cli/pull/31062) — Handle escaped pipes in markdown tables**
   Fixes cell-splitting/truncation in CLI rendering — small but high-visibility output bug.

6. **[#31022](https://github.com/google-gemini/gemini-cli/pull/31022) — Preserve `SessionStart additionalContext` after `/clear`**
   Aligns `/clear` behavior with startup and resume paths — consistency fix for hook users.

7. **[#30993](https://github.com/google-gemini/gemini-cli/pull/30993) — Preserve ACP auth override across cache expiry**
   Keeps process-level auth overrides intact across TTL and workspace changes without mutating saved settings.

8. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) — Add per-tool-call timeout (`tools.callTimeout`)**
   Introduces bounded execution per tool call with recoverable `TOOL_CALL_TIMEOUT` — a notable safety knob.

9. **[#30910](https://github.com/google-gemini/gemini-cli/pull/30910) — Bind MCP OAuth tokens to issuing server URL**
   Security fix for token leakage across MCP servers; author re-opened after a bot auto-close.

10. **[#30924](https://github.com/google-gemini/gemini-cli/pull/30924) — Preserve oversized single-line tail in `read_background_output`**
    Fixes empty payloads and mislabeled "Full Log Output" for large single-line logs — practical for CI/debug workflows.

## 5. Hot Discussions

No discussion data was provided in the source set; this section is omitted.

## 6. Feature Request Trends

- **Subagent orchestration & observability**: backgroundable local agents ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), visible trajectories via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), subagent eval strategy ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)), and a dev/review loop example ([#22600](https://github.com/google-gemini/gemini-cli/issues/22600)).
- **Context efficiency**: AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and token-frugal surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Persistent task/memory state**: replace in-context `WriteToDo` with file-based CRUD ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836)) and shared memory / parallel subagent collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)).
- **Policy and configuration**: per-workspace policies ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)) and subagent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)).
- **Self-awareness**: agent understanding its own CLI flags, hotkeys, and self-execution ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## 7. Developer Pain Points

- **False-success reporting from subagents** — Multiple p1 issues ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323), [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) show subagents emitting `Termination Reason: GOAL` even when they failed or ran out of turns. This undermines trust in automated pipelines.
- **Agent not invoking skills/subagents spontaneously** ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)) — users must prompt explicitly, defeating the point of discoverable agent capabilities.
- **Workspace pollution from shell-only mode** ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) — stray edit scripts and temp files complicate clean commits.
- **Crashes and hangs at critical moments** — output hooks near completion ([#22186](https://github.com/google-gemini/gemini-cli/issues/22186)) and interactive prompts like Vite's ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)).
- **Scaling ceilings** — tool-count 400 errors above 128 tools ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) and context baseline ~36.6k tokens/turn ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Safety regressions in destructive commands** ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) — occasional `git reset`/`--force` in cases where safer alternatives exist.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-26

## 1. Today's Highlights

The Copilot CLI team shipped three rapid-fire patch builds (`v1.0.130-9` through `-11`), headlined by a new `COPILOT_GITHUB_MCP_TOKEN` env var for independently authenticating the built-in GitHub MCP server, plus meaningful Windows startup/resume performance work. On the issue tracker, attention is concentrated on Windows reliability: an unreachable NAS `trustedFolders` path causing startup hangs (#5856), AHP session persistence failures (#5853), and flaky WSL remote-host session state (#5854) all surfaced within 24 hours.

## 2. Releases

Three releases landed in the last 24h:

- **[v1.0.130-11](https://github.com/github/copilot-cli/releases)**
  - *Improved:* First response begins sooner after startup; large sessions resume faster on Windows.
  - *Fixed:* `/restart` now correctly starts the replacement CLI when a session on an AHP host is removed during runtime shutdown.

- **[v1.0.130-10](https://github.com/github/copilot-cli/releases)**
  - *Added:* `COPILOT_GITHUB_MCP_TOKEN` lets you authenticate the built-in GitHub MCP server separately from Copilot requests — useful for scoped token hygiene and enterprise setups.
  - *Improved:* Retains more conversation history when attaching short WAV/MP3 clips with readable duration metadata (GPT-6.3 Astra); session start/resume improvements.

- **[v1.0.130-9](https://github.com/github/copilot-cli/releases)**
  - General fixes and changes (changelog terse).

## 3. Hot Issues

1. **[#5856 — Startup hangs when `trustedFolders` contains an unreachable path (Windows)](https://github.com/github/copilot-cli/issues/5856)** *(OPEN, triage)* — A UNC path to an offline NAS blocks startup entirely, and `COPILOT_OFFLINE=true` doesn't rescue it. High-impact for anyone with network-attached config paths; 2 comments already.

2. **[#5849 — Agent force-killed all PowerPoint processes, user lost unsaved work](https://github.com/github/copilot-cli/issues/5849)** *(OPEN, permissions/tools)* — The agent terminated *all* PowerPoint instances to free a COM lock, destroying unrelated user work. A serious blast-radius incident worth watching for permission-model hardening.

3. **[#5853 — AHP session becomes non-resumable after `toolOutputPersistenceFailed` (os error 5)](https://github.com/github/copilot-cli/issues/5853)** *(OPEN, triage)* — Windows access-denied errors during tool-output persistence silently strand sessions. Correlates suspiciously with the `/restart` fix in v1.0.130-11.

4. **[#5854 — WSL remote session stuck on "Thinking"/"Background" after turn ends](https://github.com/github/copilot-cli/issues/5854)** *(OPEN, triage)* — UI state desync in the Windows app against WSL hosts; only a window refresh clears it. Impacts remote-dev workflows.

5. **[#5852 — BYOK: `copilot -p` emits no `assistant.reasoning_delta`](https://github.com/github/copilot-cli/issues/5852)** *(OPEN, non-interactive/models)* — Reasoning text arrives and is stored in the message payload but never streamed under `responses` wire API. Breaks reasoning-aware UIs and log tooling.

6. **[#5851 — Stable 1.0.129 emits reasoning-less synthetic `read_powershell` turn; DeepSeek thinking fails](https://github.com/github/copilot-cli/issues/5851)** *(OPEN, non-interactive/models/tools)* — HTTP 400 after background shell completion in VS Code Agent Host BYOK. The reporter notes 1.0.129's changelog claimed this fixed — regression or incomplete fix.

7. **[#5855 — Allow disabling/remapping Ctrl+L (clear screen)](https://github.com/github/copilot-cli/issues/5855)** *(OPEN, triage)* — Small but frequently-requested UX escape hatch: accidental screen wipes with no config option as of 1.0.129.

8. **[#5230 — `web_fetch` fails DNS validation in proxy-only environments](https://github.com/github/copilot-cli/issues/5230)** *(CLOSED)* — Corporate proxy setups where local DNS can't resolve public hosts break `web_fetch` despite a working CONNECT proxy. Closed after ~2 months — worth confirming the resolution applies broadly.

9. **[#5858 — MCP servers fail to start: "Shared writer storage I/O failed"](https://github.com/github/copilot-cli/issues/5858)** *(OPEN, triage)* — Fresh report, zero comments, but MCP startup failure blocks a core extensibility path. Watch for reproduction details.

10. **[#5854 vs #5853 cross-signal](https://github.com/github/copilot-cli/issues/5854)** — Both open Windows/AHP reliability issues in one day suggest the agent-host protocol layer needs attention; the v1.0.130-11 restart fix may be the first stitch.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (0 items). Nothing to report — likely a holiday-week lull.

## 5. Hot Discussions

No Discussion data was provided. Section omitted.

## 6. Feature Request Trends

- **Permission/agent blast-radius controls** — #5849 (agent killing unrelated OS processes) and #5855 (disable/remap Ctrl+L) both point at users wanting tighter, more predictable control over what the CLI can touch and how the TUI behaves.
- **Non-interactive / BYOK parity** — #5851 and #5852 both demand that structured reasoning streams work consistently across `-p` mode, `responses` wire API, DeepSeek, and the VS Code Agent Host SDK, not just the happy path.
- **Resilient startup & session lifecycle** — #5856 and #5853 ask for graceful degradation (unreachable trusted folders shouldn't hang; persistence failures shouldn't strand sessions).
- **Proxy/enterprise networking correctness** — #5230 highlights demand for tool-level network behavior that respects corporate proxy reality.

## 7. Developer Pain Points

- **Windows is the reliability hotspot this cycle:** startup hangs from unreachable UNC paths (#5856), `os error 5` persistence failures (#5853), WSL remote session state desync (#5854), and AHP restart edge cases (fixed in v1.0.130-11).
- **Streaming/protocol inconsistencies in BYOK and non-interactive modes** cause silent data loss (reasoning never emitted) and hard HTTP 400s, with changelog claims not matching observed behavior (#5851, #5852).
- **Agent autonomy without guardrails** — the PowerPoint incident (#5849) is the sharpest example of an agent taking destructive remediation without user consent.
- **Enterprise network friction** persists long enough to generate months-old, still-relevant reports (#5230).
- **TUI customization gaps** — even trivial shortcuts like Ctrl+L lack opt-outs, accumulating paper cuts for daily interactive users (#5855).

*Digest generated from github.com/github/copilot-cli data for 2026-12-26.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-26

## 1. Today's Highlights

The free-tier quota system remains the dominant source of community friction, with the master tracking issue (#59387) now exceeding 520 comments and spawn-overflowing into dozens of duplicate reports throughout the week. On the engineering side, maintainers closed a batch of provider/transport bugs (Gemini continuation loops, WebSocket pool hangs, OpenAI Chat tool-call ID handling) while fresh reports surfaced around Claude session memory retention and Windows console flashing. No new releases shipped in the last 24 hours.

## 2. Releases

No releases in the last 24 hours.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387)** — *[zen] Free tier issues: read this first* — The canonical megathread for free-tier quota failures (reset timers that never fire, "Free usage exceeded" on unused accounts). **525 comments, 37 👍** — the highest-traffic issue in the tracker and the de facto pulse of user sentiment.

2. **[#52266](https://github.com/anomalyco/opencode/issues/52266)** — *Windows: every spawned console process flashes a black window* — A re-report of two prior issues (#22414, #31629) that regressed. ~1 window/sec on `git.exe` due to missing `CREATE_NO_WINDOW`. **36 comments, 20 👍** — a long-standing platform polish gap.

3. **[#16218](https://github.com/anomalyco/opencode/issues/16218)** — *Model repeats the same response in a loop* — Closed after 20 comments. Classic streaming/stop-token failure where the model never terminates.

4. **[#57985](https://github.com/anomalyco/opencode/issues/57985)** — *Adding a git remote changes the project ID and hides earlier sessions* — Reproduced. Sessions are not deleted but become invisible under the new project ID. Data-integrity-adjacent and worth watching.

5. **[#76221](https://github.com/anomalyco/opencode/issues/76221)** — *"Upstream response was not valid JSON" during a model request* — New v2 provider bug on Windows; logs omit HTTP status/body, making diagnosis hard.

6. **[#76259](https://github.com/anomalyco/opencode/issues/76259)** — *Go blocks free models after daily quota reset while weekly quota remains exhausted* — Active Go subscribers report losing free-model access; overlapping with the megathread.

7. **[#74577](https://github.com/anomalyco/opencode/issues/74577)** — *High idle GPU use on M1 Pro* — Windows over 8 MiB redraw every frame, even for a blinking caret. A perf regression with clear reproduction.

8. **[#65400](https://github.com/anomalyco/opencode/issues/65400)** — *V1→V2 migration silently drops prompt caching for OpenAI-compatible Claude endpoints* — Silent cost regression; `cache_control` breakpoints stop being sent. Important for anyone on compatible endpoints.

9. **[#76267](https://github.com/anomalyco/opencode/issues/76267)** — *claude-agent folder stays in memory after unload* — 2–4 GB leak reported on busy days with worktree-per-task workflows. Already has a fixing PR (#76272) merged into review.

10. **[#59674](https://github.com/anomalyco/opencode/issues/59674)** — *Feature: persistent model-spend limits for sessions* — A recurring ask from users running unattended agents; low comments but high strategic value.

## 4. Key PR Progress

1. **[#76272](https://github.com/anomalyco/opencode/pull/76272)** — *fix(core): release a location's Claude sessions when it unloads* — Closes #76267; frees the shared `ClaudeSessions.registry()` on detach. Direct memory-leak fix.

2. **[#76264](https://github.com/anomalyco/opencode/pull/76264)** — *fix(ai): stop Gemini continuation looping on empty or repeated tokens* — Closes #76257; guards unconditional `continuationToken` resend in both TS and Rust transports.

3. **[#76261](https://github.com/anomalyco/opencode/pull/76261)** — *fix(ai-rs): WebSocket pool hangs, idle timeout, and fallback races* — Five transport bugs aligned to the TS implementation.

4. **[#76256](https://github.com/anomalyco/opencode/pull/76256)** — *fix(ai-rs): preserve split chat tool-call IDs and fix freeform Lark escaping* — Closes #76255; parity fix for OpenAI Chat stream decoder.

5. **[#76069](https://github.com/anomalyco/opencode/pull/76069)** — *feat(plugin): expose trusted session location* — New `ctx.session.location({ sessionID })` for privacy plugins. Related to #53019.

6. **[#76068](https://github.com/anomalyco/opencode/pull/76068)** — *feat(core): expand variables in Markdown agent prompts* — `{file:...}` and `{env:...}` expansion with file watching. Follow-up to #34964.

7. **[#69238](https://github.com/anomalyco/opencode/pull/69238)** — *chore(core): drop the Trinity system prompt override* — Cleanup for deprecated Trinity models; consolidates on the shared base prompt.

8. **[#68799](https://github.com/anomalyco/opencode/pull/68799)** — *refactor(core): release stale REPL, Claude session, and live step entries* — Broader registry-retention cleanup than #76272; may partially overlap.

9. **[#68159](https://github.com/anomalyco/opencode/pull/68159)** — *fix(core): settle announced MCP tool changes before the next step* — Waits for scheduled tool refresh on successful calls. Closes #64117.

10. **[#74174](https://github.com/anomalyco/opencode/pull/74174)** — *docs: change license to MITNC-1.0 (MIT + No Claude)* — A contentious community/licensing PR, still open. Worth a read for those tracking OSS-license debates.

## 5. Hot Discussions

No Discussions data was provided for this window.

## 6. Feature Request Trends

- **Quota and spend visibility** — Persistent model-spend limits (#59674), backup/restore of OpenCode data (#63922), and honest quota reset messaging.
- **Provider extensibility** — Built-in SearXNG search provider (#58406); exposing providers/models over `opencode serve` to remote clients (#76269).
- **Desktop and tooling ergonomics** — Well-known-address login from desktop (#76270), AppImage JSON manifest for Linux installs/updates (#76263), revert-conversation-without-reverting-files (#76245), persistent TUI tool expansion defaults (#70691).
- **Internationalization** — Galician (`gl`) translation for V2 (#66581).
- **Plugin/system prompt tooling** — Markdown variable expansion (#76068), trusted session location for privacy plugins (#76069).

## 7. Developer Pain Points

- **Free-tier quota messaging is the #1 frustration.** Reset times that never materialize, contradictory paid/free states, and duplicate reporting channels (#59387, #76259, #76250, #76236). Pending-close tagging suggests maintainers are aware.
- **Silent regressions across the V1→V2 boundary.** Prompt caching loss (#65400) and disappearing sessions after `git remote add` (#57985) are both silent, high-impact classes of bug.
- **Memory leaks in long-lived server processes.** Recurring theme across #76267, #76228, #68799 — worktree-per-task workflows magnify the impact.
- **Windows platform rough edges.** Console flashing (#52266) and provider-layer failures (#76221, #76218) dominate the Windows issue stream.
- **GPU/idle performance on Apple Silicon.** #74577 shows retained-texture cap behavior isn't well-tuned for common M1 Pro window sizes.
- **Provider resilience and error classification.** #76229 (UnknownProvider retried 10× triggering suspensions) and #76249 (module-level goal lock stalling Cloudflare isolates) point to classification and isolation issues that can have account-level consequences.

*Digest generated from github.com/anomalyco/opencode activity for 2026-12-26.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-26

## 1. Today's Highlights

Pi shipped **v1.12.0**, a maintenance release that fixes a moderate ReDoS in version-range parsing (via `semver` 7.8.6) and cleans up MCP install descriptions plus Google AI Ultra sign-in error copy. The issue tracker is dominated by **Pi Roam** polish work: a large batch of IME/Enter-key, caret positioning, and scroll-behavior fixes landed or closed, alongside continued CJK search improvements. Meanwhile, MCP evolution remains a live theme, with dual-era stateless MCP support (2026-07-28) still the most upvoted open request.

---

## 2. Releases

### v1.12.0
- **Changed:** Radius MCP install description; Google AI Ultra expired/invalid sign-in errors now say "Please sign in again" instead of "Run /login to sign in again."
- **Fixed:** Moderate ReDoS in version range parsing by updating `semver` to 7.8.6 ([GHSA advisory](https://github.com/earendil-works/pi)).

A small, security-and-UX-focused patch release — no breaking changes.

---

## 3. Hot Issues

1. **[#10256 [CLOSED] Terminal color query replies leak into the prompt (mintty/ConPTY)](https://github.com/earendil-works/pi/issues/10256)** — 28 comments, 4 👍. A high-traffic regression where terminal color query responses (`rgb:...`) leaked into the prompt and BEL opened the external editor on Windows. Long-running investigation; regression vs. 0.87.1. **Why it matters:** raw terminal escape handling is a recurring source of platform-specific breakage.

2. **[#10416 [OPEN] Support Stateless MCP (2026-07-28)](https://github.com/earendil-works/pi/issues/10416)** — 7 comments, 10 👍 (highest upvoted). Requests dual-era support in `pi-mcp` for the latest MCP spec over stdio and Streamable HTTP while keeping existing servers working. **Why it matters:** MCP protocol churn is the biggest interop risk for Pi's tool ecosystem.

3. **[#13467 [OPEN] Pi Roam macOS: cannot type Vietnamese in the chatbox](https://github.com/earendil-works/pi/issues/13467)** — 9 comments. macOS Simple Telex input method produces no Vietnamese text in the composer. **Why it matters:** IME handling is the single most-reported Roam defect class this cycle.

4. **[#13543 [OPEN] Roam request tools fail with "expected at most 400 characters" on Gemini models](https://github.com/earendil-works/pi/issues/13543)** — 3 comments. OpenAI-compatible Gemini endpoints append encrypted thought signatures to tool-call IDs, blowing past Roam's 400-char `toolCall` cap. **Why it matters:** a real cross-provider compatibility bug with a clear root cause.

5. **[#13608 [OPEN] Adding model variants makes a working OpenAI provider ask for sign-in again](https://github.com/earendil-works/pi/issues/13608)** — 4 comments, in-progress. Provider auth state gets invalidated mid-session after model-picker edits. **Why it matters:** auth-state fragility directly disrupts active sessions.

6. **[#13485 [OPEN] roam: mcp.json should support headers and a fixed OAuth client](https://github.com/earendil-works/pi/issues/13485)** — 5 comments, 3 👍. Requests parity between Roam's and CLI's `mcp.json` so servers can be managed declaratively, including `!command` header values. **Why it matters:** signals demand for config parity across Pi surfaces.

7. **[#13692 [CLOSED] OpenAI requests time out behind HTTPS_PROXY unless NODE_USE_ENV_PROXY=1](https://github.com/earendil-works/pi/issues/13692)** — 2 comments. Roam backend inherits `HTTPS_PROXY` but Node doesn't honor it by default. **Why it matters:** enterprise/proxied environments are underserved.

8. **[#13595 [CLOSED] Roam can't find Chinese words in message search](https://github.com/earendil-works/pi/issues/13595)** — 4 comments. Queries like `分数` return nothing. Paired with PR #13658 for a fix. **Why it matters:** CJK tokenization/search gaps affect a large user segment.

9. **[#13676 [CLOSED] pi-tui blocks the event loop in n_tty_write under output backpressure](https://github.com/earendil-works/pi/issues/13676)** — 2 comments. Synchronous `process.stdout.write()` freezes the TUI when a TTY stops consuming output. **Why it matters:** a genuine architecture-level freeze risk in the core TUI.

10. **[#13504 [CLOSED] Roam macOS: `npm:` plugin installs fail — bundled runtime has no npm](https://github.com/earendil-works/pi/issues/13504)** — 4 comments. The desktop app bundles Node but not npm and doesn't fall back to `PATH`. **Why it matters:** plugin installation is core to extensibility.

---

## 4. Key PR Progress

1. **[#12969 [CLOSED] feat(coding-agent): name the model in the system prompt](https://github.com/earendil-works/pi/pull/12969)** — Adds a `<model>` section (name, id, provider) before `<cwd>`, including with custom prompts. Improves model self-awareness and debuggability.

2. **[#13684 [CLOSED] feat(coding-agent): hook interface — additionalContext and handler timeouts](https://github.com/earendil-works/pi/pull/13684)** — First slice of an extension hook system enabling context injection and slow external processes without hanging sessions. A significant extensibility unlock.

3. **[#13554 [OPEN] fix(pi-roam): ignore IME Enter/Escape across input fields](https://github.com/earendil-works/pi/pull/13554)** — Handles `isComposing || keyCode === 229` across remaining Roam input/pane handlers. Directly addresses the top IME complaint class.

4. **[#13658 [OPEN] fix(pi-roam): match CJK words inside name runs](https://github.com/earendil-works/pi/pull/13658)** — Splits CJK runs from adjacent Latin text in `fold.ts`; no DB migration. Fixes #13595-class search failures.

5. **[#13667 [CLOSED] fix(pi-roam): bump elanor-react to 0.3.3](https://github.com/earendil-works/pi/pull/13667)** — Fixes the macOS caret bug (`Cool` → `oolC`), resolving #13618.

6. **[#13390 [CLOSED] fix(pi-roam): unanswered history traversal no longer blocks later sheets/links](https://github.com/earendil-works/pi/pull/13390)** — Fixes iPhone Safari where top-bar controls stop responding. Mobile-UI reliability.

7. **[#11957 [OPEN] fix(coding-agent): report already-declared MCP tools in tool_search](https://github.com/earendil-works/pi/pull/11957)** — `tool_search` now ranks already-active MCP tools instead of returning "No matching tools found." Improves weaker-model behavior.

8. **[#13679 [CLOSED] fix(roam-mac): stale pointer answer must not lose a press to a drag](https://github.com/earendil-works/pi/pull/13679)** — Fixes intermittent dropped first clicks on page controls in Pi Roam.app.

9. **[#13660 / #13661 [CLOSED] Roam durable edit corrupts non-UTF-8 text / rewrites line endings](https://github.com/earendil-works/pi/issues/13660)** — Two related data-integrity fixes: Windows-1252 corruption (`café` → `caf`) and mixed line-ending rewrites outside the match. **High severity for anyone editing non-UTF-8 or CRLF files.**

10. **[#13691 [CLOSED] Roam: content-hash tokens.css and Niphra font URLs](https://github.com/earendil-works/pi/issues/13691)** — Adds content-based cache busting so browsers don't serve stale assets after Roam updates.

---

## 5. Hot Discussions

**Show and tell**

- **[#13241 Built on Pi: pi-stack — a virtual-memory runtime for small-context local models](https://github.com/earendil-works/pi/discussions/13241)** — 2 👍. A self-hosted stack of Pi extensions plus a thin runtime layer that keeps local coding agents working across hours-long sessions. Notable as a real-world, long-session local-model workflow built entirely on Pi extensions.
- **[#13678 Show & Tell: riglint v0.2.1 — static/runtime-trace auditor for Context Tax, EN+CJK Skill collisions & cross-agent drift](https://github.com/earendil-works/pi/discussions/13678)** — 1 👍. Zero-dependency auditor shipped as a Pi package, covering `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, MCP configs, and multi-agent setups.

*No dedicated Ideas or Q&A discussions were updated in the last 24h.*

---

## 6. Feature Request Trends

- **MCP modernization & parity:** Dual-era/stateless MCP (2026-07-28) support (#10416) and Roam `mcp.json` parity with CLI (headers, `!command`, fixed OAuth client, #13485) are the clearest roadmap signals.
- **Internationalization / IME hardening:** Vietnamese, Chinese, and general IME composition handling dominate Roam requests — Enter-to-commit, caret placement, and CJK search (#13467, #13470, #13671, #13595, #13658).
- **Provider/model configurability:** Persistent reasoning modes (GPT-6.3 Astra, #13065) and richer model variants (#13608) point to demand for finer model controls.
- **Enterprise networking:** Proxy support (#13692) and credential-command safety (#13038, where `pi --help` executed credential shell commands) highlight needs for controlled environments.
- **Extension/hook surface:** The hook interface (#13684) and requests for documented plugin patterns (#13662, #13668) show growing investment in the extension ecosystem.

---

## 7. Developer Pain Points

1. **IME handling is the top Roam complaint class.** At least five separate issues (#13467, #13470, #13671, #13618, plus PR #13554) cover Enter sending mid-composition, caret misplacement, and missing text. The `isComposing`/`keyCode 229` pattern is now well understood but must be applied consistently across every input handler.
2. **Durable edit data integrity.** Non-UTF-8 corruption (#13660) and line-ending rewrites (#13661) silently alter files outside the edit target — a serious trust issue for a coding agent. The related coding-agent fix (#11751) hadn't propagated to Roam.
3. **Platform-specific terminal/UI regressions.** Terminal escape leakage on mintty/ConPTY (#10256), pi-tui event-loop blocking under TTY backpressure (#13676), and WebKit scroll jumps (#13531) show OS/terminal diversity remains a persistent testing gap.
4. **Auth-state fragility.** Providers spontaneously requiring re-sign-in after model-picker edits (#13608) and self-demotion lockouts in Share (#13687) erode confidence in session continuity.
5. **Cross-provider compatibility debt.** Gemini's oversized tool-call IDs breaking Roam's 400-char cap (#13543) and malformed Google/Neon responses without retry (#12987) reflect the cost of supporting many providers against an evolving spec.
6. **CJK search and asset caching** round out the "polish" backlog — small individually, but high-frequency and visible to a large non-English user base.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-26

## 1. Today's Highlights

A new `bun-aot-preview-v0.31.1` prerelease expands the Bun AOT preview to Linux arm64 and a signed/notarized macOS arm64 build, following the Stage 2 packaging work tracked in #21902. The Manage Agent area is the busiest surface: extension packages containing `workflows` are now accepted at import (with explicit refusal reasons), while resilience issues around hosted hooks, Turn recovery, and CI fault gates continue to draw heavy traffic. CI bot reports still dominate the issue tracker, with two long-running main-CI failures (#20732, #20783) each accumulating 250+ comments.

## 2. Releases

**`bun-aot-preview-v0.31.1`** (prerelease, opt-in)
- Bun AOT preview archives built from commit `283d97156aa` (CLI `0.31.1`, Bun `1.5.0`).
- Platforms: **Linux x64 (glibc)**, **Linux arm64 (glibc)**, and **macOS arm64** (Apple Developer ID Hardened Runtime, signed and notarized).
- Uses an isolated `bun-aot-pr…` channel so it does not interfere with standard installs.
- Context: this is the multi-platform expansion phase of [Issue #21902](https://github.com/QwenLM/qwen-code/issues/21902) (Bun AOT Stage 2: updater integration, CI guardrails, archive size, multi-platform).

## 3. Hot Issues

1. **[#20783 — Main CI failed: E2E Tests — no test identified](https://github.com/QwenLM/qwen-code/issues/20783)** (OPEN, 251 comments) — A week-old provisional CI failure report still open and updated today. The sheer comment volume suggests repeated bot re-evaluation without resolution; a signal that E2E flake triage is not converging.
2. **[#20732 — Main CI failed: Qwen Code CI — no test identified](https://github.com/QwenLM/qwen-code/issues/20732)** (CLOSED, 306 comments) — The highest-traffic issue in the window, finally closed after 11 days. Exemplifies the bot-report noise problem: provisional reports filed before the tip run completes.
3. **[#21296 — Managed Agent gate: HostedAutomationFaultGatesIT.fg11bHarnessStoreFaultsNeverRunTwiceOnMySql](https://github.com/QwenLM/qwen-code/issues/21296)** (OPEN, 22 comments) — A persistent MySql fault-gate failure across multiple pushes, indicating a real determinism problem in hosted automation rather than flake.
4. **[#22449 — Managed Agent gate: HostedAutomationSpringCrashIT.fg11f2PublisherDeathBeforeWriteRefusesOnMySql](https://github.com/QwenLM/qwen-code/issues/22449)** (CLOSED, 19 comments) — Closed same-day; part of the FG11 fault-gate family. Paired with PR #22515 which stabilizes its wait behavior.
5. **[#15750 — test(managed-agent): Stage F residual fault-gate cells carried over from FG6-FG13](https://github.com/QwenLM/qwen-code/issues/15750)** (OPEN, P3, 12 comments) — Long-lived tracker consolidating outstanding fault-gate cells; updated today, showing the multi-agent test matrix is still being drained.
6. **[#21902 — Bun AOT Preview Stage 2: updater integration, CI guardrails, archive size, multi-platform expansion](https://github.com/QwenLM/qwen-code/issues/21902)** (CLOSED, P3, 11 comments) — Directly ties to today's release; closure coincides with the arm64/macOS expansion shipping.
7. **[#21173 — Endless authentication loop: browser opens a new login tab every two minutes](https://github.com/QwenLM/qwen-code/issues/21173)** (OPEN, P2, 5 comments) — High-frustration UX bug in the desktop app; notable for its candid tone and the fact it has survived several releases.
8. **[#22357 — Managed Agent: a recovery-blocked Turn can stay active indefinitely even when event pushes succeed](https://github.com/QwenLM/qwen-code/issues/22357)** (OPEN, P2, 4 comments) — A concrete stuck-session repro (11-minute window, repeated journal cursor) from an active Managed Agent contributor; likely high-severity for hosted sessions.
9. **[#22511 — tool_search finds almost nothing for Chinese queries, because it splits at spaces only](https://github.com/QwenLM/qwen-code/issues/22511)** (OPEN, P2, 3 comments) — Clean root-cause report against `tokenize()` in `packages/core/src/tools/tool-search.ts`; directly affects CJK users of a Chinese-first project.
10. **[#22399 — Custom provider models show 128K context and hide Vision in /model picker](https://github.com/QwenLM/qwen-code/issues/22399)** (OPEN, P2, 3 comments) — 1.x preview regression where user-configured `contextWindow`/`capabilities` in `~/.qwen/settings.json` are ignored by the model selector.

**Also worth noting (closed, quick-turnaround):** [#22439 — GPT-6 models get legacy GPT fallback limits (128K/16K)](https://github.com/QwenLM/qwen-code/issues/22439), [#15328 — Headless run exits 0 with no output when truncated by output limit](https://github.com/QwenLM/qwen-code/issues/15328), [#17332 — Auto mode: multiple approval requests render only one dialog, freezing the batch](https://github.com/QwenLM/qwen-code/issues/17332) (P1).

## 4. Key PR Progress

1. **[#22520 — feat(managed-agent): Import extension packages that contain workflows](https://github.com/QwenLM/qwen-code/pull/22520)** (OPEN, opened today) — Managed Agent now accepts extension packages declaring `workflows`; Skills, MCP servers and Hooks function, while workflows are explicitly non-executing and disclosed to the user at preview and install time.
2. **[#22519 — fix(managed-agent): Return why a package was refused](https://github.com/QwenLM/qwen-code/pull/22519)** (OPEN, today) — Companion change: error envelopes for refused import/preview/source-import now carry an optional `reasons` list (e.g. `["manifest.workflows: unsupported"]`). Together with #22520 this addresses [Issue #22290](https://github.com/QwenLM/qwen-code/issues/22290).
3. **[#22020 — perf(serve): drop Express from managed worker, lazy-load tools per call, bound worker V8/runtime memory](https://github.com/QwenLM/qwen-code/pull/22020)** (OPEN) — Second wave of startup slimming: replaces Express with a minimal native Node HTTP router on the runtime worker's loopback server and CSI file worker, plus per-call tool lazy-loading and memory governance.
4. **[#21874 — feat(managed-telemetry): unify managed-local per-request telemetry via OpenTelemetry](https://github.com/QwenLM/qwen-code/pull/21874)** (OPEN) — Part 2 of 2 (after merged #21300); consolidates per-request observability onto OTel with **zero** changes to the Java server, OpenAPI contract, or core DB tables.
5. **[#22147 — feat(tasks): guide background shell waits and preserve outcomes across daemon shutdown](https://github.com/QwenLM/qwen-code/pull/22147)** (OPEN) — Background shell results now distinguish exit vs. signal vs. daemon shutdown; task details surface e.g. **Signal 15** beside the PID.
6. **[#22471 — feat(serve): expose Swarm snapshots and updates through ACP and the SDK](https://github.com/QwenLM/qwen-code/pull/22471)** (OPEN) — Connects ACP sessions to Swarm activation, worker approvals, coordinator wake notifications and resume; adds read-only snapshots with incremental refresh and open TS daemon clients.
7. **[#22161 / #21898 — feat(serve): add scheduled task webhook triggers, delivery logs, and starter templates](https://github.com/QwenLM/qwen-code/pull/21898)** (OPEN) — Scheduled-task webhooks with two-arm visual verification evidence (Chromium, baseline vs. PR commits).
8. **[#22299 — feat(web-shell): call local Codex in a Qwen chat and stream progress](https://github.com/QwenLM/qwen-code/pull/22299)** (OPEN) — Stack 2/2 on top of #22292; enables invoking a local Codex instance inside a Qwen Web Shell chat with streamed progress.
9. **[#21785 — perf(serve,core): direct single-call GraphQL PR decision, SWR/ETag read routes, and bindings scan cache](https://github.com/QwenLM/qwen-code/pull/21785)** (OPEN) — PR-decision latency work with before/after screenshots from v0.30.9; combines a single GraphQL call, SWR/ETag caching on read routes, and a bindings scan cache.
10. **[#22512 — fix(serve): resolve unmaterialized reserved Conversations root parents](https://github.com/QwenLM/qwen-code/pull/22512)** (OPEN) — The reserved Conversations root check now resolves the nearest existing ancestor before comparing paths, fixing a false-positive rejection for intentionally unmaterialized roots.

**Quick-turnaround fix worth flagging:** [#22517 — Restore focus to session menu after closing Bind PR](https://github.com/QwenLM/qwen-code/pull/22517) and [#22475 — clear CSV copy confirmation on scope reset](https://github.com/QwenLM/qwen-code/pull/22475) are small, correct accessibility/state-teardown fixes landing within a day.

## 5. Hot Discussions

No Discussions data was provided for this window; this section is omitted.

## 6. Feature Request Trends

Distilled from the 50 issues and 20 PRs in the window:

- **Managed Agent as the dominant roadmap:** extension-packaged workflows (#22290, #22520, #22519), cloud-native JSONL session import up to 1 GiB (#21529), per-request OTel telemetry (#21874), Swarm/ACP snapshots (#22471), and startup/memory slimming (#22020). A large fraction of active engineering is consolidating the Managed Agent control plane and its test gates.
- **Web Shell depth and polish:** quote-and-jump reply selection (#22188), moving worktree sessions across workspaces (#22183), daemon log viewer in Diagnostics (#21206), `prepareSubmit` control over `UserPromptSubmit` input (#15028), event-inbox sync with PR/CI handling (#22453), and lazy worktree checkout (#22465).
- **Multilingual integrity:** CJK tokenization in `tool_search` (#22511) is the clearest new functional request — a real gap for a Chinese-first tool.
- **Document generation output:** #14616 asks for native authoring/export of `.docx`/`.xlsx`/`.pptx`/`.pdf` (Qwen Code can already *render* them, not *make* them).
- **Protocol packaging:** #21209 proposes one shared ACP wire-contract package for `qwen serve`, the ACP bridge, and clients — a refactor request with clear architectural motivation.
- **Packaging/performance:** Bun AOT Stage 2 (#21902) and the arm64/macOS release show continued investment in distribution footprint and startup latency.

## 7. Developer Pain Points

1. **CI bot noise is the top complaint in practice.** Two bot-filed issues hold 306 and 251 comments (#20732, #20783), and nearly every top-30 issue is a `qwen-code-dev-bot` "provisional" failure report. The pattern — *"Main advanced past this head while the report was being prepared"* — means maintainers triage reports that are frequently already obsolete. This is the highest-leverage process fix available.
2. **Fault-gate determinism in Managed Agent.** FG11/FG11f/FG13 cells (#21296 recurring across pushes, #22449, #15750 tracker, #22515 test stabilization) point to genuine nondeterminism in hosted-automation fault injection, not mere flake. Contrast with the explicit "deflake only if rerun passes" policy in [#22500](https://github.com/QwenLM/qwen-code/issues/22500).
3. **Stuck sessions and recovery loops.** #22357 (recovery-blocked Turn active indefinitely despite successful pushes) and #22477 (hook cancellation entering `recovery_blocked` six seconds after Worker acknowledges `running`) describe the same class of failure: the harness stops polling before the worker's final result is observed.
4. **Model metadata falls through to stale fallbacks.** #22439 (GPT-6 → legacy 128K/16K) and #22399 (custom providers ignored in `/model` picker) both stem from curated lookup tables outranking user configuration and provider-prefix defaults.
5. **Silent failures.** #15328 (headless exit 0, no output, no file) and #21821 (assistant reports findings for files whose reads returned 404, citing files never read) both erode trust in non-interactive use — the exit-code and evidence trail are not trustworthy.
6. **Authentication durability.** #21173's two-minute login loop in the desktop app persists across releases, with the reporter explicitly stating they waited "through several releases."
7. **Approval-flow races.** #17332 (P1, now closed) — a batch of parallel approval requests rendering only the last dialog and orphaning the rest — represents the highest-severity UX bug in the window.

---

*Digest compiled from github.com/QwenLM/qwen-code — releases, 50 issues and 50 PRs updated 2026-12-25 → 2026-12-26.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*