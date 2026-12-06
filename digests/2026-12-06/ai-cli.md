# AI CLI Tools Community Digest 2026-12-06

> Generated: 2026-12-06 02:14 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Ecosystem — 2026-12-06

---

## 1. Ecosystem Overview

The AI CLI tool landscape on 2026-12-06 shows a maturing ecosystem shifting from raw capability demos to **reliability, safety, and lifecycle correctness**. Across all six tools, the dominant conversation is no longer "what can the agent do" but "can I trust it to do it correctly, repeatedly, and without data loss" — reflected in data-loss incidents (Claude Code), silent model downgrades (Claude Code/OpenCode), termination-reason dishonesty (Gemini CLI), and termination-reporting failures (Gemini CLI, Qwen Code). A second cross-cutting theme is **platform parity**: Windows and enterprise-hardened environments remain the least stable surfaces for Codex, Copilot CLI, and OpenCode. Meanwhile, **MCP integration maturity** is the single largest shared investment area, spanning OAuth flexibility (Copilot CLI), dual-era/stateless spec support (Pi), `structuredContent` handling (Gemini CLI), and hot-reload teardown bugs (OpenCode). Release cadence diverges sharply: Codex is iterating at alpha velocity, while most others shipped nothing in the 24-hour window.

---

## 2. Activity Comparison

| Tool | Issues (active today) | PRs (updated today) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~10 hot issues + feature cluster | 1 (closed, bot) | N/A (not enabled) | No release in 24h |
| **OpenAI Codex** | ~12 hot issues | ~10 | Active (Q&A + Show-and-tell) | 9 alpha builds (`rust-v0.176.0-alpha.14–.22`) |
| **Gemini CLI** | ~10 hot issues | 10 | N/A (not provided) | 1 nightly (`v0.73.0-nightly`) |
| **GitHub Copilot CLI** | 17 updated | 1 (open, installer safety) | N/A (not provided) | No release; latest v1.0.121 |
| **OpenCode** | ~10 hot issues | 10 | N/A (not provided) | No release in 24h |
| **Pi** | ~10 hot issues (24 updated) | 5 | N/A (not provided) | No release in 24h |
| **Qwen Code** | ~10 hot issues (CI/daemon cluster) | 10 | N/A (not provided) | No release in 24h |

> **Notes:** Claude Code reports no Discussions channel; Codex is the only tool with an active Discussions surface (Q&A + Show-and-tell). Several repos use Discussions-only or Issues-only channels — where no data was provided, this is marked N/A rather than "inactive." Release counts reflect the 24-hour reporting window.

---

## 3. Shared Feature Directions

