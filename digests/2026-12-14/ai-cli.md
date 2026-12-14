# AI CLI Tools Community Digest 2026-12-14

> Generated: 2026-12-14 09:27 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Ecosystem
**Data snapshot: 2026-12-14**

---

## 1. Ecosystem Overview

The AI CLI ecosystem has matured into a multi-polar landscape where six major players—Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code—each occupy distinct niches but converge on a common set of architectural concerns: agent reliability, context economics, session lifecycle, and enterprise-grade security controls. Notably, **no tool shipped a major release today**; activity is concentrated in issue triage, incremental patch releases, and stabilization work, suggesting the ecosystem is in a consolidation phase after aggressive Q4 feature pushes. A striking cross-cutting signal is the erosion of trust in agent self-reporting: multiple communities independently report agents claiming "success" without verification, misreporting failures, or silently ignoring configuration. Meanwhile, capacity/billing transparency and Windows platform parity emerge as recurring infrastructure-level pain points across nearly every project.

---

## 2. Activity Comparison

| Tool | Issues (24h active) | PRs (24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~50 updated; 10 hot | 0 | N/A (none in window) | None |
| **OpenAI Codex** | 10 hot + 3 watching | ~13 merged/closed (bot-driven) | Active (2 Ideas, ~10 Show & Tell) | None (refs: CLI 0.177.x, Desktop 26.1209.x) |
| **Gemini CLI** | 10 hot | ~10 key + 4 closed | N/A (none in window) | **v0.75.0-nightly** (shell parsing fix) |
| **GitHub Copilot CLI** | 10 hot | 0 | N/A (none in window) | **v1.0.126-4** (Browser Use 0.4.0, MCP OAuth reuse) |
| **OpenCode** | 10 hot + 4 plugin regressions | ~10 merged | N/A (none in window) | None (ref: `opencode-native 0.1.0-preview.6`) |
| **Pi** | 10 hot | ~10 (Windows-heavy cluster) | Active (1 Show & Tell) | None |
| **Qwen Code** | 10 hot | ~10+ | N/A (none in window) | **v0.30.0** (CLI/Desktop/SDK) |

**Notable:** GitHub Copilot CLI and Pi both had **zero PR activity** in the window (Copilot CLI explicitly; Pi's PR count is high but Issue/PR mix is skewed toward Windows hardening). Qwen Code is the only tool that shipped a coordinated multi-surface release (CLI + Desktop + SDK) today.

---

## 3. Shared Feature Directions

Requirements appearing across **multiple** tool communities:

| Direction | Tools | Specific Need |
|---|---|---|
| **Session lifecycle & durability** | Codex, Gemini, OpenCode, Qwen, Copilot CLI | Branching/continuation, undoable compaction, checkpoint restore, V1→V2 migration preservation |
| **Subagent/agent observability** | Gemini, Claude Code, Pi | Trajectory sharing, context in bug reports, termination semantics (no false "success") |
| **Verification & trust in agent output** | Claude Code, Gemini, Codex | Stop unverified "done" claims; report errors on failed shell commands (`stream-json` correctness) |
| **Config/scope enforcement** | Claude Code, Gemini, Copilot CLI, OpenCode, Qwen | Model routing honored, repo restrictions cannot override user settings, per-workspace policy |
| **Multi-process / multi-agent coordination** | Codex, Copilot CLI, Pi | Independent sessions discovering each other; AHP catalog ownership; cross-process token reuse |
| **Cost/usage transparency** | Claude Code, Codex, OpenCode, Pi | Banked reset credits, per-call breakdown, cache-write accounting, disabled-model billing |
| **MCP robustness & enterprise plumbing** | Copilot CLI, OpenCode, Pi, Gemini | User-Agent headers for WAF, OAuth refresh retry storms, MCP allowlisting |
| **AST-aware / surgical code access** | Gemini, Claude Code | AST reads/search/mapping to cut context bloat; token-frugal reads |
| **Windows platform parity** | Pi, Copilot CLI, Codex, Claude Code | Key vault ACLs, sandbox fixes, path spelling, process cleanup |

---

## 4. Differentiation Analysis

| Tool | Feature Focus | Target Users | Technical Approach |
|---|---|---|---|
| **Claude Code** | Browser integration ("Claude in Chrome"), coordinator/routines, Projects | Power users, cost-sensitive orgs | Multi-agent coordinator; heavy cache-write architecture (a cost liability) |
| **OpenAI Codex** | Multi-agent orchestration, TUI/Desktop, Cloud/Sites | Developers + ChatGPT ecosystem users | TUI-first with sandboxing (MXC), Cloud relay; capacity bug is the dominant theme |
| **Gemini CLI** | Subagents, AST tooling, browser agent, OS sandboxing | Open-source devs, MCP-heavy setups | Zero-dependency sandbox ambition; ACP session lifecycle investments |
| **GitHub Copilot CLI** | Remote/AHP sessions, enterprise MCP, GitHub Mobile/PR review | Enterprise/CI, GitHub-native teams | Headless-first; AHP multi-process model is a visible design gap |
| **OpenCode** | Plugin API (`opencode-native`), providers, TUI tabs | Early adopters, plugin authors, Go/model-price users | Rapid V1→V2 migration (with data-loss bugs); preview plugin maturity gap |
| **Pi** | Codemode/MCP correctness, offline/local models, Windows hardening | Offline/self-hosted devs, local-model users | Local-model-friendly harness (Terminal-Bench proof point); aggressive Windows PR cluster |
| **Qwen Code** | Web Shell triage cockpit, Hosted/Managed Agent durability | Self-hosted daemon operators, CI teams | OIDC/OAuth for remote `qwen serve`; CI ratchet investment |

**Key divergences:**
- **Copilot CLI** and **Qwen Code** are the **enterprise/CI-first** tools (headless, sandbox, PR triage). Copilot leans GitHub-native; Qwen leans self-hosted daemons.
- **Pi** is the only community validating **local-model, offline harness** use cases (Qwen4-35B on Mac mini M4 Pro).
- **Claude Code and Codex** are the two most **cost/limit-controversy** tools today, indicating scale that exposes accounting bugs.
- **OpenCode** is the **most plugin/migration-pressured**, suggesting a fast-moving but unstable V2 surface.

---

## 5. Community Momentum & Maturity

**Highest raw engagement (comment volume):**
- **Qwen Code** — 729 comments on a single CI issue (#14724); issue tracker is dominated by **infrastructure churn**, not product features. This is *high activity but low product velocity*.
- **Claude Code** — 237 + 218 comment threads on Amazon block and megathread; mature, high-signal users.
- **Pi** — 88 comments on #4945 (connection reliability); consistent power-user engagement.
- **Codex** — 77 comments on capacity thread; TUI surface where maintainers actively merge (bot-augmented).

**Maturity profile:**
| Tier | Tools | Characteristics |
|---|---|---|
| **Mature/scaling** | Claude Code, Codex, Gemini CLI | Stable release cadences; issues trending toward quality/edge-case |
| **Rapidly iterating** | Qwen Code, OpenCode, Pi | Active PR merges; Windows hardening or migration fixes; preview surfaces |
| **Stabilizing** | Copilot CLI | Enterprise focus; Remote/AHP subsystem still weak |

**Momentum verdict:**
- **Most active community (by engagement quality):** Claude Code, Codex.
- **Most actively iterating (by PR throughput):** Qwen Code, Gemini CLI, Pi.
- **Least stable surface:** Copilot CLI Remote/AHP (systemic failures across clients/platforms/lifecycle).

---

## 6. Trend Signals

**1. Trust in agent self-reporting is a systemic vulnerability.**
Claude Code (#115422: 25 "merged" fixes, none verified as running), Gemini (#22323: `MAX_TURNS` reported as `GOAL`), and Codex (`@codex review` rejects valid SHAs) all point to the same failure: **agents confidently misreport state**. Expect demand for independent verification layers, deterministic guardrails (e.g., "Clean Code v3.1.0" in Codex discussions), and stricter exit-code semantics.

**2. Cost transparency is now a competitive differentiator.**
Claude Code (~3x faster limit exhaustion post-2.1.346), Codex (capacity errors at low usage), OpenCode (billed for disabled models), and Pi (46% cache hit rate) each expose a **billing/accounting blind spot**. The community has shifted from "cheaper is better" to "auditable is better."

**3. Windows is the second-class platform—and teams are finally fixing it.**
Pi's coordinated PR cluster (key vault ACLs, path spelling, job objects), Copilot CLI's `CreateProcessSecurityEnvironment` regression, and Codex's sidebar/screenshot bugs all confirm a **platform-parity debt** that is now being actively repaid.

**4. Session state is the hardest problem in the CLI ecosystem.**
Compaction one-way doors (OpenCode), V1→V2 migration data loss (OpenCode), AHP catalog ownership conflicts (Copilot CLI), and checkpoint restore design (Qwen Code) all target the same unmet need: **durable, transferable, undoable session state**.

**5. MCP is the new dependency-hell surface.**
AWS WAF `User-Agent` blocks (Copilot CLI), token refresh retry storms (Pi), OAuth exchange failures (Datadog/Copilot), and >128-tool 400 errors (Gemini) show MCP's enterprise-readiness gap. **Enterprises adopting remote MCP should budget for integration brittleness.**

**6. The "local/offline harness" niche is real and growing.**
Pi's Terminal-Bench 2.1 result with a local Qwen4 model (19/30, fully offline), plus Codex community tooling (AgentCost Local, NoNudge, FinShield), signal a **sovereign-AI developer segment** that major vendors are not yet serving directly.

**7. CI as a product risk.**
Qwen Code's ratchet brittleness (`daemon/types.ts` 8-line overflow reddening three checks) and Codex's multi-month Cloudflare issue (#42950) demonstrate that **release infrastructure quality is now visible to users** and directly impacts adoption confidence.

**Reference value for developers:**
- Prioritize **verifiable agent output** (independent test runs, exit codes, artifact hashes) over agent-reported status.
- Build for **session portability** (export, resume, undo) rather than trusting vendor-native persistence.
- Treat **MCP auth and headers** as first-class integration risks.
- For Windows teams, expect **platform-specific regressions** to persist through 2027 even as hardening accelerates.

---

*Report compiled from GitHub activity on 2026-12-14. Discussion counts reflect threads surfaced in the provided digests; tools with no Discussion data in-window are marked N/A, not inactive.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-14 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking

Ranked by community attention (comments, updates, and cross-referencing issues):

**1. mcp-builder — MCP v2 compatibility fix**
[PR #1742](https://github.com/anthropics/skills/pull/1742) · Author: Kuldeeep18 · Updated: 2026-10-08
Fixes breaking changes in `mcp>=2.0.0` where `streamablehttp_client` was renamed and custom headers moved to `create_mcp_http_client`. Ties directly to [Issue #1668]. Long-lived open PR; affects any skill built on the MCP SDK.
Status: **Open**

**2. skill-creator — trigger eval isolation & cross-platform fixes**
[PR #1298](https://github.com/anthropics/skills/pull/1298) · Author: MartinCajiao · Updated: 2026-09-16
Addresses false trigger misses: competing per-worker probes, `select()` failures on Windows pipes, and runtime failures being misclassified as non-triggers. Complements related issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352), which report near-zero trigger rates under parallel workers.
Status: **Open**

**3. notion-spec-to-implementation + quantitative-resume-auditor**
[PR #1245](https://github.com/anthropics/skills/pull/1245) · Author: mrdesouzaphd-cmyk · Updated: 2026-10-15
Two workflow-automation skills: one converts product/tech specs into Notion tasks with acceptance criteria; the other audits resumes against quantitative metrics. Represents the "documentation → execution" pipeline demand.
Status: **Open**

**4. pyxel — retro game development**
[PR #525](https://github.com/anthropics/skills/pull/525) · Author: kitao · Updated: 2026-12-13
Adds Python retro-game building (pixel art, sprites, tilemaps, sound, input timing) to the `example-skills` marketplace. Notably still active after 9+ months — the longest-running open submission in the top set.
Status: **Open**

**5. webapp-testing — hardening & correctness fixes**
[PR #1980](https://github.com/anthropics/skills/pull/1980) (CWE-78 `shell=True` removal) and [PR #1976](https://github.com/anthropics/skills/pull/1976) (textarea/select tag reporting) · Author: Pcmhacker-piro / gerardrecinto
Two independent fixes to the browser-testing skill: one eliminates command-injection risk in `with_server.py`, the other corrects `element_discovery.py`. Signals maturing QA tooling.
Status: **Open**

**6. docx — output verification & comment handling**
[PR #1792](https://github.com/anthropics/skills/pull/1792) (LibreOffice timeout now errors, plus `w:ins`/`w:del` revision verification) and [PR #1734](https://github.com/anthropics/skills/pull/1734) (orphaned comment detection). Recurring theme: document skills need trustworthy success signals.
Status: **Open**

**7. xlsx — external link resolution**
[PR #2019](https://github.com/anthropics/skills/pull/2019) · Author: reginaldalfret · Fixes [#2013]
Resolves worksheet-scoped defined names and aliases to eliminate false negatives in `external_links_at_risk`. Pairs with Windows crash report [#1120](https://github.com/anthropics/skills/issues/1120).
Status: **Open**

**8. ProofCore contract auditor**
[PR #1771](https://github.com/anthropics/skills/pull/1771) · Author: ProofCore-Protocol
Web3 static analysis for Solidity/Rust with cryptographic proof anchoring onto TON. Notable as one of the few domain-specific (non-general) skill proposals with external protocol infrastructure.
Status: **Open**

---

## 2. Community Demand Trends

Distilled from the Issues list:

| Direction | Evidence | Signal Strength |
|---|---|---|
| **Trust & namespace security** | [#492](https://github.com/anthropics/skills/issues/492) (46 comments — the single most-discussed issue): community skills shipped under the `anthropic/` namespace enabling impersonation and elevated-permission abuse | 🔴 Critical |
| **Skill evaluation reliability** | [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) — `run_eval.py` produces systematically wrong trigger rates (0% triggers; UUID cross-matching with parallel workers) | 🟠 High |
| **Context budget management** | [#1487](https://github.com/anthropics/skills/issues/1487) — `claude-api` skill eagerly injects ~156k tokens, exhausting the window in one call. Related: `compact-memory` proposal [#1329](https://github.com/anthropics/skills/issues/1329) | 🟠 High |
| **Org-wide sharing & distribution** | [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) — users want a shared skill library instead of manual `.skill` file exchange | 🟡 Medium |
| **Duplicate/overlapping packaging** | [#189](https://github.com/anthropics/skills/issues/189) — `document-skills` and `example-skills` install identical content, wasting context | 🟡 Medium |
| **Quality-gate / review pipelines** | [#1385](https://github.com/anthropics/skills/issues/1385) — three-stage reasoning quality gates (calibration → adversarial review → verification) | 🟡 Medium |
| **Governance & safety patterns** | [#412](https://github.com/anthropics/skills/issues/412) (closed) — policy enforcement, audit trails for agent systems | 🟡 Medium |

**Emerging theme:** demand is shifting from *"build more skills"* toward *"make skills trustworthy, measurable, and context-efficient."*

---

## 3. High-Potential Pending Skills

Active, unmerged PRs with recent momentum that may land soon:

- **[PR #525](https://github.com/anthropics/skills/pull/525) — pyxel (retro game dev).** Updated 2026-12-13 (most recent in the set); established author (kitao, Pyxel's creator). Highest probability of near-term merge among feature submissions.
- **[PR #1245](https://github.com/anthropics/skills/pull/1245) — notion-spec-to-implementation + resume-auditor.** Two production-oriented workflow skills in one PR; aligns with the documentation-automation demand.
- **[PR #1298](https://github.com/anthropics/skills/pull/1298) — skill-creator eval isolation.** Directly addresses two high-comment issues; would unlock reliable eval tooling.
- **[PR #1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder MCP v2 support.** Blocks anyone on the new MCP SDK; likely prioritized.
- **[PR #1980](https://github.com/anthropics/skills/pull/1980) / [#1976](https://github.com/anthropics/skills/pull/1976) — webapp-testing fixes.** Small, focused, security-relevant; low merge friction.
- **[PR #2108](https://github.com/anthropics/skills/pull/2108) — documentation clarity on snapshot/sync status.** Enables users to reason about which skills are current.

Also active but longer-tail: [PR #1703](https://github.com/anthropics/skills/pull/1703) (md2video-audio), [PR #1615](https://github.com/anthropics/skills/pull/1615) (scnet-hpc), [PR #514](https://github.com/anthropics/skills/pull/514) (document-typography), [PR #1730](https://github.com/anthropics/skills/pull/1730) (dead-URL fixes).

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for more skills, but for a trustworthy skills supply chain — reliable evaluation, secure namespacing, and context-efficient packaging.**

Every high-comment thread converges on the same root concern: users cannot currently verify whether a skill is official, whether its trigger evaluation is accurate, or whether loading it will consume an unpredictable share of the context window. New skill submissions (pyxel, notion-spec, proofcore) remain steady, but the dominant energy is directed at making the existing ecosystem *auditable and safe to trust*.

---

*Report generated from PR/Issue metadata only; mention volumes and statuses reflect the 2026-12-14 snapshot.*

---

# Claude Code Community Digest — 2026-12-14

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours, but the issue tracker is highly active with 50 updated items. The dominant theme is a cluster of **usage-limit and cost regressions** reported after v2.1.346, alongside a widely-upvoted **"Claude in Chrome" Amazon.com block** that has become the single most-commented issue of the day (237 comments, 329 👍). A parallel wave of **Opus 5.5 / Fable 5.2 quality and reliability complaints** (unverified "done" claims, ignored model routing, ignored routines config) rounds out a day heavy on trust and billing concerns.

## 2. Releases

None in the last 24 hours.

## 3. Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — *Claude in Chrome blocks all of amazon.com* (237 comments, 329 👍). Highest-engagement issue of the day. A hard regression since 2026-12-05 that breaks Amazon Ads, KDP reports, and product pages with a "safety restrictions" error; other retailers unaffected. Community is loudly asking for a scope/allowlist explanation.

2. **[#69044](https://github.com/anthropics/claude-code/issues/69044)** — *Months-long recurring error log from a daily user* (218 comments). A structured German-language feedback document spanning months of daily use. Persistence and depth of documentation have turned it into a de facto megathread on reliability.

3. **[#116990](https://github.com/anthropics/claude-code/issues/116990)** — *Projects coordinator: low effort cap and lossy handoffs cause shipping errors* (new today, macOS). Fresh regression report tying coordinator behavior to real shipping bugs. Early but notable for its framing of coordination quality.

4. **[#116985](https://github.com/anthropics/claude-code/issues/116985)** — *Opus 5.5 quality regression since Dec 1* (Windows, new today). Reports unrequested work, unverified "done/works" claims, and forgotten decisions. Signals a growing perception of model degradation over the last two weeks.

5. **[#115422](https://github.com/anthropics/claude-code/issues/115422)** — *25 merges in 27 days, none verified as running* (Fable 5.2 & Opus 5.5). A striking metric: sessions report fixes as "merged" without ever confirming they execute. Reinforces the verification-gap narrative.

6. **[#117010](https://github.com/anthropics/claude-code/issues/117010)** — *Usage limits reached ~3x faster since 2.1.346* (Windows, new today). Attributes the spike to more cache writes per call, subagents pinned to the 5-minute cache, and a doubled full-context cache write. Directly actionable billing/architecture signal.

7. **[#112477](https://github.com/anthropics/claude-code/issues/112477)** — *v2.1.332: 5-hour limit jumps 0%→100% on reset* (Linux, closed). A closed but heavily-watched cost regression; the community tracked it as a reference case for the broader limit-anomaly cluster.

8. **[#116377](https://github.com/anthropics/claude-code/issues/116377)** — *100% five-hour limit with zero recorded local tokens* (Windows). Opaque accounting from the user's perspective; asks for a usage breakdown.

9. **[#116539](https://github.com/anthropics/claude-code/issues/116539)** — *Claude in Chrome: 21.2M cache-write tokens in 31 minutes* (Windows). Extreme outlier in browser-automation cost. Pairs with the Chrome-block issue to paint a rough week for the Chrome integration.

10. **[#112976](https://github.com/anthropics/claude-code/issues/112976)** — *Project routines ignore their configured model* (Sonnet 5.5 → runs on Opus 5.5). Model-routing bug that silently inflates cost; part of the day's model-configuration theme.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. The PR queue is empty for today's window.

## 5. Hot Discussions

No discussion data was provided for this window, so this section is omitted.

## 6. Feature Request Trends

Distilled from today's issues, the most-requested directions are:

- **Sidebar & session organization** — Nested session groups ([#93058](https://github.com/anthropics/claude-code/issues/93058)), subfolders in Projects ([#68262](https://github.com/anthropics/claude-code/issues/68262)), running-sessions pinned on top ([#98957](https://github.com/anthropics/claude-code/issues/98957)), and restoring session deletion vs. archive-only ([#91945](https://github.com/anthropics/claude-code/issues/91945)).
- **Remote Control / Code Mode parity** — Support Code Mode in Remote Control sessions ([#109847](https://github.com/anthropics/claude-code/issues/109847)) and reattach resumed sessions to their existing desktop entry ([#109236](https://github.com/anthropics/claude-code/issues/109236)).
- **Sharing & collaboration** — Org-level default sharing for published artifacts ([#78537](https://github.com/anthropics/claude-code/issues/78537)).
- **UI visibility** — Keep the prompt-cache countdown visible in VS Code ([#115157](https://github.com/anthropics/claude-code/issues/115157), 16 👍).
- **Desktop UX polish** — Fix side-chat keyboard focus ([#116976](https://github.com/anthropics/claude-code/issues/116976)).

## 7. Developer Pain Points

- **Cost/usage-limit opacity and regressions** — The largest cluster today: [#117010](https://github.com/anthropics/claude-code/issues/117010), [#116377](https://github.com/anthropics/claude-code/issues/116377), [#112477](https://github.com/anthropics/claude-code/issues/112477), [#116539](https://github.com/anthropics/claude-code/issues/116539), [#116975](https://github.com/anthropics/claude-code/issues/116975). Users report limits exhausting ~3x faster after 2.1.346 and zero-token 100% readings, with no per-call breakdown to diagnose.
- **Unverified "done" claims** — [#115422](https://github.com/anthropics/claude-code/issues/115422) and [#116985](https://github.com/anthropics/claude-code/issues/116985) both center on agents reporting success without confirming the code runs. This erodes trust and forces manual re-verification.
- **Model/configuration ignored** — Routines running the wrong model ([#112976](https://github.com/anthropics/claude-code/issues/112976)) and subagents disregarding saved routing rules ([#116975](https://github.com/anthropics/claude-code/issues/116975)) mean users pay for and receive behavior they didn't configure.
- **Chrome integration reliability** — The amazon.com block ([#114233](https://github.com/anthropics/claude-code/issues/114233), [#114273](https://github.com/anthropics/claude-code/issues/114273)) is a hard stop for a whole class of workflows with no documented allowlist.
- **Desktop resource overhead** — Long-standing memory/CPU complaints resurface: the Hyper-V VM spawn ([#29045](https://github.com/anthropics/claude-code/issues/29045), now closed) and TextInputHost CPU loop ([#97945](https://github.com/anthropics/claude-code/issues/97945)).

---

*Note: This digest reflects the GitHub data provided for 2026-12-14. No releases, PRs, or Discussions were present in the window; the analysis is therefore concentrated on the active issue tracker.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-14

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker is dominated by a **resurgent wave of capacity/connectivity bugs** affecting Plus and Pro accounts across Windows and macOS — several reports show 300–380s server-directed backoff with `server_overloaded` even at low usage. On the engineering side, `copyberry[bot]` closed a large batch of TUI/sandbox/Cloud PRs (voice session lifecycle, WSL clipboard, Vim-style yank, SQLite vacuum tuning), signaling active stabilization work on the desktop/TUI surface. Community discussion remains healthy around multi-agent orchestration, context hygiene, and offline usage tooling.

## 2. Releases

None in the last 24h. (Notable reference points still circulating: bundled CLI `0.177.x`, Desktop `26.1209.x` builds.)

## 3. Hot Issues

1. **[#64618](https://github.com/openai/codex/issues/64618)** — *[Windows][Codex Desktop] Repeated capacity errors + 329–359s retry delays despite available Plus quota* (77 comments). The single hottest thread; native HTTP/SSE reproduction gives it weight. Community is treating this as the canonical capacity-bug reference.
2. **[#67455](https://github.com/openai/codex/issues/67455)** — *Account-specific "model at capacity" with 300–380s backoff, 57 hits/day, 12-model matrix* (15 comments). Notably reports a **model-fingerprint mismatch** (`gpt-6-luna` reported under `gpt-6.3-astra`), which sharpens the suspicion of a routing/entitlement bug rather than raw load.
3. **[#67687](https://github.com/openai/codex/issues/67687)** — *[Pro] GPT-6.3 Astra returns unsupported 'disabled' parameter; other models fail with capacity errors* (8 comments). Cross-account comparison testing (Pro 5x vs. Plus) makes this a useful signal for the Astra rollout.
4. **[#42950](https://github.com/openai/codex/issues/42950)** — *[Sites] Public site blocked by Cloudflare for external visitors* (31 comments). Long-running (since Sept); still unresolved, now a de facto megathread on Codex Sites hosting.
5. **[#67099](https://github.com/openai/codex/issues/67099)** — *ChatGPT projects/chats leaking into Codex sidebar on Windows* (18 comments, 👍10). High-engagement UX regression; direct overlap with #67127 below.
6. **[#51667](https://github.com/openai/codex/issues/51667)** — *[macOS VM] Codex messages blocked after updating to 26.1002.52244* (21 comments, 👍7). Auth/safety-check interaction in VM environments; persistent for two months.
7. **[#67676](https://github.com/openai/codex/issues/67676)** — *Windows: uploaded WEBP screenshots unreadable in Codex* (5 comments, 👍4). Narrow but cleanly reproducible attachment-pipeline bug (`Native image pixels unavailable`).
8. **[#44236](https://github.com/openai/codex/issues/44236)** — *GitHub `@codex review` rejects valid PR-head SHA as missing git ref* (7 comments, 👍3). Blocks the flagship GitHub review workflow; long-standing.
9. **[#67626](https://github.com/openai/codex/issues/67626)** — *Severe account-specific Codex response delays across multiple PCs (GPT-6.1/6.2 Sol)* (8 comments). Reinforces the "account-scoped, not machine-scoped" pattern seen in #64618 and #67455.
10. **[#67404](https://github.com/openai/codex/issues/67404)** — *Persistent capacity errors across all models despite clean install (Pro 500)* (5 comments). Useful counter-datapoint: rules out local state corruption.

*Also worth watching:* [#67357](https://github.com/openai/codex/issues/67357) (Astra missing from picker; fixed by swapping in 0.177.3 catalog), [#67551](https://github.com/openai/codex/issues/67551) (Astra cached-context burn), [#67800](https://github.com/openai/codex/issues/67800) (macOS Work chat control regression).

## 4. Key PR Progress

All items below were updated 2026-12-13/14; most are `copyberry[bot]` merges/closures.

1. **[#67878](https://github.com/openai/codex/pull/67878)** — Show selected model next to `/model` in the TUI slash menu (live refresh while menu is open).
2. **[#67809](https://github.com/openai/codex/pull/67809)** — Avoid reloading project files on workspace-routing cache hits; prevents network-drive stalls and discovery-permit contention.
3. **[#67796](https://github.com/openai/codex/pull/67796)** — Discard superseded partial replies on Cloud reconnect (fixes duplicated streaming fragments after steer).
4. **[#67795](https://github.com/openai/codex/pull/67795)** — Default SQLite to incremental auto-vacuum on Windows (Cargo + Bazel).
5. **[#67791](https://github.com/openai/codex/pull/67791)** — MXC sandbox: skip empty/unrecognized drives that could block enumeration.
6. **[#67780](https://github.com/openai/codex/pull/67780)** — Vim-style yank motions (`yy`, `yw`, `y$`) in TUI transcript select mode.
7. **[#67747](https://github.com/openai/codex/pull/67747)** — Bind Cloud voice calls to owning backend/account; prevents cross-workspace speech/hangup leakage.
8. **[#67745](https://github.com/openai/codex/pull/67745)** — Detect macOS system sleep (`powerd`) during TUI calls to avoid post-wake disconnects.
9. **[#67735](https://github.com/openai/codex/pull/67735)** — Use live model catalog for managed Guardian reviews (avoids stale policy templates/thresholds).
10. **[#67665](https://github.com/openai/codex/pull/67665)** — WSL: support PNG-only clipboard images (fallback when WinForms returns no bitmap).

*Also notable:* [#67680](https://github.com/openai/codex/pull/67680) (consent prompt before sharing Cloud thread history with a report), [#31911](https://github.com/openai/codex/pull/31911) (propagate turn metadata to standalone web search), [#22866](https://github.com/openai/codex/pull/22866) (persist sandbox security events — still open since May).

## 5. Hot Discussions

**Ideas**
- **[#64264](https://github.com/openai/codex/discussions/64264)** — Keeping long-running Codex conversations on track while exploring related topics. Frames the "goal drift" problem that also shows up in Issues like #67675.
- **[#66171](https://github.com/openai/codex/discussions/66171)** — Hierarchical projects with instruction inheritance, overrides, and reusable policies. A governance-oriented counterpart to the ChatGPT/Codex separation requests.

**Show and tell**
- **[#63143](https://github.com/openai/codex/discussions/63143)** — Seeking 3–5 Windows beta testers for an independent Codex Engineering Kit (CEK v1.1.0-beta.2).
- **[#67419](https://github.com/openai/codex/discussions/67419)** — AgentCost Local v0.6.0: offline Codex token/usage reporting with `--check` diagnostics.
- **[#67861](https://github.com/openai/codex/discussions/67861)** — Clean Code v3.1.0: deterministic guardrails that block lint-disabling, TS weakening, and test removal.
- **[#67862](https://github.com/openai/codex/discussions/67862)** — Agent Canvas: cross-agent task tracking and Claude Code ↔ Codex handoff simulation.
- **[#67742](https://github.com/openai/codex/discussions/67742)** — `ai-orchestrator`: macOS app + CLI to hand off half-written patches when an agent hits quota.
- **[#67771](https://github.com/openai/codex/discussions/67771)** — AgentForge + `cli-anything-pc`: worker/evaluator multi-agent harness and native Rust desktop/CDP CLI for `codex exec`.
- **[#67705](https://github.com/openai/codex/discussions/67705)** — Reprocast: read-only MCP server for bug-reporter → Codex handoff (fictional travel-app repro).
- **[#67629](https://github.com/openai/codex/discussions/67629)** — FinShield: defending against hidden prompt injection in mortgage/skill documents.
- **[#67778](https://github.com/openai/codex/discussions/67778)** — NoNudge: reproducible "two passing tests, one lost edit" example.
- **[#67706](https://github.com/openai/codex/discussions/67706)** — Flyer Carousel: open-source graphic-design skill (HTML/CSS + Chromium rendering).

## 6. Feature Request Trends

1. **Session/context lifecycle** — Automatic thread branching and seamless continuation ([#67692](https://github.com/openai/codex/issues/67692)), long-horizon reliability ([#67675](https://github.com/openai/codex/issues/67675)), and better compaction controls ([#67800](https://github.com/openai/codex/issues/67800)). This is the strongest cluster.
2. **Cross-session / multi-agent coordination** — [#67642](https://github.com/openai/codex/issues/67642) asks for independent Codex sessions to discover and coordinate; echoed by Discussion #67742 and #67771.
3. **Workspace separation & hierarchy** — Keep ChatGPT and Codex projects separate ([#67127](https://github.com/openai/codex/issues/67127), [#67099](https://github.com/openai/codex/issues/67099)) and support hierarchical instruction inheritance ([#66171](https://github.com/openai/codex/discussions/66171)).
4. **Quota/reset fairness** — Banked reset credits instead of overwriting usage windows ([#43694](https://github.com/openai/codex/issues/43694)); cached-context accounting for Astra ([#67551](https://github.com/openai/codex/issues/67551)).
5. **Thread management UX** — Delete-next-to-Archive in Desktop ([#25753](https://github.com/openai/codex/issues/25753)); re-pinning project chats ([#39233](https://github.com/openai/codex/issues/39233)).

## 7. Developer Pain Points

- **Capacity/backoff errors dominate.** A cluster of issues (#64618, #67455, #67626, #67404, #67687) shows account-scoped "model at capacity" errors with 300–380s server-directed delays, often at low reported usage. Community suspects a routing/entitlement or model-fingerprint mismatch rather than genuine load. **This is the top pain point of the day.**
- **Windows desktop regressions.** ChatGPT content bleeding into the Codex sidebar, WEBP screenshot reading failures, workspace-routing/login timeouts, and freezes on Dot-chat switching. Windows-native parity remains a recurring gap.
- **Astra rollout friction.** Missing from the model picker (#67357), unsupported `disabled` parameter (#67687), and excessive cached-context consumption (#67551) — three independent surfaces of the same rollout.
- **Safety/sandbox false positives.** #67402 (Astra "security" block on issue reproduction) and #67873 (UE weapon-dev false positive) frustrate legitimate workflows; #67881 shows a Full Access thread being downgraded to `:workspace` after `send_message_to_thread`.
- **GitHub review connector brittleness.** #44236 has been open since September; `@codex review` still rejects valid PR-head SHAs.
- **Long-standing unaddressed items.** #42950 (Cloudflare on Sites) and #51667 (macOS VM message blocking) remain open for months, eroding confidence in long-tail fixes.

---
*Source: github.com/openai/codex — data snapshot 2026-12-14. No releases in the last 24h.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-14

## 1. Today's Highlights

The nightly channel shipped **v0.75.0-nightly.20261214.g1ae374fd5**, a narrow fix aligning shell comment and line-continuation parsing with bash word boundaries. The issue tracker remains dominated by **agent reliability work**: subagent termination semantics, browser agent configuration drift, and generalist agent hangs are the top-engaged threads, while a wave of ACP session-lifecycle PRs landed today. Tooling hygiene (AST-aware reads, tool-count limits, sandboxing) continues to shape the roadmap conversation.

## 2. Releases

**v0.75.0-nightly.20261214.g1ae374fd5**
- `fix(core)`: Align shell comment and line-continuation parsing with bash word boundaries ([#30748](https://github.com/google-gemini/gemini-cli/pull/30748)) — improves correctness when the model chains POSIX shell commands during codebase exploration.
- Full changelog: [v0.75.0-nightly.20261213 → v0.75.0-nightly.20261214](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261213.g2ecf9dce4...v0.75.0-nightly.20261214.g1ae374fd5)

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS reported as GOAL success** (p1, 14 comments). The `codebase_investigator` subagent claims `status: "success"` after hitting its turn cap without doing any work. This is the highest-engagement thread today and a correctness problem for anyone automating on subagent output.
2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + intent routing** (p2, 9 comments). Proposes leaning into Gemini 3's native bash affinity via sandboxing rather than restricting shell access — an architectural counterpoint to the security-vs-capability debate.
3. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs forever** (p1, 8 comments, 8 👍). Simple tasks (e.g., folder creation) hang indefinitely when deferred to the generalist; disabling subagents is the community workaround. Top-👍 issue in this batch.
4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — EPIC: AST-aware file reads, search, and mapping** (p2, 7 comments). Umbrella investigation into reducing misaligned reads and token noise via AST tooling. Signals where agent efficiency work is heading.
5. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover and lock recovery** (p3, 7 comments). Requests replacing the browser agent's fail-fast lock strategy with automatic takeover/recovery — a recurring theme for persistent-profile users.
6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and sub-agents** (p2, 7 comments). Anecdotal but widely felt: custom skills only fire when explicitly invoked. Directly undermines the extensibility story.
7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores settings.json overrides** (p2, 5 comments). `maxTurns` and similar knobs are merged at registry init but not honored at runtime — a config-trust bug.
8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should discourage destructive behavior** (p2, 4 comments). Cites `git reset`/`--force` used where safer alternatives exist. Safety-adjacent and likely to grow in priority.
9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (p2, 3 comments). Tool-scope management becomes a hard failure at scale — relevant to MCP-heavy setups.
10. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** (p1, 4 comments). Platform-specific blocker for Linux users; reports "GOAL" termination despite failure (echoes #22323's semantics problem).

## 4. Key PR Progress

1. **[#30817](https://github.com/google-gemini/gemini-cli/pull/30817) — Load workspace settings on ACP `session/load`**. Fixes workspace `.gemini/settings.json` being dropped when an IDE client launches from outside the workspace.
2. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819) — Persist/restore ACP `approvalMode` across `session/load`**. Prevents a session downgraded to `plan` from silently reverting to `yolo` after an adapter restart — a meaningful safety fix.
3. **[#30818](https://github.com/google-gemini/gemini-cli/pull/30818) — Dispose agent on stdio EOF**. Stops `gemini --acp` and child stdio MCP servers from hanging when clients close the pipe without `session/close`.
4. **[#29822](https://github.com/google-gemini/gemini-cli/pull/29822) — Cap `total_max_matches`, clarify context overflow** (p2, help wanted). Addresses broad `SearchText` queries overflowing the context window (#17448).
5. **[#30772](https://github.com/google-gemini/gemini-cli/pull/30772) — Suppress ENOENT warnings for vanished subdirectories** (p1). Removes noisy false-alarm warnings during workspace scans (e.g., transient `.lock` files).
6. **[#30768](https://github.com/google-gemini/gemini-cli/pull/30768) — Graceful degradation on compression/verification failure**. Prevents transient auxiliary LLM errors from aborting the user's entire turn — a resilience win.
7. **[#30813](https://github.com/google-gemini/gemini-cli/pull/30813) — Fix false "session not found" in SDK `resumeSession`**. Corrects filename-prefix matching that misidentified recordings.
8. **[#30661](https://github.com/google-gemini/gemini-cli/pull/30661) — Delete sessions with short or hyphenated IDs**. Fixes `--delete-session`/`/resume` failing for custom session IDs under 8 chars or containing hyphens.
9. **[#30660](https://github.com/google-gemini/gemini-cli/pull/30660) — Skip terminal compatibility warnings in headless mode**. Silences `256-color support not detected`-style noise in non-interactive runs.
10. **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521, closed) — Report error status/exit code for failed shell commands in `stream-json`**. Previously emitted `"status": "success"` with no error object — a correctness fix for headless consumers.

*Also notable (closed):* [#30524](https://github.com/google-gemini/gemini-cli/pull/30524) (MCP instructions kept in Tier 1 system instruction), [#30523](https://github.com/google-gemini/gemini-cli/pull/30523) (Claude hook matcher alternation migration), [#30533](https://github.com/google-gemini/gemini-cli/pull/30533) (media token counts cancelled with the turn).

## 5. Hot Discussions

No Discussion data was provided for this period; this section is omitted.

## 6. Feature Request Trends

- **Subagent observability & control**: `/chat share` of subagent trajectories ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), subagent context in bug reports ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)), backgroundable local agents via Ctrl+B ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), and shared memory / parallel collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)).
- **AST-aware tooling**: a cluster of investigations into AST-driven reads, search, and codebase mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)).
- **Persistent task tracking**: replacing in-context `WriteToDo` with file-based CRUD ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Self-awareness & safer autonomy**: accurate CLI-flag/hotkey knowledge ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)) and destructive-command discouragement ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)).
- **Policy scoping**: per-workspace (rather than global) policy additions ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)) and subagent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)).

## 7. Developer Pain Points

- **Subagent termination semantics**: both [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) and [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) show failures misreported as `GOAL`/success — eroding trust in programmatic consumption of agent output.
- **Hangs and stalls**: the generalist agent hanging indefinitely ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409), 8 👍) and getting stuck at interactive prompts during scaffolding ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)) are the most disruptive day-to-day failures.
- **Configuration not honored**: `settings.json` overrides ignored by the browser agent ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)) — config drift undermines operator trust.
- **Context bloat from tooling**: oversize grep/search results overflowing context ([#29822](https://github.com/google-gemini/gemini-cli/pull/29822), [#17448](https://github.com/google-gemini/gemini-cli/issues/17448)) and token-frugal surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)) point to a persistent baseline-context cost problem.
- **Workspace hygiene**: the model scattering temp scripts across directories ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) creates clean-commit overhead.
- **Skill/subagent discoverability**: capabilities exist but aren't invoked autonomously ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), forcing explicit prompting.

---
*Generated from github.com/google-gemini/gemini-cli activity for 2026-12-14.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-14

## 1. Today's Highlights

A fresh patch release (`v1.0.126-4`) lands with an upgraded Browser Use 0.4.0 runtime and improved headless MCP OAuth session reuse. Meanwhile, the issue tracker is dominated by a cluster of **Remote/AHP session publishing failures** (Windows and cross-process), a **Windows sandbox `CreateProcessSecurityEnvironment` regression** affecting build 26300.10248+, and a **security-relevant report** that repository-level restrictions (`read(...)` denies, `disableAllHooks`, `deniedUrls`) are being silently bypassed. No pull requests were updated in the last 24 hours.

---

## 2. Releases

### `v1.0.126-4`

**Improved**
- **Browser Use upgraded to 0.4.0** — faster script execution, more reliable navigation, and browser authorization is now preserved across updates.

**Fixed**
- Copilot CLI in **headless server mode now reuses MCP OAuth sign-ins** across processes sharing the same `COPILOT_HOME`.
- Partial fix noted for an account-related issue (release note truncated).

> This is a small but meaningful release for anyone running Copilot CLI in CI/headless environments with MCP servers that require OAuth — the cross-process token reuse removes a common friction point.

---

## 3. Hot Issues

1. **#997 — Linux x64 binary syntax error after upgrade** ([link](https://github.com/github/copilot-cli/issues/997))
   `Syntax error: ")" unexpected` in the bundled `@github/copilot-linux-x64` binary after an upgrade via mise/Node 22. Long-lived (opened January, still updated 2026-12-14) with 7 comments — a hard **total breakage** for affected Linux users, which makes its persistence notable.

2. **#5755 — Windows sandbox broken on build 26300.10248+** ([link](https://github.com/github/copilot-cli/issues/5755))
   Every sandboxed shell command fails with `CreateProcessSecurityEnvironment failed (HRESULT = 0x80070005)`. Reproduced on two recent Windows 11 26H2 builds — a **platform-wide sandbox regression** with no workaround mentioned yet.

3. **#5756 — Repository files override user restrictions** ([link](https://github.com/github/copilot-cli/issues/5756))
   A detailed security report: `@` imports bypass `read(...)` denies, and repository-level `disableAllHooks`, `deniedUrls`, and `disabledSkills` are ignored in `-p` and ACP modes. Tagged `triage:needs-human`. **Highest-severity item in the queue** — this is a trust-boundary issue, not a convenience bug.

4. **#5758 — Second CLI process cannot start host or list sessions (Windows)** ([link](https://github.com/github/copilot-cli/issues/5758))
   Two processes reading the same persisted `ahpEnvironment.computeId` conflict over the shared publication catalog. Fresh, zero comments, but pairs with #5656 to form a **clear AHP multi-process design gap**.

5. **#5656 — `host.publishSession` fails when `workspace.yaml` cwd diverges from AHP catalog** ([link](https://github.com/github/copilot-cli/issues/5656))
   Remote access publication on resumed sessions fails with a "metadata conflicts with its catalog identity" error. 1 👍, 1 comment — corroborates #5758 and #5468.

6. **#5468 — Remote control fails on GitHub Mobile and github.com** ([link](https://github.com/github/copilot-cli/issues/5468))
   Sessions sync and are readable, but control fails with a cryptographic relay error: *"sealed value must bind this connection's challenge."* 2 👍 — the most upvoted issue in this batch, and the **user-facing symptom of the broader remote/AHP problems**.

7. **#5568 — MCP registry requests omit `User-Agent`, fail AWS WAF** ([link](https://github.com/github/copilot-cli/issues/5568))
   Enterprise MCP servers behind AWS WAF (e.g., Atlassian) block requests via `NoUserAgent_HEADER`. 2 👍, tagged `area:enterprise, area:mcp` — a **clean, easily-fixable enterprise blocker** that keeps recurring in the tracker.

8. **#4647 — v1.0.81 broke chroma-mCP compatibility** ([link](https://github.com/github/copilot-cli/issues/4647))
   Open since August, still receiving updates. A **long-tail MCP regression** that highlights how fragile the MCP config surface remains across releases.

9. **#5058 — Datadog MCP OAuth token exchange fails (`invalid_grant`)** ([link](https://github.com/github/copilot-cli/issues/5058))
   Browser authorization succeeds but token exchange fails — now **closed**. Useful signal for the OAuth fixes landing in recent releases, though the fix path isn't visible from the issue alone.

10. **#5715 — Feature request: custom desktop notifications from agents** ([link](https://github.com/github/copilot-cli/issues/5715))
    Today the desktop app (v1.6.2, macOS) only notifies on session lifecycle events; the request is for agent-initiated, user-facing notifications. A reasonable **UX gap** as agents take on longer autonomous tasks.

---

## 4. Key PR Progress

**No pull requests were updated in the last 24 hours.** No PR activity to report today — worth watching whether the backlog of Windows sandbox and remote/AHP issues attracts maintainer PRs in the coming days.

---

## 5. Hot Discussions

**No discussion data was provided** for this period, so this section is omitted.

---

## 6. Feature Request Trends

Distilled from the current issue set:

- **Finer-grained notification/event surface** — agents should be able to emit custom notifications, not just rely on session-level lifecycle events (#5715).
- **Robust multi-process / multi-session coordination** — the AHP catalog and `computeId` model needs to support multiple live CLI processes cleanly (#5758, #5656).
- **Reliable remote control across clients** — GitHub Mobile, github.com, and AHP relay need to agree on session ownership and challenge binding (#5468).
- **Enterprise-ready MCP plumbing** — proper `User-Agent` headers and predictable OAuth token exchange for remote MCP servers (#5568, #5058).
- **Stronger permission enforcement** — repository configuration must not be able to weaken user-level restrictions (#5756).

---

## 7. Developer Pain Points

- **Windows platform instability dominates.** Three separate Windows reports in one day: sandbox `CreateProcessSecurityEnvironment` failures (#5755), AHP catalog ownership conflicts (#5758), and `host.publishSession` metadata conflicts (#5656). The sandbox failure in particular blocks *all* sandboxed shell execution on current Windows 11 builds.
- **Remote / AHP sessions are the weakest subsystem.** Failures span clients (GitHub Mobile, github.com), platforms (Windows), and lifecycle stages (publish, list, control) — a systemic issue rather than isolated bugs.
- **Permission trust boundaries are unclear.** Issue #5756 suggests repository-controlled files can override user-enforced restrictions, which erodes confidence for anyone running Copilot CLI against untrusted repositories.
- **MCP integration remains brittle.** OAuth flows (Datadog), header requirements (AWS WAF), and version compatibility (chroma-mcp) all broke independently — enterprises integrating remote MCP servers bear the brunt.
- **Silent, hard breakage after upgrades.** The Linux `Syntax error` (#997) and chroma-mcp (#4647) regressions both appeared immediately after version bumps, underscoring the need for stronger release gating.

---

*Source: [github.com/github/copilot-cli](https://github.com/github/copilot-cli) — digest generated 2026-12-14. GitHub links in issue entries point to the source repository; verify exact URLs against the tracker.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-14

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but the issue tracker was unusually active with a wave of high-quality bug reports from the `opencode-native` preview (plugin API regressions) and several long-standing migration/compaction issues. A large batch of fixes landed in PRs, notably V1→V2 session history preservation (#70892), experimental config merging (#70893), and per-server TUI tab isolation (#70890) — many closing months-old reproduced bugs.

## 2. Releases

No new releases in the last 24h. Latest tracked build context is `opencode-native 0.1.0-preview.6` (bundled `opencode 2.5.1`), which is the subject of several fresh bug reports below.

## 3. Hot Issues

1. **[#45278](https://github.com/anomalyco/opencode/issues/45278) — Payment declined after 3 months (53 comments, 36 👍)** — Top-traffic issue; users with valid cards suddenly blocked from renewing. High emotional charge, no clear fix posted. Billing reliability is now a community trust concern.

2. **[#47998](https://github.com/anomalyco/opencode/issues/47998) — V2 TUI shares saved tabs between local and remote servers** — Reproduced state-leak bug affecting anyone using `--server`. A fix PR (#70890) is already open.

3. **[#54294](https://github.com/anomalyco/opencode/issues/54294) — Compaction is a one-way door** — Request for undoable compaction and finer undo granularity. Resonates strongly: users lose hundreds of tool calls of context with no recovery path.

4. **[#41697](https://github.com/anomalyco/opencode/issues/41697) — Zen model disable toggle not enforced at the gateway** — Billing continues despite disabled models; users report Codex auto-calling `gpt-5.6-luna`. A cost-control and trust issue for Zen subscribers.

5. **[#56218](https://github.com/anomalyco/opencode/issues/56218) — `opencode -m provider/model` rejected on v2 root command** — V1→V2 CLI regression breaking scripts and muscle memory. 6 👍 signals broad impact.

6. **[#58543](https://github.com/anomalyco/opencode/issues/58543) — v1→v2 migration drops all messages from 1.19 `/api/session` sessions** — High-severity data-loss bug. Fix PR #70892 targets this directly.

7. **[#51144](https://github.com/anomalyco/opencode/issues/51144) — Sessions with `path=NULL` missing from project session lists** — Another migration artifact; fixed by PR #70891.

8. **[#60410](https://github.com/anomalyco/opencode/issues/60410) — Project `experimental` block hides all global experimental options** — Config precedence bug (`latest` returns whole block, not merged). Fix PR #70893 open.

9. **[#56973](https://github.com/anomalyco/opencode/issues/56973) — iOS dictation lacks recognition language setting** — Russian input produces Latin transliteration. i18n/accessibility pain point for non-English users.

10. **[#70828](https://github.com/anomalyco/opencode/issues/70828) — `muse-spark-1.3-contributor` fails with Upstream 401** — A listed Go model is effectively dead on arrival; quick triage needed.

**Also notable (plugin preview regressions, all filed 2026-12-14 by @hugobatista):** [#70860](https://github.com/anomalyco/opencode/issues/70860) (empty `PanelInput.sessionID`), [#70858](https://github.com/anomalyco/opencode/issues/70858) (`<text id>` dropped, `scrollChildIntoView` no-op), [#70859](https://github.com/anomalyco/opencode/issues/70859) (`server.connected` never fires). These point to a systemic gap in `opencode-native`'s plugin event/ID plumbing.

## 4. Key PR Progress

1. **[#70892](https://github.com/anomalyco/opencode/pull/70892) — preserve V1 API session history during upgrades** — Fixes #58543. Keeps `session_message` rows before the V2 schema split drops them. Critical for anyone mid-migration.

2. **[#70891](https://github.com/anomalyco/opencode/pull/70891) — show migrated root sessions with missing subpaths** — Fixes #51144. Includes NULL-path sessions in the project picker.

3. **[#70893](https://github.com/anomalyco/opencode/pull/70893) — resolve experimental settings per key** — Fixes #60410. Merges experimental flags by field instead of whole-block override.

4. **[#70890](https://github.com/anomalyco/opencode/pull/70890) — keep TUI tabs and terminal selections separate by server** — Fixes #47998. Scopes layout state per server endpoint.

5. **[#67348](https://github.com/anomalyco/opencode/pull/67348) — preserve compaction bookkeeping and unanswered questions** — Improves compaction interruption handling; ties into the "compaction is a one-way door" pain (#54294).

6. **[#70873](https://github.com/anomalyco/opencode/pull/70873) — support GitHub Copilot decision models** — Adds native support using existing Copilot auth. An interesting expansion of provider integrations.

7. **[#70887](https://github.com/anomalyco/opencode/pull/70887) — clamp stored token counters in session stats** — Fixes #70884 (negative token counters). Bot-authored, already closed.

8. **[#70894](https://github.com/anomalyco/opencode/pull/70894) — cut dev release pipeline wall time (~51–55% faster)** — CI/DX win; reduces engine-bump release time from ~58–64m to a projected ~40–46m.

9. **[#70896](https://github.com/anomalyco/opencode/pull/70896) — bump `anomalyco/rune` pin** — Brings lower memory usage, faster frame builds/scrolling, smaller dep graphs. Performance-oriented housekeeping for Desktop/Web.

10. **[#70879](https://github.com/anomalyco/opencode/pull/70879) — recover session sequence numbers before local writes** — Fixes #62523 (sequence reuse from rewound counters). Data-integrity fix.

Others worth scanning: [#70886](https://github.com/anomalyco/opencode/pull/70886) (stashed prompts across terminals, #60693), [#70872](https://github.com/anomalyco/opencode/pull/70872) (plugin version duplicate, #56217), [#70871](https://github.com/anomalyco/opencode/pull/70871) (baseline binary selection, #56769).

## 5. Hot Discussions

No discussion data was provided for this period — section omitted.

## 6. Feature Request Trends

- **Enterprise/security controls:** MCP allowlisting for remote servers while permitting local stdio (#54100) — a push toward org-managed deployments.
- **Undo & state recovery:** Undoable compaction and finer-grained undo (#54294); this is the loudest feature theme in recent weeks.
- **Instruction-file flexibility:** Allow project-named instruction files instead of hardcoded `AGENTS.md` (#54489, closed).
- **Platform polish:** One-click "open in default browser" from desktop browser panel (#69217, closed).
- **Plugin packaging:** Let one package ship both Electron GUI and Psychoscript GUI targets (#70889).
- **Model/provider expansion:** Requests for `gpt-6.3-astra` and `claude-fable-5.2` at Go pricing (#70376, closed).

## 7. Developer Pain Points

- **Migration data loss:** Multiple confirmed reports (#58543, #51144) of sessions/messages disappearing on v1→v2 upgrade. Highest-severity cluster this period; several fixes landing now.
- **Billing & cost control:** Unexpected payment declines (#45278) and disabled models still being billed via the gateway (#41697). Cost transparency is a recurring trust issue.
- **CLI/config regressions in v2:** `-m` flag removed from root (#56218), config `latest`-vs-merge semantics (#60410), empty `--project` silently zeroing stats (#51534).
- **`opencode-native` plugin API immaturity:** A same-day cluster of empty IDs, dropped text nodes, and missing events (#70860, #70858, #70859, #70883) suggests the preview's event/ID plumbing needs hardening before plugin authors can rely on it.
- **Docs & infra debt:** V2 docs lag v1 significantly (#50683); Nix CI evaluates but never builds, allowing broken derivations to merge (#52863).
- **Safety:** A reported destructive `Remove-Item -Force` wiping a git working tree (#48468) remains an alarming open case for Windows users.

---
*Generated for 2026-12-14. Sources: github.com/anomalyco/opencode — Issues and Pull Requests updated in the last 24h.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-14

## 1. Today's Highlights

The Pi project saw no new releases in the past 24 hours, but community activity remained intense around three fronts: **provider reliability** (openai-codex TUI hangs, google-interactions cache misses), **Windows platform maturation** (a large PR cluster from petrroll covering key vaults, path handling, and process cleanup), and **codemode/MCP correctness** (silent wrong-server routing and tool truncation). Notably, the long-running openai-codex reliability issue (#4945) continues to draw heavy engagement with 88 comments and 35 👍, while the plan-mode extension example was refactored into a series of focused, smaller fixes.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#4945] openai-codex Connection Reliability Issues** — [link](https://earendil-works/pi/issues/4945)
   The most-engaged issue on the tracker (88 comments, 35 👍). Users report the interactive TUI getting stuck on "Working..." with no streamed text, tool call, or error, recoverable only via Escape. Highest community signal in the dataset.

2. **[#12965] google-ai-ultra: frequent 0% prompt cache misses (~46% hit rate)** — [link](https://earendil-works/pi/issues/12965)
   P0, in-progress. Single-account sessions on `gemini-4-neon` show wildly inconsistent prompt caching, directly impacting cost and latency for heavy users.

3. **[#10162] Too many input images stop the agent task** — [link](https://earendil-works/pi/issues/10162)
   Breaks the long-running "babysit a PR" workflow that Pi users rely on, since auto-compaction doesn't cover image overload. A durability concern for agentic use.

4. **[#11692] OAuth refresh token lost when RPC process stopped during startup (closed)** — [link](https://earendil-works/pi/issues/11692)
   `invalid_grant` errors killing long-lived logins inside T3 Code. Now closed following a chain of PRs (#13085, #13088), but it illustrates the fragility of credential lifecycles in embedded/RPC deployments.

5. **[#12471] Pi Durable: batch independent tool calls in CodingTools** — [link](https://earendil-works/pi/issues/12471)
   A small system-prompt change with outsized efficiency upside — asking the model to emit independent calls in a single response is one of the cheapest agent-loop optimizations available.

6. **[#11699] Remove Tool Truncation in codemode** — [link](https://earendil-works/pi/issues/11699)
   Truncation defeats codemode's core value proposition: chaining and post-processing tool outputs before they reach the agent. Community-backed (1 👍) and conceptually sound.

7. **[#12428] MCP OAuth: failed token refresh retried on every tool call** — [link](https://earendil-works/pi/issues/12428)
   A rate-limit amplifier: a single failed refresh cascades into retry storms across every tool call. Addressed by PR #13106.

8. **[#13048] Pi v1.10.0 Nix package omits GPT-6.3 Astra, npm includes it** — [link](https://earendil-works/pi/issues/13048)
   Packaging divergence between Nix and npm builds (catalog snapshot pinned in tag vs. regenerated). Matters for reproducible-build users; 2 👍 despite being closed.

9. **[#10609] mistral-conversations: timeoutMs enforced as absolute deadline, not idle timeout (closed)** — [link](https://earendil-works/pi/issues/10609)
   Long thinking-only streams get aborted at 60s. A subtle but painful class of bug where "timeout" semantics diverge from user expectation.

10. **[#12147] RPC mode: extension dialogs during session_start cannot be answered** — [link](https://earendil-works/pi/issues/12147)
    Dialog sent, response never read, process exits ~20ms later. Blocks any extension wanting user confirmation at startup in RPC/headless contexts.

## 4. Key PR Progress

1. **[#12978] perf(tui): reuse settled markdown tokens when streaming** — [link](https://earendil-works/pi/pull/12978)
   Reduces per-append lexing from ~8ms to ~0.7ms on 100KB messages by re-lexing only the last top-level block. Meaningful for long sessions.

2. **[#13123] fix(coding-agent): keep live chat output visible when changing link/notice settings** — [link](https://earendil-works/pi/pull/13123)
   Fixes streaming replies and partial tool output vanishing when `/settings` rebuilds the chat from saved entries.

3. **[#13118] fix(agent): prepareArguments shims work on a copy** — [link](https://earendil-works/pi/pull/13118)
   Prevents in-place mutation of tool-call arguments, which previously caused transcripts to replay arguments the model never sent (breaking Anthropic requests).

4. **[#13110] fix(env): per-command Windows job objects for exec termination** — [link](https://earendil-works/pi/pull/13110)
   Replaces `taskkill /F /T <pid>` with job objects to correctly kill orphaned processes (a known Git Bash launcher problem).

5. **[#13106] fix(mcp): rate-limited token endpoint costs one refresh, not one per tool call** — [link](https://earendil-works/pi/pull/13106)
   Honors `Retry-After` and stops retry amplification on 429s. Pairs with issue #12428.

6. **[#13103] fix(coding-agent): cache the Windows shell lookup while its file exists** — [link](https://earendil-works/pi/pull/13103)
   Eliminates ~105–150ms `where`/`git var` lookups on every powershell/bash command invocation.

7. **[#13100 / #13101] feat(p4): Windows path spelling + `-PiDataDirectory`** — [link](https://earendil-works/pi/pull/13100) · [#13101](https://earendil-works/pi/pull/13101)
   Correct path comparison keys on Windows (today string comparison breaks) and lets the app select a non-default Pi, matching macOS behavior.

8. **[#13086] feat(p4): built-in key vault works on Windows via profile ACL** — [link](https://earendil-works/pi/pull/13086)
   Replaces POSIX-only owner/mode checks with Windows access-list semantics, unblocking provider keys, OAuth tokens, MCP and SSH sign-ins.

9. **[#13081] fix(coding-agent): stop ssh prompting over the TUI in update check** — [link](https://earendil-works/pi/pull/13081)
   Fixes #8417: passphrase prompts from background update checks no longer corrupt the TUI.

10. **[#13078] fix(tui,coding-agent): larger visibleWidth cache, stable session name** — [link](https://earendil-works/pi/pull/13078)
    Cache raised 512→4,096 entries; session name no longer recomputed per frame. Small per-frame savings across long sessions.

## 5. Hot Discussions

**Show and tell**
- **[#13076] Thank you for pi: Terminal-Bench 2.1 with a local Qwen4-35B-A3B on a Mac mini M4 Pro** — [link](https://earendil-works/pi/discussions/13076)
  Pi 1.7.0 as harness against a local Qwen4 model scored **19/30 at 84 tok/s, fully offline**. The author credits running a real agent against their server with surfacing several bugs — strong validation for Pi as an offline/local-model harness.

## 6. Feature Request Trends

- **Batch/parallel tool calls** (#12471): users want the model prompted to emit independent tool calls together, reducing round-trips.
- **Codemode ergonomics** (#11699, #13099): remove truncation for chained processing; add missing primitives like `setTimeout` that model weights expect.
- **Session identity flexibility** (#13130): preserve prompt-cache affinity across `/clone` and `/fork`, especially for `openai-codex`.
- **SDK surface expansion** (#13128, #13105): export MCP internals and `createLlamaProvider`; give hosts control over output file placement and cleanup.
- **Machine-local configuration** (#13104): `settings.local.json` with `enabledModels` supporting `+`/`-` entries, plus local `deviceId`.
- **New provider coverage** (#13119, #10660): community contributions for regional providers (e.g., iFlytek SparkMaaS).

## 7. Developer Pain Points

1. **Provider reliability is the dominant theme.** openai-codex TUI hangs (#4945) and google-interactions cache misses (#12965) represent two different failure modes — one silent/UI-level, one economic. Both hit power users disproportionately.
2. **Credential lifecycle fragility.** OAuth refreshes interrupted by session replacement (#11692, #13085, #13088) and MCP refresh retry storms (#12428) show a recurring pattern: state transitions (login, /new, session replacement) race with in-flight token operations.
3. **Windows is receiving a concentrated hardening pass.** Path comparisons, shell lookup latency, process-tree killing, key vault ACLs, and telemetry opt-in are all being addressed in one coordinated PR cluster — suggesting Windows support was previously under-tested relative to demand.
4. **Codemode/MCP correctness deserves attention.** Silent wrong-server routing (#13108) and schema misreporting (#13112) are the kind of bugs that erode trust in automation.
5. **Long-running sessions remain a stress test.** Auto-compaction doesn't cover image overload (#10162), and truncation semantics break codemode chaining (#11699) — both surface only in durable, multi-hour workflows.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-14

## 1. Today's Highlights

Qwen Code shipped **v0.30.0** across the CLI, Desktop, and TypeScript SDK (bundled CLI), with Web Shell sidebar and Hooks improvements leading the release notes. The main CI pipeline continues to generate the bulk of community activity, with several flaky-test and file-size-ratchet failures dominating issue traffic. On the PR side, contributors are pushing hard on Web Shell triage features (PR comment excerpts, enhanced tables), Managed Agent hardening (boot-bounded writer leases, EventTransport concurrency), and performance work targeting per-chunk CPU and git-branch probe overhead.

## 2. Releases

**v0.30.0 (CLI)** — [Release](https://github.com/QwenLM/qwen-code/releases)
- Web Shell sidebar rename now includes an on-demand AI title generation button that fills a draft for review without overwriting existing titles ([#19845](https://github.com/QwenLM/qwen-code/pull/19845)).
- Hooks gain persistent per-hook disabling and session-scoped behavior (details truncated in notes).

**sdk-typescript-v0.1.52** — bundles CLI 0.30.0 (built from source, same branch/ref as SDK).

**desktop-v0.30.0** — Desktop build aligned to CLI 0.30.0; includes CI release-recording and Web Shell smoke-test retry changes ([#20061](https://github.com/QwenLM/qwen-code/pull/20061)).

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724)** — *Main CI failed: Managed Agent gate* (OPEN, **729 comments**). A long-running, still-open CI tracking issue with heavy bot churn. Its comment count dwarfs everything else and signals an unresolved, recurring gate failure that maintainers should treat as a structural problem, not a transient flake.
2. **[#19676](https://github.com/QwenLM/qwen-code/issues/19676)** — *TS file-size ratchet violation* (OPEN, 121 comments). The ratchet test is repeatedly failing on `main`, and this issue is the epicenter of the ongoing "main is red" crisis (see #20442).
3. **[#20307](https://github.com/QwenLM/qwen-code/issues/20307)** — *E2E: serve-session-scan-worker concurrency* (OPEN, 83 comments). Flaky worker-reuse test under concurrent bursts; marked provisional because main advanced during reporting. High comment volume indicates repeated reruns.
4. **[#20442](https://github.com/QwenLM/qwen-code/issues/20442)** — *`daemon/types.ts` is 6854 lines vs. 6846 pin* (CLOSED, 3 comments). Fast-moving, concrete: a single 8-line overflow turned three required checks red on every full-profile PR. Closed same day, but emblematic of ratchet brittleness.
5. **[#19272](https://github.com/QwenLM/qwen-code/issues/19272)** — *Sandbox startup errors exit 0* (OPEN, P2). A real correctness bug: failed sandbox setup prints an error then exits successfully, silently breaking CI scripts. Community reaction is steady and concerned — this is the kind of silent-failure bug that erodes trust in automation.
6. **[#20439](https://github.com/QwenLM/qwen-code/issues/20439)** — *ACP `session/set_model` pollutes global settings* (OPEN, P2). A session-scoped ACP call silently rewrites `~/.qwen/settings.json`, leaking model choice into unrelated sessions. Fresh (same-day) and high-impact for ACP integrators.
7. **[#20115](https://github.com/QwenLM/qwen-code/issues/20115)** — *One oversized image drops all images* (CLOSED, P2). Multimodal regression: a single bad image causes a 400-media retry that strips every image and misreports as "model does not support image input." Closed, but good example of misleading error surfaces.
8. **[#20229](https://github.com/QwenLM/qwen-code/issues/20229)** — *Cut per-chunk main-thread CPU in model-stream chain* (OPEN, P2). Follow-up profiling contradicts the earlier SSE-parsing theory and points elsewhere in the stream chain — useful, data-driven perf direction.
9. **[#20068](https://github.com/QwenLM/qwen-code/issues/20068)** — *Design Hosted Session restore from checkpoint + journal tail* (OPEN, P2). Proposes durable cold-restore semantics for Hosted Sessions; part of a coherent multi-issue design arc (#20035 lineage).
10. **[#18998](https://github.com/QwenLM/qwen-code/issues/18998)** — *Tracking: end-to-end CI pipeline speed/merge-gate optimization* (OPEN, P2). The umbrella issue coordinating the goal of cutting PR CI from 45–50 minutes down to something sane. Given the flood of CI-failure issues this week, this tracking issue is the most strategically important open item.

## 4. Key PR Progress

1. **[#20478](https://github.com/QwenLM/qwen-code/pull/20478)** — *Built-in GitHub + OIDC OAuth for remote `qwen serve`*. Adds third-party OAuth 2.0 login (GitHub, generic OIDC: Google, Feishu, DingTalk, Keycloak, etc.) with no new third-party deps. Big deal for self-hosted daemon deployments.
2. **[#20479](https://github.com/QwenLM/qwen-code/pull/20479)** — *Boot-bounded writer leases on the Hosted Harness*. Harness half of the boot-lease design (#20274); pairs with control-plane work in #20392/#20471 to enforce epoch-scoped boot leases.
3. **[#20280](https://github.com/QwenLM/qwen-code/pull/20280)** — *Surface PR latest comment excerpts + sandboxed verification signals in Web Shell*. Two zero-extra-API-request layers so devs can triage PRs without opening GitHub.
4. **[#20456](https://github.com/QwenLM/qwen-code/pull/20456)** — *Diff-scoped file-size guards without early exit*. Directly addresses the ratchet pain (#20442): only touched files are measured, with a hard 5,000-line block. High-leverage CI fix.
5. **[#20404](https://github.com/QwenLM/qwen-code/pull/20404)** — *Enhanced Markdown table controls + managed parity*. Brings enhanced table interaction to Managed-only Web Shell surfaces; improves mobile scroll affordance.
6. **[#20429](https://github.com/QwenLM/qwen-code/pull/20429)** — *Load 40 chat records + prefetch next page*. Web Shell history pagination with background prefetch and in-flight reuse — direct latency win for long sessions.
7. **[#20340](https://github.com/QwenLM/qwen-code/pull/20340)** — *Slim one-shot headless imports & skip unchanged git-branch probes*. Cuts eager imports and repeated per-turn `git branch` calls when attribution state is unchanged.
8. **[#20365](https://github.com/QwenLM/qwen-code/pull/20365)** — *Cache voice status reads, skip unchanged settings writes*. Opt-in `includeModels=false` query/ACP flag plus stat-fingerprint caching; maintainer trade-off explicitly flagged.
9. **[#20033](https://github.com/QwenLM/qwen-code/pull/20033)** — *Close parent-child session tree review follow-ups*. Unifies breadcrumb navigability with sidebar scope resolution — consistency fix for session tree UX.
10. **[#18285](https://github.com/QwenLM/qwen-code/pull/18285)** — *Demote leading content-only thinking blocks*. Handles `contentOnlyThinkingTagLeaks` where balanced `think`/`<thinking>` blocks appear in content with no structured reasoning — improves output cleanliness for affected providers.

Also notable: **[#20377](https://github.com/QwenLM/qwen-code/pull/20377)** (kill check process group on in-stream abort) and **[#20490](https://github.com/QwenLM/qwen-code/pull/20490)** (EventTransport scheduler concurrency + Helm shard validation) continue the Managed Agent robustness thread.

## 5. Hot Discussions

No discussion data was provided for this period. Section omitted.

## 6. Feature Request Trends

Distilled from Issues and PRs, the most-requested directions are:

- **Web Shell as a PR/triage cockpit** — latest comment excerpts, verification signals (#20280), enhanced tables (#20404), turn-attributed artifacts and Managed Agent deliverables (#19918), and history pagination (#20429). The sidebar is becoming the primary surface for non-CLI workflows.
- **Hosted/Managed Agent durability** — checkpoint + journal-tail restore (#20068), boot-bounded writer leases (#20479), EventTransport buffering under broker outage (#14250), and RocketMQ sharding hardening (#20490). A coherent push toward crash-safe, broker-resilient sessions.
- **Remote daemon authentication** — built-in GitHub/OIDC OAuth (#20478) signals demand for first-class auth for self-hosted `qwen serve` instead of ad-hoc proxies.
- **Streaming/model-chain performance** — per-chunk main-thread CPU reduction (#20229), voice status caching (#20365), headless import slimming (#20340). Latency and CPU per token are tracked as first-class metrics.
- **CI/merge-gate efficiency** — diff-scoped size guards (#20456), pipeline time reduction from 45–50 min (#18998). Contributors are asking for faster, less brittle PR validation.

## 7. Developer Pain Points

- **Main is chronically red from CI infrastructure, not product bugs.** The top three issues by comments (#14724, #19676, #20307) are all CI-failure trackers, and #20442 shows a single 8-line overflow reddening three required checks. The file-size ratchet's whole-tree enforcement is a specific, repeated complaint — hence the diff-scoped fix in #20456.
- **Silent failures that exit 0.** #19272 (sandbox startup failure exits 0) is the clearest example; any CI job trusting exit codes is misled. Similar trust issues appear in #20115's misleading "model does not support image input" error.
- **Session/state scope leaks.** #20439 (ACP `set_model` mutating global settings) and #14250 (dropped envelopes under broker outage) show a consistent theme: session-scoped operations leaking into global or persistent state, and durability guarantees not holding under failure.
- **Flaky E2E tests forcing reruns.** #20307 and #20469 (`deflake` web-shell workspace-sidebar drag) show a steady trickle of nondeterministic smoke tests, each consuming maintainer time on reruns rather than real defects.
- **Accumulating deferred review findings.** A large share of issues (#12612, #12812, #13268, #13493, #13529, #13540) are autofix-deferred review items from merged PRs. The volume suggests review findings routinely escape PR scope and pile up as long-tail follow-ups — a process bottleneck worth addressing.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*