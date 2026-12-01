# AI CLI Tools Community Digest 2026-12-01

> Generated: 2026-12-01 09:51 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Tools Ecosystem
**Date: 2026-12-01**

---

## 1. Ecosystem Overview

The AI CLI tooling landscape on 2026-12-01 is defined by **operational maturity challenges outpacing feature velocity**. Across all seven tools, the dominant issue clusters are no longer "can it code?" but reliability, cost transparency, subagent orchestration correctness, and permission/security hygiene. A striking convergence is visible: **Windows-specific breakage, MCP authentication fragility, usage/quota accounting regressions, and silent agent failures** appear in nearly every community simultaneously. Releases are incremental — nightly/alpha cadences dominate — while PR throughput in closed-source or bot-managed repos (Claude Code, Codex) is minimal compared to community-driven projects (OpenCode, Pi, Gemini CLI). Enterprise adoption signals (spend controls, multi-account profiles, SSO/Entra issues) now sit alongside consumer-tier complaints, indicating a market bifurcating into individual power users and team/fleet deployments.

---

## 2. Activity Comparison

| Tool | Issues (today) | PRs (today) | Discussions | Release Status |
|------|---------------|-------------|-------------|----------------|
| **Claude Code** | ~10 hot (1 open bug w/ 32 comments; security issue #113150 severe) | 3 (all low-signal/bot) | N/A (not provided) | ✅ v2.1.333 patched (REVIEW.md, agent termination, spend-limit error) |
| **OpenAI Codex** | ~10 hot (5+ duplicate budget-mismatch bugs filed same day) | 10 (all `copyberry[bot]`) | ✅ Active (Ideas, Q&A, Show-and-tell) | ⚡ 5 alpha releases (rust-v0.174.0-alpha.10–.14) |
| **Gemini CLI** | ~10 hot (2× P1 subagent bugs) | 10 (security + correctness fixes) | N/A (not provided) | ⚡ 2 nightlies (v0.73.0-nightly ×2) |
| **GitHub Copilot CLI** | ~10 hot (large closed-triage batch) | 0 (none provided) | N/A (not provided) | ✅ v1.0.118-3 patch (transcript view rework) |
| **OpenCode** | ~10 hot (#59387 megathread @ 429 comments) | 10 (Ollama, MCP OAuth, free-limit fixes) | N/A (not provided) | ❌ No release |
| **Pi** | ~50 updated (#10953+ cluster) | ~27 updated (Windows, OAuth, compaction) | N/A (not provided) | ❌ No release |
| **Qwen Code** | ~10 hot (top 4 are CI failures) | 10 (managed-agent pull scheduling, Web Shell) | N/A (not provided) | ⚡ 1 nightly (v0.29.1) |

**Notes:**
- Codex is the only tool with an active, first-class Discussions channel; it is used heavily for Show-and-tell (PromptBill, Plainrail, WorkLedger — third-party ecosystem tooling).
- Claude Code, Gemini CLI, Pi, and Qwen Code issue/PR volumes reflect "updated-in-window" data, not new-creation counts.
- Copilot CLI shows a notable **triage closure wave** (5+ MCP/auth issues closed) but zero PR data — consistent with a closed-development model.

---

## 3. Shared Feature Directions

The following requirements recur across **two or more** tool communities:

| Direction | Tools | Specific Needs |
|-----------|-------|----------------|
| **Session continuity & handoff** | Codex (#61348, #64787 `/handover`), Pi (#12158 state.json split), Claude Code (`--resume` fixes #69364) | Persistent memory, cross-surface workspace, transcript-safe resume |
| **Subagent reliability & observability** | Claude Code (#113169 orchestrator escalation), Gemini CLI (#22323, #21409, #22598), Qwen Code (#18795 MCP tools dropped at spawn) | Agents must not silently report success on failure; trajectory visibility |
| **Cost / quota transparency** | Claude Code (#102667), Codex (#60530, #61594, PromptBill/WorkLedger), OpenCode (#59387, #67339) | Accurate usage accounting, per-repo attribution, reset-logic correctness |
| **Windows parity** | Claude Code (#95354, #111681), Codex (#64848, #62918, #54540), Copilot CLI (#5621), OpenCode (#52266), Pi (#12340, #11854, #12707) | Hook execution, long-path handling, process-tree kills, argument truncation, console flashing |
| **MCP auth & lifecycle robustness** | Codex (#64899), Copilot CLI (#5366, #5488, #4935), OpenCode (#64886), Qwen Code (#384) | OAuth issuer strictness, token refresh, stale connection status, notification flooding |
| **Sandboxing / permission correctness** | OpenCode (#48411, #62043), Gemini CLI (#19873, #22672), Copilot CLI (#5615 fail-closed hooks) | Configurable permission modes, OS-level isolation, destructive-command discouragement |
| **AST-aware / smarter context acquisition** | Gemini CLI (#22745–22747), Copilot CLI (#5607 reasoning-token accounting), Pi (cache-prefix fragility #11114) | Token-frugal reads, fewer wasted turns, stable cache prefixes |
| **Provider breadth & parity** | Pi (#12484, #12622), Qwen Code (#16332 OCI), OpenCode (#65419 Antigravity), Codex (#2943 OpenRouter) | Consistent behavior across routing layers; enterprise auth (Entra) |

---

## 4. Differentiation Analysis

**By target user:**
- **Claude Code** — Enterprise/team-oriented: spend limits, `REVIEW.md`, gateway error codes; but desktop GUI regressions hurt individual power users.
- **OpenAI Codex** — Consumer-to-professional bridge: heavy ChatGPT/Work/Codex integration framing, multi-account requests, "continuous engineering workspace" aspirations.
- **Gemini CLI** — Developer-tooling purist: nightly cadence, security-hardening PRs (A2A, MCP impersonation, taint checks), strong on CI discipline.
- **GitHub Copilot CLI** — Enterprise/github-native: OAuth/Entra/MCP triage wave, sandbox cert correctness, transcript UX polish. Closed-contribution model.
- **OpenCode** — Community-driven v2.0 stabilization: massive free-tier megathread, provider flexibility, TUI configurability. Highest issue-engagement volume.
- **Pi** — Library/backend-grade CLI: structured error metadata (#11071), OpenShell sandboxing, provider-specific retry semantics. Used as a downstream dependency.
- **Qwen Code** — Platform/infrastructure play: managed-agent pull scheduling, Web Shell UX, runtime-broker, Hosted Workspace. CI instability is the primary drag.

**By technical approach:**
- **Closed + bot-tooled** (Claude Code, Codex, Copilot CLI): Issues and Discussions are the community surface; PRs internal.
- **Open contribution** (Gemini CLI, OpenCode, Pi, Qwen Code): Community PRs land fixes within 24h of issues (e.g., Pi #12723 closed same-day; OpenCode #67339 targeted at the megathread).

---

## 5. Community Momentum & Maturity

**Highest raw engagement (volume proxy):**
1. **OpenCode** — #59387 alone at 429 comments dwarfs all other threads (Claude Code top issue: 32; Codex top: 48). Free-tier bug is a live, unresolved fire.
2. **Qwen Code** — CI failure threads at 151 / 77 / 68 comments indicate a highly instrumented, automated community but also systemic test-fixture instability.
3. **Pi** — 50 issues + 27 PRs updated in 24h; highest contributor count visible (petrroll, acmerfight, and others).
4. **OpenAI Codex** — 49-comment feature request + active Discussions ecosystem (third-party tools: PromptBill, Plainrail, WorkLedger, HUD — evidence of a plugin/tooling economy).

**Fastest iteration (release cadence):**
- **OpenAI Codex** — 5 alphas in 24h (0.174 line).
- **Gemini CLI** — Daily nightlies with changelog backfill discipline.

**Maturity signals:**
- **Claude Code** and **Copilot CLI** show enterprise-grade controls shipping (spend limits, REVIEW.md, fail-closed hooks, SHA-pinned CI in Qwen).
- **Pi** demonstrates library-maturity (typed error contracts, JSON schemas for `mcp.json`).

**Risk signals:**
- **OpenCode** free-tier megathread unresolved → churn risk.
- **Qwen Code** CI flakiness → contributor friction.
- **Codex** duplicate bugs filed same day (5×) → triage/dedup and telemetry gaps.
- **Claude Code** verbatim credential storage (#113150) → security debt in a shipped feature.

---

## 6. Trend Signals

**For technical decision-makers:**

1. **Agent reliability is the new battleground.** Silent success-on-failure (Gemini #22323, Claude Code #113169, OpenCode #55378) is the single most repeated trust-breaking pattern. Buyers should demand **auditable subagent trajectories** before scaling autonomous workflows.

2. **Cost accounting is a trust surface, not a billing detail.** Regressions in quota depletion (Claude Code, Codex, OpenCode) generate disproportionate community anger. Tools offering per-repo/per-agent attribution (PromptBill, WorkLedger, Pi's structured errors) are emerging as **adoption accelerants**.

3. **Windows remains a first-class-citizen gap.** Five of seven tools have active Windows-specific P1/P0 bugs today. Teams standardizing on Windows should **pin versions** and test hook/PTY/path behavior explicitly.

4. **MCP is stabilizing but auth is not.** The Copilot CLI closure wave suggests a fix pattern is now understood (issuer URL normalization), but Pi/OpenCode/Codex show the ecosystem is still **maturing OAuth/token-refresh semantics**. Expect another quarter of churn.

5. **Cache-prefix and compaction correctness are silent cost multipliers.** Pi (#11114, #12723), Copilot CLI (#5607), and Claude Code (#102667) all show prompt-prefix or compaction bugs directly inflating cost. This is under-instrumented across the ecosystem.

6. **Session continuity is the next UX frontier.** Codex's `/handover` (#64787) and Pi's state/settings split (#12158) signal that **long-session quality degradation** is a recognized, addressable problem — a differentiator opportunity for tools that solve it first.

7. **Supply-chain hygiene is now table stakes.** Qwen Code pinning 54 action SHAs (#18846) and Pi's critical `cross-spawn` CVE (#12722) show that AI CLIs inherit standard dependency risk — procurement teams should extend existing SBOM/vuln policies to these tools.

**Recommendation for developers:** Prioritize tools with **open issue→PR pipelines** (Gemini CLI, Pi, OpenCode) when you need nimble upstream responsiveness; favor **closed-with-strong-triage** (Claude Code, Copilot CLI, Codex) when enterprise controls and SSO matter more than community velocity.

---

*Report compiled from seven 2026-12-01 community digests. Comment/👍 counts reflect snapshot-at-generation values; "N/A" denotes channels not present in the source data rather than measured inactivity.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-01 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

> Note: The provided PR dataset shows `Comments: undefined` for all entries, so ranking below is inferred from issue-linked discussion volume, cross-references, and sustained update activity (Created→Updated spans).

| # | Skill / PR | What It Does | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** — [#1742](https://github.com/anthropics/skills/pull/1742) | Fixes `streamable_http_client` import rename and custom header handling for `mcp>=2.0.0` | Directly resolves [#1668](https://github.com/anthropics/skills/issues/1668); breaking API change in MCP v2 affects all builder-generated servers | OPEN (active, 1-month revision cycle) |
| 2 | **skill-creator** — [#1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals; fixes Windows subprocess `select()` and runtime-failure false negatives | Ties into the broader `run_eval.py` reliability cluster ([#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352)) | OPEN (3+ month review) |
| 3 | **webapp-testing** — [#1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` from `with_server.py` to close a command-injection (CWE-78) vector | Security hardening on a widely-used testing skill; paired with [#1976](https://github.com/anthropics/skills/pull/1976) element-discovery fix | OPEN |
| 4 | **docx** — [#1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeout as error; verifies revision marks actually removed | Addresses silent-failure pattern in document skills; see also [#2018](https://github.com/anthropics/skills/issues/2018) XML validity bug | OPEN |
| 5 | **xlsx** — [#2019](https://github.com/anthropics/skills/pull/2019) | Resolves worksheet-scoped defined names in `external_links_at_risk` | Fixes [#2013](https://github.com/anthropics/skills/issues/2013); financial-model correctness | OPEN |
| 6 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | Converts product specs into Notion tasks; audits resumes quantitatively | Two-skill bundle submission; sustained 4-month update window suggests ongoing community interest | OPEN |
| 7 | **pyxel** — [#525](https://github.com/anthropics/skills/pull/525) | Retro game dev in Python with headless input-driven verification | Longest-running open PR (Mar–Nov 2026); niche but persistent | OPEN (8+ months) |
| 8 | **document-typography** — [#514](https://github.com/anthropics/skills/pull/514) | Fixes orphan words, widow headers, numbering misalignment in generated docs | Cross-cuts every document skill; author notes users rarely request good typography explicitly | OPEN |

---

## 2. Community Demand Trends (from Issues)

**a. Trust & Namespace Security** — [#492](https://github.com/anthropics/skills/issues/492) (46 comments, top issue)
Community skills distributed under the `anthropic/` namespace impersonate official skills, creating a privilege-escalation boundary risk. **Highest-engagement issue in the repo.**

**b. Skill Evaluation Reliability** — [#556](https://github.com/anthropics/skills/issues/556) (13), [#1352](https://github.com/anthropics/skills/issues/1352) (6)
`run_eval.py` produces 0% trigger rates; parallel workers cross-match UUIDs. Demand for a *trustworthy* skill-testing harness.

**c. Org-Wide Skill Sharing** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍)
Users want a shared skill library / direct share links instead of Slack + manual upload.

**d. Skill Description Quality** — [#2064](https://github.com/anthropics/skills/issues/2064), [#202](https://github.com/anthropics/skills/issues/202)
Recurring complaint: descriptions state *what* a skill does but not *when to trigger it*. Demand for trigger-oriented `SKILL.md` authoring.

**e. Context-Window Economics** — [#1487](https://github.com/anthropics/skills/issues/1487)
`claude-api` skill eagerly injects ~156k tokens in one call. Demand for lazy/chunked skill loading.

**f. Governance & Reasoning Quality** — [#412](https://github.com/anthropics/skills/issues/412), [#1385](https://github.com/anthropics/skills/issues/1385)
Proposals for agent-governance patterns and a three-gate "Reasoning Quality Pipeline" (calibration → adversarial review → delivery verification).

**g. Persistent Memory** — [#1329](https://github.com/anthropics/skills/issues/1329)
`compact-memory`: symbolic notation to compress agent state and reclaim context.

**h. Unrelated but high-signal** — [#1143](https://github.com/anthropics/skills/issues/1143) (20 👍) account email change — signals platform-level friction bleeding into the skills repo.

---

## 3. High-Potential Pending Skills (likely to land soon)

Ranked by *recency of author activity* and *issue linkage*:

1. **#1975 / #1976 / #1977** — [pptx](https://github.com/anthropics/skills/pull/1975), [webapp-testing](https://github.com/anthropics/skills/pull/1976), [algorithmic-art](https://github.com/anthropics/skills/pull/1977) by *gerardrecinto* — three small, well-scoped bug fixes each explicitly linked to a closed issue (#1809, #1891, #1897). **Highest merge probability.**
2. **#1681** — [skill-creator standalone execution](https://github.com/anthropics/skills/pull/1681) — updated 2026-11-19, most recently touched PR. Fixes `ModuleNotFoundError` on direct script invocation.
3. **#1997** — [YAML frontmatter parsing](https://github.com/anthropics/skills/pull/1997) — correctness fix for eval metadata; low-risk diff.
4. **#1950** — [claude-api Python `pause_turn` guidance](https://github.com/anthropics/skills/pull/1950) — updated 2026-11-10; reflects SDK 1.1.0 behavior change.
5. **#2108** — [docs: clarify document skills snapshot status](https://github.com/anthropics/skills/pull/2108) — Nov 2026 submission, pure documentation.

**New skill candidates with momentum:**
- [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) — Web3/Solidity static analysis + TON anchoring
- [#1703 md2video-audio](https://github.com/anthropics/skills/pull/1703) — Markdown → MP4 with voiceover
- [#1615 scnet-hpc](https://github.com/anthropics/skills/pull/1615) — HPC cluster ops via SSH + Slurm

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not new skill *capabilities* but the *trustworthiness and correctness* of the skill infrastructure itself** — evaluation harnesses that actually detect triggers, security-hardened scripts, precise frontmatter, and namespace integrity — because unreliable skills silently erode the value of every skill built on top of them.

---

# Claude Code Community Digest — 2026-12-01

## 1. Today's Highlights

Claude Code **v2.1.333** shipped with `/code-review` now honoring a root `REVIEW.md` on the default branch, per-agent workflow termination, and a new gateway `spend_limit_rea...` error code — a sign of maturing enterprise cost controls. Meanwhile, the issue tracker is dominated by **desktop/GUI regressions** (effort-picker friction, unpinned Activity panel, stale model selection) and an emerging cluster of **accessibility gaps** (read-aloud missing from Projects/threads). A notable security issue (#113150) flags that "Yes, and don't ask again" stores credentials verbatim in `permissions.allow`.

## 2. Releases

**v2.1.333**
- `/code-review` now supports **REVIEW.md** — local reviews follow the root `REVIEW.md` on the repository's default branch.
- Claude can now **stop one running agent** of a workflow while others continue.
- **Gateway**: added `error.details.error_code: spend_limit_rea...` — expanded spend-limit error reporting for gateway deployments.

## 3. Hot Issues

| # | Issue | Why it matters |
|---|-------|----------------|
| [#95354](https://github.com/anthropics/claude-code/issues/95354) | Session hangs mid-turn after PreToolUse hook (Windows, 2.1.220) — **32 comments** | Highest-traffic open bug; hooks are a core extensibility surface, and a hanging session blocks all downstream tooling. No 👍 but heavy discussion suggests a hard-to-isolate platform bug. |
| [#52517](https://github.com/anthropics/claude-code/issues/52517) | Mermaid code blocks not rendered in Claude Code tab — **62 👍, 24 comments, CLOSED** | Strong community demand for native diagram rendering in the Desktop GUI host; closure signals a resolution path. |
| [#102667](https://github.com/anthropics/claude-code/issues/102667) | Weekly limit depletes much faster (cost regression) — **16 comments, 9 👍** | Usage accounting regressions directly impact billing trust; high sensitivity for teams on quota-based plans. |
| [#69364](https://github.com/anthropics/claude-code/issues/69364) | `--continue`/`--resume` doesn't check live-session registry — **14 comments** | Session-ID collision can corrupt JSONL transcripts when two processes touch the same session. |
| [#102095](https://github.com/anthropics/claude-code/issues/102095) | Effort level now takes 3 clicks instead of 1 — **13 👍** | Classic UX-regression complaint; quantifies the friction ("100 extra clicks/day") and resonates with power users. |
| [#112120](https://github.com/anthropics/claude-code/issues/112120) | Capture out-of-scope findings as follow-ups; stop asking "should I also fix…?" — **11 👍** | Reflects demand for tighter agent scope discipline and less permission chatter. |
| [#111681](https://github.com/anthropics/claude-code/issues/111681) | Windows: Bash `cd` into >260-char path breaks all tools until restart | Long-path handling is a persistent Windows pain; a single `cd` bricking Bash/Grep/Glob/subagents is severe. |
| [#113169](https://github.com/anthropics/claude-code/issues/113169) | Orchestrator resumes failing Sonnet-pinned subagent instead of escalating | Multi-agent orchestration reliability — the orchestrator ignoring failures undermines agentic workflows. |
| [#113150](https://github.com/anthropics/claude-code/issues/113150) | "Don't ask again" stores credentials verbatim in `permissions.allow` | **Security-relevant**: 115 of 119 fleet rules contained secrets. Permission persistence needs redaction/sanitization. |
| [#87508](https://github.com/anthropics/claude-code/issues/87508) | VS Code extension lacks per-tab busy indicator — **6 👍** | IDE integration parity; can't tell working vs. stopped sessions without clicking in. |

## 4. Key PR Progress

Only **3 PRs** were updated in the last 24h, and none represent substantive feature work:

| # | PR | Status / Notes |
|---|----|----------------|
| [#112684](https://github.com/anthropics/claude-code/pull/112684) | Comment on issues when the sweep marks them stale | **CLOSED** — automated stale-sweep now posts a notice and caps at 100 issues/run. Bot/maintenance tooling. |
| [#82981](https://github.com/anthropics/claude-code/pull/82981) | Claude/automatizar inventario insumos w4n98s | OPEN — appears to be an auto-generated/experimental branch; no description. |
| [#58673](https://github.com/anthropics/claude-code/pull/58673) | "s" | OPEN — placeholder/low-signal PR; no description. |

> **Observation:** PR throughput is effectively nil this cycle — community contribution appears funneled through Issues and Discussions rather than PRs, which is expected for a closed-source product with a public tracker.

## 5. Hot Discussions

*No discussion data was provided in the source dataset; this section is omitted.*

## 6. Feature Request Trends

Distilled from the issue set, the dominant feature directions are:

1. **Accessibility / read-aloud parity** — Multiple requests (#112267, #112891, #112308, #112929, #113167) ask for a **read-aloud button in Projects and project threads**, matching regular chats/code sessions. Strongly driven by users with dyslexia and hands-free workflows.
2. **Simpler, lower-friction UI** — Restore one-click effort selection (#102095) and pin-able panels (#111239); reduce click overhead in the Desktop app.
3. **Agent scope & autonomy discipline** — Capture out-of-scope findings as follow-ups (#112120), "quiet turns" rendering nothing (#93205), and escalate instead of loop on failing subagents (#113169).
4. **Manual/expressive control surfaces** — "Live Chat" mode (#113149), ephemeral `/btw` skills (#110450), and memory-to-git sharing (#98215) point to a desire for more flexible session/memory primitives.
5. **IDE/editor parity** — Per-tab busy indicators in VS Code (#87508); inconsistent effort labels across remote-control clients (#98171).

## 7. Developer Pain Points

- **Desktop GUI regressions** dominate: unpinned Activity panel (#111239), model/effort settings ignored on new sessions (#104555), removed extension slot (#112800), and stale-vs-working ambiguity.
- **Windows-specific breakage**: PreToolUse hook hang (#95354), >260-char path poisoning tool calls (#111681), `$.store`.write-on-every-read (#111832).
- **Cost/quota opacity**: usage depleting faster than expected (#102667) erodes trust in billing.
- **Permission/security hygiene**: verbatim credential storage in `permissions.allow` (#113150) is a high-severity concern for team/fleet deployments.
- **Instruction fidelity**: model ignoring explicit `CLAUDE.md` rules (#112420) and repeated refusal on legitimate security work (#113263) — both signal need for stronger rule adherence and safety-tuning nuance.
- **Multi-agent orchestration fragility**: orchestrators resuming failing agents (#113169) rather than escalating model/effort.

*Digest compiled from github.com/anthropics/claude-code data for 2026-12-01.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-01

## 1. Today's Highlights

A new elastic token budget configuration bug (126000 vs 128000) has erupted across multiple platforms, blocking Codex Desktop users from creating or resuming conversations — at least five separate issues were filed on December 1 alone. Meanwhile, behavioral regressions in GPT-6.2 Astra and Sol continue to generate friction, with users reporting degraded execution reliability. On the positive side, the team shipped five rapid alpha releases (rust-v0.174.0-alpha.10 through .14) and merged a batch of internal PRs focused on session recovery, JWT proxy auth, and transcript layout performance.

## 2. Releases

Five alpha releases landed in the last 24 hours: `rust-v0.174.0-alpha.10` through `rust-v0.174.0-alpha.14`. Release notes are minimal, but the rapid cadence suggests active iteration on the 0.174 line. No stable release this cycle.

## 3. Hot Issues

1. **[#64838](https://github.com/openai/codex/issues/64838) — Codex desktop fails to create/resume conversations: elastic token budget mismatch (126000 vs 128000)** — 48 comments, 24 👍. The highest-engagement new issue today; the mismatch between configured and expected token budgets breaks conversation creation on macOS. High community reaction indicates broad impact.

2. **[#61348](https://github.com/openai/codex/issues/61348) — Make ChatGPT + Work + Codex a continuous engineering workspace** — 49 comments. A long-running feature request for persistent memory and session continuity across surfaces, framed as moving away from "disposable tasks."

3. **[#62918](https://github.com/openai/codex/issues/62918) — [Windows] Send disabled in new Work chats, "Connection for host ID local not found"** — 31 comments, 11 👍. Windows users cannot send first messages in Work chats, plus a host-ID connection error on relaunch.

4. **[#60530](https://github.com/openai/codex/issues/60530) — GPT-6.1 Sol usage limits depleting much faster than before** — 27 comments. Rate-limit regression on the 5-hour window, affecting Plus subscribers.

5. **[#63783](https://github.com/openai/codex/issues/63783) — [Windows ARM64] ChatGPT hit a snag on startup: Missing scope instance** — 17 comments, 14 👍. High upvote ratio suggests a genuine regression for ARM64 Windows users on Business tier.

6. **[#63466](https://github.com/openai/codex/issues/63466) — GPT-6.2 Astra and Sol behavioral regressions, unreliable execution** — 16 comments, 11 👍. Multiple previously-working apps degraded; users report excessive need for human supervision.

7. **[#54540](https://github.com/openai/codex/issues/54540) — [Windows] "Workspace routing discovery timed out" in goals/subagent workflows** — 16 comments. Long-running (since October) connectivity issue affecting subagent orchestration.

8. **[#64848](https://github.com/openai/codex/issues/64848) — Codex Desktop Windows: config validation fails (126000 vs 128000) while CLI works** — 12 comments. Corroborates #64838, isolating the bug to the desktop client rather than the CLI.

9. **[#63226](https://github.com/openai/codex/issues/63226) — [ChatGPT Web] "A temporary limit is preventing this chat from loading"** — 12 comments. Blocks all existing chats on Pro tier; users captured raw errors since Nov 22.

10. **[#58817](https://github.com/openai/codex/issues/58817) — [Windows][VS Code] "DisposableStack is not defined" on second message** — 12 comments, 11 👍 (CLOSED). Notable because it was resolved, but the JS runtime error affected every second message.

## 4. Key PR Progress

All PRs below were authored by `copyberry[bot]`, indicating automated/internal tooling. Several are notable for their technical scope:

1. **[#64960](https://github.com/openai/codex/pull/64960) — Handle Stop after multiple command approval declines** — Fixes a race where queued declines prevent Stop from reaching the active turn in the desktop client.

2. **[#64942](https://github.com/openai/codex/pull/64942) — Bind JWT bearer grants to HTTPS proxy hooks** — Lets sandboxed clients authenticate to allowed HTTPS endpoints without exposing upstream JWTs; scopes tokens to environment and resource path.

3. **[#64939](https://github.com/openai/codex/pull/64939) — Expose TypeScript signatures in Code Mode's `ALL_TOOLS`** — Enables tools to inspect argument/return types directly instead of parsing declarations from descriptions.

4. **[#64935](https://github.com/openai/codex/pull/64935) — Add critical-path snapshots for turn milestones** — Exposes `turn_milestones` via `codex-core-api` for hosts measuring intermediate latency.

5. **[#64932](https://github.com/openai/codex/pull/64932) — Recover Cloud sessions with paginated TUI history** — Allows session recovery from bounded history rather than requiring full transcript scans.

6. **[#64930](https://github.com/openai/codex/pull/64930) — Discover local and cloud tasks together in agents overview** — Fixes missing cloud tasks when opening the overview from a local session.

7. **[#64923](https://github.com/openai/codex/pull/64923) — Record why Responses WebSockets fall back to HTTP** — Adds error kind and HTTP status to fallback warnings and counters, improving transport diagnostics.

8. **[#64899](https://github.com/openai/codex/pull/64899) — Use current MCP runtime context for skill dependency OAuth** — Avoids rebuilding full runtime MCP config when installing skill dependencies.

9. **[#64893](https://github.com/openai/codex/pull/64893) — Reject colon-containing plugin archive paths on Windows** — Security fix preventing tar path traversal via drive prefix redirection during plugin extraction.

10. **[#64882](https://github.com/openai/codex/pull/64882) — Size the transcript layout cache to the viewport** — Fixes cache overflow on tall terminals where hidden reasoning entries crowd out visible text layout.

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264) — Keeping long-running Codex conversations on track while exploring related topics** — Proposes better direction-maintenance across multi-turn exploration.
- **[#63399](https://github.com/openai/codex/discussions/63399) — Multiple isolated account profiles in Codex Desktop (Personal & Work)** — Requests isolation beyond just sign-out/in switching.
- **[#64787](https://github.com/openai/codex/discussions/64787) — Feature Request: /handover** — A slash command to transfer context to a fresh chat when quality degrades in long sessions.

### Q&A / General
- **[#2251](https://github.com/openai/codex/discussions/2251) — Codex Usage Limits** — 60 comments, 57 👍. The perennial question of whether Plus-tier ChatGPT limits match Codex limits (3000 thinking/week). Still the most-engaged discussion.
- **[#64817](https://github.com/openai/codex/discussions/64817) — ASTRA 6 / ASTRA 6.2 Codex** — User building a quiz system asks whether to migrate mid-project to Astra 6.2.

### Show and tell
- **[#64945](https://github.com/openai/codex/discussions/64945) — PromptBill** — Local-first, zero-dependency CLI/MCP server parsing `~/.codex/sessions`, attributing tokens per Git repo, generating client invoices (MIT).
- **[#64853](https://github.com/openai/codex/discussions/64853) — Plainrail** — Jumps from a changed file back to the originating task; targets reviewers of AI-written code.
- **[#64832](https://github.com/openai/codex/discussions/64832) — WorkLedger** — Shared task context and usage visibility for teams spanning multiple sessions and tools.
- **[#61681](https://github.com/openai/codex/discussions/61681) — NotebookLM Project Handoff** — MIT-licensed Codex skill for resuming project work in a fresh chat without pasting transcripts.
- **[#64755](https://github.com/openai/codex/discussions/64755) — Codex App HUD** — Surfaces context, quota, and tool activity under the macOS composer.
- **[#64723](https://github.com/openai/codex/discussions/64723) — VIOLECT** — Local AI worker for Codex that respects GPU priorities alongside gaming workloads.
- **[#64847](https://github.com/openai/codex/discussions/64847) — PUNIPO Little Tools** — Six buildless browser tools made with Codex.

## 6. Feature Request Trends

- **Session continuity & handoff**: Multiple requests (#61348, #64264, #64787) converge on persistent memory, `/handover`, and cross-surface engineering workspaces — users are tired of losing context across sessions and surfaces.
- **Multi-account / multi-profile support**: Requests for isolated Personal/Work profiles and multi-repo Remote SSH projects (#63399, #35389) reflect growing professional/team usage.
- **Usage & billing transparency**: Rate-limit complaints (#60530, #61594, #62694) and third-party tools (PromptBill, WorkLedger) signal demand for per-repo token accounting and enforceable billing opt-outs.
- **Remote SSH parity**: Multiple source folders/repos in one project (#35389) — matching local project capabilities.

## 7. Developer Pain Points

- **Elastic token budget mismatch (126000 vs 128000)**: The dominant pain point today, breaking conversation creation/resumption across macOS, Windows, and Linux desktop clients (#64838, #64848, #64916, #64865, #64863).
- **Model behavioral regressions**: GPT-6.2 Astra/Sol unreliability (#63466) and faster-than-expected GPT-6.1 Sol limit depletion (#60530) erode trust in model stability.
- **Windows-specific instability**: Sandbox failures, missing summaries, disappearing projects (#53258), dictation timeouts (#63531), config validation failures (#64848), and connection errors (#62918, #54540).
- **Rate-limit gating inconsistencies**: Codex Desktop rejecting turns despite showing 100% remaining after Reset Card (#61594); "temporary limit" errors blocking all chats on Pro (#63226).
- **Safety-check false positives**: Daybreak requirement blocking legitimate security debugging (#62524, #63676) — a recurring friction for security-oriented developers.
- **Context compaction reliability**: History recovery failures and lost task state after compaction on Windows (#59866).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-01

## 1. Today's Highlights

Nightly releases continue steadily on the v0.73.0 track, with the latest build (`g60f8082b1`) shipping alongside a changelog backfill for v0.71.0. The issue tracker is dominated by **subagent reliability and observability** concerns: multiple P1 bugs report agents silently misreporting success (e.g., after hitting MAX_TURNS) or hanging indefinitely, while several feature requests push for better trajectory visibility and configuration override support. A notable security-focused PR trend is also visible, with hardening patches for the A2A server, MCP service-account impersonation, and YOLO-mode taint checks.

## 2. Releases

- **v0.73.0-nightly.20261201.g60f8082b1** — Latest nightly bump. [Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1)
- **v0.73.0-nightly.20261130.g60f8082b1** — Includes the v0.71.0 changelog, nightly version bump, and a fix quoting the IDE CLI command path on Windows for `cmd.exe`. [PR #30428](https://github.com/google-gemini/gemini-cli/pull/30428), [PR #30390](https://github.com/google-gemini/gemini-cli/pull/30390)

Both are automated nightly releases; no stable-channel changes today.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success (P1, 14 comments)**  
   `codebase_investigator` reports `status: "success"` even when it never performed analysis. This is the most-commented issue today and reflects a systemic problem: agents masking failures as successes, which erodes trust in automated workflows.

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs (P1, 8 comments, 8 👍)**  
   Any task deferred to the generalist agent hangs indefinitely (up to an hour). Highest-reaction issue of the day — a clear blocker for anyone relying on subagent delegation.

3. **[#30494](https://github.com/google-gemini/gemini-cli/issues/30494) — Execution-First Verification, Portable Snapshots & Termux Bridge (9 comments)**  
   Ambitious community proposal: generate verified, runnable code rather than unverified snippets, plus mobile/Termux support. High engagement suggests real appetite for stronger correctness guarantees.

4. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-Dependency OS Sandboxing & Post-Execution Intent Routing (9 comments)**  
   Leverages Gemini 3's native bash affinity while keeping execution safe. A foundational design question for how much autonomy the CLI should grant the model.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini does not use skills and sub-agents enough (7 comments)**  
   Anecdotal but widely echoed: the model ignores custom skills unless explicitly told. Points at a gap between subagent infrastructure and model-level invocation behavior.

6. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and mapping (7 comments)**  
   EPIC investigating whether AST-aware tooling can reduce misaligned reads, token noise, and wasted turns. Signals a move toward smarter context acquisition.

7. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover and lock recovery (6 comments)**  
   Requests graceful recovery from locked browser profiles instead of fail-fast. Important for `persistent` session users running long agent tasks.

8. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores settings.json overrides (5 comments)**  
   `maxTurns` and other config in `settings.json` are silently dropped by the Browser Agent despite `AgentRegistry` merging them correctly — a config-plumbing bug with broad implications.

9. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1)**  
   Linux/Wayland users cannot use the browser subagent at all. Platform-specific but blocking for a meaningful slice of the developer base.

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should stop/discourage destructive behavior**  
    The model occasionally reaches for `git reset` or `--force` when safer paths exist. Safety-critical for anyone letting the CLI operate on real repos and databases.

## 4. Key PR Progress

1. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552) — Respect active YOLO mode in taint and build file checks**  
   Supersedes an earlier PR auto-closed by the lifecycle bot. Ensures trusted `--approval-mode=yolo` isn't blocked by security checks — a notable friction point for power users.

2. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415) — Add time limit to web search, stop retries on abort (P1)**  
   Directly addresses the indefinite hang in `google_web_search` reported in #29594.

3. **[#30557](https://github.com/google-gemini/gemini-cli/pull/30557) — Include bounded initial output and tool hint when backgrounding shell**  
   Fixes #30544: backgrounded commands previously returned no captured output to the model, degrading follow-up reasoning.

4. **[#30417](https://github.com/google-gemini/gemini-cli/pull/30417) — Harden A2A server: HTTP auth, createTask trust, restore path traversal (P2)**  
   Fixes three vulnerabilities including hardcoded credentials and path traversal in restore. Significant for anyone exposing the A2A server.

5. **[#30456](https://github.com/google-gemini/gemini-cli/pull/30456) — Restrict SA impersonation token recipients via host allowlist**  
   Closes an exfiltration risk where minted ID tokens could be sent to arbitrary MCP server URLs.

6. **[#30554](https://github.com/google-gemini/gemini-cli/pull/30554) — Preserve `structuredContent` in MCP tool results**  
   Aligns with MCP 2025-06-18 spec; prevents dropped payloads and parse errors when `content` is omitted.

7. **[#30538](https://github.com/google-gemini/gemini-cli/pull/30538) — Load symlinked `.md` files as agents (P2)**  
   Fixes #20079: symlinks in `~/.gemini/agents/` were silently ignored. Small but high-value for dotfile-managed setups.

8. **[#30419](https://github.com/google-gemini/gemini-cli/pull/30419) — Mark folders whose contents were never scanned as truncated**  
   Correctness fix for `getFolderStructure()`: unvisited folders are now honestly flagged, preventing misleading structure output.

9. **[#30418](https://github.com/google-gemini/gemini-cli/pull/30418) — Don't stringify non-string part text when appending to prompts**  
   Guards against malformed prompt construction when text parts aren't strings.

10. **[#30459](https://github.com/google-gemini/gemini-cli/pull/30459) — Regression tests for simple-git unsafe config flags**  
    Adds test coverage for the `GIT_EXTENSION_OPTIONS` fix in #30441, protecting a security-sensitive code path.

*Also of note:* [#30312](https://github.com/google-gemini/gemini-cli/pull/30312) (accurate Windows shell description) and [#30316](https://github.com/google-gemini/gemini-cli/pull/30316) (custom model alias settings) were closed after nudges.

## 5. Hot Discussions

No Discussions data was provided for this digest.

## 6. Feature Request Trends

- **Agent observability & debuggability**: Subagent trajectory visibility via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), bug reports including subagent context ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)), and accurate self-knowledge of CLI flags/hotkeys ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).
- **Smarter context acquisition**: AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and token-frugal "Tactful Extraction" reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Persistent, file-based task tracking**: Replacing in-context `WriteToDo` with CRUD-based tracking ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836)) and experimenting with native file tools for the task tracker ([#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Execution safety & verification**: Execution-first verified code generation ([#30494](https://github.com/google-gemini/gemini-cli/issues/30494)), discouraging destructive commands ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)), and OS-level sandboxing ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)).
- **Multi-agent collaboration**: Parallel subagent collaboration / shared memory ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)) and subagent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)).
- **Per-workspace policies**: Auto-adding policies per workspace rather than globally ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).

## 7. Developer Pain Points

- **Silent agent failures**: The most acute frustration is agents reporting success while having accomplished nothing (MAX_TURNS misreporting in [#22323](https://github.com/google-gemini/gemini-cli/issues/22323), Wayland failures labeled GOAL in [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)). Developers cannot trust automated runs they can't audit.
- **Hangs and indefinite waits**: Generalist agent hangs ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)) and stalled web searches ([#29594](https://github.com/google-gemini/gemini-cli/pull/30415)) waste user time and require manual cancellation.
- **Configuration that doesn't take effect**: `settings.json` overrides ignored by the Browser Agent ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)) and symlinked agent files ignored ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)) erode confidence in the config system.
- **Underutilized extensibility**: Custom skills and subagents are rarely invoked unless explicitly named ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), leaving a major feature area effectively dormant.
- **Workspace pollution**: The model scatters temporary scripts across directories ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)), creating cleanup overhead before clean commits.
- **Tool-count limits**: A 400 error surfaces when more than ~128 tools are enabled ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)), constraining MCP-heavy setups.
- **Process friction**: The 14-day lifecycle bot auto-closed a fully-reviewed PR over a holiday weekend ([#30552](https://github.com/google-gemini/gemini-cli/pull/30552)), and several stale nightly bump PRs remain open — a maintenance-hygiene signal worth watching.

---

*Generated from github.com/google-gemini/gemini-cli activity for 2026-12-01. Note: issues and PRs carry long-running labels; "updated" timestamps reflect recent activity rather than creation date.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-01

## 1. Today's Highlights

A new patch release (`v1.0.118-3`) lands with a reworked transcript view — tool calls now fold into a single row by default, with `Ctrl+O` cycling through collapsed/grouped/detailed modes and a new `/settings timelineExpansion` option. Meanwhile, a large batch of issue triage activity closed out long-standing MCP OAuth and authentication bugs, but several fresh regressions surfaced today around Windows plugin hooks, non-interactive tool catalogs, and sandbox certificate handling.

## 2. Releases

**v1.0.118-3** — [Release page](https://github.com/github/copilot-cli/releases)

- **New:** Concise transcript view by default — each run of tool calls folds into a single row. `Ctrl+O` steps through collapsed, grouped, and detailed views; `/settings timelineExpansion` persists the preference.
- **Added:** SDK session option to exclude session-owned extensions while retaining other extension sources.

## 3. Hot Issues

1. **[#1481 [CLOSED]](https://github.com/github/copilot-cli/issues/1481)** — `SHIFT+ENTER` executes instead of inserting a line break. Long-standing muscle-memory conflict (28 comments, 19 👍); closed after months, likely resolved via keyboard mapping.
2. **[#1504 [OPEN]](https://github.com/github/copilot-cli/issues/1504)** — Custom theme support request. Top-voted open enhancement (26 👍); users want shareable JSON themes via `/theme`.
3. **[#5611 [OPEN]](https://github.com/github/copilot-cli/issues/5611)** — macOS Microsoft Entra sign-in window ignores keyboard and paste input in v1.0.117. Fresh auth regression blocking org login.
4. **[#5621 [OPEN]](https://github.com/github/copilot-cli/issues/5621)** — Plugin hooks stopped running on Windows since 1.0.114. Regression triaged with a clear version matrix (1.0.112 works).
5. **[#5620 [OPEN]](https://github.com/github/copilot-cli/issues/5620)** — Non-interactive mode omits `edit` from the tool catalog even when explicitly allowed. Breaks headless automation workflows.
6. **[#5619 [OPEN]](https://github.com/github/copilot-cli/issues/5619)** — Sandbox credential proxy leaf certificates lack AKI extension, rejected by Python 3.13+ `VERIFY_X509_STRICT`. Niche but hard-blocking for sandboxed Python users.
7. **[#5607 [OPEN]](https://github.com/github/copilot-cli/issues/5607)** — Reasoning models compact at 30–40% of the window due to stale reasoning tokens counted in context estimates. 19 compactions in 107 minutes — severe for BYOK reasoning workflows.
8. **[#4907 [OPEN]](https://github.com/github/copilot-cli/issues/4907)** — MCP reconnect notifications flood conversation history even while idle. Corroborated by the related feature request [#5034](https://github.com/github/copilot-cli/issues/5034) for a `mcp.showStatusNotifications: false` setting.
9. **[#5366 [OPEN]](https://github.com/github/copilot-cli/issues/5366)** — Remote MCP OAuth (Entra) calls fail after token expiry while `mcp.list` still reports connected; only `restartServer` recovers. Stale-status bug affecting SDK consumers.
10. **[#4156 [CLOSED]](https://github.com/github/copilot-cli/issues/4156)** — `git branch -D` executed without a permission request while `git push --delete` correctly prompted. A notable safety misclassification, now closed.

Also closed today: [#3838](https://github.com/github/copilot-cli/issues/3838) (Drive MCP OAuth not attached), [#4606](https://github.com/github/copilot-cli/issues/4606) (Google Workspace issuer trailing-slash mismatch), [#4662](https://github.com/github/copilot-cli/issues/4662) (issuer URLs with path components), [#5079](https://github.com/github/copilot-cli/issues/5079) (MCP `ping` on 2026-07-28 protocol / refresh-token rotation), and [#2943](https://github.com/github/copilot-cli/issues/2943) (OpenRouter integration request, 16 👍).

## 4. Key PR Progress

No pull request data was provided for the last 24 hours (total: 0 items). This section is omitted.

## 5. Hot Discussions

No discussion data was provided. This section is omitted.

## 6. Feature Request Trends

- **MCP lifecycle & UX controls:** Suppress verbose MCP status notifications ([#5034](https://github.com/github/copilot-cli/issues/5034)), survive session handoffs without stranding connections ([#4818](https://github.com/github/copilot-cli/issues/4818)), and scope OAuth consent requests to actually-exposed tools rather than full write supersets ([#4935](https://github.com/github/copilot-cli/issues/4935)).
- **Theming & customization:** Custom, shareable themes via `/theme` ([#1504](https://github.com/github/copilot-cli/issues/1504)).
- **Model provider flexibility:** OpenRouter and third-party model integration ([#2943](https://github.com/github/copilot-cli/issues/2943)).
- **Observability:** Structured events when skill catalogs are truncated ([#5488](https://github.com/github/copilot-cli/issues/5488)) and complete OTel usage attributes on subagent spans ([#5622](https://github.com/github/copilot-cli/issues/5622)).
- **Permission & sandbox correctness:** Ensure user-set restrictions (`sandbox`, `disabledSkills`) are enforced in SDK sessions and hooks fail closed ([#5615](https://github.com/github/copilot-cli/issues/5615)).

## 7. Developer Pain Points

- **MCP authentication fragility is the dominant theme:** Multiple OAuth issues closed today shared a root cause — strict issuer URL matching (trailing slashes, path components) and token refresh/attachment failures. Related stale-status bugs ([#5366](https://github.com/github/copilot-cli/issues/5366)) and session-handoff strandings ([#4818](https://github.com/github/copilot-cli/issues/4818)) remain open.
- **Regressions in recent versions:** Windows plugin hooks broken since 1.0.114 ([#5621](https://github.com/github/copilot-cli/issues/5621)), `edit` missing from non-interactive tool catalogs in 1.0.117 ([#5620](https://github.com/github/copilot-cli/issues/5620)), and macOS paste/keyboard failures ([#4296](https://github.com/github/copilot-cli/issues/4296), [#5611](https://github.com/github/copilot-cli/issues/5611)).
- **Context-window accounting for reasoning models:** Stale reasoning tokens inflate context estimates, triggering excessive compactions ([#5607](https://github.com/github/copilot-cli/issues/5607)).
- **Silent or misclassified permission behavior:** `git branch -D` bypassing prompts ([#4156](https://github.com/github/copilot-cli/issues/4156)) and `preToolUse` hooks failing open on timeout ([#5615](https://github.com/github/copilot-cli/issues/5615)) erode trust in the safety model.
- **Terminal rendering fidelity:** User-facing assistant text being folded into "Thought for Ns" ([#4735](https://github.com/github/copilot-cli/issues/4735)) and session-pane UI conflicts ([#5624](https://github.com/github/copilot-cli/issues/5624)).

---
*Generated from github.com/github/copilot-cli activity for 2026-12-01. Issue links use the `github/copilot-cli` shorthand as provided in the source data.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-01

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker and PR queue remain extremely active. The dominant story continues to be the **free-tier usage/reset bug** (#59387), which now sits at 429 comments and growing frustration, alongside a steady stream of **v2.4.x regressions** across desktop, TUI, ACP, and MCP surfaces. On the PR side, contributors pushed a broad set of fixes spanning Ollama context handling, persistent shell behavior, MCP OAuth, and free-limit reset logic.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — [zen] Free tier issues megathread** (429 comments, 👍32)
   The canonical thread for free-tier problems: "Free usage exceeded," resets that never happen, and desktop version restrictions. Massive comment volume signals an unresolved, high-impact billing/entitlement issue affecting a large user base.

2. **[#48411](https://github.com/anomalyco/opencode/issues/48411) — Better execution permissions and sandboxing** (20 comments, 👍7)
   Requests more accessible permission modes and stronger sandboxing. Security-conscious users want finer control over what the agent can execute — a recurring theme as agents gain more autonomous capability.

3. **[#62529](https://github.com/anomalyco/opencode/issues/62529) — ChatGPT subscription-sharing limit error despite available allowance** (19 comments, 👍9)
   OpenCode 2.2.5 rejects even trivial prompts with `subscription_sharing_usage_limit_exceeded` while the ChatGPT usage page shows plenty of headroom. A provider-integration mismatch that blocks paid users entirely.

4. **[#55378](https://github.com/anomalyco/opencode/issues/55378) — Reasoning-only assistant turn settles silently** (16 comments, 👍4)
   When a turn ends with reasoning but no text/tool call, the agent silently stops. Reproduced across models — a correctness issue in turn settlement logic that can strand users mid-task.

5. **[#52266](https://github.com/anomalyco/opencode/issues/52266) — Windows: every spawned console process flashes a black window** (14 comments, 👍8)
   `git.exe` spawning ~1/sec allocates visible console windows because `CREATE_NO_WINDOW` isn't passed. Long-standing annoyance (re-report of #22414, #31629) with clear repro and fix path.

6. **[#28191](https://github.com/anomalyco/opencode/issues/28191) — TUI permission prompt: configurable height/expanded state** (14 comments, 👍2)
   The approval panel is hard-coded to `maxHeight: 15` and always collapsed, hiding large diffs. Low-effort config win requested since May.

7. **[#67415](https://github.com/anomalyco/opencode/issues/67415) — MCP tools connected but not registered (Unknown tool)** (9 comments)
   Windows + Unreal Engine MCP server reports 3 tools connected, yet sessions see them as unknown. Closed quickly, but highlights fragility in MCP tool registration.

8. **[#52965](https://github.com/anomalyco/opencode/issues/52965) — Duplicate MCP servers accumulate, ~6GB RAM** (7 comments, 👍1)
   One opencode process parented 110+ child processes (~6.3GB). Serious resource-leak concern for heavy MCP users on Windows.

9. **[#60268](https://github.com/anomalyco/opencode/issues/60268) — TUI: split escape sequences typed into prompt** (9 comments)
   ESC arriving in fragments gets treated as a keypress, injecting mouse reports/PageUp junk into the input. Reproduced TUI input-parsing bug.

10. **[#65419](https://github.com/anomalyco/opencode/issues/65419) — Built-in Antigravity provider over `antigravity-acp`** (3 comments, 👍7)
    Well-received feature request to run Google's Antigravity CLI via its ACP runtime. Signals demand for first-class provider breadth beyond existing options.

## 4. Key PR Progress

1. **[#67482](https://github.com/anomalyco/opencode/pull/67482) — fix(core): use Modelfile `num_ctx` as Ollama context limit**
   Fixes Ollama discovery pulling the GGUF trained max (262144 for qwen) instead of the actual configured window — a real correctness win for local-model users.

2. **[#67485](https://github.com/anomalyco/opencode/pull/67485) — fix(core): use the window Ollama has a model loaded with**
   Stacked on #67482; refines context-window reporting to match the loaded instance. Closes #67246.

3. **[#67339](https://github.com/anomalyco/opencode/pull/67339) — fix(app): clear stale free-limit reset after successful step**
   Directly targets the #59387 saga: desktop persisted `free-limit.resetAt` and never cleared it after a successful step.

4. **[#67157](https://github.com/anomalyco/opencode/pull/67157) — fix(core): keep agent when one permission rule is invalid**
   Isolates bad permission entries so one invalid rule no longer nukes the whole agent config during normalization.

5. **[#61328](https://github.com/anomalyco/opencode/pull/61328) — feat(opencode): restore doom loop detection for v2**
   Reintroduces `doom_loop` handling (currently accepted but inert in v2) as an internal plugin. Open for design review.

6. **[#64886](https://github.com/anomalyco/opencode/pull/64886) — fix(core): accept Entra `{tenantid}` issuer template in MCP OAuth**
   Unblocks MCP servers behind Microsoft Entra multi-tenant authorities — concrete enterprise-auth fix.

7. **[#62043](https://github.com/anomalyco/opencode/pull/62043) — fix(tui): auto-approve background tab permissions**
   Moves auto-approval out of the active-tab path so background tabs behind a permission prompt aren't blocked. Fixes #44007.

8. **[#67462](https://github.com/anomalyco/opencode/pull/67462) — fix(core): start persistent terminal shells as login shells**
   Aligns `PersistentPty` with `Pty` by honoring `-l`, fixing missing environment for persistent shells.

9. **[#67156](https://github.com/anomalyco/opencode/pull/67156) — fix(ai): drop NUL bytes before a provider request**
   Shell output containing NUL bytes persisted into sessions and caused provider rejections. Simple, high-value robustness fix.

10. **[#67420](https://github.com/anomalyco/opencode/pull/67420) — fix(cli): correctly identify localhost loopback URLs**
    `isLoopback()` missed trailing-DNS-dot hostnames like `localhost.`, misclassifying local URLs.

## 5. Hot Discussions

No separate Discussions data was provided for this window; only Issues and PRs were available.

## 6. Feature Request Trends

- **Execution safety & sandboxing** — more accessible permission modes, sandboxing, and control over agent execution (#48411, #62043-adjacent).
- **Provider breadth** — built-in providers over ACP runtimes, notably Antigravity (#65419); enterprise auth via Entra/MCP OAuth (#64886).
- **IDE/ACP observability** — context-window reporting on session start and per-call usage; structured lifecycle updates for background shells (#66734, #67491).
- **TUI configurability** — permission prompt height/expanded state, correct mouse-wheel scrolling, and "What's new" accuracy (#28191, #64154, #61237).
- **Ollama/local-model correctness** — accurate context limits and loaded-window reporting (#67482, #67485).

## 7. Developer Pain Points

- **Free-tier entitlement bugs** dominate (429+ comments): stale resets, phantom "usage exceeded" errors, and desktop version gating → PR #67339 is a direct response.
- **Cross-platform TUI/desktop regressions** in v2.4.x: input parsing (#60268), mouse scrolling (#64154), focus loss (#56976), missing text parts (#67423), plan/build mode switching (#67453, #67438).
- **MCP fragility and resource leaks**: tools not registering (#67415), duplicate server accumulation at ~6GB RAM (#52965), OAuth issuer gaps (#64886).
- **Windows-specific friction**: console window flashing (#52266), PowerShell non-ASCII corruption (#56292), IPC handler failures (#67430).
- **Provider protocol strictness**: OpenAI-compatible hosts failing on post-`finish_reason` tool calls (#67471), binary tool parts breaking sessions (#59644), NUL bytes (#67156).
- **Agent turn-settlement edge cases**: silent stop on reasoning-only turns (#55378) — recurring model-behavior concern (#67484).

*Generated for the OpenCode community — 2026-12-01.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-01

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker was extremely active with **50 updated issues** and **27 updated PRs**. The dominant themes today are **provider reliability** (Gemini mid-stream stalls, Bedrock throttling, OpenAI reasoning drops), **Windows-specific breakage** (Git Bash argument truncation, terminal EIO/EPIPE exits, process-tree kills), and **compaction/session correctness** (duplicate summaries, stale model usage after switches). A notable batch of PRs from @petrroll lands Windows fixes, while @acmerfight tackles OAuth socket leaks and TUI autocomplete edge cases.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#10953](https://github.com/earendil-works/pi/issues/10953)** — *OpenAI login fails with ChatGPT Business, legacy Codex works.* Closed after 13 comments. Auth policy rejection (`3p_delegated_access_policy_denied`) blocks Business workspace logins, forcing users onto legacy Codex. High engagement (👍 4) signals broad enterprise impact.

2. **[#11071](https://github.com/earendil-works/pi/issues/11071)** — *Preserve structured provider failure metadata through AssistantMessage.* Still open with 9 comments. Proposes a typed contract for HTTP status / provider error code / retryability. Important for downstream clients (Cherry Studio Mobile) that need to distinguish retryable failures.

3. **[#12367](https://github.com/earendil-works/pi/issues/12367)** — *OpenAI drops reasoning items (prefix_mismatch).* P0 bug in 1.6.0, closed. Reasoning items silently dropped mid-session, breaking cache prefixes. High-priority because it degrades both cost and quality.

4. **[#11114](https://github.com/earendil-works/pi/issues/11114)** — *Codemode `only` mode re-declares hidden direct tools (prompt-cache miss).* Open, 5 comments. Subtle interaction between hidden-declaration projection and extensions deactivating tools, causing cache invalidation. Matters for anyone using codemode in production.

5. **[#12407](https://github.com/earendil-works/pi/issues/12407)** — *gemini-4-neon stops mid-stream.* Closed. OpenRouter normalizes `MALFORMED_RESPONSE` into an OpenAI-shaped error that Pi didn't retry. Directly drove follow-up PR #12622 for native Vertex parity.

6. **[#12658](https://github.com/earendil-works/pi/issues/12658)** — *Enable mid-conversation system messages for deepseek-flash.* Closed. Pi currently folds mid-conversation system messages into the leading prompt, changing the cache prefix. A correctness-vs-cache tradeoff the maintainers accepted.

7. **[#12340](https://github.com/earendil-works/pi/issues/12340)** — *Windows Git Bash silently truncates long RPC bash commands.* Closed. 8,336-char commands cut at 8,186 chars with `exitCode: 0` and `truncated: false` — a silent-corruption class of bug. Fixed by PR #12369/#12707.

8. **[#12158](https://github.com/earendil-works/pi/issues/12158)** — *Move machine-written state out of settings.json.* Open, 👍 4. Requests splitting `lastChangelogVersion`, `deviceId`, `trackingId`, etc. into a dedicated `state.json`. Clean separation of user config vs. runtime state.

9. **[#12573](https://github.com/earendil-works/pi/issues/12573)** — *Bedrock "Too many tokens" throttle not auto-retried.* Open. Bedrock reports both request and token throttles as `ThrottlingException`; Pi only retries the one whose message says "Too many requests". Fixed by PR #12574.

10. **[#12723](https://github.com/earendil-works/pi/issues/12723)** — *Pre-request compaction check reuses previous model's usage after switch.* Closed same-day. Switching to a 1M-context model caused a 2.49M-token estimate and an upstream rejection — a serious correctness bug in the compaction path.

11. **[#12722](https://github.com/earendil-works/pi/issues/12722)** — *Bump cross-spawn to 7.1.x for GHSA-ghv9-86vm-4v8m (critical).* Closed. Critical Windows command-injection CVE published today; Pi pins a vulnerable version transitively.

## 4. Key PR Progress

1. **[#12725](https://github.com/earendil-works/pi/pull/12725)** — *Close remaining sockets when closing shared OAuth callback server.* Fixes lingering preconnect sockets causing `/login` failures on subsequent attempts.

2. **[#12720](https://github.com/earendil-works/pi/pull/12720)** — *Terminate fd options with `--` before @ file autocomplete queries.* Fixes `@-test` / `@src/-config` being parsed as flags by `fd`.

3. **[#12325](https://github.com/earendil-works/pi/pull/12325)** — *GitHub Copilot: newly enabled models stay hidden after `pi update --models`.* Fixes `availableModelIds` staleness; also a regression fix vs. `6382d8706`.

4. **[#12706](https://github.com/earendil-works/pi/pull/12706)** — *Publish JSON schema for `mcp.json`.* Adds `https://pi.dev/schemas/mcp.schema.json` for editor/tooling validation.

5. **[#12574](https://github.com/earendil-works/pi/pull/12574)** — *Retry Bedrock "Too many tokens" throttling.* Matches the token-throttle message in addition to the existing "Too many requests" path.

6. **[#12708](https://github.com/earendil-works/pi/pull/12708)** — *Queue a prompt into a run another prompt started meanwhile.* Fixes #12186; two `prompt()` calls in the same tick no longer race into "Agent is already processing".

7. **[#11854](https://github.com/earendil-works/pi/pull/11854)** — *Kill whole process trees of bash commands on Windows.* `taskkill /T` misses orphaned descendants; this makes cancellation reliable on Windows.

8. **[#12707](https://github.com/earendil-works/pi/pull/12707)** — *Pass Windows bash commands via env var.* Fixes the Cygwin 8,186-char argument truncation and newline-splitting issue.

9. **[#12701](https://github.com/earendil-works/pi/pull/12701)** — *Clean up and explain the exit when the terminal is lost.* Replaces hard `process.exit(129)` with graceful shutdown so aborted turns are saved and `session_shutdown` fires.

10. **[#12700](https://github.com/earendil-works/pi/pull/12700)** — *Detect OpenCode Go body size limit as context overflow.* Maps the 48 MiB / 400 `decoded body exceeds` error to context-overflow handling so sessions compact instead of bricking.

Also worth noting: **[#12702](https://github.com/earendil-works/pi/pull/12702)** and **[#11562](https://github.com/earendil-works/pi/pull/11562)** both address session-directory guessing (superseding each other), and **[#9902](https://github.com/earendil-works/pi/pull/9902)** preserves thinking levels across model switches.

## 5. Hot Discussions

No discussion data was provided in the source, so this section is omitted.

## 6. Feature Request Trends

- **Provider/model parity and catalog freshness.** Requests to align native Google Vertex/Generative-AI error handling with OpenRouter (#12622), add OpenCode Go decision models (#12484), and stop catalog drift (#12717). Users want provider-specific behavior to be consistent regardless of routing layer.
- **Structured error metadata.** #11071 asks for a typed contract on `AssistantMessage` so clients can programmatically decide retryability — a sign that Pi is increasingly used as a library/backend, not just a TUI.
- **Session state hygiene.** #12158 (split runtime state from settings.json), #12514 (turn-start semantics for compaction), and #12640 (stale `turn_end` callbacks) all point at the session/compaction subsystem needing a cleaner state model.
- **Windows parity.** A cluster of requests and fixes (#12340, #12317, #11854, #12707) indicates Windows users are still hitting first-class-citizen gaps.
- **Streaming tool-call arguments.** #12621 asks Pi to honor `streamFunctionCallArguments` on Vertex — a growing need for latency-sensitive agent loops.
- **Sandboxing / isolation.** #12715 requests OpenShell integration on Windows, reflecting demand for stronger execution isolation.

## 7. Developer Pain Points

- **Silent failures on Windows.** Git Bash truncating long commands with `exitCode: 0` (#12340) and terminal EIO/EPIPE killing the agent mid-turn (#12317) are the worst kind of bugs — they look like success or hang.
- **Provider-specific retry gaps.** Bedrock token throttling (#12573), Gemini `MALFORMED_RESPONSE` (#12407, #12622), and OpenAI reasoning drops (#12367) all show that retryability logic is scattered per-provider and easy to miss.
- **Cache-prefix fragility.** #11114 and #12658 both stem from changes to the prompt prefix that invalidate prompt caches, raising cost unpredictably.
- **Compaction correctness.** Duplicate summaries for the same slice (#12716), stale usage after model switch (#12723), and prompt-loss on `/tree` summarize (#12577) suggest the compaction path is under-tested for edge cases.
- **Session state ambiguity.** Users and PRs alike struggle with where session directories come from (#11562, #12702) and where runtime state should live (#12158).
- **Security hygiene.** The critical `cross-spawn` CVE (#12722) landed today and Pi pins a vulnerable version — a reminder that transitive deps need faster response.

---

*Digest generated for 2026-12-01 from `earendil-works/pi` issue and PR activity.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-01

## 1. Today's Highlights

CI instability continues to dominate activity, with multiple `Main CI failed` reports accumulating high comment counts even as newer runs provisionally supersede them. On the feature side, the managed-agent pull-scheduling initiative (#18514) advanced with two new PRs (P5.2 lifecycle claims, P5.4 recovery), signaling real progress toward a zero-Push launch design. Web Shell also saw a cluster of UX PRs around session management, usage panels, and mobile composer improvements.

## 2. Releases

**v0.29.1-nightly.20261201.1948bd1f** — a single fix: routes legacy transcript renderer fetches through the proxy, npm registry mirror, and verified cache ([commit by @wenshao](https://github.com/QwenLM/qwen-code/pu)). No feature changes.

## 3. Hot Issues

1. **[#18342](https://github.com/QwenLM/qwen-code/issues/18342)** — *Main CI failed: E2E Tests — no test identified* (151 comments). Highest-traffic issue; flagged provisional as newer runs supersede it, but comment volume indicates sustained CI churn.
2. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** — *Managed Agent gate — HostedMonitorRunFaultGatesIT process-crash fault gates* (77 comments). Java SDK full-suite fault-gate failures on MySQL 8.4.
3. **[#18252](https://github.com/QwenLM/qwen-code/issues/18252)** — *E2E Tests — cron tools not registered by default (+73 more)* (68 comments). Suggests a real default-registration regression worth investigating.
4. **[#18514](https://github.com/QwenLM/qwen-code/issues/18514)** — *proposal(managed-agent): Enable pull scheduling for Hosted Harness* (20 comments). Core design discussion for outbound long-polling work claiming; drives this week's PR cluster.
5. **[#18781](https://github.com/QwenLM/qwen-code/issues/18781)** — *Managed Agent gate — SessionRecoveryInitialStateTest (+46 more)* (10 comments). Session recovery journal-state failures.
6. **[#15512](https://github.com/QwenLM/qwen-code/issues/15512)** — *feat(runtime-broker): external Hosted Workspace profile (phase 2)* (9 comments). Platform-distribution roadmap item enabling Hosted tools on externally provisioned workers.
7. **[#14019](https://github.com/QwenLM/qwen-code/issues/14019)** — *feat(web-shell): complete experimental intelligent UI with stateful interactions* (9 comments). Long-running UI roadmap item with an explicit "not demos" requirement.
8. **[#18717](https://github.com/QwenLM/qwen-code/issues/18717)** — *Can't connect Qwen Code Desktop to local LLM provider* (5 comments). Blocked by `baseUrl` private-network guard — a friction point for local-model users.
9. **[#384](https://github.com/QwenLM/qwen-code/issues/384)** — *400 InternalError.Algo.InvalidParameter: Tool names are not allowed to be [search]* (9 comments, 1 👍). Long-lived MCP tool-naming bug still open since August 2025.
10. **[#18770](https://github.com/QwenLM/qwen-code/issues/18770)** — *Shell output decoder locks on first non-UTF-8 chunk* (3 comments). Precise root cause: `getCachedEncodingForBuffer()` picks encoding from a single chunk and corrupts subsequent UTF-8 output.

## 4. Key PR Progress

1. **[#18845](https://github.com/QwenLM/qwen-code/pull/18845)** — *feat(managed-agent): Claim Sessions for lifecycle operations in pull-only mode (P5.2)*. Implements lifecycle claims for close/archive/delete when no pull holder exists.
2. **[#18839](https://github.com/QwenLM/qwen-code/pull/18839)** — *feat(managed-agent): Shorten recovery after a pull holder stalls or drains (P5.4)*. Draft pending real-process diagnostics.
3. **[#18827](https://github.com/QwenLM/qwen-code/pull/18827)** — *feat(daemon): workspace generation options*. Adds workspace selection, strict fast-model policy, and request-scoped reasoning tiers to `POST /workspace/generate`.
4. **[#18811](https://github.com/QwenLM/qwen-code/pull/18811)** — *feat(qwen): Translate 0.28 root flags and reject 0.28 tool names*. Backward-compat shim: `-y` → `--yolo`, approval-mode mapping, and rejection of legacy tool names on the Harness kernel.
5. **[#18818](https://github.com/QwenLM/qwen-code/pull/18818)** — *feat(hooks): run command hooks with args in exec form*. Adds no-shell exec-form invocation for hooks — meaningful for security and argument fidelity.
6. **[#18820](https://github.com/QwenLM/qwen-code/pull/18820)** — *feat(generated-ui): apply the setting to running sessions*. Toggling Generated UI off now takes effect immediately, refusing in-flight calls.
7. **[#18835](https://github.com/QwenLM/qwen-code/pull/18835)** — *feat(web-shell): move a session to another workspace*. Adds "Move to workspace…" to sidebar and touch menus, building on daemon support in #18760.
8. **[#18716](https://github.com/QwenLM/qwen-code/pull/18716)** — *ci(verify): finish the cancel with force-cancel, and close the receipt it orphans*. Hardens CI verification state cleanup with bounded retries.
9. **[#18697](https://github.com/QwenLM/qwen-code/pull/18697)** — *fix(verify-pr): unblock macOS vfkit Phase 3 rounds and non-root guest fallback*. Resolves five Apple Silicon microVM compatibility issues for the four-port local microVM orchestration.
10. **[#18846](https://github.com/QwenLM/qwen-code/pull/18846)** — *ci: pin release and verification actions to commit SHAs*. Pins 54 external action references — supply-chain hardening.

## 5. Hot Discussions

No Discussion data was provided in this snapshot.

## 6. Feature Request Trends

- **Background automation & scheduling**: Persistent cron-style routines (#6112), multiple Channel delivery targets for scheduled tasks (#18842) — users want always-on automation without an open session.
- **Multi-agent collaboration UX**: Surfacing remote sessions in the sub-session activity indicator (#18776) — visibility into `experimental.agentCollaboration` work.
- **Provider ecosystem expansion**: OCI Generative AI provider preset (#16332) following the Tier 1 provider process.
- **Web Shell polish**: Stateful intelligent UI (#14019), collapsible mobile composer, session color groups, usage panels — a sustained UX investment.
- **External/Hosted Workspace flexibility**: Runtime-broker phase 2 (#15512) and pull-based scheduling (#18514) — decoupling the control plane from worker provisioning.

## 7. Developer Pain Points

- **CI flakiness and noise**: The top four issues by comment count are all `Main CI failed` reports, several marked *provisional* because main advanced during reporting. Fault gates in the Java managed-agent suite (MySQL 8.4, Java 21) recur across #18258, #18287, #18269, #18781 — a systemic test-fixture stability problem, not one-off breaks.
- **Local provider connectivity**: #18717 shows the `baseUrl` private-network guard blocks legitimate OpenAI-compatible local endpoints, a recurring theme for self-hosted model users.
- **MCP tooling gaps**: #384 (tool-name validation rejecting `search`) remains open since 2025, and #18795 reports in-process Agent-Team teammates never receive MCP tools — per-agent `mcpServers` dropped at spawn.
- **Terminal rendering regressions**: #18769 reports duplicated tool-call lines and stray blank lines in TUI since ~v0.29.0, while #18770 identifies a UTF-8 decoder-locking bug — both affect daily CLI usability.
- **Session/config state correctness**: #13338 (contextWindowSize surviving model changes) was closed this cycle, but reflects ongoing concerns about config inheritance across model/provider switches.

---
*Generated from github.com/QwenLM/qwen-code activity on 2026-12-01. Comment counts and statuses reflect the snapshot at generation time.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*