| Direction | Tools | Specific Needs |
|---|---|---|
| **MCP robustness & spec modernity** | Copilot CLI, Pi, Gemini CLI, OpenCode, Claude Code | OAuth header/redirect flexibility (#5674, #5676); dual-era stateless MCP (#10416); `structuredContent` preservation (#30622); hot-reload mid-call teardown fix (#68514) |
| **Subagent lifecycle control** | Gemini CLI, Codex, OpenCode, Claude Code | Foreground/explicit execution (#64073); concurrency caps (#65897); resumability (#17758); concurrency orchestration (#101193) |
| **Termination/success honesty** | Gemini CLI, Claude Code, Pi | `GOAL` reported on failure/truncation (#22323, #21983); silent model downgrades (#84353, #68314) |
| **Destructive-command safety** | Claude Code, Codex, OpenCode | Path validation for `rmtree`/`Remove-Item` (#112961, #111755); PTY cwd rejection (#65872); approval focus-steal risk (#68565) |
| **Enterprise/BYOK parity** | Copilot CLI, Codex | Azure DevOps integration (#10665); BYOK wire-protocol fixes (#5677); default-model honoring (#4692) |
| **Auth/session stability** | Claude Code, Copilot CLI | Repeated sign-in (#84938); Entra keyboard input (#5611); MCP OAuth loops (#5672) |
| **Windows/enterprise-hardened parity** | Codex, Copilot CLI, OpenCode, Pi | `CreateProcessSecurityEnvironment` failure (#59941); ConstrainedLanguage mode (#5679); console flashes (#52266); PowerShell encoding (#56292) |
| **Context/compression management** | Copilot CLI, Gemini CLI, Qwen Code | Auto-compaction thrashing (#5675); convergence backstop (#30610); transcript index cap (#13113) |

---

## 4. Differentiation Analysis

**Claude Code** targets **commercial/prosumer workflows** (Amazon Ads, KDP, pentesting) with the deepest integration surface — notably Claude-in-Chrome, which creates both high value and high fragility. Its pain profile skews toward **destructive-command safety** and **auth instability**, indicating a mature but operationally risky tool.

**OpenAI Codex** pursues **rapid internal iteration** on a Rust core with an unusually broad surface (Windows, macOS, iOS remote, subagents, Code Mode). Its alpha cadence and multi-platform footguns suggest a tool prioritizing **feature breadth over platform hardening**.

**Gemini CLI** is **agent-subsystem-centric**, with a striking concentration of correctness bugs around termination reporting and subagent hangs. Its recent PR batch (MCP content, env expansion, compression backstops) signals a **reliability-hardening phase** after aggressive agent investment.

**GitHub Copilot CLI** is the most **enterprise-oriented**, and correspondingly the most punished by enterprise realities: Entra sign-in, AppLocker/WDAC, BYOK, MCP OAuth behind gateways. Its single PR (installer safety) reflects a focus on **distribution robustness** for a large binary (213 MB).

**OpenCode** differentiates on **plugin/MCP extensibility and desktop UX**, with a maintainer-led **provider/model layer refactor** in flight. Its issues cluster around hot-reload fragility and agent-runaway behavior — a platform-builder's tool.

**Pi** is the most **architecture-forward** (closed Rust rewrite proposal, dual-era MCP, extension API), suggesting a tool optimizing for **interop and extensibility** rather than enterprise fleet management.

**Qwen Code** is uniquely **daemon/server-oriented** (`qwen serve`), with pain points scaling to multi-workspace, high-arrival-rate deployments — positioning it as **infrastructure** rather than a personal CLI.

---

## 5. Community Momentum & Maturity

| Tool | Momentum | Maturity Signal |
|---|---|---|
| **Codex** | **Highest velocity** — 9 alpha releases/24h, ~10 PRs, active Discussions | Fast iteration; platform stability lagging |
| **Qwen Code** | High engagement — 234-comment CI thread, 170-comment fault gate, fast issue→PR turnaround (<24h) | Maturing infrastructure; CI noise a drag |
| **Gemini CLI** | Strong — P1 agent bugs with high 👍, 10 PRs landing | Reliability-hardening phase |
| **OpenCode** | Strong — 40-comment flagship issue, maintainer refactor PRs | Architectural churn underway |
| **Copilot CLI** | Moderate — 17 issues, 1 PR | Enterprise-focused; lower release velocity |
| **Claude Code** | Moderate — high-👍 regression (#114233, 61👍) | Mature; operational debt accumulating |
| **Pi** | Moderate — 24 issues, 5 PRs, settled rewrite decision | Stabilizing architecture |

**Most active communities:** Codex (release velocity), Qwen Code (comment depth on hard bugs), Gemini CLI (P1 correctness engagement).
**Most mature:** Claude Code and Copilot CLI (breadth of integration, enterprise surface).
**Fastest improving:** Qwen Code (sub-24h issue-to-fix cycles) and Gemini CLI (dense PR batch).

---

## 6. Trend Signals

1. **"Silent failure" is the new class-one bug.** Termination-reason dishonesty (Gemini CLI), silent model downgrades (Claude Code, OpenCode), and swallowed error codes (Pi) all describe the same failure: the agent reports success while failing. For decision-makers, this argues for **independent verification layers** rather than trusting agent self-reports.

2. **Destructive-command safety is now table stakes.** Multiple data-loss incidents across Claude Code and Codex demand path validation and dry-run gates. Teams deploying agents against production filesystems should treat this as a **blocking requirement**, not a nice-to-have.

3. **MCP is the interoperability battleground.** Every tool is investing, but divergently — OAuth flexibility, stateless spec support, `structuredContent`, hot-reload. Expect **MCP conformance testing** to become a procurement criterion.

4. **Platform parity gaps are a hidden cost.** Windows and enterprise-hardened environments (AppLocker/WDAC, ConstrainedLanguage) repeatedly break tools. Organizations should **pilot on their actual target platforms**, not developer MacBooks.

5. **Agent lifecycle control is the next UX frontier.** Foreground execution, stop-on-close, resumability, and queued steering are recurring asks. The era of "fire and hope" agents is ending.

6. **Daemon-scale correctness is emerging as a distinct discipline.** Qwen Code's O(N²) event-loop freezes and 130s P95 delivery delays preview the **scaling limits** that will hit any team running agents as shared services.

7. **Release velocity ≠ reliability.** Codex's nine alphas contrast with its Windows regression cluster; Claude Code's zero releases contrast with a 61-👍 regression. **Cadence and quality are decoupling** — evaluate by issue-resolution rate, not release count.

---

*Report compiled from 2026-12-06 community digests across seven AI CLI tools. Data reflects the 24-hour reporting window; where community channels are disabled or undisclosed, entries are marked N/A.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-06 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (PRs by attention)

> Note: The dataset exposes top PRs by comment rank but does not surface per-PR comment counts, and none of the top 20 are marked merged. All are effectively **OPEN** unless noted. Rankings below reflect prominence/recency in the top-20 set.

| # | Skill / PR | What it does | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Fixes `mcp>=2.0.0` compatibility (`streamable_http_client` rename, custom headers via `create_mcp_http_client`) | Fixes #1668; keeps MCP tooling current with upstream SDK | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals; fixes Windows subprocess + runtime-failure handling | Addresses false-miss trigger scores and invalid eval results | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Turns specs into Notion tasks with acceptance criteria; audits resumes | Dual-skill submission; strong workflow-automation angle | OPEN |
| 4 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` in `with_server.py` (CWE-78 command injection) | Security hardening of test harness | OPEN |
| 5 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeout as error; verifies revision marks removed | Correctness fix for document pipelines | OPEN |
| 6 | **proofcore-contract-auditor** — [PR #1771](https://github.com/anthropics/skills/pull/1771) | Static analysis of Solidity/Rust contracts + TON blockchain audit proofs | Web3/security niche; deeper ecosystem integration | OPEN |
| 7 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro game dev in Python (headless runs, frame inspection) | Long-lived (Mar 2026), steady refinement | OPEN |
| 8 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Fixes worksheet-scoped defined names & external link resolution | Fixes #2013; corrects false negatives | OPEN |

**Pattern:** The most-watched activity is dominated by **bug-fix/robustness PRs to core skills** (mcp-builder, skill-creator, docx, xlsx, webapp-testing), not new feature skills — a signal that the ecosystem is maturing and stabilizing foundations.

---

## 2. Community Demand Trends (from Issues)

| Direction | Issue | Signal |
|---|---|---|
| **Trust/security boundary** | [#492](https://github.com/anthropics/skills/issues/492) — 46 comments | Highest-engagement issue: community skills impersonating `anthropic/` namespace. |
| **Org-wide sharing** | [#228](https://github.com/anthropics/skills/issues/228) — 17 comments, 👍8 | Shared skill library / direct share links instead of manual `.skill` upload. |
| **Eval reliability** | [#556](https://github.com/anthropics/skills/issues/556) — 13 comments | `run_eval.py` reports 0% trigger rate — trust in skill testing is broken. |
| **Parallel eval correctness** | [#1352](https://github.com/anthropics/skills/issues/1352) — 6 comments | Multi-worker UUID cross-match → false-negative trigger rates. |
| **Context efficiency** | [#1487](https://github.com/anthropics/skills/issues/1487) — 5 comments | `claude-api` eagerly injects ~156k tokens in one call. |
| **Quality gating** | [#1385](https://github.com/anthropics/skills/issues/1385) — 8 comments | Proposal: pre-task calibration → adversarial review → delivery verification. |
| **Agent governance** | [#412](https://github.com/anthropics/skills/issues/412) — 6 comments | Policy enforcement, threat detection, trust scoring, audit trails. |
| **Dedup / packaging** | [#189](https://github.com/anthropics/skills/issues/189) — 6 comments, 👍9 | `document-skills` and `example-skills` install identical content. |

**Distilled demand:** The community is asking for **reliable evaluation of skills**, **safer distribution/trust boundaries**, and **context-efficient, real-world workflow automation** (documents, Notion, HPC, web3) — with robust testing and security increasingly non-negotiable.

---

## 3. High-Potential Pending Skills

Active PRs not yet merged, likely to land soon:

- **[PR #1681](https://github.com/anthropics/skills/pull/1681)** — skill-creator: direct execution of `package_skill.py` (fixes `ModuleNotFoundError`). Updated 2026-11-19.
- **[PR #1997](https://github.com/anthropics/skills/pull/1997)** — skill-creator: correct YAML frontmatter scalar parsing (quotes/escapes).
- **[PR #2108](https://github.com/anthropics/skills/pull/2108)** — docs: clarify document-skills snapshot/sync status.
- **[PR #1977](https://github.com/anthropics/skills/pull/1977)** — algorithmic-art: `wrapAround()` modulo fix (Fixes #1897).
- **[PR #1976](https://github.com/anthropics/skills/pull/1976)** — webapp-testing: correct textarea/select reporting (Fixes #1891).
- **[PR #1975](https://github.com/anthropics/skills/pull/1975)** — pptx: reject `--cols < 1` up front (Fixes #1809).
- **[PR #1730](https://github.com/anthropics/skills/pull/1730)** — academy-guide: replace dead URLs (updated 2026-12-02).
- **[PR #1615](https://github.com/anthropics/skills/pull/1615)** — scnet-hpc: SCNet cluster + Slurm workflow skill.

**Observation:** A notable cluster of **budget-safe, well-scoped fix PRs** (mostly #1975–#1977 by the same contributor) are close to merge — fast-track candidates for maintainers.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is reliable, safe, and context-efficient skill infrastructure — evaluation correctness, trust boundaries, and shared distribution — rather than net-new skill features.**

---

# Claude Code Community Digest — 2026-12-06

## 1. Today's Highlights

The dominant story today is a **regression in Claude in Chrome** that began 2026-12-05, blocking all `amazon.com` domains (retail, Amazon Ads, and KDP) with a "not allowed due to safety restrictions" error — the top issue has already accumulated 71 comments and 61 👍. Meanwhile, data-loss incidents from unvalidated destructive commands (Remove-Item / rmtree) continue to surface across Windows and macOS. No new releases shipped in the last 24 hours.

---

## 2. Releases

*No new releases in the last 24 hours.*

---

## 3. Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — *Claude in Chrome blocks all of amazon.com* (71 comments, 61 👍)
   The single most-engaged issue today. A hard regression broke every amazon.com workflow overnight (Dec 4 → Dec 5), affecting Amazon Ads and KDP sellers. High 👍 count signals a broad, productivity-critical impact for a commercial user base.

2. **[#74902](https://github.com/anthropics/claude-code/issues/74902)** — *MCP can't distinguish two Chrome profiles* (18 comments, 15 👍)
   `list_connected_browsers` returns unstable "Browser 1/2" labels, forcing manual disambiguation and risking actions on the wrong profile. Long-lived (since July) and highly relatable for multi-profile developers.

3. **[#84938](https://github.com/anthropics/claude-code/issues/84938)** — *Claude Desktop repeatedly requires sign-in* (12 comments)
   Persistent session/auth drops make the desktop app unreliable. A recurring pain point that undermines trust in the desktop client as a daily driver.

4. **[#81832](https://github.com/anthropics/claude-code/issues/81832)** — *macOS sleep inhibitor SIGKILLs caffeinate before respawn* (10 comments, 9 👍)
   A sharp race condition: killing the current `caffeinate` before spawning its replacement leaves a zero-assertion window, so Macs idle-sleep mid-task. Excellent root-cause report with clear repro.

5. **[#101193](https://github.com/anthropics/claude-code/issues/101193)** — *Coordinate heavy local work across sessions* (8 comments)
   Multiple concurrent sessions each kick off Gradle/xcodebuild/cargo simultaneously, thrashing the machine. A forward-looking orchestration enhancement request.

6. **[#103864](https://github.com/anthropics/claude-code/issues/103864)** — *"Require trusted devices" silently blocks agent actions* (8 comments, 6 👍)
   No approve-on-device override exists after enabling trusted devices, breaking `create_session`/`send_message` for agent workflows. Security UX gap.

7. **[#84353](https://github.com/anthropics/claude-code/issues/84353)** — *Opus 5 safeguards false-positive → silent downgrade to Opus 4.8* (7 comments, 5 👍)
   Authorized pentesting work silently downgraded mid-session. Highlights friction between safety filters and legitimate security professionals.

8. **[#92194](https://github.com/anthropics/claude-code/issues/92194)** — *Remote Control archives live sessions after transient network give-up* (6 comments)
   Bypasses preserve-on-shutdown, losing session state. Supplements mechanism the maintainers previously closed #71873 for lacking.

9. **[#99607](https://github.com/anthropics/claude-code/issues/99607)** — *Agent SDK no longer emits `claude_code.interaction` (regression 2.1.257)* (6 comments)
   Breaks TRACEPARENT propagation; `llm_request` spans become orphan roots. Serious observability regression for teams running headless/CI agents.

10. **[#112961](https://github.com/anthropics/claude-code/issues/112961)** — *Auto mode ran unread script; `rmtree` deleted project dir* (5 comments)
    A data-loss incident where a constructed path in an unread script nuked the whole project directory. Reinforces the need for path validation and dry-run guards.

---

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:

1. **[#112684](https://github.com/anthropics/claude-code/pull/112684)** — *Comment on issues when the sweep marks them stale* (CLOSED)
   The stale-sweep now posts a notice when applying the label and caps runs at 100 issues. Improves transparency of automated triage — relevant given the large volume of `stale`-tagged issues in today's list.

*No other PRs were updated in the last 24 hours.*

---

## 5. Hot Discussions

*No discussion data was provided for this period.*

---

## 6. Feature Request Trends

- **Concurrency orchestration** — [#101193](https://github.com/anthropics/claude-code/issues/101193): coordinate heavy local builds across sessions rather than letting each spawn independently.
- **Permission UX on mobile** — [#107999](https://github.com/anthropics/claude-code/issues/107999) & [#106486](https://github.com/anthropics/claude-code/issues/106486): show *what* will run in notifications and restore one-tap **Approve** (regressed to Deny-only).
- **Per-project browser bindings** — [#91620](https://github.com/anthropics/claude-code/issues/91620): deterministic Chrome profile↔project mapping to end opaque "Browser N" pickers.
- **Desktop dock badges** — [#100738](https://github.com/anthropics/claude-code/issues/100738): count unread/completed sessions.
- **Customizable top-bar panes** — [#114299](https://github.com/anthropics/claude-code/issues/114299): restore one-click pane icons after the side-panel toggle change.

---

## 7. Developer Pain Points

- **Destructive command safety gaps** — Two separate data-loss reports ([#112961](https://github.com/anthropics/claude-code/issues/112961), [#111755](https://github.com/anthropics/claude-code/issues/111755)) show unvalidated paths (PowerShell `$HOME`, `rmtree` on constructed paths) causing catastrophic deletions. Strong demand for path validation and confirmation gates.
- **Auth/session instability** — Repeated re-authentication ([#84938](https://github.com/anthropics/claude-code/issues/84938), [#113679](https://github.com/anthropics/claude-code/issues/113679), [#104547](https://github.com/anthropics/claude-code/issues/104547)) across Desktop and macOS Keychain makes long-running workflows fragile.
- **Silent model downgrades & false-positive safeguards** — [#84353](https://github.com/anthropics/claude-code/issues/84353), [#98403](https://github.com/anthropics/claude-code/issues/98403), [#98401](https://github.com/anthropics/claude-code/issues/98401): authorized security work repeatedly halted or downgraded without clear recourse.
- **Browser/MCP reliability** — The amazon.com block ([#114233](https://github.com/anthropics/claude-code/issues/114233), [#114273](https://github.com/anthropics/claude-code/issues/114273), [#114312](https://github.com/anthropics/claude-code/issues/114312)) plus profile ambiguity ([#74902](https://github.com/anthropics/claude-code/issues/74902)) point to fragility in the Claude-in-Chrome integration.
- **Networking/sandbox edge cases** — [#99650](https://github.com/anthropics/claude-code/issues/99650) (proxy truncation on `Connection: close`) and [#92194](https://github.com/anthropics/claude-code/issues/92194) (session archival on transient failure) show brittle network handling.

---

*Generated from github.com/anthropics/claude-code activity for 2026-12-06.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-06

## 1. Today's Highlights

The Codex repository saw a rapid-fire alpha cadence with **nine `rust-v0.176.0-alpha` releases** in 24 hours, signaling active internal iteration on the Rust core. Community attention remains dominated by a high-engagement rate-limits thread (#58530, 95 comments, 127 👍) and a cluster of Windows/sandbox regressions. On the PR side, a large batch of `copyberry[bot]` merges landed around Code Mode settings, goal namespacing, and subagent concurrency controls.

## 2. Releases

Nine pre-release builds shipped: `rust-v0.176.0-alpha.14` through `rust-v0.176.0-alpha.22`. No detailed changelogs were provided beyond version bumps, so no functional deltas can be confirmed. The sheer volume suggests stabilizing work ahead of a 0.176.0 cut.

## 3. Hot Issues

1. **[#58530](https://github.com/openai/codex/issues/58530)** — *December 2026 usage limits: preserve ChatGPT High and Codex/Work on Plus* (95 comments, 127 👍). The most-engaged issue in the window; Plus subscribers are lobbying to keep premium model access amid upcoming rate-limit changes. Strong community solidarity signal.
2. **[#62943](https://github.com/openai/codex/issues/62943)** — *[Windows][ChatGPT Work] Nov 21 update regression* (55 comments). New conversations lose permission/execution-location selectors and Max reasoning effort vanishes. A high-impact regression affecting core Work-mode workflows.
3. **[#31925](https://github.com/openai/codex/issues/31925)** — *Restore Option+Space Quick Chat on macOS* (43 comments, 61 👍). Long-running request to bring back the quick-chat shortcut lost in the ChatGPT/Codex app unification. Persistent ergonomics complaint.
4. **[#10665](https://github.com/openai/codex/issues/10665)** — *Native Azure DevOps (Azure Repos) integration* (38 comments, 94 👍). Enterprise users want parity with the first-class GitHub integration; high 👍 ratio shows broad demand beyond the commenters.
5. **[#30043](https://github.com/openai/codex/issues/30043)** — *macOS GUI apps launched from Codex sandbox abort at `_RegisterApplication`* (29 comments). Reproduced with Chrome and LibreOffice, indicating a systemic sandbox/AppKit interaction flaw rather than app-specific breakage.
6. **[#36454](https://github.com/openai/codex/issues/36454)** — *iOS Remote project list not synced with Desktop* (29 comments). Highlights a source-of-truth architecture gap between mobile remote and desktop clients.
7. **[#43803](https://github.com/openai/codex/issues/43803)** — *`request_user_input_async` card auto-dismissed before answering* (23 comments). A tool-call/UI race that makes clarification prompts unanswerable — directly undermines interactive agent workflows.
8. **[#25015](https://github.com/openai/codex/issues/25015)** — *app-server leaks MCP process stacks for subagents* (23 comments). Linear memory growth on Linux; a serious long-running stability concern for heavy subagent users.
9. **[#59686](https://github.com/openai/codex/issues/59686)** — *Reconcile MCP dispatch with one-shot Guardian approval after UNKNOWN outcome* (21 comments). Raises a subtle correctness/safety gap: consumed approvals with unobservable completion can spuriously block later actions.
10. **[#62673](https://github.com/openai/codex/issues/62673)** — *[Windows][Dots] Cloud computer entry missing after desktop update* (20 comments). Computer-use feature regression affecting Dot profiles post-update.

Also worth noting: **[#59941](https://github.com/openai/codex/issues/59941)** (`CreateProcessSecurityEnvironment 0x8007000F` blocking all local commands on Windows) and **[#26421](https://github.com/openai/codex/issues/26421)** (non-atomic `config.toml` writes zero-filling on ungraceful Windows shutdown) — both point to Windows-specific hardening gaps.

## 4. Key PR Progress

1. **[#65952](https://github.com/openai/codex/pull/65952)** — Defer loading `request_user_input` when discoverable; moves it into the `message_user` namespace to save prompt space on turns without questions.
2. **[#65950](https://github.com/openai/codex/pull/65950)** — Defer environment details to on-demand lookup, listing environment IDs instead of full working-dir/shell/permission payloads up front.
3. **[#65945](https://github.com/openai/codex/pull/65945)** — Clarify disconnect messages when no Codex turn is running, removing stale "stop the turn" instructions.
4. **[#65941](https://github.com/openai/codex/pull/65941)** — Explain failed goal pauses/resumes in the TUI, handling "no goal exists" errors when another client replaced the goal.
5. **[#65938](https://github.com/openai/codex/pull/65938)** — Preserve unqualified names (`get_goal`, `create_goal`, `update_goal`) in hook payloads to avoid breaking exact-match hook configs.
6. **[#65909](https://github.com/openai/codex/pull/65909)** — Let the Codex settings tool change reasoning effort via `codex_settings__update` proposals.
7. **[#65907](https://github.com/openai/codex/pull/65907)** — Allow saving approved subagent limits as persistent defaults instead of session-only.
8. **[#65897](https://github.com/openai/codex/pull/65897)** — Session-scoped subagent concurrency adjustment (e.g., bump to eight helpers for larger tasks).
9. **[#65872](https://github.com/openai/codex/pull/65872)** — Reject invalid working directories when spawning PTY processes — a security-relevant fix preventing commands from silently running in the user's home directory.
10. **[#65892](https://github.com/openai/codex/pull/65892)** — Chunk large remote hook inputs (up to 10 MiB) to avoid exceeding exec-server transport limits after Base64 encoding.

Also notable: **[#65829](https://github.com/openai/codex/pull/65829)** groups goal tools under a `goals` namespace, and **[#9584](https://github.com/openai/codex/pull/9584)** (open since January) adds SIGINT handling in the TUI main loop for graceful shutdown on WSL2.

## 5. Hot Discussions

**Q&A**
- **[#23680](https://github.com/openai/codex/discussions/23680)** — Can Codex App conversation history be stored per-project (in a git-ignored dir) instead of globally? Requests project-local history organization.
- **[#65855](https://github.com/openai/codex/discussions/65855)** — *FlowGuard*: seeking feedback on a test-time guardrail for when AI changes rules but tests still pass.

**Show and tell**
- **[#51359](https://github.com/openai/codex/discussions/51359)** — *Catalog Compare*: a local CSV change-review app, with notes on preserving uncertainty in duplicate/missing/zero values.
- **[#65942](https://github.com/openai/codex/discussions/65942)** — *agent-session-trail*: MIT TypeScript library/CLI reading Codex rollouts (plus 11 other agents) into one schema, including forks and `history_base`.
- **[#65889](https://github.com/openai/codex/discussions/65889)** — *SOP.md (v0.3)*: plain-text procedural memory graphs with stigmergic trail decay layered above `AGENTS.md` + `SKILL.md`.
- **[#65856](https://github.com/openai/codex/discussions/65856)** — *FlowGuard* Show-and-tell crosspost: guardrails for rule changes that silently pass tests.
- **[#65840](https://github.com/openai/codex/discussions/65840)** — *Worktree Overview*: Codex desktop plugin mapping Git branches, commits, worktrees, and which chats use each worktree (EN/ZH).
- **[#61667](https://github.com/openai/codex/discussions/61667)** — *Plainer*: a handoff note that reopens after reload, plus Codex setup.
- **[#65830](https://github.com/openai/codex/discussions/65830)** — A no-secret check distinguishing unset vs. empty env vars when diagnosing MCP launches.

## 6. Feature Request Trends

- **Platform/ecosystem parity**: Native Azure DevOps integration (#10665), iOS/Desktop project sync (#36454), and cross-surface dictation (#46698) all point to users wanting uniform capability across clients and hosting providers.
- **Ergonomics & shortcuts**: Restoring Option+Space Quick Chat (#31925) and a direct Delete action in the thread menu (#39540) reflect demand for faster, lower-friction UX.
- **Configurability of agent behavior**: Reasoning effort control, persistent subagent limits, and session-scoped concurrency appear repeatedly across PRs and issues — users want tunable autonomy.
- **Local/portable context**: Project-local history (#23680), `SOP.md` procedural memory, and third-party session readers signal a growing toolkit philosophy around Codex context files.

## 7. Developer Pain Points

- **Windows regressions dominate**: `CreateProcessSecurityEnvironment` failures (#59941), write-permission/sandbox errors (#53765), `config.toml` zero-filling (#26421), and turn-interrupt failures (#61720) form a recurring cluster — Windows remains the least stable platform.
- **Sandbox correctness**: Both the macOS `_RegisterApplication` abort (#30043) and PTY working-directory fallback (#65872) show sandbox boundaries leaking into unintended behavior.
- **Overly aggressive safety checks**: Multiple reports (#65946, #64762) of false-positive cybersecurity/safety gating blocking legitimate reliability testing.
- **Resource lifecycle leaks**: MCP process stack leakage (#25015) and lingering elevated commands after interrupt (#61720) point to cleanup gaps in long-lived servers.
- **Tool-call reliability**: Race conditions like the auto-dismissed question card (#43803) and execution-channel failures (#65958) erode trust in interactive agent flows.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-06

## 1. Today's Highlights

The agent subsystem dominates today's activity: a P1 bug where subagent recovery after hitting `MAX_TURNS` is misreported as `GOAL` success (#22323) is the most-discussed issue, alongside a widely-upvoted report that the generalist agent hangs indefinitely (#21409). Meanwhile, a batch of fresh core fixes landed in the PR queue covering MCP `structuredContent` support, env/header expansion, session deletion error propagation, and compression convergence backstops — a strong signal that reliability hardening is the current focus.

## 2. Releases

- **v0.73.0-nightly.20261206.g8ba1fdb29** — Routine nightly bump (automated PR #30649). No release notes beyond the [full changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29).

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success (P1, 14 comments, 👍2)** — A `codebase_investigator` subagent claims `status: "success"` / `Termination Reason: "GOAL"` despite having hit the turn limit before doing any analysis. This silently hides truncation from both the user and the orchestrating agent — arguably the most dangerous correctness bug in today's list.

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs forever (P1, 8 comments, 👍8)** — Highest-upvoted issue of the day. Any deferral to the generalist agent (even folder creation) hangs indefinitely; users report waits up to an hour. Workaround: instruct the model not to use subagents at all.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing (P2, 9 comments)** — Proposes leaning into Gemini 3's native bash affinity (`grep`, `sed`, `awk` chaining) while containing it with sandboxing. A strategic direction issue rather than a bug.

4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and sub-agents (P2, 7 comments)** — Anecdotal but resonant: users must explicitly instruct the model to invoke custom skills; it rarely self-selects them even when descriptions clearly match. Directly undermines the subagent investment.

5. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1, 4 comments)** — Reports `GOAL` termination despite failure — echoing the same termination-reporting problem as #22323, now on Linux/Wayland.

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover & lock recovery (P3, 6 comments)** — Requests replacing the fail-fast behavior on locked persistent browser profiles with automatic orphan-process recovery.

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides (P2, 5 comments)** — `maxTurns` and other merged settings are read by `AgentRegistry` but never applied to the browser agent — a configuration-trust bug.

8. **[#17760](https://github.com/google-gemini/gemini-cli/issues/17760) — Subagent configurability epic (P2, 👍2)** — Tracks how plan mode, skills, tasks, hooks, and schemas should (or shouldn't) be exposed to subagents. Foundational for everything else in this area.

9. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — Output hook crashes CLI near completion (P1)** — Reproducible crash while printing a summary, suggesting a lifecycle/teardown race in hook execution.

10. **[#17758](https://github.com/google-gemini/gemini-cli/issues/17758) — Subagent resumability & persistence (P2)** — Work is currently lost on restart; asks for cross-session subagent conversation resume, mirroring main-session persistence.

## 4. Key PR Progress

1. **[#30622](https://github.com/google-gemini/gemini-cli/pull/30622) — Preserve MCP `structuredContent`** — `transformMcpContentToParts` currently drops MCP 2025-06-18 `structuredContent`; this fixes that and reports unsupported-only blocks instead of silently discarding them.

2. **[#30619](https://github.com/google-gemini/gemini-cli/pull/30619) — Single-pass MCP env/header expansion** — Fixes `dotenv-expand` re-scanning substituted output, which corrupted values containing `$` (e.g. passwords in `DATABASE_URL`).

3. **[#30609](https://github.com/google-gemini/gemini-cli/pull/30609) — Propagate non-ENOENT session deletion errors** — `EACCES`/`EPERM` during session cleanup were swallowed, causing `deleteSession` to report success on failure.

4. **[#30610](https://github.com/google-gemini/gemini-cli/pull/30610) — Convergence backstop for auto-compression** — Adds a circuit breaker for repeated low-yield compression loops (zero-token reductions previously looped indefinitely).

5. **[#30638](https://github.com/google-gemini/gemini-cli/pull/30638) — 120s overall deadline for `web_fetch`** — Covers retries, fallback fetches, body reads, and summarization; stops fallback immediately on abort.

6. **[#30608](https://github.com/google-gemini/gemini-cli/pull/30608) — Fix false-positive untrusted-flag warnings** — `/dev/null`, read-only system binaries, and `grep -e` no longer trip the untrusted-context tracker.

7. **[#30645](https://github.com/google-gemini/gemini-cli/pull/30645) — Prevent startup crashes on null schema sections** — `advanced: null` or `security.auth: null` in `settings.json` no longer throws a `TypeError` at startup.

8. **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512) — Correct `exitCode` null check (P1, security)** — Sandbox-denial heuristic treated `null` exit codes as non-zero; signal-killed processes were misclassified as sandbox denials.

9. **[#30507](https://github.com/google-gemini/gemini-cli/pull/30507) — Honest messaging for stopped tool calls** — On SIGINT in headless mode, resumed sessions now note the MCP call may have taken effect, instead of a flat "Operation cancelled."

10. **[#30647](https://github.com/google-gemini/gemini-cli/pull/30647) — Gate `/patch` release job on commenter authorization** — Closes a real supply-chain gap: any GitHub user commenting `/patch` on a merged PR could previously trigger the production patch-release pipeline.

## 5. Hot Discussions

No discussion data was provided for this digest period; this section is omitted.

## 6. Feature Request Trends

- **Subagent lifecycle maturity**: async/background execution (#17754, #17757), resumability across sessions (#17758), non-blocking tool confirmations (#17756), shared memory / parallel collaboration (#18287), and discovery via `settings.json` (#18285).
- **Configurability & policy for agents**: tools, hooks, skills, and schema scoping per subagent (#17760), per-workspace policy instead of global (#18397).
- **Browser agent resilience**: session takeover, lock recovery, and correct settings application (#22232, #22267).
- **Context frugality**: surgical reads via grep-first hierarchies to cut the ~36.6k token/turn baseline (#19561), and file-based persistent task tracking to replace in-context `WriteToDo` (#18836).
- **Agent self-awareness**: accurate knowledge of its own flags, hotkeys, and invocation patterns (#21432).
- **Curated built-in agents and examples** for the repo itself — validators, test/build, doc writers (#18283, #17762).

## 7. Developer Pain Points

1. **Termination reason dishonesty** — The recurring theme across #22323 and #21983: subagents report `GOAL`/success when they actually failed or truncated. This erodes trust in every agent result.
2. **Hangs and blocking** — The generalist agent hanging indefinitely (#21409, 👍8) is the single most-upvoted frustration; simple operations becoming hour-long stalls.
3. **Silent misconfiguration** — Settings that are parsed but never applied (#22267), symlinked agent files not recognized (#20079), and startup crashes on `null` schema values (#30645) all punish users for trusting configuration.
4. **Subagents under-triggering** — Users invest in skills/subagents that the model then ignores unless explicitly commanded (#21968).
5. **Missing subagent context in diagnostics** — `/bug` reports omit subagent internals entirely (#21763), making agent bugs effectively unreproducible for maintainers.
6. **Platform-specific breakage** — Wayland browser failures (#21983) and Cloud Shell lab-account API errors (#18062) leave specific environments unsupported despite active promotion of the tool there.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-06

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker remains active with 17 updated items. The most notable themes today are **OAuth/authentication friction with MCP servers and enterprise identity providers**, **regressions in sandbox/session startup within the desktop app**, and **growing concern over context/memory management behavior** (auto-compaction thrashing and memory spikes). A single installation-safety PR (#5684) stands out as a meaningful reliability improvement for the CLI installer.

---

## 2. Releases

No new releases were published in the last 24 hours. The most recent version referenced across issues is **v1.0.121** (self-extracting binary) with active reports against **1.0.119–1.0.120**.

---

## 3. Hot Issues

1. **[#5611] Entra sign-in window ignores keyboard input on macOS (v1.0.117)** — [link](https://github.com/github/copilot-cli/issues/5611)
   Enterprise macOS users cannot type or paste credentials into the Microsoft Entra sign-in window opened via `/login`. With 10 comments, this is the most-discussed open issue today and blocks organizational sign-in entirely on affected machines.

2. **[#5283] Remote environment hosting blocked by remote-control policy on Copilot Free** — [link](https://github.com/github/copilot-cli/issues/5283)
   Personal Copilot Free accounts hit a `host.start` failure when enabling remote access, despite local settings showing enabled. **11 👍 and ongoing comments** signal this is a broad blocker for individual developers using remote workflows. Flagged `triage:needs-human`.

3. **[#5685] `copilot --version` extracts 328 MB into `$HOME` before parsing flags** — [link](https://github.com/github/copilot-cli/issues/5685)
   A fresh or isolated `HOME` triggers full self-extraction (~0.98s, 246 files) even for a read-only flag. This is a real CI/container pain point and an easy target for optimization.

4. **[#5686] Desktop 1.6.x: "Timed out applying the Sandbox configuration"** — [link](https://github.com/github/copilot-cli/issues/5686)
   A regression from 1.5.0 causing ~50% of new sessions to fail on Windows desktop after auto-update. Filed today with no comments yet, but high blast radius for desktop users.

5. **[#5675] Auto-compaction thrashes when static context dominates the threshold** — [link](https://github.com/github/copilot-cli/issues/5675)
   Regression between 1.0.86 and 1.0.108 affecting SDK-embedded users with large tool catalogs. Directly impacts anyone building on Copilot CLI as a platform.

6. **[#5672] Memory spike / `auth_change` telemetry-consent loop on AHP-hosted sessions (still reproduces in 1.0.120)** — [link](https://github.com/github/copilot-cli/issues/5672)
   Follow-up to #5577 which was closed as "completed" but is not actually fixed. Memory grows from ~500 MB to 800+ MB in seconds with log flooding — a trust issue for users relying on closure status.

7. **[#5677] Azure BYOK: `max_tokens` unsupported for GPT-5.1 / Sol 6.1 via Chat Completions** — [link](https://github.com/github/copilot-cli/issues/5677)
   Wire-API mismatch causes 400 errors; switching to `COPILOT_PROVIDER_WIRE_API=responses` works. Important for enterprise BYOK deployments.

8. **[#5674] MCP OAuth discovery ignores configured headers** — [link](https://github.com/github/copilot-cli/issues/5674)
   Breaks remote MCP servers behind API gateways requiring key headers. OAuth discovery requests skip the `headers` from `mcp-config.json`, a subtle but blocking integration bug.

9. **[#5676] Allow custom redirect path for MCP OAuth with dynamic client registration** — [link](https://github.com/github/copilot-cli/issues/5676)
   Hard-coded `http://127.0.0.1:<port>/` redirect URI conflicts with servers enforcing allow-listed redirect paths. Related friction to #5674 — MCP auth is clearly undertested for real-world OAuth servers.

10. **[#5679] Windows ConstrainedLanguage mode breaks PowerShell wrapper** — [link](https://github.com/github/copilot-cli/issues/5679)
    On AppLocker/WDAC-locked enterprise machines, the wrapper calls `.NET` methods on non-core types and forces `exitCode=1` on every successful command. This effectively renders the CLI unusable in hardened enterprise environments.

Other notable items: **#5413** (sub-agents cannot run `hydrafusion`/`hydrafusion-max` despite being offered), **#5666** (restore full reasoning output — 2 👍), **#5683** (sessions sidebar should honor git worktrees), **#5678** (`--add-dir` ignored under `--acp`), **#4692** (CLOSED — enterprise default model `MAI-Code-1.1-Flash` not honored in CLI).

---

## 4. Key PR Progress

Only **one PR** was updated in the last 24 hours; it is listed here for completeness with an assessment of its importance.

1. **[#5684] fix(install): preserve existing binary when installation fails** — [link](https://github.com/github/copilot-cli/pulls/5684)
   **Author:** harshvarudkar | **Status:** OPEN
   Interrupted or failed archive extraction currently overwrites `$PREFIX/bin/copilot` in place, leaving users with a partial (broken) executable. The fix stages the replacement in a temp directory on the destination filesystem, validates it as a non-empty regular file, and only then swaps it in with executable permissions. This is a small but high-value reliability improvement for install/upgrade paths — particularly relevant given the large (213 MB) self-extracting binary distribution model flagged in #5685.

*No other PRs were updated in the reporting window.*

---

## 5. Hot Discussions

No discussion data was provided for this reporting period. Section omitted.

---

## 6. Feature Request Trends

Distilled from the current issue set, the most-requested directions are:

- **Richer reasoning/explainability output** — [#5666](https://github.com/github/copilot-cli/issues/5666) requests restoring the full, persistent reasoning display instead of a 2-line rolling summary. Users value transparency in model thought processes.
- **MCP OAuth flexibility** — [#5676](https://github.com/github/copilot-cli/issues/5676) and [#5674](https://github.com/github/copilot-cli/issues/5674) both target making MCP OAuth work with real-world authorization servers (custom redirect paths, header propagation). MCP integration maturity is a clear ask.
- **Worktree-aware session management** — [#5683](https://github.com/github/copilot-cli/issues/5683) asks the Sessions sidebar to restore sessions across all git worktrees of a repo, not just the launch directory.
- **Enterprise/BYOK model parity** — [#4692](https://github.com/github/copilot-cli/issues/4692) and [#5677](https://github.com/github/copilot-cli/issues/5677) show demand for consistent enterprise default-model handling and BYOK wire-protocol correctness.
- **ACP-mode permission fidelity** — [#5678](https://github.com/github/copilot-cli/issues/5678) requests that `--add-dir` be honored for path permissions under `--acp`.

---

## 7. Developer Pain Points

Recurring frustrations across the tracker this cycle:

1. **Authentication is the top friction area.** Entra sign-in (#5611), remote-control policy blocks (#5283), MCP OAuth header/redirect issues (#5674, #5676), and telemetry-consent/auth-change loops (#5672) collectively represent the largest cluster of blocking bugs — especially for enterprise and remote users.
2. **Enterprise-hardened environments are underserved.** Windows ConstrainedLanguage mode (#5679) and Entra keyboard-input failures (#5611) suggest the CLI has not been adequately tested against AppLocker/WDAC and enterprise identity baselines.
3. **Regressions erode trust in release cadence.** Issues #5675 (auto-compaction), #5686 (sandbox config timeout), and #5672 (memory spike, closed-then-reopened) all describe behavior that worked previously. The #5672 case — closed as completed but still reproducing — is particularly damaging to confidence in triage.
4. **Static overhead and context management.** #5685 (328 MB extraction for `--version`) and #5675 (auto-compaction thrashing) point to efficiency problems that surface acutely in CI, containers, and SDK embedding.
5. **Model/agent consistency gaps.** Sub-agents offering models they cannot run (#5413) and enterprise default models being ignored (#4692) suggest the model-resolution layer needs unification across interactive, sub-agent, and enterprise contexts.

---

*Digest generated from github.com/github/copilot-cli activity for 2026-12-06. No releases or discussions in the reporting window.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-06

## 1. Today's Highlights

No releases landed in the last 24 hours, but issue activity remains intense. The community's attention is split between **cross-platform reliability bugs** (Windows console flashing, macOS crashes, Linux/CPU compatibility) and **agent-lifecycle correctness** — most notably the long-running foreground subagent execution request (#64073) and a cluster of MCP/plugin teardown bugs (#68514, #68579). On the PR side, maintainer `rekram1-node` is pushing a multi-PR refactor of the AI provider/model layer (#68585, #68586, #68583), signaling upcoming architectural churn in the core.

## 2. Releases

No new releases were published in the last 24 hours.

## 3. Hot Issues

1. **[#64073 — Restore Foreground Subagent Execution](https://github.com/anomalyco/opencode/issues/64073)** (40 comments, 👍17) — The most-discussed open issue. Users want subagents to run in the foreground with visible output rather than silently in the background. High engagement suggests this is a core workflow regression in v2.

2. **[#33300 — Voice/Speech Input for Desktop App](https://github.com/anomalyco/opencode/issues/33300)** (22 comments, 👍19) — Long-standing feature request with strong community support; typing-only prompts are a friction point for desktop users.

3. **[#52266 — Windows: black console window flashes ~1/sec](https://github.com/anomalyco/opencode/issues/52266)** (21 comments, 👍8) — Re-report of #22414 and #31629. `git.exe` spawns visible console windows because `CREATE_NO_WINDOW` isn't passed. Persistent, highly visible Windows UX bug.

4. **[#59461 — Crash on startup (Error 134 / Missing SSE4.2)](https://github.com/anomalyco/opencode/issues/59461)** (13 comments) — Closed, but notable: the new Bun runtime requires SSE4.2, hard-breaking older CPUs. A reminder that runtime upgrades can silently drop hardware support.

5. **[#68314 — Agent silently switches model mid-session](https://github.com/anomalyco/opencode/issues/68314)** (10 comments) — An overnight run switched from DeepSeek V4.1 Flash to GLM-5.3-Flash without user input. Support confirmed it in logs. Trust and cost implications for unattended runs.

6. **[#55214 — Agents keep running after app close](https://github.com/anomalyco/opencode/issues/55214)** (8 comments, 👍5) — Closing the app does not stop agents; one user discovered an agent still acting on their machine hours later. Serious safety/resource concern.

7. **[#68505 — Code Mode: out-of-band catalog updates empty tool catalog mid-turn](https://github.com/anomalyco/opencode/issues/68505)** (6 comments) — Closed. MCP refreshes and background notifications can interrupt in-flight fibers, degenerating the model into no-op loops. Root-cause insight for a class of "model went dumb" reports.

8. **[#56292 — PowerShell output shows U+FFFD for non-ASCII](https://github.com/anomalyco/opencode/issues/56292)** (6 comments, 👍4) — Encoding bug breaking accented Latin and CJK on Windows. Impacts es-* and other non-English locales.

9. **[#68514 — MCP stdio pipe torn down when plugin entrypoint rewritten mid-call](https://github.com/anomalyco/opencode/issues/68514)** (5 comments) — Hot-reload of a plugin `dist/index.js` kills in-flight MCP tool calls with "Connection closed." Already has candidate PRs (#68519, #68589).

10. **[#68565 — Approval prompt steals focus while typing; risk of false "Allow Always"](https://github.com/anomalyco/opencode/issues/68565)** (4 comments, severity: high) — Flagged as a silent security issue: typing during an agent approval can inadvertently accept permissions. Worth watching closely.

## 4. Key PR Progress

1. **[#68594 — fix(core): show patch Add File over existing file as modified](https://github.com/anomalyco/opencode/pull/68594)** (contributor bot, closes #68592) — Fixes misleading "added / 0 lines" diff when `*** Add File:` overwrites an existing file.

2. **[#68595 — fix(core): show what a patch Add File overwrites](https://github.com/anomalyco/opencode/pull/68595)** — Companion fix by the original reporter; reads current content before overwrite so the approval reflects reality.

3. **[#68519 — fix(plugin): honor watcher.ignore and drain in-flight MCP calls](https://github.com/anomalyco/opencode/pull/68519)** (closes #68514) — Addresses the plugin-rewrite mid-call teardown and the `watcher.ignore` behavior from #55934.

4. **[#68589 — fix(plugin): let Promise plugin cleanup disposals join the reload batch](https://github.com/anomalyco/opencode/pull/68589)** — Second fix for #68514; prevents MCP registrations from being disposed out-of-band during reload.

5. **[#68586 — refactor(ai): provider-owned auth and self-censoring Secret](https://github.com/anomalyco/opencode/pull/68586)** — Stacked on #68585. Moves auth ownership into providers and introduces a self-censoring Secret type. Core architecture change.

6. **[#68585 — refactor(ai): one plain Model record for every kind](https://github.com/anomalyco/opencode/pull/68585)** — Part 1 of 2 in the plain-`Model` plan; simplifies the model representation before the auth refactor.

7. **[#68383 — fix(core): keep models.dev's exact MIME types](https://github.com/anomalyco/opencode/pull/68383)** — Aligns media classification with `models.dev`'s exact MIME types; follow-up to #53787.

8. **[#68583 — chore(core): refresh models.dev snapshot](https://github.com/anomalyco/opencode/pull/68583)** — Routine model catalog refresh, coupled to #68383.

9. **[#67984 — fix(server): resolve ~/ and :line suffixes in fs.read paths](https://github.com/anomalyco/opencode/pull/67984)** (fixes #67892) — Fixes 404s when iOS users tap file paths in messages; small but high-impact for mobile.

10. **[#68429 — feat(server): experimental session context usage and raw endpoints](https://github.com/anomalyco/opencode/pull/68429)** — Two read-only GET endpoints for accurate session-context inspection, with zero changes to the LLM runner or DB schema. Useful for tooling/debugging.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Agent lifecycle control** — Foreground subagent execution (#64073), stopping agents on app close (#55214), and the desire for deterministic session behavior (#68314).
- **Desktop UX polish** — Voice/speech input (#33300), close-to-tray (#58035), sorting pinned threads (#68065), and color-coded permission boxes (#55486).
- **Model/provider expansion** — Requests to add new models to the Go subscription (e.g., Amazon Ergo 1.0, #68546) and free-tier model availability.
- **Observability & context** — Session context usage endpoints (#68429) and better visibility into what agents are doing.

## 7. Developer Pain Points

- **Windows console/encoding issues remain chronic** — Black-window flashes (#52266) and U+FFFD encoding corruption (#56292) are re-reports or long-lived, affecting Windows and non-English locales disproportionately.
- **Plugin/MCP hot-reload is fragile** — Multiple issues (#68514, #68584) show cold-start plugin resolution failures (`EISDIR`) and mid-call MCP teardowns. Two PRs are in flight, indicating active triage.
- **Agent runs that don't stop or stay put** — Agents continuing after app close (#55214) and silently switching models (#68314) erode trust, especially for unattended overnight runs.
- **Approval-prompt safety** — Focus-stealing approvals (#68565) risk accidental "Allow Always" grants, a security-adjacent UX gap.
- **Hardware/runtime compatibility regressions** — SSE4.2 requirement in the new Bun runtime (#59461) and Linux `Illegal instruction` (#65748) show that upgrading runtimes can strand users on older CPUs.

---

*Generated from github.com/anomalyco/opencode activity on 2026-12-06. Links point to issues/PRs by number.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-06

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remains high (24 issues, 5 PRs updated). The biggest thematic push today centers on **MCP stateless/dual-era support**, **provider robustness (Bedrock Ergo, Google AI Studio, OpenAI Completions)**, and a wave of **TUI/editor polish** fixes. Meanwhile, a long-standing rewrite proposal (#4609, "Rewrite pi in Rust") finally closed, signaling a settled architectural direction.

## 2. Releases

_No new releases in the last 24 hours._

## 3. Hot Issues

1. **#4609 [CLOSED] Rewrite pi in Rust** — 👍 13 · 13 comments
   The most-upvoted and most-discussed item today. Closure of this long-running proposal (opened 2026-05-17) suggests maintainers have resolved the language/architecture question. Worth tracking for any follow-up RFC.
   https://github.com/earendil-works/pi/issues/4609

2. **#10416 [OPEN] Support Stateless MCP (2026-07-28 spec)** — 👍 9 · 6 comments
   Requests dual-era MCP support in `pi-mcp` (stdio + Streamable HTTP) while preserving backward compatibility. This is the highest-signal open issue and a clear roadmap priority for interop with the newest spec.
   https://github.com/earendil-works/pi/issues/10416

3. **#12855 [CLOSED] Bedrock Ergo-1.0 max reasoning effort ignored** — 3 comments
   Pi clamps `max` to `high` and never sends the effort field on Converse requests. Reasoning-effort correctness on Bedrock is critical for cost/latency tuning.
   https://github.com/earendil-works/pi/issues/12855

4. **#12807 [OPEN] Every `registerProvider` call triggers a full model-runtime refresh**
   Each provider registration synchronously refreshes the whole model runtime — likely a scaling problem for extensions registering many providers. Good candidate for batching/debouncing.
   https://github.com/earendil-works/pi/issues/12807

5. **#12169 [CLOSED] openai-completions loses SSE error codes before retry classification**
   HTTP 200 SSE bodies carrying `code: 503` aren't retried. Silently converts retryable failures into hard stops — a reliability concern for anyone on OpenAI-compatible endpoints.
   https://github.com/earendil-works/pi/issues/12169

6. **#12769 [CLOSED] Migrate Google AI Studio provider to the Interactions API**
   Legacy `generateContent` suffers from dropped implicit caching and degraded cost. Migration keeps legacy configs intact.
   https://github.com/earendil-works/pi/issues/12769

7. **#12756 [OPEN] `/mcp` shows OAuth hints for `auth.provider` servers (e.g. Radius)**
   CLI was fixed for `pi mcp list|login|logout`, but the `/mcp` TUI still shows the wrong sign-in flow. Inconsistent UX between CLI and TUI.
   https://github.com/earendil-works/pi/issues/12756

8. **#12854 [CLOSED] `/compact` during a running turn aborts the turn**
   `AgentSession.compact()` unconditionally calls `abort()`, so typing `/compact` mid-run kills the in-flight turn instead of queueing. Surprising destructive behavior; users would clearly prefer queueing, as with other commands.
   https://github.com/earendil-works/pi/issues/12854

9. **#12846 [CLOSED] Queued steering messages blocked during long tool calls**
   During a 5-minute install, Enter still queues rather than being delivered. Makes the agent feel unresponsive; the only workaround is Esc (destructive).
   https://github.com/earendil-works/pi/issues/12846

10. **#12847 [CLOSED] Extensions never receive `message_end` for `triggerTurn:false` messages**
    Docs promise the hook fires; it doesn't. Extension authors relying on documented event semantics are affected.
    https://github.com/earendil-works/pi/issues/12847

(Honorable mentions: #12852 typed `providerError` on failed `AssistantMessage`; #12842 OSC 7577 resume hint lost due to exit code 0; #12840 WindTerm SGR 1006 misparsed as release.)

## 4. Key PR Progress

1. **#12859 [CLOSED] fix(subagent): gate `--model` forwarding on child-resolvable providers** (berlinguyinca)
   Fixes #12856 — the subagent example unconditionally forwards `--model`, breaking children when the parent's provider was registered in extension code (child runs `--no-extensions`). Solid, targeted fix.
   https://github.com/earendil-works/pi/pull/12859

2. **#12848 [OPEN] fix(ai): avoid duplicate reasoning aliases on replay** (c4pr1c3)
   Generalizes `opencode-go` replay normalization to every OpenAI Completions backend with `requiresReasoningContentOnAssistantMessages`, adding a two-turn replay regression. Reduces provider-specific hacks.
   https://github.com/earendil-works/pi/pull/12848

3. **#12845 [OPEN] fix(tui): hoist punctuation regex out of `findWordBackward`** (linchengfu)
   Trivial but genuine hot-path win — avoids recompiling the same regex on every word-jump keypress.
   https://github.com/earendil-works/pi/pull/12845

4. **#12858 [CLOSED] feat(tui): inline ghost-text suggestions for the editor** (j7nw4r)
   Four prior requests (#2164, #2223, #2278, #2355) were previously closed as "build a custom editor." This revisits with a minimal reference implementation — a meaningful TUI capability expansion.
   https://github.com/earendil-works/pi/pull/12858

5. **#12857 [CLOSED] fix(coding-agent): flush Select-Object stdout on Windows PowerShell 5.1** (6700xtdude-gif)
   `Select-Object` emits `PSCustomObject` into the pipeline, which the exit-suffix from #8842 doesn't handle. Narrows a longstanding Windows tool-execution gap.
   https://github.com/earendil-works/pi/pull/12857

## 5. Hot Discussions

_No discussion data was provided for this window._

## 6. Feature Request Trends

Distilling across the last-24h issues:

- **MCP spec modernization** — Dual-era stateless MCP (#10416) is the flagship ask; expectations are already set by the 2026-07-28 spec.
- **Provider/runtime robustness** — Retry classification (#12169), typed `providerError` (#12852), reasoning-effort passthrough (#12855), Google Interactions API (#12769), and Performance Library wiring (#12850) all point to a "correctness under failure" theme.
- **Extension API surface gaps** — Scroll control (#12671), selection text transform hook (#12849), and `message_end` for custom messages (#12847). Extensions are hitting the ceiling of what's currently exposable.
- **Session ergonomics** — Temporary in-memory sessions (#12853), non-destructive `/compact` (#12854), mid-tool steering delivery (#12846).
- **Editor/TUI quality-of-life** — Ghost-text suggestions (#12858), Arabic RTL (#11579), inline-code OSC 8 links (#12638).
- **Windows/PowerShell parity** — Continuous stream of Windows TUI/tool fixes (#12857, #11579, #12840).

## 7. Developer Pain Points

Recurring frustrations visible across today's threads:

- **Silent failure modes masked by string-only errors.** #12169 and #12852 both describe the same root cause: typed error info (HTTP status, `retry-after`, error code) is dropped at adapter boundaries, making retry/backoff behavior opaque and unconfigurable.
- **Commands that act before the agent is idle.** #12854 (`/compact` aborts running turn) and #12846 (steering messages stuck behind long tool calls) both punish users for typing at the "wrong time."
- **Docs vs. behavior drift.** #12847 (documented `message_end` never fires) and #12671 (no scroll API) show the extension API lags its own documentation.
- **Provider-specific leakage.** #12855 (Bedrock Ergo reasoning effort) and #12769 (Google AI Studio legacy caching) highlight how brittle per-provider paths still are.
- **Registration hot paths.** #12807's `registerProvider` → full runtime refresh is the kind of thing that looks fine at 2 providers and becomes pathological at 20.
- **CLI vs. TUI inconsistency.** #12756 — fixed one surface, missed the other.
- **Terminal-emulator edge cases.** #12840 (WindTerm SGR 1006) and #11579 (RTL in Windows Terminal) remain a persistent maintenance tax.

---

*Digest generated from GitHub activity on 2026-12-06 for `earendil-works/pi`.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-06

## 1. Today's Highlights

The community remains focused on **performance and session-management stability** under `qwen serve`: a fresh cluster of issues (#19230, #19232, #19252, #19253, #19254, #19256) exposes dispatch backlogs, leaked background shells, and hanging sub-sessions in unattached `create_sub_session` flows. CI remains noisy, with the long-running `E2E Tests` failure thread (#18342, 234 comments) still open alongside fresh dependency-CVE and CodeQL failures. On the positive side, a foundational release-engineering PR (#19268) proposes splitting vendored native binaries into per-platform optional packages, and a key performance bug in heredoc permission evaluation (#18857) was closed.

**No new releases in the last 24h.**

## 2. Releases

None.

## 3. Hot Issues

1. **#18342 — Main CI failed: E2E Tests (no test identified)** — [link](https://github.com/QwenLM/qwen-code/issues/18342)
   The single most active thread in the repo (234 comments, updated 2026-12-06). A provisional CI failure report that keeps accumulating discussion as main advances past the reported head. Signals that E2E flakiness is a persistent drain on maintainer attention.

2. **#18258 — Managed Agent gate: HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql** — [link](https://github.com/QwenLM/qwen-code/issues/18258)
   170 comments and still open. A fault-gate integration test failing under MySQL 8.4 / Java 21, with 28+ additional legs. The volume of comments indicates genuine investigation rather than a drive-by report.

3. **#13113 — Session becomes unopenable: "Transcript snapshot is too large to index"** — [link](https://github.com/QwenLM/qwen-code/issues/13113)
   P1 bug with a clean root cause: `file_history_snapshot` grows quadratically, and the 256 MiB index cap is hardcoded, so long-running sessions become permanently unopenable. Still open since September — a high-impact longevity bug.

4. **#18857 — PermissionManager.evaluateCompoundCommand re-parses heredoc commands hundreds of times (WASM), freezing ACP child** — [link](https://github.com/QwenLM/qwen-code/issues/18857)
   A large heredoc in `run_shell_command` spins a core at 100% for minutes until liveness SIGKILL. **Closed** on 2026-12-06 — good news for anyone running script-generation workloads.

5. **#18489 — `qwen serve` v0.28.7 worktree retention freezes event loop 6–8 min via O(N²) `.includes` on 300k-file snapshots** — [link](https://github.com/QwenLM/qwen-code/issues/18489)
   P1 performance regression in a multi-workspace daemon: full event-loop starvation that takes down `/health` and all routes. A stark example of scaling limits in the daemon path.

6. **#19230 — perf(managed-agent): resident Hosted Turn dispatch backlog and missing acknowledgements** — [link](https://github.com/QwenLM/qwen-code/issues/19230)
   Under a 32 arrivals/s JMeter load with 2,000 resident sessions, the public endpoint ACKs at P95 1.12 s but Java takes 130.40 s to first delivery. Newly filed instrumentation with hard numbers; it spawned a follow-up proposal (#19232) and a PR (#19270).

7. **#19232 — proposal: stop losing settled Hosted Turns and shrink the resident dispatch backlog** — [link](https://github.com/QwenLM/qwen-code/issues/19232)
   The actionable companion to #19230: Turns settle in the Harness journal but stay `ACCEPTED` in Java. Concrete, ordered fix list from measured data — a model example of a well-scoped performance issue.

8. **#19252 — Unattached `create_sub_session` leaks background shells via idle-reaper / active-work-hold deadlock** — [link](https://github.com/QwenLM/qwen-code/issues/19252)
   Sub-sessions with `attachCount === 0` permanently leak both session and shells. Already has a matching fix in PR #19256 — fast turnaround.

9. **#19253 — Unattached `create_sub_session` hangs indefinitely when a tool needs interactive permission approval** — [link](https://github.com/QwenLM/qwen-code/issues/19253)
   The sibling failure mode to #19252: fire-and-forget sub-sessions deadlock on an `ask` prompt with nobody to answer. Together these two issues define the unattached-sub-session risk surface.

10. **#18397 / #18408 — Scheduled dependency CVE audit failed; nightly CodeQL did not finish** — [#18397](https://github.com/QwenLM/qwen-code/issues/18397) · [#18408](https://github.com/QwenLM/qwen-code/issues/18408)
    Supply-chain and security automation is degraded: the CVE audit failed (possibly an npm audit endpoint outage) and CodeQL was cancelled, leaving the Security tab stale. Worth watching if you depend on these signals.

## 4. Key PR Progress

1. **#19268 — feat(release): split vendored native binaries into per-platform optional packages** — [link](https://github.com/QwenLM/qwen-code/pull/19268)
   Moves `ripgrep`, `session-scan`, and `landlock-run` out of the universal npm package into five per-platform optional dependencies. Cuts install size and download time for everyone — potentially the most broadly felt PR of the day.

2. **#19270 — perf(managed-agent): start the Harness reply deadline at delivery** — [link](https://github.com/QwenLM/qwen-code/pull/19270)
   Implements item A1 of #19232: queue wait time no longer counts against the exchange deadline. Directly addresses the 130 s P95 delivery latency.

3. **#19256 — fix(serve): clean up unattached spawned sub-sessions on settle or timeout** — [link](https://github.com/QwenLM/qwen-code/pull/19256)
   Fixes #19252 by allowing conditional teardown to abort orphaned background shells. A good example of issue-to-PR turnaround within 24 hours.

4. **#19249 — feat(managed-agent): delegate to pinned workspace experts and recover their original turns** — [link](https://github.com/QwenLM/qwen-code/pull/19249)
   Enables external workspace sessions to delegate to named experts from a pinned extension package, using each expert's saved model and MCP grants, with results relayed through the original launch turn.

5. **#18858 — feat(verify-pr): host-orchestrated bwrap backend for trusted-shared-kernel rounds** — [link](https://github.com/QwenLM/qwen-code/pull/18858)
   Opt-in Bubblewrap sandbox backend for `/verify-pr` on Linux, avoiding host-root bind mounts. Relevant to anyone using the PR-verification workflow with untrusted code.

6. **#17323 — feat(skills): surface unconfigured MCP dependencies at skill activation** — [link](https://github.com/QwenLM/qwen-code/pull/17323)
   SKILL.md files can declare `mcp:` dependencies; activation now reports missing servers plus remediation steps. Improves skill onboarding ergonomics.

7. **#17325 — feat(core): frame shell command output as untrusted external content** — [link](https://github.com/QwenLM/qwen-code/pull/17325)
   Adds the untrusted-content framing block to shell output — the last external surface missing it. Prompt-injection hardening consistent with `web-search`/`gitUtils`.

8. **#17321 — feat(core): derive image token estimates from resolution instead of flat constant** — [link](https://github.com/QwenLM/qwen-code/pull/17321)
   A header-only PNG/GIF/JPEG/WebP dimension parser replaces the flat 1600-token charge per image. Improves context accounting accuracy and cost predictability.

9. **#18167 — feat(core): carry the truncation output budget into subagent and ACP rejections** — [link](https://github.com/QwenLM/qwen-code/pull/18167)
   When output limits cut a tool call, the rejection now reports the budget spent on every harness surface (subagents, daemon, IDE sessions), not just the main loop. Better diagnosability.

10. **#19197 — fix(core,web-shell): preserve PR bindings on malformed snapshots and allow `/pr` recovery** — [link](https://github.com/QwenLM/qwen-code/pull/19197)
    Separates validation of authoritative PR binding fields from derived snapshot fields, and aligns Web Shell's `/pr` command with the CLI for recovery from corrupted state.

## 5. Hot Discussions

No discussion data was provided.

## 6. Feature Request Trends

- **Sandbox parity for web tools**: #19255 requests `web_search` / `web_fetch` inside `tools.executionSandbox`, which currently admits only a fixed tool allowlist — a recurring theme of sandboxed runtimes lacking feature parity.
- **Multi-agent / remote session visibility**: #18776 asks for remote sessions (via `experimental.agentCollaboration`) to appear in the native sub-session activity indicator, extending the multi-agent roadmap's UX surface.
- **Pre-dispatch lifecycle hooks for session-scoped MCP**: #19254 requests an opt-in preparation hook in `qwen serve` and `@qwen-code/sdk` so SDK hosts can prepare runtime MCP servers before dispatching a child session.
- **Managed-agent statelessness**: #18149 proposes widening Action parking beyond the first increment, pushing more Sessions out of residency while approvals are pending.
- **Prompt-cache observability**: #19129 proposes logging the likely cause when cached input tokens drop — a diagnostics-oriented feature rather than a capability.

## 7. Developer Pain Points

- **Daemon event-loop starvation at scale**: #18489 (6–8 min freezes from O(N²) `.includes` over 300k-file snapshots) and #19230 (130 s P95 Turn delivery) show that long-running, multi-workspace `qwen serve` deployments hit hard quadratic/backlog limits.
- **Unattached sub-sessions are a hazard class**: #19252 (leaked shells via reaper/hold deadlock) and #19253 (indefinite hang on interactive permission with no attached client) both stem from `attachCount === 0` fire-and-forget semantics — a design gap, not one-off bugs.
- **Session longevity ceiling**: #13113 and #18913 both hit the hardcoded 256 MiB transcript/index cap, making long sessions unopenable or un-previewable. The limit is structural, so the pain is guaranteed to recur.
- **CI and security automation noise**: #18342 (234 comments), #18258 (170 comments), #18397, #18408 — flaky E2E, fault-gate failures, and degraded audit/CodeQL runs erode trust in automated signals.
- **Permission-path CPU pathology**: #18857 (heredoc re-parsing freezing the ACP child) and the broader permission-perf cluster show that command evaluation can become a blocking bottleneck on realistic inputs.
- **Managed-agent resource bookkeeping gaps**: #17467 (`managed-config_install` missing from dependency traversal, dropping its closure) and #17424 (adoption tracker) point to resource-reference completeness issues that surface only in end-to-end adoption.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*