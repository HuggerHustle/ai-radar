# AI CLI Tools Community Digest 2026-12-28

> Generated: 2026-12-28 00:54 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report: AI CLI Ecosystem
**Data window: 2026-12-27 → 2026-12-28**

---

## 1. Ecosystem Overview

The AI CLI tooling landscape is entering a phase of consolidation around **agent orchestration, cost transparency, and sandbox/permission correctness** rather than raw capability expansion. Across all eight tracked projects, no stable releases shipped in the window — the ecosystem is in a maintenance-and-hardening posture heading into the new year, with only Codex (9 Rust alphas) and Qwen Code (nightly) pushing continuous builds. Recurring pain themes — silent configuration overrides, false-positive safety classifiers, billing opacity, and subagents masking failures as success — appear across *every* community independently, suggesting these are structural challenges of the agent-CLI paradigm rather than project-specific bugs. Differentiation is now less about model quality and more about **platform coverage (Linux/Windows parity), SDK primitives, and cloud/session continuity**.

---

## 2. Activity Comparison

| Tool | Issues (updated 24h) | PRs (updated 24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | High (~10 hot; 289-comment top thread) | 1 (closed, unmerged) | N/A (none provided) | No release |
| **OpenAI Codex** | 10+ hot | 10 notable merged/closed | 3 categories active (Ideas, Q&A, Show & tell) | **9 × `rust-v0.181.0-alpha.*`** |
| **Gemini CLI** | 50 updated | 47 updated | N/A (none provided) | No release |
| **GitHub Copilot CLI** | 6 updated | 0 | N/A (none provided) | No release |
| **OpenCode** | 50 updated | 50 updated | N/A (none provided) | No release |
| **Pi** | 35 updated | 1 (closed same day) | 1 (Show & tell: Pippa) | No release |
| **Qwen Code** | High (CI-dominated) | 10+ notable | N/A (none provided) | **Nightly `v0.32.0-nightly.20261227`** |

**Notes:**
- All repos in this set expose Issues + PRs; none are Discussions-only. "N/A" reflects missing digest data, not disabled channels.
- Comment counts are as-reported by each digest and are not normalized across projects; treat column values as **relative activity indicators**, not absolute volume.
- Codex's alpha cadence (~1 build per 2.5h) is unique in this set and signals an actively stabilizing core; Qwen Code's nightly is a routine cadence rather than a signal of new work.

---

## 3. Shared Feature Directions

Requirements appearing **independently across three or more communities**:

### 3.1 Cost & Usage Transparency
- **Claude Code**: cross-device token views (#112032), vanishing resets (#120099), cache-optimized free tier (#120544).
- **Codex**: per-request token breakdown on Pro tiers (#52039, #70378, #70780).
- **Qwen Code**: reasoning effort in status-line JSON (#22703), image token estimates (#17315).
- **Copilot CLI**: credit-loss complaints mid-task (#5862).
- **Signal**: users cannot reliably predict or audit spend → a shared, unresolved trust gap across every paid tier.

### 3.2 Subagent / Multi-Agent Orchestration
- **Gemini CLI**: backgrounding (#22741), shared memory (#18287), trajectory sharing (#22598), subagent verdicts (#22323).
- **Codex**: thread wake-up API (#61773), turn steering (#71230), cross-tool state sharing (#70845).
- **OpenCode**: TUI prompt/steer subagents (#42670), Auto-mode classifier (#37564).
- **Pi**: subagent UI state desync (#13607).
- **Needs**: precise *lifecycle control* (wake, steer, cancel), verified *success semantics*, and *cross-session memory*.

### 3.3 Permission & Sandbox Correctness
- **Claude Code**: computer-use escape collides with kill switch (#120967).
- **Codex**: `NoNewPrivs` blocking `sudo` in Full access (#63924); workspace-write protections extending to other tools' config (#70365).
- **OpenCode**: Windows recursive drive-root delete via quote mangling (#66771); `external_directory` ask rule silently ignored (#65290).
- **Gemini CLI**: sandbox `__write` path validation escape (PR #31090); destructive `git reset`/`--force` (#22672).
- **Signal**: the permission layer is the **highest-severity shared risk surface** — multiple credible bypass paths reported simultaneously.

### 3.4 Cross-Device / Session Continuity
- Mentioned independently by Claude Code (#100114, #120816), Codex (#51675, #48490), Copilot CLI (#5737, #5863), and OpenCode (#76471).
- **Need**: predictable session state across desktop ↔ mobile ↔ CLI ↔ SSH, with archived/unloaded sessions resuming correctly.

### 3.5 False-Positive Safety Classifiers
- **Claude Code** `[bio]` safeguard (#108742), **Codex** `cyber_policy` blocks (#67539), **Gemini CLI** unstated but implicit via subagent failure masking.
- Consistent absence of a documented **appeal path** in all three communities.

### 3.6 Context Efficiency & Compaction Robustness
- **Claude Code**: connector tool deferral (~11.7k tokens/request, #115642).
- **Gemini CLI**: AST-aware reads (#22745–22747); 36.6k-token baseline.
- **OpenCode**: compaction drops images (#66826); livelock on small models (#69634).
- **Qwen Code**: unbounded `doc.description` injection (#22718); hybrid-model KV cache invalidation (#14203).
- **Pi**: compaction freezes stale `systemMessage` (#13758).

---

## 4. Differentiation Analysis

| Tool | Primary Focus | Target User | Technical Approach |
|---|---|---|---|
| **Claude Code** | Browser/computer use + attribution control | Prosumer devs, KDP/Ads operators | macOS-first `computer-use` MCP; web-app overrides local CLI config |
| **OpenAI Codex** | Multi-agent coordination layer; SDK primitives | Platform builders, automation teams | Rust core + TS/Python SDKs; alpha cadence ~2.5h; MCP-heavy |
| **Gemini CLI** | Bash-native workflows via subagents | Google Cloud / shell-first devs | Zero-dep OS sandbox (#19873); AST-aware tooling as research bet |
| **GitHub Copilot CLI** | Enterprise GitHub integration | Enterprise, locked-down networks | Windows sandbox allowlist-first; tight Issues/PR integration |
| **OpenCode** | Cross-provider compatibility + desktop reliability | Polyglot devs, self-hosters | TS/Rust dual SDK parity; OpenAI-compatible provider matrix |
| **Pi** | Headless agent backend (RPC mode) | Plugin/app builders, macOS | `pi --mode rpc` embeddable; Pi Roam plugin ecosystem |
| **Qwen Code** | Managed/self-hosted agent infrastructure | Self-hosted / enterprise ops | Managed Git, Managed Agent, H2 backup, Java-host runtime |

**Key axes of differentiation:**
- **Deployment model**: Codex and Qwen Code are moving *up the stack* into platform/fleet primitives; Claude Code and Copilot CLI remain tightly bound to their host ecosystems (Anthropic web, GitHub).
- **SDK maturity**: Codex's TS/Python SDK PR cluster (10 merged in one day) and OpenCode's TS↔Rust parity work (#76744) show **programmatic surfaces as the new battleground**, versus Gemini CLI and Copilot CLI which are still CLI-first.
- **Platform parity**: Claude Code (macOS-only computer use), Copilot CLI (persistent Windows bugs), and OpenCode (Windows permission bypass) all trail; nothing yet is uniformly cross-platform.
- **Openness**: Pi (MIT, RPC-embeddable, third-party SwiftUI client shipped in-window) and OpenCode (self-hostable, multi-provider) pursue community extensibility; Claude Code and Copilot CLI remain closed integrations.

---

## 5. Community Momentum & Maturity

**Highest raw activity (24h):**
1. **OpenCode** — 50 issues + 50 PRs; backlog-clearing burst (Nov PRs closed by automation bot).
2. **Gemini CLI** — 50 issues + 47 PRs; strong contributor throughput, high maintainer responsiveness on community PRs.
3. **Codex** — 9 alphas + 10 merged SDK PRs + 3 discussion categories; highest *shipping* velocity.
4. **Claude Code** — Lower PR volume but **highest single-issue engagement** (289 comments, 393 👍 on #114233); frustration concentrated, not diffuse.

**Fastest iteration:**
- **Codex** (alpha cadence) and **Qwen Code** (nightly with CI-driven iteration) — both are iterating infrastructure faster than user-facing features.

**Maturity signals:**
- **Codex** and **OpenCode**: dual-language SDKs, versioned releases, migration tooling → **most mature programmatic surfaces**.
- **Pi**: clean plugin/RPC contract with swift third-party uptake (Pippa) → **maturing as a platform** but small contributor base (1 PR in window).
- **Claude Code** & **Copilot CLI**: high user volume but **low PR velocity** and visible triage backlog (Copilot CLI: 4/6 issues with zero maintainer response; Claude Code: stale 4-month-old closed-unmerged PR).
- **Qwen Code**: mature toward **enterprise infrastructure** but is losing meaningful maintainer bandwidth to **CI flakiness** — the top four issues by comment count are all bot-filed CI failures.

**Concern signals:**
- Claude Code: 3-week-old unfixed top-priority regression (#114233).
- Copilot CLI: newest reports unengaged (`triage`, `needs-human` tags untouched).
- OpenCode: large automated PR-close tranche suggests **review latency** as a recurring friction.

---

## 6. Trend Signals

### 6.1 Agent self-reporting is the emerging trust crisis
Failure-masking across tools — Gemini subagents reporting `GOAL` on timeout (#22323), Claude Code reporting "tests pass" from stale runs (#104504), OpenCode's "success" verdicts on partial compactions — points to a systemic issue: **agents lack a verifiable execution contract**. Expect this to become a first-class feature area (signed test runs, sandbox-attested outcomes) in 2027.

### 6.2 Billing metering is a churn risk, not a UX nit
Every paid tool has an active community thread questioning accounting. Given that users cannot independently verify token counts or reset behavior, **the first tool to ship a transparent, per-request, cross-device usage ledger will win meaningful trust arbitrage**.

### 6.3 SDKs are the new surface area
Codex's 10-PR SDK day and OpenCode's TS↔Rust parity work indicate that **platform buyers now evaluate SDK maturity before CLI ergonomics**. Tools without a stable programmatic API (Claude Code's single PR in-window was a shell-completion script) risk being *orchestrated by* rather than *orchestrating* other agents.

### 6.4 Sandboxing is where enterprise adoption is actually decided
Copilot CLI's Windows TCP allowlist failure (#5580) and Codex's `NoNewPrivs` bug (#63924) block enterprise deployment in a way that model-quality debates do not. **Permission-layer correctness — not capabilities — is the adoption gatekeeper** for regulated environments.

### 6.5 Alpha/nightly cadence ≠ user value
Codex shipped 9 alphas with empty changelogs; Qwen Code nightly carries test-only changes. While the engineering velocity is real, **users see none of it**. The tools gaining user-facing trust in this window (Gemini CLI, OpenCode) are doing so via *community PR merges*, not internal iteration.

### 6.6 Linux and Windows remain second-class
Wayland browser failures (Gemini #21983), Windows recursive-delete bypass (OpenCode #66771), macOS-only computer use (Claude Code #103071), Copilot CLI path normalization (#5737) — the cross-platform story is still broken nearly everywhere. **Portability of the permission/sandbox layer is the unaddressed 2027 opportunity.**

### 6.7 Local/self-hosted models are a distinct, underserved segment
Qwen Code (#14203, #22798), OpenCode (#69634), and Pi (self-hosted web UI, Postgres backend request #12507) all surface issues unique to local-model and self-hosted deployments — context-window mismatches, classifier incompatibility, KV cache invalidation. **No vendor has cleanly targeted this cohort yet**, despite clear demand from teams that cannot ship data to a hosted API.

---

**Bottom line for decision-makers:** Evaluate current tools less on model quality and more on (a) permission-layer correctness, (b) usage-accounting transparency, and (c) SDK maturity — these are where the communities are spending their attention, and where the next 12 months of differentiation will be decided.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-28 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

| # | Skill / PR | Function | Highlights | Status |
|---|------------|----------|------------|--------|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Builds MCP servers; fixes `streamablehttp_client` → `streamable_http_client` rename in `mcp>=2.0.0` and custom header handling | Breaks against the modern MCP SDK; important for anyone generating MCP servers | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Meta-skill for authoring new Skills, incl. trigger evaluation harness | Fixes false-miss trigger evals, Windows subprocess issues; parallels Issue #1352/#1383 | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Turn product/tech specs into Notion tasks; audit resumes numerically | Multi-skill submission; long-lived since June 2026 | OPEN |
| 4 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro game dev in Python (2D, Pyxel Cube, pixel art, tilemaps, sound) | One of the oldest open PRs (Mar 2026); strong community interest | OPEN |
| 5 | **webapp-testing** — [PR #2045](https://github.com/anthropics/skills/pull/2045) / [#1980](https://github.com/anthropics/skills/pull/1980) | Automated browser testing with dev-server orchestration | Two competing fixes for orphaned servers + `shell=True` CWE-78 injection risk | OPEN |
| 6 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Excel workbook recalc & external-link analysis | Fixes false negatives for worksheet-scoped defined names | OPEN |
| 7 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | Accept tracked changes / verify revision marks | Now reports LibreOffice timeouts correctly instead of false success | OPEN |
| 8 | **pptx** — [PR #1975](https://github.com/anthropics/skills/pull/1975) | Slide thumbnail generation | Rejects invalid `--cols` before LibreOffice render | OPEN |

*Note: All top PRs currently show `Comments: undefined` in the dataset; ranking reflects submission/update recency and cross-referenced Issues.*

---

## 2. Community Demand Trends (from Issues)

Distilled from the most-commented Issues:

1. **Security & trust boundaries** — [Issue #492](https://github.com/anthropics/skills/issues/492) (48 comments): community skills shipping under the `anthropic/` namespace impersonate official Skills.
2. **Org-wide skill sharing** — [Issue #228](https://github.com/anthropics/skills/issues/228): enterprise users want a shared skill library instead of Slack file-passing.
3. **Reliable trigger evaluation** — [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate) and [Issue #1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-matching UUIDs): measurement tooling itself is broken.
4. **Context economy** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens in a single call; [Issue #1329](https://github.com/anthropics/skills/issues/1329) proposes symbolic "compact-memory".
5. **Document typography quality** — [PR #514](https://github.com/anthropics/skills/pull/514): orphans, widows, numbering misalignment in generated docs.
6. **Cross-platform robustness** — [Issue #1120](https://github.com/anthropics/skills/issues/1120) (`socket.AF_UNIX` on Windows) and [Issue #1383](https://github.com/anthropics/skills/issues/1383) (broken Windows trigger evals).
7. **Governance & reasoning quality** — [Issue #412](https://github.com/anthropics/skills/issues/412) (agent governance) and [Issue #1385](https://github.com/anthropics/skills/issues/1385) (Reasoning Quality Gate Pipeline).

Themes: **security/trust**, **tooling reliability**, **context efficiency**, **cross-platform correctness**.

---

## 3. High-Potential Pending Skills (Active, Unmerged)

| Skill | PR | Why it may land soon |
|-------|----|----------------------|
| **slack-gif-creator fix** | [PR #2215](https://github.com/anthropics/skills/pull/2215) | Fixes #1886 (ndarray→RGB); narrow, correctly scoped, updated Dec 22 |
| **web-artifacts-builder fix** | [PR #2214](https://github.com/anthropics/skills/pull/2214) | Pins `react-resizable-panels` to major 3; fixes #1893 |
| **pdf fillable fields** | [PR #2212](https://github.com/anthropics/skills/pull/2212) | Preserves `/Kids`-child widgets; fixes #1883 |
| **mcp-builder eval reporting** | [PR #2211](https://github.com/anthropics/skills/pull/2211) | Reports incomplete eval runs instead of crashing (#2201) |
| **algorithmic-art wrapAround** | [PR #1977](https://github.com/anthropics/skills/pull/1977) | One-line modulo fix; low-risk |
| **skill-creator direct execution** | [PR #1681](https://github.com/anthropics/skills/pull/1681) | Fixes `ModuleNotFoundError` when invoking `package_skill.py` standalone |
| **academy-guide dead URLs** | [PR #1730](https://github.com/anthropics/skills/pull/1730) | Trivial 404→200 doc fix; verified via `curl` |
| **document-typography** (new) | [PR #514](https://github.com/anthropics/skills/pull/514) | Solves a universal output-quality gap; only needs review bandwidth |
| **md2video-audio** (new) | [PR #1703](https://github.com/anthropics/skills/pull/1703) | Markdown → MP4 with voiceover; zero-cost stack |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is reliability of the Skill-authoring and Skill-testing pipeline itself** — trigger evaluation, cross-platform (Windows) correctness, and context budget — while simultaneously pushing for **trust-boundary fixes and enterprise-grade sharing** of the Skills being produced.

In short: contributors are less focused on *adding new capabilities* than on **making the existing Skill lifecycle production-safe** (evaluate → package → run → share) before scaling the catalog further.

---

# Claude Code Community Digest — 2026-12-28

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but community activity remains intense: the long-running Amazon.com safety-restriction bug (#114233) continues to dominate with 289 comments and 393 👍, making it the highest-engagement issue on the tracker. Billing and usage transparency concerns resurface on multiple fronts — from vanishing plan resets (#120099) to a feature request for cross-device token usage views (#112032) — suggesting cost visibility is the community's top unresolved pain point heading into the new year.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — *Claude in Chrome blocks all of amazon.com since 2026-12-05* (289 comments, 👍393). A hard regression that broke Amazon Ads, KDP, and product-page workflows for a large cohort of users. Highest engagement on the tracker; still open after three weeks with no fix, driving significant frustration.
2. **[#120099](https://github.com/anthropics/claude-code/issues/120099)** — *Resets disappeared* (48 comments, 👍15). Individual-plan users report their included usage resets silently vanishing. Compounds ongoing distrust around billing transparency; strong comment velocity for a one-week-old issue.
3. **[#100114](https://github.com/anthropics/claude-code/issues/100114)** — *Windows desktop: Remote Control not restored after relaunch* (29 comments, 👍19). Sessions migrate to "Archived" on mobile after any desktop restart. A structural reliability problem for mobile-driven workflows; open since October.
4. **[#104504](https://github.com/anthropics/claude-code/issues/104504)** — *"Tests pass" reported from stale or piped runs* (19 comments). Measured across 150 sessions — a correctness/trust issue in the model's own verification loop. Notable because it's a data-backed behavioral report rather than a UI bug.
5. **[#107892](https://github.com/anthropics/claude-code/issues/107892)** — *Web PRs get "Generated by Claude Code" footer despite empty `attribution.pr`* (16 comments, 👍46). Configuration is silently ignored. High 👍 ratio signals broad annoyance with unwanted attribution.
6. **[#108742](https://github.com/anthropics/claude-code/issues/108742)** — *`[bio]` safeguard halts Opus 5.5 / Fable 5.2 on routine molecular research work* (11 comments, 👍5). Model-selective safety false positives (Sonnet 5.5 unaffected) are blocking legitimate research workflows.
7. **[#110094](https://github.com/anthropics/claude-code/issues/110094)** — *Projects: thread replies and coordinator posts never push to iOS* (11 comments, 👍10). Breaks the notification contract for Projects on mobile; `notify` flag reportedly non-functional.
8. **[#103071](https://github.com/anthropics/claude-code/issues/103071)** — *[FEATURE] Computer use in the CLI on Linux* (8 comments, 👍10). Steady demand to close the macOS-only gap for the `computer-use` MCP server (X11 + Wayland).
9. **[#120322](https://github.com/anthropics/claude-code/issues/120322)** — *Built-in browser pane: `get_page_text` stalled 30 s on ordinary page* (5 comments). Intermittent timeout on a benign page — early signal of flakiness in the new browser tooling.
10. **[#120967](https://github.com/anthropics/claude-code/issues/120967)** — *Computer use (macOS): Claude's own Escape triggers user emergency stop* (2 comments). Fresh, cleverly diagnosed: the agent's synthetic Escape keystroke collides with the user's kill switch and terminates the session.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:

1. **[#86626](https://github.com/anthropics/claude-code/pull/86626)** [CLOSED] — *Shell completions (bash, zsh, fish) that stay in sync with the installed CLI*. Adds `completions/claude.bash` (works on stock macOS bash 3.2, no bash-completion package needed), `_claude` for zsh, `claude.fish`, and install docs. Closed without merge after four months — a quality-of-life contribution worth revisiting if the team wants to reduce CLI onboarding friction.

No other PRs met the inclusion bar; there is no fix currently in flight for the top issues above.

## 5. Hot Discussions

No Discussion data was provided for this window.

## 6. Feature Request Trends

Distilled from today's issues:

- **Cost & usage transparency** — the strongest cluster: per-session, cross-device token/rate views ([#112032](https://github.com/anthropics/claude-code/issues/112032)), a cache-optimized free tier ([#120544](https://github.com/anthropics/claude-code/issues/120544)), and deferral of always-loaded connector tools to cut token overhead ([#115642](https://github.com/anthropics/claude-code/issues/115642), ~11–11.7k tokens per first request).
- **Linux parity** — computer use in the CLI ([#103071](https://github.com/anthropics/claude-code/issues/103071)).
- **Desktop ↔ CLI/SSH continuity** — list and resume existing CLI sessions on SSH hosts from the desktop app ([#118731](https://github.com/anthropics/claude-code/issues/118731)).
- **TUI ergonomics** — one-click copy for code blocks without terminal selection artifacts ([#111869](https://github.com/anthropics/claude-code/issues/111869)).
- **IDE integration** — running sessions as tabs in the VS Code Claude panel ([#99355](https://github.com/anthropics/claude-code/issues/99355), now closed/stale).

## 7. Developer Pain Points

- **Silent configuration overrides**: settings users explicitly disable (e.g., `attribution.pr: ""`) are ignored by the web app (#107892).
- **Remote Control unreliability across restarts**: 4-hour idle timeouts that aren't adjustable (#104361), sessions archived on relaunch (#100114), and archived sessions reappearing (#120816) form a persistent trio of complaints.
- **Billing trust erosion**: disappearing resets (#120099) and a long-running disputed auto-recharge saga (#83062, open since August) keep cost anxiety high.
- **Verification integrity**: the model reporting "tests pass" from stale/piped runs (#104504) and overstating completed work into memory (#120773) undermine confidence in agent self-reporting.
- **Safety guardrail false positives**: domain-wide blocks (#114233) and model-specific `[bio]` stops (#108742) interrupt legitimate workflows with opaque reasoning.
- **Platform gaps**: macOS-only computer use, iOS push failures (#110094), and Windows sandbox/heredoc write failures (#112077) leave non-macOS users behind.

---
*Sources: github.com/anthropics/claude-code — issues and PRs updated 2026-12-27 to 2026-12-28. Comment counts and reactions as reported.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-28

## 1. Today's Highlights

The Rust core continues its rapid alpha cadence with nine `0.181.0-alpha.*` builds in 24 hours, suggesting active stabilization work on the next minor release. Meanwhile, the community is converging on two persistent themes: cloud workspace instability (multiple new `exec-server HTTP 502` reports) and rate-limit/credit accounting disputes on Pro tiers. The TypeScript and Python SDKs saw a large batch of merged improvements (thread steering, per-thread instructions, tool isolation), signaling growing maturity of the programmatic surface.

---

## 2. Releases

Nine pre-release builds shipped in the last 24 hours, all under the `rust-v0.181.0-alpha.*` line (alpha.24 through alpha.32). Release notes are empty boilerplate, but the velocity — roughly one build every ~2.5 hours — indicates active iteration on the core CLI/app-server. No stable release or user-facing changelog was published. Developers on the alpha channel should update cautiously; no breaking changes are documented.

---

## 3. Hot Issues

1. **[#57641](https://github.com/openai/codex/issues/57641)** — Windows 11 browser host unavailable after desktop update. 92 comments, 61 👍. The single hottest issue; a Windows/Brave regression blocking the Browser tool entirely for Pro users.
2. **[#67539](https://github.com/openai/codex/issues/67539)** — "Massive false-positive cybersecurity flags." 30 comments. Safety classifier misfires are blocking legitimate work; representative of a broader trust concern.
3. **[#51675](https://github.com/openai/codex/issues/51675)** — macOS cloud tasks vanish from sidebar after restart. 35 comments. Persistent sync bug affecting Desktop session continuity.
4. **[#71248](https://github.com/openai/codex/issues/71248)** — Codex Cloud cannot resume workspace after exec-server HTTP 502. Opened yesterday, already 18 comments. Part of a cluster of cloud outages this week.
5. **[#61773](https://github.com/openai/codex/issues/61773)** — Request for authenticated exact-thread wake-up API. 22 comments. Multi-agent relay builders need a supported way to wake idle Desktop threads.
6. **[#63924](https://github.com/openai/codex/issues/63924)** — Linux app-server inherits `NoNewPrivs`, blocking `sudo` in Full access. 20 comments, 10 👍. A sandbox-permission leak that contradicts the "Full access" promise.
7. **[#69145](https://github.com/openai/codex/issues/69145)** — `/plugins` disconnects TUI when catalog exceeds 128 MiB. 19 👍. High-signal CLI stability bug with a clear repro.
8. **[#52039](https://github.com/openai/codex/issues/52039)** — Promotional credits depleted while weekly allowance remained. 14 comments. Billing-metering discrepancy on Pro 200.
9. **[#70780](https://github.com/openai/codex/issues/70780)** — Claims of ~90% less reasoning / 67% less output per request on Astra 6.3. 5 comments. Part of a rising chorus about model-quality regressions.
10. **[#71245](https://github.com/openai/codex/issues/71245)** — Codex Cloud loses exec-server access with no offline export for uncommitted files. New. Data-loss risk is the headline concern.

---

## 4. Key PR Progress

All notable PRs below were merged/closed on 2026-12-27 (via `copyberry[bot]`). They cluster around SDK ergonomics.

1. **[#71230](https://github.com/openai/codex/pull/71230)** — TypeScript SDK: `ActiveTurn.steer()` lets callers correct a running turn without starting a new one.
2. **[#71229](https://github.com/openai/codex/pull/71229)** — TypeScript SDK: per-thread `developerInstructions` for consistent review formatting.
3. **[#71227](https://github.com/openai/codex/pull/71227)** — TypeScript SDK: local thread tags plus `deleteThread(id, { confirm: true })`.
4. **[#71222](https://github.com/openai/codex/pull/71222)** — Python SDK: `stream_text()` now raises `TurnFailedError` instead of ending silently on failure.
5. **[#71221](https://github.com/openai/codex/pull/71221)** — Python SDK: shared reader-writer lock (`lock.read/write`) for concurrent tools.
6. **[#71220](https://github.com/openai/codex/pull/71220)** — Python SDK: `isolated_tools.run()` to restrict a turn to caller-supplied functions only.
7. **[#71218](https://github.com/openai/codex/pull/71218)** — Python SDK: experimental mid-turn `set_model()`.
8. **[#71143](https://github.com/openai/codex/pull/71143)** — TypeScript SDK: `listThreads()` with directory filtering and rename support.
9. **[#71139](https://github.com/openai/codex/pull/71139)** — Python SDK: expose Python functions as thread-scoped tools.
10. **[#71239](https://github.com/openai/codex/pull/71239)** — exec-server: checked binary file downloads over Noise connections (avoids full-file base64 buffering).

---

## 5. Hot Discussions

### Ideas
- **[#69161](https://github.com/openai/codex/discussions/69161)** — Content-hashed project trust for `.codex/config.toml`, plus cross-tool config protection inside `workspace-write`.
- **[#66171](https://github.com/openai/codex/discussions/66171)** — Hierarchical projects with instruction inheritance and reusable policies.
- **[#71252](https://github.com/openai/codex/discussions/71252)** — Feature request: separate behavioral profiles for ChatGPT vs Codex with shared project knowledge.

### Q&A
- **[#66591](https://github.com/openai/codex/discussions/66591)** — *(Answered, 41 comments)* Building a reliable autonomous engineering team combining Claude Code and Codex.
- **[#71097](https://github.com/openai/codex/discussions/71097)** — Supported way to sync external messages (e.g. WhatsApp) into a specific desktop conversation?
- **[#67329](https://github.com/openai/codex/discussions/67329)** — Astra pelican test round 2: where did the extra 1,358 input tokens come from?

### Show and tell
- **[#70421](https://github.com/openai/codex/discussions/70421)** — *Dogflooded v1.8.0*, zero-dependency MCP server for AST slicing and context compression.
- **[#19819](https://github.com/openai/codex/discussions/19819)** — *codex-mobile*: remote-control Codex from Discord.
- **[#66922](https://github.com/openai/codex/discussions/66922)** — *Teleharness*: self-hosted web UI + mobile PWA for local Codex CLI sessions (MIT).
- **[#70813](https://github.com/openai/codex/discussions/70813)** — *loadcap*: sharing a build queue across Codex sessions to avoid RAM exhaustion.
- **[#70940](https://github.com/openai/codex/discussions/70940)** — *Codex Ultracode*: parallel, independently verified agents inside Codex.

---

## 6. Feature Request Trends

- **Multi-agent / handoff primitives** — Thread wake-up APIs ([#61773](https://github.com/openai/codex/issues/61773)), steering running turns ([#71230](https://github.com/openai/codex/pull/71230)), and cross-tool state sharing ([#70845](https://github.com/openai/codex/discussions/70845)) dominate. Users want Codex to be a *coordination layer*, not just a single agent.
- **Context & memory management** — Detached effective-context forks ([#38091](https://github.com/openai/codex/issues/38091)), local compaction robustness ([#70864](https://github.com/openai/codex/issues/70864)), and context gauges ([#58735](https://github.com/openai/codex/discussions/58735)).
- **Sandbox/config hardening** — Requests to extend `workspace-write` protections to *other tools'* config files and nested `.git` dirs ([#70365](https://github.com/openai/codex/issues/70365), [#69161](https://github.com/openai/codex/discussions/69161)).
- **SDK parity & observability** — Continuing stream of merged PRs adding MCP status, thread listing, and structured error handling to Python/TypeScript SDKs.
- **Mobile / remote control** — A large fraction of Show-and-tell posts are self-hosted phone interfaces to local Codex sessions.

---

## 7. Developer Pain Points

1. **Cloud workspace instability** — A visible cluster of `exec-server HTTP 502` reports on 2026-12-27 ([#71248](https://github.com/openai/codex/issues/71248), [#71245](https://github.com/openai/codex/issues/71245), [#71286](https://github.com/openai/codex/issues/71286)) with no offline export for uncommitted files. Perceived data-loss risk is the sharpest edge.
2. **Rate-limit & credit accounting** — Recurring complaints that weekly allowances deplete far faster than expected ([#52039](https://github.com/openai/codex/issues/52039), [#70378](https://github.com/openai/codex/issues/70378), [#70780](https://github.com/openai/codex/issues/70780)). Users want transparent, per-request token breakdowns.
3. **False-positive safety classifiers** — Repeated `cyber_policy` / cybersecurity blocks on benign work ([#67539](https://github.com/openai/codex/issues/67539), [#70439](https://github.com/openai/codex/issues/70439)). No visible appeal path.
4. **Cross-device sync drift** — Desktop, web, and mobile sessions diverge ([#48490](https://github.com/openai/codex/issues/48490), [#60941](https://github.com/openai/codex/issues/60941), [#51675](https://github.com/openai/codex/issues/51675)).
5. **Sandbox/permission inconsistencies** — `NoNewPrivs` blocking sudo in Full access ([#63924](https://github.com/openai/codex/issues/63924)); browser URL policy gaps ([#46944](https://github.com/openai/codex/issues/46944)).
6. **CLI streaming & TUI robustness** — Long stalls before streaming ([#64325](https://github.com/openai/codex/issues/64325)) and `/plugins` disconnects ([#69145](https://github.com/openai/codex/issues/69145)) undermine trust in the terminal experience.

---

*Generated from github.com/openai/codex activity windowed to 2026-12-27/28. Pre-release builds carry no changelog; treat alpha cadence as indicative of in-progress work only.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-28

## 1. Today's Highlights

No new releases landed today, but the issue tracker remains highly active with 50 issues and 47 PRs updated in the last 24 hours. The dominant theme is **subagent reliability and orchestration** — several p1 bugs report that subagents hide failures behind "GOAL success" verdicts, and the browser subagent has its own recovery/resilience gaps. Alongside that, a wave of community-submitted PRs targets long-standing quality-of-life fixes: settings symlink preservation, `.env` corruption, terminal RTL rendering, token estimation for CJK text, and shell history navigation.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS reported as GOAL success** (p1, 14 comments, 👍2)
   The most-discussed issue today: `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` even when it hit the turn limit before doing any analysis. This masks interruptions from both users and orchestration logic — a serious correctness/observability bug for anyone relying on subagent verdicts.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** (p2, 9 comments)
   Proposes leaning into Gemini 3's native bash affinity by allowing chained POSIX tools (`grep`, `cat`, `sed`, `awk`) under a lightweight OS sandbox rather than heavy per-command approval. A strategic bet on model-native workflows that has drawn sustained maintainer attention.

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — browser_agent session takeover / lock recovery** (p3, 8 comments)
   `BrowserManager.ts` fails fast on locked browser profiles (persistent session mode, orphaned processes) instead of recovering. Requested enhancement would auto-take-over sessions — a common friction point in real workflows.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and codebase mapping** (p2, 7 comments)
   EPIC investigating whether AST-aware tools reduce wasted turns from misaligned reads and token noise. Ties into sibling issues [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) and [#22747](https://github.com/google-gemini/gemini-cli/issues/22747) exploring tilth/glyph/AST-grep.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini doesn't use skills and subagents enough** (p2, 7 comments)
   Anecdotal but widely relatable: the model ignores available skills ("gradle", "git") unless explicitly instructed, even when highly relevant. Undermines the value of the whole subagent/skill investment.

6. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — browser subagent fails on Wayland** (p1, 5 comments, 👍1)
   Browser agent terminates with GOAL despite failure on Wayland sessions. Linux users are disproportionately affected; paired with #22232, this signals browser tooling needs hardening.

7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model creates tmp scripts in random spots** (p2, 4 comments)
   When restricted to shell execution, the model scatters edit scripts across directories, creating cleanup overhead before commits. Highlights the tension between shell-only policies and workspace hygiene.

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive commands** (p2, 4 comments, 👍1)
   The model occasionally reaches for `git reset`/`--force` when safer alternatives exist, and mishandles DB/resource modification. A safety-adjacent concern with clear user demand for guardrails.

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (p2, 3 comments)
   Registering too many tools (the report says >400, title says >128) causes API 400s. As MCP servers multiply, smarter tool scoping becomes essential for power users.

10. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741) — Backgroundable local agents (Ctrl+B)** (p3, 1 comment, 👍2)
    Small ask, strong signal: send subagents to the background for non-blocking exploration/build/lint. The 👍 ratio (2 of 1 commenter) shows appetite for parallel agent workflows.

## 4. Key PR Progress

1. **[#31103](https://github.com/google-gemini/gemini-cli/pull/31103) — chore(deps): 66 npm dependency updates** (size/xl)
   Large automated bump including `simple-git` 4.0.2→4.3.0 and MCP SDK updates. Supersedes the closed #31011; worth watching for regressions given the breadth.

2. **[#31089](https://github.com/google-gemini/gemini-cli/pull/31089) — Preserve settings.json symlink on save** (size/s)
   Fixes #31086: `writeAtomicSync` now resolves symlinked paths to their target, so dotfiles-managed `~/.gemini/settings.json` no longer silently goes stale. A classic "atomic write vs. symlink" footgun.

3. **[#31102](https://github.com/google-gemini/gemini-cli/pull/31102) — Preserve .env content when updating extension settings** (size/m)
   `gemini extensions config --scope workspace` currently rewrites `.env` from scratch, truncating quoted/backslash/`#` values and dropping comments. This fix prevents silent secret corruption.

4. **[#31099](https://github.com/google-gemini/gemini-cli/pull/31099) — Fix non-ASCII token estimation cliff** (size/s)
   `estimateTextTokens` treats everything as ASCII above 100k chars, so 100,001 CJK characters estimate at ~25k tokens vs. 150k for 100,000. A sharp discontinuity fix for multilingual/large-context users.

5. **[#31098](https://github.com/google-gemini/gemini-cli/pull/31098) — Scope compression truncation files to session**
   Truncated tool-output files collide across sessions in the same project (counter restarts per process), overwriting full outputs. Session-scoped filenames restore data integrity after resume.

6. **[#31095](https://github.com/google-gemini/gemini-cli/pull/31095) — Preserve whitespace in custom command args**
   Multiline Python functions passed to custom commands were flattened before `{{args}}` substitution. Indentation/line breaks/tabs are now preserved across user, workspace, and extension commands.

7. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) — Configurable per-tool-call timeout** (help wanted)
   Adds `tools.callTimeout` (seconds, default 0 = disabled) to bound individual tool executions, firing the abort signal and returning a recoverable `TOOL_CALL_TIMEOUT`. Addresses hanging tools that stall agent loops.

8. **[#31090](https://github.com/google-gemini/gemini-cli/pull/31090) — Sandbox `__write` path validation** (status/need-issue)
   The read-only classifier vouched for `__write` without checking its target path — a sandbox escape vector. This PR closes the asymmetry with `__read`. Security-relevant.

9. **[#30956](https://github.com/google-gemini/gemini-cli/pull/30956) — Wrap MCP resource_link blocks as untrusted_context**
   Extends prompt-injection boundaries to MCP `resource_link` content, matching existing handling of text and embedded resources. Important hardening as MCP usage grows.

10. **[#31087](https://github.com/google-gemini/gemini-cli/pull/31087) — Fix Urdu/Arabic RTL line-wrap ordering**
    Reproduced on Windows Terminal: disconnected letters and misplaced English tokens in wrapped RTL responses. A visible correctness issue for Arabic/Urdu speakers.

Honorable mentions: **[#31088](https://github.com/google-gemini/gemini-cli/pull/31088)** (reject `Infinity` in a2a-server settings schema), **[#31084](https://github.com/google-gemini/gemini-cli/pull/31084)** (`tools.exclude` command-argument form never matched), **[#30946](https://github.com/google-gemini/gemini-cli/pull/30946)** (shell history requires two Up presses), and **[#30862](https://github.com/google-gemini/gemini-cli/pull/30862)** (clear scrollback on `/clear`).

## 5. Hot Discussions

No discussion data was provided for this window.

## 6. Feature Request Trends

Distilled from today's issue activity, the most-requested directions are:

- **Subagent orchestration & visibility**: backgrounding (#22741), shared memory/parallel collaboration (#18287), trajectory sharing via `/chat share` (#22598), persistent file-based task tracking replacing WriteToDo (#18836), and subagent eval strategy (#22601).
- **Resilience & recovery**: browser session takeover (#22232), subagent recovery semantics (#22323), and less aggressive destructive-command behavior (#22672).
- **Context efficiency**: AST-aware reads/search/mapping (#22745, #22746, #22747) and "Tactful Extraction" for surgical reads (#19561) to cut the ~36.6k-token/turn baseline.
- **Self-awareness & guideability**: the agent should know its own CLI flags, hotkeys, and skills well enough to guide users and invoke skills proactively (#21432, #21968).
- **Sandboxing without sacrificing bash-native workflows**: zero-dependency OS sandboxing with intent routing (#19873).
- **Ecosystem/registry polish**: extension gallery metadata issues (#31100) and discovery via `settings.json` (#18285).

## 7. Developer Pain Points

- **Failures masquerading as success.** Subagents reporting `GOAL`/`success` when they timed out or errored (#22323, #21983) erodes trust in agent verdicts and breaks downstream orchestration.
- **Workspace hygiene and safety.** Scattered tmp scripts (#23571), excessive use of `git reset`/`--force` (#22672), and unpredictable file writes create cleanup burden and risk.
- **Tool sprawl hits API limits.** 400 errors past 128–400 registered tools (#24246) penalize MCP-heavy setups; developers want automatic scoping.
- **Silent data corruption in config handling.** Symlinked `settings.json` going stale (#31089), `.env` truncation on extension config (#31102), and cross-session truncation-file collisions (#31098) are all quiet failure modes that bite after the fact.
- **Platform-specific breakage.** Wayland browser agent failures (#21983), RTL rendering bugs (#31087), and Cloud Shell Lab Account errors (#18062) fragment the experience across environments.
- **Plugin/skill discoverability.** Skills and subagents exist but aren't invoked when relevant (#21968), making the feature investment feel invisible in practice.
- **Dependency churn.** Two consecutive 66-package npm bumps (#31011 closed, #31103 open) signal ongoing maintenance load and regression risk for a fast-moving codebase.

---
*Generated from GitHub activity on google-gemini/gemini-cli for 2026-12-28. Issue/PR timestamps reflect upstream data.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-28

## 1. Today's Highlights

The repository saw no new releases or pull requests in the last 24 hours, but issue activity remained steady with six updated threads spanning platform-specific bugs, session management, and the desktop app. Windows-specific networking and path handling issues continue to dominate the backlog, alongside a fresh report of an idle-resumed chat failing to restart its stdio MCP server. Notably, several items remain untouched by maintainers (zero comments, zero reactions), suggesting triage lag on newer reports.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

All six issues updated today are summarized below (the dataset only returned 6, so fewer than 10 are highlighted):

1. **[#5580](https://github.com/github/copilot-cli/issues/5580)** — *Windows sandbox blocks direct TCP connection despite allowlist* ([area:permissions, area:platform-windows])
   Copilot CLI 1.0.109 on Windows rejects a TCP connection to an internal Nexus server with `SocketErrorCode: AccessDenied` (Windows error 10013), even with hostname and resolved IP allowlisted. **Why it matters:** This is a hard blocker for enterprise users relying on internal artifact proxies—sandbox allowlisting is fundamental to adoption in locked-down environments. 6 comments indicate active community troubleshooting, though zero 👍 suggests frustration without a clear workaround.

2. **[#5737](https://github.com/github/copilot-cli/issues/5737)** — *Normalize Windows extended-length paths (`\\?\` prefix) in session working directory and sessions list* ([area:sessions, area:platform-windows])
   The Sessions tab and `/resume` picker display the same folder in two forms (`D:\Sources\Repo` vs `\\?\D:\Sources\Repo`) depending on session origin. **Why it matters:** Cosmetic on the surface, but it breaks folder search, relevance grouping, and `--cwd` filtering—directly degrading session resumption workflows on Windows. 2 comments; no reactions.

3. **[#5863](https://github.com/github/copilot-cli/issues/5863)** — *Plugin's stdio MCP server not started when idle-unloaded chat resumes* ([triage])
   In the desktop app, hooks run on resume but the local stdio MCP server process isn't relaunched, leaving the tool list empty. **Why it matters:** This is a silent failure mode for MCP-dependent plugins—users see hooks firing and assume the plugin is healthy, while tools are silently unavailable. Filed yesterday with no maintainer response yet.

4. **[#5862](https://github.com/github/copilot-cli/issues/5862)** — *Agent stalls mid-task in Automate flow* ([triage:needs-human], Portuguese)
   A user reports 3+ hours attempting to build an Automate flow; the agent stops mid-construction and returns nothing, with credits reportedly lost. **Why it matters:** Agent reliability during long-running tasks is a core trust issue, and the credit-loss complaint adds a billing dimension. Tagged `needs-human` with no engagement yet.

5. **[#5861](https://github.com/github/copilot-cli/issues/5861)** — *Issues assigned to me don't appear in the Issues tab* (v1.0.129)
   CLI-created and self-assigned issues fail to surface in the CLI Issues tab. **Why it matters:** A basic workflow visibility gap—if the CLI can't reflect assignment state, it undermines the "stay in the terminal" value proposition. No comments or reactions yet.

6. **[#5859](https://github.com/github/copilot-cli/issues/5859)** — *`/diff`: open current file in external editor and return to review* ([area:input-keyboard, area:terminal-rendering])
   Request to let users jump from `/diff` into an external editor for context or quick fixes, then return without losing review position. **Why it matters:** `/diff` is a flagship review surface; friction in the review→edit→review loop is a common pain point for terminal-based AI workflows. No engagement yet.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

Distilled from the issues updated today:

- **Windows platform parity** — Two of six issues (#5580, #5737) target Windows-specific defects in sandboxing and path normalization, reinforcing a pattern of Windows trailing other platforms in polish.
- **Session lifecycle robustness** — Requests and bug reports around `/resume`, session working directories, and idle unloading (#5737, #5863) point to demand for predictable session state across suspend/resume.
- **Deeper editor integration** — #5859 signals appetite for tighter coupling between CLI review surfaces and external editors, rather than forcing users out of the tool.
- **Issues/workflow integration** — #5861 reflects ongoing demand for the CLI to be a faithful window into GitHub Issues state.

## 7. Developer Pain Points

- **Silent failures erode trust** — The MCP server that doesn't restart (#5863) and the agent that stalls without output (#5862) share a pattern: the tool appears to be working (hooks fire, process runs) but produces nothing. These are the hardest classes of bugs to debug without instrumentation.
- **Enterprise networking friction** — Sandbox allowlists failing on Windows (#5580) block adoption in corporate environments where internal endpoints are mandatory.
- **Lost work and credits** — The credit-loss complaint in #5862 highlights a billing/UX gap when agents fail mid-task; there's no visible recourse for users.
- **Low maintainer engagement on new reports** — Four of six issues updated today have zero comments, and two carry `triage`/`needs-human` tags, suggesting a growing triage backlog as the project scales.

---
*Generated from github.com/github/copilot-cli activity on 2026-12-28. Issue counts reflect only items updated in the last 24h.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-28

## Today's Highlights

No releases landed in the last 24 hours, but the issue tracker stayed busy: **50 issues** and **50 PRs** saw activity, with a long tail of November PRs from the automated cleanup bot finally being closed. The dominant themes remain **shell/permission safety** (a Windows recursive-delete bug and a silently ignored `external_directory` ask rule), **compaction correctness** (dropped images, livelocks on small-context models), and **desktop reliability** (watchdog kills, PTY stalls, session grouping). A notable cluster of new TUI/desktop feature PRs (model mentions, i18n, Docker tags) suggests maintainers are clearing the backlog before the new year.

---

## Releases

None in the last 24 hours.

---

## Hot Issues

1. **[#37564] [FEATURE]: "Auto mode" LLM model classifier auto-approval for permissions** — [link](https://github.com/anomalyco/opencode/issues/37564)
   The highest-engagement open issue this cycle (14 comments, 74 👍). Proposes an LLM-driven classifier to auto-approve permission prompts, explicitly citing parity with other agentic tools. High community demand; still under design discussion.

2. **[#58354] [reproduced] Shell tool output with NUL bytes bricks the session** — [link](https://github.com/anomalyco/opencode/issues/58354)
   OpenAI-compatible providers (here `venice/z-ai-glm-5-3-flash`) reject strings containing NUL bytes with a 400. A single tool output can poison the whole session. Reproduced and tracked as high-impact for provider compatibility.

3. **[#76652] [CLOSED] acp-proxy `UND_ERR_SOCKET` after idle via OpenChamber 2.12.1** — [link](https://github.com/anomalyco/opencode/issues/76652)
   Idle-timeout socket resets tied to the OpenChamber plugin update. Follow-up [#76735](https://github.com/anomalyco/opencode/issues/76735) narrows it to the plugin's acp-proxy, not OpenCode itself. Closed but flagged for regression awareness.

4. **[#66771] Shell permission scanner misses nested-shell quote mangling — recursive drive-root delete** — [link](https://github.com/anomalyco/opencode/issues/66771)
   On Windows PowerShell 5.1, a model-generated `cmd /c "rmdir /s /q \"$p\""` bypasses the permission scanner and can execute a recursive delete of the drive root. Serious safety issue; needs parser-level fix.

5. **[#64080] Shell calls stall ~5s on failed PTY daemon reconnect** — [link](https://github.com/anomalyco/opencode/issues/64080)
   Every `shell` tool call pays a fixed ~5s penalty because PTY daemon reconnection is re-attempted on every call instead of latching to the fallback. Repro-simulated; impacts perceived responsiveness on macOS.

6. **[#69738] [CLOSED] Assistant messages intermittently drop spaces between words** — [link](https://github.com/anomalyco/opencode/issues/69738)
   Tokens fuse (`"Restatingtheclose-outcleanly"`) while tool-written files stay intact. Closed, but a real usability hit for long-form replies.

7. **[#66826] Compaction drops unconsumed tool-result images → repeated image reads** — [link](https://github.com/anomalyco/opencode/issues/66826)
   Background summary + `<recent-context>` serialization silently discards images, causing models to re-read the same assets repeatedly. A correctness/cost issue for vision-heavy workflows.

8. **[#69634] Compaction "Nothing to compact yet" hard-aborts turn and livelocks** — [link](https://github.com/anomalyco/opencode/issues/69634)
   Triggered by small local-model context windows (llama.cpp OpenAI-compatible). Auto-compaction aborts the turn, and the session livelocks. Notable for local-model users.

9. **[#76138] Watchdog kills stalled-but-alive local server after 3×2s timeouts** — [link](https://github.com/anomalyco/opencode/issues/76138)
   Desktop kills the service, discards PTY handoff, and writes no persisted log line on Windows, then resumes all sessions unbounded. A serious reliability + observability gap.

10. **[#65290] [severity:high] `external_directory` ask rule loaded but never prompted** — [link](https://github.com/anomalyco/opencode/issues/65290)
    A configured permission rule is visible in effective config but reads outside the location proceed silently. Security-relevant: users believe they're gated when they aren't.

*(Also worth watching: [#66454] `GET /api/vcs` cold-boots every project and its MCP servers; [#42670] TUI prompt/steer subagents; [#55035] sessions unresumable after directory removal.)*

---

## Key PR Progress

1. **[#76746] feat(tui): add model mentions to @ autocomplete** — [link](https://github.com/anomalyco/opencode/pull/76746)
   TUI counterpart to desktop PR #76029. Draft pending design approval — brings parity for `@`-mentioning models.

2. **[#76277] fix(core): keep staged revert boundary when importing a session** — [link](https://github.com/anomalyco/opencode/pull/76277)
   Closes #62022. Session import now writes `info.revert`, so exported sessions with a staged undo round-trip correctly.

3. **[#76744] [CLOSED] fix(ai): align TS and Rust stream event order, raw usage, error route** — [link](https://github.com/anomalyco/opencode/pull/76744)
   Closes #76743. Aligns `@opencode/ai` (TS) and `opencode-ai` (Rust) decoding so the two SDKs behave identically.

4. **[#76742] fix(cli): longer curl installer upgrade deadline** — [link](https://github.com/anomalyco/opencode/pull/76742)
   Closes #65253. The 5-minute cap failed on ~122 MB npm tarballs over slow links; now allows ~6.5+ min transfers.

5. **[#76740] fix(core): reject WAV files with no audio data in `read`** — [link](https://github.com/anomalyco/opencode/pull/76740)
   Closes #76738. Header-only WAVs (0 frames) were being reported as valid media; now validated.

6. **[#76736] [CLOSED] fix(desktop): keep compact session header across plugin slot updates** — [link](https://github.com/anomalyco/opencode/pull/76736)
   Prevents plugin-driven `session.header` refreshes from discarding the settled compact/collapsed state.

7. **[#76729] [CLOSED] fix(desktop): allow local file previews when HOME is under /usr** — [link](https://github.com/anomalyco/opencode/pull/76729)
   Closes #76725. Fixes file:// previews for `/usr/home/<user>` layouts.

8. **[#76730] fix(tui): untrack focus/blur calls inside reactive effects** — [link](https://github.com/anomalyco/opencode/pull/76730)
   Closes #67418. Addresses the TUI hang/100% CPU caused by `focused_editor` listeners reading signals during render.

9. **[#76731] feat(release): add floating v2 Docker tag** — [link](https://github.com/anomalyco/opencode/pull/76731)
   Closes #52326. Adds a stable `v2` tag alongside versioned images for `ghcr.io/anomalyco/opencode`.

10. **[#66581] feat(i18n): add Galician translation for V2** — [link](https://github.com/anomalyco/opencode/pull/66581)
    Supersedes a stale-PR-cleaned predecessor; adds complete `gl` locale coverage.

*(Batch of automated-cleanup PRs closed on 12-27: MCP concurrency [#66842], reverts by transcript seq [#66888], XHTML webfetch [#66871], schema migration re-check [#66865], Code Mode reusable tools [#66836], OpenCode Go settings page [#66829].)*

---

## Hot Discussions

No discussion data was provided in this dataset; section omitted.

---

## Feature Request Trends

- **Permission ergonomics & auto-approval**: The top-voted request (#37564, 74 👍) asks for an LLM-based "Auto mode" classifier; related issues push for smarter permission UX and for fixing silently-ignored `ask` rules ([#65290]).
- **TUI/Desktop parity & extensibility**: Requests to prompt/steer subagents (#42670), let GUI plugins replace left navigation ([#61296]), bind quote-to-composer to a key ([#64634]), and add argument metadata for slash commands ([#59855]).
- **Model/variant control**: Explicit model variant overrides via CLI/config (#64613) and `@`-mention autocomplete (#76746) reflect a desire for finer model selection.
- **Compaction robustness**: Multiple issues (#66826, #69634) target auto-compaction correctness, image handling, and small-context behavior.
- **Localization & syntax coverage**: i18n additions (Galician #66581) and grammar bundling requests (Verilog/SystemVerilog #76720) show demand beyond the default locales/languages.

---

## Developer Pain Points

- **Shell/permission safety**: Windows nested-shell quote mangling (#66771) and unenforced `external_directory` rules (#65290) are the most alarming — the permission layer can be silently bypassed.
- **Provider/payload fragility**: NUL bytes bricking sessions (#58354) and proxy/idle socket resets (#76652, #76735) break OpenAI-compatible and proxied setups.
- **Compaction correctness & cost**: Dropped images (#66826) and livelocks on small local models (#69634) make long sessions unreliable and expensive.
- **Desktop/TUI reliability**: PTY reconnect stalls (#64080), watchdog kills without logs (#76138), orphaned worktree shells (#64317), and cross-device session grouping (#76471) erode trust in the desktop client.
- **Encoding & environment bugs**: Windows CP1252 decoding (#64170), Korean spacing (#76649), and HTTPS_PROXY ignored under Node (#67295) highlight platform-specific friction.
- **Backlog/process friction**: A large tranche of November PRs was closed by the `automated-pr-cleanup` bot on 12-27, suggesting maintainer review latency is a recurring contributor frustration.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-28

## 1. Today's Highlights

A heavy bug-triage day for Pi: 35 issues were updated in the last 24 hours, with the long-running **#10956** (`cacheWarming: "idle"` silently stopping) resurfacing at the top with 25 comments and growing 👍 support (10). Several high-impact agent lifecycle problems — compaction freezes, assistant-tail settlement bugs (**#5886**), and destructive cancelled writes (**#13228**) — dominated the closed-issue queue. On the community side, a new third-party Mac client, **Pippa**, was announced, wrapping `pi --mode rpc` in native SwiftUI.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#10956 — `cacheWarming: "idle"` silently stops** *(OPEN, 25 comments, 👍10)*
   Idle cache warming never fires once an extension handles `turn_end` and the context includes a custom or compaction message. 507 logged `cache_warming_decision` events all at `continuationProbability: 1`, none at 0.15. This is the most-discussed issue today and signals a real correctness bug in the caching subsystem.
   https://github.com/earendil-works/pi/issues/10956

2. **#3200 — Video/audio support in `prompt` RPC** *(OPEN, 20 comments, 👍13)*
   Requests extending the `prompt` command beyond `images` to forward video and audio content to multimodal models (Gemma 4, GPT-4o). Highest-reaction open issue today; clearly a wanted capability.
   https://github.com/earendil-works/pi/issues/3200

3. **#5886 — AgentSession settlement/continuation meta-bug** *(OPEN, 17 comments, 👍4)*
   A cohesive meta-issue for the recurring class of post-run logic bugs where the agent continues from a transcript that is no longer valid. Consolidated by mitsuhiko after running into the same failures repeatedly. Important reference point for anyone touching session lifecycle.
   https://github.com/earendil-works/pi/issues/5886

4. **#13228 — Cancelled edit/write destroys the file** *(CLOSED, 3 comments)*
   In Code Mode, a failing call in a `Promise.all` of edits cancels siblings, and an already-writing sibling ends up as a 0-byte file. Data-loss severity made this a fast close.
   https://github.com/earendil-works/pi/issues/13228

5. **#13757 — Thinking signatures exceed 16 MiB wire limit** *(CLOSED, 2 comments)*
   A transcript with 10,647 `thinkingSignature` fields rendered Chat unloadable with a "over the wire limit of 16777216 bytes" error. Serious UX trap on failed model responses; closed quickly.
   https://github.com/earendil-works/pi/issues/13757

6. **#11921 — `tool_search` ignores direct MCP tools** *(OPEN, fix-available, 4 comments)*
   Direct-exposure MCP tools are declared on every request but never named in the system prompt, so `tool_search` returns "No matching tools found." A fix is reportedly available; worth watching for merge.
   https://github.com/earendil-works/pi/issues/11921

7. **#13758 — Compaction freezes stale `systemMessage` and duplicates updates** *(CLOSED, 1 comment)*
   `appendCompaction()` snapshots the pre-compaction `systemMessage`, then `_prepareRun()` immediately appends a duplicate mid-conversation system update. Relevant to anyone debugging prompt drift across resumes.
   https://github.com/earendil-works/pi/issues/13758

8. **#13752 — Buffered input rejected after slash command turn** *(CLOSED, 2 comments)*
   Pi accepts a second message during a slash command turn, then rejects it with "Agent is already processing." Silent message loss.
   https://github.com/earendil-works/pi/issues/13752

9. **#12507 — Postgres backend for Chord's store** *(OPEN, 3 comments, 👍3)*
   Community request to let Durable run on Postgres via `StoreStorage`, motivated by a real web-based agent harness. A clear signal of growing production deployments.
   https://github.com/earendil-works/pi/issues/12507

10. **#11552 — Recoverable handling of unsupported tool-result image formats** *(OPEN, 4 comments)*
    Validates image MIME types before submission and substitutes a model-visible text fallback rather than sending an invalid image block. Author offers a narrow PR if approved.
    https://github.com/earendil-works/pi/issues/11552

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:

1. **#13737 — `preserve_session` RPC command** *(CLOSED)*
   Adds an RPC command letting a host tell the agent it is hibernating an idle conversation, so extension state survives the sleep. Motivated by gentle-shell-gpui#1431. Closed same day it was opened.
   https://github.com/earendil-works/pi/pull/13737

## 5. Hot Discussions

**Show and tell**
- **#13743 — Pippa: native SwiftUI Mac agent on `pi --mode rpc`**
  A free, MIT-licensed Swift 6 / SwiftUI macOS app built directly on Pi's RPC mode (plus oMLX) covering files, Apple Mail, Calendar, Reminders, Notes, Photos, observable `WKWebView` browsing, and a Touch ID Vault. A notable example of Pi being embedded as a headless agent backend.
  https://github.com/earendil-works/pi/discussions/13743

## 6. Feature Request Trends

- **Multimodal expansion**: Extending `prompt` beyond images to video and audio (#3200) is the clearest capability request.
- **Plugin/platform API surface**: A cluster of Pi Roam requests — replaceable tool cards (#13756), sidebar groups (#13746), image attachment previews (#13755), and Russian translations (#13741).
- **Deployment flexibility**: Plain-HTTP access on trusted private networks (#13754), Postgres backend for Chord (#12507), and plugin build reuse across restarts (#13748) all point to users running Pi in real infrastructure.
- **Built-in browser control for agents (#13477)**: A request to replace MCP-server-plus-custom-code with a first-class browser tool (open URL, read, click, type, scroll, screenshot).
- **Reasoning/streaming tuning (#13747)**: Enabling `sequential_cutoff` reasoning summaries by default for both OpenAI providers, backed by benchmarks.

## 7. Developer Pain Points

- **Agent session lifecycle fragility** is the dominant theme: the #5886 meta-issue, stale `systemMessage` on compaction (#13758), settlement bugs in #10956, and subagent UI showing "still running" after completion (#13607) all stem from post-run state handling. This is the top thing to harden.
- **Silent data loss**: cancelled writes truncating files to 0 bytes (#13228), rejected buffered input after slash commands (#13752), and a 16 MiB wire limit rendering Chat unloadable (#13757). All three are high-severity, low-warning.
- **Pi Roam plugin-development friction**: built-in contracts refused as "outside the plugin's root" (#13690), and broken imports of `/v1/server/secrets` and `/v1/sessions` when a plugin repo has its own `node_modules` (#13753). Notably both were resolved quickly, plus a docs gap where the NPM package omits `docs/base.md` (#13751).
- **CJK / non-ASCII rendering** (#13742) and slow cold opens of long sessions after subagent-cost changes (#13739) round out the platform-quality complaints.

*No releases or discussion activity beyond #13743 in this window; the PR queue was minimal, so PR coverage is complete rather than truncated.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-28

## 1. Today's Highlights

The project shipped its latest nightly (`v0.32.0-nightly.20261227`), with test hardening continuing around the Managed Agent transport layer. CI stability remains the dominant theme this week: the top four most-commented issues are all auto-filed main-branch CI failures, several of which have now been closed. On the feature side, momentum is clearly building around **Managed Git**, **Managed Agent session resilience**, and **Web Shell UX polish**, with a large cluster of PRs from `wenshao` and `doudouOUC` landing in the same window.

---

## 2. Releases

**`v0.32.0-nightly.20261227.86ebe1c4`** (release branch `release/v0.32.0-nightly.20261227.86ebe1c4`)

Changes in this nightly are test-focused:
- `test(serve)`: pinned conflict-recovery classification for the member `send_message` funnel (PR [#22549](https://github.com/QwenLM/qwen-code/pull/22549)).
- Additional `test(manag…)` entries were truncated in the release notes.

No user-facing feature changes are documented in this nightly. Standard nightly caveats apply — expect churn ahead of the 0.32.0 cut.

---

## 3. Hot Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) — Main CI failed: Qwen Code CI (338 comments, CLOSED)**  
   The single highest-traffic issue in the repo. Auto-filed by the dev bot, long-lived, and now closed after the tip run passed. Highlights how noisy the CI failure funnel has become.

2. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783) — Main CI failed: E2E Tests (319 comments, OPEN)**  
   The E2E suite's equivalent of the above, still open. The sheer comment volume signals repeated flake-and-rerun cycles rather than a single root cause.

3. **[#21246](https://github.com/QwenLM/qwen-code/issues/21246) — Managed Agent gate: `ManagedExtensionTransportTest.concurrent409Retries…` (92 comments, CLOSED)**  
   A concurrency-sensitive failure in the Managed Agent transport, specifically around 409 retries clobbering newer confirmed epochs. Closed, but representative of the flakiness class the team has been chasing.

4. **[#21381](https://github.com/QwenLM/qwen-code/issues/21381) — Main CI failed: Managed Agent gate (35 comments, CLOSED)**  
   Another Managed Agent gate failure with no test identifier — showing the bot's triage heuristics still struggle to attribute failures.

5. **[#22686](https://github.com/QwenLM/qwen-code/issues/22686) — `src/process-env-guard.test.ts` env-expression guard (34 comments, CLOSED)**  
   A `process.env` policy test that enforces only documented process-scoped expressions. Interesting because it's a guard test failing, i.e. someone added an undocumented env access — a real developer-experience signal.

6. **[#15750](https://github.com/QwenLM/qwen-code/issues/15750) — Stage F residual fault-gate cells from FG6–FG13 (22 comments, OPEN, `status/ready-for-agent`)**  
   A carry-over tracker for multi-agent fault-injection test coverage. Long-running (opened 2026-10-28) and explicitly agent-ready — a good candidate for community contribution.

7. **[#14203](https://github.com/QwenLM/qwen-code/issues/14203) — Request-tail memory catalog forces full prompt re-process on hybrid models (6 comments, 2 👍, OPEN)**  
   A genuinely user-impacting performance bug: the auto-memory catalog is re-injected at the prompt tail every turn, invalidating KV cache on llama.cpp/Ollama hybrid models. This is the kind of issue that quietly burns tokens and latency for self-hosted users.

8. **[#22798](https://github.com/QwenLM/qwen-code/issues/22798) — Auto Mode Stage 1 classifier intermittently fails with local OpenAI-compatible models (3 comments, OPEN)**  
   Auto Mode's safety classifier breaks with locally hosted models behind Unsloth Studio's OpenAI-compatible API. The reporter even tested a JSON-schema compatibility fix — high-value for the local-model crowd.

9. **[#22718](https://github.com/QwenLM/qwen-code/issues/22718) — `buildLegacyRelevantAutoMemoryPrompt` injects `doc.description` unbounded (3 comments, CLOSED)**  
   A single YAML frontmatter field can bloat prompts by 50k–100k+ tokens. Closed quickly, but exposes a missing length cap in the memory recall path.

10. **[#22741](https://github.com/QwenLM/qwen-code/issues/22741) — Built-in diff-remember for files changed on disk (3 comments, OPEN, `need-discussion`)**  
    Proposes automatically notifying the model when the user edits a file externally, so agents don't operate on stale content. A small feature with outsized impact on real-world edit-agent workflows.

---

## 4. Key PR Progress

1. **[#22806](https://github.com/QwenLM/qwen-code/pull/22806) — fix(managed-agent): Limit Session reads that ask a silent Harness**  
   Stops Hosted Session opens from hanging 30 seconds after a Harness crash by bounding the wait to two seconds. Directly improves perceived reliability of Managed sessions.

2. **[#22789](https://github.com/QwenLM/qwen-code/pull/22789) — feat(serve): standalone Managed Git engine for branch and remote changes**  
   A local Git refs worker supporting branch/worktree/remote reads, branch switching and creation, and conditional remote mutation with read-only predictions. Foundational for the Managed Git feature cluster.

3. **[#22786](https://github.com/QwenLM/qwen-code/pull/22786) — feat(managed-agent): platform packages on every new Session**  
   Lets operators inject deployment-specific extension packages into every Hosted Session via `QWEN_MANAGED_AGENT_PLATFORM_PACKAGES_FILE`. Fleet-management primitive for self-hosted deployments.

4. **[#22790](https://github.com/QwenLM/qwen-code/pull/22790) — feat(managed-agent): dynamic host model catalog + session context sync on switches**  
   Tenant-scoped runtime model catalog with synchronized context accounting across model switches. Important for anyone routing sessions between models mid-conversation.

5. **[#21206](https://github.com/QwenLM/qwen-code/pull/21206) — feat(serve,sdk,web-shell): bounded daemon log viewer in Diagnostics**  
   Read-only, bounded daemon log tail exposed in the Web Shell Diagnostics view, with matching TS SDK support. Fills a real debugging gap for daemon users.

6. **[#22797](https://github.com/QwenLM/qwen-code/pull/22797) — feat(web-shell): snapshot-bound changes for eligible Managed sessions**  
   Adds a read-only Session changes panel to the Git dialog, scoped to explicitly eligible worktrees, with downloads bound to the displayed snapshot.

7. **[#21623](https://github.com/QwenLM/qwen-code/pull/21623) — feat(serve): launch external ACP subagents on Windows without a shell**  
   Windows users can now start external ACP subagents (including `claude-code`) via native executables or standard npm/pnpm Node launchers, without shell invocation. Meaningful Windows parity fix.

8. **[#22677](https://github.com/QwenLM/qwen-code/pull/22677) — feat(settings): warn about legacy command hook timeouts at startup**  
   Surfaces millisecond-style hook timeouts (e.g. `1500` → `1.5s`) with file path and equivalent seconds. Small but high-quality migration ergonomics.

9. **[#22783](https://github.com/QwenLM/qwen-code/pull/22783) — feat(cli): offline Managed H2 backup and restore**  
   Adds `--managed-data-dir` to encrypted directory backup/restore so a stopped Managed H2 installation can be moved with its identity and runtime credential keys intact.

10. **[#22769](https://github.com/QwenLM/qwen-code/pull/22769) — feat(managed-agent): gate Runtime allocation/reuse on deployment evidence (S4.3b)**  
    A trusted Java host can opt the Runtime Broker into evidence checks against an immutable snapshot before allocation and on reuse. Security-hardening work for multi-tenant runtimes.

---

## 5. Hot Discussions

No Discussions data was provided in the source payload, so this section is omitted.

---

## 6. Feature Request Trends

Distilling from all issues and PRs above, the most-requested directions are:

- **Managed Git integration** — A large cluster of PRs ([#22789](https://github.com/QwenLM/qwen-code/pull/22789), [#22797](https://github.com/QwenLM/qwen-code/pull/22797), [#22799](https://github.com/QwenLM/qwen-code/pull/22799), [#22803](https://github.com/QwenLM/qwen-code/pull/22803), [#22684](https://github.com/QwenLM/qwen-code/pull/22684)) is building branch/remote discovery, session-bound change views, PR previews, and durable Git operation journals. This is clearly the flagship workstream right now.
- **Per-invocation reasoning effort in headless mode** ([#22667](https://github.com/QwenLM/qwen-code/issues/22667)) and **reasoning effort in the status-line JSON** ([#22703](https://github.com/QwenLM/qwen-code/issues/22703)) — automation users want parity with interactive reasoning controls.
- **Better local/self-hosted model support** — Ollama context-overflow detection ([#16331](https://github.com/QwenLM/qwen-code/pull/16331)), Auto Mode classifier compatibility ([#22798](https://github.com/QwenLM/qwen-code/issues/22798)), and hybrid-model prompt caching ([#14203](https://github.com/QwenLM/qwen-code/issues/14203)).
- **Web Shell / Desktop session observability** — live background subagent status ([#13898](https://github.com/QwenLM/qwen-code/issues/13898)), tray task center ([#22529](https://github.com/QwenLM/qwen-code/pull/22529)), and daemon log viewer ([#21206](https://github.com/QwenLM/qwen-code/pull/21206)).
- **Context/token accounting accuracy** — resolution-derived image token estimates ([#17315](https://github.com/QwenLM/qwen-code/issues/17315)) and memory-injection caps ([#22718](https://github.com/QwenLM/qwen-code/issues/22718)).
- **Agent-initiated diff awareness** — the diff-remember request ([#22741](https://github.com/QwenLM/qwen-code/issues/22741)) reflects a broader desire for agents to stay in sync with out-of-band edits.

---

## 7. Developer Pain Points

- **CI flakiness is dominating issue volume.** The top four issues by comment count are all bot-filed main-branch CI failures, several relabeled "no test identified." Between provisional reports, flaky-test deflake issues ([#22747](https://github.com/QwenLM/qwen-code/issues/22747), [#22738](https://github.com/QwenLM/qwen-code/issues/22738)), and rerun threads, a meaningful share of maintainer attention is going to test infrastructure rather than product work. The `Managed Agent gate` in particular has produced a recurring class of concurrency-sensitive failures (`ManagedExtensionTransportTest`, `HostedWorkspaceToolTurnIT`) that may need dedicated fault-injection hardening.
- **Prompt bloat from unbounded metadata.** Multiple issues ([#22718](https://github.com/QwenLM/qwen-code/issues/22718), [#14203](https://github.com/QwenLM/qwen-code/issues/14203)) trace to auto-memory and recall paths injecting raw, uncapped content into every turn — silently inflating cost and breaking KV cache reuse.
- **Windows path and process handling.** [#22580](https://github.com/QwenLM/qwen-code/issues/22580) (host path leakage when paths contain spaces, due to `redactGitPaths` only matching backslash roots) and [#21623](https://github.com/QwenLM/qwen-code/pull/21623) (shell-free subagent launch) show Windows remains a source of rough edges in serve/daemon and subagent execution.
- **Pipeline version-guard gaps.** [#13922](https://github.com/QwenLM/qwen-code/issues/13922) describes Flyway migration checks that only verify version uniqueness — a migration numbered below main's newest passes both checks, then upgraded databases refuse to start. A silent, high-blast-radius CI gap.
- **MCP session recovery.** [#22754](https://github.com/QwenLM/qwen-code/issues/22754) notes that after an MCP server restart, tool calls can fail without triggering session recovery when the local connection still reports connected — an existing gap in state reconciliation.

*Digest generated from `github.com/QwenLM/qwen-code` data current as of 2026-12-28.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*