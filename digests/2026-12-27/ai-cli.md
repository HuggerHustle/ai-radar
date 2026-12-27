# AI CLI Tools Community Digest 2026-12-27

> Generated: 2026-12-27 00:34 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Developer Tools
**Data window: 2026-12-27 (all times UTC)**

---

## 1. Ecosystem Overview

The AI CLI ecosystem on 2026-12-27 is consolidating around a common architectural pattern — agentic sessions with subagents, session persistence, permission/sandboxing layers, and cross-session coordination — while diverging sharply on maturity and release velocity. Reliability issues now dominate community discourse across every major tool: Remote Control drops in Claude Code, rate-limit disputes in Codex, subagent silent failures in Gemini CLI and Qwen Code, and Windows/WSL state-machine bugs in Copilot CLI and OpenCode. A second order effect is emerging: the "multi-agent handoff" problem (moving work between sessions, between tools, or across devices) appears independently in at least five trackers today, suggesting the next competitive axis will be *interoperability and orchestration*, not raw model capability. Release cadence ranges from daily prereleases (Copilot CLI, Codex) to quiet days (Claude Code, Gemini CLI, Pi), with Qwen Code shipping a notable breaking-change stable release. Meanwhile, persistent complaints about cost visibility, permission semantics, and silent failure modes indicate the ecosystem is past the "does it work?" phase and into the "can I trust and meter it?" phase.

---

## 2. Activity Comparison

| Tool | Issues (updated 24h) | PRs (updated 24h) | Discussions (active) | Release status |
|---|---|---|---|---|
| **Claude Code** | ~50 (top 30 shown) | 0 | N/A (not provided) | None in window |
| **OpenAI Codex** | Active (10+ shown) | **~10 merged** (TS SDK cluster) | **~12 active threads** | `rust-v0.181.0-alpha.23` (routine alpha) |
| **Gemini CLI** | 10 shown, P1-heavy | **10 shown** (security + data-loss) | N/A (not provided) | None in window |
| **GitHub Copilot CLI** | ~13 updated | 0 | N/A | **`v1.0.130-12` prerelease** |
| **OpenCode** | 10 shown, 531-comment megathread | **10 shown** (broad fix cluster) | N/A | **`cli-rs-v0.1.0-preview.10`** (new Rust client) |
| **Pi** | 10 shown, Windows thread at 106 comments | 3 (all closed) | 1 active Q&A | None in window |
| **Qwen Code** | 10 shown + CI trackers (300+ comments each) | **10 shown** (serve/managed-agent focus) | N/A | **`v0.32.0`** (stable, breaking Skills change) + nightly |

**Notes:**
- Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code all show **zero PR activity** — this is a normal reflection of cross-repo variation in review cadence, not disengagement. Codex (TS SDK) and OpenCode (bot + community fixes) were the only repos with meaningful merge velocity today.
- Qwen Code's two CI trackers (#20732, #20783) with 314 and 309 comments respectively skew its "issue" figures — these are automated infrastructure threads, not user-facing bug reports.
- "Discussions count" is N/A for repos that route community feedback exclusively through Issues; treat this as channel design, not inactivity.

---

## 3. Shared Feature Directions

Five cross-cutting themes appear independently in three or more trackers:

**a) Multi-agent orchestration & session coordination**
- **Codex**: #69040 (inter-session messaging), #70336 (six-way handoffs), #70943 (Leader↔subagent visibility)
- **OpenCode**: #52297 (inter-session comms + agent aliases)
- **Qwen Code**: #14410 (parallel subagent silent failures), #15748 (subagent notification routing)
- **Gemini CLI**: #31078 (bounded subagent recursion), #22741 (backgrounding via Ctrl+B)
- **Claude Code**: #109659 (split-pane teammate launch truncation), #106314 (cross-session permission propagation)

**b) Session persistence & context continuity**
- **Codex**: #70987 (preserve app-server tool state), #70997 (project memory), #70206 (cross-session decisions)
- **OpenCode**: #76393 (diff-remember for disk changes between turns)
- **Gemini CLI**: #18836, #21000 (persistent file-based task tracking)
- **Qwen Code**: #22662 (manual context compression after idle), #22594 (encrypted memory backup)

**c) Cost / quota / usage observability**
- **Codex**: #58530 (272 👍 on rate-limit preservation), #68046 (deterministic resets), #70965
- **Copilot CLI**: #4363 (session cost in ACP updates)
- **OpenCode**: #60278 (machine-readable token usage for CI), #76405 (free-tier indicator)
- **Pi**: #10022 (OpenRouter session attribution dropped)

