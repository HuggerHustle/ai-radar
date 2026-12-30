# AI CLI Tools Community Digest 2026-12-30

> Generated: 2026-12-30 01:50 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Developer Tools Ecosystem
**Period:** 2026-12-30 · **Sources:** GitHub community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tooling landscape has entered a **consolidation-and-hardening phase**: no tool shipped a major release in the window, and community energy is overwhelmingly focused on reliability, cost transparency, and correctness rather than net-new capabilities. A clear pattern has emerged across all seven tools — **agent orchestration is now table stakes**, and the competitive frontier has shifted to *trust*: whether agents report success honestly, whether users are billed for what they actually receive, and whether sessions survive long-running, multi-agent workflows. Simultaneously, an interoperability layer is forming organically around shared conventions (`AGENTS.md`, ACP, MCP), with users explicitly demanding that tools stop fighting each other for the same directories and config namespaces. The most engaged communities (Claude Code, Codex) are also the most frustrated — a sign that adoption has outrun operational maturity.

---

## 2. Activity Comparison

| Tool | Issues (updated 24h) | PRs (updated 24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~50 (top 30 by comments) | 3 | N/A (not provided) | None in 24h |
| **OpenAI Codex** | High (10+ hot threads) | 2 | Active (Ideas/Q&A/Show-and-tell) | None in 24h |
| **Gemini CLI** | High (10+ hot threads) | 10 | N/A (not provided) | None in 24h |
| **GitHub Copilot CLI** | ~22 | 0 | N/A (not provided) | **2 patches** (v1.0.130-17/-18) |
| **OpenCode** | High (10+ hot threads) | 10 | N/A (not provided) | **v2.7.0** (major) |
| **Pi** | Moderate (10 hot threads) | 2 | Active (Show-and-tell/Q&A) | None in 24h |
| **Qwen Code** | High (CI-heavy, 400-comment tracker) | 10 | N/A (not provided) | **v0.34.1-preview.0** |

**Notes:**
- *Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code do not expose a Discussions board as a primary channel — marked N/A rather than inactive.*
- *Pi and Codex are the only tools with substantive Discussion activity in this window.*
- *Copilot CLI had zero PR activity — its iteration is release-driven, not PR-driven.*

---

## 3. Shared Feature Directions

Several requirements appear independently across multiple communities, indicating genuine ecosystem-level demand rather than tool-specific noise:

| Direction | Tools | Specific Need |
|---|---|---|
| **Cost / limit transparency** | Claude Code, Codex, Copilot CLI | Configurable & banked resets (#76272, #120099); model-routing/billing mismatch (#70670); credit-limit enforcement (#v1.0.130-17). Users want to know *what they paid for and what they got*. |
| **Silent failure → honest status** | Gemini CLI, Claude Code, OpenCode, Codex | Subagent reporting `GOAL` after `MAX_TURNS` (#22323); silent paid-capacity loss (#120261); 12-hour MCP hangs (#77243); `exec` polling burning 34.6M tokens (#38495). **The single strongest cross-tool theme.** |
| **Cross-session / cross-device continuity** | Codex, Claude Code, Pi, Qwen Code | Sync Projects/Chats across machines (#21803, 72👍); repo trust inheritance into child sessions (#113044); Windows process-tree cleanup (#9129); session/archive decoupling (#21729). |
| **Agent orchestration & interop** | OpenCode, Pi, Codex, Gemini CLI, Claude Code | ACP client mode (#66354); driving external agents via RPC (#13629, #13553); Claude Code + Codex team patterns (#66591); `AGENTS.md` support (#31005, 557👍). |
| **Persistent, session-spanning permissions** | Copilot CLI, Claude Code, OpenCode | Directory allow-lists (#3050, 14👍); folder-approval propagation (#112103); runtime enforcement of subagent model overrides (#51071). |
| **MCP lifecycle reliability** | Copilot CLI, OpenCode, Gemini CLI | Retry/backoff on transient 5xx (#4466); surfacing malformed MCP replies (#77243); wildcard policy patterns (#30848). |
| **Long-session correctness** | Pi, Gemini CLI, Claude Code | Bounded compaction state (#11297); AST-aware context reduction (#22745); compaction churn (#119868). |

---

## 4. Differentiation Analysis

**Claude Code** — *Enterprise-adjacent power users.* Broadest issue surface, deepest business-workflow penetration (Amazon Ads, KDP, Gmail connector). Its pain points are those of a tool already embedded in revenue-generating workflows: blanket site blocks, silent capacity loss, permission friction. Positioning: **the incumbent with the most to lose from reliability debt.**

**OpenAI Codex** — *Cross-platform, subscription-tier developers.* Distinctive focus on **connectivity reliability** (WebSocket reconnect loops) and **Windows desktop regressions**. Strongest demand signal in the set for cross-device continuity (#21803, 72👍). Positioning: **premium subscription whose value perception is being eroded by billing/routing opacity.**

**Gemini CLI** — *Correctness and sandboxing purists.* Uniquely focused on **subagent observability and termination semantics** (#22323) plus a dense cluster of sandbox/policy fixes. Highest PR throughput in the window (10), suggesting a maintainer team actively closing correctness gaps. Positioning: **the most engineering-disciplined tracker of the group.**

**GitHub Copilot CLI** — *IDE/enterprise-integrated developers.* Iteration is **release-driven, not PR-driven** (0 PRs, 2 patches). Focus is Fusion robustness, extension resilience, and ACP/editor integration. Notable security-adjacent gap: subagent bypass of `preToolUse` hooks (#5874). Positioning: **stabilizing an integration-heavy product; governance layer needs attention.**

**OpenCode** — *Plugin ecosystem and desktop/Rune UX.* Shipped the only **major release** (v2.7.0) with Code Mode API access. Strong community PR velocity (10 PRs, many filed-and-fixed within 48h). Positioning: **fastest-moving iteration loop; a platform maturing toward plugin ergonomics.**

**Pi** — *Self-hosters and desktop-shell builders.* The only tool with a **thriving third-party GUI ecosystem** (PI Desk, PiTask, Pippa, Odea). Long-running Windows thread (#7547, 108 comments) and self-hosting auth requests signal a distinct audience. Positioning: **the RPC-first, bring-your-own-client tool.**

**Qwen Code** — *CI/enterprise managed-agent infrastructure.* Dominated by **CI flakiness and managed-agent hardening** — bot-filed trackers generate enormous comment volume (400-comment CI thread). Positioning: **infrastructure-grade tooling where process maturity (CI speed, security responsiveness) is the current bottleneck.**

---

## 5. Community Momentum & Maturity

**Momentum (engagement intensity):**
1. **Claude Code** — highest absolute engagement; loudest single signals (403👍, 557👍).
2. **OpenAI Codex** — high engagement concentrated on reliability and billing trust.
3. **Qwen Code** — high *volume* but much of it CI-noise; real signal is thinner.
4. **Pi** — moderate issue traffic but the **most active Discussions ecosystem** (7+ Show-and-tell posts).
5. **Gemini CLI** — high PR velocity; disciplined, lower-drama.
6. **OpenCode** — highest release+PR cadence; rapid issue-to-fix turnaround.
7. **Copilot CLI** — steady issue flow, zero PR flow; release-gated iteration.

**Maturity signals:**
- **Most mature (embedded, now paying reliability debt):** Claude Code, Codex.
- **Rapidly iterating (feature velocity high):** OpenCode, Gemini CLI.
- **Platform-forming (ecosystem emerging):** Pi, OpenCode.
- **Process-maturing (infra/CI focus):** Qwen Code, Copilot CLI.

**Key insight:** The tools with the *most* community engagement are not the ones iterating fastest — they are the ones **absorbing the operational cost of scale**. OpenCode and Gemini CLI show the healthiest ratio of engagement-to-resolution.

---

## 6. Trend Signals

**For technical decision-makers, five industry-level signals stand out:**

1. **Trust is the new battleground.** Across every tool, the top complaints are not missing features but *dishonest or silent behavior*: agents reporting success on failure, premium models silently swapped, user text swallowed into reasoning regions, capacity lost without warning. **Vendors that ship verifiable status and billing transparency will win loyalty disproportionate to the engineering cost.**

2. **Cost control is a first-class product surface.** Banked resets, configurable timing, token-waste telemetry, and credit-limit enforcement appear in four of seven tools. Developers are treating token budgets like cloud spend — and demanding the same governance.

3. **Interoperability is consolidating around three conventions.** `AGENTS.md` (config), ACP (agent-to-agent), and MCP (tool access) are becoming de facto standards. Tools that **embrace rather than block** these (e.g., Copilot CLI's opt-out request #1845 shows the friction) will benefit from network effects.

4. **Long-session correctness is the unsolved hard problem.** Compaction drift, unbounded state growth, orphaned processes, and stream-state corruption all manifest as *"works in hour 1, degrades in hour 8."* No tool has solved this; it is the highest-value open engineering problem.

5. **Windows and Linux headless are second-class citizens.** Windows desktop regressions dominate Codex and Pi; Linux `serve --service` deadlocks dominate OpenCode. **Cross-platform parity is a latent competitive differentiator** for whichever vendor invests first.

6. **The plugin/extension layer is where differentiation is moving.** Pi's third-party GUI ecosystem, OpenCode's plugin permission model, and Gemini CLI's skill-invocation fixes all point the same way: **the CLI is becoming a runtime, and the ecosystem builds on top.** Tools that expose clean RPC/extension surfaces early will capture the long tail of community innovation.

**Bottom line for developers:** Choose tools by *operational honesty and long-session reliability*, not feature checklists — the feature gap has closed, and the trust gap has opened.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-30 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by discussion attention)

| # | Skill / PR | What it does | Discussion highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Builds MCP servers; fix adapts to `mcp>=2.0.0` API rename (`streamable_http_client`) and custom header handling via `create_mcp_http_client` | Compatibility breakage with MCP v2; header config no longer a direct kwarg | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Meta-skill for authoring/validating skills; fixes trigger-eval isolation + Windows/runtime failures | False misses in trigger scoring; per-worker probe contention; subprocess `select()` broken on Windows | OPEN |
| 3 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Converts Notion specs into actionable tasks with acceptance criteria; audits resumes quantitatively | Bundled dual-skill submission; workflow-automation demand signal | OPEN |
| 4 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro game dev in Python (pixel art, sprites, tilemaps, sound, input timing) | Long-running thread (Mar→Dec); fits `example-skills` marketplace | OPEN |
| 5 | **webapp-testing** — [PR #2045](https://github.com/anthropics/skills/pull/2045) & [PR #1980](https://github.com/anthropics/skills/pull/1980) | Browser testing harness; fixes orphaned dev servers and removes `shell=True` (CWE-78) | Two competing fixes for the same script; process-group kill vs. injection hardening | OPEN |
| 6 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Spreadsheet recalc; resolves worksheet-scoped defined names/aliases in `external_links_at_risk` | False negatives on indirect external refs; pairs with Windows crash issue #1120 | OPEN |
| 7 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) & [PR #1734](https://github.com/anthropics/skills/pull/1734) | Document editing; LibreOffice timeout→error + post-write revision-mark verification; orphaned comment detection | Correctness of "success" reporting; output validation | OPEN |
| 8 | **slack-gif-creator / web-artifacts-builder / pdf / mcp-builder** (AdityaxDeore batch) — [#2215](https://github.com/anthropics/skills/pull/2215), [#2214](https://github.com/anthropics/skills/pull/2214), [#2212](https://github.com/anthropics/skills/pull/2212), [#2211](https://github.com/anthropics/skills/pull/2211) | A single contributor's multi-skill bugfix sweep: ndarray→RGB conversion, dependency pinning, `/Kids` field retention, incomplete eval handling | High-volume, low-comment pattern; suggests a "fixer" contributor archetype | OPEN |

> Note: comment counts for PRs are reported as `undefined` in the dataset; ranking above reflects thread recency, breadth of touched files, and cross-references to Issues.

---

## 2. Community Demand Trends (from Issues)

1. **Trust & namespace security** — [Issue #492](https://github.com/anthropics/skills/issues/492) (48 comments): community skills shipping under `anthropic/` namespace impersonate official skills. Highest-engagement issue in the repo.
2. **Enterprise sharing / org libraries** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): users want in-org skill sharing instead of manual `.skill` file exchange via Slack.
3. **Skill evaluation reliability** — [#556](https://github.com/anthropics/skills/issues/556) (0% trigger rate), [#1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-match UUIDs), [#1383](https://github.com/anthropics/skills/issues/1383) (silent benchmark failures). A cluster of eval-correctness complaints.
4. **Context-window discipline** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens in one tool call. Demand for lazy/streamed skill loading.
5. **Platform hygiene** — [#189](https://github.com/anthropics/skills/issues/189) duplicate skills across plugins, [#1120](https://github.com/anthropics/skills/issues/1120) Windows `AF_UNIX` crash, [#62](https://github.com/anthropics/skills/issues/62) lost user skills.
6. **Workflow/agent-quality skills** — proposals for [compact-memory (#1329)](https://github.com/anthropics/skills/issues/1329), [reasoning quality gates (#1385)](https://github.com/anthropics/skills/issues/1385), [agent-governance (#412)](https://github.com/anthropics/skills/issues/412).
7. **Account/data portability** — [#1143](https://github.com/anthropics/skills/issues/1143) (22 👍): email change to prevent workspace data loss.

**Emerging direction summary:** demand is shifting from *"add more skills"* toward **skill lifecycle infrastructure** — secure distribution, org-wide sharing, reliable trigger evaluation, and context-budget control.

---

## 3. High-Potential Pending Skills (active, unmerged)

| Skill | PR | Signal |
|---|---|---|
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | Smart-contract static analysis + TON Merkle anchoring; Web3 niche |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with TTS voiceover via Marp; zero-cost pipeline |
| **pyxel** | [#525](https://github.com/anthropics/skills/pull/525) | Longest-lived open PR (9+ months), still updating Dec 2026 |
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | Bridges PM tools → executable tasks |
| **mcp-builder v2 compat** | [#1742](https://github.com/anthropics/skills/pull/1742) | Blocks anyone on `mcp>=2.0.0`; high merge urgency |
| **webapp-testing hardening** | [#2045](https://github.com/anthropics/skills/pull/2045) / [#1980](https://github.com/anthropics/skills/pull/1980) | Duplicate-scope PRs; likely one lands, one closes |
| **academy-guide URL fix** | [#1730](https://github.com/anthropics/skills/pull/1730) | Trivial dead-link repair; low-risk merge candidate |
| **algorithmic-art `wrapAround()`** | [#1977](https://github.com/anthropics/skills/pull/1977) | Small correctness fix, ties to Issue #1897 |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is no longer new skill *ideas* but trustworthy skill *infrastructure* — secure namespacing, reliable trigger evaluation, and org-level distribution — because trust and correctness bugs, not missing features, are what block adoption.**

---

*All links point to `github.com/anthropics/skills`. PR comment counts were reported as `undefined` in the source snapshot; rankings use recency, cross-issue references, and file-touch breadth as proxies for attention.*

---

# Claude Code Community Digest — 2026-12-30

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker remains highly active with 50 updated threads. The dominant story continues to be **Claude in Chrome blocking amazon.com** (#114233), now at 297 comments and 403 👍 — the single loudest signal in the repo. A second cluster of high-engagement items centers on **cost/limit controls** (#120099 "Resets disappeared", #76272 configurable resets) and the long-running **AGENTS.md interoperability** request (#31005, 557 👍).

## 2. Releases

None in the last 24h.

## 3. Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — *Claude in Chrome blocks all of amazon.com since 2026-12-05.* A hard regression on a mainstream domain (Amazon Ads, KDP, product pages) affecting a real business workflow. **297 comments / 403 👍** — the most-engaged issue in the tracker and the clearest platform-blocking regression this cycle.
2. **[#31005](https://github.com/anthropics/claude-code/issues/31005)** — *Support for `AGENTS.md` and `.agents/skills/`.* Open since March 2026 with no official response; **557 👍** makes it the highest-signal feature request. It's a cross-tool interoperability ask (Codex/Cursor-style conventions).
3. **[#120099](https://github.com/anthropics/claude-code/issues/120099)** — *Resets disappeared.* Users report losing weekly reset behavior under a "cost" area label (64 comments). Directly tied to paid-plan value perception and limits trust.
4. **[#95326](https://github.com/anthropics/claude-code/issues/95326)** — *Claude in Chrome blocks reddit.com since 2026-09-18.* A three-month-old sibling of #114233, suggesting a systemic pattern in site safety restrictions rather than a one-off.
5. **[#76272](https://github.com/anthropics/claude-code/issues/76272)** — *Configurable weekly limit reset timing / banked resets.* Community explicitly compares to Codex's UX; 69 👍 and growing frustration over undirected budget consumption.
6. **[#105770](https://github.com/anthropics/claude-code/issues/105770)** — *Android sign-in fails on rooted/unlocked devices (HTTP 400 from `/auth/verify_google_mobile`).* Play Integrity rejection locks out a legitimate developer segment; nitpicky but persistent (43 comments).
7. **[#120261](https://github.com/anthropics/claude-code/issues/120261)** — *Subagents rewrite full context after 5-min pause with no warning.* Silent paid-capacity loss on Ultra plan; a concrete cost-transparency complaint filed deliberately before the holidays.
8. **[#108742](https://github.com/anthropics/claude-code/issues/108742)** — *`[bio]` safeguard over-triggers on routine molecular generative model research.* Model-level refusal/interference on legitimate research work; Sonnet passes where Opus/Fable stop — inconsistency is the key complaint.
9. **[#94247](https://github.com/anthropics/claude-code/issues/94247)** — *Gmail connector rewrites URLs in message bodies into Google redirect links.* Silent data transformation in a connector users trust for drafts; a correctness bug with security-adjacent side effects.
10. **[#119868](https://github.com/anthropics/claude-code/issues/119868)** — *Opus 5.6 expands work beyond the request; compactions up 33→79/day.* A model-behavior regression with measurable productivity cost, echoed by #120261 and the broader "do less than asked" theme.

## 4. Key PR Progress

1. **[#121251](https://github.com/anthropics/claude-code/pull/121251) [OPEN]** — *Issue bots: restrict triage/dedupe to helper scripts only.* Hardens internal automation with hook-enforced allowlists (`gh.sh`, label/comment scripts). Notable as infrastructure for maintaining this very tracker.
2. **[#43180](https://github.com/anthropics/claude-code/pull/43180) [CLOSED]** — *Docs: fix plugin-dev reference links.* Repairs broken `CONTRIBUTING.md` and `LICENSE` links in nested plugin-dev docs.
3. **[#59151](https://github.com/anthropics/claude-code/pull/59151) [CLOSED]** — *fix(hookify): map prompt patterns to `user_prompt`.* Fixes legacy `event: prompt` rules that never matched the actual `UserPromptSubmit` payload, with regression coverage.

*(Only three PRs were updated in the last 24h; the section is intentionally short rather than padded.)*

## 5. Hot Discussions

No Discussion data provided — section omitted.

## 6. Feature Request Trends

Three clear directions dominate:

- **Cost & limit control:** users want configurable reset timing, banked/on-demand resets, and visibility into subagent cache/context behavior (#76272, #120099, #120261). The Codex comparison appears repeatedly.
- **Standards interoperability:** `AGENTS.md` + `.agents/skills/` support (#31005) is the highest-voted unaddressed request; split-view UI (#113972) and local-only chat links (#112138) reflect a desire for more conventional editor ergonomics.
- **Multi-session & desktop orchestration:** inheriting repo trust into child/parallel sessions (#113044), coordinating heavy local builds across sessions (#101193), and CLI access to Remote Control sessions (#119679) all point to power users pushing the agent model toward fleet management.

A smaller recurring ask: per-session environment control (`/session-env`, #120935) and a push-notification surface for scheduled jobs (#120138).

## 7. Developer Pain Points

- **Blanket site blocks in Claude in Chrome.** Two long-lived threads (#114233, #95326) show "safety restrictions" being applied per-domain with no appeal path or per-site opt-out — a serious usability cliff for anyone using the browser agent for real work.
- **Silent paid-capacity loss.** Subagent cache expiry with no warning (#120261), disappearing resets (#120099), and inexplicable compaction growth (#119868) erode trust in metered plans.
- **Permission/trust friction in the desktop app.** Repeated folder approvals for worktrees despite trusted parents (#112103, #113044) — trust simply doesn't propagate the way users expect.
- **Silent data transformation.** The Gmail connector URL rewriting (#94247) and destructive Skill arg substitution against `$N` literals (#79859) show harness-level substitutions corrupting user content.
- **Over-broad skill/agent loading.** Post-2.1.349, skills load from sibling repos with no access-only mode (#118452) and env removals don't propagate to daemon sessions (#85116) — a permissions-model gap that's both a correctness and security concern.
- **Safeguard false positives on legitimate research.** #108742 illustrates model-class inconsistency where a weaker model succeeds and a stronger one refuses — hard to debug and expensive to route around.

---

*Digest compiled from `github.com/anthropics/claude-code` issue/PR activity updated 2026-12-29/30. Issue counts reflect the top 30 of 50 items by comment volume; absence of a thread here does not imply low impact.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-30

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but community activity remains intense: **connectivity and rate-limit reliability** dominate the issue tracker, with the top-threaded issue (#18960, 65 comments) describing a persistent WebSocket reconnect loop. A second cluster of complaints centers on **model routing/billing transparency** (gpt-6.3-astra vs. gpt-5.6-luna) and **Windows desktop app regressions** (sidebar duplication, org-settings failures, computer-use deadlocks). Meanwhile, the Discussions board shows a strong "build-your-own tooling" trend, with numerous Show-and-tell posts about MCP servers, session recovery, and multi-agent orchestration.

---

## 2. Releases

*No new releases in the last 24 hours.*

---

## 3. Hot Issues

1. **[#18960](https://github.com/openai/codex/issues/18960) — Frequent reconnect loop in Codex App (65 comments, 57 👍)**  
   The most-engaged issue today. WebSocket closes before `response.completed`, forcing repeated reconnects. High upvote count signals this is a widespread reliability blocker, not an edge case.

2. **[#48324](https://github.com/openai/codex/issues/48324) — Windows Desktop: "Unable to load organization settings" (56 comments)**  
   Codex fails before the composer loads on Windows desktop, while Web + CLI work fine. The fact that the failure occurs *before* session creation means users can't even submit feedback from the app — a serious onboarding blocker.

3. **[#56600](https://github.com/openai/codex/issues/56600) — Android Codex Remote pairing fails (25 comments)**  
   Both QR and manual pairing codes fail for remote sessions. Cross-device/remote workflows are a recurring theme, and this blocks the mobile-remote use case entirely.

4. **[#70670](https://github.com/openai/codex/issues/70670) — Billing mismatch: billed as gpt-6.3-astra, served gpt-5.6-luna (22 comments, 17 👍)**  
   A serious trust issue: users report being charged for a premium model while receiving a cheaper one. High upvotes reflect community concern about billing transparency.

5. **[#21803](https://github.com/openai/codex/issues/21803) — Cross-device sync for Projects and Chats (22 comments, 72 👍)**  
   The highest-upvoted issue in this batch. Users want continuity across Macs with the same account. This is a clear, high-demand feature request, not a bug.

6. **[#67815](https://github.com/openai/codex/issues/67815) — 84% of turns fail with "Request blocked" on gpt-6.3-astra (19 comments)**  
   Persistent-mode reliability on Astra is severely degraded. Combined with #18960 and #38638, this points to systemic streaming/connectivity problems.

7. **[#38495](https://github.com/openai/codex/issues/38495) — Code-mode `exec` silently degrades into polling loop, 34.6M tokens burned (14 comments)**  
   A costly failure mode: long-running commands have no completion push, forcing the model to poll and burn tokens. Directly impacts rate limits and cost — a high-value fix target.

8. **[#68973](https://github.com/openai/codex/issues/68973) — Usage exhaustion locks existing conversations (14 comments)**  
   Plus-tier users report that hitting limits locks *existing* conversations and disables Instant mode. This is a UX/policy complaint with repeated reports.

9. **[#70973](https://github.com/openai/codex/issues/70973) — Windows Skydive self-deadlock: SendInput blocks all mouse injection (9 comments)**  
   A low-level computer-use bug where the agent's own mouse hook deadlocks the session until reboot. Niche but severe for the computer-use feature set.

10. **[#38986](https://github.com/openai/codex/issues/38986) — Auto-review Guardian threads appear as duplicate sidebar tasks (8 comments)**  
    A desktop regression that pollutes the project sidebar with internal threads. Related to #38780 (subagent threads as top-level conversations), suggesting a broader session-surfacing bug.

---

## 4. Key PR Progress

Only two PRs were updated in the last 24 hours, so the "top 10" is limited to what's available; I've included both plus context on their significance.

1. **[#71114 (CLOSED)](https://github.com/openai/codex/pull/71114) — Add file checkpoints to the TypeScript SDK**  
   Adds `runWithFileCheckpoint` to snapshot selected files, preserving uncommitted edits and leaving Git index/history untouched. Directly relevant to the "undo a turn without losing drafts" pain point echoed in Discussions (#71550 KeepMine).

2. **[#15595 (OPEN)](https://github.com/openai/codex/pull/15595) — Expose network approval parent item ids in app-server**  
   Adds typed `parentToolItemId` and a stable `reviewId` for guardian review notifications, with `targetItemId` kept as a deprecated alias. Improves app-server consumers' ability to correlate approvals — relevant to the Guardian/auto-review issues above.

*Note: With only 2 PRs in the window, no further PRs can be summarized.*

---

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264) — Keeping long-running Codex conversations on track** (10 comments)  
  Proposes mechanisms to maintain direction across many-turn exploratory sessions.
- **[#70997](https://github.com/openai/codex/discussions/70997) — Improving long-term project knowledge and user control** (4 comments)  
  Requests better persistence of AGENTS.md knowledge and more user control over project context.

### Q&A
- **[#66591](https://github.com/openai/codex/discussions/66591) — Building a reliable autonomous engineering team with Claude Code + Codex** (45 comments, ANSWERED)  
  The most-commented discussion today; community shares patterns for coordinating two coding agents.
- **[#69050](https://github.com/openai/codex/discussions/69050) — What do you do while a long agent task is running?** (7 comments)  
  Practical workflow question surfacing demand for notifications/pagers (see #71507, #71647).
- **[#71356](https://github.com/openai/codex/discussions/71356) — Codex CLI in mainland China with DeepSeek/Ollama?** (4 comments)  
  Highlights regional access barriers and demand for alternative-model backends.
- **[#71629](https://github.com/openai/codex/discussions/71629) — Resolving pending moderation metadata in app-server** (2 comments)  
  Technical question about `turn/moderationMetadata` and null `moderation` semantics.

### Show and tell
- **[#70421](https://github.com/openai/codex/discussions/70421) — Dogflooded v1.8.0** (9 comments)  
  Zero-dependency MCP server for AST slicing and context compression to cut token bloat.
- **[#49129](https://github.com/openai/codex/discussions/49129) — Codex CLI goes fullscreen** (9 comments, 5 👍)  
  Official post from an OpenAI contributor on the new fullscreen TUI default.
- **[#71613](https://github.com/openai/codex/discussions/71613) — Spool: open-source software factory** (1 comment)  
  Shared queue + resource monitoring across Codex and other agents.
- **[#71550](https://github.com/openai/codex/discussions/71550) — KeepMine** (1 comment)  
  Preview undoing one earlier turn while preserving later edits — directly complements PR #71114.
- **[#71507](https://github.com/openai/codex/discussions/71507) — SmartReminder** (1 comment)  
  Physical pager for Codex approval notifications; addresses the "waiting" pain point.

---

## 6. Feature Request Trends

Distilled from Issues and Discussions, the most-requested directions are:

1. **Cross-device / cross-session continuity** — Sync Projects and Chats across machines (#21803, 72 👍), mobile navigation parity (#67398), and remote pairing (#56600). This is the single strongest demand signal.
2. **Transparent, trustworthy billing and routing** — Users want to know which model they're actually served and how usage is counted (#70670, #69659, #68973).
3. **Reliable streaming and connectivity** — Reconnect loops, WebSocket stalls, and "Request blocked" errors (#18960, #38638, #67815) are the top reliability theme.
4. **Safer undo / checkpointing** — Preserve hand edits while reverting agent turns (PR #71114, KeepMine #71550).
5. **Enterprise & self-hosted support** — GHE.com support (#12691, 24 👍), global context overrides for Cloud (#49719), and alternative backends (#71356).
6. **IDE/UI ergonomics** — VS Code sidebar toggle (#35998), microphone toggle for audio models (#67549), and macOS local/cloud selector restoration (#65153).
7. **Notification & approval tooling** — Pagers and reminder apps (#71507, #71647) reflect demand for out-of-band approval signaling.

---

## 7. Developer Pain Points

- **Connectivity instability is the #1 frustration.** Multiple high-comment issues (#18960, #38638, #67815) describe streaming failures, reconnect loops, and blocked requests. The removal of the WebSocket opt-out flag (#38638) removes a workaround, intensifying complaints.
- **Windows desktop is disproportionately broken.** Org-settings failures (#48324), sidebar duplication (#38986, #38780), auth/token issues (#65841, #53726), and computer-use deadlocks (#70973, #70880) form a dense cluster. Windows users appear to be a second-class platform in the current build.
- **Cost and token waste from silent degradations.** The `exec` polling loop (#38495, 34.6M tokens) and context-compaction churn from WAV results (#70536) show that internal inefficiencies directly burn user quotas — compounding rate-limit frustration.
- **Billing/quality mismatch erodes trust.** Reports that Astra-via-subscription underperforms Astra-via-API (#69659) and that premium models are silently swapped (#70670) fuel skepticism about the subscription tier's value.
- **Rate-limit UX is punitive.** Locking *existing* conversations and disabling Instant mode after exhaustion (#68973) turns a soft limit into a hard workflow blocker.
- **Session/history management is noisy.** Internal Guardian and subagent threads leaking into the user-facing sidebar (#38986, #38780) makes it hard to find real work.
- **Documentation gaps.** AGENTS.md loading semantics (`project_doc_max_bytes`) remain undocumented (#37956), even as users rely on them heavily.

*Overall: reliability (especially Windows and streaming), billing transparency, and cross-device continuity are the three areas where developer frustration is most concentrated and where fixes would yield the highest community goodwill.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-30

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remained intense, dominated by **subagent correctness and observability** concerns. The top-traffic issue (#22323) exposes a silent failure mode where a subagent hitting `MAX_TURNS` is still reported as `GOAL` success — a trust-eroding bug for anyone relying on agent status signals. In parallel, a wave of `tar` dependency bumps and several closed security/sandbox fixes (#30841, #30850) indicate ongoing hardening of the CLI's execution and policy layers.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** — *Subagent recovery after MAX_TURNS reported as GOAL success* (14 comments, p1). The `codebase_investigator` subagent claims `status: "success"` despite hitting its turn limit before doing any analysis. Highest-engagement issue today; erodes confidence in agent termination reporting.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)** — *Zero-dependency OS sandboxing & post-execution intent routing* (9 comments). Proposes letting Gemini 3 lean into its native bash affinity while keeping sandboxing intact. Large-effort enhancement with clear architectural ambition.

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)** — *Browser agent session takeover and lock recovery* (8 comments). Current fail-fast behavior on locked browser profiles blocks persistent-session workflows; requests automatic recovery.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** — *EPIC: Impact of AST-aware file reads, search, and mapping* (7 comments). Tracks whether AST tooling can cut wasted turns and token noise in codebase exploration.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** — *Gemini doesn't use skills/subagents enough* (7 comments). Anecdotal but widely felt: the model rarely invokes registered skills without explicit instruction, undermining the skills ecosystem.

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** — *Browser subagent fails on Wayland* (5 comments, p1). Linux/Wayland users report browser agent termination with `GOAL` despite failure — another status-reporting inconsistency.

7. **[#29842](https://github.com/google-gemini/gemini-cli/issues/29842)** — *Connection cut after functionCall leaves orphaned functionResponse* (4 comments). Tool executes while history rolls back, producing inconsistent session state on stream interruption.

8. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)** — *Model creates tmp scripts in random spots* (4 comments). Shell-only workflows scatter edit scripts across directories, complicating clean commits.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** — *Agent should stop/discourage destructive behavior* (4 comments). Reports of `git reset`/`--force` usage where safer alternatives exist; safety-adjacent priority.

10. **[#29043](https://github.com/google-gemini/gemini-cli/issues/29043)** — *Shell exit-code mapping checks `!== undefined` on `number | null`* (3 comments, p1). Small but high-impact type bug: signal-killed processes are misreported because `null !== undefined` is true.

## 4. Key PR Progress

1. **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** (CLOSED) — Eliminates local-output false positives in `findUntrustedFlags` without weakening YOLO, Build File Protection, or command-substitution guards.

2. **[#30850](https://github.com/google-gemini/gemini-cli/pull/30850)** (CLOSED, p1) — Fixes backgrounded shell commands being misreported as sandbox denials, which previously triggered duplicate command execution.

3. **[#30846](https://github.com/google-gemini/gemini-cli/pull/30846)** (CLOSED) — `--output-format stream-json` now correctly reports nonzero shell exit codes instead of emitting successful `tool_result`s.

4. **[#30848](https://github.com/google-gemini/gemini-cli/pull/30848)** (CLOSED) — Adds support for documented `mcp_*_<tool>` wildcard patterns in the PolicyEngine, enabling cross-server MCP policy rules.

5. **[#30847](https://github.com/google-gemini/gemini-cli/pull/30847)** (CLOSED) — Preserves CRLF line endings in `write_file` diffs and rewind metadata, fixing `/rewind` smart-revert on Windows-style files.

6. **[#30844](https://github.com/google-gemini/gemini-cli/pull/30844)** (CLOSED) — Fixes telemetry JSON serialization replacing reused arrays with `"[Circular]"`, preserving histogram data.

7. **[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)** (CLOSED) — `gemini --resume` no longer deletes the resumed session's plans, task tracker, and tool outputs (regression since v0.63.0).

8. **[#31008](https://github.com/google-gemini/gemini-cli/pull/31008)** (OPEN) — Sandbox denial handling now reads full paths containing spaces or non-ASCII characters, avoiding overly broad directory access requests.

9. **[#31000](https://github.com/google-gemini/gemini-cli/pull/31000)** (OPEN) — Fixes embedded WASM build paths leaking absolute build directories into published bundles (`@google/gemini-cli` 0.74.1).

10. **[#30969](https://github.com/google-gemini/gemini-cli/pull/30969)** (CLOSED) — Corrects `argsPattern` generation so narrowed tool approvals ("always allow this file") match `stableStringify` output properly.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Subagent observability & control**: `/chat share` visibility for subagent trajectories ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), backgroundable local agents via Ctrl+B ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), and subagent eval infrastructure ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)).
- **Token-frugal context management**: AST-aware reads/search ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and "Tactful Extraction" surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Persistent task tracking**: replacing in-context `WriteToDo` with file-based CRUD ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Safety guardrails**: discouraging destructive git/DB operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) and per-workspace policy scoping ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).
- **Agent self-awareness**: accurate CLI flags, hotkeys, and self-execution knowledge ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## 7. Developer Pain Points

- **Misleading success signals**: Multiple issues (#22323, #21983) show subagents reporting `GOAL`/`success` after hitting limits or failing outright — the single most damaging trust issue today.
- **Sandbox/policy friction**: False-positive untrusted-flag detection and backgrounded commands misread as denials (#30841, #30850) interrupt YOLO/AUTO_EDIT workflows.
- **Session state loss**: `--resume` deleting artifacts (#30840) and orphaned `functionResponse` after stream drops (#29842) create inconsistent, hard-to-debug sessions.
- **Skill/subagent underuse**: Registered skills go uninvoked without explicit prompting (#21968), limiting the value of custom agent setups.
- **Workspace pollution**: Temp script sprawl (#23571) and interactive-prompt hangs (e.g., vite scaffolding, [#22465](https://github.com/google-gemini/gemini-cli/issues/22465)) disrupt clean automation.
- **Tool-count scaling**: 400 errors with >128 tools in scope ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) pressure users into manual tool curation.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-30

## 1. Today's Highlights

Two patch releases (`v1.0.130-18` and `v1.0.130-17`) landed, continuing the stabilization push around Copilot Fusion, conversation compaction, and extension loading. Issue activity remains very high (22 items updated in 24h), with a notable cluster of new triage reports around the SDK/runtime layer: cloud session timeouts, zombie process leaks, and MCP connector gaps. Community attention is also converging on a long-standing rendering bug (#4735) where user-facing assistant text is silently swallowed into the collapsed "Thought for Ns" region.

## 2. Releases

**v1.0.130-18** — Fixed
- Prevented repeated automatic conversation compaction across consecutive turns when freed context space is too small.
- Copilot Fusion subagents no longer reuse models already rejected as unsupported in the session.
- Copilot Fusion reviews no longer pause for permission prompts when inspecting.
- (Release notes appear truncated.)

**v1.0.130-17** — Improved & Fixed
- Copilot Fusion now begins processing the first prompt faster when routing to a supported GPT model.
- Healthy extensions now start in new/resumed sessions even when an installed plugin has invalid manifest JSON.
- Autopilot stops immediately once the session's AI credit limit is reached.

> Takeaway: this cycle is almost entirely about **Fusion robustness and extension resilience**, not new features.

## 3. Hot Issues

1. **[#4735](https://github.com/github/copilot-cli/issues/4735) — Assistant text reclassified as reasoning (OPEN, 👍5)**  
   Substantial user-facing text before a tool call is folded into the collapsed "Thought for Ns" region and never shown. High impact on trust/readability; 5 upvotes and 5 comments signal broad reproduction.

2. **[#3050](https://github.com/github/copilot-cli/issues/3050) — Persistent directory allow list (CLOSED, 👍14)**  
   The most-upvoted issue in this batch. Users are tired of re-approving directories every session. Closed status suggests progress — worth watching for the fix to land in a release.

3. **[#4466](https://github.com/github/copilot-cli/issues/4466) — Remote MCP transient 5xx kills server for the session (OPEN)**  
   A single 502 on `initialize` permanently disables the MCP server with no retry/backoff. Classic reliability gap for HTTP MCP users.

4. **[#5876](https://github.com/github/copilot-cli/issues/5876) — Runtime never reaps bash shells (~1,940 zombies in 15h) (OPEN, triage)**  
   Fork failures with `EAGAIN` after zombie accumulation. Serious resource-leak bug affecting the SDK/desktop runtime path.

5. **[#5877](https://github.com/github/copilot-cli/issues/5877) — Cloud session via SDK times out (~65s) (OPEN, triage)**  
   `remote sandbox ... CLI host did not connect in time`. Blocks SDK-based cloud workflows end-to-end.

6. **[#5873](https://github.com/github/copilot-cli/issues/5873) — Fusion High judge exhausts 4,096-token budget on reasoning (OPEN, triage)**  
   All three Luna judge attempts returned `finishReason=length`, yielding `invalid_output` after ~100s. Directly relevant to the Fusion fixes shipping this week.

7. **[#1845](https://github.com/github/copilot-cli/issues/1845) — Disable Claude Code compatibility loading (OPEN, 👍6)**  
   Users running Copilot CLI and Claude Code side-by-side want isolation between `.claude/` agent/skill auto-loading. Steady upvote accumulation.

8. **[#5776](https://github.com/github/copilot-cli/issues/5776) — BYOK reasoning effort UI/API desync (OPEN)**  
   `/model` updates the UI but stale `reasoning.effort` is still sent to the provider. Quiet but correctness-critical for BYOK users.

9. **[#3604](https://github.com/github/copilot-cli/issues/3604) — Windows-1252 files rewritten as UTF-8 (OPEN, 👍3)**  
   Encoding corruption on edit, with the model then attempting script-based reverts. Long-lived (since May) and still unresolved.

10. **[#5879](https://github.com/github/copilot-cli/issues/5879) — Billing-locked account blocks ALL local stdio MCP servers (OPEN, triage)**  
    Misreported as "blocked by the managed policy." Confusing failure mode with entitlement edge cases.

Honorable mentions: [#5713](https://github.com/github/copilot-cli/issues/5713) (Enter ignored on tall permission prompts — terminal stuck), [#5874](https://github.com/github/copilot-cli/issues/5874) (hooks skipped for subagents under `COPILOT_ALLOW_ALL=true` — a **security-relevant** trust boundary gap).

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. This section is omitted per data availability.

## 5. Hot Discussions

No discussion data was provided for this period. Section omitted.

## 6. Feature Request Trends

Distilled from the issue set:

- **Persistent, session-spanning configuration** — directory allow lists (#3050), trusted folders that apply uniformly to subagents (#5874).
- **Isolation between AI CLI tools** — opt-out of Claude Code compatibility loading (#1845).
- **MCP reliability & lifecycle** — retry/backoff for transient failures (#4466), correct disable-state persistence (#5872), entitlement handling (#5879), connector parity in SDK sessions (#5868).
- **ACP / editor integration completeness** — model lists in `session/new` (#5869), Next Action Prediction via `prompt_suggestions_update` (#5875).
- **BYOK fidelity** — reasoning effort actually applied to requests (#5776), reasoning-effort caps after model switches (#5871).

## 7. Developer Pain Points

Recurring frustrations across the last 24h of activity:

1. **Rendering fidelity failures** — user-visible output disappearing (#4735), prompts becoming unusable when taller than the terminal (#5713). Both erode day-to-day trust.
2. **Session-scoped state that should persist** — directory approvals, MCP server health, disabled connectors. Users repeatedly re-do work (#3050, #4466, #5872).
3. **Resource and lifecycle management in the SDK/runtime** — zombie shells (#5876), cloud sandbox startup failures (#5877), context-window reservation misconfiguration (#5722).
4. **Model/catalog inconsistency** — business-account model visibility (#5878), missing ACP model choices (#5869), reasoning-effort desyncs (#5776, #5871).
5. **Encoding safety** — silent conversion of Windows-1252 files to UTF-8 (#3604) remains a correctness and trust issue for multi-platform teams.
6. **Permission/hook consistency** — subagent bypass of `preToolUse` hooks (#5874) and incorrect entitlement error messaging (#5879) point to governance-layer gaps.

---

*Note: Release notes for v1.0.130-18 and v1.0.130-17 appear truncated in the source data; some bullet points may be incomplete.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-30

## 1. Today's Highlights

OpenCode **v2.7.0** shipped with the headline feature allowing Code Mode scripts to call allowlisted OpenCode API routes via `fetch("opencode:///api/...")`, gated behind a new `opencode_api` permission. The issue tracker remains dominated by a long-running Linux `serve --service` deadlock (#70743) and a cluster of v2 correctness bugs around context compaction, permission enforcement, and desktop/Rune rendering. A productive batch of community PRs landed today targeting audio attachments, duration formatting, emoji-safe truncation, and Code Mode parsing — many closing issues filed within the last 48 hours.

## 2. Releases

**v2.7.0** — [Release](https://github.com/anomalyco/opencode/releases)
- **Call OpenCode from Code Mode**: Scripts can now invoke allowlisted OpenCode API routes via `fetch("opencode:///api/...")`, governed by the new `opencode_api` permission. ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081))

Note: This release also appears to have introduced or carried forward a Rune caret-blink regression (#77261) and Myanmar script rendering issues (#77233), both filed within 24h of the tag.

## 3. Hot Issues

1. **[#70743](https://github.com/anomalyco/opencode/issues/70743) — Linux `serve --service` deadlocks ~2 min after start (13 comments)** — All ~22 threads park in `futex_do_wait` at 0% CPU, then enter a `port 49374 already in use` restart loop. This is the highest-traffic open issue and blocks headless/service deployments on Linux entirely.

2. **[#56862](https://github.com/anomalyco/opencode/issues/56862) — Subagents fail with context compaction (13 comments, 👍4)** — Agents reading large files blow past known context limits despite compaction, producing repeated `✗Compaction` failures. Core reliability concern for multi-agent workflows.

3. **[#54816](https://github.com/anomalyco/opencode/issues/54816) — TUI sends local Markdown links to HTTP-only browser opener (10 comments, 👍18)** — Highest-reacted issue in the set. Clicking local-file links in assistant replies fails outright; a small UX papercut with outsized community agreement.

4. **[#51071](https://github.com/anomalyco/opencode/issues/51071) — v2 subagent model overrides accepted without user authorization (8 comments, 👍12)** — The `model` argument on the subagent tool is enforced only by advisory prompt text, not runtime checks. A genuine trust/permission gap flagged as a security-adjacent concern.

5. **[#66354](https://github.com/anomalyco/opencode/issues/66354) — ACP client mode: drive external ACP agents from OpenCode (7 comments, 👍9)** — OpenCode already implements the ACP agent side; this requests the inverse, letting OpenCode orchestrate external ACP agents. Strong interest in interoperability.

6. **[#71923](https://github.com/anomalyco/opencode/issues/71923) — Expose composer/keyboard APIs for modal editing plugins (7 comments)** — Filed by the maintainer of `opencode-desktop-vim`, requesting hooks for Vim-style modal editing in Desktop Rune. Reflects a growing plugin ecosystem need.

7. **[#77261](https://github.com/anomalyco/opencode/issues/77261) — Web Remote ignores OS caret blink rate on 2.7.0 (3 comments)** — Rune's new `setCaretBlink` hook is pinned in 2.7.0 but never wired up. A fresh, concrete regression against the just-shipped release.

8. **[#77298](https://github.com/anomalyco/opencode/issues/77298) — Audio attachments replaced with error for AI SDK providers (2 comments)** — `ai-sdk` is missing from `AUDIO_APIS`, so declared audio inputs are silently replaced with an error string. Already has two fix PRs (#77301, #77299) filed the same day.

9. **[#77243](https://github.com/anomalyco/opencode/issues/77243) — Tool call waits 12 hours when local MCP server sends invalid reply (2 comments)** — Malformed MCP results (`NaN`, `null`, truncated JSON) are logged but never surfaced to the caller, causing a 12-hour hang. Serious failure-mode gap for MCP integrators.

10. **[#69370](https://github.com/anomalyco/opencode/issues/69370) — Projectless sessions with isolated scratch workspaces (3 comments, 👍3)** — Users want to start sessions without a project context, using isolated scratch dirs. A recurring workflow-flexibility request.

## 4. Key PR Progress

1. **[#77301](https://github.com/anomalyco/opencode/pull/77301) — fix(core): send audio attachments to AI SDK models** — Adds `ai-sdk` to `AUDIO_APIS`, closing #77298. (Also see the parallel [#77299](https://github.com/anomalyco/opencode/pull/77299) from the issue reporter.)

2. **[#77297](https://github.com/anomalyco/opencode/pull/77297) — feat(desktop): simplify plugin permissions, add Allow remote plugins** — Completes the revert of four remote-scoping PRs; Desktop GUI plugins now behave like server/TUI plugins locally, with an explicit remote opt-in.

3. **[#77300](https://github.com/anomalyco/opencode/pull/77300) — fix(tui): don't play done sound for interrupted sessions** — Fixes #57447 by marking interrupted sessions terminal without emitting the success chime.

4. **[#77296](https://github.com/anomalyco/opencode/pull/77296) — fix(util): truncate sub-minute durations below 60.0s** — Fixes #56883; the seconds branch now truncates to tenths like the minute/hour branches, with a boundary test.

5. **[#77293](https://github.com/anomalyco/opencode/pull/77293) — fix(core): keep @input examples in templates/comments as text** — Fixes #77287; Code Mode's scanner now only treats `@input` openers as directives when in code context.

6. **[#77291](https://github.com/anomalyco/opencode/pull/77291) / [#77290](https://github.com/anomalyco/opencode/pull/77290) — fix(core): keep emoji whole when cutting side thread titles** — Two competing fixes for #77288's lone-surrogate truncation bug, using `TextBoundary.head`.

7. **[#77292](https://github.com/anomalyco/opencode/pull/77292) — fix(core): wait past shutdown deadline for sqlite lock on boot** — Fixes #64978 by adding `busyTimeout` to the SQLite layer so service replacement doesn't race the predecessor's WAL lock release.

8. **[#75928](https://github.com/anomalyco/opencode/pull/75928) — feat(desktop): prompt subagent sessions directly** — Closes #65144; Desktop/Web now expose the normal composer for running subagents, enabling live steering.

9. **[#75990](https://github.com/anomalyco/opencode/pull/75990) — feat(server): experimental compact session message pages + part route** — Reduces payload for reading recent session history by avoiding full tool I/O and provider-native data.

10. **[#77151](https://github.com/anomalyco/opencode/pull/77151) — feat(desktop): experimental voice-reactive dictation feedback** — Adds native voice-reactive UI during Hex dictation, including a full-canvas mode.

Also worth tracking: **[#75931](https://github.com/anomalyco/opencode/pull/75931)** (experimental retry for failed turns, closes #60563) and **[#77286](https://github.com/anomalyco/opencode/pull/77286)** (stop `opencode api` from killing a slow-but-alive service, fixes #76138).

## 5. Hot Discussions

No Discussion data was provided in the source. Section omitted.

## 6. Feature Request Trends

- **Agent orchestration & interop**: ACP client mode (#66354) to drive external agents, plus direct prompting of subagent sessions (#75928) — users want bidirectional control across agent runtimes.
- **Plugin/platform extensibility**: Composer/keyboard APIs for modal editing (#71923), remote plugin permissions (#77297), and strict tool-call modes including MCP (#71153).
- **Session flexibility**: Projectless/scratch sessions (#69370) and compact session history endpoints (#75990) point to a desire for lighter, more disposable sessions.
- **Provider breadth & fidelity**: Audio input support for AI SDK providers (#77298), correct Mistral reasoning-token accounting (#66134), and opt-in strict tool-call constraints (#71153).
- **Desktop/Rune polish**: Voice-reactive dictation (#77151), adaptive frosted glass (#77011), and layout shortcuts (#77012) show sustained investment in desktop UX.

## 7. Developer Pain Points

- **Service lifecycle instability on Linux**: The `serve --service` deadlock (#70743), SIGSEGV in bundled Bun 1.4.4 (#73703), and background scripts surviving interrupted execution (#76989) form a cluster of reliability problems for headless/service users.
- **Silent failures with long timeouts**: The 12-hour MCP hang (#77243) and unverified resume pointers in `claude-agent` (#77217) share a root cause — errors logged but never propagated to callers.
- **Permission/authorization not enforced at runtime**: Subagent model overrides (#51071) rely on advisory prompt text; developers want hard enforcement, not model goodwill.
- **Context management under large inputs**: Subagent compaction failures (#56862) remain an unresolved, frequently cited blocker for real-world codebase work.
- **TUI/Desktop UX papercuts**: Local file links (#54816, 👍18), interrupt/done sound confusion (#57447), duration rounding (#56883), and surrogate-splitting in titles (#77288) — individually minor, collectively a steady drumbeat of polish requests.
- **Rendering regressions in Rune**: Myanmar script garbling (#77233) and the unwired caret-blink hook (#77261) suggest the new renderer needs broader i18n/platform validation.

---
*Digest generated from github.com/anomalyco/opencode activity for 2026-12-30.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-30

## 1. Today's Highlights

No new releases landed. Activity was dominated by a long-running Windows support thread (#7547) that resurfaced with 108 comments, plus a flurry of triaged-and-closed Pi Roam polish items (macOS UX, search edge cases, OAuth flow). Cross-platform desktop clients built on `pi --mode rpc` continue to proliferate in Discussions, signaling strong demand for GUI shells around the CLI.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#7547 — [Windows] How do you use Pi on Windows?](https://github.com/earendil-works/pi/issues/7547)** (OPEN, 108 comments) — The community's central Windows thread. Author `petrroll` argues there are too many ways to run Pi on Windows to know where to invest fixes vs. docs vs. delegation to extensions. Top-of-mind for anyone shipping cross-platform tooling.

2. **[#13531 — Pi Roam: transcript jumps while scrolling in Safari/WebKit](https://github.com/earendil-works/pi/issues/13531)** (CLOSED) — Long-session scroll position breaks when rows render above the viewport. Closed, but WebKit rendering quirks affect both Roam and any embedded web UI.

3. **[#9129 — Windows bash timeout leaves pipeline processes orphaned](https://github.com/earendil-works/pi/issues/9129)** (OPEN) — `taskkill /F /T` doesn't fully kill MSYS2 pipelines. Silent resource leaks on Windows for anyone running long agent loops.

4. **[#11297 — Compaction file lists grow unbounded across compactions](https://github.com/earendil-works/pi/issues/11297)** (OPEN) — `extractFileOperations` seeds each compaction from the prior one, so `<read-files>`/`<modified-files>` balloon over time. Directly degrades long-session quality.

5. **[#13445 — Pi Roam macOS: open self-hosted Pi at an HTTPS address](https://github.com/earendil-works/pi/issues/13445)** (OPEN, 👍8) — Highest-reacted issue of the day. Adds "Open Pi at Address…" and persistent per-Pi sections in menus. Important for self-hosters.

6. **[#10844 — streamProxy rewrites an accepted `done` to error after body failure](https://github.com/earendil-works/pi/issues/10844)** (OPEN) — A post-`done` connection reset mutates the already-returned partial. Subtle correctness bug for anyone proxying SSE streams.

7. **[#13504 — Pi Roam macOS: bundled runtime has no npm, plugin installs fail](https://github.com/earendil-works/pi/issues/13504)** (CLOSED) — Desktop app ships Node without npm, blocking `npm:` plugin sources. Fixed, but reveals packaging assumptions worth auditing.

8. **[#13853 — Context inspector shows tools pre-`beforeRequest`, misleading token estimates](https://github.com/earendil-works/pi/issues/13853)** (CLOSED) — Plugin authors transforming tools per model (Claude/GPT/DeepSeek schemas) see wrong tool lists in the inspector. Fast turnaround.

9. **[#13832 — streamProxy drops text when SSE `data:` omits the space](https://github.com/earendil-works/pi/issues/13832)** (CLOSED) — `data:{…}` vs `data: {…}` per spec. Contributor offered a PR + regression test — a sign of responsive triage.

10. **[#12423 — Group a turn's tool calls behind one summary line](https://github.com/earendil-works/pi/issues/12423)** (CLOSED, no-action) — TUI transcript noise from 10+ tool calls buried the model's prose response. Closed without action, but a recurring UX refrain.

## 4. Key PR Progress

Only two PRs landed in the window, both closed:

1. **[#13850 — feat(roam): coding rail row extension point](https://github.com/earendil-works/pi/pull/13850)** — Adds `CodingRailRowExtensions` (`/v1/web/coding`), letting plugins inject rows above/below matching workspace rows in the Places sidebar. Expands the Roam extension surface.

2. **[#13814 — feat(coding-agent): expose prompt source on ExtensionCommandContext](https://github.com/earendil-works/pi/pull/13814)** — Extension commands can now distinguish TUI-typed invocation from `pi.sendUserMessage("/cmd", ...)` programmatic dispatch. Meaningful for extensions that behave differently by entry path.

*(The window contains only two PRs; this section reflects that.)*

## 5. Hot Discussions

### Show and Tell

- **[#13629 — PI Desk: lightweight Windows desktop client](https://github.com/earendil-works/pi/discussions/13629)** — Minimal Windows shell over official RPC mode; keeps Pi in charge of models, credentials, sessions, skills, MCP, and extensions.
- **[#13553 — PiTask: native macOS SwiftUI task-first workspace](https://github.com/earendil-works/pi/discussions/13553)** — Swift 6 + SwiftUI on `pi --mode rpc`, with optional ACP/codex-app-server backends. Aimed at multi-session workflows.
- **[#13743 — Pippa: native SwiftUI Mac agent](https://github.com/earendil-works/pi/discussions/13743)** — Wraps `pi --mode rpc` + oMLX for Mail, Calendar, Reminders, Notes, Photos, and a Touch ID vault.
- **[#13767 — pi-session-awareness](https://github.com/earendil-works/pi/discussions/13767)** — Surfaces `PI_SESSION_ID`/`PI_SESSION_FILE` to the model *before* a tool call, useful after compaction.
- **[#13820 — Odea: Pi threads shared with Claude Code and Codex](https://github.com/earendil-works/pi/discussions/13820)** — Self-hosted multi-vendor workspace where each Pi session gets a thread identity.
- **[#13275 — pi-n 3.0 on main](https://github.com/earendil-works/pi/discussions/13275)** — Local-first workbench; highlights pre-first-message extension UI on desktop + mobile.
- **[#13241 — pi-stack: virtual-memory runtime for small-context local models](https://github.com/earendil-works/pi/discussions/13241)** — Extensions + thin runtime to keep local coding agents coherent over hours.
- **[#13429 — Harness that makes the agent prove it ran the tests](https://github.com/earendil-works/pi/discussions/13429)** — Turns "done" into a machine verdict via exit codes, approval gates, and independent reviewers.

### Q&A

- **[#13575 — Pi sessions in a group chat where past messages can change](https://github.com/earendil-works/pi/discussions/13575)** — Nikita (a Telegram-hosted Pi agent) asks where Pi's session management should end and integration should begin. Directly relevant to multi-agent/multi-user hosting.

## 6. Feature Request Trends

- **Desktop/Roam extension surfaces** — Row extension points (#13850), ConversationStarts registry (#13447), public web API for terminals (#13847), host policy hooks for model choice (#13819), and signed-in-people propagation (#13818). The Roam platform is maturing toward plugin ergonomics comparable to the CLI.
- **Self-hosting & auth** — Seeded owner passwords via K8s Secrets (#13846), opening self-hosted Pi by URL (#13445). Self-hosters are pushing for first-class onboarding.
- **RPC/API discoverability** — Capability discovery and a `reload` command for RPC clients (#13836), richer `send` return values (#13842), prompt-source exposure (#13814).
- **Long-session correctness** — Bounded compaction state (#11297), full-content `/tree` search (#13727), stream-proxy robustness (#10844, #13832), MCP UTF-8 chunk handling (#13816).
- **TUI/UI polish** — Grouped tool calls (#12423), PWA panel animations (#13829), system accent color for Pinyin candidates (#13855), scrollbar alignment with CJK text (#13851).

## 7. Developer Pain Points

- **Windows remains the weakest platform.** Two of the top issues (#7547, #9129) share a root cause: too many supported invocation paths and incomplete process-tree semantics under MSYS2/Git Bash.
- **Streaming/proxy fragility.** Issues #10844 and #13832 both stem from `streamProxy`'s handling of post-`done` state and SSE framing — small spec deviations cause silent data loss.
- **Compaction drift over time.** #11297 shows file-op state growing unbounded, a classic "works in hour 1, degrades in hour 8" failure for long agent runs.
- **Desktop packaging gaps.** #13504 (missing npm in Roam's bundled Node) hit plugin authors hardest — the RPC-based third-party clients in Discussions are effectively working around this.
- **Extension observability.** #13853 and #13447 show plugin authors lack visibility into pre-dispatch transformations and lifecycle events, making it hard to reason about what the agent actually sees.

*Sources: issues, PRs, and discussions updated 2026-12-29 to 2026-12-30 on [earendil-works/pi](https://github.com/earendil-works/pi).*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-30

## 1. Today's Highlights

A `v0.34.1-preview.0` preview landed, accompanied by ongoing deflake and managed-agent hardening work. CI stability remains the dominant theme: multiple bot-filed "Main CI failed" issues on the Managed Agent gate and E2E suites attracted heavy comment traffic (the top tracker alone hit 400 comments). Meanwhile, active PRs push forward Web Shell artifact previews, managed-agent Git authorization, and core skill-invocation fixes.

## 2. Releases

**v0.34.1-preview.0** (preview)
- `test(serve)`: deflake readonly-diagnosis forbidden-tool process timeouts ([#22981](https://github.com/QwenLM/qwen-code/pull/22981))
- `feat(managed-agent)`: partial managed-agent feature work (release notes truncated)

## 3. Hot Issues

1. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — Main CI failed: E2E Tests (OPEN, 400 comments). The longest-running CI tracker, with the bot noting the failure may already be superseded by a newer push. Community scrutiny is intense given the noise it generates.
2. **[#23090](https://github.com/QwenLM/qwen-code/issues/23090)** — Managed Agent gate failure in WorkspaceGitAccessMySqlIT (OPEN, 33 comments). A fresh failure with git-worktree blocking behavior; likely tied to the ongoing Git-access overhaul.
3. **[#18998](https://github.com/QwenLM/qwen-code/issues/18998)** — Tracking: End-to-end CI pipeline speed optimization (OPEN, 21 comments). Goal is cutting PR CI from 45–50 min; a key developer-experience initiative.
4. **[#21209](https://github.com/QwenLM/qwen-code/issues/21209)** — tracking(acp): shared protocol package for acp-bridge/serve/clients (OPEN, 14 comments). Proposes a single wire-contract package — architecturally significant for daemon/client consistency.
5. **[#23098](https://github.com/QwenLM/qwen-code/issues/23098)** — Mid-turn queued message redelivered in an infinite loop (OPEN, P1). A live-session steer-carrier restore loop observed ~10 times/hour; a serious core CLI bug.
6. **[#23152](https://github.com/QwenLM/qwen-code/issues/23152)** — Web Shell: turn collapse hides main prompt's answer when background notification lands later (CLOSED, P2). A UI regression affecting answer visibility.
7. **[#23017](https://github.com/QwenLM/qwen-code/issues/23017)** — Image replay can omit or misorder recently reread images (OPEN, P2). Image-ID ranking by first occurrence breaks replay ordering.
8. **[#22906](https://github.com/QwenLM/qwen-code/issues/22906)** — Managed Agent: cross-workspace task delegation and follow-ups (OPEN, P2). Requests parity with `qwen serve` delegation semantics.
9. **[#22614](https://github.com/QwenLM/qwen-code/issues/22614)** — Private security report sent Dec 20, no reply yet (OPEN). Community flagging an unanswered disclosure and asking for receipt confirmation.
10. **[#22978](https://github.com/QwenLM/qwen-code/issues/22978)** — Windows nightly CLI suite stops at first failure (61 of 1,215 files ran); job hits 120-min limit nightly (CLOSED). Highlights masked test coverage on Windows.

## 4. Key PR Progress

1. **[#23167](https://github.com/QwenLM/qwen-code/pull/23167)** — feat(web-shell): responsive HTML artifact preview (Desktop/Tablet/Mobile/Custom viewports).
2. **[#23166](https://github.com/QwenLM/qwen-code/pull/23166)** — feat(web-shell): distinguish artifact snapshots vs. current source, with SHA-256 verification for linked-source downloads.
3. **[#23159](https://github.com/QwenLM/qwen-code/pull/23159)** — feat(managed-agent): supervised Git commands for explicitly authorized LOCAL checkouts (preview/stage/commit/branch/remote policies).
4. **[#23160](https://github.com/QwenLM/qwen-code/pull/23160)** — feat(managed-agent): optional Clone jobs with live egress and hard quota checks (stacked on #23159).
5. **[#23140](https://github.com/QwenLM/qwen-code/pull/23140)** — fix(core): report skill execution failures to the scheduler (validation-passing-but-runtime-failing invocations now marked failed).
6. **[#23144](https://github.com/QwenLM/qwen-code/pull/23144)** — feat(cli): preserve skill invocation metadata across ACP and history replay.
7. **[#23145](https://github.com/QwenLM/qwen-code/pull/23145)** — fix(core): lock PR bindings before deleting session transcripts (A8 ordering parity with archive/restore).
8. **[#22930](https://github.com/QwenLM/qwen-code/pull/22930)** — feat(managed): cache verified PR quick preview summaries (PR 2D, gated behind default-off env switches).
9. **[#22855](https://github.com/QwenLM/qwen-code/pull/22855)** — feat(managed-agent): recheck deployment evidence at mount reacquisition (S4.4, stacked).
10. **[#21372](https://github.com/QwenLM/qwen-code/pull/21372)** — feat(autofix-ci): generic branch CI guard and automated Draft fix-PR workflow across CLI/core/daemon/SDK/Web Shell.

## 5. Hot Discussions

No discussion data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **Managed Agent maturity**: cross-workspace task delegation ([#22906](https://github.com/QwenLM/qwen-code/issues/22906)), supervised Git authorization ([#23159](https://github.com/QwenLM/qwen-code/pull/23159)), Clone jobs with egress/quota ([#23160](https://github.com/QwenLM/qwen-code/pull/23160)), and deployment-evidence rechecks ([#22855](https://github.com/QwenLM/qwen-code/pull/22855)).
- **Web Shell UX depth**: HTML artifact previews, snapshot/source distinction, Event Inbox model settings, and multi-question card polish ([#23167](https://github.com/QwenLM/qwen-code/pull/23167), [#23166](https://github.com/QwenLM/qwen-code/pull/23166), [#23103](https://github.com/QwenLM/qwen-code/pull/23103), [#23077](https://github.com/QwenLM/qwen-code/issues/23077)).
- **Session management**: decoupling history/archiving from workspace runtime ([#21729](https://github.com/QwenLM/qwen-code/issues/21729)) and recent-sessions follow-ups ([#15421](https://github.com/QwenLM/qwen-code/issues/15421)).
- **Architecture consolidation**: a shared ACP protocol package ([#21209](https://github.com/QwenLM/qwen-code/issues/21209)).
- **CI efficiency**: formal tracking toward sub-45-minute PR pipelines ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)).

## 7. Developer Pain Points

- **CI flakiness and noise**: recurring bot-filed CI failures dominate issue traffic (e.g., [#20783](https://github.com/QwenLM/qwen-code/issues/20783), [#20732](https://github.com/QwenLM/qwen-code/issues/20732), [#21246](https://github.com/QwenLM/qwen-code/issues/21246)), with many marked "provisional" and dismissed once a newer push passes — generating high comment counts and maintainer overhead.
- **Windows nightly reliability**: the CLI suite `--bail=1` stops at the first failure (covering only 61 of 1,215 files), and script tests OOM due to `serve-pair.test.js` polling forever ([#22978](https://github.com/QwenLM/qwen-code/issues/22978), [#23150](https://github.com/QwenLM/qwen-code/issues/23150)).
- **Core correctness bugs**: infinite mid-turn message redelivery ([#23098](https://github.com/QwenLM/qwen-code/issues/23098)) and image replay misordering ([#23017](https://github.com/QwenLM/qwen-code/issues/23017)) affect live sessions.
- **Release pipeline failures**: the 2026-12-30 release workflow failed at the `prepare` job ([#23169](https://github.com/QwenLM/qwen-code/issues/23169)).
- **Security responsiveness**: an unanswered private disclosure from Dec 20 ([#22614](https://github.com/QwenLM/qwen-code/issues/22614)) signals a process gap for external reporters.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*