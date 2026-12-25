# AI CLI Tools Community Digest 2026-12-25

> Generated: 2026-12-25 01:13 UTC | Tools covered: 7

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
**Date: 2026-12-25 | Sources: GitHub community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI tooling landscape on 2026-12-25 shows a market in **consolidation around reliability, cost transparency, and agent orchestration** rather than raw capability expansion. Every major tool shipped or iterated on stability fixes — Claude Code's narrow Windows safety patch, Codex's seven-alpha stabilization run, Gemini CLI's sandbox/path-safety PRs — while feature pipelines have shifted toward making existing agents *trustworthy and observable*. A common undercurrent across communities is **eroding trust in quota accounting, model routing, and permission gating**, with users in several ecosystems alleging silent downgrades, false-positive safety blocks, and forced migrations. Meanwhile, plugin/extension surfaces and multi-agent orchestration are emerging as the primary competitive frontier, particularly for OpenCode, Pi, and Qwen Code.

---

## 2. Activity Comparison (2026-12-25)

| Tool | Issues Activity | PR Activity | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 50 updated (10 highlighted, top: 65 comments) | 0 updated | N/A (not provided) | v2.1.358 stable (Windows Bash safety) |
| **OpenAI Codex** | 10+ hot issues, multiple clusters | ~10 PRs (mostly `copyberry[bot]` reliability fixes) | ~15 (Ideas, Q&A, Show & Tell) | 7 alpha builds (rust-v0.181.0-alpha.14–.20) |
| **Gemini CLI** | 10 highlighted (P1–P3 mix) | 10 PRs (security, sandbox, context) | N/A (not provided) | No release |
| **GitHub Copilot CLI** | 16 issues active | 0 updated | N/A (not provided) | 2 pre-releases (v1.0.130-7/-8) |
| **OpenCode** | 10 highlighted (billing, v2 desktop) | 10 PRs (ai-rs parity push) | N/A (not provided) | No release |
| **Pi** | 10+ highlighted (caret/IME, plugin hooks) | 10 PRs (many closed same-cycle) | 2 (Show & Tell, Q&A) | No release |
| **Qwen Code** | 10 highlighted (CI failures, managed-agent) | 10 PRs (wenshao-dominated pipeline) | N/A (not provided) | v0.31.1 stable + SDK + Desktop + 2 nightlies |

**Notes:**
- **Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code** do not use GitHub Discussions as a primary channel in the provided dataset — marked **N/A** rather than "inactive."
- **Codex and Pi** are the only two tools with active Discussions data in this window.
- **Copilot CLI and Claude Code** reported **zero PR activity** — notable for repos of their size and a possible signal of maintainer-side gating or release-freeze posture.

---

## 3. Shared Feature Directions

The following requirements surface across **three or more tool communities**, indicating industry-level demand rather than tool-specific quirks:

