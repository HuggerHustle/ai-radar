# AI CLI Tools Community Digest 2026-12-08

> Generated: 2026-12-08 07:03 UTC | Tools covered: 7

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
**Date: 2026-12-08**

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem is in a consolidation phase where core capabilities (agentic tool-calling, MCP integration, subagent orchestration) have become table stakes, and differentiation now hinges on reliability, cost transparency, and enterprise-grade auth/session management. Across all six tools, the dominant community pain points are remarkably consistent: usage-quota opacity, silent configuration failures, session-state integrity, and Windows platform fragility. Anthropic's Claude Code and OpenAI's Codex are absorbing the most enterprise-scale load — and the most visible strain — while Gemini CLI, Copilot CLI, OpenCode, Pi, and Qwen Code iterate rapidly on niche differentiators (subagent observability, Windows sandboxing, media handling, long-session compaction, and managed-agent reliability respectively). Notably, the "loudest" issues are increasingly about trust infrastructure (auth, billing, guardrails) rather than raw model capability, suggesting the ecosystem has matured past the novelty stage.

---

## 2. Activity Comparison

| Tool | Issues Activity (hot issues) | PR Activity (24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 10 hot (top: #18435, 274 comments, 1166👍) | 2 (both closed) | N/A (not provided) | **v2.1.339** shipped (Haiku 5.5, account-switch prompt) |
| **OpenAI Codex** | 10 hot + 5 clustered (top: #41220, 119 comments; #11626, 235👍) | ~14 closed (`copyberry[bot]` batch) | 3 categories active (Ideas, Q&A, Show & Tell) | **rust-v0.176.0-alpha.31→.39** (9 alphas/24h, version-only) |
| **Gemini CLI** | 10 hot (top: #22323, 14 comments) | 10 notable (security/correctness heavy) | N/A (not provided) | **v0.72.1** patch + **v0.73.0-nightly** |
| **GitHub Copilot CLI** | 10 hot (top: #5571, 7 comments; #4082, 19👍) | 1 (docs, long-running) | N/A (not provided) | **4 versions** shipped (through v1.0.123-2) |
| **OpenCode** | 10 hot (top: #28030, 23 comments/26👍) | 10 notable (Code Mode, Bedrock, CRLF) | N/A (not provided) | **v2.4.6** (audio/video read on Gemini native) |
| **Pi** | 10 hot + 2 notable (top: #12483 P0 loop; #10956, 21 comments/7👍) | 10 notable | 4 discussions (Ideas + Show & Tell) | **None** (no release in 24h) |
| **Qwen Code** | 10 hot (top: #18342, 243 comments; #18258, 223 comments) | 10 notable (merged) | N/A (not provided) | **v0.29.6** stable + nightly + desktop + TS SDK |

**Notes on interpretation:**
- All repos use GitHub Issues as the primary channel. Only **Codex** and **Pi** show meaningful Discussions activity; for the others, Discussions data was not provided and is marked N/A rather than "inactive."
- **Qwen Code's** issue comment counts are inflated by CI-bot threads — a signal of process friction, not user engagement.
- **Copilot CLI** has notably low PR volume (1 docs PR), suggesting a closed-development model with issues as the community surface.

---

## 3. Shared Feature Directions

The following requirements recur across **three or more** tool communities, indicating ecosystem-wide pressure:

### a) Usage Quota & Cost Transparency
- **Claude Code**: "Full reset" not restored (#114835), weekly usage jumping 27%→62% idle (#115069), "limits left but refuses to work" (#115049)
- **Codex**: Meta-tracker #41220 (119 comments) on quota depletion outpacing token evidence; per-chat quota requests (#66323); opaque `cached_tokens` (#60379)
- **Copilot CLI**: Token attribution per tool call (#5695), richer `/usage` reporting
- **Qwen Code**: Hosted Turn state divergence (#19232) — settled in journal but stuck `ACCEPTED`

> **Consensus need:** Deterministic, auditable metering with per-tool/per-chat breakdowns and self-serve reconciliation.

### b) Session Integrity & Cross-Client Continuity
- **Claude Code**: Backgrounding forks session IDs, breaking `--resume` (#87984)
- **Codex**: `/rewind` checkpoint restore (#11626, **235👍 — top-voted**); file edits not restored
- **Copilot CLI**: Cross-app session sync CLI↔Desktop (#4082, 19👍); `sessionEnd` hook never fires (#5702)
- **OpenCode**: Sessions wedged after model switch (#68981); clear context without new session (#31657)
- **Pi**: Concurrent session-file sharing corrupts branches (#12266, #8300)
- **Qwen Code**: Cross-client workspace slug mismatch (#19380)

> **Consensus need:** Unified checkpoint/rollback that restores *both* conversation and file state, plus stable session IDs across clients.

### c) Silent Failures & Config Trust
- **Claude Code**: Malformed `--settings` silently ignored (#115032); Gmail connector URL rewriting (#94247)
- **Codex**: `unix_sockets` accepted but never injected (#25416); `file_opener` ignored (#62732)
- **Gemini CLI**: `settings.json` ignored by Browser Agent (#22267); MAX_TURNS misreported as GOAL success (#22323)
- **Copilot CLI**: Sandbox/disabledSkills silently not enforced (#5615); MCP servers dropped without notice (#4378)
- **OpenCode**: Deleted-directory 404s (#68941); AGENTS.md double-sent (#69001)
- **Pi**: cache warming stops silently (#10956); JSON mode exits 0 on error (#12208)

> **Consensus need:** "Fail loud" — configurations and agent outcomes must be verifiable, not silently degraded.

### d) Permission & Guardrail Granularity
- **Claude Code**: Grammar-based Bash permissions (#111979); opt-in auto-merge (#115064)
- **Codex**: Guardian review of encrypted MCP calls (PR #66308)
- **Gemini CLI**: Per-tool consent for MCP trust (PR #30669); destructive-behavior guardrails (#22672)
- **Copilot CLI**: Richer `preToolUse` inputs (#5696); supply-chain checks on installs (#5694)
- **Pi**: Tool-call caps + loop detection (#12909)

> **Consensus need:** Fine-grained, per-tool/per-call permission with enforced (not advisory) semantics.

### e) Windows Platform Reliability
- **Claude Code**: Plugin path portability (#31388), case-insensitive collisions (#85786)
- **Codex**: 501.8 MB hourly re-downloads (#40182); FIDO2 bypassed by email OTP (#63967); sandbox ACL races (PR #66296)
- **Gemini CLI**: PowerShell ACL fix (PR #30675); temp-dir leaks (#30676)
- **Copilot CLI**: UNC path denials (#5586); long-path refusals (#5095)
- **OpenCode**: Path case sensitivity splits projects (#52501); Git Bash mangling (#57278)
- **Pi**: MCP orphans (#12749); `spawn ENAMETOOLONG` (#12887); process-tree reaping (PR #11854)

> **Consensus need:** A dedicated Windows hardening pass across the ecosystem — this is the single most universal platform gap.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Enterprise auth & model breadth | Sandbox/proxy correctness, Guardian review | Subagent reliability & AST tooling | Enterprise/GHEC integration, session UX | Code Mode & media handling | Long-session compaction & extension ergonomics | Managed-agent harness & daemon perf |
| **Target user** | Enterprise + prosumer, multi-account | Pro/Plus power users, Windows-heavy | GCP-aligned developers | GitHub Enterprise customers | Cross-platform devs, Gemini users | Extension authors, durable workflows | CN-market + managed-agent integrators |
| **Technical approach** | Closed; cloud model routing (Bedrock/Vertex/Foundry) | Rust CLI + app-server, continuous alpha | TypeScript, AST-aware tooling | Closed; org policy enforcement | Local-first, Code Mode REPL, Bedrock native | SDK/plugin-first, XDG migration | Daemon-based (`qwen serve`), Managed Agent runtime |
| **Standout differentiator** | Haiku 5.5 across clouds; account-continuity UX | Guardian review of MCP calls; Cloud CLI | AST-aware reads (#22745 EPIC) | Windows sandbox fallback (v1.0.123-2) | Audio/video read on Gemini native | XDG base dirs (PR #12895); 6 new providers (PR #11370) | `maxTurns` compile-time enforcement; ACP wire hardening |
| **Release cadence** | Periodic | 9 alphas/24h | Nightly + patches | 4 versions/day | Periodic | None today | 4 artifacts (CLI/Desktop/nightly/SDK) |

**Key differentiators:**
- **Codex** is the only tool visibly operating at capacity-failure scale — its issues read as infrastructure strain, not feature requests.
- **Gemini CLI** is the only one investing heavily in **AST-aware tooling** as a token-economy strategy.
- **Copilot CLI** uniquely ships **enterprise org-policy controls** (allow-all + mandatory sandbox).
- **Pi** is the most **extension-ecosystem-oriented** (registerEditor/registerFooter, XDG migration, provider login import).
- **Qwen Code** is the only one with a **formal Managed Agent harness** and the only one whose top issues are CI-bot threads.

---

## 5. Community Momentum & Maturity

### Momentum Ranking (activity intensity)

1. **Qwen Code** — Highest raw comment volume (243 + 223), 4 release artifacts, sustained perf PRs. But comment volume is CI-bot-driven, masking real engagement.
2. **Codex** — 9 alphas in 24h, ~14 PRs closed, 10+ distinct capacity issues. **Highest iteration velocity** but also highest visible strain.
3. **Pi** — No releases, but 10 notable PRs + 10 hot issues + active discussions. Punching above weight relative to project size; extension community is engaged.
4. **OpenCode** — 10 PRs, 10 hot issues, steady v2.4.6 release. Balanced, maturing.
5. **Gemini CLI** — Security/correctness-heavy PR queue; p1 bugs still under retest. Moderate velocity, high discipline.
6. **Copilot CLI** — 4 releases but only 1 PR; issues dominate. Closed-development cadence.
7. **Claude Code** — Only 2 PRs (both closed), but the highest-upvoted issue in the entire batch (#18435, 1166👍). **Loudest community, quietest code surface** — indicates a closed roadmap.

### Maturity Assessment

| Tool | Maturity Signal |
|---|---|
| **Claude Code** | Enterprise-mature auth/identity work underway; still fighting metering trust |
| **Codex** | Infrastructure-mature but **capacity-limited**; sandbox/proxy hardening in progress |
| **Gemini CLI** | Subagent subsystem **not yet stable** (3 p1 bugs); disciplined fix velocity |
| **Copilot CLI** | Enterprise features shipping; **permission enforcement gaps** remain |
| **OpenCode** | Code Mode **still maturing**; Windows needs dedicated hardening |
| **Pi** | **Compaction model needs redesign** (P0 loop); extension API evolving |
| **Qwen Code** | Daemon perf work **incremental, not structural**; CI trust deficit |

---

## 6. Trend Signals

### For Developers & Technical Decision-Makers

1. **Trust infrastructure is the new battleground.** Quota opacity, silent config failures, and auth inconsistencies dominate every tracker. Tools that make metering, permissions, and session state *verifiable* will win enterprise trust. Buyers should prioritize tools with auditable usage APIs and enforced (not advisory) guardrails.

2. **Windows is an ecosystem-wide liability.** Seven of seven tools show Windows-specific bugs — orphan processes, path handling, ACL races, ENAMETOOLONG. Teams deploying on Windows should budget for platform-specific workarounds and track per-tool Windows issue clusters.

3. **Session integrity is unresolved.** Checkpoint/rewind, cross-client continuity, and concurrent session handling are broken or partial across the board. The top-voted Codex feature (#11626, 235👍) and Claude Code's loudest issue (#18435, 1166👍) both concern session/identity state. Expect this to be a 2027 roadmap theme.

4. **Compaction is hitting its ceiling.** Pi's 226k-entry / 428 MB / 513-compaction session (#12899) and its P0 compaction loop (#12483) are early warnings. As agentic sessions lengthen, compaction strategy will become a first-class architectural concern, not a background optimization.

5. **Subagent observability is the next feature frontier.** Gemini CLI (trajectory sharing #22598), Codex (hierarchical projects #66171), and Pi (multi-agent audit cluster #12906) all point toward governed, observable multi-agent orchestration. Single-agent CLI usage is giving way to orchestrated pipelines.

6. **"Fail loud" is becoming a design principle.** The recurring pattern of silent failures (config accepted but ignored, hooks failing open, JSON mode exiting 0 on error) is being actively called out by communities. Tools that adopt explicit error surfacing will differentiate on debuggability.

7. **Provider surface expansion continues.** Pi (PR #11370, six new providers), OpenCode (Bedrock native, PR #66148), and Claude Code (Haiku 5.5 across clouds) all show demand for backend-agnostic deployment. Multi-cloud and local-model support are becoming expected, not premium.

8. **CI trust is eroding in fast-moving repos.** Qwen Code's top-5 issues are all bot-filed CI failures; Gemini CLI and Codex show similar patterns. For adopters, this means green CI is a weak signal — verify against E2E and platform matrices before trusting a release.

---

*Report compiled from 2026-12-08 community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code. Data reflects GitHub issue/PR/discussion activity within the 24h window; release notes for alpha channels are version-only and may not reflect shipped behavior.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-08 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking

The PR list in this dataset is dominated by bug-fix and hardening PRs rather than net-new Skills; several high-comment threads are Issues. Ranking by comment/attention weight:

| # | Skill / Item | Type | Functionality | Discussion Highlight | Status |
|---|---|---|---|---|---|
| 1 | **security / namespace trust** — [Issue #492](https://github.com/anthropics/skills/issues/492) | Issue | Community skills distributed under `anthropic/` namespace | Trust-boundary abuse: community skills impersonating official Anthropic skills and gaining elevated permissions. **46 comments, 3 👍** — highest-engagement item in the dataset. | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298), [#1352](https://github.com/anthropics/skills/issues/1352) | Issue + PR | Meta-skill for authoring/evaluating Skills | Trigger-eval false negatives: parallel workers cross-match skill UUIDs; Windows `select()` on subprocess pipes fails. Affects all downstream Skill evaluation. | OPEN |
| 3 | **org-wide skill sharing** — [Issue #228](https://github.com/anthropics/skills/issues/228) | Issue | Skill distribution within Claude.ai orgs | 17 comments, 8 👍; asks for shared skill library / direct share links instead of manual `.skill` upload. | OPEN |
| 4 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | PR | Generate MCP server integrations | `mcp>=2.0.0` renamed `streamablehttp_client` → `streamable_http_client`; custom headers now via `create_mcp_http_client`. Fixes #1668. | OPEN |
| 5 | **document-typography** — [PR #514](https://github.com/anthropics/skills/pull/514) | Skill | Typographic QC: orphan/widow control, numbering alignment | Targets every generated document; proposes quality control rather than feature work. | OPEN |
| 6 | **claude-api** — [Issue #1487](https://github.com/anthropics/skills/issues/1487) | Issue | Claude API reference skill | Eagerly injects ~156k tokens, exhausting context in one tool call. Critical context-budget concern. | OPEN |
| 7 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980), [#1976](https://github.com/anthropics/skills/pull/1976) | PRs | Browser/server test automation | Removes `shell=True` command injection (CWE-78); fixes textarea/select element discovery. | OPEN |
| 8 | **xlsx / docx / pdf script fixes** — [PR #2019](https://github.com/anthropics/skills/pull/2019), [#538](https://github.com/anthropics/skills/pull/538), [#1792](https://github.com/anthropics/skills/pull/1792) | PRs | Document-processing skills | External-link resolution, case-sensitive paths, LibreOffice timeout reporting — steady hardening stream. | OPEN |

**Notable zero-comment but high-signal submissions:** `proofcore-contract-auditor` (Web3 contract audit, [#1771](https://github.com/anthropics/skills/pull/1771)), `md2video-audio` (Markdown → MP4 voiceover, [#1703](https://github.com/anthropics/skills/pull/1703)), `scnet-hpc` (Slurm HPC ops, [#1615](https://github.com/anthropics/skills/pull/1615)), `pyxel` retro-game dev ([#525](https://github.com/anthropics/skills/pull/525)).

---

## 2. Community Demand Trends

Distilled from Issues:

- **Trust & security boundaries** — Namespace impersonation (#492), command injection, sandbox escapes. Highest-comment demand by far.
- **Quality gates / reasoning verification** — [Issue #1385](https://github.com/anthropics/skills/issues/1385): pre-task calibration → adversarial review → delivery verification. A three-gate pipeline for AI output quality.
- **Skill management & distribution** — Org-wide sharing (#228), duplicate plugins from `document-skills`/`example-skills` (#189), disappearing skills (#62).
- **Context efficiency** — `compact-memory` symbolic notation (#1329), `claude-api` token blowout (#1487). Token economy is a recurring theme.
- **Trigger evaluation reliability** — `run_eval.py` 0% trigger rate (#556) and parallel-worker cross-matching (#1352). The community cannot trust its own eval tooling.
- **Windows / cross-platform robustness** — `AF_UNIX` crash (#1120), `select()` on pipes (#1298). A persistent, unaddressed platform gap.
- **Governance patterns** — `agent-governance` policy enforcement, threat detection, audit trails (#412, closed).

---

## 3. High-Potential Pending Skills

Open PRs with active review threads likely to land soon:

| PR | Skill | One-line value | Link |
|---|---|---|---|
| #1730 | `academy-guide` fix | Dead-URL repair, verified HTTP 200 (updated 2026-12-02) | [link](https://github.com/anthropics/skills/pull/1730) |
| #1975 | `pptx` thumbnail | `--cols < 1` fails fast at argparse | [link](https://github.com/anthropics/skills/pull/1975) |
| #1977 | `algorithmic-art` | `wrapAround()` now correct for negatives | [link](https://github.com/anthropics/skills/pull/1977) |
| #1976 | `webapp-testing` | Correct reporting of textarea/select | [link](https://github.com/anthropics/skills/pull/1976) |
| #1681 | `skill-creator` | Direct `package_skill.py` execution | [link](https://github.com/anthropics/skills/pull/1681) |
| #1997 | `skill-creator` | YAML frontmatter scalar parsing correctness | [link](https://github.com/anthropics/skills/pull/1997) |
| #1245 | `notion-spec-to-implementation` | Spec → Notion task breakdown | [link](https://github.com/anthropics/skills/pull/1245) |
| #2108 | README docs | Clarify snapshot status & sync path | [link](https://github.com/anthropics/skills/pull/2108) |

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not for more Skills but for trust, correctness, and evaluation integrity — secure namespace boundaries, reliable trigger evals, and context-efficient tooling — because the ecosystem's own authoring and discovery pipeline is currently the weakest link.**

---

*Note: Comment counts were not provided per-PR in this dataset (marked `undefined`); ranking is based on Issue engagement, PR recency, and problem severity.*

---

# Claude Code Community Digest — 2026-12-08

## 1. Today's Highlights

Anthropic shipped **v2.1.339**, adding **Haiku 5.5** to `/model` across Bedrock, Vertex, and Foundry, plus a new account/org-switch confirmation prompt in the terminal. The issue tracker remains dominated by **auth and multi-account management** (#18435 with 1,166 👍 and 274 comments is by far the community's loudest request), alongside a fresh **Claude-in-Chrome regression blocking Amazon domains** and several same-day cost/usage-limit complaints.

---

## 2. Releases

**v2.1.339** (last 24h)
- Added **Haiku 5.5** to `/model` on **Bedrock, Vertex, and Foundry** — expands model choice for enterprise/cloud-hosted deployments.
- Added a **terminal prompt when a conversation continues on a different account or organization** than it started on, with options to **exit, change login, or continue in a copy** — a direct response to the multi-account friction dominating the issue tracker.
- Added a **"don't ask again"** choice to a (truncated) confirmation prompt — likely tied to the same account-continuity flow.

---

## 3. Hot Issues

1. **[#18435](https://github.com/anthropics/claude-code/issues/18435) — Multi-account management in Claude Desktop** (OPEN, 274 comments, 👍1166)
   The single most-upvoted issue in this batch. Users want easy profile switching within Desktop. With v2.1.339 shipping an account-switch guardrail in the CLI, this is clearly the top community priority.

2. **[#84862](https://github.com/anthropics/claude-code/issues/84862) — Passkey (WebAuthn) sign-in across all surfaces** (OPEN, 68 comments, 👍263)
   Strong demand for passwordless auth on every Claude surface. High comment count signals sustained interest and cross-platform pain.

3. **[#96326](https://github.com/anthropics/claude-code/issues/96326) — Replies drift into English despite Japanese CLAUDE.md rule** (OPEN, 27 comments, 👍45)
   A reproducible language-adherence failure in long agentic sessions (Opus 5.5, 1M context). Matters for non-English users relying on CLAUDE.md enforcement; corrections don't stick.

4. **[#114393](https://github.com/anthropics/claude-code/issues/114393) — Claude in Chrome blocks amazon.com / Seller Central** (OPEN, 19 comments, 👍10)
   A **regression since 2026-12-05** with a "safety restrictions" block. Directly impacts sellers and commerce workflows — high business impact despite modest upvotes.

5. **[#31388](https://github.com/anthropics/claude-code/issues/31388) — Plugin hardcoded absolute paths fail across environments** (CLOSED, 18 comments)
   Long-running (since March) cross-platform plugin bug finally closed. Notable for WSL/Linux users and plugin portability.

6. **[#51588](https://github.com/anthropics/claude-code/issues/51588) — Trust & Safety reinstated account still blocked at login** (OPEN, 15 comments, 👍11)
   A process/engineering disconnect: policy says reinstated, auth system disagrees. Frustrating for affected users with no self-serve fix.

7. **[#94247](https://github.com/anthropics/claude-code/issues/94247) — Gmail connector rewrites URLs into google.com/url redirects** (OPEN, 12 comments, 👍15)
   Silent data mutation in drafts via the Gmail connector — a correctness/privacy concern for anyone automating email.

8. **[#87984](https://github.com/anthropics/claude-code/issues/87984) — Backgrounding a conversation forks a new session id** (OPEN, 10 comments, 👍4)
   `--resume` shows a stalled duplicate of the original. A session-integrity bug that undermines the resume workflow.

9. **[#104506](https://github.com/anthropics/claude-code/issues/104506) — Desktop sidebar "sessions per group" setting** (OPEN, 10 comments, 👍15)
   UI/UX quality-of-life request for the Desktop Code sidebar; modest but consistent support.

10. **[#115049](https://github.com/anthropics/claude-code/issues/115049) — "I still have limits left and it refuses to work"** (OPEN, 2 comments)
    Same-day frustration over usage-limit misreporting — part of a cluster of cost/limit complaints (see also #114835, #115069).

---

## 4. Key PR Progress

Only **two PRs** were updated in the last 24h; both are **CLOSED**.

1. **[#25879](https://github.com/anthropics/claude-code/pull/25879) — persistent-identity plugin** (CLOSED)
   Gives Claude Code instances a persistent name and memory file (originating from the Magnus Emacs orchestration tool). Relevant to multi-agent workflows; closed without merge.

2. **[#65286](https://github.com/anthropics/claude-code/pull/65286) — add missing plugin.json manifest for plugin-dev** (CLOSED)
   Fixes plugin discovery/installation by adding `.claude-plugin/plugin.json` with name, version, and description. A small but important packaging fix for the plugin ecosystem.

> Note: With only two closed PRs, there is no substantive in-flight PR activity to highlight today. The plugin-manifest fix (#65286) is the most concretely useful.

---

## 5. Hot Discussions

No discussion data was provided for this digest period. **Section omitted.**

---

## 6. Feature Request Trends

Distilled from all Issues and PRs in this batch:

- **Account & identity management** — Multi-account switching (#18435), passkey/WebAuthn sign-in (#84862), and account-continuity prompts (shipped in v2.1.339). This is the dominant theme by engagement.
- **Headless / non-interactive control** — Programmatic read/redeem of usage-limit resets for `-p`, the Agent SDK, and the control protocol (#108851).
- **Permissions & safety ergonomics** — Grammar-based Bash permission rules instead of string patterns (#111979); opt-in auto-merge for PRs in background jobs (#115064).
- **Accessibility** — Read-only "view response" action and hotkey for screen readers (#109207).
- **Platform expansion** — riscv64 native binary or Node.js fallback (#111350).
- **Tooling/context efficiency** — Shrink the deferred-tool index and allow deferring pinned tools (#111461); `file_path`/`out_dir` options for `claude-artifacts db_` tools (#113722).
- **Plugin/skill correctness** — Plugin path portability (#31388), plugin sync to web (#92031), command-file naming collisions (#85786).

---

## 7. Developer Pain Points

- **Usage limits & cost reporting are unreliable.** Multiple same-day reports: a "Full reset" consumed but usage not restored (#114835), weekly usage jumping 27%→62% overnight while idle (#115069), and "limits left but refuses to work" (#115049). Erodes trust in the metering system.
- **Auth/account state is inconsistent.** Reinstated accounts still blocked (#51588), multi-account friction (#18435), and a new account-switch prompt (v2.1.339) confirm identity handling is the top source of frustration.
- **Silent failures and data mutation.** Malformed `--settings` silently ignored in `-p` JSON mode (#115032), Gmail connector rewriting URLs (#94247), and a catastrophic **300GB overwrite via a sync path error** (#113960) — the last is a severe data-loss warning.
- **Session integrity bugs.** Backgrounding forks session IDs and breaks `--resume` (#87984); `TaskStop` returns `is_error` for already-finished background tasks (#115033).
- **Cross-platform/plugin portability.** Hardcoded plugin paths (#31388), Windows case-insensitive `skill.md` collisions (#85786), and web plugin sync failures (#92031) persist.
- **Overzealous safeguards.** Benign CPU-usage queries trigger safeguards (#115019), and Chrome blocks legitimate commerce domains (#114393) — false positives that interrupt real work.

---

*Generated from github.com/anthropics/claude-code data for 2026-12-08.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-08

## 1. Today's Highlights

Codex infrastructure is under visible strain: a wave of "Selected model is at capacity" reports across ChatGPT Pro/Plus tiers now spans multiple accounts, OSes, and clients, with server-directed 300–374s retry loops making the tool effectively unusable for some users for days. At the same time, the `rust-v0.176.0-alpha` line continued its rapid iteration (alpha.31 → alpha.39 in 24h), and a large batch of `copyberry[bot]` PRs landed focused on sandbox permissions, network proxy correctness, Guardian review, and Windows MCP transport.

---

## 2. Releases

**rust-v0.176.0-alpha.31 through alpha.39** (9 alphas in 24h). No release notes beyond version strings — consistent with the project's continuous-delivery model for the Rust CLI/app-server. Notable context: issue reporters are currently running stable/older alphas (0.171–0.174), so these alphas are ahead of the widely-deployed builds.

---

## 3. Hot Issues

1. **[#41220](https://github.com/openai/codex/issues/41220)** — *[Meta] Abnormal quota depletion / usage-accounting inconsistencies* (119 comments, 23👍). Cross-report tracker for the most-commented issue in the tracker. Quota depletion materially outpaces local token evidence; high trust cost for paying users. 2. **[#11626](https://github.com/openai/codex/issues/11626)** — *CLI: Add `/rewind` checkpoint restore* (60 comments, **235👍**). Top-voted request: Esc-rewind only restores conversation, not Codex-applied file edits. Strong demand for a unified checkpoint/rollback primitive. 3. **[#40182](https://github.com/openai/codex/issues/40182)** — *Windows runtime updater re-downloads 501.8 MB hourly after EPERM* (25 comments). Non-retryable activation failure causes repeated full re-downloads — bandwidth and disk churn on Windows Store builds. 4. **[#62732](https://github.com/openai/codex/issues/62732)** — *Local file links open in sidebar instead of OS app; `file_opener` ignored* (17 comments, 35👍). Config regression in CLI 0.171.0 breaking expected editor/OS handoff. 5. **[#66251](https://github.com/openai/codex/issues/66251)** — *Pro 500: "Selected model is at capacity" across 3 models with 307–373s retries* (7 comments). Representative entry in the capacity-failure cluster — Windows, codex-cli 0.174.0. 6. **[#66299](https://github.com/openai/codex/issues/66299)** — *"codex not working"* (7 comments). Brief, high-frustration report: every model at full capacity, all workarounds tried. 7. **[#63967](https://github.com/openai/codex/issues/63967)** — *Windows: email code requested after FIDO2 with Advanced Account Security* (5 comments, 2👍). Hardware-key login bypassed by email OTP — security/UX concern. 8. **[#60379](https://github.com/openai/codex/issues/60379)** — *Intermittent zero `cached_tokens` on persistent WebSocket; cache diagnostics unavailable* (8 comments). Cache behavior is opaque, undermining cost/performance reasoning in app-server integrations. 9. **[#25416](https://github.com/openai/codex/issues/25416)** — *`permissions.<id>.network.unix_sockets` not injected into macOS Seatbelt* (5 comments, 6👍). Config accepted and reported as loaded by `codex doctor` but silently non-functional — a security-relevant gap. 10. **[#66318](https://github.com/openai/codex/issues/66318)** — *[CLOSED] `server_is_overloaded` delivered as HTTP 200 SSE; ~27 min dead time/turn* (1 comment). Closed same day, but crisply documents the retry-amplification failure mode behind the capacity cluster.

Also notable: **[#66277](https://github.com/openai/codex/issues/66277)**, **[#66102](https://github.com/openai/codex/issues/66102)**, **[#66326](https://github.com/openai/codex/issues/66326)**, **[#66178](https://github.com/openai/codex/issues/66178)**, and **[#66322](https://github.com/openai/codex/issues/66322)** are all part of the same capacity-error pattern (macOS, Windows, Linux; Pro/Plus; Desktop + CLI).

---

## 4. Key PR Progress

All PRs below are from `copyberry[bot]` and were closed within the 24h window — most appear to be internal CI/feature branches merged or superseded, but they preview actionable areas.

1. **[#66328](https://github.com/openai/codex/pull/66328)** — Allow Cloud CLI connections with local execution requirements. Unblocks Cloud sessions when managed settings constrain local execution.
2. **[#66319](https://github.com/openai/codex/pull/66319)** — Allow loopback HTTP for `gateway.base_url`. Enables enrollment with local plain-HTTP gateways; shared endpoint validator.
3. **[#66317](https://github.com/openai/codex/pull/66317)** — Support launcher-provided MCP named pipes on Windows. Extends MCP listener-verification transport to Windows.
4. **[#66316](https://github.com/openai/codex/pull/66316)** — Fix exit resume hints for parent-owned sub-agents. Correctly routes resume through root session ID.
5. **[#66312](https://github.com/openai/codex/pull/66312)** — Share local plugin manifest loading across marketplace operations. De-duplicates loader/cache lookups.
6. **[#66311](https://github.com/openai/codex/pull/66311)** — Preserve source paths for image generation inputs. Cross-OS path normalization (`LegacyAbsolutePath`) fixes history replay on Linux.
7. **[#66296](https://github.com/openai/codex/pull/66296)** — Apply required Windows sandbox read permissions before launch. Prevents first-command races with the background ACL helper.
8. **[#66295](https://github.com/openai/codex/pull/66295)** — Apply network proxy restrictions to NAT64 destinations. Closes an IPv6→IPv4 restriction bypass in proxy policy.
9. **[#66294](https://github.com/openai/codex/pull/66294)** — Discover OAuth scopes for configuration server sign-in. Fixes missing scopes when `scopes` is omitted but advertised.
10. **[#66293](https://github.com/openai/codex/pull/66293)** — Preview local files automatically in the Codex sidebar. Directly relevant to the file-opening complaints in #62732.

Also worth watching: **[#66308](https://github.com/openai/codex/pull/66308)** (Guardian review of encrypted MCP tool calls), **[#66285](https://github.com/openai/codex/pull/66285)** (fork Guardian v3 for overlapping reviews), **[#66292](https://github.com/openai/codex/pull/66292)** (Honor Responses Lite / tool mode on Vertex AI), and **[#66286](https://github.com/openai/codex/pull/66286)** (executor-only hosting for managed network proxies).

---

## 5. Hot Discussions

### Ideas
- **[#66171](https://github.com/openai/codex/discussions/66171)** — *Hierarchical projects with instruction inheritance, overrides, and reusable policies.* Proposes moving beyond nested folders toward governed, policy-driven project structures for Codex + ChatGPT workflows. 1👍.

### Q&A
- **[#64176](https://github.com/openai/codex/discussions/64176)** — *Supported recovery/diagnostic steps for two Codex Desktop failures.* User seeking supported workflows rather than filing duplicates; references #64172. 4 comments.
- **[#66043](https://github.com/openai/codex/discussions/66043)** — *"Missing `OPENAI_API_KEY`" despite it being exported, while `codex exec` works.* Marked **[ANSWERED]**; useful contradiction worth documenting for CLI users.
- **[#66214](https://github.com/openai/codex/discussions/66214)** — *How to add Codex and ChatGPT chats to the same project together.* Screenshot-based walkthrough request.

### Show and tell
- **[#63143](https://github.com/openai/codex/discussions/63143)** — *Seeking 3–5 Windows beta testers for an independent Codex Engineering Kit.* Updated to v1.1.0-beta.2 (Dec 3) with versioned tester guide.
- **[#64869](https://github.com/openai/codex/discussions/64869)** — *Testing CSV comparison when suppliers move rows and columns.* Three-row fixture catches row-number and fixed-column assumptions.
- **[#66254](https://github.com/openai/codex/discussions/66254)** — *Built with Codex: equal spreadsheet totals can hide invoice/payment differences.* Reconcile v1.3.2; zero net ≠ matched references.
- **[#66164](https://github.com/openai/codex/discussions/66164)** — *Testing a Codex-built listing writer on what sellers omit.* Demo on "untested" ambiguity in secondhand listings.
- **[#66147](https://github.com/openai/codex/discussions/66147)** — *Somnia: local memory that preserves chat-stated rules.* Open-source, self-posted by a 19-year-old student; honest test results included.
- **[#64853](https://github.com/openai/codex/discussions/64853)** — *olaoafdsokjdw* (empty/low-content). 1👍; included for completeness only.

---

## 6. Feature Request Trends

Distilled from Issues and Discussions:

- **Unified checkpoint/rewind.** #11626 (235👍) is the single loudest feature ask: restore *both* conversation state and Codex-applied edits from one checkpoint.
- **Per-chat/per-project usage transparency.** #66323 (per-chat quota usage in Desktop), #57854 (stale daily usage, undocumented timezone/refresh), and the #41220 meta-tracker all point to the same demand: users cannot reconcile what Codex *says* it uses with what it actually consumes.
- **Project-scoped context signals for plugins/MCP.** #37903 — hooks receive `cwd`, MCP servers do not; per-project knowledge indexes are blocked.
- **Key-bindings and editor/file-opening control.** #62732 (`file_opener` ignored) reflects a broader desire for configurable local integrations.
- **Hierarchical, governed project models.** #66171 extends the "one folder = one context" model toward inheritance, overrides, and reusable policy.
- **Mobile/remote parity.** #49508 (Android browser with integrated Codex), #44642 (clipboard images rejected in Android Remote despite advertised MIME support).

---

## 7. Developer Pain Points

- **Capacity errors as the dominant outage mode.** At least 10 distinct issues updated today describe the same account-specific failure: "Selected model is at capacity. Please try a different model," across all available models (gpt-6.2-sol, gpt-5.6-luna, others), on macOS, Windows, and Linux, in Desktop and CLI, for Pro and Plus tiers — with server-directed waits of 300–374s per attempt. #66318 (now closed) explains the amplification: `server_is_overloaded` arrives as an HTTP 200 SSE event, so a client-side "success" path must still retry 5× at ~330s each, producing ~25–30 min of dead time per turn. #66326 reports 3-day persistence.
- **Quota accounting opacity.** #41220 tracks a large family of reports where depletion outpaces token evidence; #60379 shows intermittent zero `cached_tokens` with always-unavailable cache diagnostics. Users cannot audit or predict spend.
- **Silent configuration failures.** #25416 (`unix_sockets` accepted but never injected into Seatbelt) and #62732 (`file_opener` has no effect) share a dangerous pattern: configs validate, `codex doctor` stays silent, but behavior does not change — a security-relevant class of bug.
- **Windows-specific friction.** Repeated 501.8 MB re-downloads after EPERM (#40182), FIDO2 bypassed by email OTP (#63967), permission indicator disagreeing with the active chat's internal state (#66320), MCP named-pipe support only just arriving (#66317), and pre-launch sandbox read ACL races (#66296).
- **Auth edge cases.** #59410 (tokens lacking `chatgpt_account_id` → "Account authentication unavailable"), #52874 (workspace settings verification blocking new chats and feedback), #63967 above.
- **Safety-check false positives on routine code.** #66327 — cybersecurity warning repeatedly blocks ordinary Kafka offset code review; #66307 — CLI safety-check friction on GPT-6.2-Sol.
- **Hook/queue state leakage.** #66093 — a UserPromptSubmit hook that blocks a queued mid-turn message leaves it stuck in "Messages to be submitted after next tool call" indefinitely.

---

*Generated from github.com/openai/codex activity for 2026-12-08. Release notes for alpha channels are version-only; PR summaries are sourced from author descriptions and may reflect internal-CI branch intent rather than shipped behavior.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-08

## 1. Today's Highlights

The Gemini CLI team shipped **v0.72.1**, a patch release cherry-picking a fix into the v0.72.0 line, alongside a fresh **v0.73.0 nightly** that adds lifecycle tagging for superseded GCP sandbox images. Activity remains heavily concentrated in the **agent/subagent subsystem**, with several p1 bugs (generalist agent hangs, Wayland browser failures, MAX_TURNS misreporting) still under active retesting. Security and correctness PRs dominate the queue today, including MCP trust hardening, temp-file leak fixes, and Windows PowerShell ACL fixes.

## 2. Releases

- **v0.72.1** — Patch release that cherry-picks commit `d2d10b9` into the v0.72.0 branch. ([compare](https://github.com/google-gemini/gemini-cli/compare/v0.72.0...v0.72.1), [PR #30593](https://github.com/google-gemini/gemini-cli/pull/30593))
- **v0.73.0-nightly.20261208.g1de1add13** — Nightly build adding GCP sandbox image lifecycle tagging so superseded images receive `update-available` tags. ([PR #30629](https://github.com/google-gemini/gemini-cli/pull/30629), [PR #30674](https://github.com/google-gemini/gemini-cli/pull/30674))

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS reported as GOAL success (p1)** — `codebase_investigator` claims `status: "success"` / `Termination Reason: "GOAL"` even after hitting the turn limit before doing analysis. Silently masks interruption; 14 comments, still `need-retesting`. Highest-engagement issue today.
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs (p1)** — Simple tasks like folder creation hang indefinitely (up to an hour observed). 8 👍 signals real user impact; workaround is disabling subagent deferral.
3. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (p1)** — Reports `Termination Reason: GOAL` despite failure, a recurring pattern of false-positive termination reporting.
4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** — Anecdotal but widely echoed: custom skills (e.g., gradle, git) are ignored unless explicitly invoked. Signals a discovery/routing gap.
5. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + intent routing (p2)** — Proposes leaning into Gemini 3's native bash affinity with POSIX tool chaining, balanced against security. Effort/large.
6. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools (p2)** — Agent doesn't intelligently scope enabled tools, causing API failures in tool-heavy setups.
7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores settings.json (p2)** — `maxTurns` and other overrides read at init but not applied; a config-trust bug.
8. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware reads/search/mapping (p2 EPIC)** — Investigates whether AST tooling reduces turns, token noise, and misaligned reads. Related: [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747).
9. **[#30676](https://github.com/google-gemini/gemini-cli/issues/30676) — `mkdtemp` temp dirs leak on early failure (new today)** — Three sites allocate before entering `try/finally`, leaking directories on Windows sandbox and text-buffer paths.
10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive agent behavior (p2)** — Model occasionally uses `git reset` / `--force` when safer alternatives exist.

## 4. Key PR Progress

1. **[#30675](https://github.com/google-gemini/gemini-cli/pull/30675) — Strip `PSModulePath` for Windows PowerShell ACL checks** — Fixes `Get-Acl` breakage when launching from PowerShell 7.
2. **[#30669](https://github.com/google-gemini/gemini-cli/pull/30669) — Per-tool consent for server-level MCP trust** — Server `trust: true` no longer blanket-skips confirmation; keys on SHA-256 tool definition digest. Closes #30369.
3. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552) — Respect active YOLO mode in taint/build checks** — Supersedes #30268, which was auto-closed by the 14-day lifecycle bot.
4. **[#30550](https://github.com/google-gemini/gemini-cli/pull/30550) — Preserve URI/mimeType provenance for embedded MCP text resources** — Adds provenance headers consistent with blob handling. Fixes #30546.
5. **[#30554](https://github.com/google-gemini/gemini-cli/pull/30554) — Preserve `structuredContent` in MCP tool results** — Aligns with MCP 2025-06-18 spec instead of dropping payloads.
6. **[#30551](https://github.com/google-gemini/gemini-cli/pull/30551) — Fix shared non-circular refs in `safeJsonStringify`** — Resolves false circular detection affecting OpenTelemetry `endTime` arrays and histogram boundaries (#29406).
7. **[#30671](https://github.com/google-gemini/gemini-cli/pull/30671) — Sweep orphaned `projects.json` tmp files** — Fast invocations like `--version` left 0-byte litter in `~/.gemini/`. Closes #30652.
8. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) — Configurable per-tool-call timeout (`tools.callTimeout`)** — Adds abortable deadlines with recoverable `TOOL_CALL_TIMEOUT` errors; `help wanted`.
9. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585) — Clear saved Gemini API key on `/auth signout`** — Fixes credential leak where CLI-saved keys survived logout. Fixes #30582.
10. **[#29382](https://github.com/google-gemini/gemini-cli/pull/29382) — Ground `cli_help` agent in runtime reference data** — Addresses hallucinated flags (e.g., deprecated `--yolo`). Resolves #21432.

## 5. Hot Discussions

No Discussions data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **Subagent reliability & observability**: Fixing false-success termination reporting (#22323, #21983), surfacing subagent trajectories via `/chat share` (#22598), and including subagent context in `/bug` reports (#21763).
- **Smarter context/token economy**: AST-aware reads and search (#22745, #22746, #22747), "Tactful Extraction" surgical reads (#19561), and persistent file-based task tracking to replace in-context `WriteToDo` (#18836, #21000).
- **Agent self-awareness**: Accurate CLI flags, hotkeys, and self-execution knowledge (#21432, PR #29382).
- **Configurability & safety**: Per-tool-call timeouts (#30590), per-workspace policy scoping (#18397), destructive-behavior guardrails (#22672).
- **Subagent orchestration**: Shared memory / parallel subagent collaboration (#18287), subagent discovery via `settings.json` (#18285), and formal subagent eval strategy (#22601).

## 7. Developer Pain Points

- **Silent failures masquerading as success**: The most damaging recurring theme — agents reporting `GOAL`/success when hitting turn limits or failing outright (#22323, #21983). Erodes trust in automation.
- **Hangs and stalls**: The generalist agent hanging indefinitely (#21409) and getting stuck at interactive prompts (e.g., `create vite`, #22465) force manual cancellation.
- **Configuration not honored**: `settings.json` overrides ignored by the Browser Agent (#22267) and tool-count limits causing 400 errors (#24246).
- **Under-utilization of skills/subagents**: Users must explicitly instruct the model to use skills it should discover autonomously (#21968).
- **Resource leaks and litter**: Temp directory leaks on early failure (#30676) and 0-byte `projects.json` tmp files accumulating in `~/.gemini/` (#30652 / PR #30671).
- **Destructive command risk**: Unnecessary `git reset` / `--force` usage in complex git workflows (#22672).

---
*Generated from GitHub data for google-gemini/gemini-cli on 2026-12-08.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-08

## 1. Today's Highlights

A busy release day for Copilot CLI: four versions shipped (through `v1.0.123-2`), headlined by smarter Windows sandbox fallback behavior and a new opt-in for programmatic tool calling. Meanwhile, the issue tracker shows sustained churn around enterprise/authentication edge cases, a regression in secret redaction that silently corrupts session IDs, and a growing cluster of permission/guardrail-related requests from the community.

## 2. Releases

**v1.0.123-2**
- On supported Windows hosts, retries sandbox creation with narrower permissions when IT policy blocks it.
- Sandbox-blocked commands can now be resumed: users can add the blocked path and let Copilot continue without re-running already-executed steps, with the agent informed of what happened.

**v1.0.123-1**
- *Improved:* Agents can load, inspect, configure, select, and navigate Session Log Viewer canvases.
- *Fixed:* Content-filter "no content" notice now appears once instead of repeating; pytest warnings and tracebacks are preserved distinctly in compacted shell output.

**v1.0.123-0**
- *Added:* Warning when skill information is truncated due to prompt budget, pointing to `SKILL_CHAR_BUDGET`.
- *Added:* Opt-in programmatic tool calling in `/settings` (off by default; requires restart).

**v1.0.122** (2026-12-07)
- Organizations can permit allow-all mode only with mandatory sandbox enforcement, keeping external tools separately authorized.
- `workspaceIndependent: true` in MCP config makes eligible local MCP servers available faster across workspaces.

## 3. Hot Issues

1. **[#5571](https://github.com/github/copilot-cli/issues/5571)** — Updater fails on GHE.com-only logins ("GitHub credential owner did not provide a token"). Persistent enterprise blocker, 7 comments; affects multiple 1.0.115-x builds. High-impact for GHEC customers.
2. **[#5692](https://github.com/github/copilot-cli/issues/5692)** — Regression in 1.0.121: short env var values (e.g. `TOKEN=1`) are redacted globally, corrupting `result.sessionId` and breaking `--session-id` resume. Nasty correctness bug for non-interactive/scripted workflows.
3. **[#4082](https://github.com/github/copilot-cli/issues/4082)** — Cross-app session sync between CLI and Desktop App. The highest-engagement item on the list (19 👍), reflecting strong demand for a unified session experience.
4. **[#5615](https://github.com/github/copilot-cli/issues/5615)** — `sandbox` and `disabledSkills` not applied in SDK sessions or mid-session; blocking `preToolUse` hooks fail open on timeout or bad output. A security-relevant failure mode: restrictions silently not enforced.
5. **[#5651](https://github.com/github/copilot-cli/issues/5651)** — Remote MCP servers repeatedly require interactive re-sign-in; OAuth credentials become unreadable and refresh grants are lost (some users re-auth 5×/day). Flagged `triage:needs-human`.
6. **[#5699](https://github.com/github/copilot-cli/issues/5699)** — Request to restore the classic transcript as opt-in after 1.0.120 removed it. Community pushback on the concise transcript replacing full reasoning/tool-call visibility.
7. **[#5694](https://github.com/github/copilot-cli/issues/5694)** — Feature request for a built-in supply-chain check on agent-run package installs (malware advisories, minimum release age). Timely given autonomous installs and hallucinated package names.
8. **[#5695](https://github.com/github/copilot-cli/issues/5695)** — Token attribution per tool call: surface result size on `execute_tool` spans and in `/usage`. Directly addresses "which tool calls make a session expensive?" — a top cost-observability ask.
9. **[#5698](https://github.com/github/copilot-cli/issues/5698)** — Optional PII detection for prompts/attachments before hitting the model. Builds on existing secret redaction; privacy-focused.
10. **[#5702](https://github.com/github/copilot-cli/issues/5702)** — `sessionEnd` hook never fires when an ACP session actually ends (only fires with `reason: complete` after each prompt), breaking once-per-session cleanup. Affects plugin/ACP integrators.

Other notable items: **[#5586](https://github.com/github/copilot-cli/issues/5586)** (Windows UNC paths denied by content exclusion — regression from 1.0.108), **[#5095](https://github.com/github/copilot-cli/issues/5095)** (long paths >256 chars refused in non-interactive runs), **[#5690](https://github.com/github/copilot-cli/issues/5690)** (Gemini 4 Neon malformed arrays under `additionalProperties` breaking `ask_user` labeled options).

## 4. Key PR Progress

Only one PR was updated in the last 24h:

1. **[#4770](https://github.com/github/copilot-cli/pull/4770)** — Document the WebSocket responses opt-out. Explains the escape hatch for models that default to a WebSocket responses endpoint when the transport is unusable (network blocks, or "400 input item ID does not belong to this connection" failures). Long-running docs PR (open since September), still valuable for teams troubleshooting custom providers.

*Note: PR volume is low for this window; no other PRs met the reporting threshold. Issues remain the dominant source of community activity.*

## 5. Hot Discussions

No Discussions data was provided in this dataset, so this section is omitted.

## 6. Feature Request Trends

Distilled from the past week's issues, several directions recur:

- **Session & context interoperability** — Cross-app session sync ([#4082](https://github.com/github/copilot-cli/issues/4082)), stable runtime turn IDs for plugins ([#5487](https://github.com/github/copilot-cli/issues/5487)), and session resumption reliability ([#5692](https://github.com/github/copilot-cli/issues/5692), [#5702](https://github.com/github/copilot-cli/issues/5702)).
- **Granular permission & guardrail controls** — Richer `preToolUse` inputs (permission kind, resolved paths, [#5696](https://github.com/github/copilot-cli/issues/5696)), enforcement parity across SDK/interactive modes ([#5615](https://github.com/github/copilot-cli/issues/5615)), and supply-chain checks for agent-initiated installs ([#5694](https://github.com/github/copilot-cli/issues/5694)).
- **Cost & observability** — Token attribution per tool call ([#5695](https://github.com/github/copilot-cli/issues/5695)) and richer usage reporting.
- **Privacy & safety** — Optional PII detection ([#5698](https://github.com/github/copilot-cli/issues/5698)).
- **UI/UX preferences** — Chat vs. forms for clarifying questions ([#4865](https://github.com/github/copilot-cli/issues/4865)), copy older assistant responses ([#5484](https://github.com/github/copilot-cli/issues/5484)), and classic transcript opt-in ([#5699](https://github.com/github/copilot-cli/issues/5699)).
- **Scheduling robustness** — `/every` cron stops after macOS sleep; `/after` countdown resets on `/restart` ([#5701](https://github.com/github/copilot-cli/issues/5701)).

## 7. Developer Pain Points

- **Enterprise/authentication fragility** — GHE.com updater failures ([#5571](https://github.com/github/copilot-cli/issues/5571)), GHEC data-residency MCP policy fetch 401/403 ([#4378](https://github.com/github/copilot-cli/issues/4378)), and frequent remote MCP OAuth re-auth ([#5651](https://github.com/github/copilot-cli/issues/5651)) form a consistent enterprise reliability theme.
- **Permission enforcement gaps** — Restrictions (`sandbox`, `disabledSkills`) silently ignored, and failing-open hooks ([#5615](https://github.com/github/copilot-cli/issues/5615)) undermine trust in guardrails.
- **Windows platform papercuts** — UNC path denials ([#5586](https://github.com/github/copilot-cli/issues/5586)), long-path refusals ([#5095](https://github.com/github/copilot-cli/issues/5095)), and Computer Use state gaps ([#5278](https://github.com/github/copilot-cli/issues/5278)) persist despite recent sandbox improvements in 1.0.123-2.
- **Secret redaction overreach** — Global redaction of short `*TOKEN*`-named env values corrupting session IDs ([#5692](https://github.com/github/copilot-cli/issues/5692)) is a high-severity regression for automation users.
- **Silent/opaque failures** — MCP servers dropped without notice ([#4378](https://github.com/github/copilot-cli/issues/4378)) and 403s masked as auth errors ([#5436](https://github.com/github/copilot-cli/issues/5436)) make debugging harder.
- **SDK/plugin breakage** — Package rename without alias ([#5492](https://github.com/github/copilot-cli/issues/5492)) and steer semantics affecting background agents ([#5697](https://github.com/github/copilot-cli/issues/5697)) disrupt integrators.

---
*Generated from github.com/github/copilot-cli activity for 2026-12-08.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-08

## 1. Today's Highlights

OpenCode shipped **v2.4.6**, introducing audio/video file reading via the `read` tool on Gemini native APIs with dedicated media budgets and compaction size estimates. The community remained highly active, with Windows-specific bugs (path case sensitivity, service restarts, shell quirks) and Code Mode issues dominating the issue tracker. A notable batch of fixes landed around Code Mode `fetch` redirect handling, CRLF preservation in patches, and Anthropic message-thread optimizations.

## 2. Releases

**v2.4.6** ([PR #69038](https://github.com/anomalyco/opencode/pull/69038))
- **Audio and video file reading**: Files can now be read directly with the `read` tool on Gemini native APIs (`generate-content` and `interactions`).
- Includes dedicated rolling media budgets and compaction size estimates to prevent unbounded media accumulation in sessions.

## 3. Hot Issues

1. **[#28030 — Add ability to delete projects in OpenCode Desktop](https://github.com/anomalyco/opencode/issues/28030)** *(CLOSED, 23 comments, 26 👍)* — Long-requested missing capability in the Desktop app; closed after months of community pressure.

2. **[#50206 — Malformed XML/DSML tool-call output from Opencode Go models](https://github.com/anomalyco/opencode/issues/50206)** *(OPEN, severity:high, 21 comments)* — Hosted Go models emit XML/DSML instead of valid tool-call payloads, breaking tool execution. A high-severity reliability issue affecting the hosted model tier.

3. **[#53914 — ACP ends registered-command streaming before execution cycles finish](https://github.com/anomalyco/opencode/issues/53914)** *(OPEN, reproduced, 11 comments)* — Affects Zed/ACP clients running long commands; streaming closes prematurely.

4. **[#68970 — Free Nemotron VL rejects every image with content safety screening](https://github.com/anomalyco/opencode/issues/68970)** *(OPEN, 11 comments)* — The free vision tier is effectively unusable; benign images are refused.

5. **[#52501 — Windows path case sensitivity splits project identity](https://github.com/anomalyco/opencode/issues/52501)** *(OPEN, 10 comments)* — Same project opened with different casing creates a duplicate empty project, silently duplicating MCP/plugin initialization.

6. **[#31657 — Clear session context without creating a new session](https://github.com/anomalyco/opencode/issues/31657)** *(OPEN, 7 comments, 6 👍)* — Feature parity request with Claude Code's `/clear` behavior, retaining session ID.

7. **[#68941 — Deleted session directory 404s every location endpoint](https://github.com/anomalyco/opencode/issues/68941)** *(CLOSED, 7 comments)* — Silent failure in web UI when working directory is removed externally.

8. **[#61318 — Main agent and subagents evict each other's cache](https://github.com/anomalyco/opencode/issues/61318)** *(CLOSED, 6 comments)* — Parallel agents running the same model cause cache thrashing and repeated cache misses.

9. **[#64404 — `execute` tool fails "tool input could not be parsed as JSON"](https://github.com/anomalyco/opencode/issues/64404)** *(OPEN, 6 comments)* — Spurious `{}` appended to `code` param; every Code Mode gateway call fails.

10. **[#68981 — "Missing function_call_output" wedges session after switching to Responses-API model](https://github.com/anomalyco/opencode/issues/68981)** *(CLOSED, 5 comments)* — Session becomes permanently broken after model switch post-compaction.

## 4. Key PR Progress

1. **[#69043 — fix(codemode): honor redirect "manual" and "error" in fetch](https://github.com/anomalyco/opencode/pull/69043)** — Code Mode `fetch` now returns raw 3xx responses when `redirect: "manual"`, matching Bun/Node semantics.

2. **[#69039 — feat(server): keep paired sessions valid until password rotation](https://github.com/anomalyco/opencode/pull/69039)** — Removes the 30-day expiry cap so paired iOS/Desktop/browser devices stay signed in until password change.

3. **[#69037 — feat(codemode): enable codemode_repl by default in local/dev builds](https://github.com/anomalyco/opencode/pull/69037)** — Removes `codemode_repl` from opt-in-only flags for local and dev builds.

4. **[#69032 — feat(ai): send only new messages on Anthropic with message threads](https://github.com/anomalyco/opencode/pull/69032)** — Significant bandwidth optimization; measured 97.6% of post-step-1 request bytes were repeated.

5. **[#69033 — fix(core): detach session search links on source table rebuild migrations](https://github.com/anomalyco/opencode/pull/69033)** — Prevents dangling links when `session_v2` tables are rebuilt/renamed.

6. **[#69036 — refactor(codemode): skip saving REPL snapshot on parse errors](https://github.com/anomalyco/opencode/pull/69036)** — Avoids marking a REPL warm entry dirty on failed cells.

7. **[#68956 — fix(ui): render bracket display math](https://github.com/anomalyco/opencode/pull/68956)** — Adds `\[…\]` display-math support to the Markdown parser (closes #61297).

8. **[#68961 — fix(util): preserve CRLF in patch updates](https://github.com/anomalyco/opencode/pull/68961)** — Fixes line-ending corruption when patching uniformly CRLF files (closes #45926).

9. **[#68526 — feat(app): show Go next steps](https://github.com/anomalyco/opencode/pull/68526)** & **[#68523 — feat(tui): show Go next steps](https://github.com/anomalyco/opencode/pull/68523)** — Surface refusal/limit guidance from OpenCode Console when Go refuses a request.

10. **[#66148 — feat(bedrock): support native Runtime inference APIs](https://github.com/anomalyco/opencode/pull/66148)** — Adds Chat Completions, Responses, and Anthropic Messages API support for AWS Bedrock (closes #66015).

## 5. Hot Discussions

No Discussions data provided for this digest.

## 6. Feature Request Trends

- **Session management UX**: Clearing context without abandoning the session ([#31657](https://github.com/anomalyco/opencode/issues/31657)), plus project deletion in Desktop ([#28030](https://github.com/anomalyco/opencode/issues/28030)) and moving sessions between directories ([#69013](https://github.com/anomalyco/opencode/issues/69013)).
- **Managed/enterprise controls**: Centralized pairing and remote-access policy management for MDM deployments ([#59683](https://github.com/anomalyco/opencode/issues/59683)).
- **Markdown input support**: Markdown rendering in the prompt composer ([#54737](https://github.com/anomalyco/opencode/issues/54737)).
- **Plugin dual-mode tools**: Allowing Code Mode tools also to be directly callable in traditional agent mode ([#69003](https://github.com/anomalyco/opencode/issues/69003)).
- **Browser plugin visibility**: Better signaling when subagents lack browser tools ([#67379](https://github.com/anomalyco/opencode/issues/67379)).

## 7. Developer Pain Points

1. **Windows platform fragility**: A cluster of issues — path case sensitivity ([#52501](https://github.com/anomalyco/opencode/issues/52501)), service restart races ([#68983](https://github.com/anomalyco/opencode/issues/68983)), Git Bash command mangling ([#57278](https://github.com/anomalyco/opencode/issues/57278)), and MSYS2 PATH problems ([#66973](https://github.com/anomalyco/opencode/issues/66973)) — suggests Windows requires dedicated platform hardening.

2. **Code Mode reliability**: Malformed tool-call output from Go models ([#50206](https://github.com/anomalyco/opencode/issues/50206)), the `execute` JSON corruption bug ([#64404](https://github.com/anomalyco/opencode/issues/64404)), and eager search-index initialization ([#62614](https://github.com/anomalyco/opencode/issues/62614)) indicate Code Mode's tool pipeline is still maturing.

3. **Cache/session integrity**: Cache eviction between agents ([#61318](https://github.com/anomalyco/opencode/issues/61318)) and sessions wedged after model switches ([#68981](https://github.com/anomalyco/opencode/issues/68981), [#55096](https://github.com/anomalyco/opencode/issues/55096)) point to brittle session-state handling.

4. **Silent failures**: Deleted-directory 404s ([#68941](https://github.com/anomalyco/opencode/issues/68941)), background subagent commands killed without notice ([#69040](https://github.com/anomalyco/opencode/issues/69040)), and AGENTS.md double-sending ([#69001](https://github.com/anomalyco/opencode/issues/69001)) all involve failures with no user-visible signal.

5. **Context compaction edge cases**: Image-count overflows ([#47721](https://github.com/anomalyco/opencode/issues/47721)) and HTTP 413 recovery gaps ([#53107](https://github.com/anomalyco/opencode/issues/53107)) show compaction doesn't yet cover all payload-limit scenarios.

---
*Generated from GitHub activity on `anomalyco/opencode` for 2026-12-08.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-08

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker stayed busy: a **P0 auto-compaction runaway loop** (#12483) and a **compaction summary bloat** bug (#12242) point to growing pressure on Pi's long-session memory management. On the positive side, several small but sharp fixes were merged or proposed same-day, including a **JSON-mode exit-code fix** (#12208 / PR #12908) and a batch of Windows-specific reliability patches (process-tree reaping, CRLF skill parsing, ENAMETOOLONG). Meanwhile, a new p4 PR (#12895) proposes moving Pi's files into XDG base directories — a notable architectural direction worth tracking.

---

## 2. Releases

None in the last 24 hours.

---

## 3. Hot Issues (10 noteworthy)

1. **[#12483](https://github.com/earendil-works/pi/issues/12483) [OPEN] [bug, prio:p0] Failed auto-compaction resumes work and retries indefinitely** — A P0 loop: when auto-compaction fails (hitting the model's 128k output limit), Pi resumes normal work and immediately triggers another failing compaction. Author `naw` had to manually kill it. This is the highest-priority open bug of the day and directly affects anyone running long sessions.

2. **[#12242](https://github.com/earendil-works/pi/issues/12242) [OPEN] [bug] Compaction summary grows on every update (17k → 164k chars over nine compactions)** — Compaction summaries compound instead of consolidating; a single ninth compaction took 588 seconds and 75k output tokens. Combined with #12483, this suggests compaction is a major area needing a redesign.

3. **[#10956](https://github.com/earendil-works/pi/issues/10956) [OPEN] cacheWarming "idle" stops silently once an extension handles turn_end** — Author `mxp7064` reports 507 `cache_warming_decision` events all at `continuationProbability: 1` and none at 0.15; `/session` shows `Inactive (conversation context changed)` after every run. High community engagement (21 comments, 7 👍) and a genuine regression for extension authors.

4. **[#12807](https://github.com/earendil-works/pi/issues/12807) [OPEN] [untriaged] Each registerProvider call triggers a full model-runtime refresh** — Every `registerProvider` / `unregisterProvider` / virtual-model call fires `refresh({ allowNetwork: false })`. Performance-sensitive for extensions that register many providers during load.

5. **[#12208](https://github.com/earendil-works/pi/issues/12208) [OPEN] [bug, fix-available] JSON mode exits successfully even after an agent error** — `pi --mode json` exits 0 even when `stopReason: "error"`, breaking scripts that depend on exit codes. A fix PR (#12908) was filed same-day; watch for merge.

6. **[#12749](https://github.com/earendil-works/pi/issues/12749) [OPEN] MCP stdio servers are never reaped on Windows when the pi host is force-closed** — Orphaned MCP servers and their grandchildren keep running after `pi` is force-closed. `killProcessTree` only works while the direct child lives. Windows users get accumulating zombie processes.

7. **[#12899](https://github.com/earendil-works/pi/issues/12899) [CLOSED] Typing lags on long sessions: footer recomputes context usage on every render** — On a 226k-entry session (428 MB, 513 compactions), each keystroke costs ~314 ms of main-thread CPU. Fixed same-day — good signal that the team is responding quickly to perf reports.

8. **[#12909](https://github.com/earendil-works/pi/issues/12909) [CLOSED] Per-message tool-call cap + degenerate-loop detection** — A single assistant message streamed ~1,000 garbage bash calls. Request for a hard cap (e.g. 50 per message) plus loop detection. Filed by `fezzzza` using pi 1.8.0 + glm-5.3-flash — the same setup as the incident.

9. **[#12888](https://github.com/earendil-works/pi/issues/12888) [CLOSED] Deferred MCP tools loaded via tool_search are dropped on first prompt after cold resume** — Restored deferred MCP tools disappear if their server is still connecting. A regression in `before_agent_start`; affects resume workflows with slow MCP servers.

10. **[#12887](https://github.com/earendil-works/pi/issues/12887) [CLOSED] Repeated spawn ENAMETOOLONG exceptions during tool execution on Windows (1.8.0)** — Two `uncaught_exception: spawn ENAMETOOLONG` events during a file-sync task with `codemode`/PowerShell calls. Part of a broader Windows reliability cluster this week.

*Also worth a look:* [#10256](https://github.com/earendil-works/pi/issues/10256) (mintty color-query leak — 27 comments) and [#7885](https://github.com/earendil-works/pi/issues/7885) (npm search not indexing new `pi-package`s — closed after 4 months).

---

## 4. Key PR Progress (10 notable)

1. **[#12900](https://github.com/earendil-works/pi/pull/12900) [OPEN] feat(p4): import provider logins from env and pi 1.0** — New built-in plugin `p4.login-import`: an owner-only home card that discovers model provider keys on Pi's machines and imports selected ones. Keeps the onboarding path smooth for existing users.

2. **[#12895](https://github.com/earendil-works/pi/pull/12895) [OPEN] feat(p4): a Pi's files in the XDG base directories** — Moves a Pi's config, state, and cache out of `~/.pi/p4/<name>` into XDG base dirs by kind. Ten documented decisions (D1–D11) in the linked Linear issue; likely to reshape how plugins locate files.

3. **[#12908](https://github.com/earendil-works/pi/pull/12908) [CLOSED] fix(coding-agent): exit non-zero on a failed final turn in json mode** — Closes #12208. Aligns JSON mode's exit code with text mode on assistant `stopReason: "error"`. Small but high-leverage for CI and pipeline consumers.

4. **[#12903](https://github.com/earendil-works/pi/pull/12903) [CLOSED] fix(coding-agent): refresh llama.cpp catalog from LLAMA_BASE_URL without a stored credential** — Fixes an inconsistency where the built-in llama.cpp provider's hooks disagreed on whether to read a stored credential or `LLAMA_BASE_URL` / `LLAMA_API_KEY`. Matters for local-model users.

5. **[#12898](https://github.com/earendil-works/pi/pull/12898) [OPEN] fix(p4): owner link's page falls back to the sign-in when the link is used up** — A signed-in owner clicking their owner link a second time currently gets "This link is used up or expired." Makes the page fall back to sign-in instead — a small but real UX fix.

6. **[#12885](https://github.com/earendil-works/pi/pull/12885) [OPEN] feat(coding-agent): register editor and footer factories at extension load time** — Adds `registerEditor()` / `registerFooter()` so components are registered before the first `session_start`, eliminating the built-in component flash. Directly improves extension authoring.

7. **[#11370](https://github.com/earendil-works/pi/pull/11370) [OPEN] feat(ai,coding-agent): add DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun providers** — Adds six hosted inference providers from models.dev, selected by contributor activity and issue-tracker demand. Largest provider-surface expansion currently in flight.

8. **[#11854](https://github.com/earendil-works/pi/pull/11854) [OPEN] fix(coding-agent): kill whole process trees of bash commands on Windows** — Addresses the classic `taskkill /T` gap where descendants whose parent already exited are missed. Complements #12749 (MCP reaping) — together they'd close a major Windows orphan-process hole.

9. **[#12825](https://github.com/earendil-works/pi/pull/12825) [CLOSED] feat(p4): restore a new Pi from a backup through the onboarding** — Restores a new Pi from a backup during onboarding, with a documented design for distinguishing a fresh Pi from a restore. Backup/restore is now a first-class onboarding flow.

10. **[#12902](https://github.com/earendil-works/pi/pull/12902) [OPEN] feat: /model filter out repeats and draft models** — Cleans up the `/model` picker by filtering duplicate presets and draft models. Closes #12711. Small polish, but one of the most-felt daily surfaces.

*Also:* [#10528](https://github.com/earendil-works/pi/pull/10528) (Nix packaging refactor) and [#12754](https://github.com/earendil-works/pi/pull/12754) (expose `login`/`logout` + `LlamaClient` to extensions) are worth watching.

---

## 5. Hot Discussions

### Ideas / Feature Requests
- **[#1712](https://github.com/earendil-works/pi/discussions/1712) Feature request: alternate screen buffer support in pi-tui** — When running inside tmux, scrolling up reveals garbled TUI frames in the scrollback even on brand-new sessions. Requests alternate-screen-buffer support so the TUI doesn't pollute scrollback. 2 👍, active since March.
- **[#12894](https://github.com/earendil-works/pi/discussions/12894) Support the MCP Skills Extension (SEP-2640) in Pi** — Requests support for the MCP Skills extension. Author notes it duplicates issue #12651; follow there for updates.

### Show and Tell
- **[#12906](https://github.com/earendil-works/pi/discussions/12906) Built a production-grade multi-agent internal-audit cluster on pi-durable** — A staged multi-agent pipeline (planning → domain split → execution → evidence/working papers) shipped as a published toolkit, with two upstream patches from running it in production. Strong signal that `pi-durable` is being used at real scale.
- **[#12896](https://github.com/earendil-works/pi/discussions/12896) Model-free Pi SDK recipe: H0 skill discovery and native ZIP tool calls** — A reproducible SDK recipe tested on Windows x64 / Node 24.22.3 with `@earendil-works/pi-coding-agent` 1.8.0, covering `loadSkills` and native ZIP tool calls. Useful for anyone building on the SDK without a model in the loop.

---

## 6. Feature Request Trends

- **Long-session memory management** is the loudest theme: compaction growth (#12242), compaction retry loops (#12483), cache warming silently stalling (#10956), and render-time recomputation on huge sessions (#12899). The community is hitting the ceiling of the current compaction model.
- **Windows process hygiene** — three separate items this week (#12749, #12887, and PR #11854) all describe the same shape: parent process dies or exits, descendants leak or spawn fails. A consolidated Windows process-management fix looks due.
- **Extension authoring ergonomics** — #12885 (register editor/footer at load time), #12886 (`defaultModel` for extension providers), #12754 (`login`/`logout` + `LlamaClient` export), and #10956 (cache warming interacting with extensions) all point to extensions being a first-class surface that needs a cleaner lifecycle API.
- **Provider surface expansion** — PR #11370 (six new hosted providers) and #12903 (llama.cpp env-var credentials) show continued demand for local and third-party backends without `/login`.
- **TUI fidelity** — #1712 (alternate screen buffer) and #12889 (theme change corrupts historic status messages) are both about the TUI failing to behave like a well-behaved terminal app.
- **CI/script integration** — #12208 (JSON-mode exit codes) is a reminder that automation consumers care about exit codes as much as output.

---

## 7. Developer Pain Points

- **Compaction is the top systemic risk.** Two of today's three most serious bugs (#12483, #12242) are compaction-related, and #12899 shows sessions surviving to 226k entries / 428 MB / 513 compactions. The current strategy both bloats and can loop.
- **Windows remains a second-class citizen.** MCP orphans (#12749), `spawn ENAMETOOLONG` (#12887), CRLF skill parsing (#12905), mintty color-query leakage (#10256), and bash process-tree killing (#11854) collectively consume a disproportionate share of the bug queue.
- **Silent degradation is worse than loud failure.** cache warming stopping silently (#10956), MCP tools dropped on cold resume (#12888), and JSON mode exiting 0 on error (#12208) all share a pattern: the user only finds out by inspecting logs, sessions, or exit codes.
- **Session file concurrency is still unresolved.** #12266 and #8300 both describe two Pi processes sharing one session file with stale `leafId`s and divergent branches — closed as `no-action` but the underlying capability gap remains.
- **Extension lifecycle has sharp edges.** Registering providers triggers full runtime refreshes (#12807), and components flash before `session_start` unless registered early (#12885). Extension authors are effectively testing the API shape for the team.
- **Model-side failure modes spill into Pi.** The ~1,000-garbage-bash-call incident (#12909) and truncated responses (#7855) both require Pi to add guardrails (tool-call caps, loop detection) that the models don't provide themselves.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-08

## 1. Today's Highlights

The v0.29.6 line stabilized today across four release artifacts (CLI, Desktop, nightly, TypeScript SDK), headlined by compile-time-validated `maxTurns` enforcement for extension subagents in the Managed Agent runtime. Meanwhile, a cluster of P1/P2 performance issues from `@wenshao` and `@doudouOUC` is driving a sustained optimization push on `qwen serve` daemon resource leaks (zombie `gh` subprocesses, ~3 GiB RSS) and Hosted Turn dispatch backlog accounting. CI health remains a persistent concern, with the oldest open failure report (#18342) now at 243 comments.

## 2. Releases

**v0.29.6 (stable)** — [Release](https://github.com/QwenLM/qwen-code/releases)
- `feat(managed-agent)`: enforce `maxTurns` for extension subagents, validated at compile time and enforced as a per-Turn model-round cap ([#19280](https://github.com/QwenLM/qwen-code/pull/19280)).
- Hosted Harness reliability fix: dead session holders now close queued prompts immediately.

**v0.29.6-nightly.20261207.38f7c8bf** — nightly cut with the same `maxTurns` change plus `perf(managed-agent)` Hosted Harness delivery work.

**desktop-v0.29.6** — Desktop tracks CLI 0.29.6 with the managed-agent `maxTurns` feature.

**sdk-typescript-v0.1.47** — Bundles CLI 0.29.6 (notes also reference a 0.29.5 bundle, suggesting a fast successive cut).

## 3. Hot Issues

1. **#18342 — Main CI failed: E2E Tests (243 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/18342). The longest-running CI failure thread in the repo; provisional bot report from 2026-11-25 still unresolved. Signals E2E flakiness as a systemic, not one-off, problem.
2. **#18258 — Managed Agent gate: HostedMonitorRunFaultGatesIT (223 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/18258). MySQL 8.4/Java 21 fault-gate failures in the hosted harness; the volume of comments reflects ongoing triage of process-crash duplication semantics.
3. **#19232 — Stop losing settled Hosted Turns, shrink dispatch backlog (26 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/19232). P2 tracking issue with measured evidence: Turns settle in the Harness journal but remain `ACCEPTED` in Java. Concrete data (15/s control) makes this the most credible reliability roadmap item right now.
4. **#19137 — TS file-size ratchet test failure (23 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/19137). The ratchet is working as designed — but it's reddening CI and forcing extract-refactor PRs (see #19495). A process-friction signal worth watching.
5. **#19492 — CI shard reds with write EPIPE while all 21 tests pass (3 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/19492). Fresh today; a native-host bridge helper writes to a dead child's stdin. Classic CI trust-eroding bug: green tests, red shard.
6. **#18486 — Desktop AppImage gray window on Mesa (5 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/18486). Bundled `libwayland-client` lacks `wl_fixes_interface`; EGL vendor fails to load on Bluefin/Fedora. Real packaging regression affecting Linux desktop users.
7. **#19380 — Cross-client workspace slug mismatch (5 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/19380). VSCode extension (0.29.5) and Desktop (core 0.29.1) compute different project-storage slugs, making sessions invisible across clients. High-impact for multi-client users.
8. **#18985 / #19312 — Auto-update broken via OSS mirror (403 errors)** — [#18985](https://github.com/QwenLM/qwen-code/issues/18985), [#19312](https://github.com/QwenLM/qwen-code/issues/19312). Both P1, both closed today, but the pattern (mirror sync broken, GitHub fallback unreachable for CN users) is a recurring release-infra risk.
9. **#19448 — ~3 GiB RSS + leaked defunct `gh` subprocesses under daemon (2 comments, closed via #19456)** — [Link](https://github.com/QwenLM/qwen-code/issues/19448). Measured with `pid` introspection; fix PR already merged. Good example of issue→PR velocity.
10. **#14112 — vLLM-backed OpenAI-compatible providers 400 on every request (5 comments)** — [Link](https://github.com/QwenLM/qwen-code/issues/14112). Parameterless tools serialize without `parameters`, and `tool_choice: "required"` is unsupported. Long-lived (since October) and blocks a whole provider class.

## 4. Key PR Progress

1. **#19280 — enforce maxTurns for extension subagents (merged)** — [Link](https://github.com/QwenLM/qwen-code/pull/19280). Compile-time validated, per-Turn model-round cap. Shipped in v0.29.6 across all artifacts.
2. **#19456 — reap `gh` subprocesses, reclaim idle ACP children (merged/closed)** — [Link](https://github.com/QwenLM/qwen-code/pull/19456). Process-wide registry tracks short-lived `gh`/`git` helpers; threads cancellation through PR observation. Directly addresses #19448.
3. **#19497 — check Turn lease in the event ingest Turn read** — [Link](https://github.com/QwenLM/qwen-code/pull/19497). Collapses two DB round-trips into one by checking the dispatch lease against DB time in the same statement. Continued SQL reduction on the Managed Agent hot path.
4. **#19496 — per-server MCP tool selection (`includeTools`)** — [Link](https://github.com/QwenLM/qwen-code/pull/19496). Discovery publishes the intersection of selected and advertised names. Answers feature request #19412.
5. **#19491 — reconcile accepted permission votes when SSE is disconnected** — [Link](https://github.com/QwenLM/qwen-code/pull/19491). Web Shell now reconciles HTTP-acked permission responses during reconnect backoff, preventing lost resolutions.
6. **#19488 — keep dotfiles output-style setup under relocated `QWEN_HOME`** — [Link](https://github.com/QwenLM/qwen-code/pull/19488). Makes the user-level confine a list of roots; preserves documented dotfiles workflow.
7. **#19480 — harden `/acp` SDK wire interop (closed)** — [Link](https://github.com/QwenLM/qwen-code/pull/19480). Real wire-level interop between the TS Daemon SDK's HTTP/SSE + WebSocket transports and the Managed Agent Server `/acp` endpoint.
8. **#19469 — host transcript renderer on Aliyun OSS** — [Link](https://github.com/QwenLM/qwen-code/pull/19469). Moves exported HTML chat transcript assets off unpkg onto content-addressed OSS URLs keyed by `sha384` SRI digest, immutable one-year cache.
9. **#19468 — Desktop Conversations folder setting** — [Link](https://github.com/QwenLM/qwen-code/pull/19468). Adds a Desktop-only settings section to choose the working directory for standalone conversations. Addresses iCloud-sync complaint #19428.
10. **#19426 — structured `recommended` option field + CLI i18n** — [Link](https://github.com/QwenLM/qwen-code/pull/19426). Replaces the hardcoded `(Recommended)` English label with an end-to-end structured boolean, filling missing localized footers.

## 5. Hot Discussions

No Discussion data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **MCP configurability**: per-server `includeTools` selection (#19412 → PR #19496); demands for exception syntax and operator-visible failures around `mcp.excluded` (#15753).
- **Workspace/session isolation**: per-session approval-mode persistence (#19451), cross-client slug consistency (#19380), and session titling anchored on opening turns rather than tails (#19490).
- **Desktop configurability**: Conversations directory choice for macOS/iCloud (#19428 → PR #19468), and UI language persistence across restarts (#16398).
- **Modularization**: `qwen serve` extraction into its own `@qwen-code/serve` package (#19476) — signals growing architectural ambition for the daemon.
- **Multi-version extensions**: per-workspace extension version pinning sharing a single user-local store (#18526).

## 7. Developer Pain Points

- **CI trust deficit**: The top five issues by comment count are all bot-filed CI failures (#18342, #18258, #18264, #19137 and the recently closed #19398). Shards reddening while all tests pass (#19492) or E2E "no test identified" reports undermine confidence in the suite as a signal.
- **Resource pressure under long-running daemons**: ~3 GiB RSS, zombie `gh` children, >80% of session catalog time in listing, and 3.2 s / +903 MB RSS spikes on transcript scans (#19448, #19442, #19401). Cloud A/B on #19315 measured only a 12.6% SQL reduction — performance work is incremental, not yet structural.
- **Release/mirror infrastructure fragility**: Auto-update regressions from OSS mirror 403s (#18985, #19312) broke updates for users without GitHub fallback access; desktop auto-update stuck at 0.28.4 for weeks.
- **Hosted Turn state divergence**: Turns settled in the Harness journal but stuck `ACCEPTED` in Java (#19232) erode trust in the managed-agent event pipeline.
- **Cross-platform rendering/IME**: Linux AppImage gray-window EGL failures (#18486) and Windows Microsoft IME double-keypress punctuation (#16430) persist across releases, indicating under-tested platform matrices.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*