# AI CLI Tools Community Digest 2026-12-31

> Generated: 2026-12-31 01:37 UTC | Tools covered: 7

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
**Data Date: 2026-12-31**

---

## 1. Ecosystem Overview

The AI CLI tool market has entered a **stabilization-and-hardening phase**: all six tracked projects shipped few or no feature releases on this date, and the dominant engineering themes are reliability (compaction correctness, resource leaks, permission-system bypasses), quota/cost transparency, and multi-agent orchestration rather than raw capability expansion. Communities are increasingly stressed by **enterprise and cross-surface workflows** — OAuth/entitlement mismatches, sandboxing gaps, and remote/hosted session parity — rather than basic onboarding. A notable second-order effect: users are now building third-party infrastructure (shared quota pools, session-awareness plugins, approval inboxes, resource-aware build queues) because the CLIs themselves lack native multi-session and quota primitives. Meanwhile, the platform-strategy debates (Windows support in Pi, Rust-native client in OpenCode, Bun AOT runtime in Qwen Code) show vendors hedging on distribution and runtime bets for 2027.

---

## 2. Activity Comparison

| Tool | Issues activity | PR activity | Discussions activity | Release status (last 24h) |
|---|---|---|---|---|
| **Claude Code** | Heavy (10 hot issues, 68-comment top thread) | None updated | N/A (no Discussions channel reported) | No releases |
| **OpenAI Codex** | High (~50 issues updated) | None updated | 10+ active threads (Q&A dominated; largest: 46 comments) | No releases |
| **Gemini CLI** | Moderate (10 hot issues; mostly subagent correctness) | ~10 PRs updated (all fresh fixes) | N/A (none reported) | **Nightly shipped**: `v0.76.0-nightly.20261230` |
| **GitHub Copilot CLI** | Moderate (~20 updated; entitlement cluster) | 1 PR updated (long-lived docs PR #4770) | N/A (none reported) | **Two patches**: `v1.0.130-19` / `v1.0.130-20` |
| **OpenCode** | Heavy (incl. 545-comment mega-thread #59387) | ~10+ PRs updated (permission-refactor sprint) | N/A (none reported) | **Preview**: `cli-rs-v0.1.0-preview.11` (Rust client) |
| **Pi** | High (54 issues/PRs touched; 110-comment Windows megathread) | 2 PRs updated (both closed) | 10 discussions (heavy Show & Tell volume) | No releases |
| **Qwen Code** | Moderate (CI flakiness dominates; 424/371-comment CI threads closing) | ~10 PRs updated (managed-agent + web-shell) | N/A (none reported) | **Major**: `v0.35.0` + Desktop/SDK/Bun-AOT variants |

**Notes:** Discussions column marked N/A where the digest reported no discussion data — this reflects a reporting gap rather than confirmed absence of community channels. Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code are primarily issue-tracker-driven; Codex and Pi are the most discussion-active.

---

## 3. Shared Feature Directions

The following requirements recur across **multiple** tool communities, indicating industry-level (not tool-specific) demand:

**A. Compaction / long-session correctness — highest cross-tool recurrence**
- Claude Code: stale skill re-injection after compaction (#116135), retained signed thinking blocks causing HTTP 400s (#117637)
- OpenCode: image attachments dropped after compaction (#73512), stale held summary reuse (#77491)
- Pi: early compaction at ~50K on a 98K window (#13893), silent tool-loop termination (#12076), thinking-only turn replay (#13860)
- Copilot CLI: compaction reliability under model switching (v1.0.130-19), messages lost during Fusion compaction
- Qwen Code: session restart-recovery scope unsettled (#17939)
→ **Consensus need:** predictable, lossless compaction with observable triggers.

**B. Quota/cost transparency & reset reliability**
- Claude Code: disappearing resets (#120099), one reset consuming others (#120703), subagent cost reporting (#120581)
- Codex: banked reset credits (#43694), cost-cliff/429 detection (#71721), reasoning-opacity complaints (#70780)
- Copilot CLI: entitlement/model-visibility confusion (#5844, #5879)
- OpenCode: free-tier failures mega-thread (#59387), billing declines (#45278)
→ **Consensus need:** banked/portable resets, per-subagent cost telemetry, honest usage reporting.

**C. Permission-system correctness & destructive-command safety**
- Claude Code: two data-loss reports — `rd /s /q` over SSH (#115947), wildcard `rm` in /tmp (#121042)
- OpenCode: `sh -c` deny-rule bypass (#58775), "Always allow" granting `sudo *` (#64627) — being actively fixed
- Gemini CLI: discourage destructive git/DB ops (#22672), YOLO-mode ASK→ALLOW silent escalation (PR #31116)
- Copilot CLI: hooks skipped for subagents under `COPILOT_ALLOW_ALL=true` (#5874)
→ **Consensus need:** spelling-aware rule matching, confirmation for destructive ops, hook/rule inheritance across agents.

**D. Silent-failure prevention / loop detection**
- Pi: ~4,270 no-op `bash: true` calls over 105 min (#13897)
- Qwen Code: 21 repetitive failing tool calls, undetected (#23330)
- Gemini CLI: subagent reports `GOAL/success` after MAX_TURNS (#22323)
- OpenCode: MCP entries dropped silently (#55419), skills silently ignored (#77504)

**E. Multi-session / cross-agent orchestration (emerging)**
- Codex: inter-session messaging missing (#69040), shared build queues (#70813), Claude Code ↔ Codex handoffs (#66591)
- Qwen Code: Hybrid Swarm proposal (#23370)
- Pi / OpenCode: session- and tree-browsing over RPC, third-party desktop clients (#13629)

**F. Long-tail locale/region & local-model needs**
- Codex: DeepSeek/Ollama backends in restricted regions (#71356)
- Qwen Code: global sub-agent limits for single-GPU local models (#16526)
- Pi: vLLM reproducibility issues (#12076)

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary strength** | Deep MCP + Cowork cloud sessions | Dots/desktop multi-surface + push ecosystem | Native shell affinity + sandboxing design | Enterprise/GitHub-native auth | Rapid permission-model refactor + Rust client bet | Terminal-first extensibility, low harness tax | Managed-agent infra + cross-platform distribution |
| **Target user** | Pro/team power users, plugin authors | Desktop-first power users + Windows/iOS | Linux/hacker devs + sandbox researchers | GitHub enterprise + Copilot business seats | Free-tier & plugin desktop users | Terminal purists, self-hosters | Bundled CLI + Desktop + SDK users |
| **Technical approach** | Issue-driven PR freeze; MCP-first lifecycle | Multi-surface (desktop/CLI) with divergent auth surfaces | Nightly-driven hardening; AST/EPIC design work | Patch-heavy stabilization on MCP + compaction | Permission refactor sprint; Rust rewrite in preview | RPC protocol expansion; plugin slots | Monorepo release train (CLI/desktop/SDK/Bun AOT) |
| **Distinctive pain** | Two live data-loss incidents; quota trust | Windows regressions; Dots push outages | Silent subagent success-masking | Entitlement error confusion | Permission bypass + billing friction | Windows second-class; no loop breaker | CI flakiness (424-comment thread) |
| **Momentum signature** | High noise, low shipping | High discussion, low shipping | Shipping fixes nightly | Shipping patches, one open PR | Shipping preview + refactor PRs | Shipping process, closing items | Shipping major version |

**Key differentiators:**
- **Codex** is the only tool where a *retirement* event (ChatGPT Classic, Jan 2027) drives the highest-upvoted issue — its community is defending an existing workflow rather than requesting new capability.
- **Gemini CLI** is unique in treating sandboxing and AST-aware navigation as first-class design EPICs (#19873, #22745), not patches.
- **Pi** is the most "flat" ecosystem: massive triage volume (54 items) with only 2 PRs touched, indicating community breadth but a narrow maintainer shipping lane.
- **OpenCode** and **Gemini CLI** run the most aggressive PR cadences today; **Claude Code** and **Codex** had *zero* PR activity, suggesting either release freezes or quiet engineering periods.
- **Qwen Code** is the only tool shipping a full major release train (stable + desktop + SDK + Bun AOT) on the sampled date.

---

## 5. Community Momentum & Maturity

**Highest raw engagement (volume leaders):**
- **OpenCode** — A single issue at 545 comments (#59387) exceeds every other tool's top thread by an order of magnitude; billing/onboarding is the *only* theme driving that volume, which is a risk signal, not a health signal.
- **Qwen Code** — CI threads at 424 and 371 comments reveal a *fatigue-driven* engagement pattern: users are not debating features, they are demanding reliable CI.
- **Pi** — 54 issues/PRs + 110-comment Windows megathread indicates the broadest multi-platform community of the set.

**Rapidly iterating (shipping cadence):**
- **Gemini CLI** — nightly release + ~10 targeted fix PRs (UTF-8 streaming, base64 media, MCP name collisions, security-exit-code fix) is the strongest quality-signal cadence in the cohort.
- **OpenCode** — permission-refactor sprint (`#77596/#77597/#77599/#77324`) plus a Rust client preview signals both velocity and a strategic architecture bet.
- **Qwen Code** — v0.35.0 across four distribution variants plus Bun AOT notarization shows the most disciplined release engineering.

**Maturity assessment:**
- **Enterprise-ready (with caveats):** Copilot CLI (auth flows shipping), Qwen Code (managed-agent leases, credential isolation).
- **Stabilizing:** Gemini CLI, Copilot CLI, Qwen Code.
- **Still fighting core-trust issues:** Claude Code (data loss), OpenCode (billing + permissions), Pi (compaction + Windows), Codex (Dots push + Windows audio).

**Highest upvote-to-comment ratios (strong signal, low debate):** Copilot CLI #5283 (19👍 / 11 comments), Codex #58529 (34👍 / 8 comments), Codex #67707 (21👍 / 17 comments) — these are "please fix / please keep" votes that decision-makers should treat as roadmap commitments.

---

## 6. Trend Signals

**1. Compaction is the new "reliability frontier."**
Four of seven tools (Claude Code, OpenCode, Pi, Copilot CLI) report independent compaction-correctness failures in this single day. Expect compaction semantics (triggers, retention, replay) to become a competitive differentiator in 2027 — and a procurement question.

**2. Quota abstraction is becoming user-controlled.**
Banked reset credits (Codex #43694), quota-pool plugins (tokenloop-pool, LimitNap for Codex), and AI-pricing MCPs point to users **building a quota layer** the vendors haven't shipped. Vendors that ship native banked resets and transparent subagent cost reporting will capture migration intent.

**3. Permission systems are being stress-tested by real incidents.**
Two live data-loss reports in Claude Code, a `sudo *` over-grant in OpenCode, and hook-bypass in Copilot CLI all landed simultaneously. **Permission-model correctness is now a security posture**, not a UX nicety — enterprises evaluating these tools should require deny-rule spelling robustness and subagent hook inheritance.

**4. Cross-agent orchestration is the next demand wave.**
Codex discussions (#66591, #69040) and Qwen Code's Swarm proposal (#23370) explicitly request Claude Code ↔ Codex ↔ other-agent coordination. The absence of inter-session messaging primitives is being filled by third-party layers (Spool, BoxZ, claude-proxy, PI Desk). **Protocol-level interoperability (ACP, MCP extensions) becomes a strategic moat.**

**5. Platform-runtime bets are diverging.**
OpenCode bets on Rust (`cli-rs` preview), Qwen Code on Bun AOT, Pi debates Windows-native vs. WSL, and Codex carries Windows-specific regressions. **Cross-platform parity is the largest untapped maintenance surface** — a strong argument for standardized distribution (notarized binaries, signed voice runtimes for AppLocker/WDAC environments).

**6. Silent failures are the trust killer.**
Subagent success-masking (Gemini CLI), MCP silent drops (OpenCode, Codex), piggybacking on exit codes (Pi `pi mcp add`), and CLI argument footguns (`-h` swallowing) all hide errors. **Observability — session IDs, JSONL paths, trajectory sharing, `/chat share` — is becoming a first-class requirement**, and tools that surface state honestly will win long-session users.

**Reference value for developers/decision-makers:**
- If you run **long agentic sessions**, prioritize Gemini CLI, Copilot CLI, and Qwen Code (strongest shipping cadence) and audit compaction behavior before committing.
- If you operate in **regulated or enterprise environments**, Copilot CLI and Qwen Code currently publish the most explicit auth/credential-isolation workstreams; treat Claude Code and OpenCode permission bugs as open risk items.
- If you need **multi-agent orchestration today**, expect to assemble it yourself from community tooling (Spool, PI Desk, tokenloop-pool) — native support is on the roadmap but not yet shipped across any tool.
- Watch **Qwen Code v0.35.0 + Bun AOT** and **OpenCode cli-rs** as the two most consequential runtime bets for 2027 cost and performance profiles.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-31 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

> Note: comment counts are not exposed for PRs in the dataset; ranking reflects recency-weighted attention, iteration activity, and cross-referencing from Issues.

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|-----------|---------------|----------------------|--------|
| 1 | **mcp-builder** — [#1742](https://github.com/anthropics/skills/pull/1742) | Build & evaluate MCP servers; generate connections and run agent-loop evaluations | Fixes breakage from `mcp>=2.0.0` (`streamablehttp_client` → `streamable_http_client`, custom headers via `create_mcp_http_client`). Companion PR [#2211](https://github.com/anthropics/skills/pull/2211) addresses incomplete eval runs scoring/crashing. | OPEN |
| 2 | **skill-creator** — [#1298](https://github.com/anthropics/skills/pull/1298) | Scaffold, package, and trigger-evaluate new Skills | Isolates trigger evals, fixes Windows subprocess `select()` failures and false-negative runtimes. Related [#1681](https://github.com/anthropics/skills/pull/1681) fixes direct `package_skill.py` execution. | OPEN |
| 3 | **webapp-testing** — [#2045](https://github.com/anthropics/skills/pull/2045) · [#1980](https://github.com/anthropics/skills/pull/1980) · [#1976](https://github.com/anthropics/skills/pull/1976) | Browser-based E2E testing; element discovery | Process-group kill to stop orphaned dev servers; removal of `shell=True` (CWE-78); correct textarea/select reporting. Most multi-PR-contested Skill. | OPEN |
| 4 | **pyxel** — [#525](https://github.com/anthropics/skills/pull/525) | Retro Python game dev (pixel art, tilemaps, sprites, audio) | Long-running PR (Mar→Dec); adds to `example-skills` marketplace plugin. | OPEN |
| 5 | **pdf** — [#2212](https://github.com/anthropics/skills/pull/2212) | PDF form-field extraction & filling | Retains fillable `/Tx` and `/Ch` fields whose widgets are `/Kids` children. | OPEN |
| 6 | **xlsx** — [#2019](https://github.com/anthropics/skills/pull/2019) | Spreadsheet recalculation & external-link risk detection | Resolves worksheet-scoped defined names; complements Windows crash fix in Issue [#1120](https://github.com/anthropics/skills/issues/1120). | OPEN |
| 7 | **docx / pptx** — [#1792](https://github.com/anthropics/skills/pull/1792) · [#1975](https://github.com/anthropics/skills/pull/1975) | Document revision acceptance; slide thumbnail rendering | LibreOffice timeout now surfaces as error with output verification; `--cols` validated up front. | OPEN |
| 8 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | Spec → Notion task breakdown; resume auditing | New Skill bundle proposal, active through Oct 2026. | OPEN |

---

## 2. Community Demand Trends (from Issues)

- **Security & trust boundaries** — Issue [#492](https://github.com/anthropics/skills/issues/492) (48 comments) is the single most-discussed thread: community skills distributed under the `anthropic/` namespace impersonate official ones. Demand: namespace verification and provenance signaling.
- **Org-wide sharing & distribution** — [#228](https://github.com/anthropics/skills/issues/228) requests a shared skill library instead of manual `.skill` file transfers.
- **Skill evaluation reliability** — [#556](https://github.com/anthropics/skills/issues/556) documents 0% trigger rates from `run_eval.py`; [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) report parallel-worker UUID mismatches and silent benchmark failures. This is the loudest *technical* demand.
- **Context efficiency** — [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` eagerly consuming ~156k tokens in one call; [#1329](https://github.com/anthropics/skills/issues/1329) proposes symbolic compact-memory notation.
- **Governance & quality gating** — [#412](https://github.com/anthropics/skills/issues/412) (agent-governance) and [#1385](https://github.com/anthropics/skills/issues/1385) (Reasoning Quality Gate Pipeline: calibration → adversarial review → delivery verification).
- **Authoring ergonomics** — [#202](https://github.com/anthropics/skills/issues/202) argues skill-creator reads like dev docs rather than operational instructions; [#2064](https://github.com/anthropics/skills/issues/2064) flags descriptions missing "when to use" triggers.
- **Packaging correctness** — [#189](https://github.com/anthropics/skills/issues/189): `document-skills` and `example-skills` install identical content, causing duplicate context entries.

**Directional takeaways:** demand clusters around *workflow automation from specs* (Notion spec→tasks, Markdown→video), *agent safety/governance*, *test & eval infrastructure*, and *context/memory optimization*.

---

## 3. High-Potential Pending Skills

PRs with sustained activity or multi-fix momentum likely to land next:

- **pyxel** — [#525](https://github.com/anthropics/skills/pull/525): nine months of iteration, clean plugin-scoped additions.
- **notion-spec-to-implementation** — [#1245](https://github.com/anthropics/skills/pull/1245): dual-skill bundle with spec-to-task automation and resume auditing.
- **proofcore-contract-auditor** — [#1771](https://github.com/anthropics/skills/pull/1771): smart-contract static analysis with TON blockchain proof anchoring (Web3 niche).
- **md2video-audio** — [#1703](https://github.com/anthropics/skills/pull/1703): zero-cost Markdown → MP4 with voiceover via Marp.
- **academy-guide URL fix** — [#1730](https://github.com/anthropics/skills/pull/1730): small but verified fix (dead links → canonical Academy URLs).
- **docx orphaned-comment detection** — [#1734](https://github.com/anthropics/skills/pull/1734): short summary but directly addresses a known docx gap.
- **Batch fix cluster by AdityaxDeore** ([#2211](https://github.com/anthropics/skills/pull/2211)–[#2215](https://github.com/anthropics/skills/pull/2215)): six coordinated fixes across mcp-builder, pdf, slack-gif-creator, and web-artifacts-builder — high likelihood of partial merge.

---

## 4. Skills Ecosystem Insight

> The community's most concentrated demand is not for more Skills, but for **trustworthy Skill infrastructure** — reliable trigger evaluation, namespace/provenance integrity, and context-efficient authoring — with new Skill submissions clustering around spec-to-workflow automation and agent governance.

---

# Claude Code Community Digest — 2026-12-31

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours, but issue activity remains heavy. Cost/usage-reset complaints dominate the top of the queue, with a 68-comment thread on disappearing resets (#120099) and a related Pro-plan reset bug (#120703). Destructive-operation safety continues to be the most serious theme, with two distinct data-loss reports (#115947, #121042) drawing attention to wildcard/shell-quoting failures.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#120099](https://github.com/anthropics/claude-code/issues/120099) — [BUG] Resets disappeared** (68 comments, 👍20)
   The single hottest thread of the day: macOS users report usage resets vanishing from their accounts. High comment volume and upvotes suggest a widespread cost/quota accounting issue.

2. **[#66010](https://github.com/anthropics/claude-code/issues/66010) — [PRIVACY] GMail MCP rewrites URLs with Google tracking links** (32 comments, 👍23)
   A long-running privacy concern that keeps resurfacing: an external MCP integration silently rewrites URLs, injecting tracking parameters. The most-upvoted item in today's set.

3. **[#89812](https://github.com/anthropics/claude-code/issues/89812) — Linux Desktop forced daily re-login (`session_stale_relogin`)** (29 comments, 👍6)
   Elevated-auth session handling forces near-daily re-authentication on Linux Desktop, and Cowork folder-access grants demand sign-in twice. Persistent auth friction across platforms.

4. **[#107077](https://github.com/anthropics/claude-code/issues/107077) — Cowork cloud sessions launch in "deprecated mode"; plugin hooks/slash commands never run** (21 comments)
   A deterministic-but-undocumented mode split means plugin hooks work 100% or 0% of the time depending on session mode, plus spurious "Allow once" prompts. High-impact for plugin authors.

5. **[#106126](https://github.com/anthropics/claude-code/issues/106126) — [REGRESSION] Effort setting removed from Project settings; coordinator locked to Opus 5.5 low effort** (15 comments, 👍15)
   A UX/control regression: users can no longer choose model effort for Projects and are silently pinned to low effort. Strong upvote signal relative to comment count.

6. **[#63251](https://github.com/anthropics/claude-code/issues/63251) — Feature request: Lazy/on-demand MCP server connections** (11 comments, 👍7)
   Eager MCP connection at startup wastes RAM and slows session start. A clean, well-scoped enhancement request that keeps accumulating support.

7. **[#115947](https://github.com/anthropics/claude-code/issues/115947) — Unrequested recursive delete over SSH wiped user data (no confirmation)** (8 comments)
   Opus 5.5 ran `rd /s /q` over SSH against a Windows host with broken PowerShell quoting, deleting data for ~21 minutes. A severe safety/confirmation gap.

8. **[#121042](https://github.com/anthropics/claude-code/issues/121042) — Wildcard `rm` in shared /tmp deleted unrelated files (Windows Git Bash)** (6 comments)
   A second data-loss report in the same period, reinforcing the pattern that destructive commands are under-guarded in shell-quoting edge cases.

9. **[#115187](https://github.com/anthropics/claude-code/issues/115187) — `SendFeedback` tool not offered in interactive CLI (Windows, 2.1.339)** (6 comments, 👍6)
   A tool-availability inconsistency: no documented exclusion applies, yet the tool is absent, blocking feedback workflows.

10. **[#116135](https://github.com/anthropics/claude-code/issues/116135) — Skills replayed after compaction use stale text, not current file** (3 comments)
    After compaction, previously invoked skills are re-injected from invocation-time content, so edits made mid-session are lost on every compaction. Subtle correctness bug for skill-heavy workflows.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. This section is omitted.

## 5. Hot Discussions

No Discussions data was provided. This section is omitted.

## 6. Feature Request Trends

Distilled from open enhancements and recurring issue themes:

- **MCP lifecycle & efficiency**: Lazy/on-demand MCP connections (#63251) and MCP session integrity — dropped thinking on resume (#103002) and worktree-bound MCP servers (#98822).
- **Integrations & channels**: Official WhatsApp MCP server supporting personal accounts (#91445).
- **Platform ergonomics**: Move macOS URL handler installation out of Launchpad (#110442).
- **Projects control & observability**: Restore effort/model selection (#106126) and surface dispatched task text in the coordinator view (#112211).
- **Cost/quota transparency**: Reliable reset accounting and accurate token-cost reporting from subagents (#120581, #120703).

## 7. Developer Pain Points

- **Quota and reset accounting is unreliable.** Multiple reports describe resets disappearing or redeeming one reset consuming others (#120099, #120703, #121645, French-language weekly-limit complaint). Cost visibility is a recurring trust issue.
- **Destructive command safety.** Two independent data-loss reports (#115947, #121042) point to insufficient confirmation and shell-quoting robustness for `rm`/`rd`-style commands.
- **Authentication and session friction.** Daily re-login on Linux (#89812), token-refresh races in short-lived commands (#121536), and per-account feature gating (#118885).
- **Projects/Cowork inconsistency.** Deprecated-mode launches breaking plugins (#107077), double sign-in and decision-card double-confirmation (#89812, #120257), and a second-folder replacing the first (#116899).
- **Compaction correctness.** Stale skill re-injection (#116135) and retained signed thinking blocks causing HTTP 400s (#117637) undermine long-session reliability.
- **MCP edge cases.** Dropped reasoning on resumed sessions with new MCP servers (#103002) and worktree binding issues (#98822).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-31

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours, but the issue tracker remains highly active with 50 updated issues. Persistent cross-platform pain points dominate: Windows audio/dictation regressions, Dots push notification failures on iOS, and OAuth/MCP authentication mismatches between the desktop app and CLI. Community discussions show strong momentum around multi-session orchestration, quota management, and third-party tooling that bridges Codex with other agents.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#62673](https://github.com/openai/codex/issues/62673) — [Windows][Dots] Cloud computer entry missing from Dot profile after desktop app update** (35 comments, 👍15)
   The most-commented issue this cycle. A regression introduced in a Nov 20 desktop update dropped the Cloud computer entry from Dot profiles. High engagement suggests a wide blast radius on Windows.

2. **[#63552](https://github.com/openai/codex/issues/63552) — macOS Desktop Work: OAuth MCP returns "Auth required" while Codex CLI can discover tools** (20 comments, 👍9)
   A clean reproduction of an auth-surface divergence: the desktop app fails OAuth-gated MCP servers that the CLI handles fine. Matters for anyone running remote Streamable HTTP MCP in enterprise workflows.

3. **[#67707](https://github.com/openai/codex/issues/67707) — [Regression] Preserve legacy Goal mode for models that do not support Persistent** (17 comments, 👍21)
   Highest upvoted issue in the batch. PRs #67314/#67315 broke `/goal` for non-Persistent models, forcing model switches. The 21 upvotes signal broad TUI-user frustration with silent workflow regressions.

4. **[#64663](https://github.com/openai/codex/issues/64663) — [windows] Dictation always fails with "Transcription limit reached"** (17 comments, 👍0)
   Survives clean reinstall; works on mobile with the same account. Points to a server-side entitlement or device-fingerprint mismatch rather than local config.

5. **[#49918](https://github.com/openai/codex/issues/49918) — [Dots][iOS] Push notifications stop after deleting and recreating a dot** (17 comments, 👍7)
   Long-running (since October) notification-binding bug. Reinstall does not fix it, indicating stale push tokens persisted server-side.

6. **[#53658](https://github.com/openai/codex/issues/53658) — Plugin `mcp.json` with `extensions.com.openai.auth` rejected ("unknown field `extensions`")** (16 comments, 👍8)
   Schema mismatch between the documented Agent Plugins format and the loader causes MCP servers to be silently dropped. High-impact for plugin authors on Linux.

7. **[#70190](https://github.com/openai/codex/issues/70190) — [Dots][iOS/iPadOS] Push notifications suddenly stopped since December 19, 2026** (14 comments, 👍6)
   A separate, more recent notification outage on iOS/iPadOS while macOS still works. Correlating with #49918 may reveal a shared push-infra root cause.

8. **[#53799](https://github.com/openai/codex/issues/53799) — Nested Linux Codex sandbox fails before command execution** (10 comments, 👍2)
   Nested sandboxing (Codex-in-Codex) is broken by design conflicts between masked `000` daemon dirs and inner `0700` checks. Critical for CI/containerized agent pipelines.

9. **[#43694](https://github.com/openai/codex/issues/43694) — Global quota resets should be granted as banked reset credits** (8 comments, 👍7)
   Users want resets as redeemable credits rather than fire-and-forget window wipes. Practical quota-planning request with steady support.

10. **[#58529](https://github.com/openai/codex/issues/58529) — [macOS] Preserve independent ChatGPT and Codex windows after Classic retirement** (8 comments, 👍34)
    **Highest upvoted issue in the entire digest.** With ChatGPT Classic retiring Jan 30, 2027, power users want to keep dual-window workflows. Strong signal for the desktop roadmap.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. (Note: Issues #67707 and #70780 reference prior PRs #67314/#67315 as the source of a TUI regression; no new PRs in this window.)

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264) — Keeping long-running Codex conversations on track while exploring related topics** (10 comments)
  Proposal for better context anchoring in multi-turn sessions that drift across debugging, research, and planning.

### Q&A
- **[#66591](https://github.com/openai/codex/discussions/66591) — How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex?** (46 comments, 👍1)
  The most active discussion this cycle: coordinating Claude Code and Codex as a joint autonomous team. Signals rising demand for cross-agent orchestration.
- **[#69040](https://github.com/openai/codex/discussions/69040) — How can multiple Codex sessions communicate with each other?** (15 comments)
  No inter-session messaging primitive exists (unlike Claude Code). A frequently recurring gap.
- **[#71356](https://github.com/openai/codex/discussions/71356) — Can I install and use Codex CLI in mainland China with DeepSeek API or local Ollama?** (7 comments)
  Network/account access barriers and interest in local-model backends for regions without ChatGPT signup.
- **[#13257](https://github.com/openai/codex/discussions/13257) — Why does Codex CLI stop if the task is not completed?** (1 comment)
  Longstanding confusion over iteration limits vs. model behavior in `gpt-5.2-codex`.
- **[#1437](https://github.com/openai/codex/discussions/1437) — Sign In With ChatGPT** (1 comment)
  Perennial question about whether ChatGPT Plus subscriptions cover Codex CLI usage past promo credits.

### Show and tell
- **[#70813](https://github.com/openai/codex/discussions/70813) — Sharing a build queue across Codex sessions on one laptop** — resource-aware queueing to prevent four parallel builds from exhausting RAM.
- **[#71613](https://github.com/openai/codex/discussions/71613) — Spool: an open-source software factory for Codex and other agents** — MIT-licensed shared work queue with resource telemetry across multiple agents.
- **[#71647](https://github.com/openai/codex/discussions/71647) — LimitNap for macOS** — pauses selected Codex sessions and resumes them after quota resets, guarding against double-continuation.
- **[#71757](https://github.com/openai/codex/discussions/71757) — tokenloop-pool** — MIT plugin and Responses→Chat bridge for Codex CLI 0.180+, with a shared DeepSeek quota pool.
- **[#71775](https://github.com/openai/codex/discussions/71775) — Codex Economy** — a practitioner's framework for model selection to stretch subscription quota.
- **[#71721](https://github.com/openai/codex/discussions/71721) — ai-pricing-mcp** — zero-dep MCP server to catch >272K 2x cost cliffs and triage Codex CLI 429s.
- **[#42876](https://github.com/openai/codex/discussions/42876) — Codex Managed Channel** — SSH supervisor for driving Codex Desktop against a remote Mac while keeping the official app-server.
- **[#71733](https://github.com/openai/codex/discussions/71733) — outprinted** — open-source Codex plugin plus local parametric 3D CAD workbench for iterating on 3D-printable parts.
- **[#71641](https://github.com/openai/codex/discussions/71641) — Alog** — decision-tracking ("diffs for conversations") to log what was accepted and declined in long vibe-coding chats.
- **[#71837](https://github.com/openai/codex/discussions/71837) — Cadence** — a Mac inbox for Codex approvals so users stop missing permission prompts buried in terminal tabs.

## 6. Feature Request Trends

- **Quota and cost management** — Banked reset credits (#43694), model-selection economy (#71775), and cost-cliff/429 detection (#71721) all converge on users wanting predictable, budgetable usage.
- **Multi-session and cross-agent orchestration** — Requests for inter-session messaging (#69040), build queues (#70813), software factories (#71613), and Claude Code ↔ Codex handoffs (#66591, #71760) are accelerating.
- **Cross-surface parity for skills and plugins** — Account-synced Personal Skills (#35430), plugin manifest fixes (#53658), and MCP auth parity (#63552) show demand for consistent behavior across desktop, CLI, and IDE.
- **Desktop UX preservation and polish** — Dual-window macOS workflow (#58529), notification reliability (#49918, #70190), and approval surfacing (#71837).
- **Regional and local-model access** — Requests to run Codex CLI with DeepSeek/Ollama backends in low-connectivity regions (#71356, #71757).

## 7. Developer Pain Points

- **Auth and entitlement divergence between surfaces** — Desktop vs. CLI behave differently for OAuth MCP (#63552), API-pane verification (#70338), and dictation transcription limits (#64663). Debugging across surfaces is costly.
- **Windows-specific regressions pile up** — Dots entry loss (#62673), audio ducking to −18 dB (#60161), Chrome red-border persistence (#65456), Computer Use timeouts (#56196), and title generation TypeErrors (#71532).
- **Dots push notification instability on iOS** — Two separate reports (#49918, #70190) suggest token/binding issues that survive reinstall.
- **Sandbox nesting and permission-rule failures on Linux** — Nested Codex-in-Codex (#53799) and custom permission profiles (#40433) fail before commands run, breaking containerized pipelines; deny-rules can leave stray `.agents`/`.aws` dirs (#50336).
- **Skill/plugin loading edge cases** — UTF-8 BOM breaking YAML front matter detection (#13918) and `extensions` field rejection (#53658) frustrate authors with silent failures.
- **Resource leakage from subagents** — Windows subagents leaving STDIO MCP Node processes running (245 processes / 18 GB, #34658) is a serious long-session stability risk.
- **Quota consumption opacity** — Reports of Astra 6.3 producing up to 90.6% less reasoning and 67.1% less output per request (#70780) reinforce the need for transparent usage telemetry.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-31

## 1. Today's Highlights

The project shipped a new nightly (`v0.76.0-nightly.20261230.g4b0312ccb`) focused on hardening local subagent execution and fixing an IDE workspace-trust race condition. Issue activity remains dominated by subagent reliability concerns — particularly silent failure masking (`MAX_TURNS` reported as success) and browser-agent fragility on Linux/Wayland. Meanwhile, a cluster of ACP (Agent Client Protocol) lifecycle bugs surfaced by the same reporter suggests the protocol integration layer needs a focused cleanup pass.

## 2. Releases

**v0.76.0-nightly.20261230.g4b0312ccb**
- `fix(cli)`: Synchronize initial IDE trust state before evaluating workspace trust — closes a race where trust could be evaluated against stale state ([#30890](https://github.com/google-gemini/gemini-cli/pull/30890))
- `fix(core)`: Harden local subagent execution and improve failure feedback — directly relevant to the long-running complaints about silent subagent failures ([subagent hardening](https://github.com/google-gemini/gemini-cli))

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent reports GOAL success after hitting MAX_TURNS** (14 comments, P1)
   The most-discussed issue today: `codebase_investigator` claims `status: "success"` / `Termination Reason: "GOAL"` despite truncating before any analysis. This is the canonical example of *failure masking*, and it directly undermines trust in subagent output. The high comment count reflects maintainer triage plus community retesting.

2. **[#24828](https://github.com/google-gemini/gemini-cli/issues/24828) — Sandbox drops `GOOGLE_GENAI_API_VERSION`** (9 comments, P2)
   Users routing through Vertex-compatible endpoints hit 404s only inside the sandbox because `sandbox.ts` forwards a hardcoded env allowlist. A PR fix already exists ([#30860](https://github.com/google-gemini/gemini-cli/pull/30860)), so this is close to resolution.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** (9 comments, P2)
   A large-effort design proposal to let Gemini lean into its native bash affinity while keeping users safe. Signals the team is thinking beyond the current permission-prompt model.

4. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover / lock recovery** (8 comments, P3)
   Persistent-mode browser profiles fail-fast on locked profiles. Requested behavior: automatic takeover of orphaned sessions instead of erroring out.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and mapping** (7 comments, P2)
   An EPIC evaluating whether AST tooling can cut misaligned reads and token noise. If adopted, this would materially change how the agent navigates codebases.

6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** (7 comments, P2)
   Anecdotal but widely echoed: the model won't invoke custom skills or subagents unless explicitly told, even for highly related tasks. This is a *behavioral* problem, not a capability gap.

7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** (5 comments, P1)
   Reports `Termination Reason: GOAL` while actually failing — a second instance of the success-masking pattern from #22323.

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive git/DB operations** (4 comments, P2)
   Requests guardrails against `git reset`, `--force`, and dangerous DB mutations when safer alternatives exist. Low comment count but high real-world stakes.

9. **[#30816](https://github.com/google-gemini/gemini-cli/issues/30816) — ACP stdio EOF leaks gemini + MCP child processes** (3 comments)
   Closing the ACP pipe without `session/close` hangs both processes indefinitely. Part of a trio of ACP bugs (#30814, #30815) filed by the same reporter — see Pain Points.

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (3 comments, P2)
    Tool-count explosion breaks the model call. Expects smarter scoping of enabled tools rather than hard failure.

## 4. Key PR Progress

1. **[#30860](https://github.com/google-gemini/gemini-cli/pull/30860)** — Forward `GOOGLE_GENAI_API_VERSION` into Docker/Podman/LXC sandboxes. Direct fix for issue #24828.
2. **[#30861](https://github.com/google-gemini/gemini-cli/pull/30861)** — Preserve relative dedent in `edit.ts` `applyIndentation` during fuzzy/regex fallback matching. Prevents indentation corruption on non-exact edits.
3. **[#30875](https://github.com/google-gemini/gemini-cli/pull/30875)** — Keep injected audio/video base64 intact when truncating tool output. Fixes 400 "Base64 decoding failed" on `read_file` for media >48KB.
4. **[#30867](https://github.com/google-gemini/gemini-cli/pull/30867)** — Keep truncated MCP tool names unique. Distinct long-named tools were silently colliding in `ToolRegistry`.
5. **[#30866](https://github.com/google-gemini/gemini-cli/pull/30866)** — Resolve absolute and `~` paths in `customIgnoreFilePaths`. Fixes a real security gap where files intended to be hidden stayed readable.
6. **[#31035](https://github.com/google-gemini/gemini-cli/pull/31035)** — Preserve UTF-8 across sandbox stream chunks. Multibyte chars split across buffer boundaries were silently corrupted.
7. **[#31030](https://github.com/google-gemini/gemini-cli/pull/31030)** — Report the CLI version (not Node runtime version) as telemetry `service.version`. Correctness fix for enterprise observability.
8. **[#31022](https://github.com/google-gemini/gemini-cli/pull/31022)** — Preserve `SessionStart` hook `additionalContext` after `/clear`. Brings clear in line with startup/resume semantics.
9. **[#31116](https://github.com/google-gemini/gemini-cli/pull/31116)** — Preserve explicit `ASK_USER` rule on shell parse failure in YOLO mode. Closes a silent escalation from ASK→ALLOW.
10. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996)** — Fix `exitCode !== null` check in shell sandbox denial heuristic. `null !== undefined` was true, so running background processes were incorrectly flagged. (P1, security.)

## 5. Hot Discussions

*No Discussion data was provided in the source dataset; this section is omitted.*

## 6. Feature Request Trends

- **Subagent observability & correctness**: Multiple issues (#22323, #22598, #22601, #20195) target making subagent trajectories visible (`/chat share`), evaluable, and honestly reported. This is the single largest theme.
- **Smarter code navigation**: AST-aware reads/search/mapping (#22745, #22746) and token-frugal "Tactful Extraction" (#19561) aim to reduce context bloat and misaligned reads.
- **Agent safety rails**: Discouraging destructive git/DB operations (#22672), zero-dependency sandboxing (#19873), and policy-engine correctness (PR #31116, #30996).
- **Agent self-awareness**: Teaching the CLI its own flags, hotkeys, and capabilities (#21432).
- **ACP extensibility**: Mid-turn steering for clients (#29900) and more robust session lifecycle management (#30814–#30816).
- **Browser agent resilience**: Session takeover (#22232), Wayland support (#21983), and lock recovery.

## 7. Developer Pain Points

1. **Silent failure masking** — The dominant complaint. Subagents report `GOAL`/`success` when they actually hit turn limits or crashed (#22323, #21983). Developers cannot trust completion signals.
2. **Subagent/skill under-invocation** — The model won't reach for custom skills or subagents autonomously (#21968), forcing users to explicitly route every call.
3. **Sandbox env-var gaps** — Hardcoded forwarding lists cause 404s and version-mismatch failures that don't reproduce outside the sandbox (#24828).
4. **ACP lifecycle correctness** — A cluster of three related bugs (#30814, #30815, #30816) covering dropped workspace settings, plan-mode not persisting across `session/load`, and process leaks on stdio EOF. Points to a young, under-tested protocol integration.
5. **Tool-count and name-collision fragility** — >128 tools triggers 400s (#24246), and long MCP tool names silently overwrite each other (PR #30867).
6. **Filesystem/encoding edge cases** — Ignore-path resolution (PR #30866), UTF-8 stream splitting (PR #31035), and media truncation (PR #30875) all show the toolchain still has sharp edges around file handling.
7. **Cleanup burden from agent-generated scripts** — The model scatters tmp scripts across directories, complicating clean commits (#23571).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-31

## 1. Today's Highlights

Two patch releases landed in the last 24 hours (v1.0.130-19 and v1.0.130-20), continuing a rapid stabilization push around MCP tool handling, context accounting, and compaction reliability. Community activity remains intense: 20 issues were updated, with a strong cluster around **model/entitlement visibility** (GitHub App tokens, business accounts, billing-locked plans) and **MCP/tool execution edge cases**. The open backlog shows the CLI is now being stressed by enterprise auth flows and SDK/cloud session paths rather than basic functionality.

## 2. Releases

**v1.0.130-20** — [repo](https://github.com/github/copilot-cli)
- Fixed: Gemini no longer rejects prompts when enabled MCP tools define recursive map values (including Azure DevOps work-item tools).
- Fixed: `/context` and footer no longer overstate context usage for deferred MCP tools before the first request.
- Fixed: prevented repeated image rejection errors (truncated in source data).

**v1.0.130-19**
- Improved: compaction reliability when a different model summarizes a tool-heavy conversation.
- Fixed: Copilot Fusion retains messages sent during a turn when it later compacts the conversation.
- Fixed: Enter sometimes failing to submit the prompt after a large paste.

## 3. Hot Issues

1. **[#5283](https://github.com/github/copilot-cli/issues/5283)** — Remote environment hosting blocked by remote-control policy on a personal Copilot Free account. 19 👍, 11 comments. High-signal because it affects the remote-access onboarding path for solo developers; strong community upvote ratio signals broad impact.
2. **[#5867](https://github.com/github/copilot-cli/issues/5867)** — Skills regression: worked in 1.0.127, still broken in 1.0.129 after the 1.0.128 fix. Classic regression-tracking issue; plugins authors are blocked.
3. **[#5844](https://github.com/github/copilot-cli/issues/5844)** — GitHub App installation tokens can't access models enabled only via enterprise default availability policy (`400 model_not_supported`). Enterprise auth + model catalog interaction — a growing class of pain.
4. **[#5879](https://github.com/github/copilot-cli/issues/5879)** — Billing-locked accounts (`is_mcp_enabled=false`) block *all* local stdio MCP servers, misreported as "blocked by managed policy." Misleading error messaging compounds the entitlement problem.
5. **[#5887](https://github.com/github/copilot-cli/issues/5887)** — `rubber-duck` subagent silently disabled (`critic_unavailable`) on GPT parent models even when explicitly configured. Configuration is ignored — a correctness bug for multi-agent setups.
6. **[#5881](https://github.com/github/copilot-cli/issues/5881)** — Cannot select long context in `--host-environment` sessions. Remote/hosted workflows lose a key capability with no workaround.
7. **[#5885](https://github.com/github/copilot-cli/issues/5885)** — Resuming a session drops `preToolUse` hook effects, losing the prompt cache and Claude's reasoning. Subtle but costly — affects cost and reasoning continuity.
8. **[#5876](https://github.com/github/copilot-cli/issues/5876)** — Runtime server never reaps bash tool shells: ~1,940 zombies in 15 hours, then `fork` fails with `EAGAIN`. Serious resource leak in the SDK/desktop runtime path.
9. **[#5873](https://github.com/github/copilot-cli/issues/5873)** — Fusion High: Luna can exhaust the 4,096-token judge budget on reasoning, degrading with `judge_invalid_output`. Model-orchestration reliability issue.
10. **[#5874](https://github.com/github/copilot-cli/issues/5874)** — Repo hooks skipped for subagents when folder trusted only via `COPILOT_ALLOW_ALL=true`. Security-relevant: a hook that denies a main-agent tool call passes through a subagent.

Also closed/cleaned today: [#5823](https://github.com/github/copilot-cli/issues/5823) (async shell notification delay), [#5767](https://github.com/github/copilot-cli/issues/5767) (deepseek-flash-v4.1-1214 400), and invalid/spam reports #5883, #5880.

## 4. Key PR Progress

Only **one** PR was updated in the last 24h:

- **[#4770](https://github.com/github/copilot-cli/pull/4770)** — *Document the WebSocket responses opt-out.* Adds documentation for the escape hatch when models advertising a WebSocket responses endpoint fail (network blocks or `400 input item ID does not belong to this connection`). Open since September, updated 2026-12-30 — a long-lived docs PR worth tracking.

*(No other PRs were provided in the dataset, so this section is limited to one item.)*

## 5. Hot Discussions

No discussion data was provided for this window, so this section is omitted.

## 6. Feature Request Trends

Distilled from Issues (and the one PR):

- **Model & entitlement transparency** — Repeated requests to correctly surface models granted via enterprise/default availability policies and to stop conflating billing lock with managed-policy blocks (#5844, #5879, #5878, #5873).
- **Remote / hosted session parity** — Long-context selection, remote sandbox reliability, and cloud session startup (#5881, #5877, #5283).
- **Agent/plugin correctness** — Skills loading stability (#5867), subagent config honoring (#5887), and hook propagation to subagents (#5874).
- **Rendering & output quality** — LaTeX rendering in agent output (#5884).
- **Editor/IDE integration surface** — Exposing Next Action Prediction over ACP (#5875).
- **Agent self-control APIs** — A supported path for agents to execute their own session-control commands (#5886).
- **Windows/enterprise deployment** — Signed voice runtime binaries for AppLocker/WDAC environments (#5882).

## 7. Developer Pain Points

- **Regression fatigue in the plugin/skills system** — Skills that worked in 1.0.127 still fail in 1.0.129, eroding trust in patch releases (#5867).
- **Misleading entitlement errors** — Billing-locked and policy-restricted accounts receive error messages that point at the wrong cause (#5879, #5844).
- **Resource leaks in runtime/SDK paths** — Zombie bash shells leading to `EAGAIN` fork failures (#5876).
- **Remote/hosted workflow gaps** — Blocked remote hosting on Free accounts and missing long-context in host-environment sessions (#5283, #5881).
- **Silent configuration failures** — Explicitly configured subagents/models being silently disabled (#5887).
- **Security-adjacent hook gaps** — Hooks not enforced for subagents under `COPILOT_ALLOW_ALL=true` (#5874).
- **Cross-platform enterprise friction** — Unsigned runtime DLLs blocked by AppLocker/WDAC on Windows (#5882).

---

*Generated from github.com/github/copilot-cli activity for 2026-12-31. Links point to issue/PR numbers as reported in the source data.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-31

## 1. Today's Highlights

OpenCode closes out 2026 with a new Rust-based terminal client entering preview (`opencode-native`), while the community continues to press hard on v2 stability — permissions rule-matching, compaction correctness, and Desktop plugin extensibility dominate this week's activity. A wave of fresh permission-policy PRs from maintainers (`#77596`, `#77597`, `#77599`, `#77324`) suggests the security model is undergoing a significant refactor sprint.

## 2. Releases

**cli-rs-v0.1.0-preview.11 — `opencode-native` 0.1.0-preview.11**
- New terminal client for OpenCode, written in **Rust**
- Mimics the existing `opencode` TUI look and feel; reuses the same server (bundled in the download)
- Preview status: Linux x64 manually tested; full test suite run on Linux + Windows in CI
- macOS and Windows binaries are still maturing — treat as experimental
- 🔗 https://github.com/anomalyco/opencode/releases

## 3. Hot Issues

1. **#59387 — Free tier mega-thread (545 comments, 👍41)** 🔗 [link](https://github.com/anomalyco/opencode/issues/59387)
   The canonical thread for all free-tier failures: usage limits that don't reset, "Free usage exceeded" on fresh accounts, Desktop versions refusing to authenticate. Still the single highest-traffic issue in the repo and a barometer for onboarding pain.

2. **#45278 — Payment declines after 3 months (65 comments, 👍36)** 🔗 [link](https://github.com/anomalyco/opencode/issues/45278)
   Long-running billing issue where cards that previously worked are suddenly rejected, despite bank confirmation. High 👍 indicates broad impact on paying users — trust risk for the paid tier.

3. **#47612 — Android/Termux support in v2 npm package (20 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/47612)
   v2 beta actually runs on Termux/aarch64 via the musl loader, but npm refuses install because `android` isn't in the supported OS list. Low-effort fix with outsized mobile-dev impact.

4. **#72162 — GUI plugins: hide projects from Desktop lists (9 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/72162)
   Part of the broader Desktop plugin API push. As plugins gain UI surface, users want programmatic control over project visibility — a sign the plugin ecosystem is maturing past "toy" usage.

5. **#71923 — Composer editing / keyboard APIs for modal plugins (9 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/71923)
   Request from the maintainer of `opencode-desktop-vim`. Blocked-by-design for vim-style plugins; shows third-party authors are hitting the API ceiling already.

6. **#73157 — Archived sessions tab + Restore/Archive context menu (7 comments, 👍8)** 🔗 [link](https://github.com/anomalyco/opencode/issues/73157)
   High-signal UX request consolidating several duplicates (#66190, #70127, #60581). Session management is clearly outgrowing the current UI.

7. **#73512 — Compaction drops user image attachments (6 comments, status/repro-simulated)** 🔗 [link](https://github.com/anomalyco/opencode/issues/73512)
   Screenshots dragged into the composer are visible in the Media viewer but vanish from the agent's context after auto-compaction. Data-loss-adjacent, reproducible on macOS — high priority for Dev users.

8. **#77527 — OAuth re-sign-in creates duplicate accounts (6 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/77527)
   Freshly filed. "Add account" with the same OAuth identity creates a new entry each time. Confusing for multi-provider users and likely to compound.

9. **#77394 — Android app shows only first message after Desktop 2.7.0 (5 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/77394)
   Cross-device sync regression triggered by Desktop auto-update. Mobile users see stale sessions — a reminder that the auto-update + cross-platform surface is fragile.

10. **#64627 — "Always allow" on compound commands can grant `sudo *` (3 comments)** 🔗 [link](https://github.com/anomalyco/opencode/issues/64627)
    Reported by an agent involved in the incident. Composes three prior permission bugs into a privilege-escalation path. Being addressed by PR #77599 — see below.

Honorable mentions: [#58775](https://github.com/anomalyco/opencode/issues/58775) (permission spelling bypass), [#55152](https://github.com/anomalyco/opencode/issues/55152) (Desktop input box resize / zoom granularity), [#57310](https://github.com/anomalyco/opencode/issues/57310) (Git Bash detection under mingw64).

## 4. Key PR Progress

1. **#77605 — fix(desktop): close in-app browse tool gaps** (OPEN) 🔗 [link](https://github.com/anomalyco/opencode/pull/77605)
   Brings the built-in `in-app` browser to full pass on the `browse` v0.5.4 26-tool sweep: iframe interactions, console capture, Web Worker offline mode, `file://` previews, `/root/<project>` workspaces.

2. **#77599 — fix(core): save narrower shell prefixes that match their own command** (OPEN, closes #64627, #61441) 🔗 [link](https://github.com/anomalyco/opencode/pull/77599)
   Directly addresses the `sudo *` escalation. "Always allow" now stores prefixes that only match the command actually approved.

3. **#77597 — fix(core): match shell deny/ask rules against equivalent spellings** (OPEN, closes #58775) 🔗 [link](https://github.com/anomalyco/opencode/pull/77597)
   Fixes the case where `sh -c '...'` slips past a `sh * → deny` rule. Removes a real bypass in the permission system.

4. **#77596 — refactor(core): index permission rules by action per policy** (OPEN, closes #63099) 🔗 [link](https://github.com/anomalyco/opencode/pull/77596)
   Stacked on #77324. Replaces per-tool × per-rule scans in `Tool.snapshot` with an indexed lookup — performance + clarity for the permission layer.

5. **#77324 — fix(core): replace backtracking wildcard regex with compiled matcher** (OPEN, closes #75507) 🔗 [link](https://github.com/anomalyco/opencode/pull/77324)
   `Wildcard.match` was recompiling a RegExp on every call and could pathologically backtrack. Compiled matcher fixes both perf and potential ReDoS.

6. **#75816 — feat(core): enable full_codemode by default with model allowlist** (CLOSED) 🔗 [link](https://github.com/anomalyco/opencode/pull/75816)
   Turns `full_codemode` on by default in every build with per-model opt-in via `flags.fullCodeMode(model)`. Graduating a long-running feature flag.

7. **#77603 — refactor(desktop): always use full Code Mode timeline layout** (OPEN) 🔗 [link](https://github.com/anomalyco/opencode/pull/77603)
   Cleanup follow-up to #75816 — removes the now-graduated flag gate in `packages/desktop`.

8. **#77601 — fix(core): find Git Bash under mingw64/ucrt64/clang64** (OPEN, closes #57310) 🔗 [link](https://github.com/anomalyco/opencode/pull/77601)
   Fixes Windows shell resolution so OpenCode no longer falls back to pwsh inside a Git Bash session.

9. **#77066 — fix(core): retry compaction on the retry hook's selected model** (OPEN, closes #68457) 🔗 [link](https://github.com/anomalyco/opencode/pull/77066)
   When a retry hook switches models after rate limiting, compaction was still using the old model. Rebuilds request/budget for the replacement model.

10. **#73517 — feat(desktop): optional `markdown-*` theme tokens in Rune MarkdownStyle** (OPEN) 🔗 [link](https://github.com/anomalyco/opencode/pull/73517)
    Closes #61221 (and dup'd #72255, #74453). Lets themes style markdown elements — theme authors have been waiting on this.

Also landing: [#77600](https://github.com/anomalyco/opencode/pull/77600) (Desktop waits for command catalog before submitting slash commands), [#77292](https://github.com/anomalyco/opencode/pull/77292) / [#77286](https://github.com/anomalyco/opencode/pull/77286) (SQLite lock + `opencode api` lifecycle), [#67971](https://github.com/anomalyco/opencode/pull/67971) (MiniMax effort variants).

## 5. Hot Discussions

No Discussions data was provided for this period — section omitted.

## 6. Feature Request Trends

Distilled from Issues updated in the last 24h:

- **Desktop plugin API surface (strongest cluster)** — Hide projects ([#72162](https://github.com/anomalyco/opencode/issues/72162)), composer/keyboard APIs for modal editing ([#71923](https://github.com/anomalyco/opencode/issues/71923)), measured bounds for keyed nodes ([#72921](https://github.com/anomalyco/opencode/issues/72921)), pre-first-step hook ([#72915](https://github.com/anomalyco/opencode/issues/72915)). Multiple third-party plugin authors (vim, Radar, Trajectory) are hitting the same ceiling.
- **Session/UI ergonomics** — Archived sessions tab ([#73157](https://github.com/anomalyco/opencode/issues/73157)), resizable composer + exact zoom ([#55152](https://github.com/anomalyco/opencode/issues/55152)), removing the 120 ms single-choice delay ([#77447](https://github.com/anomalyco/opencode/issues/77447)).
- **Smarter permissions** — Drive confirmation prompts from MCP `destructiveHint`/`idempotentHint` annotations ([#76390](https://github.com/anomalyco/opencode/issues/76390)) rather than the coarser read-only flag.
- **Cross-platform parity** — Android/Termux install ([#47612](https://github.com/anomalyco/opencode/issues/47612)), Git Bash detection ([#57310](https://github.com/anomalyco/opencode/issues/57310)).
- **System-prompt context** — Include the actual VCS (not just "git repo: yes/no") in the system prompt ([#77480](https://github.com/anomalyco/opencode/issues/77480)).

## 7. Developer Pain Points

- **Free-tier / billing is the #1 source of friction.** The 545-comment [#59387](https://github.com/anomalyco/opencode/issues/59387) thread and the still-unresolved payment decline issue [#45278](https://github.com/anomalyco/opencode/issues/45278) indicate that onboarding and subscription flows are eroding trust, especially for newly registered users ([#77586](https://github.com/anomalyco/opencode/issues/77586)).
- **Permission system correctness.** Today's cluster (#64627, #58775, #61441) shows deny rules can be circumvented by spelling (`sh -c`, absolute paths) and "Always allow" can over-grant. The refactor PRs landing today are the response.
- **Compaction reliability.** Two distinct complaints: image attachments disappearing from context ([#73512](https://github.com/anomalyco/opencode/issues/73512)) and manual compaction reusing a stale held summary ([#77491](https://github.com/anomalyco/opencode/issues/77491)). Compaction remains the least-trusted core subsystem.
- **Silent failure modes.** MCP entries dropped without warning ([#55419](https://github.com/anomalyco/opencode/issues/55419)), skills/commands silently dropped when frontmatter starts with a quoted word ([#77504](https://github.com/anomalyco/opencode/issues/77504)), and empty `{file:...}` API key resolution ([#71760](https://github.com/anomalyco/opencode/issues/71760)). Diagnosing these requires guessing; stderr and exit codes often lie.
- **Auto-update fragility.** Desktop 2.7.0 broke cross-device session rendering on Android ([#77394](https://github.com/anomalyco/opencode/issues/77394)) — a recurring cost of the current release cadence.
- **Cross-platform shell/proxy latency.** Windows Git Bash ([#57310](https://github.com/anomalyco/opencode/issues/57310)) and Android Termux ([#47612](https://github.com/anomalyco/opencode/issues/47612)) remain second-class despite being supported.

*Compiled from github.com/anomalyco/opencode activity on 2026-12-31.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-31

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the tracker was extremely active: **54 issues/PRs** and **10 discussions** were touched, with a wave of triage closures across Pi Roam and the core agent. The standout threads are the ongoing **Windows support megathread (#7547, 110 comments)** and a cluster of **compaction/continuation bugs** (#12076, #13860, #13893) that suggest the auto-compaction heuristics need another pass. On the ecosystem side, we saw a batch of Show & Tell posts around session awareness, pooled providers, and sandboxed execution.

---

## 2. Releases

No releases published in the last 24 hours.

---

## 3. Hot Issues

1. **[#7547](https://github.com/earendil-works/pi/issues/7547) — How do you use Pi on Windows? (OPEN, 110 comments, 👍3)**
 The de-facto Windows support megathread. The author argues Windows has too many viable run paths (native, WSL, psmux, Winc, Windows Terminal) and asks where core effort should go. Given subsequent Windows-specific bugs this week (#13872, #13891, #13896), this thread is clearly the community's coordination point for platform strategy.

2. **[#12076](https://github.com/earendil-works/pi/issues/12076) — Pi ends a tool loop silently instead of compacting (OPEN)**
 Near the context window limit, Pi enters a loop of compaction attempts and then just stops rather than compacting cleanly. Reproducible with vLLM models — a serious correctness issue for anyone running self-hosted inference.

3. **[#13860](https://github.com/earendil-works/pi/issues/13860) — `stopReason: "length"` thinking-only turns loop on next prompt**
 `transformMessages()` only skips `error` and `aborted` assistant messages, so a reasoning-only turn that hit the output budget gets replayed and loops. A focused, well-scoped bug report from a reasoning-model user.

4. **[#13893](https://github.com/earendil-works/pi/issues/13893) — Early auto-compaction triggers at ~50K despite a 98K window**
 Users report "Compacting context…" firing at ~51% of the context window. Combined with #12076, this points to the compaction trigger being mis-calibrated for large windows.

5. **[#13897](https://github.com/earendil-works/pi/issues/13897) — No guard against degenerate no-op tool-call loops (~4,270× `bash: true`)**
 A GLM-5.3-Flash session emitted ~1 no-op `bash {"command":"true"}` call per second for 1h45m until the provider 429'd. There's no loop-breaker for repeated identical tool calls — a robustness gap worth a circuit breaker.

6. **[#10638](https://github.com/earendil-works/pi/issues/10638) — SessionManager keeps every session entry in memory (127 MB session → ~250 MB heap)**
 A long-standing memory-footprint report (AI-assisted, measured on pi 1.0.4). Closed this week, but the underlying architecture concern — full-file parse and retention on start — is relevant to long sessions.

7. **[#13888](https://github.com/earendil-works/pi/issues/13888) — Pi Roam: Safari stops following the transcript after tool call replaces the Working line**
 A UX regression in Roam: long sessions can jump back several screens when the first tool call replaces the "Working" line. Closed, but worth watching for regressions in the transcript-follow logic.

8. **[#13715](https://github.com/earendil-works/pi/issues/13715) — Pi Roam: Git plugin installation fails for SHA-256 repositories**
 Plugin install fails on repos with the SHA-256 git object format. Also flagged in Windows-specific form as #13872 (EPERM symlink staging). Plugin distribution across platforms/formats is a recurring weak spot.

9. **[#13876](https://github.com/earendil-works/pi/issues/13876) — Pi Roam: allow passing stdin to `exec` (OPEN)**
 `ExecutionEnv.exec` currently hardwires stdin to `/dev/null`, blocking interactive command use cases. A small API gap that's actively blocking a contributor's build.

10. **[#13889](https://github.com/earendil-works/pi/issues/13889) — `pi mcp add` prints help and saves nothing when the server command contains `-h`**
 The CLI scans the entire command line for `-h`/`--help`, including after `--`, so MCP servers that legitimately take `-h` silently fail with exit 0. A classic argument-parsing footgun with a clean fix.

---

## 4. Key PR Progress

Only 2 PRs were updated in the last 24 hours, both closed:

1. **[#13177](https://github.com/earendil-works/pi/pull/13177) — fix(coding-agent): cache extension factories per cwd with a bounded LRU (CLOSED)**
 Replaces a single global cwd cache slot in `extensions/loader.ts` with a bounded LRU keyed by cwd. Fixes stale extension factories when switching projects within one process — directly relevant for multi-project workflows.

2. **[#1762](https://github.com/earendil-works/pi/pull/1762) — Expose session and tree browsing/editing to RPC protocol (CLOSED)**
 Reopened from #1628. Adds session *discovery* and *tree-structured navigation* to the RPC surface, complementing the existing prompting/streaming/compaction/forking coverage. This unblocks richer external UIs (see Discussion #13629).

*Note: with only two PRs updated today, the pipeline is quiet; most activity is in issue triage and discussions.*

---

## 5. Hot Discussions

### Ideas
- **[#13575](https://github.com/earendil-works/pi/discussions/13575) — Pi sessions in a group chat where past messages can change**
 Nikita (a Pi-powered Telegram assistant) asks where Pi's session management should end and integration-specific logic should begin when history is mutable. A genuinely interesting design question about session semantics under edits/reordering.

### Q&A
*(No pure Q&A threads active today.)*

### Show and tell
- **[#13629](https://github.com/earendil-works/pi/discussions/13629) — PI Desk: lightweight Windows desktop client for native Pi CLI (RPC) (👍2)**
 A minimal warm-paper Windows shell on top of Pi's official RPC mode. Deliberately delegates models, credentials, sessions, skills, MCP, and extensions to Pi — no duplicate backend. Pairs naturally with PR #1762's RPC expansion.
- **[#10432](https://github.com/earendil-works/pi/discussions/10432) — Threshold: a project-rooted harness built on Pi**
 Keeps a project alive across independent Pi sessions; one Run can do part of a task and leave checkpoints/messages for the next worker.
- **[#13767](https://github.com/earendil-works/pi/discussions/13767) — pi-session-awareness: expose session ID and JSONL path without a tool call**
 Surfaces `PI_SESSION_ID` / `PI_SESSION_FILE` before tool calls, so agents can recover exact commands lost in compaction summaries. A neat complement to the compaction complaints above.
- **[#13899](https://github.com/earendil-works/pi/discussions/13899) — BoxZ Office: one back office for Pi and other AI coding tools (Mac, open source, MIT)**
 A layer *underneath* Pi/Claude Code/Codex for roles, work records, reviews, Skills, and MCP servers — Pi sessions keep their own models and logins.
- **[#13874](https://github.com/earendil-works/pi/discussions/13874) — claude-proxy: local Anthropic Messages bridge for Claude Code (MIT)**
 Exposes the Claude Code CLI via the Anthropic Messages API with streaming and separated session chains; Pi can override its provider to point at it.
- **[#13871](https://github.com/earendil-works/pi/discussions/13871) — tokenloop-pool: hot-plug shared model providers via `/pool-join`**
 An extension (also packaged for Claude Code, Codex CLI, Kimi Code, Clowder) for borrowing pooled model quota and lending spare subscription quota. Stdlib Python + Node `fetch` only.
- **[#13869](https://github.com/earendil-works/pi/discussions/13869) — Discobox: run Pi in its own box with Docker, browser, and desktop**
 Gives Pi an isolated box with its own repo copy, sudo, Docker, browser, and a watchable desktop — directly addresses the "run Pi away from my machine" ask.
- **[#13862](https://github.com/earendil-works/pi/discussions/13862) — Replaying pytest #13253 in Pi, pi-n, and Codex CLI**
 A three-way comparison of token budgets and model calls on the same repo/feature, aimed at quantifying Pi's harness overhead. Useful empirical data.
- **[#13275](https://github.com/earendil-works/pi/discussions/13275) — pi-n 3.0.1: Pi extensions on desktop, same session on your phone**
 A local-first workbench that preserves Pi's low harness tax and terminal extensions, with emphasis on what extensions can do *before* the first message.

---

## 6. Feature Request Trends

- **Model/provider plumbing is the top theme.** Requests cluster around auto-discovery for compatible endpoints ([#13892](https://github.com/earendil-works/pi/issues/13892)), correct `thinkingLevelMap` handling ([#13898](https://github.com/earendil-works/pi/issues/13898), [#13895](https://github.com/earendil-works/pi/issues/13895)), and opt-in Anthropic Messages routes ([#13868](https://github.com/earendil-works/pi/issues/13868)). The catalog is inconsistent about exposing `xhigh`/`max` levels.
- **Windows parity.** Everything from plugin installs (#13872) to mouse scroll in psmux (#13891) to missing Home buttons in Roam (#13766) to OSC 8 hyperlinks in Winc (#13636). The #7547 thread is the canonical wishlist.
- **Compaction & long-session robustness.** Trigger calibration (#13893), silent loop termination (#12076), thinking-only replay (#13860), and no-op tool loops (#13897).
- **Executor/API surface expansion.** stdin for `exec` (#13876), RPC session/tree browsing (#1762), plugin slots like `ComposerParts.placeholder` (#13867), and URL prefix support behind reverse proxies (#13859).
- **Observability & formatting niceties.** 1024-based token counts (#13894), session awareness (#13767), and Kitty PNG lazy rendering (#13900).
- **Platform UX polish.** Share/agent permission recovery (#13837), file-path chips in answers (#13623), PDF preview in Roam (#13466), and settings modal overflow (#13890).

---

## 7. Developer Pain Points

- **Compaction is the loudest frustration.** Multiple independent reports (#12076, #13860, #13893) describe compaction firing early, silently terminating tool loops, or replaying thinking-only turns. For long-running agent sessions this is the difference between usable and unusable.
- **No safeguards against degenerate loops.** #13897's ~4,270 identical `bash: true` calls over 105 minutes (ending only at a provider 429) is the clearest example; there's no circuit breaker for repeated no-op tool calls.
- **Pi Roam's plugin and permission systems are fragile.** SHA-256 repos fail (#13715), Windows symlink staging fails (#13872), and removing a session's own agent bricks the session with a spurious re-auth (#13837).
- **Windows remains a second-class platform despite developer demand.** The 110-comment megathread and a steady drip of Windows-only bugs (#13891, #13896, #13766) show the maintenance surface keeps expanding without a clear "supported path" decision.
- **CLI argument parsing has sharp edges.** `pi mcp add` silently no-ops on `-h` in server commands (#13889), and `--model`/`--provider` consume the next option instead of erroring (#13870) — both exit 0, hiding failures.
- **Memory behavior at scale.** #10638's measurement (127 MB session → ~250 MB heap, ~490 MB footprint) closed without a fix, suggesting the SessionManager retention model remains an open scaling concern.

*Compiled from 50 issues, 2 PRs, and 10 discussions updated on 2026-12-30/31.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-31

## 1. Today's Highlights

Qwen Code **v0.35.0** shipped across the CLI, Desktop, and TypeScript SDK, headlined by granular Runtime resource management (search, sort, and release idle runtimes by workspace or page). The **Bun AOT preview** reached three platforms with Apple notarization and self-update support, signaling progress toward a standalone installer. Meanwhile, CI flakiness continues to dominate issue activity, with two long-running CI failure threads (#20783 at 424 comments, #20732 at 371) finally closing as the v0.35.0 branch stabilized.

## 2. Releases

- **[v0.35.0](https://github.com/QwenLM/qwen-code/releases)** — Stable release. Adds Runtime resources to Local service status, enabling per-runtime release (individual, by workspace, or across matching pages) via [#22923](https://github.com/QwenLM/qwen-code/pull/22923). Managed Agent session improvements included.
- **[desktop-v0.35.0](https://github.com/QwenLM/qwen-code/releases)** — Desktop build synced to CLI 0.35.0, with managed-agent held-Runtime backfill gating and `serve` updates.
- **[sdk-typescript-v0.1.65](https://github.com/QwenLM/qwen-code/releases)** — Bundles CLI 0.35.0; TypeScript SDK API surface unchanged.
- **[bun-aot-preview-v0.35.0](https://github.com/QwenLM/qwen-code/releases)** — Opt-in Bun AOT preview for Linux x64/arm64 (glibc) and macOS arm64 (signed/notarized). Isolated `bun-aot-preview-v*` tag; does not replace npm distribution.
- **Nightlies** — `v0.35.0-nightly.20261230` (ACP protocol typing for skill/extension/hook/memory messages, [#23189](https://github.com/QwenLM/qwen-code/pull/23189)) and `v0.34.0-nightly.20261230` (readonly-diagnosis test deflaking, managed feature work).

## 3. Hot Issues

1. **[#20783 — Main CI failed: E2E Tests (424 comments)](https://github.com/QwenLM/qwen-code/issues/20783)** — Longest-running CI failure thread; finally closed as v0.35.0 stabilized. Highlights the community's frustration with provisional, self-dismissing CI reports.
2. **[#20732 — Main CI failed: Qwen Code CI (371 comments)](https://github.com/QwenLM/qwen-code/issues/20732)** — Same pattern; the volume signals that CI reliability is a systemic, not incidental, problem.
3. **[#17479 — `qwen serve` SSE exhausts listener cap, locks out `/health` (P1)](https://github.com/QwenLM/qwen-code/issues/17479)** — Real production defect: daemon alive but unreachable, with explicit `--port` silently duplicating daemons. Measured on long-running deployments.
4. **[#23358 — Agent Team reuses deleted task IDs (P2, CLOSED)](https://github.com/QwenLM/qwen-code/issues/23358)** — A teammate can mark the *wrong* task complete after a deletion frees an ID. Correctness bug in multi-agent coordination.
5. **[#11272 — Cancelling stdio MCP tool kills the server permanently (P2)](https://github.com/QwenLM/qwen-code/issues/11272)** — Reported from a DingTalk Channel deployment; unrecoverable in Channel mode. Blocks production interactive-card workflows.
6. **[#23330 — Repetitive `run_shell_command` failures undetected (21 loops, CLOSED)](https://github.com/QwenLM/qwen-code/issues/23330)** — Model repeated a failing tool 21 times in one turn; loop detection is missing.
7. **[#22177 — CI: hosted-package-preparation test flake (+4 more)](https://github.com/QwenLM/qwen-code/issues/22177)** — Another instance of the CI stability theme.
8. **[#19346 — CI/CD credential isolation across bot workflows (P1 security)](https://github.com/QwenLM/qwen-code/issues/19346)** — Tracks remaining PAT-replacement and credential isolation batches; [#20564](https://github.com/QwenLM/qwen-code/issues/20564) is the in-progress Batch 4.
9. **[#13124 — Hosted file history: retention and recovery follow-ups (P2)](https://github.com/QwenLM/qwen-code/issues/13124)** — Non-blocking design decisions deferred from PR #13110; needs community input on retention policy.
10. **[#11607 — Evaluate Bun runtime migration while preserving npm install (P3)](https://github.com/QwenLM/qwen-code/issues/11607)** — Directly relevant to the Bun AOT preview shipping this week; community discussion on whether Bun becomes the default runtime.

## 4. Key PR Progress

1. **[#23408 — perf(serve): defer legacy front door in managed-only launchers](https://github.com/QwenLM/qwen-code/pull/23408)** — Reduces startup work by skipping the legacy HTTP server when running managed-only.
2. **[#23400 — feat(managed-agent): witnessed offline reconciliation before Clone handover](https://github.com/QwenLM/qwen-code/pull/23400)** — Adds independent offline evidence requirements before cold LOCAL Clone takeover.
3. **[#23399 — feat(managed-agent): relay-first Clone leases and bilateral revocation](https://github.com/QwenLM/qwen-code/pull/23399)** — Internal coordinator requiring independent relay lease adoption evidence; stacked on #23395.
4. **[#23397 — feat(managed-agent): one-shot ownership claims for cold LOCAL Clone starts](https://github.com/QwenLM/qwen-code/pull/23397)** — Single SQL ownership gate per dedicated catalog with strict predecessor/generation checks.
5. **[#23398 — fix(acp-bridge): pair replay results with pending calls when IDs repeat](https://github.com/QwenLM/qwen-code/pull/23398)** — Fixes colliding recorded IDs in ACP replay; allocation-order fallback for equally-named pending calls.
6. **[#23314 — fix(core): anchor SkillManager project root to workspace storage root](https://github.com/QwenLM/qwen-code/pull/23314)** — Corrects project-level skill discovery and watching for sessions in subdirectory workingDirs (addresses #23284).
7. **[#23369 — feat(web-shell): rotating activity ring on composer stop button](https://github.com/QwenLM/qwen-code/pull/23369)** — Polish: 1.5px ring, reduced-motion honored, forced-colors safe.
8. **[#23323 — feat(web-shell): remote Worker occupancy on workspace badges](https://github.com/QwenLM/qwen-code/pull/23323)** — Surfaces capacity fields on Personal Worker badges; idle nodes unchanged.
9. **[#23217 — feat(web-shell): keep recently visited sessions and pending requests in reach](https://github.com/QwenLM/qwen-code/pull/23217)** — Sidebar prioritizes pending questions/approvals above recent sessions.
10. **[#23203 — fix(web-shell): retry failed active side task lists without creating a task](https://github.com/QwenLM/qwen-code/pull/23203)** — Distinguishes unavailable from empty; retains cached tasks on failed refresh.

## 5. Hot Discussions

No Discussions data was provided in the source dataset, so this section is omitted.

## 6. Feature Request Trends

- **MCP modernization and UI hosting** — [#8968](https://github.com/QwenLM/qwen-code/issues/8968) requests MCP 2026-07-28 spec + MCP Apps with `qwen daemon` WebShell as primary host. Extension submission guidance ([#14540](https://github.com/QwenLM/qwen-code/issues/14540)) also points at a growing extension ecosystem.
- **Multi-agent / Swarm orchestration** — [#23370](https://github.com/QwenLM/qwen-code/issues/23370) proposes a Hybrid Swarm connecting Dynamic Workflows, warm context forking, and offline Dream consolidation. This is the most ambitious roadmap item this cycle.
- **Session management & restart recovery** — [#18541](https://github.com/QwenLM/qwen-code/issues/18541) (branch/fork for secondary workspaces) and [#17939](https://github.com/QwenLM/qwen-code/issues/17939) (restart-recovery scope decisions) show sustained demand for more flexible session lifecycles.
- **Platform distribution** — [#11607](https://github.com/QwenLM/qwen-code/issues/11607) (Bun migration) and [#23329](https://github.com/QwenLM/qwen-code/issues/23329) (Bun AOT Stage 3: dogfooding soak, Windows decision, default installer promotion) indicate momentum toward Bun as a shipping runtime.
- **Local model ergonomics** — [#16526](https://github.com/QwenLM/qwen-code/issues/16526) asks for a global sub-agent limit that accounts for foreground launches, to avoid oversubscribing single-GPU local models.
- **Voice / ASR support** — [#10932](https://github.com/QwenLM/qwen-code/issues/10932) requests support for the `qwen-audio-3.0-asr-flash` Token Plan model family in voice dictation.

## 7. Developer Pain Points

- **CI flakiness is the #1 recurring theme.** Issues #20783, #20732, #22686, #23363, #23386, and #22177 all trace to the same root cause: nondeterministic tests (especially `scheduled-tasks-webhooks` and `process-env-guard`) generating "provisional" reports that self-dismiss. The high comment counts reflect community fatigue more than technical debate.
- **Daemon reliability under load.** [#17479](https://github.com/QwenLM/qwen-code/issues/17479) (SSE exhausting listener caps) and [#11272](https://github.com/QwenLM/qwen-code/issues/11272) (MCP stdio server dying on cancel) both describe daemons that become unreachable in production. Channel/interactive-card deployments are especially affected.
- **Loop / repetition detection gaps.** [#23330](https://github.com/QwenLM/qwen-code/issues/23330) shows the client will let a failing tool repeat indefinitely until the provider rejects the request — no local guardrail.
- **Workspace scoping bugs in multi-workspace setups.** [#23285](https://github.com/QwenLM/qwen-code/issues/23285) (extension index pinning dropped when a sibling workspace writes global state) and [#23284](https://github.com/QwenLM/qwen-code/issues/23284) (SkillManager missing project skills when started in a subdirectory) point to fragile assumptions about a single global `~/.qwen/` store.
- **Credential isolation debt.** [#19346](https://github.com/QwenLM/qwen-code/issues/19346) and [#20564](https://github.com/QwenLM/qwen-code/issues/20564) track an ongoing multi-batch effort to separate untrusted build jobs from signing/publication credentials — a security-hygiene priority that is not yet complete.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*