| Direction | Tools | Specific Needs |
|---|---|---|
| **Usage & quota transparency** | Codex, Copilot CLI, Claude Code, Qwen Code, Pi | Taskbar/desktop usage monitors (#70637, #70512, #70496 in Codex); 1-hour Claude prompt cache TTL (#5220 Copilot); banked reset scheduling & auto-resume (Claude #116250/#119514); per-Turn usage/duration (Qwen #22348); session-level cost rollups including subagents (Pi #13639) |
| **Session continuity & recall** | Codex, Claude Code, Qwen Code, Pi, OpenCode | "Promote to chat" (#36650 Codex), searchable transcripts (#24136 Codex), scroll-position preservation (#70640 Codex, #13600/#13643 Pi), threshold-triggered handover continuation (#15545 Qwen), preserve skills after compaction (OpenCode #75804) |
| **Permission scoping & safety hardening** | Copilot CLI, Gemini CLI, Claude Code, OpenCode, Qwen Code | Per-skill/per-operation approval boundaries (Copilot #5846); non-destructive command restraint (Gemini #22672); false-positive dangerous-removal warnings (Claude #119888); redirected `cd` bypassing permission checks (OpenCode #66053); stream-JSON approval routing hangs (Qwen #22325) |
| **Plugin/extension surface parity** | Pi, Codex, Claude Code, Copilot CLI | `onPayload`/`onProviderStreamEvent` hooks in Roam (Pi #13482, #13650); plugin hooks not firing in remote sessions (Claude #83643); enterprise-managed plugin discovery (Copilot release); MCP server trust config (OpenCode #40111) |
| **Cross-platform parity** | Codex, Claude Code, Gemini CLI, Copilot CLI, OpenCode, Qwen Code | Linux computer use (Claude #103071), Wayland browser agent failures (Gemini #21983), macOS image disappearance (OpenCode #75916), Windows TUI typing/paste (Claude #120373/#120377), glibc < 2.28 failures (OpenCode #51796), Windows mouse input (Qwen #21459), non-ASCII Windows voice paths (Copilot #5841) |
| **Context/token frugality** | Codex, Gemini CLI, OpenCode, Qwen Code | AST-aware tooling EPIC (Gemini #22745), grep match caps (Gemini #29822), Crawler MCP (Codex #70441), model-agnostic context thresholds (OpenCode #75819), heap OOM in GitIgnoreParser (Qwen #12151) |
| **Agent orchestration visibility** | Codex, Gemini CLI, Qwen Code, Pi | Collapse subagent chatter (#70641 Codex), subagent trajectory visibility (#22598 Gemini), multi-agent coordination (#70336 Codex, #18287 Gemini), subagent "still running" status (Pi #13607), managed-agent Turn convergence (Qwen #22284/#22357) |
| **Enterprise/cloud auth** | Claude Code, Copilot CLI, Gemini CLI, OpenCode | Keyless OIDC cloud auth (Claude #81502, 33👍); App-token model availability (Copilot #5844); mTLS for remote MCP (OpenCode #75820); enterprise gateway CA certs (Pi #13645) |

---

## 4. Differentiation Analysis

**Claude Code** — *Enterprise-first, GitHub-centric.* Focus on Windows enterprise safety, GitLab parity demand (163👍 — highest single upvote across all digests), and OIDC keyless auth. Target: managed-dev teams inside GitHub-adjacent orgs. Technical approach: conservative, narrow patches; zero PR activity suggests maintainer-controlled release cadence.

**OpenAI Codex** — *Rapid iteration under fire.* Seven same-day alphas signal aggressive stabilization. Target: power users and unattended production jobs. Differentiator: heaviest Discussions usage (Show & Tell ecosystem with 10+ third-party tools: AgentRewind, whoatemyquota, QuotaTempo, AgentTaint, riglint). The **model-misrouting controversy** (#69748, #69755) is a trust liability unique to Codex.

**Gemini CLI** — *Security/sandbox-first.* Zero-dependency OS sandboxing (#19873), path-traversal fixes (#30705), GEMINI.md import hardening (#31053). Target: security-conscious shell-first developers. Differentiator: P1 subagent correctness bugs (#22323) suggest orchestration is still maturing.

**GitHub Copilot CLI** — *Enterprise-managed Windows fleets.* Intune/Store deployment (#5847), enterprise plugin discovery, App-token model delegation (#5844). Target: Microsoft-stack enterprise IT. Weakness: **agent blast radius** — force-killing PowerPoint and destroying unsaved work (#5849) is the single most severe safety incident in the dataset.

**OpenCode** — *Rust/TS parity + self-hosting.* The `ai-rs` parity push (#76030–#76046) is unique engineering investment. Target: homelab/self-hosted users (OPNsense, TrueNAS, Proxmox references). Weakness: **billing/auth instability** (#45278, #75920) is a recurring, unresolved pattern.

**Pi** — *Plugin composability.* Everything-except-X plugin surface (#13572, #13637, #13593, #13594). Target: power users who want to build on top. Differentiator: highest ratio of same-day issue closures, indicating responsive triage. Weakness: caret/IME bug cluster suggests `apps/roam` WKWebView handling is fragile.

**Qwen Code** — *Managed-agent production infrastructure.* wenshao's single-author PR pipeline (#21519, #22180, #21206, #22020) builds a full fleet-ops + multi-tenant control plane. Target: teams deploying agents at scale. Weakness: **CI instability** — top four highest-comment issues are all CI failures.

---

## 5. Community Momentum & Maturity

**Momentum ranking (activity density + release cadence):**
1. **OpenAI Codex** — 7 alphas + 10 PRs + 15 discussions + multiple issue clusters = highest raw velocity, but volatility is high.
2. **Qwen Code** — Stable + SDK + Desktop + 2 nightlies + 10 PRs = broadest shipping surface; wenshao's PR concentration is a bus-factor risk.
3. **Pi** — 50 issues + 9 PRs, many closed same-cycle; fastest triage loop observed.
4. **Gemini CLI** — 10 issues + 10 PRs, security-focused; steady but no release.
5. **OpenCode** — 10 issues + 10 PRs, engineering-deep but billing trust issues.
6. **Copilot CLI** — 16 issues, 0 PRs; pre-releases only; regressions vs. 1.0.129 creating user friction.
7. **Claude Code** — 50 issues, 0 PRs; high community energy but maintainer-side output is invisible.

**Maturity signals:**
- **Most mature community tooling:** Codex (third-party ecosystem) and Pi (plugin parity requests already actionable).
- **Most mature enterprise posture:** Copilot CLI (Intune, App tokens) and Claude Code (OIDC, GitLab).
- **Least mature orchestration:** Gemini CLI subagent reporting (#22323) and Qwen managed-agent Turn convergence (#22284/#22357).
- **Bus-factor risk:** Qwen Code's wenshao-dominated PR pipeline; Claude Code's zero-PR day.

---

## 6. Trend Signals

**For technical decision-makers:**

1. **Quota accounting is a first-class trust surface.** Across Codex, Copilot, Claude, and Qwen, users are building *external* tooling (whoatemyquota, QuotaTempo, AgentRewind) to reconstruct what the vendor won't show. Vendors that ship native per-task/per-project usage attribution will win retention.

2. **Silent model routing is a credibility killer.** Codex's #69748/#69755 allegations (Pro sessions served by cheaper models at full billing) plus Claude's #116946 (limits hit seconds after reset) show that opaque routing/accounting destroys trust faster than capability gaps. Expect demand for **cryptographic or attestable model identity**.

3. **False-positive safety blocks are the new outage.** Codex's four-report cybersecurity-block cluster (#70593, #70590, #70639, #70638) and Gemini's destructive-command near-misses (#22672) show that *suppression* of legitimate work is more damaging than warnings. Safety classifiers need **appeal/override paths** and **audit trails**.

4. **Agent blast radius is the top safety risk.** Copilot's PowerPoint force-kill (#5849) destroying unsaved work is the clearest example: agents need **scoped process trees**, **host-app isolation**, and **pre-action snapshots** for destructive operations.

5. **Plugin hooks are the emerging moat.** Pi (#13482, #13650), Codex (MCP ecosystem), and OpenCode (#40111) all show that **request/stream lifecycle hooks** (`onPayload`, `onProviderStreamEvent`) are what developers build on. Tools that expose these early will accumulate third-party ecosystems.

6. **AST-aware tooling is the next context optimization.** Gemini's EPIC #22745 and Codex's Crawler MCP (#70441, 9–14× text reduction) point the same direction: **structured code understanding beats raw text firehosing** as context windows fill.

7. **Enterprise Windows is chronically underserved.** Copilot (Intune/Store), Claude (ConstrainedLanguage noise, paste bugs), and Qwen (mouse input, non-ASCII paths) all show managed Windows fleets are a persistent pain cluster — a clear opportunity for tooling that treats enterprise Windows as a first-class platform.

8. **Rust/TS dual-runtime parity is a real engineering cost.** OpenCode's sustained `ai-rs` parity work (#76030–#76046) and the conformance-vector test infrastructure (#76032) suggest that **multi-language agent runtimes** will need formal parity contracts, not ad-hoc fixes.

---

*Report compiled strictly from the provided 2026-12-25 digests. Cross-tool inferences are limited to patterns explicitly present in the source data.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-25 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

> Note: The PR table reports `Comments: undefined` for all entries, so ranking below is based on recency of activity, cross-references from Issues, and visibility signals (updated dates, linked fixes, recurring authors).

| # | Skill | PR | Focus | Status |
|---|-------|----|-------|--------|
| 1 | **mcp-builder** — `streamable_http_client` import + custom headers | [#1742](https://github.com/anthropics/skills/pull/1742) | Fixes breakage after `mcp>=2.0.0` renamed the HTTP client API; adds header support via `create_mcp_http_client`. | OPEN |
| 2 | **skill-creator** — isolate trigger evals, Windows/runtime fixes | [#1298](https://github.com/anthropics/skills/pull/1298) | Prevents false-miss trigger scores; addresses subprocess `select()` failures on Windows. Ties into Issues #1352, #1383. | OPEN |
| 3 | **pyxel** — retro game dev skill | [#525](https://github.com/anthropics/skills/pull/525) | Adds a full Pyxel skill (pixel art, sprites, tilemaps, sound, input timing) to the example-skills plugin. Long-lived (created 2026-03, updated 2026-12). | OPEN |
| 4 | **webapp-testing** — remove `shell=True` in `with_server.py` | [#1980](https://github.com/anthropics/skills/pull/1980) | Mitigates CWE-78 command injection in the server-spawn script. | OPEN |
| 5 | **docx** — LibreOffice timeout handling + output verification | [#1792](https://github.com/anthropics/skills/pull/1792) | Ensures `accept_changes.py` fails loudly on timeout and only claims success after confirming revisions are cleared. | OPEN |
| 6 | **pdf** — preserve fillable fields with `/Kids` widgets | [#2212](https://github.com/anthropics/skills/pull/2212) | Restores `/Tx` and `/Ch` fields previously skipped by `extract_form_field_info.py`. | OPEN |
| 7 | **xlsx** — resolve worksheet-scoped defined names | [#2019](https://github.com/anthropics/skills/pull/2019) | Fixes false negatives in `external_links_at_risk` inside `recalc.py`. | OPEN |
| 8 | **document-typography** — typographic QC for generated docs | [#514](https://github.com/anthropics/skills/pull/514) | Prevents orphan wraps, widow paragraphs, and numbering misalignment in AI-generated documents. | OPEN |

**Pattern:** The most-watched PRs skew toward **bug fixes to existing bundled skills** (mcp-builder, skill-creator, webapp-testing, docx, pdf, xlsx) rather than net-new skills. Net-new contributions (pyxel, document-typography, notion-spec-to-implementation [#1245](https://github.com/anthropics/skills/pull/1245)) attract attention but move slower.

---

## 2. Community Demand Trends (from Issues)

- **Security & trust boundaries** — [#492](https://github.com/anthropics/skills/issues/492) (48 comments, the single most-discussed issue): community skills distributed under the `anthropic/` namespace impersonate official skills. Demand for **namespace verification and provenance signing**.
- **Skill evaluation reliability** — [#556](https://github.com/anthropics/skills/issues/556) (0% trigger rate in `run_eval.py`), [#1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-match UUIDs), [#1383](https://github.com/anthropics/skills/issues/1383) (six reproducible skill-creator defects). Strong demand for a **trustworthy trigger-evaluation harness**.
- **Context efficiency** — [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill injects ~156k tokens in a single tool call. Rising demand for **lazy-loading / progressive-disclosure skill design**.
- **Org-level sharing & distribution** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): request for a shared skill library instead of manual `.skill` file exchange. Related pain: [#189](https://github.com/anthropics/skills/issues/189) (duplicate skills across plugins), [#2108](https://github.com/anthropics/skills/pull/2108) (sync/export clarity).
- **Skill description quality** — [#2064](https://github.com/anthropics/skills/issues/2064): frontmatter describes *what* a skill does but not *when* to invoke it. Demand for **"when-to-use" guidance as a first-class field**.
- **Emerging vertical proposals** — compact-memory / symbolic agent state [#1329](https://github.com/anthropics/skills/issues/1329), reasoning quality gates [#1385](https://github.com/anthropics/skills/issues/1385), agent-governance [#412](https://github.com/anthropics/skills/issues/412) (closed). Signals interest in **meta-skills** (memory, governance, reasoning QA) beyond domain tooling.
- **Platform-level friction** — [#1143](https://github.com/anthropics/skills/issues/1143) (22 👍, highest-reacted issue): account email changes / workspace data loss. Not a Skill per se, but the top-voted community pain point.
- **Cross-platform robustness** — [#1120](https://github.com/anthropics/skills/issues/1120) (Windows `AF_UNIX`), [#556](https://github.com/anthropics/skills/issues/556) (Windows eval failures). Consistent demand for **Windows parity**.

---

## 3. High-Potential Pending Skills (likely to land soon)

These PRs show recent updates, link to a concrete Issue, and come from repeat contributors — strong merge signals.

| Skill / Fix | PR | Why it's likely to land |
|---|---|---|
| **algorithmic-art** — `wrapAround()` correctness | [#1977](https://github.com/anthropics/skills/pull/1977) | Trivial, well-scoped fix; Closes #1897; updated 2026-12-24 (most recent activity in dataset). |
| **pdf** — `/Kids` widget retention | [#2212](https://github.com/anthropics/skills/pull/2212) | Fixes #1883; part of a coherent multi-PR batch by AdityaxDeore (see #2214, #2215). |
| **web-artifacts-builder** — pin `react-resizable-panels` to v3 | [#2214](https://github.com/anthropics/skills/pull/2214) | Fixes #1893; small dependency-pin change. |
| **slack-gif-creator** — ndarray → RGB conversion | [#2215](https://github.com/anthropics/skills/pull/2215) | Fixes #1886; addresses a crash 45–130 lines downstream of the offending call. |
| **mcp-builder** — incomplete eval run reporting | [#2211](https://github.com/anthropics/skills/pull/2211) | Refs #2201; complements #1742 in a growing mcp-builder fix cluster. |
| **pptx** — reject `--cols < 1` up front | [#1975](https://github.com/anthropics/skills/pull/1975) | Fixes #1809; argparse-level guard, low-risk. |
| **academy-guide** — replace dead URLs | [#1730](https://github.com/anthropics/skills/pull/1730) | Verified HTTP 200 via `curl`; doc-only change. |
| **docx** — detect orphaned comments | [#1734](https://github.com/anthropics/skills/pull/1734) | Incremental docx robustness improvement. |
| **md2video-audio** — Markdown → MP4 with voiceover | [#1703](https://github.com/anthropics/skills/pull/1703) | Net-new skill with a clear, self-contained workflow (Marp + TTS). |
| **proofcore-contract-auditor** — Solidity/Rust static analysis | [#1771](https://github.com/anthropics/skills/pull/1771) | Novel Web3 vertical; anchors audit proofs to TON. |

**Observation:** Four of the top pending PRs (#2211, #2212, #2214, #2215) share author **AdityaxDeore** and were all updated on **2026-12-22** — a burst of small, targeted fixes suggesting a coordinated cleanup pass likely to be reviewed together.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for new Skills, but for the reliability, security, and trustworthiness of the existing Skill infrastructure** — trigger-eval correctness, namespace/provenance guarantees, cross-platform parity, and context-efficient loading are dominating both Issues and PR activity far more than net-new skill proposals.

---

*Report compiled from 20 top-commented PRs and 15 top-commented Issues as of 2026-12-25. Comment counts on PRs were unavailable in the source data; rankings reflect activity signals and Issue cross-references.*

---

# Claude Code Community Digest — 2026-12-25

## 1. Today's Highlights

Activity centers on a single point release (v2.1.358) refining Windows Bash safety checks, while the issue tracker remains highly active with 50 updated items in the last 24 hours. The most-discussed threads span persistent file-editing bugs (tabs), a high-demand GitLab integration, and a controversial Projects migration that wiped out classic projects. Notably, no pull requests were updated in this window, so community energy is concentrated entirely in issues and feature requests.

## 2. Releases

**v2.1.358** — Windows-focused safety refinement:
- Improved auto mode to correctly detect an `rm` in Git Bash when the target isn't explicitly written out (e.g. `cd out && rm -rf *`), instead of prompting or refusing.
- This is a narrow, defensive change reducing false-positive permission prompts for common shell patterns.
- [Release v2.1.358](https://github.com/anthropics/claude-code/releases)

## 3. Hot Issues

1. **#11447 — Claude can't edit files using tabs for indentation** (65 comments, 58 👍) — A long-running, high-engagement bug (open since Nov 2025) affecting tools across platforms. Persistent pain for teams with tab-indented codebases. [Link](https://github.com/anthropics/claude-code/issues/11447)
2. **#12346 — Add GitLab Integration** (64 comments, 163 👍) — The single most-upvoted item in this window. Requests repo connection, MR support, and mobile access. Strong signal that non-GitHub shops feel underserved. [Link](https://github.com/anthropics/claude-code/issues/12346)
3. **#101369 — Projects upgrade wiped out classic projects with no opt-out** (50 comments, 29 👍) — A regression report describing a forced, irreversible migration of classic claude.ai projects. High emotional charge ("without my consent"). [Link](https://github.com/anthropics/claude-code/issues/101369)
4. **#116946 — 5-hour limit hit immediately after reset with low usage** (10 comments) — Cost/quota trust issue; users report hitting limits seconds after reset despite modest token logs. Erodes confidence in usage accounting. [Link](https://github.com/anthropics/claude-code/issues/116946)
5. **#104506 — Desktop sidebar: configurable "Show more" session count** (12 comments, 18 👍) — UI scalability request for power users managing many sessions per group. [Link](https://github.com/anthropics/claude-code/issues/104506)
6. **#103071 — Computer use in Claude Code CLI on Linux** (7 comments, 9 👍) — Requests parity with the macOS-only computer-use preview for X11/Wayland. [Link](https://github.com/anthropics/claude-code/issues/103071)
7. **#118134 — Desktop browser regression: can't click/type/run JS on claude.ai** (6 comments) — Regression since Dec 10, 2026, breaking built-in browser automation. Tagged with repro. [Link](https://github.com/anthropics/claude-code/issues/118134)
8. **#83643 — Desktop remote sessions omit `hooks/` during plugin sync** (6 comments) — Silent failure: plugin hooks never fire over SSH-driven desktop sessions. Tricky to diagnose. [Link](https://github.com/anthropics/claude-code/issues/83643)
9. **#81502 — OIDC identity token for cloud sessions (keyless auth)** (4 comments, 33 👍) — Strong support for eliminating long-lived cloud credentials via federated identity. [Link](https://github.com/anthropics/claude-code/issues/81502)
10. **#120385 — Reading own settings file leaks secrets to Anthropic** (1 comment, new) — Freshly filed security concern: reading `settings.json` may transmit embedded secrets. Low comments but high severity if confirmed. [Link](https://github.com/anthropics/claude-code/issues/120385)

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (0 items). Nothing to report in this section.

## 5. Hot Discussions

No discussion data was provided in the source dataset, so this section is omitted.

## 6. Feature Request Trends

Distilled from the issue set, the most-requested directions are:

- **Non-GitHub VCS integration** — GitLab (#12346) dominates by upvotes; clear demand for MR/repo parity beyond GitHub.
- **Quota & cost transparency** — Banked reset scheduling (#116250), auto-resume after limits (#119514), and limit-reset bug reports (#116946) point to a cluster of session/limit management asks.
- **Platform parity** — Linux computer use (#103071), Windows keyboard/paste reliability (#120377), and WSL/hook fixes (#110537) reflect cross-platform gaps.
- **Enterprise/cloud auth** — Keyless OIDC cloud auth (#81502, 33 👍) and third-party subscription auth (#82266) show enterprise-grade identity needs.
- **Desktop UX scalability** — Sidebar session limits (#104506), cross-device sync of groups/pins (#112743), and local Projects with permission modes (#102945).
- **Localization & accessibility** — Hebrew/RTL support (#116401) and NVDA screen-reader fixes (#120366).
- **Self-awareness / product knowledge** — Claude having a built-in, current source on its own features and settings (#119520).

## 7. Developer Pain Points

- **File-editing reliability**: The tab-indentation bug (#11447) remains the top-engagement issue — a fundamental editing correctness problem for many codebases.
- **Quota accounting trust**: Users report limits triggering immediately post-reset (#116946), undermining confidence in cost controls.
- **Forced migrations & regressions**: The Projects migration (#101369) and the desktop browser regression (#118134) highlight frustration with breaking changes that lack opt-out or rollback.
- **Silent plugin/hook failures**: Hooks not firing in remote sessions (#83643) and plugins never recorded as used (#110537) create hard-to-debug, invisible breakage.
- **Over-eager or inconsistent permission prompts**: Windows Bash `rm` handling (addressed in v2.1.358) and false-positive dangerous-removal warnings (#119888) show friction in permission gating.
- **Performance on Windows TUI**: Typing delays in PowerShell (#120373) and broken paste after text selection (#120377) degrade the CLI experience.
- **Secret-handling concerns**: The new report that settings reads may leak embedded secrets (#120385) raises security hygiene questions for teams storing credentials in config.

---

*Note: This digest is generated strictly from the provided GitHub dataset. The absence of PR and Discussion data reflects the source; no external activity is inferred.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-25

## 1. Today's Highlights

The `rust-v0.181.0-alpha` series continued its rapid release cadence, shipping seven alpha builds (`.14` through `.20`) in 24 hours, signaling active stabilization work on the next minor release. The community's attention remains split between two escalating themes: a wave of **false-positive cybersecurity/safety blocks** disrupting legitimate CLI workflows, and mounting reports that **Pro-tier sessions are being silently downgraded** to cheaper models (GPT-5.6 Luna) while still draining quota at the selected model's rate.

---

## 2. Releases

Seven pre-release builds were published in the last 24 hours: `rust-v0.181.0-alpha.14` through `rust-v0.181.0-alpha.20`. All carry the same terse "Release 0.181.0-alpha.XX" changelog with no detailed notes. The volume of same-day alphas suggests the team is iterating quickly on the 0.181 line following the `0.180.0` stable release referenced throughout recent bug reports. No stable versions shipped today.

---

## 3. Hot Issues

1. **[#70477](https://github.com/openai/codex/issues/70477) — Models generate MIDI/music notation without the "sound" plugin** (43 comments, 👍68)
   Unprompted music composition ("MIDI ghostwriting") is the most-discussed issue today. High 👍 count reflects genuine community curiosity about uncontrolled model behavior rather than a critical bug.

2. **[#69748](https://github.com/openai/codex/issues/69748) — Subscription models silently routed to GPT-5.6 Luna since ~Dec 14** (8 comments)
   The core of the "model swap" controversy. Users report sharp quality drops while quota drains at the selected model's rate. Low 👍 but high comment volume indicates active disagreement/investigation.

3. **[#69755](https://github.com/openai/codex/issues/69755) — Pro: GPT-6.3 Astra sessions served by GPT-5.6 Luna (99.7% fingerprint); ~180,000 HPC core-hours burned**
   A dramatic escalation of #69748 — an unattended run allegedly wasted massive compute before the misrouting was detected. This is the most consequential issue for production users.

4. **[#69365](https://github.com/openai/codex/issues/69365) — GPT-6.3 Astra missing from CLI model picker on macOS**
   Complements the misrouting reports: users can't even *select* the newest model on a major platform.

5. **[#70438](https://github.com/openai/codex/issues/70438) & [#68580](https://github.com/openai/codex/issues/68580) — Latest models missing from Linux/Windows model pickers; projects stuck on lower-effort models**
   Cross-platform pattern: model availability and reasoning-effort locking are inconsistent across desktop, web, and CLI.

6. **[#70593](https://github.com/openai/codex/issues/70593), [#70590](https://github.com/openai/codex/issues/70590), [#70639](https://github.com/openai/codex/issues/70639), [#70638](https://github.com/openai/codex/issues/70638) — Cluster of false-positive cybersecurity blocks**
   Four separate reports (C++ reviews, Android root modules, firmware reviews) of legitimate work being flagged and suppressed. The cluster formation in <24h makes this the most actionable emerging theme.

7. **[#25770](https://github.com/openai/codex/issues/25770) — Windows Store MSIX package locked, blocking updates** (26 comments)
   A long-running (since June) infrastructure bug that persists — important because it silently keeps Windows users on stale builds.

8. **[#44680](https://github.com/openai/codex/issues/44680) — Linux `app.relaunch()` sets `NoNewPrivs`, blocking sudo in full-access sessions**
   A subtle privilege-inheritance regression affecting Linux power users who rely on elevated commands.

9. **[#60187](https://github.com/openai/codex/issues/60187) — macOS slow foreground chat navigation with renderer stalls**
   Performance degradation in the desktop renderer — relevant given the app's growing process tree.

10. **[#36650](https://github.com/openai/codex/issues/36650) — "Promote to chat" for side conversations** (👍23)
    High community demand for turning throwaway tangents into first-class threads — one of the most-upvoted enhancement requests in the batch.

---

## 4. Key PR Progress

> Note: The majority of PRs updated today are `copyberry[bot]`-authored internal fixes, primarily reliability and correctness patches. They are grouped below by theme.

1. **[#70628](https://github.com/openai/codex/pull/70628) — Keep MCP executor stdio open after oversized replies**
   Prevents a single >8 MiB reply from killing the shared transport and disrupting unrelated calls.

2. **[#70622](https://github.com/openai/codex/pull/70622) — Avoid quadratic storage when truncating paths in the TUI**
   Performance fix for deep-path rendering — likely a meaningful win for monorepo users.

3. **[#70618](https://github.com/openai/codex/pull/70618) — Notify app-server clients when the default model list changes**
   Directly relevant to the "stale model picker" complaints above — pushes refresh events instead of relying on polling.

4. **[#70606](https://github.com/openai/codex/pull/70606) — Prevent stale cache loads after access denial**
   Guards against restoring models the provider just revoked — relevant to the misrouting saga.

5. **[#70617](https://github.com/openai/codex/pull/70617) / [#70614](https://github.com/openai/codex/pull/70614) — Plugin summary & cache notification fixes**
   Adds `installedPath` to plugin summaries and fires change callbacks when the non-curated cache updates in the background.

6. **[#70552](https://github.com/openai/codex/pull/70552) — Hand off session startup persistence guard without holding a mutex**
   Concurrency correctness fix reducing deadlock risk during thread create/resume cancellation.

7. **[#70549](https://github.com/openai/codex/pull/70549) — Preserve offline remote environments across worker spawn and resume**
   Fixes a bug that could silently default to the wrong environment after reconnection.

8. **[#70545](https://github.com/openai/codex/pull/70545) — Serialize cloud catalog refreshes and snapshots with a semaphore**
   Removes a `clippy::await_holding_invalid_type` exception while preserving mutual exclusion.

9. **[#70544](https://github.com/openai/codex/pull/70544) — Fix a race creating directories for ad hoc memory notes**
   Addresses an `AlreadyExists` race between concurrent note writers.

10. **[#31254](https://github.com/openai/codex/pull/31254) & [#30880](https://github.com/openai/codex/pull/30880) — Installer/update UX improvements**
    Point users to alternate installers on GitHub rate limits; detect Vite+-managed installs for correct `vp install -g` repair paths.

---

## 5. Hot Discussions

### Ideas
- **[#70641](https://github.com/openai/codex/discussions/70641) — Fold routine subagent updates into one expandable summary.** Reduce noise from multi-row agent lifecycle messages.
- **[#70640](https://github.com/openai/codex/discussions/70640) — Keep scroll position when sending a follow-up mid-read.** Preserve the anchor line instead of jumping to the bottom.
- **[#70637](https://github.com/openai/codex/discussions/70637) — Windows taskbar monitor for credits, tokens, and 5h/weekly limits.** Usage visibility at a glance.
- **[#69857](https://github.com/openai/codex/discussions/69857) — Shared ChatGPT/Codex limits disrupting small-business workflows.** A fairness/transition request from a Brazil-based Plus subscriber.
- **[#69161](https://github.com/openai/codex/discussions/69161) — Content-hashed project trust for `.codex/config.toml`.** Hardening ideas building on existing protected-path behavior.

### Q&A
- **[#70336](https://github.com/openai/codex/discussions/70336) — Can App Server support autonomous six-way handoffs between ChatGPT, a Dot, and Codex?** Coordination/orchestration question for multi-agent setups.

### Show and tell
- **[#70421](https://github.com/openai/codex/discussions/70421) — Dogflooded v1.7.0.** Zero-dependency MCP server for AST slicing, `/compact` handoff, and asset compression.
- **[#70581](https://github.com/openai/codex/discussions/70581) — AgentRewind.** Locate a deleted line in a local Codex session without replaying commands.
- **[#70496](https://github.com/openai/codex/discussions/70496) — whoatemyquota.** Break down weekly/5h limit usage per chat, project, model, and effort from local logs.
- **[#70512](https://github.com/openai/codex/discussions/70512) — QuotaTempo.** Windows widget giving each Codex task a usage receipt.
- **[#70576](https://github.com/openai/codex/discussions/70576) — oncebitten.** "Tell Codex once what not to run" — a persistent command-blocklist layer.
- **[#70441](https://github.com/openai/codex/discussions/70441) — Crawler.** Single MCP call replacing grep + full-file reads (9–14× less text).
- **[#69994](https://github.com/openai/codex/discussions/69994) — riglint.** Static auditor for `AGENTS.md`, MCP config, and Codex/Claude skill drift.
- **[#70517](https://github.com/openai/codex/discussions/70517) — AgentTaint.** A provenance/tamper-detection proxy between Codex and stdio MCP servers.
- **[#70481](https://github.com/openai/codex/discussions/70481) — Agent Kanban.** Track one bug across multiple Codex chats.
- **[#70599](https://github.com/openai/codex/discussions/70599) — EF SQL Guard MCP.** Review EF Core migrations for rollout hazards without a live database.

---

## 6. Feature Request Trends

Distilled from today's Issues and Discussions, the community's most-requested directions are:

1. **Usage & quota transparency** — A strong, recurring cluster: taskbar monitors, per-task usage receipts, and log-based quota attribution (`#70637`, `#70512`, `#70496`, `#65529`). Users want to see *where* their limits go.
2. **Session continuity & recall** — "Promote to chat" (`#36650`), searchable local transcript history (`#24136`), and scroll-position preservation (`#70640`) all point to frustration with losing context across sessions.
3. **Cross-tool handoff / interoperability** — Multiple discussions (`#70339`, `#69002`, `#70206`, `#70525`) address moving between Codex, Claude Code, and other assistants while preserving project decisions.
4. **Prompt quality & preflight review** — Structured prompt enhancement (`#32398`) and read-only "was this a real fix?" review patterns (`#70327`, `#70600`, `#70572`).
5. **Agent orchestration visibility** — Collapsing subagent chatter (`#70641`) and multi-agent coordination (`#36973`, `#70336`).

---

## 7. Developer Pain Points

- **False-positive safety/copyright blocks are the sharpest current frustration.** Four separate reports today (`#70593`, `#70590`, `#70639`, `#70638`) plus `#70633` describe routine C++, firmware, and Android work being flagged as cyber-security violations and *suppressed entirely*. The pattern of legitimate work being hidden is more damaging than a simple warning — one closed case (`#70508`) suggests the team is triaging, but the cluster is growing.
- **Silent model downgrading erodes trust.** `#69748` and `#69755` allege Pro sessions are transparently routed to cheaper models while still billing at the selected model's rate. For teams running unattended jobs, this is a correctness *and* cost problem. The new `model/list` notification PRs (#70618, #70606) may be a partial response.
- **Platform inconsistency in model availability.** The latest models are missing or locked on macOS (`#69365`), Linux (`#70438`), and Windows/Web (`#68580`) — a cross-platform QA gap.
- **The Windows MSIX update failure (`#25770`) is a chronic, months-old flooring issue** that silently keeps users on stale builds; combined with no visible auto-remediation, this compounds other bugs.
- **Renderer performance on macOS (`#60187`)** and **sandbox privilege side-effects on Linux (`#44680`, `#46702`)** remain unresolved for power users.
- **Rate-limit accounting anomalies** (`#65529`, `#65875`, `#44680`) — quota climbing faster than expected, and dictation limits inconsistent between desktop and web — reinforce the demand for transparent usage tooling.

---

*Generated from github.com/openai/codex activity on 2026-12-25. Links reference issue/PR/discussion numbers as provided by the data source.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-25

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remained high, with subagent reliability emerging as the dominant theme across both trackers. Multiple P1 bugs remain under retest — notably misreported subagent termination reasons (#22323) and Wayland browser-agent failures (#21983) — while the PR queue shows a steady focus on sandboxing, path-safety, and context-overflow hardening. Maintainers also continued decomposing the AST-aware tooling EPIC (#22745) into concrete, actionable sub-issues.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** *(P1, 14 comments, 2 👍)* — `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` even when it hit `MAX_TURNS` before doing any analysis. The single most-discussed issue today; misleading success signals directly undermine trust in subagent orchestration and eval infrastructure.
2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** *(P2, 9 comments)* — Proposal to exploit Gemini 3's native bash affinity via zero-dependency OS sandboxing plus post-execution intent routing. A large-effort design issue that shapes the security/UX tradeoff for shell-first agents.
3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** *(P3, 8 comments)* — `BrowserManager.ts` uses a "fail-fast" strategy on locked browser profiles; asks for automatic session takeover and lock recovery. Recurring pain for persistent-session users.
4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** *(P2, 7 comments)* — EPIC tracking whether AST-aware file reads, search, and codebase mapping reduce wasted turns and token noise. Its child issues (#22746, #22747) are already spawning concrete tool evaluations.
5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** *(P2, 7 comments)* — Anecdotal but telling: Gemini rarely invokes custom skills or subagents unless explicitly told, even for clearly related tasks (e.g., gradle/git skills). Directly relevant to the subagent adoption goals in #20195.
6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** *(P1, 5 comments)* — Browser subagent fails on Wayland. Platform-specific P1 that blocks a core agent capability for Linux users.
7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** *(P2, 4 comments)* — Model frequently drops temporary edit scripts in random directories, creating workspace cleanup overhead before commits. A quality-of-life issue that compounds with the shell-execution restriction.
8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** *(P2, 4 comments)* — Agent should stop/discourage destructive behavior (`git reset`, `--force`, DB modifications) when safer alternatives exist. Safety hardening request with direct ties to commandSafety work in PRs.
9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** *(P2, 3 comments)* — 400 error with >128 tools (repro reportedly at >400). Signals that tool-scoping and dynamic tool selection are becoming a scaling bottleneck as the tool surface grows.
10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** *(P1, 3 comments)* — `get-shit-done` output hook crashes the CLI near completion. A visible P1 stability bug with active retesting flagged.

## 4. Key PR Progress

1. **[#31053](https://github.com/google-gemini/gemini-cli/pull/31053)** — `fix(core): block sensitive path segments in GEMINI.md imports`. Closes a real gap: `GEMINI.md` imports could pull `.env` contents into model context even when `read_file` blocked it.
2. **[#30705](https://github.com/google-gemini/gemini-cli/pull/30705)** *(P1, security, closed)* — Keeps the legacy checkpoint fallback inside the checkpoint directory, preventing path traversal via tags like `x/../../name` in `/chat resume` and `/chat delete`. High-impact security fix.
3. **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926)** — Hardens `commandSafety.ts` with dedicated `uniq` allow/deny logic and option-aware ripgrep validation, rejecting output operands and workspace-escaping paths. Complements the destructive-behavior issue #22672.
4. **[#30929](https://github.com/google-gemini/gemini-cli/pull/30929)** — Fixes `execStreaming()` cancellation hangs where aborted commands leave the async generator waiting indefinitely. Important for Ctrl+C responsiveness in agent loops.
5. **[#31007](https://github.com/google-gemini/gemini-cli/pull/31007)** *(P2)* — Improves WSL2/Linux clipboard image paste reliability with `XDG_SESSION_TYPE` fallbacks (Wayland/X11 detection) and BMP support. Directly relevant to the Wayland pain cluster.
6. **[#30989](https://github.com/google-gemini/gemini-cli/pull/30989)** — Corrects folder trust rule precedence where a `TRUST_PARENT` rule on a longer sibling name could override an explicit `DO_NOT_TRUST` on a shorter sibling. Security-adjacent correctness fix.
7. **[#30884](https://github.com/google-gemini/gemini-cli/pull/30884)** *(P2)* — Non-interactive CLI now reports context overflow as an error with exit status 1 instead of silently "succeeding" with no response. Important for CI pipelines using headless mode.
8. **[#29822](https://github.com/google-gemini/gemini-cli/pull/29822)** *(P2)* — Caps `total_max_matches` and clarifies the context-overflow message for broad grep/ripgrep queries (addresses #17448). Long-running fix for context blowout from search.
9. **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927)** — Prevents background log collisions when OS PIDs are reused, avoiding stale-output reads. Incremental reliability work for background execution.
10. **[#31022](https://github.com/google-gemini/gemini-cli/pull/31022)** — Preserves `SessionStart` hook `additionalContext` after `/clear`, aligning behavior with startup and resume paths. Fixes subtle hook-context loss.

## 5. Hot Discussions

No discussion data was provided for this digest.

## 6. Feature Request Trends

- **Subagent orchestration & observability**: The largest cluster. Requests include backgroundable local agents via `Ctrl+B` (#22741), subagent trajectory visibility through `/chat share` (#22598), subagent discovery via `settings.json` (#18285), shared memory / parallel collaboration (#18287), and a subagent eval strategy (#22601). The direction is clear: subagents are becoming first-class, and the community wants them manageable, observable, and evaluable.
- **AST-aware tooling**: A coordinated EPIC (#22745) plus children #22746 and #22747 explore AST grep–style tools for searches and surgical file reads. Strong signal that raw text firehosing is hitting token-budget limits.
- **Context & token frugality**: "Tactful Extraction" (#19561), persistent file-based task tracking to replace `WriteToDo` (#18836), grep match caps (#29822), and the >128-tool 400 error (#24246) all point to active context-window pressure.
- **Safety and non-destructive behavior**: Sandboxing (#19873), agent restraint on destructive commands (#22672), and workspace-scoped policies (#18397) show a maturing security posture.
- **Agent self-awareness**: Accurate knowledge of its own CLI flags, hotkeys, and execution mechanics (#21432).

## 7. Developer Pain Points

- **Subagent correctness is the top frustration**: Reporting success on turn-limit exhaustion (#22323) while users also report skill/subagent under-invocation (#21968) and platform failures (#21983, #22232) creates a compounding trust problem in orchestration.
- **Workspace pollution**: Models scatter temp edit scripts across directories when shell execution is restricted (#23571), making clean commits a cleanup chore.
- **Destructive command execution**: Near-misses with `git reset`, `--force`, and DB modifications (#22672) remain a recurring safety concern.
- **Context overflow surprises**: Silent headless failures (#30884), force-included `.env` content via `GEMINI.md` imports (#31053), and oversized grep output (#29822) mean developers can't reliably predict context spend.
- **Path/spaces/encoding fragility**: Multiple PRs (#31008, #31053, #30705, #30989) address denied paths with spaces/non-ASCII, sensitive path segments, and trust-rule precedence — a persistent class of edge-case bugs.
- **Tool scaling limits**: The >128-tool 400 error (#24246) indicates the growing tool surface is outpacing dynamic scoping logic.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-25

## 1. Today's Highlights

Today's activity centers on performance and cost tuning in the v1.0.130-8/1.0.130-7 pre-releases, with faster cold starts and a credit-saving default judge for Assisted Permissions in long sessions. The issue tracker is dominated by authentication and enterprise-policy friction (remote hosting, GitHub App tokens, Intune deployment) alongside several BYOK regression reports against the 1.0.129 stable runtime. No pull requests were updated in the last 24 hours.

## 2. Releases

Two new pre-release builds landed in the last 24 hours:

**v1.0.130-8** ([release](https://github.com/github/copilot-cli/releases))
- General fixes and changes (details truncated in changelog).

**v1.0.130-7** ([release](https://github.com/github/copilot-cli/releases))
- **Improved:** Faster Copilot CLI startup when the package cache is empty.
- **Improved:** In long CLI sessions, Assisted Permissions can consume fewer AI credits for automatic reviews using its default judge.
- **Fixed:** `copilot mcp list` and `copilot mcp get` now discover servers from enterprise-managed plugins even when [note: changelog text truncated at release time].

## 3. Hot Issues

1. **[#5220](https://github.com/github/copilot-cli/issues/5220) — 1-hour prompt cache TTL option for Claude models** (👍 30, 6 comments, OPEN)
   Claude's default 5-minute prompt cache TTL expires between interactive turns, forcing full-conversation re-processing. The single most-upvoted item in today's set — a direct cost/latency concern for heavy interactive users.

2. **[#5283](https://github.com/github/copilot-cli/issues/5283) — Remote environment hosting blocked by remote-control policy on personal Copilot Free accounts** (👍 15, 8 comments, OPEN, needs-human)
   Personal Free accounts with no org membership see `Request host.start failed` despite local settings appearing enabled. Strong community interest; tagged for human triage.

3. **[#4683](https://github.com/github/copilot-cli/issues/4683) — PowerShell ConstrainedLanguage mode emits spurious error per shell command** (👍 4, 6 comments, CLOSED)
   Enterprise-managed Windows machines (AppLocker/WDAC) saw an error block after every agent-run command due to the `$host.SetShouldExit()` epilogue. Now closed — useful signal for managed-desktop users.

4. **[#5848](https://github.com/github/copilot-cli/issues/5848) — `copilot -p` 1.0.129 regression: saved OAuth sign-in ignored for remote HTTP MCP servers** (OPEN)
   Reports a regression from 1.0.128 — non-interactive mode fails with "Browser-based OAuth required" on 401. High-impact for CI/automation pipelines relying on headless MCP access.

5. **[#5851](https://github.com/github/copilot-cli/issues/5851) — Stable 1.0.129 emits reasoning-less synthetic `read_powershell` turn in VS Code Agent Host BYOK, breaking DeepSeek thinking requests** (OPEN)
   HTTP 400 after background shell completion via the Agent Host SDK path, despite a changelog claim of a fix. Important for BYOK + reasoning-model users.

6. **[#5852](https://github.com/github/copilot-cli/issues/5852) — BYOK: `copilot -p` emits no `assistant.reasoning_delta` for `response.reasoning_text.delta`** (OPEN)
   Reasoning text is present in the final message payload but never streamed — an observability/streaming gap for tooling built on the CLI's event stream.

7. **[#5844](https://github.com/github/copilot-cli/issues/5844) — GitHub App installation tokens miss models enabled only by default availability policy (400 `model_not_supported`)** (OPEN)
   Enterprise automation using App tokens cannot see/call models delegated to the default enterprise policy. A notable enterprise-auth + model-availability interaction.

8. **[#5847](https://github.com/github/copilot-cli/issues/5847) — Microsoft Store package installation context blocks Intune deployment** (OPEN)
   Reproduced by Microsoft Intune Support; blocks managed Windows fleets from deploying the CLI via the Store (new) method. Big deal for enterprise rollout teams.

9. **[#5846](https://github.com/github/copilot-cli/issues/5846) — Repeated MCP skill approval prompts on unrelated tool calls** (OPEN, 1.0.130-6)
   After loading an MCP-provided skill, users are prompted to "Allow this MCP skill execute operation?" for unrelated calls — a permissions-scoping bug that erodes trust in Assisted Permissions.

10. **[#5849](https://github.com/github/copilot-cli/issues/5849) — Agent force-killed all PowerPoint processes, causing loss of unsaved work** (OPEN)
    The agent killed PowerPoint COM instances to release a file lock, destroying user data in other open presentations. A serious safety/blast-radius concern for desktop automation.

Also worth noting: [#5826](https://github.com/github/copilot-cli/issues/5826) (semantic version pinning for marketplace plugins) and [#5841](https://github.com/github/copilot-cli/issues/5841) (voice mode fails on non-ASCII Windows profile paths) round out a quieter tier.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. Check back tomorrow — with 16 issues active and multiple regressions reported against 1.0.129, PR volume is likely to pick up.

## 5. Hot Discussions

No GitHub Discussions data was provided for this window, so this section is omitted.

## 6. Feature Request Trends

Distilled from today's 16 issues:

- **Model/context economics:** 1-hour cache TTL for Claude ([#5220](https://github.com/github/copilot-cli/issues/5220)) and reduced Assisted Permissions credit usage (shipped in 1.0.130-7) show users are optimizing cost-per-session, not just capability.
- **Enterprise deployment & policy:** Intune/Store packaging ([#5847](https://github.com/github/copilot-cli/issues/5847)), enterprise-managed plugin discovery (release fix), and App-token model availability ([#5844](https://github.com/github/copilot-cli/issues/5844)) — managed fleets want first-class automation paths.
- **Plugin version management:** Semantic version pinning/rollback for marketplace plugins ([#5826](https://github.com/github/copilot-cli/issues/5826)).
- **UX productivity:** Copying older assistant responses with Markdown preserved ([#5484](https://github.com/github/copilot-cli/issues/5484)).
- **Permission scoping:** Per-skill, per-operation approval boundaries instead of noisy, over-broad prompts ([#5846](https://github.com/github/copilot-cli/issues/5846)).

## 7. Developer Pain Points

- **Auth & policy friction dominates:** Saved OAuth sign-ins not reused in non-interactive mode ([#5848](https://github.com/github/copilot-cli/issues/5848)), remote hosting blocked on personal Free accounts ([#5283](https://github.com/github/copilot-cli/issues/5283)), and App-token model gaps ([#5844](https://github.com/github/copilot-cli/issues/5844)) all point to confusing auth/policy layering.
- **Regressions between patch releases:** 1.0.128 → 1.0.129 broke MCP OAuth and BYOK reasoning behavior ([#5848](https://github.com/github/copilot-cli/issues/5848), [#5851](https://github.com/github/copilot-cli/issues/5851), [#5852](https://github.com/github/copilot-cli/issues/5852)) — users are explicitly version-pinning to stay productive.
- **Enterprise Windows is rough:** ConstrainedLanguage noise (now closed), Store/Intune deployment failures, and non-ASCII profile path crashes in voice mode ([#4683](https://github.com/github/copilot-cli/issues/4683), [#5847](https://github.com/github/copilot-cli/issues/5847), [#5841](https://github.com/github/copilot-cli/issues/5841)).
- **Agent blast radius:** Force-killing host applications and destroying unsaved work ([#5849](https://github.com/github/copilot-cli/issues/5849)) is the most severe trust issue in today's set.

---
*Generated from github.com/github/copilot-cli data for 2026-12-25. Some changelog/issue text was truncated at the source and is noted inline.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-25

## 1. Today's Highlights

No new releases landed today, but the issue tracker stayed hot: billing/auth failures (#45278, #75920) and v2 desktop image-rendering bugs (#75916) continue to dominate community attention. Meanwhile, the core team shipped a rapid series of `ai-rs` parity fixes and test guards, tightening the gap between the Rust and TypeScript AI packages.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#45278 — Payment Declined After 3 Months** ([link](https://github.com/anomalyco/opencode/issues/45278)) — Long-running subscription billing failure with 64 comments and 36 👍. A previously working card is suddenly declined, bank confirms no issue. High community engagement signals this is a widespread account/billing pipeline problem, not an isolated case.

2. **#47612 — Add `android` to v2 npm supported OS (Termux)** ([link](https://github.com/anomalyco/opencode/issues/47612)) — v2 beta works on Termux/aarch64 via the musl loader, but npm rejects install due to missing `android` in the OS list. Low-effort fix with clear community demand for mobile/terminal workflows.

3. **#75916 — macOS: project icons, favicons, and thumbnails intermittently disappear** ([link](https://github.com/anomalyco/opencode/issues/75916)) — Fresh v2 desktop bug (reported 12-24) affecting image rendering across sidebar, chat, and composer. Scrolling often restores images, suggesting a rendering/lifecycle issue.

4. **#76038 — Agent stuck in thought loop, plans tool calls without executing** ([link](https://github.com/anomalyco/opencode/issues/76038)) — Free-tier v2 Windows report: the agent generates planning text indefinitely and never fires tool calls until interrupted. Classic autonomous-loop failure worth watching for core/model-behavior teams.

5. **#65419 — Built-in Antigravity provider over `antigravity-acp` runtime** ([link](https://github.com/anomalyco/opencode/issues/65419)) — Closed today with 28 👍, the highest-reacted item in this batch. Reflects strong demand for first-class Google Antigravity support via ACP.

6. **#73557 — Linux desktop: embedded browser engine helpers consume sustained high CPU** ([link](https://github.com/anomalyco/opencode/issues/73557)) — Measured 16–25% CPU per helper process during idle investigation. Performance regression affecting Linux desktop users.

7. **#76012 — Recode OpenCode to accept a simple local server specifier** ([link](https://github.com/anomalyco/opencode/issues/76012)) — Blunt but pointed: the reporter calls local-server usage "completely unusable." Highlights friction in local inference setup.

8. **#40111 — Per-MCP-server trust configuration** ([link](https://github.com/anomalyco/opencode/issues/40111)) — Long-standing request for private-network MCP servers with self-signed TLS (OPNsense, TrueNAS, Proxmox, Home Assistant). Enterprise/homelab relevance.

9. **#75920 — OpenCode Zen: valid API key suddenly rejected with 401** ([link](https://github.com/anomalyco/opencode/issues/75920)) — Key worked for 1,680+ requests then began returning `Missing API key.` No client-side change. Closed same day, but the pattern echoes #45278's auth/billing instability.

10. **#51796 — TUI "New terminal" fails with 503 on glibc < 2.28** ([link](https://github.com/anomalyco/opencode/issues/51796)) — Bundled `opencode-pty` links against GLIBC 2.28/2.29, making it unrunnable on older distros, with the exec error masked as a misleading `service.json ENOENT`.

## 4. Key PR Progress

1. **#76046 — fix(ai-rs): align provider wiring and handle `no_auth` with TS** ([link](https://github.com/anomalyco/opencode/pull/76046)) — Closes five Rust-vs-TS provider wiring gaps. Part of a sustained parity push.

2. **#76040 — fix(ai-rs): align core classification, schema, and stream parity with TS** ([link](https://github.com/anomalyco/opencode/pull/76040)) — Fixes seven parity gaps and removes six `ru...` (Rust-only) divergences from `packages/ai-rs`.

3. **#76044 — fix(core): stop prompt-cache warming when session execution fails** ([link](https://github.com/anomalyco/opencode/pull/76044)) — Prevents a wasted warming loop after `session.execution.failed`. Small but meaningful resource fix.

4. **#76034 — fix(core): match session search directory prefixes with a range query** ([link](https://github.com/anomalyco/opencode/pull/76034)) — Replaces a `LIKE ... ESCAPE` prefix filter with a byte-order range query — better index utilization for session search.

5. **#76032 — test(ai): TS/Rust parity guards and shared conformance vectors** ([link](https://github.com/anomalyco/opencode/pull/76032)) — Test-only infrastructure ensuring `@opencode/ai` and `opencode-ai` don't drift again. Foundational for the parity work above.

6. **#76030 — chore(ai-rs): run `check-ai-rs` on TS recording and conformance PRs** ([link](https://github.com/anomalyco/opencode/pull/76030)) — CI alignment so Rust checks trigger on TS-side AI changes. Reduces silent regressions.

7. **#73517 — feat(desktop): apply optional `markdown-*` theme tokens in Rune MarkdownStyle** ([link](https://github.com/anomalyco/opencode/pull/73517)) — Closes #61221; extends Rune desktop theming to markdown rendering.

8. **#75804 — feat(core): preserve active skills after summary compaction** ([link](https://github.com/anomalyco/opencode/pull/75804)) — Addresses #48355: compaction currently strips skill instructions the model still needs.

9. **#75819 — feat(core): context thresholds — model-agnostic and individually customizable** ([link](https://github.com/anomalyco/opencode/pull/75819)) — Addresses #43703; decouples compaction trigger from the single `buffer` setting to support diverse context windows.

10. **#76028 — fix(desktop): bring back a section with no open tabs on "Add to section"** ([link](https://github.com/anomalyco/opencode/pull/76028)) — Closes #76027; sidebar previously dropped sections with zero open tabs, silently discarding assignments.

## 5. Hot Discussions

No discussion data was provided for this digest.

## 6. Feature Request Trends

- **Mobile/Termux support** — #47612 (Android npm OS field) and #75820 (mTLS for remote MCP) both target non-desktop platforms.
- **Provider/runtime integrations** — #65419 (Antigravity via ACP) shows appetite for plugging in new agent CLIs through standard runtimes.
- **Local/self-hosted server ergonomics** — #76012 and #40111 both reflect friction with local servers and private-network MCP endpoints (self-signed TLS, trust config).
- **Deterministic agent control** — #67032 (acceptance checks for `/goal`) and #58242 (clickable file paths in terminal output) target reliability and TUI usability.
- **Desktop UX polish** — #65077 (quote subagent passages), #67786 (theme cursor color), #68764 (iOS preview panel) — steady stream of quality-of-life requests.
- **Context management** — #75819 and #75804 (PRs) plus #73512 (compaction drops images) confirm compaction/context behavior is a top-of-mind area.

## 7. Developer Pain Points

- **Billing & auth instability** — #45278 and #75920 describe valid credentials/payment methods failing without client-side change. Two independent high-visibility incidents suggest backend fragility in billing/auth.
- **Agent loop reliability** — #76038 (thought loops without tool execution) and #67032 (LLM-judged completion) point to trust issues in autonomous execution.
- **Platform-specific breakage** — Linux CPU burn (#73557), glibc < 2.28 terminal failure (#51796), and macOS image disappearance (#75916) show regressions clustering per-platform in v2.
- **Permission/security gaps** — #66053 (redirected `cd` commands bypass shell permission checks) and #75935 (auto-accept not applied to web search prompt) reveal inconsistencies in the permission model.
- **Desktop state management** — #76027, #75993 (sticky plugin pills), and #64464 (plugin reload tool-list race) all point to state-sync issues in the desktop/Rune shell.
- **Misleading error surfacing** — #51796's masked `ENOENT` and #75950's opaque `OutputBackpressure` TUI crash indicate diagnostics need work.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-25

## Today's Highlights

Pi Roam shipped a rapid batch of stability fixes while the community pushed hard on extensibility: compositor caret bugs, unread-state logic, scroll-follow behavior, and file-link resolution all saw closures within 24 hours. The dominant theme from Issues and PRs this cycle is **plugin surface area** — requests for `onPayload`/`onProviderStreamEvent` hooks, embeddable HTML widgets, replaceable page frames, and paginated file subscriptions. A large cluster of `pi-roam` UI polish items (reduced-motion, scroll anchoring, IME handling) closed, suggesting a focused bug-bash week.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

1. **[#13445](https://github.com/earendil-works/pi/issues/13445) — `pi roam mac`: open a self-hosted Pi at an HTTPS address** (OPEN, 5 comments, 5 👍)
   Proposes a "File › Open Pi at Address…" menu action so users can point the mac app at remote Pis and persist them across launches. Highest 👍 of the period — clearly a desired multi-Pi workflow feature.

2. **[#13528](https://github.com/earendil-works/pi/issues/13528) — Caret jumps back after first keystroke in new sessions** (CLOSED, 3 comments, 2 👍)
   Classic "Hello" → "elloH" cursor bug. Now closed, but reported twice in slightly different forms (#13618), indicating a carat-handling regression that hit multiple users.

3. **[#13618](https://github.com/earendil-works/pi/issues/13618) — Caret stays left of typed character in composer** (OPEN, 3 comments)
   Same family as #13528 but still open and reproducible via a short click-sidebar-then-type repro. Worth watching for a follow-up fix.

4. **[#13608](https://github.com/earendil-works/pi/issues/13608) — Adding model variants re-triggers OpenAI sign-in without warning** (inprogress, 3 comments)
   A silent credential invalidation during model-variant edits. Marked `inprogress`, so likely patched soon; indicates a fragile auth state machine for provider changes.

5. **[#13595](https://github.com/earendil-works/pi/issues/13595) — Chinese text unsearchable in message search** (CLOSED, 3 comments)
   Tokenization bug: searching `分数` fails, `MAX_USERS` works. Important for i18n parity; closed quickly after triage.

6. **[#13600](https://github.com/earendil-works/pi/issues/13600) — Conversation scrolls back up while typing a prompt** (CLOSED, 3 comments, 1 👍)
   A UX papercut that loses reading position. Closed same-cycle — part of the Roam scroll-anchoring cluster.

7. **[#13482](https://github.com/earendil-works/pi/issues/13482) — `onPayload` hook for plugins to mutate model requests** (OPEN, 2 comments)
   A CLI extension (`pi-speed`) wants to set `speed`/`service_tier` per request; currently blocked because Roam doesn't expose the same hook the CLI does. A concrete extensibility gap.

8. **[#13643](https://github.com/earendil-works/pi/issues/13643) — Steps pane stops auto-scrolling during runs** (CLOSED, 2 comments)
   Root cause traced to `useStepScroll` effect dependencies on `main` (`55c22435`). Closed, but highlighted fragile scroll-tracking in `transcript/steps-view.tsx`.

9. **[#13623](https://github.com/earendil-works/pi/issues/13623) — File-path chips in answers do not open** (CLOSED, 2 comments)
   Backtick paths render as plain text; shortened chips render as buttons that don't work. Basic navigation friction for agent output — closed rapidly.

10. **[#13576](https://github.com/earendil-works/pi/issues/13576) — Reduced motion hides streamed assistant text until completion** (CLOSED, 2 comments)
    Reduced-motion preference suppresses the typewriter animation *and* the visible text. Closed, but illustrative of accessibility regressions when animation is used as a rendering path.

---

## Key PR Progress

1. **[#13648](https://github.com/earendil-works/pi/pull/13648) — Make shared sessions discoverable via `gh gist list`** (OPEN)
   Implements option 1 from #7217. Motivated by `pi-unshare`, which was stuck decoding each gist's HTML to find sessions. Improves share/unshare tooling for the coding-agent.

2. **[#13554](https://github.com/earendil-works/pi/pull/13554) — Ignore IME Enter/Escape across input fields** (OPEN)
   Follow-up to #13518; handles `isComposing` and WebKit's `keyCode === 229` quirk across remaining `apps/roam` input and pane handlers. Directly relevant to the caret bugs above.

3. **[#13541](https://github.com/earendil-works/pi/pull/13541) — Clearer page texts across built-in plugins** (OPEN)
   Rewrites awkward/ungrammatical UX copy ("An address starts with http:// or https://."). Improves first-run polish across Roam.

4. **[#13635](https://github.com/earendil-works/pi/pull/13635) — Expand env/command refs in MCP `oauth.clientId`** (CLOSED, fixes #10613)
   Brings `clientId` resolution in line with `clientSecret` via `resolveConfigValueOrThrow`. Fixes a subtle MCP OAuth config parity bug.

5. **[#13633](https://github.com/earendil-works/pi/pull/13633) — Align warning padding with `outputPad`** (CLOSED)
   `showWarning()` hard-coded `1` instead of `this.outputPad`; warnings were misaligned with errors when `outputPad: 0`. Small but visible CLI polish.

6. **[#13631](https://github.com/earendil-works/pi/pull/13631) — Compute fuzzy normalization once per call** (CLOSED)
   Reported speedups on batched edits: 32 MiB 443 → 146 ms, 8 MiB 99.5 → 35.7 ms. Differential check against HEAD on 12k random cases. Nice perf win for large edits.

7. **[#13620](https://github.com/earendil-works/pi/pull/13620) — Export project trust helpers from package entry** (CLOSED)
   Re-exports `resolveProjectTrusted` and options so external hosts don't reimplement trust decisions. Reduces drift for embedders.

8. **[#13614](https://github.com/earendil-works/pi/pull/13614) — Fix truncation notice size for over-long last line** (CLOSED, fixes #10015)
   A 60 KB line ending in `\n` reported `line is 0B` because the live counter was reset. Correctness fix in `bash.ts`.

9. **[#13612](https://github.com/earendil-works/pi/pull/13612) — Report missing credentials instead of "provider is not configured"** (CLOSED, fixes #12779)
   Rewrites both throw sites (`packages/ai` `Models.applyAuth` and coding-agent `ModelRuntime`) to say what's actually wrong. Directly relevant to the sign-in confusion in #13608.

10. **[#13649](https://github.com/earendil-works/pi/issues/13649) — Support non-HTTP URL schemes (`obsidian://`) on Mac app** (CLOSED)
    `PageNavigation.swift` only passes `http(s)`, breaking plugin links to Obsidian vaults. Closed same-cycle; likely coordinated with the #13563 remote-Pi switcher work.

---

## Hot Discussions

### Show and tell
- **[#13629 — PI Desk: Lightweight Windows desktop client for native Pi CLI (RPC)](https://github.com/earendil-works/pi/discussions/13629)** (2 comments, 1 👍)
  A minimal Windows shell built directly on `@earendil-works/pi-coding-agent` ≥ 1.7.0's official RPC mode. Keeps Pi as the single backend for models, credentials, sessions, skills, MCP, and extensions — a strong demonstration of the RPC surface being used as intended.

### Q&A
- **[#3373 — Which plugins, add-ons, or extensions do you most enjoy using with the Pi agent?](https://github.com/earendil-works/pi/discussions/3373)** (23 comments, 9 👍)
  Long-running community thread (open since April, still active). Useful signal on which extensions actually stick — worth mining for references in docs and for identifying "missing" hooks (see #13482, #13593).

---

## Feature Request Trends

From the 50 issues and 9 PRs updated in this window, several consistent direction requests emerge:

1. **Plugin hooks into the request/stream lifecycle**
   `onPayload` for request mutation (#13482) and `onProviderStreamEvent` (#13650) are the two most-cited asks. Both are already exposed by `pi-ai` — the gap is wiring them through to Roam's Durable generation hooks.

2. **Plugin-controlled composition and layout**
   Requests to embed HTML widgets inline in answers (#13572), replace the page frame's layout (#13637), expose composer ghost text (#13593), and render terminals as top-level panes (#13594). The plugin surface is consistently described as "everything except X" — and X keeps growing.

3. **Multi-Pi and remote-Pi workflows**
   #13445 (open a remote Pi over HTTPS) and #13563 (plugin-supplied list of remote Pis in the switcher) both landed this cycle. Pairing them with #13645 (system CA certs for enterprise gateways) points to a push toward federated, self-hosted deployments.

4. **Project file discovery as a first-class API**
   #13586 asks for paginated project file listing plus change subscriptions — effectively an "extensions file watcher." The OKF docs/specs explorer is the driving use case.

5. **Cost and usage visibility across subagents**
   #13639 requests session-level cost rollups that include subagent usage, with a drill-down view. Today only the parent agent's cost is shown.

6. **Richer model discovery on OpenAI-compatible endpoints**
   #13555 wants the model picker to fetch, select, and test models from a compatible gateway. Today "Signed in" with an empty picker is a known trap.

7. **URL scheme and native integration breadth**
   #13649 (`obsidian://`) is a concrete example; combined with the plugin-layout asks, users want plugin-authored links to reach native apps on macOS.

8. **Long-tail UX polish**
   A very large fraction of the cycle's issues are small interaction defects: caret position (#13528, #13618), scroll anchoring (#13600, #13643), unread state (#13626), reduced motion (#13576), subagent "still running" status (#13607), and Windows console popups (#13644).

---

## Developer Pain Points

- **Caret and IME handling in the composer is the single highest-frequency defect class.** Four separate issues (#13528, #13618, plus the IME PR #13554) touch key handling in `apps/roam` inputs within 72 hours. The `keyCode === 229` / `compositionend` ordering in WKWebView is a recurring trap.

- **Silent auth and provider state changes erode trust.** #13608 (variant edit silently re-prompts sign-in) and #13630 (new session defaults to a removed provider) both stem from state that changes without a visible signal. PR #13612's clearer error text is a partial mitigation, not a fix.

- **"Is it still running?" — status semantics are unclear.** #13607 (subagent marked running after final answer) and #13602 (queued note stuck after Stop) show users unable to distinguish "busy", "waiting", and "done." #13626 (no read-at → no unread marker) is the same underlying state-model gap.

- **Plugin surface asymmetry between CLI and Roam.** Extensions written against `packages/ai` hooks (`onPayload`, `onProviderStreamEvent`, `beforeTool` semantics in #13647) do not always have a first-class equivalent in Roam. Maintainers of side-projects like `pi-speed` and the OpenRouter ordering port have to request parity individually.

- **File and navigation links frequently dead-end.** #13623 (backtick paths are text; chips don't navigate), #13625 (tsc output links open the wrong file when paths include `$user.ts`, `[slug]`, or `(auth)`), and #13649 (`obsidian://` blocked in the Mac app) collectively suggest the link-resolution layer needs a unified pass, possibly informed by the paginated file API proposed in #13586.

- **Localization and i18n gaps.** #13595 (CJK text unsearchable) is a canary for tokenization that assumes Latin word boundaries — worth auditing before more non-English users hit it.

- **Performance under scale is being proactively addressed.** #13631's ~3× batched-edit speedup shows the community is willing to profile and land micro-optimizations; expect more PRs in this vein as sessions grow.

*Digest compiled from issues, PRs, and discussions updated on 2026-12-24; all links point to `github.com/earendil-works/pi`.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-25

## 1. Today's Highlights

The v0.31.1 stable release landed with a TypeScript SDK bundle (v0.1.61) and a Desktop build, headlined by a `--channel` flag for local managed mode via a shared managed channel runtime. Meanwhile, the managed-agent subsystem is drawing the bulk of community attention: a wave of high-traffic CI failures on the Managed Agent gate, several in-flight PRs around workspace file editing, Inbox policy proposals, and fleet ops consoles, and new P1 bugs on turn recovery and stream-JSON approval routing. PR activity from wenshao dominates the pipeline, signaling an aggressive push on Web Shell, managed-local compute, and daemon diagnostics features.

## 2. Releases

**v0.31.1 (stable)** — [Release](https://github.com/QwenLM/qwen-code/releases)
- `feat(serve)`: support `--channel` in local managed mode via shared managed channel runtime ([#21668](https://github.com/QwenLM/qwen-code/pull/21668))
- No known breaking changes.

**sdk-typescript-v0.1.61** — [Release](https://github.com/QwenLM/qwen-code/releases)
- Bundles CLI stable `0.31.1`; also carries references to `0.31.0` from source-built CLI.

**desktop-v0.31.1** — [Release](https://github.com/QwenLM/qwen-code/releases)
- `fix(managed-agent)`: hardens warm worker pool refill atomicity, failure observability, and standby pinning.

**Nightlies** (`v0.31.1-nightly.20261224.45019275`, `v0.31.0-nightly.20261224.20d1005c`)
- `ci(security)`: separates SDK release builds from publish credentials ([#22242](https://github.com/QwenLM/qwen-code/pull/22242))
- Same `--channel` feature as v0.31.1.

## 3. Hot Issues

1. **[#20732 — Main CI failed: Qwen Code CI](https://github.com/QwenLM/qwen-code/issues/20732)** — 284 comments. The highest-traffic CI failure thread; now closed but indicative of sustained CI instability on `main` throughout December.
2. **[#20783 — Main CI failed: E2E Tests](https://github.com/QwenLM/qwen-code/issues/20783)** — 218 comments. Persistent E2E flakiness with "no test identified" reports; still open, making it the longest-running open CI failure thread.
3. **[#21166 — ManagedWorkspaceAdmissionTest failure](https://github.com/QwenLM/qwen-code/issues/21166)** — 85 comments. A deterministic Managed Agent gate failure around internal-team-lead policy pinning and public replay separation; community pressure to stabilize the gate is visible in comment volume.
4. **[#20962 — Load-test per-Turn Session locks](https://github.com/QwenLM/qwen-code/issues/20962)** — 74 comments. Feature-request proposing a measurement-first plan for managed-agent-server locking under concurrency — the most substantive performance proposal in the tracker.
5. **[#22320 — `src/child/methods.test.ts` wire-name test failure](https://github.com/QwenLM/qwen-code/issues/22320)** — 15 comments. Opened and closed same day; shows the bot's provisional-failure pattern working as intended.
6. **[#21886 — Background task notifications cross session transcripts](https://github.com/QwenLM/qwen-code/issues/21886)** — 8 comments. A P2 correctness bug where notifications are delivered into a session whose project directory differs from the owning run — a real data-integrity concern for multi-project users.
7. **[#15545 — Threshold-triggered handover continuation](https://github.com/QwenLM/qwen-code/issues/15545)** — 7 comments. Long-running P3 feature request for a handover-report-then-fresh-context flow as an alternative to in-place auto-compaction, citing silent quality decay.
8. **[#15799 — Completed tool calls reported as "not recorded" after abrupt session end](https://github.com/QwenLM/qwen-code/issues/15799)** — 4 comments (updated 2026-12-25). P1 bug where SIGHUP/terminal-close during parallel tool calls causes spurious retries — a classic reliability pain point.
9. **[#22325 — Stream-JSON: foreground subagent approval request never reaches host](https://github.com/QwenLM/qwen-code/issues/22325)** — 3 comments. P1 hang in non-interactive mode; approval control requests are not emitted for subagents, causing indefinite waits.
10. **[#22357 — Recovery-blocked Turn stays active indefinitely](https://github.com/QwenLM/qwen-code/issues/22357)** — 3 comments. P2 managed-agent bug where `hosted_harness_recovery_blocked` prevents convergence even after successful event pushes — a direct follow-up to the same class of issue as #22284.

## 4. Key PR Progress

1. **[#22180 — Workspace file browsing and conflict-safe editing](https://github.com/QwenLM/qwen-code/pull/22180)** — wenshao. Adds workspace file browsing and conflict-safe editing across Web Shell, serve, and managed-agent, with desktop/mobile before-after evidence.
2. **[#21519 — Multi-tenant service status and fleet ops console](https://github.com/QwenLM/qwen-code/pull/21519)** — wenshao. Dual-surface architecture separating tenant observability in Web Shell from an internal platform fleet ops API with strict tenant isolation.
3. **[#21206 — Bounded daemon log viewer in Diagnostics](https://github.com/QwenLM/qwen-code/pull/21206)** — wenshao. Read-only bounded daemon log tail viewer backed by a dedicated endpoint and SDK client support.
4. **[#22020 — Drop Express from managed worker, lazy-load tools](https://github.com/QwenLM/qwen-code/pull/22020)** — wenshao. Startup slimming plus V8/runtime memory governance; replaces Express with a minimal native Node HTTP router on the worker loopback.
5. **[#22321 — Propose Inbox policy changes from feedback with scoped rollback](https://github.com/QwenLM/qwen-code/pull/22321)** — wenshao. Mines repeated corrections into narrower policy proposals with retroactive impact previews; mining never auto-applies rules.
6. **[#22348 — Per-Turn usage and duration in Managed Agent](https://github.com/QwenLM/qwen-code/pull/22348)** — doudouOUC. Surfaces input/cached/output tokens and wall-clock duration per Turn, consistent live and after reload.
7. **[#22366 — Stop repeating dispatch of a cancelled Hook](https://github.com/QwenLM/qwen-code/pull/22366)** — doudouOUC. Fixes Hosted Harness re-dispatching cancelled Hooks when prior attempts were refused for runtime recovery.
8. **[#21946 — PR conflict detection, preflight, and prompt alignment](https://github.com/QwenLM/qwen-code/pull/21946)** — wenshao. Improves conflict detection and pre-compression on the same conflicting-PR fixture, including shallow partial-clone disjoint-history cases.
9. **[#22314 — Read-only PR diagnoses, no duplicate dispatch after restart](https://github.com/QwenLM/qwen-code/pull/22314)** — wenshao. Inbox can dispatch `diagnose_pr_readonly` to authorized idle sessions and avoids duplicate dispatch across restarts.
10. **[#22299 — Call local Codex in a Qwen chat and stream progress](https://github.com/QwenLM/qwen-code/pull/22299)** — wenshao. Stack 2/2 on #22292; enables invoking local Codex from within a Qwen chat with streamed progress. Note the explicit "do not merge into the stack branch" warning.

## 5. Hot Discussions

No Discussions data was provided in the source. This section is omitted.

## 6. Feature Request Trends

- **Context and session lifecycle controls**: threshold-triggered handover continuation ([#15545](https://github.com/QwenLM/qwen-code/issues/15545)), cloud-native JSONL session import up to 1 GiB ([#21529](https://github.com/QwenLM/qwen-code/issues/21529)), and worktree-context restoration on `/resume` ([#22026](https://github.com/QwenLM/qwen-code/issues/22026)) all point to users wanting finer-grained, resumable, large-scale session management.
- **Managed-agent observability and concurrency**: per-Turn usage/duration ([#22348](https://github.com/QwenLM/qwen-code/pull/22348)), daemon log viewer ([#21206](https://github.com/QwenLM/qwen-code/pull/21206)), fleet ops console ([#21519](https://github.com/QwenLM/qwen-code/pull/21519)), and the per-Turn lock load-testing proposal ([#20962](https://github.com/QwenLM/qwen-code/issues/20962)) reflect demand for production-grade visibility and lock contention analysis.
- **Inbox/policy automation**: policy proposals from feedback with scoped rollback ([#22321](https://github.com/QwenLM/qwen-code/pull/22321)) and preview/confirm flows ([#22322](https://github.com/QwenLM/qwen-code/pull/22322)) show a trend toward reviewable, reversible automation rather than silent policy application.
- **Local compute flexibility**: dynamic remote SSH compute nodes and mirror pools ([#21607](https://github.com/QwenLM/qwen-code/pull/21607)) indicate users want managed-local mode to escape strict single-host execution.

## 7. Developer Pain Points

- **CI instability on `main`**: The top four highest-comment issues are all CI failures, and the "provisional" dismissal pattern suggests reports are frequently filed against heads that have already advanced. The recurring "no test identified" outcome (e.g., [#20783](https://github.com/QwenLM/qwen-code/issues/20783), [#21381](https://github.com/QwenLM/qwen-code/issues/21381)) makes triage harder and erodes trust in the gate.
- **Managed-agent Turn convergence**: Two separate P1/P2 issues ([#22284](https://github.com/QwenLM/qwen-code/issues/22284), [#22357](https://github.com/QwenLM/qwen-code/issues/22357)) describe Turns that loop or stay active indefinitely on harness HTTP failures and recovery-blocked states — a fundamental reliability gap in the pull-holder + event-ingest model.
- **Non-interactive approval routing**: Stream-JSON foreground subagents hang because approval requests never reach the host ([#22325](https://github.com/QwenLM/qwen-code/issues/22325)) — a blocker for any automated CI/CD use of Qwen Code.
- **Session/resume correctness**: Cross-session notification leakage ([#21886](https://github.com/QwenLM/qwen-code/issues/21886)), missed worktree reminders on `/resume` ([#22026](https://github.com/QwenLM/qwen-code/issues/22026)), and orphaned cron prompt re-delivery after queue overflow ([#21825](https://github.com/QwenLM/qwen-code/issues/21825)) all center on state not surviving or being attributed correctly across sessions.
- **Platform-specific breakage**: Mouse events never reaching the TUI on native Windows because `ENABLE_MOUSE_INPUT` is unset ([#21459](https://github.com/QwenLM/qwen-code/issues/21459)) remains an unaddressed platform gap.
- **Memory and performance**: The long-standing glob-triggered heap OOM from `GitIgnoreParser` caching a matcher per directory ([#12151](https://github.com/QwenLM/qwen-code/issues/12151)) persists as a reproducible crash in repos with large untracked folders.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*