**d) Permission/sandboxing semantics correctness**
- **Claude Code**: auto-mode classifier cluster (#98569, #96125, #108905, #115765, #113500, #111226, #120525)
- **Gemini CLI**: #31073 (allowlist intersection), #30926 (command-safety hardening), #22672 (discourage destructive behavior)
- **Codex**: #70979 (symlink over-grant), #70969 (agents polluting writable roots)
- **Qwen Code**: #22665 (deny rules ignored until restart), #22580 (path redaction)
- **OpenCode**: #71583 (plaintext credential leak in API)

**e) Platform parity — Windows, WSL, and macOS Intel**
- **Copilot CLI**: 4 of top 10 issues Windows-specific (#5853, #5854, #5856, closed #5679)
- **Codex**: #70988 (Windows os error 10054), #60521 (Chrome import), #50476
- **OpenCode**: #62532 (WSL reserved port), #69694 (Windows stale tabs)
- **Claude Code**: #109419 (Windows RC), #113268 (Windows `%TEMP%` 625 GB blowup)
- **Qwen Code**: #22580 (Windows path leak), #22541 (non-UTF-8 filenames), #22610 (macOS ARM64 ACP regression)
- **Pi**: #7547 (106-comment Windows strategy thread)

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Remote/mobile workflow, Code Mode | Multi-agent subagent orchestration, SDK | Safety hardening, AST-aware tooling | Enterprise-managed Windows fleets | Multi-provider, local models, Desktop | Multimodal input, Pi Roam (mobile/iPad) | Managed Agent / Hosted Sessions maturity |
| **Target user** | macOS/Windows devs using mobile | Power users on Plus/Pro tier | Security-conscious OSS devs | Regulated enterprise Windows users | Provider-agnostic / local-model devs | Cross-platform + mobile-first users | Qwen/SDK-aligned teams, containerized infra |
| **Technical bet** | Desktop remote-control continuity | App Server as durable agent runtime | AST-level syntax-aware read/search | Enterprise policy compatibility (WDAC/AppLocker) | Rust native client + local provider (`llmman`) | Declarative config + plugin API | serve-side Skills architecture; ACP daemon |
| **Release posture** | Stable, quiet | Fast alpha cadence + bot-driven SDK merges | Security P1-heavy, moderate cadence | Steady prerelease | Aggressive preview (new Rust client) | Low merge velocity | Stable with breaking changes + nightly |
| **Community channel** | Issues-focused | Issues + Discussions (dual) | Issues-only | Issues-only | Issues-only | Issues + Discussions | Issues + CI trackers |

**Notable divergences:**
- **Claude Code** is the only tool where **Remote Control reliability** is a top-level theme — its *mobile-first continuity* bet differentiates it, but current execution is the largest single criticism against it today.
- **Codex** is unique in treating the **TS SDK as a first-class product surface** — the 10-PR cluster today is almost entirely SDK lifecycle/auth hardening, implying an API-consumer audience distinct from CLI users.
- **Gemini CLI** is the furthest along on **security-first defaults** — the P1 PR lineup (env injection, allowlist intersection, session cleanup) is unusually coherent for a single day.
- **OpenCode** is the only tool shipping a **native Rust client (`opencode-native`)** alongside its TS TUI, plus a **local model provider PR** — a clear "own the full stack, provider-agnostic" strategy.
- **Pi** is the only tool with a **meaningful mobile/iPadOS surface** (Pi Roam) generating real issues — a distinct UX bet.
- **Qwen Code** stands out for **CI tracker dominance** (top 5 most-commented issues are all CI failures), which suggests infrastructure debt is outstripping product-side iteration.

---

## 5. Community Momentum & Maturity

**Highest raw community engagement (proxy for user base size):**
1. **OpenAI Codex** — 272 👍 / 272 comments on #58530; dual Issues + Discussions channel with 40-comment threads; strong "Show and tell" ecosystem (Collie, .tandem, Ultracode, AgentRescue all shipped by community).
2. **Claude Code** — 10+ cross-platform RC issues converging daily; 22 👍 top feature request.
3. **OpenCode** — 531-comment free-tier megathread; long-lived onboarding blockers (#9922 open since January).
4. **Qwen Code** — 300+ comment automated trackers, but this may mask actual user activity.

**Fastest iteration velocity (shipped work visible today):**
- **OpenCode** — new Rust client preview + 10 fix PRs across ai-rs, codemode, i18n, stats; fastest-moving surface.
- **OpenAI Codex** — 10-PR TS SDK cluster landed in a single day; alpha releases on a `rust-v0.181` line.
- **Qwen Code** — v0.32.0 stable with a **breaking Skills architecture change**, plus nightly — willing to make hard calls.
- **Gemini CLI** — 10 PRs including two P1 security fixes and one cross-cutting policy PR; more engineering than marketing.

**Most mature / stabilizing:**
- **GitHub Copilot CLI** — closing long-standing bugs (#5735 HTTP 400, #5679 WDAC); steady prerelease cadence; enterprise focus means slower but more deliberate.
- **Claude Code** — no releases/PRs today, but issue volume is high-signal; maturity showing in cross-platform pattern acknowledgment rather than fast features.

**Thinnest visible activity today:**
- **Pi** — only 3 closed PRs; most new issues closed same-day (aggressive triage, but low merge throughput). Could indicate focus on stability over features, or a small core team.

---

## 6. Trend Signals

**1. Reliability > capability is now the differentiator.**
Every tool's top pain point is a *reliability* issue — Remote Control drops (Claude Code), false-positive safety classifiers (Codex), silent subagent success (Gemini CLI, Qwen Code), stuck state machines (Copilot CLI). Model capability is table stakes; **session durability, honest error reporting, and state machine correctness** are what users are actively choosing tools by.

**2. Silent failures are the most damaging failure mode.**
Gemini CLI #22323 (subagent reports `GOAL` on `MAX_TURNS`), Qwen Code #14410 (parallel subagents return nothing), and OpenCode #76221 (invalid-JSON with no HTTP status in logs) all reflect the same anti-pattern. **Actionable recommendation:** if you build on top of any of these tools, wrap agent calls in your own success/failure attestation layer — do not trust the tool's own success signal for orchestration.

**3. Multi-agent handoff friction is driving a tooling ecosystem.**
Community-built solutions (Collie, .tandem, AgentRescue, Ultracode) exist in Codex's Discussions *specifically* to solve cross-agent and cross-session handoff. Every major CLI has an open issue requesting inter-session messaging. **This is the largest unmet need in the ecosystem today** and likely where the next round of first-party features will land.

**4. Permission semantics remain the quiet trust-killer.**
Codex #70979 (symlink over-grant), OpenCode #71583 (plaintext credential leak), Qwen Code #22665 (deny rules silently ignored), Claude Code's auto-mode cluster, Gemini CLI's allowlist intersection PR — across every tool, developers cannot fully reason about *what the agent is allowed to do*. **For teams deploying these tools in regulated environments, budget for auditing permission behavior**, not just configuration.

**5. Windows, WSL, and enterprise-managed environments are undersupported.**
Copilot CLI, Codex, OpenCode, Claude Code, and Qwen Code all show parallel Windows/WSL/enterprise-policy issue clusters on the same day. **For Windows-heavy or MDM-managed organizations, plan for extra integration friction** and evaluate each tool's enterprise-policy track record before standardizing.

**6. Cost and quota transparency is a first-class feature request.**
Codex's 272-👍 rate-limit thread and Copilot CLI's #4363 (session costs in ACP) show that **metering is now a purchase criterion**, not a nice-to-have. Teams should treat "can I export per-session cost data programmatically?" as a hard requirement in tool selection.

**7. Breaking-change cadence varies by a factor of ~10×.**
From daily prereleases (Copilot CLI, Codex alphas) to quiet days (Claude Code, Pi), release velocity should inform **version pinning strategy**. Qwen Code's v0.32.0 Skills architecture change is a reminder that stable releases can still ship breaking behavior — pin explicitly, read release notes, and prefer tools with explicit deprecation paths over those (like OpenCode v1→v2 flags) that silently remove documented options.

---

*Prepared for technical decision-makers evaluating AI CLI tooling. All figures reflect the 2026-12-27 community digests; cross-tool comparisons are directional, as reporting completeness varies by source repository.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report

**Source:** github.com/anthropics/skills · **Data as of 2026-12-27**

> Note: The PR dataset provides comment counts as `undefined`, so ranking below reflects recency-weighted attention and cross-referencing with linked Issues (where comment counts are available). All PRs listed are currently **OPEN**.

---

## 1. Top Skills Ranking

| Rank | Skill / PR | Function | Discussion Highlights | Status |
|------|-----------|----------|----------------------|--------|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) pyxel | Retro game dev in Python (pixel art, sprites, tilemaps, sound) | Longest-lived active PR (created 2026-03, updated 2026-12-13); sustained maintainer interest | OPEN |
| 2 | [#2212](https://github.com/anthropics/skills/pull/2212) / [#2119](https://github.com/anthropics/skills/pull/2119) / [#2019](https://github.com/anthropics/skills/pull/2019) — PDF/XLSX/PPTX/PPT fixes | Fixing fillable-field extraction, external link resolution, thumbnail args | Part of a dense cluster of document-skill bug fixes by repeat contributors (AdityaxDeore, reginaldalfret); tracks Issues #1883, #1819, #2013 | OPEN |
| 3 | [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator | Isolate trigger evals; Windows + runtime failure handling | Ties directly to high-visibility Issues [#1352](https://github.com/anthropics/skills/issues/1352) & [#1383](https://github.com/anthropics/skills/issues/1383) on broken trigger evals | OPEN |
| 4 | [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder | Support `mcp>=2` `streamable_http_client` + custom headers | Fixes #1668; addresses real API-breaking rename; sibling PR [#2211](https://github.com/anthropics/skills/pull/2211) tackles incomplete eval runs (Issue #2201) | OPEN |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing | Remove `shell=True` (CWE-78 command injection) | Security-hardening contribution; reflects growing scrutiny of agent-spawned shells | OPEN |
| 6 | [#1771](https://github.com/anthropics/skills/pull/1771) proofcore-contract-auditor | Solidity/Rust static analysis + TON blockchain audit proofs | Notable Web3 vertical; ambitious scope (zero-storage Merkle anchoring) | OPEN |
| 7 | [#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation / quantitative-resume-auditor | Spec → Notion tasks; resume auditing | Two skills bundled in one PR; spec-to-task automation is a recurring theme | OPEN |
| 8 | [#1703](https://github.com/anthropics/skills/pull/1703) md2video-audio | Markdown → MP4 with TTS voiceover via Marp | Zero-cost media pipeline; active through 2026-09 | OPEN |

**Emerging fixes without dedicated PR yet but high signal:** [#1977](https://github.com/anthropics/skills/pull/1977) algorithmic-art `wrapAround()`, [#1975](https://github.com/anthropics/skills/pull/1975) pptx `--cols` validation, [#1730](https://github.com/anthropics/skills/pull/1730) dead academy-guide URLs.

---

## 2. Community Demand Trends (from Issues)

- **Trigger-eval reliability is the #1 pain point.** Issue [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7👍) reports 0% trigger rate; [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments) documents parallel-worker UUID cross-matching; [#1383](https://github.com/anthropics/skills/issues/1383) lists 6 reproducible skill-creator failures. → *Demand: trustworthy skill testing harness.*
- **Security & trust boundaries.** Issue [#492](https://github.com/anthropics/skills/issues/492) (48 comments, top issue) flags namespace impersonation of official skills. → *Demand: signed/verified skill distribution.*
- **Context-window efficiency.** Issue [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` injects ~156k tokens eagerly. Ties to [#202](https://github.com/anthropics/skills/issues/202) on skill-creator verbosity. → *Demand: lazy/token-frugal skill loading.*
- **Org-level sharing & workflow automation.** Issue [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8👍) requests shared skill libraries; [#1329](https://github.com/anthropics/skills/issues/1329) proposes compact symbolic memory. → *Demand: team distribution + agent-state compression.*
- **Reusable quality gates.** Issue [#1385](https://github.com/anthropics/skills/issues/1385) proposes a three-gate reasoning pipeline (calibration → adversarial review → verification). → *Demand: built-in code-review/verification skills.*
- **Platform/account gaps bleeding into repo.** Issue [#1143](https://github.com/anthropics/skills/issues/1143) (22👍) requests email change for workspace continuity.

**Consolidated demand directions:** (1) skill evaluation/testing tooling, (2) security + provenance, (3) token-efficient skill loading, (4) org sharing, (5) verification/review automation.

---

## 3. High-Potential Pending Skills

Active-comment, not-yet-merged PRs likely to land:

| PR | Skill | Why it may merge soon |
|----|-------|----------------------|
| [#1298](https://github.com/anthropics/skills/pull/1298) | skill-creator trigger-eval isolation | Directly resolves the most-commented bug cluster (#556/#1352/#1383) |
| [#1742](https://github.com/anthropics/skills/pull/1742) | mcp-builder mcp≥2 compat | Blocks users on current MCP SDK; owner-filed fix |
| [#2211](https://github.com/anthropics/skills/pull/2211) | mcp-builder incomplete-eval reporting | Half of Issue #2201; parallel PRs covering the rest |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing shell injection fix | Security patch, low-risk, clear CWE |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx external_links resolver | Fixes #2013, updated as recently as 2026-12-26 |
| [#1245](https://github.com/anthropics/skills/pull/1245) | notion-spec-to-implementation | Two-skill bundle; spec-to-task demand is rising |
| [#1730](https://github.com/anthropics/skills/pull/1730) | academy-guide URL fix | Trivial doc fix, curl-verified |
| [#1703](https://github.com/anthropics/skills/pull/1703) | md2video-audio | Media-generation niche with no current equivalent |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is a reliable, secure, and token-efficient way to *evaluate and distribute* skills themselves — before any new vertical skill (games, media, Web3) can be trusted at scale.**

---

# Claude Code Community Digest — 2026-12-27

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours. Issue activity is dominated by **Remote Control reliability** across all desktop platforms — sessions dropping on idle, sleep, or app restart remain the single largest cluster of complaints. A secondary theme is **auto-mode permission classifier inconsistency**, where user-authorized actions are repeatedly denied with no in-session approval path.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#102534](https://github.com/anthropics/claude-code/issues/102534)** — *Desktop (macOS): Remote Control drops on every idle session and can't be re-enabled until a message is sent from the Mac.* Highest-engagement issue today (10 comments, 11 👍). Canonical report of the RC idle-drop problem; blocks remote-only workflows.

2. **[#109419](https://github.com/anthropics/claude-code/issues/109419)** — *Desktop (Windows): Remote Control turns off while away despite "enable by default" ON and sleep disabled.* The Windows counterpart, showing the bug bypasses explicit user settings — a configuration-trust problem, not just a connectivity one.

3. **[#113268](https://github.com/anthropics/claude-code/issues/113268)** — *Windows: uncleaned `%TEMP%\claude` scratchpad hit 3.9M files / 625 GB in 2 days; logon hangs ~20 min.* Severe regression with real system-level impact. Low 👍 count but high severity — likely to gain traction.

4. **[#98551](https://github.com/anthropics/claude-code/issues/98551)** — *Browser pane: allow trusting local-dev domains resolving to 127.0.0.1 (`*.lndo.site`, `*.ddev.site`).* Most-upvoted issue in today's list (22 👍). Well-articulated need for Lando/DDEV/hosts-file workflows; affects every local dev stack that routes by hostname.

5. **[#109659](https://github.com/anthropics/claude-code/issues/109659)** — *Split-pane teammate launch command truncated at 1024 bytes on macOS, breaking lead verification.* Concrete, reproducible agents bug with a clear byte-limit root cause. Impacts multi-agent orchestration reliability.

6. **[#106314](https://github.com/anthropics/claude-code/issues/106314)** — *Auto mode classifier blocks user-authorized actions relayed through cross-session messages.* Representative of the cross-session permission-propagation family; core blocker for coordinator/child-session architectures.

7. **[#109847](https://github.com/anthropics/claude-code/issues/109847)** — *Support Code Mode in Remote Control sessions.* Highlights a forced either/or between two headline features. Community wants composability of Code Mode + RC.

8. **[#113321](https://github.com/anthropics/claude-code/issues/113321)** — *Desktop (Linux): every restart drops Remote Control on all sessions, never restored.* Completes the cross-platform picture (macOS #110957/#111057, Windows #109419/#113033) — this is now a platform-wide pattern, not an isolated bug.

9. **[#116725](https://github.com/anthropics/claude-code/issues/116725)** — *Cowork (macOS): VM rootfs fills to 100% from other runs' `/tmp` and journald logs; scheduled tasks fail until VM bundle deleted.* Serious sandbox lifecycle/cleanup defect; now closed but worth tracking for recurrence.

10. **[#112743](https://github.com/anthropics/claude-code/issues/112743)** — *Sync sidebar groups, pins, and manual order across desktop and mobile; allow reorder on mobile.* Multi-machine users want organization state treated as account-level, not per-device.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (0 items). Nothing to report.

## 5. Hot Discussions

No Discussions data was provided in this dataset, so this section is omitted.

## 6. Feature Request Trends

Distilled from today's issues:

- **Remote Control persistence** — survive idle, sleep, app restart, and update relaunches; restore automatically on reconnect. Multiple enhancement requests ([#110598](https://github.com/anthropics/claude-code/issues/110598), [#116395](https://github.com/anthropics/claude-code/issues/116395)) plus bug reports across macOS/Windows/Linux.
- **Local-dev domain trust in browser pane** — first-class support for `127.0.0.1`-resolving domains ([#98551](https://github.com/anthropics/claude-code/issues/98551)).
- **Feature composability** — Code Mode + Remote Control in the same session ([#109847](https://github.com/anthropics/claude-code/issues/109847)).
- **Cross-device state sync** — sidebar groups, pins, and ordering synced per account ([#112743](https://github.com/anthropics/claude-code/issues/112743)).
- **In-session permission approval** — a "approve once" path that actually reaches the auto-mode classifier (implied across the permission cluster below).

## 7. Developer Pain Points

1. **Remote Control instability is the dominant frustration.** At least 10 distinct issues today across macOS, Windows, and Linux describe the same failure modes: drops on idle, drops on sleep, no restore after restart, new sessions not appearing on mobile. Cross-platform reports indicate an architectural reconnect/lifecycle problem rather than OS-specific bugs.

2. **Auto-mode classifier denials with no escape hatch.** A tightly clustered family — [#98569](https://github.com/anthropics/claude-code/issues/98569), [#96125](https://github.com/anthropics/claude-code/issues/96125), [#108905](https://github.com/anthropics/claude-code/issues/108905), [#115765](https://github.com/anthropics/claude-code/issues/115765), [#113500](https://github.com/anthropics/claude-code/issues/113500), [#111226](https://github.com/anthropics/claude-code/issues/111226), [#120525](https://github.com/anthropics/claude-code/issues/120525) — developers report that explicit in-chat authorization is ignored, labels are inconsistent, and leaving auto mode produces a prompt that recommends returning to auto mode. Net effect: no reliable path to approve a legitimate action.

3. **Resource lifecycle defects on the desktop/host.** The Windows `%TEMP%` blowup ([#113268](https://github.com/anthropics/claude-code/issues/113268)) and the Cowork VM disk-fill ([#116725](https://github.com/anthropics/claude-code/issues/116725)) point to insufficient cleanup of scratch/sandbox state — one causes 20-minute logon hangs, the other breaks all scheduled tasks.

4. **Browser tooling reliability.** Multiple reports of `get_page_text`/page tools stalling to 30–45 s timeouts on pages that render fine ([#120304](https://github.com/anthropics/claude-code/issues/120304), [#120322](https://github.com/anthropics/claude-code/issues/120322)), including a documented intermittent failure.

5. **Plugin state hygiene.** Project-scope entries in `installed_plugins.json` are never pruned when project directories are deleted ([#118653](https://github.com/anthropics/claude-code/issues/118653)) — an accumulating-state issue that will silently degrade as users create and remove projects.

---

*Sources: [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code). Issue counts reflect the top 30 of 50 updated items; no release or PR activity in the reporting window.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-27

## 1. Today's Highlights

The dominant community story remains the December 2026 usage-limit debate, where Issue #58530 has surged past 270 upvotes demanding preservation of ChatGPT High and Codex/Work access on Plus plans. Meanwhile, a cluster of newly filed safety-check false positives (#67539, #70960) and a fresh Windows connectivity regression on `gpt-6.3-astra` (#70988) signal growing friction in the cybersecurity guardrails and long-running reasoning paths. On the engineering side, a large batch of TypeScript SDK PRs from `copyberry[bot]` landed, tightening app-server lifecycle, permission, and state-preservation semantics.

## 2. Releases

- **rust-v0.181.0-alpha.23** — Routine alpha release on the `rust-v0.181.0` line; no detailed changelog published. [Release](https://github.com/openai/codex/releases)

## 3. Hot Issues

1. **[#58530](https://github.com/openai/codex/issues/58530) — Preserve ChatGPT High & Codex/Work on Plus (272 👍, 272 comments)** — The single most-upvoted open thread. Plus subscribers argue that December 2026 limit changes erode the value proposition of their tier; the volume of engagement makes this the de facto reference thread for rate-limit policy.
2. **[#67539](https://github.com/openai/codex/issues/67539) — Massive false-positive cybersecurity flags (25 comments)** — Pro 100 users on ArchLinux report legitimate work being blocked by safety classifiers. High comment velocity suggests the false-positive rate is systemic, not isolated.
3. **[#42587](https://github.com/openai/codex/issues/42587) — Context-aware suggested next prompts (23 comments, 25 👍)** — A long-running enhancement asking Codex to propose the logical next user prompt after a turn. Sustained interest indicates appetite for more agentic composer UX.
4. **[#67707](https://github.com/openai/codex/issues/67707) — Restore legacy Goal mode (15 comments, 17 👍)** — A regression report against PRs #67314/#67315. Users on non-Persistent-capable models are being forced into model switches, which is a meaningful workflow break.
5. **[#68046](https://github.com/openai/codex/issues/68046) — Fixed weekly quota reset schedule (7 comments)** — Paying customers want deterministic reset windows instead of unpredictable resets. Pairs with #58530 as part of the broader rate-limit dissatisfaction theme.
6. **[#60521](https://github.com/openai/codex/issues/60521) — Windows Chrome 157 password/cookie import failure (8 comments)** — "Unsupported Chrome key data" blocks password-manager and browser-context imports on the Windows MSIX build. Notable because it breaks a cross-app integration users rely on.
7. **[#69463](https://github.com/openai/codex/issues/69463) — Android cloud executor startup failures (5 comments)** — Managed environments fail on three consecutive startups, blocking personal skill updates. Highlights mobile/cloud parity gaps.
8. **[#70943](https://github.com/openai/codex/issues/70943) — SkyNet Transparency: expose Leader ↔ subagent activity (5 comments)** — Requests a durable, readable view of subagent orchestration. Directly relevant to anyone debugging multi-agent Codex runs.
9. **[#70988](https://github.com/openai/codex/issues/70988) — Windows os error 10054 on gpt-6.3-astra ultra reasoning (1 comment)** — Fresh regression: long reasoning turns on the newest model drop the connection, but `gpt-6.2-sol` works. Early signal worth watching.
10. **[#70969](https://github.com/openai/codex/issues/70969) — Agents using visualization writable roots as dev workspaces (68 GiB, 72 worktrees)** — A striking sandbox-hygiene bug where agents treat visualization writable roots as full dev environments, leaving dozens of stale Git worktrees.

## 4. Key PR Progress

A large cluster of TypeScript SDK fixes from `copyberry[bot]` merged today — these collectively harden the SDK's lifecycle, auth, and permission model.

1. **[#70984](https://github.com/openai/codex/pull/70984) — Keep command sessions alive across SDK turns** — Stops `codex app-server` from being torn down after each turn, so long-running commands survive conversation resumes.
2. **[#70987](https://github.com/openai/codex/pull/70987) — Preserve App Server tool state across turns** — Keeps Code Mode cells, MCP state, and subagents alive across interrupted tool calls and retries.
3. **[#70986](https://github.com/openai/codex/pull/70986) — Preserve matching API keys for SDK helpers/MCP servers** — Prevents breaking provider auth when `CODEX_API_KEY` is unset for the CLI.
4. **[#70980](https://github.com/openai/codex/pull/70980) — Guard workspace logins against inherited API keys** — Stops an inherited env key from silently overriding a saved workspace login and its policies.
5. **[#70979](https://github.com/openai/codex/pull/70979) — Preserve SDK permissions across symlinks and thread resumes** — Fixes a subtle symlink-relative grant bug that could over-grant `../sibling` writes.
6. **[#70978](https://github.com/openai/codex/pull/70978) — Expose typed turn notifications** — Adds live command output, terminal interactions, and `willRetry` details to SDK events.
7. **[#70977](https://github.com/openai/codex/pull/70977) — Preserve final answers and streamed item state** — Fixes commentary being returned as `finalResponse` and duplicated answer emissions.
8. **[#70985](https://github.com/openai/codex/pull/70985) — Launch TS SDK app server from caller's directory** — Avoids trust/writable-root misresolution when relative launcher paths are involved.
9. **[#70989](https://github.com/openai/codex/pull/70989) — Reveal TUI sidebar folder in file manager** — Small UX win: `f` or folder-footer click reveals the current folder; configurable via `list.reveal_in_file_manager`.
10. **[#31045](https://github.com/openai/codex/pull/31045) — Defer MCP auth discovery until startup failure** — Addresses a Windows Desktop timeout caused by optional HTTP MCP servers blocking thread creation.

## 5. Hot Discussions

**Ideas**
- **[#69161](https://github.com/openai/codex/discussions/69161) — Hardening ideas: cross-tool config protection & content-hashed project trust** — Proposes content-hashing `.codex/config.toml` for project trust, complementing existing `PROTECTED_METADATA_PATH_NAMES` work.
- **[#70997](https://github.com/openai/codex/discussions/70997) — Improving long-term project knowledge and user control** — Cross-platform user asking for persistent project memory and better control over shared `AGENTS.md` files.

**Q&A**
- **[#66591](https://github.com/openai/codex/discussions/66591) — Building a reliable autonomous engineering team with Claude Code + Codex (40 comments)** — The most active discussion thread; explores orchestrating two coding agents as a coordinated team.
- **[#69040](https://github.com/openai/codex/discussions/69040) — How can multiple Codex sessions communicate?** — Requests an inter-session messaging primitive analogous to Claude Code's.
- **[#70336](https://github.com/openai/codex/discussions/70336) — Autonomous six-way handoffs with ChatGPT and a Dot** — Asks whether Codex App Server can coordinate a desktop chat, a Dot, and Codex across all directed paths.
- **[#70898](https://github.com/openai/codex/discussions/70898) — Signature verification for Codex CLI 0.180.0 Sigstore bundles** — Supply-chain security question; support deferred the user to this repo.
- **[#70789](https://github.com/openai/codex/discussions/70789) — Linux Desktop: scroll freezes & `:codex-annotation` truncation** — Ubuntu/GNOME Wayland users reporting daily UX breakage.

**Show and tell**
- **[#70106](https://github.com/openai/codex/discussions/70106) — Collie: self-hosted web UI for 24/7 Codex sessions** — Open-source phone-managed orchestrator for home-server Codex runs.
- **[#70871](https://github.com/openai/codex/discussions/70871) — .tandem: side-by-side sessions with one approval queue** — Solves "which session is waiting on me?" with a unified queue.
- **[#70940](https://github.com/openai/codex/discussions/70940) — Codex Ultracode: parallel, independently verified agents** — MIT-licensed CI-tested framework for running verified parallel agents inside Codex.
- **[#70924](https://github.com/openai/codex/discussions/70924) — Reproducible public MCP contract test** — Read-only MCP endpoint for discovering skills and starters; useful reference implementation.
- **[#70885](https://github.com/openai/codex/discussions/70885) — ZARAM AgentRescue: recovery for interrupted Codex/Claude Code projects** — Addresses cross-agent handoff and unfinished-work recovery.

## 6. Feature Request Trends

- **Rate-limit & subscription clarity** (#58530, #68046, #70965): Deterministic reset schedules, preserved High/Codex access on Plus, and transparent quota transitions after plan changes.
- **Agent orchestration & multi-session coordination** (#69040, #70336, #70943, #70940): Inter-session messaging, Leader↔subagent visibility, and verified parallel agents.
- **Context persistence across sessions** (#70997, #42587, #70206, #70897): Project memory, decision continuity, and context-aware prompt suggestions.
- **TUI/CLI ergonomics** (#42587, #67707, #70989): Suggested next prompts, legacy Goal mode, and file-manager reveal.
- **Mobile/desktop parity** (#54661, #69463): Synced sidebar organization, reliable mobile cloud executors.

## 7. Developer Pain Points

- **Cybersecurity false positives** (#67539, #70960): Legitimate development workflows are being flagged at scale, with Pro users filing duplicate reports — a clear signal that classifier tuning is needed.
- **Rate-limit unpredictability** (#58530, #68046, #70965): The top-voted theme by a wide margin; weekly resets and plan-transition allowance reductions are the specific grievances.
- **Sandbox/permission semantics** (#65393, #70969, #70979, #69484): "Full access" not actually granting full access, agents polluting writable roots, TPM authorization failures on Fedora — permissions remain a recurring reliability surface.
- **Windows connectivity & OS errors** (#70988, #60521, #50476): `os error 10054` on long reasoning turns, Chrome import failures, and window-state bugs cluster on the Windows desktop build.
- **Cross-agent handoff friction** (#70206, #70885, #70897): Switching between Codex and Claude Code, or starting a fresh Codex session, loses decisions and failed-fix history — driving multiple community tool releases.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-27

## 1. Today's Highlights

No new releases landed in the last 24 hours, but activity remains heavily concentrated on the **subagent/agent reliability workstream**. Two `priority/p1` items stand out: a subagent that falsely reports `GOAL` success after hitting `MAX_TURNS` (#22323), and a session data-loss bug being patched in PR #31074. Security-adjacent hardening also continues, with PRs targeting `GIT_*` env-var injection (#31070) and command-safety allowlist tightening (#30926).

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#22323 — Subagent reports GOAL success despite MAX_TURNS interruption** ([link](https://github.com/google-gemini/gemini-cli/issues/22323)) — `priority/p1`. A `codebase_investigator` subagent returns `status: "success"` / `Termination Reason: "GOAL"` even when it hit the turn cap before analyzing anything. This silently hides failures from orchestrators and evals; 14 comments indicate active triage.

2. **#19873 — Zero-dependency OS sandboxing + post-execution intent routing** ([link](https://github.com/google-gemini/gemini-cli/issues/19873)) — `priority/p2`. Proposes leaning into Gemini 3's native bash affinity (`grep`, `sed`, `awk`) while keeping execution safe. A large, opinionated design item with 9 comments.

3. **#22232 — browser_agent session takeover & lock recovery** ([link](https://github.com/google-gemini/gemini-cli/issues/22232)) — `priority/p3`. The `BrowserManager.ts` fail-fast strategy on locked profiles blocks persistent-session workflows; request for automatic takeover/orphan recovery.

4. **#22745 — EPIC: AST-aware file reads, search, and mapping** ([link](https://github.com/google-gemini/gemini-cli/issues/22745)) — `priority/p2`. Tracks whether AST-aware tooling can cut wasted turns from misaligned reads and reduce token noise. Likely the most strategically important efficiency bet in the tracker.

5. **#21968 — Gemini does not use skills and sub-agents enough** ([link](https://github.com/google-gemini/gemini-cli/issues/21968)) — `priority/p2`. Anecdotal but widely felt: the model ignores custom skills (e.g. `gradle`, `git`) unless explicitly instructed. Directly undermines the subagent feature investment.

6. **#21983 — browser subagent fails on Wayland** ([link](https://github.com/google-gemini/gemini-cli/issues/21983)) — `priority/p1`. Subagent reports `GOAL` termination yet fails in Wayland environments; platform compatibility blocker for Linux desktop users.

7. **#23571 — Model creates tmp scripts in random spots** ([link](https://github.com/google-gemini/gemini-cli/issues/23571)) — `priority/p2`. Shell-only exclusion leads to scattered edit scripts that pollute the working tree before commits; a recurring cleanliness/UX complaint.

8. **#22672 — Agent should stop/discourage destructive behavior** ([link](https://github.com/google-gemini/gemini-cli/issues/22672)) — `priority/p2`. Cases of `git reset`/`--force` and risky DB modifications where safer paths exist. Safety guardrails are becoming a first-class concern.

9. **#24246 — 400 error with >128 tools** ([link](https://github.com/google-gemini/gemini-cli/issues/24246)) — `priority/p2`. Tool explosion causes hard API failures; the agent needs smarter scoping of enabled tools.

10. **#22186 — `get-shit-done` output hook causes crash** ([link](https://github.com/google-gemini/gemini-cli/issues/22186)) — `priority/p1`. Reproducible crash near the end of hook output; a sharp edge for users relying on output hooks in CI-like flows.

## 4. Key PR Progress

1. **#31078 — Allow subagents to invoke subagents with bounded depth** ([link](https://github.com/google-gemini/gemini-cli/pull/31078)) — Opt-in recursion via `tools` frontmatter, preserving policy engine and deadline boundaries. A major architectural step for agent composition.

2. **#31074 — Protect retained sessions from short-ID suffix expansion during cleanup** ([link](https://github.com/google-gemini/gemini-cli/pull/31074)) — `priority/p1`. Fixes permanent deletion of valid sessions when a corrupted file shares the same 8-char `shortId`. Data-loss fix worth prioritizing.

3. **#31070 — Strip execution-affecting `GIT_*` env vars in internal git and workspace `.env`** ([link](https://github.com/google-gemini/gemini-cli/pull/31070)) — `priority/p1`, `area/security`. Blocks injection vectors like `GIT_SSH_COMMAND` and `GIT_EXEC_PATH`. Hardening against supply-chain-style abuse.

4. **#31073 — Intersect BeforeToolSelection allowlists and halt sequential hooks on block** ([link](https://github.com/google-gemini/gemini-cli/pull/31073)) — Prevents one hook from widening another's restrictions; important for composable policy enforcement.

5. **#30926 — Harden `uniq`/ripgrep option checks in commandSafety** ([link](https://github.com/google-gemini/gemini-cli/pull/30926)) — Replaces broad allowlisting with `isUniqCommandSafe`/`isUniqCommandDangerous`, rejecting output operands and workspace-escaping paths.

6. **#31069 — `--prompt-interactive-fd` for launcher-supplied initial prompt** ([link](https://github.com/google-gemini/gemini-cli/pull/31069)) — Enables IDEs and wrappers to pass the first user turn via fd ≥ 3 while keeping stdin on the TTY. Useful for embedded/terminal-integration use cases.

7. **#30786 — Preserve oversized single-line background output** ([link](https://github.com/google-gemini/gemini-cli/pull/30786)) — Fixes `read_background_output` returning an empty payload when the log is a single oversized line.

8. **#31068 — BOM-encoded `GEMINI.md` support** ([link](https://github.com/google-gemini/gemini-cli/pull/31068)) — Uses `readFileWithEncoding` for UTF-16/32 LE/BE and UTF-8 BOM memory files; improves Windows/editor interop.

9. **#31008 — Correctly read denied paths with spaces and non-ASCII letters** ([link](https://github.com/google-gemini/gemini-cli/pull/31008)) — Sandbox denial messages were over-requesting access (often the home dir) due to truncated path parsing.

10. **#30961 — Show checkpoint names in ACP `/restore` list** ([link](https://github.com/google-gemini/gemini-cli/pull/30961)) — Fixes undifferentiated `Unknown` entries dated 1970; small but meaningful UX repair.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Subagent depth and composition**: recursion (#31078), parallel/shared memory (#18287), backgrounding via Ctrl+B (#22741), and subagent evals (#22601) — the community wants subagents treated as a first-class runtime, not a flat helper.
- **AST-aware tooling**: #22745, #22746, #22747 form a coordinated push toward syntax-aware read/search/mapping to reduce token waste and misaligned turns.
- **Token-frugal context**: #19561's "Tactful Extraction" hierarchy and persistent file-based task tracking (#18836, #21000) target context rot.
- **Safety and persistence**: destructive-command discouragement (#22672), workspace-scoped policy (#18397), and persistent task state reflect a shift from "agent does more" to "agent does more *safely*."
- **Observability**: `/chat share` for subagent trajectories (#22598) and self-awareness of CLI flags/hotkeys (#21432).

## 7. Developer Pain Points

- **Misleading success signals**: subagents reporting `GOAL`/`success` after hitting limits (#22323, #21983) erode trust in evals and orchestration.
- **Subagent under-utilization**: skills and subagents sit unused unless explicitly invoked (#21968), blunting a flagship feature.
- **Workspace pollution**: stray temp scripts (#23571) and forced git operations (#22672) create cleanup and safety burdens.
- **Scale limits**: tool-count 400 errors (#24246) and interactive-prompt hangs (#22465) indicate brittleness under real-world configurations.
- **Platform gaps**: Wayland (#21983) and Cloud Shell lab accounts (#18062) remain environment-specific blockers.
- **Session integrity**: cleanup bugs (#31074, #30920) that can delete valid work are the highest-severity trust issue in the tracker.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-27

## 1. Today's Highlights

Release activity continues at a steady clip with the prerelease tag **v1.0.130-12**, though it ships only incremental fixes. The issue tracker remains the real story: **13 issues updated in the last 24 hours**, dominated by platform-specific breakage on macOS (Intel), enterprise Windows (WDAC/AppLocker), and WSL remote sessions. Notably, several long-standing bugs (#5735, #5679, #5427) were closed, while a wave of new triage items arrived on 2026-12-26.

---

## 2. Releases

**v1.0.130-12** (prerelease channel)
- "Fixes and changes" — no detailed changelog provided.
- Link: https://github.com/github/copilot-cli/releases

No other releases in the last 24h.

---

## 3. Hot Issues

1. **[#5782](https://github.com/github/copilot-cli/issues/5782) — Intel Mac binary fails to launch (OPEN, 4 comments)**  
   `dyld: failed to set up thread local variables... unsupported thread-local, larger than 4GB` on a 2019 Intel MacBook Pro after updating to 1.0.128. This effectively locks older Intel hardware out of recent builds — a serious regression for Apple users still on x86_64.

2. **[#4363](https://github.com/github/copilot-cli/issues/4363) — Session cost / AI-credit usage in `--acp` (OPEN, 👍4)**  
   High-upvote request to expose cost fields alongside existing token/context data in ACP session updates. Directly relevant to teams tracking Copilot spend per session.

3. **[#5427](https://github.com/github/copilot-cli/issues/5427) — Concise transcript groups render full command text (CLOSED, 👍4)**  
   The collapsed "N commands" grouping was supposed to be one line; instead it dumps untruncated command text. Closed — good news for terminal-rendering quality.

4. **[#5856](https://github.com/github/copilot-cli/issues/5856) — Startup hangs on unreachable trusted folder (Windows) (OPEN)**  
   A NAS-mapped `trustedFolders` path in `config.json` causes startup to hang when the share is offline — even with `COPILOT_OFFLINE=true`. Enterprise-unfriendly; affects roaming/laptop workflows.

5. **[#5735](https://github.com/github/copilot-cli/issues/5735) — Resumed sessions stuck on HTTP 400 after replay (CLOSED)**  
   Responses WebSocket replay strips a required `program` item ID, causing `InputItemConnectionMismatch` and 400s on resume. Closed — a meaningful stability win for long-running sessions.

6. **[#5679](https://github.com/github/copilot-cli/issues/5679) — WDAC/AppLocker ConstrainedLanguage breaks PowerShell wrapper (CLOSED, 👍2)**  
   On enterprise-managed Windows, the hardcoded runtime forces `exitCode=1` on every successful command and aborts when `initScripts` are present. Closing this unblocks a large regulated-environment audience.

7. **[#5859](https://github.com/github/copilot-cli/issues/5859) — `/diff`: open current file in external editor (OPEN)**  
   Workflow friction: users must exit `/diff`, edit, then re-run and hunt for the hunk. A small but high-value ergonomics request.

8. **[#5855](https://github.com/github/copilot-cli/issues/5855) — Allow disabling/remapping Ctrl+L (OPEN)**  
   Accidental screen clears wipe context mid-review. No setting exists as of 1.0.129 — a trivial-to-implement quality-of-life fix.

9. **[#5854](https://github.com/github/copilot-cli/issues/5854) — WSL remote session stuck on "Thinking"/"Background" (Windows) (OPEN)**  
   State machine doesn't clear after turn completion; only a window refresh fixes it. Frustrating for WSL-heavy Windows developers.

10. **[#5853](https://github.com/github/copilot-cli/issues/5853) — Session non-resumable after `toolOutputPersistenceFailed` (os error 5) (OPEN)**  
    Intermittent Windows access-denied errors during tool-output persistence render sessions unrecoverable. Compounds with #5854/#5856 into a Windows reliability cluster.

*Also noteworthy:* [#5858](https://github.com/github/copilot-cli/issues/5858) (MCP startup failure with Shared writer storage I/O), [#5861](https://github.com/github/copilot-cli/issues/5861) (assigned issues missing from Issues tab).

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (0 items). Nothing to report.

---

## 5. Hot Discussions

No discussion data was provided for this period. Section omitted.

---

## 6. Feature Request Trends

Distilled from the current issue set:

- **Cost & quota observability** — Expose session cost / AI-credit usage in `--acp` (#4363) so teams can meter usage programmatically.
- **Editor integration & review ergonomics** — `/diff` external-editor handoff (#5859) and configurable keybindings (#5855) point to a demand for smoother interactive review loops.
- **Configuration robustness** — Offline-safe `trustedFolders` handling (#5856) and offline mode that actually works.
- **Enterprise-managed environment parity** — WDAC/AppLocker PowerShell support (#5679) shows demand for first-class support on hardened Windows fleets.
- **Cross-platform session lifecycle** — Reliable resume/state-clearing across WSL, Windows, and remote hosts (#5853, #5854).
- **MCP reliability** — Startup diagnostics for MCP server failures (#5858).

---

## 7. Developer Pain Points

- **Windows reliability cluster.** Four of the top issues (#5853, #5854, #5856, plus closed #5679) are Windows-specific: hangs, stuck state, access-denied persistence failures, and enterprise-policy incompatibility. This is the dominant theme of the week.
- **Intel Mac regression.** #5782 is a hard blocker — the binary simply won't start on x86_64 hardware. Needs urgent triage.
- **Silent/hanging failures with poor diagnostics.** Unreachable paths, MCP startup failures, and ACP session errors all lack actionable error output, forcing users to dig through logs.
- **Offline/roaming scenarios are undersupported.** NAS paths and offline mode interact badly (#5856), breaking laptop workflows.
- **Session resumability and state hygiene.** Even with #5735 closed, remaining issues show state machines that don't reconcile with actual completion events.
- **Cost transparency.** #4363's 4 upvotes (and six weeks open) reflect a persistent gap for teams billing Copilot usage.

---

*Source: github.com/github/copilot-cli — data window 2026-12-26 → 2026-12-27.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-27

## 1. Today's Highlights

Today's activity is dominated by **v2 CLI regressions and ergonomics friction**: multiple long-standing flags (`-m`, `--refresh`) that worked in v1 are now rejected on the root command, and the `models` subcommand has dropped documented options. Meanwhile, a burst of automated fix PRs from `opencodejr[bot]` and community contributors landed for stats formatting, GMT/UTC automation parsing, Anthropic stream keep-alive, and Code Mode schema rendering. The free-tier main thread (#59387) continues to accumulate hundreds of comments, cementing it as the single largest community pain point.

## 2. Releases

**`cli-rs-v0.1.0-preview.10` — `opencode-native` 0.1.0-preview.10**

A new Rust-based terminal client for OpenCode is now available in preview. Key facts:
- Mimics the look and behavior of the existing `opencode` TUI.
- Uses the **same server**, which is bundled with the download.
- Tested on **Linux x64**, with the full test suite run on **Linux and Windows in CI**.
- macOS and Windows support caveats are noted (release notes truncated).

This signals an ongoing push toward a native, lower-overhead client alongside the TypeScript TUI. Developers on Linux can trial it immediately; macOS/Windows users should treat this as experimental.

## 3. Hot Issues

1. **#59387 — [zen] Free tier issues: read this first** ([link](https://github.com/anomalyco/opencode/issues/59387))
   531 comments, 38 👍. The canonical free-tier megathread: non-resetting daily limits, "Free usage exceeded" errors, and Desktop tier gating. The volume alone signals systemic billing/entitlement confusion.

2. **#76221 — [CLOSED] "Upstream response was not valid JSON" during model request** ([link](https://github.com/anomalyco/opencode/issues/76221))
   Windows + provider bug where a non-JSON upstream response kills the session with `Failed to drain Session`, and the log omits HTTP status/body — making root-causing impossible. Closed with 16 comments.

3. **#9922 — Windows/Ubuntu: impossible to paste API key after /connect** ([link](https://github.com/anomalyco/opencode/issues/9922))
   Ctrl+V, Ctrl+Shift+V, and right-click all fail with no hints. Long-lived onboarding blocker (opened January, still updated in December), 4 👍.

4. **#66110 — v2: new sessions occasionally default to `opencode/big-pickle`** ([link](https://github.com/anomalyco/opencode/issues/66110))
   Configured model is ignored while `small_model` is still honored — a config-consistency bug that undermines trust in v2 session setup. Reproduced, 5 👍.

5. **#53682 — `opencode models --refresh` no longer recognized** ([link](https://github.com/anomalyco/opencode/issues/53682))
   Documented flags (`--refresh`, `--verbose`) removed from the v2 `models` command without doc updates. 11 👍 — the highest-validated CLI regression in this batch.

6. **#56218 — `opencode -m provider/model` rejected on root command** ([link](https://github.com/anomalyco/opencode/issues/56218))
   v1 allowed `-m` at root; v2 requires it only on subcommands. Breaks muscle memory and scripts. 8 👍.

7. **#52297 — [FEATURE] Inter-session communication and agent aliases** ([link](https://github.com/anomalyco/opencode/issues/52297))
   Request to let sessions talk to each other and address agents by alias — foundational for multi-agent workflows. 7 👍.

8. **#76406 — "edit" tool brittle, models escape to Python/sed** ([link](https://github.com/anomalyco/opencode/issues/76406))
   On Qwen/Inkling/Glimmer, models burn 20–30% of time on failed edits then improvise shells. A direct hit to agent reliability, closed same day.

9. **#76431 — Interrupted session keeps retrying in-flight LLM request** ([link](https://github.com/anomalyco/opencode/issues/76431))
   `opencode-cli serve` marks sessions `interrupted` but orphaned retries continue against local OpenAI-compatible providers — a resource-leak class bug on macOS.

10. **#76138 — Service watchdog kills stalled-but-alive server after 3×2s timeouts** ([link](https://github.com/anomalyco/opencode/issues/76138))
    Desktop's health check is aggressive: ~6s of `/api/info` timeouts discards PTY handoff and silently resumes sessions unbounded, with no persisted log on Windows. Reliability concern for long-running sessions.

## 4. Key PR Progress

1. **#75350 — feat: built-in `llmman` provider with local model search and pull** ([link](https://github.com/anomalyco/opencode/pulls/75350))
   Adds a local provider plus `/pull-model` in TUI and Settings > Models in Desktop. Big step toward first-class local model management.

2. **#76342 — ai: keep DeepSeek system updates on the user-role wrapper** ([link](https://github.com/anomalyco/opencode/pulls/76342))
   Avoids mid-conversation `role: "system"` messages that re-key DeepSeek's prompt cache — a direct cost/latency win.

3. **#76494 — feat(ai-rs): enable HTTP/2 negotiation on default reqwest transport** ([link](https://github.com/anomalyco/opencode/pulls/76494))
   TLS ALPN with HTTP/1.1 fallback on the Rust AI transport. Foundation for better multiplexing and throughput.

4. **#76489 / #76491 — revert ending Anthropic streams at `message_stop`** ([link](https://github.com/anomalyco/opencode/pulls/76489))
   Reverts #75889, which broke HTTP/1.1 keep-alive by terminating streams early. Fast turnaround (issue #76488 closed same day).

5. **#76449 — fix(ai): close overlapping Anthropic Messages fragments in order** ([link](https://github.com/anomalyco/opencode/pulls/76449))
   Handles Gemini signature-only thinking blocks opening before summaries close — improves gateway compatibility.

6. **#76493 / #76484 — fix(cli): choose stats unit after rounding** ([link](https://github.com/anomalyco/opencode/pulls/76493))
   Fixes `1000k`/`1000m` display glitches in `opencode stats`. Two competing fixes for issue #76483.

7. **#76490 / #76482 — fix(core): parse GMT/UTC automation times as instants** ([link](https://github.com/anomalyco/opencode/pulls/76490))
   Correctly schedules automations ending in `GMT` (e.g., `Date.prototype.toUTCString()` format) regardless of `tz`.

8. **#76487 / #76480 — fix(codemode): keep properties beside required-only `anyOf`/`oneOf`** ([link](https://github.com/anomalyco/opencode/pulls/76487))
   Tools were showing as `tools.find(unknown)` in Code Mode; models now see parameter names and types.

9. **#71583 — fix: mask credential values in credential list responses** ([link](https://github.com/anomalyco/opencode/pulls/71583))
   `GET /api/credential` was returning API keys and OAuth tokens in plaintext. Security-relevant.

10. **#66581 — feat(i18n): add Galician (gl) translation for V2** ([link](https://github.com/anomalyco/opencode/pulls/66581))
    Complete Galician localization; revives a translation stalled by the stale-PR cleanup bot.

## 5. Hot Discussions

No Discussion data was provided for this digest; this section is omitted.

## 6. Feature Request Trends

Distilled from today's Issues and PRs, the most-requested directions are:

- **Multi-agent orchestration**: inter-session communication and agent aliases (#52297) point to demand for composing sessions rather than isolated chats.
- **Provider configurability**: opt-in Fast Search for Perplexity (#76457), NVIDIA BYOK image-model enablement (#76486), and the `llmman` provider PR (#75350) all target finer control over inference.
- **TUI/Desktop ergonomics**: Mini slash commands mirroring Ctrl+P actions (#76476), stable session tabs (Windows #69694), unified Recent/Projects lists (#76217).
- **Observability & data export**: machine-readable token usage with turn boundaries for CI/cost dashboards (#60278), plus an explicit free-tier usage indicator in Desktop (#76405).
- **Editor/agent state sync**: "diff-remember" for files changed on disk between turns (#76393), and config commands that don't overwrite the session's selected model (#63510).

## 7. Developer Pain Points

- **v1 → v2 CLI regressions**: `-m` at root (#56218), `--refresh`/`--verbose` on `models` (#53682) — documented behavior disappearing with no deprecation path. Highest 👍 concentration.
- **Onboarding friction**: pasting API keys after `/connect` fails via every common method on Windows and Ubuntu (#9922); free-tier limits that don't reset and lack status visibility (#59387, #76405).
- **Provider/stream reliability**: invalid-JSON upstream responses with no diagnosable logs (#76221), Anthropic keep-alive regressions (#76488), and orphaned retries on interruption (#76431).
- **Agent tooling brittleness**: the `edit` tool pushing models toward Python/sed (#76406), malformed media parts permanently bricking a session (#66522), and Code Mode hiding tool schemas (#76479).
- **Desktop/service instability**: an overly aggressive watchdog replacing live servers (#76138), Rune tool visibility changing on remote reconnect (#75863), and duplicate state across loopback/tunnel connections (#76217).
- **Platform-specific traps**: WSL default port inside the Windows reserved range (#62532), Nix builds failing on stale `cargoGit` hashes (#72368), and untranslated long messages on macOS 2.6.7 (#76454).

---
*Data snapshot: anomalies observed on 2026-12-27, all times UTC. Links reference the `anomalyco/opencode` repository.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-27

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity remains heavy: the Windows usage mega-thread (#7547) crossed 106 comments, and a fresh security-adjacent bug (#13736) reported Pi silently auto-connecting from an ambient `OPENROUTER_API_KEY` and leaking it to the model via bash tool output. A large batch of Pi Roam iPadOS and plugin-API issues were filed and quickly closed, suggesting maintainers are triaging aggressively.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#7547](https://github.com/earendil-works/pi/issues/7547) — How do you use Pi on Windows? (OPEN, 106 comments)** — The longest-running active thread. Windows users have too many viable run paths (native, WSL, terminals), making it unclear where core effort should go versus what gets delegated to extensions. High community engagement signals Windows is an underserved but large audience.

2. **[#13736](https://github.com/earendil-works/pi/issues/13736) — Pi silently auto-connects from ambient `OPENROUTER_API_KEY` and leaks key via bash output (CLOSED, bug)** — Serious security-relevant behavior: Pi picked up an env var with no configured login, then the model ran `env` and surfaced the key in tool output. Even though closed, this is the most consequential issue of the day and likely to shape secret-handling defaults.

3. **[#3200](https://github.com/earendil-works/pi/issues/3200) — Support video/audio content in `prompt` command (OPEN, 19 comments, 13 👍)** — The highest-upvoted open issue shown. Extending the `prompt` RPC to forward video/audio alongside images unlocks multimodal models (Gemma 4, GPT-4o) for RPC-driven workflows.

4. **[#10605](https://github.com/earendil-works/pi/issues/10605) — ChatGPT/OpenAI OAuth 403 "not eligible for subscription sharing" (OPEN, 15 comments)** — A persistent auth blocker for ChatGPT Plus subscribers. High comment count reflects many users hitting the same wall; a real onboarding friction point.

5. **[#13485](https://github.com/earendil-works/pi/issues/13485) — Roam `mcp.json`: support headers and fixed OAuth client (OPEN, 7 comments)** — Declarative MCP server management parity between Pi CLI and Pi Roam. Matters for teams managing servers behind token gateways.

6. **[#10022](https://github.com/earendil-works/pi/issues/10022) — OpenRouter compaction/summary requests drop `x-session-id` when `cacheRetention` is none (OPEN)** — Subtle but impactful: compaction calls lose session attribution and sticky routing in OpenRouter logs/analytics. Affects observability and caching behavior.

7. **[#12466](https://github.com/earendil-works/pi/issues/12466) — ChatGPT sign-in lists unsupported models and wrong context windows (OPEN)** — 36 of 47 listed models fail on first request under ChatGPT OAuth. Catalog/entitlement mismatch misleads users.

8. **[#12779](https://github.com/earendil-works/pi/issues/12779) — Pi-Durable misleading error when auth missing (OPEN, durable)** — Reports "Provider is not configured: radius" when the real cause is a missing API key. Classic DX papercut that wastes debugging time.

9. **[#13713](https://github.com/earendil-works/pi/issues/13713) — [RFC] Pi Roam Redesign (CLOSED)** — Community-contributed CSS redesign experiment. Signals appetite for UI refresh; worth watching whether it feeds into a roadmap item.

10. **[#13711](https://github.com/earendil-works/pi/issues/13711) — Pi Roam: Enter doesn't send on iPad with hardware keyboard (CLOSED, bug)** — Tablet/keyboard users are a growing segment; quick close suggests a fast fix path.

## 4. Key PR Progress

Only three PRs were updated in the window, all closed:

1. **[#13703](https://github.com/earendil-works/pi/pull/13703) — fix(extensions): continue `emitUserBash` handlers after `{ operations }` override** — Fixes handler chaining so later `user_bash` handlers can still inspect and block commands. Important for extension authors relying on interception.

2. **[#13390](https://github.com/earendil-works/pi/pull/13390) — fix(pi-roam): unanswered history traversal no longer blocks sheets and links** — Fixes top-bar unresponsiveness (☰, account, Chat+ tabs) on iPhone Safari when a history traversal hangs. A real mobile usability fix.

3. **[#12969](https://github.com/earendil-works/pi/pull/12969) — feat(coding-agent): name the model in the system prompt** — Injects a `<model>` section so the agent knows which model/provider it's running under. Useful for model-aware behavior and debugging.

> Note: With only 3 PRs in the window, this section is thin — a low merge-velocity day rather than a reflection of backlog.

## 5. Hot Discussions

**Q&A**
- **[#13718](https://github.com/earendil-works/pi/discussions/13718) — Pi Roam plugin API: isolated one-shot agent without routing through the main agent?** — A developer wants untrusted external messages handled by a fresh, tool-less agent rather than the tool-enabled main agent. Directly relevant to anyone building secure server-side plugins and a likely driver of future sandboxing APIs.

*(Only one discussion was active; no Ideas or Show-and-tell items in this window.)*

## 6. Feature Request Trends

- **Multimodal input expansion** — Beyond images: video/audio in `prompt` RPC (#3200).
- **Pi Roam personalization & multi-tenancy** — Independent personal spaces, per-user privacy, everyday chat features (#13725); handwriting pad for iPad composer (#13724).
- **Plugin extensibility** — Plugin-contributed actions in tab menus (#13728); isolated one-shot agent plugin API (#13718).
- **Declarative config parity** — Roam `mcp.json` matching CLI capabilities: headers, `!command` values, fixed OAuth client (#13485).
- **Catalog correctness** — Add API-key-visible models not in catalog (#13733); stop listing unsupported models (#12466, #13706).
- **Platform parity** — Windows support strategy (#7547); iPad keyboard/touch fixes (#13711, #13545).

## 7. Developer Pain Points

- **Ambient credential leakage** — #13736 shows env-var auto-connection plus key exposure via bash output; a trust and secrets-handling concern.
- **OAuth/entitlement friction** — Repeated 403s (#10605, #13722) and catalog/entitlement mismatches (#12466) make sign-in unreliable across OpenAI and OpenRouter.
- **Misleading error messages** — #12779 (auth vs. provider config) wastes debugging cycles.
- **Observability gaps** — #10022 (dropped `x-session-id`) breaks session tracking and routing in OpenRouter.
- **Windows ambiguity** — #7547 reflects an unresolved "too many ways to run it" problem for a huge developer base.
- **Mobile/iPad rough edges** — Touch handling (#13545), keyboard send (#13711), and top-bar unresponsiveness (#13390) cluster around tablet use.
- **Plugin hot-reload instability** — #13719 (100% CPU hang on plugin reload) and #13716 (stream routing through `streamSimple` overlay) point to extension-runtime fragility.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-27

## 1. Today's Highlights

Qwen Code shipped **v0.32.0** across the CLI, Desktop, and TypeScript SDK, headlined by a significant **serve-side Skills architecture change** that now runs Skills from installed paths to preserve relative imports, discovery, permissions, and hooks. Meanwhile, CI reliability remains the dominant community topic: a new P1 daemon bug (#22610) reports ACP children never receiving the `initialize` request on Desktop, and the daily CI-failure tracker issues continue to accumulate hundreds of comments.

## 2. Releases

**v0.32.0** (stable) — released in the last 24h across multiple artifacts:

- **Breaking:** `serve` no longer copies Skills per turn and instead runs them from installed paths, preserving relative imports and normal discovery, permissions, and hooks. ([#22323](https://github.com/QwenLM/qwen-code/pull/22323))
- **`qwen-code` CLI v0.32.0** — primary stable release.
- **`sdk-typescript-v0.1.62`** — bundles CLI 0.32.0 (built from source); note the release notes contain a stale fragment referencing 0.31.1/npm-stable, which may warrant a docs cleanup.
- **`desktop-v0.32.0`** — CI now gates SDK releases on credential-free integration tests, plus bounded session archive performance work in `serve`.
- **`v0.32.0-nightly.20261226.5f94f7f4`** — nightly with conflict-recovery classification tests for the `send_message` funnel.

## 3. Hot Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — Main CI failure tracker (314 comments). The highest-traffic issue in the repo; evidence of ongoing CI instability and bot-driven triage churn.
2. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — E2E Tests failure tracker (309 comments). Same pattern as above on the E2E suite.
3. **[#22610](https://github.com/QwenLM/qwen-code/issues/22610)** — **P1** Desktop/daemon bug: ACP child never receives `initialize`, causing session-load 504 timeouts on macOS ARM64. A regression from 0.31.1 → 0.32.0 — critical for anyone on Desktop.
4. **[#14410](https://github.com/QwenLM/qwen-code/issues/14410)** — Subagents in parallel batches silently produce no result, no error, no notification; single-agent works. Long-standing and disruptive for multi-agent workflows.
5. **[#14409](https://github.com/QwenLM/qwen-code/issues/14409)** — **P1** cross-session message resubmitted after every failed model call with no backoff — reproduced at 1,444 submissions in 90 seconds. Potentially severe for idle-session users.
6. **[#21805](https://github.com/QwenLM/qwen-code/issues/21805)** — Feature request: chunked compaction when history exceeds the compaction model's window. Addresses a real gap in `ChatCompressionService`.
7. **[#21829](https://github.com/QwenLM/qwen-code/issues/21829)** — First request after auto-compaction can go out with `max_tokens = 1` when the compaction token count floors at zero, truncating replies. Nasty edge case.
8. **[#22665](https://github.com/QwenLM/qwen-code/issues/22665)** — Deny rules added to `settings.json` mid-session are silently ignored until restart. Security-relevant UX gap (no warning surfaced).
9. **[#22580](https://github.com/QwenLM/qwen-code/issues/22580)** — **P2 Windows security:** git route errors leak part of the host path when it contains a space (`redactGitPaths` only matches backslash roots).
10. **[#22491](https://github.com/QwenLM/qwen-code/issues/22491)** — Performance proposal for sub-second cold-start TTFT in containerized `qwen serve` deployments (standby ACP binding, L1 compiled extension index, single-hop bootstrap). Notable for infrastructure-focused users.

## 4. Key PR Progress

1. **[#22612](https://github.com/QwenLM/qwen-code/pull/22612)** — `feat(serve)`: include sub-session title in completion notifications, so users can identify delegated tasks without clicking opaque hex IDs.
2. **[#22574](https://github.com/QwenLM/qwen-code/pull/22574)** — `feat(serve)`: gracefully degrade JSON-RPC `-32601` from ACP children instead of falling through to HTTP 500.
3. **[#22646](https://github.com/QwenLM/qwen-code/pull/22646)** — `feat(web-shell)`: unify Live/Send/Stop/Continue into a single composer control — cleaner turn-state UX.
4. **[#22663](https://github.com/QwenLM/qwen-code/pull/22663)** — `feat(managed-agent)`: Plan mode support in Hosted Sessions with Hooks or MCP configured.
5. **[#22541](https://github.com/QwenLM/qwen-code/pull/22541)** — `fix(core)`: preserve non-UTF-8 filenames in Git-aware Grep fallbacks — important for Linux users with raw-byte paths.
6. **[#22662](https://github.com/QwenLM/qwen-code/pull/22662)** — `feat(managed-agent)`: manual context compression after idle suspension, via Public API and WebShell.
7. **[#22594](https://github.com/QwenLM/qwen-code/pull/22594)** — `feat(cli)`: encrypted directory backup/restore for global context and Markdown memories, with opt-in session records.
8. **[#22644](https://github.com/QwenLM/qwen-code/pull/22644)** — `fix(core)`: managed Shell commands no longer block the Turn when a background process (e.g. `npm run dev &`) holds stdout.
9. **[#22648](https://github.com/QwenLM/qwen-code/pull/22648)** — `fix(serve)`: retry tool status reads (every 250 ms) after broker connection breaks, mirroring Hooks behavior.
10. **[#22659](https://github.com/QwenLM/qwen-code/pull/22659)** — `fix(serve)`: reload idle Sessions that were dropped after journal writes stopped — improves control-plane resilience.

## 5. Hot Discussions

_No discussion data was provided in the source. Section omitted._

## 6. Feature Request Trends

Distilled from Issues and PRs over the window:

- **Managed Agent / Hosted Sessions maturity** — Plan mode, manual compression, wake recovery, fault-gate coverage (FG6–FG13 carryovers, #15750, #22663, #22662). The single largest cluster of work.
- **Compaction & token management** — Chunked compaction (#21805) and max_tokens flooring bug (#21829) point to a need for a more robust `ChatCompressionService`.
- **Performance/latency** — Cold-start TTFT improvements for containerized `serve` (#22491), release-workspace test slowdowns (#21506).
- **Web Shell/Desktop UX** — Workspace dialogs, model pickers, result comparison shelves, chart/export modes (#14184, #22646, #22660, #22661, #20714).
- **Security & permissions** — Mid-session settings reload (#22665), Windows path redaction (#22580), encrypted backups (#22594).
- **Multi-agent reliability** — Silent subagent failures (#14410) and subagent notification routing (#15748).

## 7. Developer Pain Points

- **CI instability dominates the issue tracker.** The top five most-commented issues are all CI-failure trackers (#20732, #20783, #17734, #21246, #21381), with 300+ comments on the top two. The bot-managed "provisional" pattern suggests churn between push runs and reports.
- **Silent failures are the worst failure mode.** Subagent parallel batches (#14410) and mid-session permission changes (#22665) both fail *silently* — no error, no notification — which erodes trust more than loud failures would.
- **Daemon/Desktop regressions on upgrade.** #22610 shows a P1 session-load failure introduced in the 0.32.0 line, which is concerning for a stable release cycle.
- **Compaction edge cases.** Two separate reports (#21805, #21829) center on compaction misbehavior at boundary conditions — a signal that the compression path needs more fault-injection tests.
- **Platform-specific gaps.** Windows path redaction (#22580), non-UTF-8 filenames (#22541), and macOS ARM64 ACP issues (#22610) all indicate platform parity remains a recurring source of bugs.
- **Cross-session/multi-agent message handling** (#14409, #15748) repeatedly surfaces as fragile: retries without backoff, and notifications routed only to top-level agents.

---

*Generated for 2026-12-27 from github.com/QwenLM/qwen-code. Links point to the canonical QwenLM repository.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*