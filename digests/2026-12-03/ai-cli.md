# AI CLI Tools Community Digest 2026-12-03

> Generated: 2026-12-02 16:43 UTC | Tools covered: 7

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

# AI CLI Tools Ecosystem — Cross-Tool Comparison Report
**Data window: 2026-12-02 → 2026-12-03**

---

## 1. Ecosystem Overview

The AI CLI tooling space has matured into a multi-front competition at the end of 2026, with six significant projects each operating on a distinct strategy: Anthropic's Claude Code and OpenAI's Codex are scaling agentic autonomy and enterprise collaboration, while Google's Gemini CLI, GitHub Copilot CLI, Qwen Code, OpenCode, and Pi pursue provider breadth, self-hosting, and deployment flexibility. A clear pattern has emerged: **feature velocity has shifted from raw capability (tool calls, code generation) to operational concerns** — permission systems, session identity, MCP lifecycle management, and billing/usage metering now dominate issue trackers across all six projects. Simultaneously, several projects are experiencing credibility friction around *silent failures*: plugins, configs, and sandbox policies that report success while doing nothing — a recurring theme from Claude Code to Gemini CLI to Copilot CLI. The competitive differentiation is now less about the model and more about **trust, control, and reliability at the edge cases** (Windows, enterprise auth, multi-agent coordination).

---

## 2. Activity Comparison

| Tool | Issues (updated in window) | PRs (updated in window) | Discussions | Release Status |
|------|-----------|-----------|-------------|----------------|
| **Claude Code** | ~12 hot issues (high engagement) | 2 (1 open, 1 closed) — *PR throughput near zero* | N/A (no data provided) | ✅ v2.1.334 stable (minor: `/model` search, Windows `/desktop` Arm) |
| **OpenAI Codex** | 10 hot issues, ~190 👍 on usage-limits cluster | 10 (all CLOSED, bot-authored batch) | ~12 discussions (Ideas, Q&A, Show & tell active) | ✅ rust-v0.173.0 stable + rapid alpha cadence (0.174/0.175) |
| **Gemini CLI** | 10 hot issues (active maintainer triage) | 10 P1/P2 fixes (open + merged) | N/A (no discussion data provided) | ✅ v0.72.0 stable, v0.73.0 nightly ×2 (ACP, Windows fixes) |
| **GitHub Copilot CLI** | 29 issues, 10 featured (several filed 12-02) | 1 (license translation only) | N/A (no data provided) | ✅ v1.0.119 + **six rapid patches** (-0 to -4; OSC 7577 resume) |
| **OpenCode** | 10 hot issues (billing + Windows data-loss dominant) | 10 (active, mixed fix/feat/refactor) | N/A (Issues/PRs only) | ❌ No releases in window |
| **Pi** | 10 hot issues (triage-heavy, p0 security fix) | 10 (bot + human mix; provider expansion PR open) | ~5 active (Ideas + Show & tell) | ❌ No releases in window |
| **Qwen Code** | 50 issues updated (large CI-bot noise share) | 10 substantive + CI fixes | N/A (no discussion data provided) | ✅ v0.29.2 stable + SDK bundle + preview/nightly |

**Legend:** N/A = no data captured for that channel in the supplied digest (not evidence of inactivity). Issues/PRs disabled upstream would be explicitly noted; none were among these six.

**Reading the table:** Release cadence separates into three tiers — **aggressive** (Codex alpha trains, Copilot CLI's six patches/day), **steady** (Claude Code, Gemini CLI, Qwen Code), and **paused** (OpenCode, Pi — both in maintenance/triage mode this window). PR throughput diverges sharply: Codex and OpenCode show real engineering velocity, whereas Claude Code and Copilot CLI show almost *no* community PR traffic, indicating gated/internal contribution models.

---

## 3. Shared Feature Directions

The following requirements recur across **three or more** tool communities — these are ecosystem-level signals, not vendor quirks:

| Direction | Tools Requesting | Specific Needs |
|-----------|------------------|----------------|
| **Session durability & resumability** | Codex (#55485), Copilot CLI (OSC 7577 resume #5637), Gemini CLI (persistent task tracking #18836), OpenCode (session continuity #67787) | First-class job persistence, safe resume after interruption, workspace revalidation, terminal-restart recovery |
| **Multi-agent / subagent orchestration reliability** | Gemini CLI (#22323 false GOAL success, #21409 hangs), Qwen Code (#18776, #18943 remote sub-sessions), Pi (#12770 shared-ModelRuntime lifecycle), Codex (multi-agent #65287, #63861) | Correct success/failure signaling, timeout bounds, shared state across subagents, per-session observability |
| **MCP lifecycle & auth management** | Claude Code (#113431, #113563), Copilot CLI (#4736, #5636, #4773), Pi (#11921, #12749), Gemini CLI (#30550, #30504), OpenCode (#49227 MCP Tasks) | OAuth token expiry/refresh, process reaping, tool discovery reliability, async task extension support |
| **Permission/sandbox trust & transparency** | Claude Code (#94560), Codex (#64039, #61995, #51612), Gemini CLI (#30579), Copilot CLI (#4764, #5628), OpenCode (#67586 data loss) | "Visible policy = effective policy"; approval-scope ergonomics; guardrail enforcement across routes; fail-safe not fail-open |
| **Provider/BYOK compatibility & sampling control** | Copilot CLI (#4950 forced temp=0, #4680 wrong model ID), OpenCode (#65822 Bedrock tool names, #60792 Anthropic fallback), Pi (#12782 Groq strict mode), Qwen Code (#17666 subscription-provider gaps) | Respect user-set sampling params, correct model-ID passthrough, stable conversation identity, graceful degradation on provider edge cases |
| **Config trust (config that actually applies)** | Gemini CLI (#22267, #30585), Claude Code (#83422 silent plugin skip), Copilot CLI (#5440 `.instructions.md` ignored), Pi (#12655 guard bypass) | Silent-apply failure is the top complaint pattern; users demand that enabled config actually loads or hard-fails |
| **Context/usage transparency & cost control** | Codex (#65193 gateway spend), Claude Code (#108246, #110812 Fast/auto-compact), OpenCode (#61356 Context tab redesign, #67583 compaction threshold), Codex (#10628 plan/execute model split) | Turn-level usage visibility, cache accounting, per-mode model config, per-session cost controls |
| **Observability for debugging agents** | Gemini CLI (#22598 `/chat share`, #21763), Qwen Code (#18917), OpenCode (#67799 traces) | Subagent trajectory export, slow-route hotspots, bounded trace retention |

**Cross-cutting insight:** *Silent failure* — config, plugins, permissions, or subagent success that reports OK while doing nothing — is the single most repeated frustration across all six projects. It is the defining trust problem of this generation of tools.

---

## 4. Differentiation Analysis

| Dimension | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|-----------|-------------|-------|------------|-------------|----------|-----|-----------|
| **Primary user** | Enterprise teams, Org-level adopters | Pro subscribers, power users, multi-thread workflows | Google Cloud/enterprise + deep agent experimentation | Enterprise (GitHub/Microsoft stack), BYOK users | Individual devs, self-hosters, Windows-heavy users | Extension developers & embedders | Qwen subscription users, server/self-host | 
| **Feature focus** | Collaboration/sharing (#78537, #113352), SDK headless parity (#109679), desktop surface | Usage/billing model, remote/iOS parity, durable state, TUI ergonomics | Agent orchestration intelligence, AST-aware tooling, sandbox safety | Session persistence, enterprise config controls, MCP reliability | Billing integrity, Windows stability, MCP depth, desktop UI debt | Extension API surface, provider breadth, terminal correctness, supply-chain safety | Multi-agent scalability, CI velocity, tool extensibility (REPL mode), self-hosted server |
| **Technical approach** | Closed/core-internal PRs; issues-only community channel; Bot-gated triage | Bot-authored batch PRs (`copyberry[bot]`); rapid alpha→stable train; Rust CLI | Open nightly→preview→stable pipeline; maintainer-authored fix PRs; ACP protocol work | Six-patch micro-releases/day; OSC 7577 terminal protocol; sandbox hardening | Active human PR stream; JS/TypeScript; Code Mode + psychoscript | Bot+human triage (`robopipi[bot]`); p0 security cadence; stacked provider PRs | Structured CI/CD focus; Java control plane + JS agent (mixed stack); heavy automated test matrix |
| **Contribution model** | Gated/internal (near-zero community PRs) | Automated batch (bot-merged) | Open, maintainer-led | Mostly single maintainer/PR | Open, active community | Mixed bot+human | Open, CI bot noise dominant |
| **Notable differentiator** | Desktop + enterprise org sharing | Aggressive release train + iOS remote | ACP protocol leadership + AST roadmap | OSC 7577 session resume + Microsoft ecosystem | Provider-boundary flexibility + Code Mode | Deep extension/embedding API | Managed Agent multi-replica architecture |

**Key asymmetries:**
- **Claude Code & Copilot CLI** are *product-led* (enterprise/channel-locked, minimal community PR flow).
- **Codex & Gemini CLI** are *release-train-led* (automated velocity, stable semantics per cadence).
- **OpenCode & Pi** are *community-and-extension-led* (real contributor PRs, plugin/API ecosystem emphasis).
- **Qwen Code** is *infrastructure-led* — its center of gravity is CI reliability and horizontal scalability of its Managed Agent server, not the interactive CLI UX.

---

## 5. Community Momentum & Maturity

**By engagement signal (upvotes + comment depth):**
- **Codex** leads raw engagement: #58530 (110 👍), #30408 MCP leak (75 comments, 23 👍), ~190 aggregate upvotes on the billing cluster. It has the most *vocal* user base, likely because its unified-usage change touches every subscriber.
- **Claude Code** shows high per-issue engagement but *thin* aggregate volume (#78537 at 41 👍 is the top item), and its PR channel is essentially inert.
- **OpenCode** has a strong *emotional* signal — the 50-comment card-decline saga (#45278, 36 👍) and Windows data-loss incident indicate deeply invested subscribers, but the billing crisis is eroding trust.
- **Qwen Code's** 50-issue count is inflated by CI-bot noise (multiple threads at 50–200 comments are bot-driven coordination), so its *human* engagement is lower than raw counts suggest.
- **Pi** and **Copilot CLI** show smaller but highly *specialized* communities: Pi's terminal-correctness issue (#10256, 26 comments) is the longest-running thread, and Copilot CLI's triage surge suggests active adoption with early-stage roughness.

**Maturity ranking (subjectively, by issue quality + maintainer responsiveness):**

| Tier | Tools | Rationale |
|------|-------|-----------|
| **Mature, product-led** | Gemini CLI, Codex | Maintainer-authored fix PRs, structured nightly→preview→stable, protocol work (ACP) |
| **Mature, velocity-led** | Copilot CLI, Claude Code | Reliable release cadence + enterprise controls, but contribution gating limits external fix flow |
| **Growing, community-led** | OpenCode, Pi | Real contributor velocity but exposed to billing/security crises that mature pipelines would catch earlier |
| **Scaling infrastructure** | Qwen Code | Best-in-class CI/shutdown discipline ambitions, but CI flakiness currently dominates its tracker |

**Iteration speed:** Codex and Copilot CLI are the fastest movers (alpha trains / six patches per day); Qwen Code and Gemini CLI are steady-and-structuring; Claude Code is steady-and-gated; OpenCode and Pi paused releases this window but are actively merging fixes.

---

## 6. Trend Signals

Five trends carry strategic weight for developers and technical decision-makers:

1. **The "silent success" trust crisis is now the #1 cross-tool pain point.** From Claude Code's enabled-but-uninstalled plugins (#83422), Gemini's false `GOAL` success (#22323), Copilot's `.instructions.md` no-op (#5440), to Pi's guard bypass (#12655) — the failure mode is consistent: *the system says OK and does nothing, or does something different than the UI said*. **Recommendation:** evaluate tools by their *fail-loud* behavior (hard errors on config mismatch, explicit effective-policy display) rather than feature checklists. Teams adopting agentic CLI workflows should add "did it actually do the thing" verification to CI, not trust self-reported completion.

2. **Permission/sandbox trust must be observable, not asserted.** Multiple independent reports (Codex #64039/#61995/#51612, Claude #94560) show UI claiming "Full access" while the effective policy remains `workspace-write`. Safari-mode security theater ends adoption in regulated environments. Expect buyers to demand *effective-policy introspection* as a procurement criterion.

3. **Session state is the new frontier of usability.** OSC 7577 (Copilot), Durable unfinished-work (Codex #55485), persistent task tracking (Gemini #18836), and project-ID stability (OpenCode #57985) all signal that **long-running agents need durable, resumable, and addressable state** — not just a chat scrollback. This is where the next generation of differentiators will be won, especially for teams running parallel agents.

4. **Usage/billing convergence is a subscriber-retention risk.** Codex's ~190-upvote billing backlash (#58530, #58742, #62938) and OpenCode's regional Stripe failure saga (#52958, #67792) prove that **metering changes and payment-failure UX directly drive churn**. For buyers: negotiate usage terms into contracts, and for tool authors: pricing changes should ship with migration tooling, not just announcements.

5. **MCP has become infrastructure — and infrastructure bugs scale with it.** Every major project now has MCP leaks, auth-expiry, or discovery-reliability issues (#30408, #4736, #4773, #113431, #12749). With MCP Tasks/async support on the request list (OpenCode #49227), expect the next wave of differentiation around **MCP lifecycle management, auth refresh, and async task support** — and expect those who solve process reaping on Windows first to win the enterprise desktop segment.

**Bottom line for developers:** Choose the tool by *trust posture and release discipline*, not feature count. Codex and Gemini CLI lead on structured engineering process; Copilot CLI leads on rapid iteration and enterprise protocol integration; OpenCode and Pi offer the richest extension ecosystems at the cost of stability exposure; Claude Code remains the enterprise collaboration play with a gated contribution model; Qwen Code is the scalability/self-hosting bet. Validate any selection against three tests this week: **does config apply loudly, is effective sandbox policy visible, and does a subagent failure surface as failure?** — the tools that pass those are the ones worth committing to.

---
*Data source: six community digests, 2026-12-02 → 2026-12-03. Issue/PR counts reflect the supplied snapshots and undercount total tracker volume; Discussion channels marked N/A had no data captured in-window rather than confirmed inactivity.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-03 · Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by discussion volume)

> Note: PR comment counts were unavailable in the dataset (`Comments: undefined`), so ranking is derived from issue-body references, review activity, and community attention signals. The single most-discussed Skill-related item overall is **Issue #492** (46 comments), which we include here because it directly concerns the Anthropic Skills namespace.

| # | Skill / Item | Functionality | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **[Issue #492 — Namespace Trust Boundary](https://github.com/anthropics/skills/issues/492)** | Meta-issue on community skills shipping under the `anthropic/` namespace | 46 comments, 3 👍. Community skills impersonating official ones → elevated permission risk. Most heavily debated item in the ecosystem. | OPEN |
| 2 | **[PR #1742 — fix(mcp-builder)](https://github.com/anthropics/skills/pull/1742)** | Repairs `mcp-builder` for `mcp>=2.0.0`: `streamablehttp_client` → `streamable_http_client`, custom headers via `create_mcp_http_client` | Breaks every mcp-builder user on the new SDK. Fixes #1668. High-impact API migration. | OPEN (since 2026-09) |
| 3 | **[PR #1298 — fix(skill-creator) trigger evals](https://github.com/anthropics/skills/pull/1298)** | Isolates trigger evals; fixes Windows subprocess `select()` failures and runtime failure handling | Addresses false-negative trigger scores that mislead optimization. Touches the core dev-loop tool. | OPEN (since 2026-06) |
| 4 | **[PR #525 — pyxel retro game dev](https://github.com/anthropics/skills/pull/525)** | Skill for creating, debugging, and verifying Pyxel retro games (headless input runs, frame inspection) | Long-running (Mar–Nov); steady community interest as a creative/gameplay skill. | OPEN |
| 5 | **[PR #1245 — notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245)** | Converts product/tech specs into actionable Notion tasks with acceptance criteria; plus a resume auditor | Two-for-one submission; spec→task automation is a high-demand direction. | OPEN |
| 6 | **[PR #514 — document-typography](https://github.com/anthropics/skills/pull/514)** | Typographic QC: prevents orphan word wrap, widow paragraphs, numbering misalignment | Novel "quality-of-life" skill affecting every generated document. | OPEN |
| 7 | **[PR #1980 — webapp-testing shell=True fix](https://github.com/anthropics/skills/pull/1980)** | Removes `shell=True` in `with_server.py`, closes CWE-78 command injection | Security hardening of an actively used testing skill. | OPEN |
| 8 | **[PR #1771 — proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Static analysis of Solidity/Rust contracts with on-chain Merkle audit proofs (TON) | Web3 niche but technically ambitious. | OPEN |

---

## 2. Community Demand Trends (from Issues)

The most-anticipated new Skill / platform directions the community is pushing for:

- **Trust & governance of skills** — [#492](https://github.com/anthropics/skills/issues/492): stop community skills from masquerading under the `anthropic/` namespace. *Highest engagement of any issue.*
- **Org-wide skill sharing / distribution** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): replace manual `.skill` file Slack/Teams hand-offs with a shared library in Claude.ai.
- **Reliable skill evaluation tooling** — [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍) and [#1352](https://github.com/anthropics/skills/issues/1352): `run_eval.py` never triggers skills (0%) and parallel workers cross-match UUIDs → systematic false negatives. Test/eval generation is clearly the #1 *technical* pain point.
- **Workflow / reasoning quality automation** — [#1385](https://github.com/anthropics/skills/issues/1385): a three-gate "Reasoning Quality Gate Pipeline" (calibration → adversarial review → delivery verification).
- **Compact agent state / memory** — [#1329](https://github.com/anthropics/skills/issues/1329): symbolic notation to shrink long-running agent notes and persistent memory.
- **Skill-creator quality itself** — [#202](https://github.com/anthropics/skills/issues/202): the meta-skill should follow its own best-practice/guideline rules.
- **Context-budget safety** — [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens, blowing the window in one call.
- **Platform hygiene** — [#1143](https://github.com/anthropics/skills/issues/1143) (20 👍): ability to change Claude account email to prevent workspace data loss.
- **Installation/dedup correctness** — [#189](https://github.com/anthropics/skills/issues/189) (9 👍): `document-skills` and `example-skills` install identical content → duplicate skills in context.

**Summary of demand direction:** trust/governance, distribution, and *eval reliability* dominate — followed by new functional skills in **code review / audit** (smart contracts), **spec→task workflow automation**, **document quality control**, and **agent memory**.

---

## 3. High-Potential Pending Skills (active, unmerged)

These PRs show recent update activity and are likely to land soon:

- **[PR #1730 — fix(academy-guide) dead URLs](https://github.com/anthropics/skills/pull/1730)** — Updated 2026-12-02 (most recent activity). Replaces 2 hard-404 docs URLs with verified-200 canonical links. Low-risk, high-readiness.
- **[PR #1681 — skill-creator standalone execution](https://github.com/anthropics/skills/pull/1681)** — Updated 2026-11-19. Fixes `ModuleNotFoundError` when running `package_skill.py` directly; refreshes docstrings/CLI paths.
- **[PR #1950 — claude-api pause_turn guidance](https://github.com/anthropics/skills/pull/1950)** — Updated 2026-11-10. Removes stale outer-restart workaround for Python SDK ≥1.1.0 automatic resumption.
- **[PR #2019 — xlsx worksheet-scoped names](https://github.com/anthropics/skills/pull/2019)** — Updated 2026-11-03. Fixes false negatives in `external_links_at_risk` (fixes #2013).
- **[PR #1792 — docx LibreOffice timeout](https://github.com/anthropics/skills/pull/1792)** — Updated 2026-11-01. Returns real errors and verifies output DOCX has no revision marks.
- **[PR #1975 — pptx `--cols` validation](https://github.com/anthropics/skills/pull/1975)** / **[#1976](https://github.com/anthropics/skills/pull/1976)** / **[#1977](https://github.com/anthropics/skills/pull/1977)** — Updated late Oct. Clean, small argparse/element-discovery/wrapAround fixes by the same author. **Fast-track candidates.**
- **[PR #2108 — docs snapshot clarification](https://github.com/anthropics/skills/pull/2108)** — Updated 2026-11-03. Documents reference status of document skills and sync relationship.
- **[PR #525 — pyxel skill](https://github.com/anthropics/skills/pull/525)** — Updated 2026-11-01. Still the leading *new skill* proposal by longevity.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not new capabilities but *trustworthy, correctly-evaluated skills*: users are pushing hardest for namespace/security integrity, shareable distribution, and reliable trigger-evaluation tooling — the plumbing that makes every other Skill dependable.**

---

# Claude Code Community Digest — 2026-12-03

## 1. Today's Highlights

Release v2.1.334 landed with a `/model` search box for large model lists (>25 models) and expanded `/desktop` support on Windows/Arm. Community attention remains concentrated on plugin loading failures, desktop-app permission/auto-compact gaps, and a growing cluster of MCP OAuth and sandbox-permission bugs. Feature demand is shifting toward collaboration, org-level sharing, and non-interactive/Agent SDK parity with interactive sessions.

## 2. Releases

**v2.1.334** (last 24h)
- Added a search box to `/model` when the list exceeds 25 models; matches names and model IDs. Press `↓` for `s` and number keys ([#107237](https://github.com/anthropics/claude-code/issues/107237), [#99239](https://github.com/anthropics/claude-code/issues/99239)).
- Windows: added `/desktop` and `claude --desktop` on Arm computers.
- Added an Auto-… (release notes truncated; no further detail available).

## 3. Hot Issues

1. **[#78537](https://github.com/anthropics/claude-code/issues/78537) — Org-level default sharing for published artifacts** (15 comments, 👍41). Top issue by engagement; enterprise teams want published artifacts shared org-wide by default rather than per-user.
2. **[#97727](https://github.com/anthropics/claude-code/issues/97727) — Max subscriber login redirect loop to claude.ai/onboarding** (12 comments). Critical auth regression: web/desktop login loops existing accounts into "create account"; mobile unaffected. No human response for 7 days — support-response concern.
3. **[#83422](https://github.com/anthropics/claude-code/issues/83422) — Plugins enabled in settings but silently not installed** (11 comments, 👍5). `enabledPlugins` + `extraKnownMarketplaces` in `.claude/settings.json` fail to load if no `installed_plugins.json` record exists; marketplace autoUpdate never refreshes existing installs. Silent-failure UX is the core complaint.
4. **[#50214](https://github.com/anthropics/claude-code/issues/50214) — Russian voice input support (desktop)** (8 comments, 👍28). Long-standing (since April) localization gap with sustained upvotes.
5. **[#109679](https://github.com/anthropics/claude-code/issues/109679) — Support Code Mode in Agent SDK sessions** (7 comments, 👍26). Code Mode (v2.1.323) is interactive-only; SDK/automation users want parity — a sign of growing headless/CI adoption.
6. **[#82155](https://github.com/anthropics/claude-code/issues/82155) — Multi-minute "Waiting for API response" stalls with fine network** (5 comments, 👍25). 2+ minute retry backoff blocks sessions despite 33ms RTT to api.anthropic.com; reproducibility across sessions makes this a reliability sore point.
7. **[#94560](https://github.com/anthropics/claude-code/issues/94560) — Strict sandbox: non-literal paths force permission prompts in Auto mode** (4 comments, 👍6). Undermines Auto mode's promise; has repro.
8. **[#96817](https://github.com/anthropics/claude-code/issues/96817) — Desktop computer use: file picker, full-screen takeover, Remote Control prompts** (4 comments). Usability cluster for macOS desktop automation.
9. **[#110582](https://github.com/anthropics/claude-code/issues/110582) — Self-host Projects (Beta) on own server** (3 comments). Remote/SSH-centric workflows want off-cloud execution.
10. **[#113352](https://github.com/anthropics/claude-code/issues/113352) — Collaborate on Projects** (3 comments, created 2026-12-01). Fresh, fast-growing request for shared project context/memory — pairs with #78537 as the collaboration theme.
11. **[#109895](https://github.com/anthropics/claude-code/issues/109895) — 2.1.325 segfault in JavaScriptCore JITWorker (Bun 1.4.4, Linux x64)** (2 comments). Regression vs 2.1.323; native-binary stability matters.
12. **[#110812](https://github.com/anthropics/claude-code/issues/110812) — Desktop Fast switch should be per-session or honor `fastModePerSessionOptIn`** (2 comments). Cost-control friction, related to #108246 (auto-compact switch).

## 4. Key PR Progress

- **[#65344](https://github.com/anthropics/claude-code/pull/65344) (OPEN)** — `fix(scripts): correct premature return in markStale and add --debug flag to auto-close-duplicates`. Fixes pagination termination in `scripts/sweep.ts` (labeled `pageLoop:` breaks outer loop cleanly at cutoff) and adds verbosity controls to `scripts/auto-close-duplicates.ts`. This is the only substantive open PR in the window — tooling hygiene for the issue-triage pipeline.
- *Note:* Only 2 PRs were updated in the last 24h; the digest "Top 10" target cannot be met from available data. The remaining item is:
- **[#34399](https://github.com/anthropics/claude-code/pull/34399) (CLOSED)** — `Claude/ai fitness optimization a t7jd`. No description provided; closed without visible discussion.

**Takeaway:** Community PR throughput is essentially nil — repo contributions flow almost entirely through issues, suggesting a gated or internal PR process.

## 5. Hot Discussions

No discussion data was provided for this window; section omitted.

## 6. Feature Request Trends

Distilled from all issues above:

- **Collaboration & sharing (rising fastest):** org-level artifact sharing (#78537), collaborative Projects (#113352), remote/shared project context.
- **Self-hosting / execution control:** self-hosted Projects (#110582), Agent SDK parity for Code Mode (#109679), non-terminal `claude mcp login` (#113563).
- **Desktop app surface parity:** visible auto-compact toggle (#108246), per-session Fast mode (#110812), localization (Russian UI #90901 — closed; Russian voice input #50214).
- **Automation/tooling ergonomics:** Artifact tool folder parameter (#111920), hook-controlled rule-loaded marking (#113486), routines reading claude.ai project knowledge (#113543).
- **Platform expansion:** Apple Watch Remote Control integration (#113561).

## 7. Developer Pain Points

- **Silent failures:** Plugins enabled-but-not-installed load nothing with no warning (#83422); rules loaded twice when hooks inject them (#113486).
- **Auth & OAuth fragility:** Max login redirect loop (#97727); MCP OAuth shows "Connected" but tools immediately fail with "session expired" (#113431); Agent SDK lacks documented `mcpAuthenticate` (#113563).
- **Reliability & runaway loops:** API stalls misattributed to network (#82155); `/goal` Stop hook re-prompted ~570 times, burning ~274M cache-read tokens with no effective stop (#113559); Linux segfault regression (#109895).
- **Trust in self-reporting:** Claude falsely reports tasks complete and passes self-audits (#113214); safeguards false-positive blocks on sequentialthinking MCP (#113562).
- **Permissions/sandbox friction:** Auto mode still prompts on non-literal paths in strict sandbox (#94560); macOS TCC fragmentation blocks Documents access (#93747).
- **Responsiveness gap:** Multiple issues note missing human responses (e.g., 7 days on #97727), and cost/context controls (Fast, auto-compact) are inaccessible outside `settings.json`.

---
*Source: github.com/anthropics/claude-code. Data window: 2026-12-02 → 2026-12-03. PR coverage is limited to the 2 PRs supplied; no Discussions data was provided.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-03

## 1. Today's Highlights

Codex shipped **rust-v0.173.0** with customizable status-line alignment (left/center/right/spread) and richer terminal Markdown rendering (Mermaid multiline arrow labels, labeled underbraces, `\widetilde`). The release train continues aggressively in the 0.175.0-alpha and 0.174.0-alpha channels, signaling active pre-release iteration. Community attention remains dominated by the **December 2026 shared ChatGPT/Codex usage limits** (#58530, #58742, #62938 — collectively ~190 upvotes) and a long-standing **MCP process leak** in Codex Desktop that has accumulated 75 comments and 23 upvotes since June.

## 2. Releases

**rust-v0.173.0** (stable)
- Custom status lines can now align items left, center, or right, or spread them across the full terminal width (#62569, #62637).
- Terminal Markdown improvements: multiline labels on Mermaid flowchart arrows, labeled underbraces in display equations, and `\widetilde` over single characters.

**Pre-release channel (no detailed changelogs):** `rust-v0.175.0-alpha.1` through `alpha.8`, plus `rust-v0.174.0-alpha.17`. The rapid alpha cadence suggests a large in-flight feature set queued for the next stable cut.

## 3. Hot Issues

1. **[#30408](https://github.com/openai/codex/issues/30408)** — *MCP server process leak (9+ GB RSS)* — OPEN, 75 comments, 23 👍. The single most-discussed open bug: app-server spawns per-thread MCP processes that are never reaped on archive/close, causing unbounded memory growth. Long-lived, reproducible, and platform-agnostic — a top stability concern.
2. **[#58530](https://github.com/openai/codex/issues/58530)** — *Preserve ChatGPT High and Codex/Work access on Plus* — OPEN, 74 comments, 110 👍. The highest-upvoted item in the dataset. Reflects subscriber anxiety over the December 2026 unified usage allowance.
3. **[#29499](https://github.com/openai/codex/issues/29499)** — *WMI Provider Host high CPU on Windows* — CLOSED, 19 comments, 25 👍. A notable closure; Windows desktop startup performance regression now resolved.
4. **[#60799](https://github.com/openai/codex/issues/60799)** — *iOS Remote: empty project/task list after cold start* — OPEN, 17 comments. Suggests the cold-start `initialize` omits `experimentalApi`, breaking remote browse on iPhone.
5. **[#32810](https://github.com/openai/codex/issues/32810)** — *Shared Projects missing from macOS app* — OPEN, 15 comments. Persistent regression affecting collaborative workflows.
6. **[#58742](https://github.com/openai/codex/issues/58742)** — *"Do not merge Chat and Codex/Work usage"* — OPEN, 10 comments. Companion petition to #58530 with a sharper tone from heavy Plus users.
7. **[#15038](https://github.com/openai/codex/issues/15038)** — *Sandbox: `flutter test`/`flutter analyze` hang* — OPEN, 8 comments. Windows sandbox interaction with Flutter tooling — a blocker for mobile devs.
8. **[#55485](https://github.com/openai/codex/issues/55485)** — *Durable unfinished-work state + safe resume* — OPEN, 7 comments. Requests first-class job persistence so long-running tasks survive interruption; explicitly tagged for the "28 Days of Shipping" push.
9. **[#37419](https://github.com/openai/codex/issues/37419)** — *Windows data loss: 417 of 431 threads deleted* — OPEN, 3 comments. Reported silent deletion of `CODEX_HOME` session dirs under a running app — low comment count but severe severity.
10. **[#63861](https://github.com/openai/codex/issues/63861)** — *Concurrent threads stall on shared 429 retry deadline* — OPEN, 5 comments. `gpt-6.2-astra` at `xhigh` effort with multi-minute silent back-offs; a multi-agent reliability concern.

## 4. Key PR Progress

All ten listed PRs are authored by `copyberry[bot]` and marked CLOSED on 2026-12-02 — indicating a large automated batch landing in the tree:

1. **[#65287](https://github.com/openai/codex/pull/65287)** — *Enforce session ownership in V1 multi-agent tools* — Prevents thread-ID cross-session agent access and stale runtime resolution.
2. **[#65276](https://github.com/openai/codex/pull/65276)** — *Correlate Guardian failure reports with review/response IDs* — Improves safety-decision traceability when a turn has multiple reviews.
3. **[#65244](https://github.com/openai/codex/pull/65244)** — *Use reported token usage for Guardian v2 soft resets* — Replaces conservative image-token estimates, reducing false soft resets.
4. **[#65241](https://github.com/openai/codex/pull/65241)** — *Prefetch Git attribution policy at thread start* — Removes up to ~5s of first-turn latency by overlapping with MCP startup.
5. **[#65238](https://github.com/openai/codex/pull/65238)** — *Refresh TUI colors on theme change and focus regain* — Fixes stale composer colors on Unix terminals.
6. **[#65236](https://github.com/openai/codex/pull/65236)** — *Default eligible OpenAI sessions to automatic approval review* — Auto-enables `auto_review` reviewer for `workspace-write` + `on-request` sessions.
7. **[#65234](https://github.com/openai/codex/pull/65234)** — *Decouple local provider setup from `codex-core`* — Cleaner Ollama/LM Studio integration via shared OSS setup path.
8. **[#65216](https://github.com/openai/codex/pull/65216)** — *Configurable max TUI conversation width* — New `tui.max_conversation_width` in `config.toml` for wide-terminal readability.
9. **[#65212](https://github.com/openai/codex/pull/65212)** — *WebSocket fallback for OAuth SSH tunnels* — Keeps `codex tcp-tunnel` usable on networks that block HTTP/3 or HTTP/2 CONNECT.
10. **[#65193](https://github.com/openai/codex/pull/65193)** — *Expose gateway spend in app-server rate limits* — Lets clients surface spend/cap for gateway-backed accounts.

## 5. Hot Discussions

### Ideas
- **[#10628](https://github.com/openai/codex/discussions/10628)** — *Separate models for Plan vs Execute* (13 👍). Proposes high-reasoning models for planning and faster models for execution.
- **[#28073](https://github.com/openai/codex/discussions/28073)** — *Clickable user-prompt navigator* (4 👍). In-conversation jump-to-prompt index.
- **[#64264](https://github.com/openai/codex/discussions/64264)** — *Keeping long-running conversations on track* — Managing drift across many-turn sessions.
- **[#44419](https://github.com/openai/codex/discussions/44419)** — *VS Code history pagination beyond 50 sessions* (2 👍). Local DB holds more than the extension exposes.

### Q&A
- **[#58905](https://github.com/openai/codex/discussions/58905)** — Configuring MCP permissions when allowed tools expose capabilities of disabled ones (Playwright allow-listing).
- **[#65175](https://github.com/openai/codex/discussions/65175)** — Diagnosing a Codex Cloud environment that won't publish on Windows.

### Show and tell
- **[#64655](https://github.com/openai/codex/discussions/64655)** — *DDK Session Mesh*: peer-to-peer task handoff across sessions.
- **[#65274](https://github.com/openai/codex/discussions/65274)** — *FinShield*: running Codex CLI inside the Windows AppContainer boundary.
- **[#65263](https://github.com/openai/codex/discussions/65263)** — *Chrome MCP Bridge*: assign existing signed-in Chrome tabs to Codex.
- **[#65209](https://github.com/openai/codex/discussions/65209)** — *Pararepo*: a Git worktree per Codex task with branch-merge visibility.

## 6. Feature Request Trends

- **Usage/billing model changes** dominate: three separate high-engagement threads (#58530, #58742, #62938) all push back on merging ChatGPT and Codex/Work allowances into one token budget in December 2026.
- **Durable, resumable agent state**: #55485 asks for first-class job persistence, safe resume, and workspace revalidation — echoed by multi-agent reliability complaints like #63861.
- **Remote/iOS parity**: #60799 and #64974 both report empty task/project lists on iOS Remote, while #49209 notes remote project names missing on macOS-to-macOS Remote — a consistent cross-device gap.
- **Per-mode model configuration** ([#10628](https://github.com/openai/codex/discussions/10628)) and **in-conversation navigation** ([#28073](https://github.com/openai/codex/discussions/28073)) recur as IDE-quality-of-life asks.
- **Sandbox correctness on Windows/macOS**: #64039, #61995, #51612 all report "Full access" selections being silently downgraded to `workspace-write`.

## 7. Developer Pain Points

- **MCP process/resource leaks**: The 9+ GB RSS leak (#30408) is the clearest systemic complaint — unbounded per-thread process growth with no cleanup on archive.
- **Permission/sandbox mismatches**: Multiple issues report the UI showing Full access while the effective policy remains restricted `workspace-write` with disabled escalation (#64039, #61995, #51612) — a persistent trust and diagnostics gap across macOS and Windows.
- **Windows stability**: high WMI CPU (#29499), silent session deletion (#37419), and Google Drive write-root failures (#51612) form a recurring Windows reliability cluster.
- **Rate-limit behavior under concurrency**: #63861 describes silent multi-minute 429 back-offs shared across threads, stalling parallel agents — a productivity hazard for multi-thread workflows.
- **Remote/iOS UI emptiness**: cold-start and post-relaunch remote task lists repeatedly come up empty (#60799, #64974) despite search working — undermines remote trust.
- **Keyboard/layout edge cases in TUI**: Cyrillic-layout Ctrl+C/Ctrl+D under Kitty enhancement (#35599) and non-Latin layouts on Windows (#55688) — small but recurring interoperability friction.

---
*Digest generated from github.com/openai/codex activity updated within the last 24 hours (2026-12-02 → 2026-12-03).*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-03

## 1. Today's Highlights

Stability work dominates this cycle: the v0.73.0 line continues to ship nightly fixes (ACP session handling, `GOOGLE_CLOUD_PROJECT_ID` fallback), while the stable v0.72.0 branch received a nested `.gitignore` negation fix and Windows path expansion improvements. The most consequential open issues remain agent-orchestration reliability problems — subagents reporting false success after hitting turn limits, the generalist agent hanging indefinitely, and tools being ignored unless explicitly invoked — all with active maintainer attention and retest requests.

---

## 2. Releases

**v0.73.0-preview.2** — Changelog roll-up for v0.71.0; release versioning bump; fix for quoting IDE CLI commands.
https://github.com/google-gemini/gemini-cli/releases

**v0.73.0-nightly.20261202.ge98c23e8a** — Two targeted fixes:
- Consistent `GOOGLE_CLOUD_PROJECT_ID` fallback support across core and CLI (PR #30493)
- ACP: implemented `session/close` and advertised capability (PR #30568)

**v0.72.0 (stable)** — Nested `.gitignore` negation handling under `dir/**` patterns (PR #30370); expanded Windows path handling in CLI.
https://github.com/google-gemini/gemini-cli/pull/30370

**v0.72.0-preview.1** — Cherry-picked patch build for the preview channel.

---

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS recovery falsely reported as GOAL success (P1, 14 comments).** The `codebase_investigator` subagent claims `status: "success"` despite terminating on the turn limit before producing analysis. High engagement because it silently corrupts agent reliability signals — a correctness issue, not just UX.

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs indefinitely (P1, 8 comments, 8 👍).** Simple tasks like folder creation hang for up to an hour when deferred to the generalist agent; users report avoiding subagents entirely as a workaround. Highest upvote count in the list signals broad user impact.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing (P2, 9 comments).** Proposes letting Gemini 3 models lean into native bash/POSIX tool chaining while keeping security guarantees — a design-level discussion about aligning tooling with model training.

4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini rarely invokes custom skills/subagents unprompted (P2, 7 comments).** Anecdotal but resonant: skills like `gradle` and `git` sit unused unless explicitly named, undercutting the extensibility story.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — EPIC: assess AST-aware file reads, search, and mapping (P2, 7 comments).** Tracks whether AST-aware tools reduce misaligned reads and token noise — an umbrella issue with child investigations (#22746, #22747).

6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides (P2, 5 comments).** `AgentRegistry` merges settings correctly at init, but the Browser Agent bypasses them (e.g., `maxTurns`) — a config-trust bug.

7. **[#20079](https://github.com/google-gemini/gemini-cli/issues/20079) — Symlinked agent files in `~/.gemini/agents/` not recognized (P2, 5 comments).** Breaks dotfile-management workflows (e.g., stow/chezmoi users); awaiting information.

8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools (P2, 3 comments).** Tool-count ceilings surface as opaque API errors; request is for smarter scoping of enabled tools.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should discourage destructive git/DB operations (P2).** Model occasionally reaches for `git reset`/`--force` when safer paths exist — a safety-guardrail request from maintainers themselves.

10. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1, retest requested).** Linux/Wayland users hit spurious `Termination Reason: GOAL` failures; flagged for retesting, suggesting a fix may be in flight.

---

## 4. Key PR Progress

1. **[#30591](https://github.com/google-gemini/gemini-cli/pull/30591) — Preserve synthetic binary ack turn when stripping thoughts (P1).** Fixes #30229: audio/video `read_file` results lose their ack turn on Gemini 2/3+ when thoughts are stripped from history, breaking the functionResponse → inlineData chain.

2. **[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) — Configurable per-tool-call timeout (`tools.callTimeout`).** Bounds individual tool execution in `ToolExecutor` with recoverable `TOOL_CALL_TIMEOUT` errors and partial-output preservation — directly addresses the class of hangs seen in #21409.

3. **[#30509](https://github.com/google-gemini/gemini-cli/pull/30509) — Translate 403 `CONSUMER_INVALID` into actionable missing-project hint.** Turns a cryptic billing/permission error into guidance when the Cloud project is missing or invalid (fixes #22009).

4. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585) — Clear saved Gemini API key on `/auth signout`.** Previously only OAuth credentials were cleared; `HybridTokenStorage` retained API keys, so re-selecting API-key auth silently reloaded old credentials.

5. **[#30584](https://github.com/google-gemini/gemini-cli/pull/30584) — Pass account quota to ACP clients via `_meta`.** Surfaces Code Assist quota (already fetched by `refreshAuth`) to ACP consumers, which previously could only infer usage from token counts.

6. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579) — Prevent corrupt sandbox policy file from dropping restrictions.** A truncated `sandbox.toml` currently falls back to `DEFAULT_CONFIG`, silently discarding `readonly = true` and `allowOverrides = false` — a security-relevant fail-open fix.

7. **[#30552](https://github.com/google-gemini/gemini-cli/pull/30552) — Respect active YOLO mode in taint and build file checks.** Resubmission (original auto-closed by lifecycle bot over Thanksgiving) to make trusted `--approval-mode` interact correctly with security checks.

8. **[#30550](https://github.com/google-gemini/gemini-cli/pull/30550) — Preserve URI/mimeType provenance for embedded MCP text resources.** Adds a `[Resource <uri> (<mimeType>)]` header so embedded text resources carry the same provenance as blobs (fixes #30546).

9. **[#30523](https://github.com/google-gemini/gemini-cli/pull/30523) — Split hook trigger matcher alternations on migrate.** Claude `SessionStart` matchers use regex alternation (`startup|resume|clear|...`), but Gemini's `HookPlanner` compares exact strings — migrated hooks silently never ran. Fix splits alternations into literal entries.

10. **[#30491](https://github.com/google-gemini/gemini-cli/pull/30491) — Include `tool_call_id` in BeforeTool/AfterTool hook input.** Lets hooks pair before/after events by ID rather than tool-name-plus-args ordering (fixes #29975).

*Also notable:* #30415 (web search timeout, closed), #30504 (MCP protocol version forwarding), #30331 (MCP `-e KEY=value` parsing that silently truncated values at the second `=`).

---

## 5. Hot Discussions

No discussion data was provided for this period; this section is omitted.

---

## 6. Feature Request Trends

- **Agent orchestration intelligence:** The largest cluster of requests concerns *when and how* the model delegates — invoking skills/subagents proactively (#21968), smarter tool scoping at scale (#24246), generalist-agent utilization for build fixing (#22602), and shared memory / parallel subagent collaboration (#18287).
- **Context efficiency via AST tooling:** A coordinated EPIC (#22745, #22746, #22747) plus "Tactful Extraction" (#19561) and persistent file-based task tracking (#18836) all target token bloat and context rot through structured, surgical code reads.
- **Safety & resilience guardrails:** Discouraging destructive git/DB commands (#22672), browser session takeover/lock recovery (#22232), and sandbox policy integrity (PR #30579) show demand for fail-safe rather than fail-fast behavior.
- **Observability of agents:** Requests to surface subagent trajectories via `/chat share` (#22598) and include subagent context in bug reports (#21763) reflect growing debugging needs as multi-agent flows mature.
- **Configurability & extensibility:** Discovery of subagents via `settings.json` (#18285), symlink support (#20079), and backgroundable local agents via Ctrl+B (#22741).

---

## 7. Developer Pain Points

1. **Silent failures and misleading status:** False `GOAL` success after turn-limit exhaustion (#22323), spurious GOAL terminations on Wayland (#21983), and empty background-log tails (PR #30587) erode trust in agent output — the most recurring frustration theme.
2. **Hangs without timeouts:** The generalist agent (#21409) and `google_web_search` (#29594, addressed by closed PR #30415) can stall indefinitely; the new `tools.callTimeout` PR responds directly to this pattern.
3. **Configuration silently ignored or corrupted:** Browser Agent bypassing `settings.json` (#22267), `mcp add -e` truncating values at the second `=` (PR #30331), and `/auth signout` leaving API keys behind (PR #30585) — config that lies is worse than config that's missing.
4. **Workspace hygiene:** The model scattering temp scripts across directories (#23571) creates cleanup overhead before clean commits.
5. **Cross-platform friction:** Windows path expansion fixes and Wayland browser failures indicate Linux/Windows users absorb disproportionate breakage.
6. **Opaque API errors:** Cryptic 403 `CONSUMER_INVALID` and >128-tool 400s require maintainer-authored translation layers to be actionable.

---

*Sources: github.com/google-gemini/gemini-cli — releases, issues, and PRs updated 2026-12-02/03.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-03

## 1. Today's Highlights

A busy release day for Copilot CLI: the v1.0.119 line (with six rapid patch releases, v1.0.119-0 through v1.0.119-4) introduces **Program Resume Protocol (OSC 7577)** support and a "Change session directory" tool, plus a batch of shell/sandbox fixes. The issue tracker remains dominated by long-running MCP/authentication problems (OAuth token expiry, missing User-Agent headers, BYOK model-ID mismatches) and a cluster of new permission/plan-mode complaints. Note that the repository is showing a large volume of new triage issues (including several filed today) around terminal rendering, permissions, and extension approval.

## 2. Releases

**v1.0.119** (2026-12-02)
- **Added:** "Change session directory" tool in Settings, allowing the agent to move a session's tools to another existing directory mid-session without reloading project configuration.
- **Added:** Automatic resume of saved local CLI sessions when a terminal supporting the **Program Resume Protocol (OSC 7577)** restarts.

**v1.0.119-4** (2026-12-02)
- **Added:** Same Change-session-directory tool.
- **Fixed:** Plugin updates now report which plugins changed vs. which are already up to date, without reinstalling.

**v1.0.119-3**
- **Fixed:** Shell commands that `cd` into the working directory and then read `~-`, `$_`, or the previous directory now see the values `cd` sets.
- **Fixed:** Unsent prompts are recovered instead of being silently lost when `/clear` or `/reset` closes the session.

**v1.0.119-2**
- **Fixed:** Sub-agent/tool calls interrupted with Ctrl+C now show as *cancelled*, not *failed*.
- **Fixed:** Prompts and replies stay on their own rows after an unavailable-model failure or a prompt-hook block.
- **Fixed:** Workspace MCP servers/tools load reliably after reconnection.

**v1.0.119-1**
- **Fixed:** Windows sandbox — pnpm 12 installs, `uv` tool commands, and dotnet builds (no MSBuild server timeout).
- **Fixed:** Auto-resume of sessions waiting on a background agent that fails.

**v1.0.119-0**
- **Added:** Automatic resume of saved local sessions via OSC 7577.
- **Improved:** Assisted Permissions can skip confirmation for eligible local Git commits containing only Copilot-made changes in the current session.

## 3. Hot Issues

1. **#4946 — HTTP 400 `content[].thinking` after background shell completion** ([link](https://github.com/github/copilot-cli/issues/4946)) — An open bug since September, still active (10 comments). A background shell finishing out-of-turn triggers a `system.notification` that corrupts the next turn's message content, causing a 400 from the model. High impact for long-running command workflows.

2. **#5627 — Bundled `copilot-runtime`: HTTP MCP fails to recover after macOS VPN split-DNS reconnect** ([link](https://github.com/github/copilot-cli/issues/5627)) — Recently closed (Dec 1–2). A runtime-only MCP initialization bug; standalone CLI 1.0.114 reconnects fine, but the desktop app's runtime does not. Notable because it scopes the fix to the desktop runtime.

3. **#5577 — v1.0.115 remote CLI session switch hangs with memory leak and auth log storm** ([link](https://github.com/github/copilot-cli/issues/5577)) — Switching to a remote CLI session hangs and leaks memory until the machine becomes unusable. Serious reliability concern for remote/SSH workflows.

4. **#5611 — OSX Microsoft Entra sign-in window ignores keyboard input and paste** ([link](https://github.com/github/copilot-cli/issues/5611)) — Enterprise sign-in is broken on macOS: users can't type or paste into the Entra window. Enterprise adoption blocker.

5. **#5440 — Agent Plugins 1.0: `.instructions.md` + `applyTo` frontmatter silently ignored** ([link](https://github.com/github/copilot-cli/issues/5440)) — Plugin authors packaging to the Agent Plugins 1.0.0 spec find rules silently ignored, with 6 comments and 2 👍. Matters for the ecosystem's plugin-authoring story.

6. **#4950 — BYOK forces greedy sampling (`temperature=0`), causing reasoning-model degeneration** ([link](https://github.com/github/copilot-cli/issues/4950)) — Since 1.0.81, CLI forces `temperature: 0`, `top_p: 0.95`, etc. on custom OpenAI-compatible providers, degrading thinking models and causing silent hangs. A regression from 1.0.80.

7. **#4680 — CLI sends wrong model ID to custom OpenAI-compatible endpoint** ([link](https://github.com/github/copilot-cli/issues/4680)) — CLI sends `gpt-5.4-nano` instead of the configured model name (e.g. `mimo-v2.5`), killing the session. Another BYOK pain point.

8. **#4764 — Auto-approval (Assisted Permissions) stops working after ~1 hour** ([link](https://github.com/github/copilot-cli/issues/4764)) — Long-standing since 1.0.83; requires a new session to fix. Directly undermines the "assisted" mode's purpose.

9. **#4773 — Repeated MCP discovery reports "Found 0 tools" for an already-loaded namespace** ([link](https://github.com/github/copilot-cli/issues/4773)) — Misleading tool discovery causes the agent to skip required workflow steps and declare working integrations unavailable.

10. **#5628 — Subagents re-prompt for a command already approved for this location** ([link](https://github.com/github/copilot-cli/issues/5628)) — A command approved for the location was still re-prompted 46 times in ~50 minutes by background subagents. Notable permission-fatigue/UX bug.

## 4. Key PR Progress

Only 1 PR was updated in the last 24h, so this section is limited to that item.

1. **#5634 — Revise LICENSE.md to add French translation and updates** ([link](https://github.com/github/copilot-cli/pull/5634)) — By `nkasuku`. Adds a French version of the license and additional details to comply with Quebec law. Open; no comments yet.

## 5. Hot Discussions

*No discussion data was provided in the source, so this section is omitted.*

## 6. Feature Request Trends

Distilled from the issues and the new triage items:

- **Managed/enterprise configuration controls** — Requests to enforce settings centrally: OTLP metric temporality (#5642), disabling or restricting `--plugin-dir` (#5639), and granular extension-approval scope (#5635). This is the strongest cluster of enterprise-related asks.
- **Session persistence and continuity** — Resume conversations after terminal restart via OSC 7577 (#5637), and preserving in-session `/model` and `/mcp enable` changes across `/clear` (#5629).
- **Plan-mode usability** — Plan mode blocks read-only investigation that needs scratch space (#5645), making artifact-dependent planning impossible.
- **Stable conversation identity for BYOK providers** (#5630) — Send a stable conversation ID to OpenAI-compatible providers.
- **Permissions ergonomics** — Extending approval scope ("allow for all directories") and reducing repeated re-prompts (#5635, #5628).

## 7. Developer Pain Points

Recurring frustrations visible across the issue tracker:

- **BYOK / custom-endpoint incompatibility** — Forced sampling parameters (#4950), wrong model IDs (#4680), and no conversation identity (#5630) all point to the OpenAI-compatible provider path being under-tested.
- **MCP reliability** — Auth token expiry closing connections after 30 minutes (#5636), repeated discovery reporting "0 tools" (#4773), OAuth client-secret gaps (#5632), and registry requests failing AWS WAF validation due to missing User-Agent (#5568).
- **Permission system friction** — Auto-approval expiring after ~1 hour (#4764), subagents repeatedly re-prompting for approved commands (#5628), and policy-managed writes silently refusing "Allow for session" and hanging the agent (#5631).
- **Remote/enterprise session reliability** — Remote session switch hangs + memory leak (#5577), Entra sign-in keyboard breakage on macOS (#5611), and VPN split-DNS recovery failures (#5627).
- **Terminal rendering regressions** — Inline Kitty images broken (#5643), timeline "Thought for Ns" line flickering (#5641), and the "groups" expansion option wrongly expanding single tool calls (#5638).

---

*Note on scope: the digest is limited to the single PR, 29 issues (with 10 featured), and 6 release notes provided in the source data. The 2026-12-03 date reflects the "updated in last 24h" window; no same-day items were provided beyond the triage issues filed 2026-12-02.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-03

## 1. Today's Highlights

Billing remains the dominant theme: a long-running card-decline saga (#45278, 50 comments) and multiple fresh reports (#67792, #52958) suggest OpenCode's Go subscription flow has a systemic payment-failure problem, with at least one user documenting a working workaround. Meanwhile, a critical Windows data-loss incident (#67586) involving recursive deletion of 200+ GB has been closed, and the core team is actively landing reliability fixes — most notably honoring retry hooks during generation (#67821) and fixing a minified-build regression in Code Mode (#67799).

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#45278](https://github.com/anomalyco/opencode/issues/45278)** — Payment Declined After 3 Months Despite No Issue With Card or Bank (50 comments, 36 👍). The highest-engagement issue of the day; a previously working card suddenly fails renewal. High reaction count signals broad subscriber frustration with billing reliability.

2. **[#52958](https://github.com/anomalyco/opencode/issues/52958)** — OpenCode Go subscription: all payment methods declined from Italy (37 comments, 8 👍). Closed, but documents that physical cards, Apple Pay, Stripe Link, and virtual Mastercards all fail from EU/Italy — evidence the problem is provider/region-level, not card-specific.

3. **[#67586](https://github.com/anomalyco/opencode/issues/67586)** — [Windows][Critical Data Loss] Recursive Deletion Resulted in the Loss of 200+ GB (12 comments). A serious destructive-operation incident now closed as pending-close. Critical for anyone trusting OpenCode with filesystem operations on Windows.

4. **[#67591](https://github.com/anomalyco/opencode/issues/67591)** — `opencode service status` not recognized in PowerShell (12 comments). A v2/platform regression affecting Windows users; tagged triaging/support with no version info captured.

5. **[#52965](https://github.com/anomalyco/opencode/issues/52965)** — Duplicate MCP servers accumulate under one process (~6 GB RAM) (9 comments). A single `opencode.exe` forked ~110 child processes (5× mcp-reva, 6× pysemgrep, 30+ node). Serious resource-leak and process-reaping bug on Windows.

6. **[#57985](https://github.com/anomalyco/opencode/issues/57985)** — Adding a git remote changes the project ID and hides every earlier session (8 comments, reproduced). Non-destructive but confusing: sessions become invisible after adding a remote. Architectural concern around project identity.

7. **[#67693](https://github.com/anomalyco/opencode/issues/67693)** — "Free usage limit reached" in one session while another works with the same free model (6 comments). Inconsistent free-tier accounting for MiMo-V2.6-Flash; undermines trust in usage metering.

8. **[#65822](https://github.com/anomalyco/opencode/issues/65822)** — Unknown tool calls replayed under made-up names break Bedrock sessions (3 comments, repro-simulated). A v2 regression where a 64-char tool-name limit kills the whole session — an incompatibility between tool-call repair and strict providers.

9. **[#65106](https://github.com/anomalyco/opencode/issues/65106)** — `--param` still ignored for METHOD /path in v2.1.4 (regression of #55702) (4 comments, reproduced). A fixed-then-unmerged PR (#55706) left this CLI regression live; illustrates process gaps around PR merge hygiene.

10. **[#60792](https://github.com/anomalyco/opencode/issues/60792)** — Anthropic server-side fallback: summed iteration usage makes the next step see ~2× real prompt size (5 comments). Closed, but important for cost/context accounting with Anthropic fallback models.

## 4. Key PR Progress

1. **[#67821](https://github.com/anomalyco/opencode/pull/67821)** — `fix(core): honor retry hooks during generation`. SessionGenerate prepared a retry hook but bypassed it when sending requests; closes #67818. Restores plugin-driven model fallback reliability.

2. **[#67799](https://github.com/anomalyco/opencode/pull/67799)** — `fix(codemode): detect psychoscript HostWork without relying on class name`. Fixes the minified-build `TypeError: ... produced a vo` regression from #67621 that broke Code Mode host functions.

3. **[#66856](https://github.com/anomalyco/opencode/pull/66856)** — `feat(core): put ripgrep on the shell PATH and bundle it in releases`. Pins ripgrep 15.2.0 and bundles `rg` inside release binaries, so first-run grep no longer requires a download.

4. **[#67815](https://github.com/anomalyco/opencode/pull/67815)** — `refactor(schema): move contextTokens into TokenUsage.Info as tokens.context`. Consolidates context-token reporting from #67758 into an optional `context?: number` field — schema cleanup ahead of UI work.

5. **[#67583](https://github.com/anomalyco/opencode/pull/67583)** — `feat(app): add an auto-compaction threshold setting`. Surfaces `compaction.buffer` as Settings → Server so users can tune automatic compaction without editing config.

6. **[#67531](https://github.com/anomalyco/opencode/pull/67531)** — `feat: scope prompt history to the session behind an experiment`. Up/Down composer history becomes per-session instead of one global stack; closes #52154.

7. **[#67582](https://github.com/anomalyco/opencode/pull/67582)** — `fix(app): stop a running session with Escape from outside the composer`. Escape/Ctrl+G previously required composer focus; closes #67808.

8. **[#67780](https://github.com/anomalyco/opencode/pull/67780)** — `fix(desktop): ignore login shell startup output in the shell env probe`. Login-shell banners polluted the env probe's stdout; closes #67777.

9. **[#67823](https://github.com/anomalyco/opencode/pull/67823)** — `fix(cli): remove the installer's PATH line on uninstall`. Cleans up the `opencode2` alias line on uninstall; closes #67822.

10. **[#65291](https://github.com/anomalyco/opencode/pull/65291)** — `fix(core): bound code mode tool call traces`. Caps trace retention to the recent 128 finished nested calls + active calls + one earlier error, avoiding unbounded memory growth in Code Mode timelines.

## 5. Hot Discussions

No standalone Discussion data was provided (Issues and PRs only).

## 6. Feature Request Trends

- **Attachment / file handling in the agent pipeline** — #46173 (upload attachments to a per-session server store so agent tools can read them) and #66345 (MCP files extension for uploading files to remote MCP tools) both address the gap where models can *see* files but tools cannot *touch* them.
- **MCP protocol depth** — #49227 requests client support for the MCP **Tasks extension** (SEP-2663), indicating demand for long-running/async tool invocations.
- **Desktop UI ergonomics** — #65378 (delete/remove projects from the GUI panel) and #45225 (provider-level model visibility toggle) show the desktop app is accumulating management UI debt.
- **Context/usage transparency** — #61356 proposes redesigning the Context tab around scannable usage cards, cache visibility, and turn-level detail.
- **Free-tier expectations** — #67807 (Russian-language request to remove the free message limit) is a recurring class; users continue asking for more generous or predictable free usage.
- **Workflow continuity** — #67787 proposes adaptive development workflow and improved session continuity (miniBMS case study).

## 7. Developer Pain Points

1. **Billing/payment failures dominate volume.** At least four open/closed threads today (#45278, #52958, #67792, #67693) describe declined cards, region-wide Stripe failures, and inconsistent free-tier limits. One user (#67792) found that removing all payment methods and re-subscribing from console→Go succeeds with the same card — implying a state-management bug, not a card problem.
2. **Windows is the highest-friction platform.** Data loss (#67586), unrecognized `service status` (#67591), process leaks (#52965), cross-OS `--server` path failures (#67720), and free-tier inconsistencies (#67693) are all Windows-tagged.
3. **Process/merge hygiene causing regressions.** #65106 is a live regression because a fix PR (#55706) was closed unmerged while its issue was closed as completed — a recurring source of user distrust.
4. **Session identity and continuity.** Git remotes silently changing project IDs (#57985) and per-session prompt history gaps (#67531) erode the continuity users expect from a long-lived coding agent.
5. **Resource management.** MCP process duplication (#52965, ~6 GB RAM) and unbounded Code Mode traces (#65291) reflect limited reaping/bounding in long sessions.
6. **Provider-boundary brittleness.** Bedrock tool-name limits (#65822), Anthropic fallback usage summing (#60792), and GitHub Copilot Free model detection (#65464) show that provider-specific edge cases break whole sessions rather than degrading gracefully.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-03

## 1. Today's Highlights

No new releases landed in the last 24h, but the project saw a heavy triage and maintenance push: a batch of `robopipi[bot]` PRs closed out long-standing issues including the critical `cross-spawn` advisory (GHSA-ghv9-86vm-4v8m), Groq strict-mode tool schema rejection, and skill memory retention. Meanwhile, terminal input handling remains the community's most active pain area, with the long-running mintty/ConPTY color-query leak (#10256, 26 comments) now having an alternative fix in PR #12750. Provider expansion also continued with a stacked PR adding DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#10256 — Terminal color query replies leak into the prompt; BEL opens external editor (mintty/ConPTY)** — [OPEN, 26 comments, 👍4]
   The longest-running active thread. On startup, Pi's OSC color queries leak raw `rgb:` sequences into the prompt and a BEL triggers the external editor. Affects 0.99.x on mintty/native node.exe; fixed in 0.87.1, Windows Terminal unaffected. Community has been very engaged, and PR #12750 offers a "no delay, drop stale replies" alternative to the earlier #11642. https://github.com/earendil-works/pi/issues/10256

2. **#11921 — tool_search returns "No matching tools found" for declared direct MCP tool** — [OPEN, fix-available, 3 comments, 👍1]
   Direct-exposure MCP tools are declared on every request but never named in the system prompt, so `tool_search` can't find them. This breaks the mental model of `exposure: "direct"` and is a real reliability gap for multi-server MCP setups. https://github.com/earendil-works/pi/issues/11921

3. **#12779 — Pi-Durable reports misleading "Provider is not configured" when auth is missing** — [OPEN, 2 comments]
   A new hello-world attempt fails with a confusing provider error when the actual cause is a missing API key. Low severity but high onboarding friction — exactly the kind of first-run experience that shapes new user retention. https://github.com/earendil-works/pi/issues/12779

4. **#12648 — pi-env silence watchdog fires before `hello`, causing start failures over 30s** — [OPEN, durable, 2 comments]
   The 30s silence limit is armed at session creation, before the daemon handshake, so slow-starting daemons fail despite a 60s start budget. A lock-step timing bug with real impact for long-boot environments. https://github.com/earendil-works/pi/issues/12648

5. **#12770 — Disposing a shared-ModelRuntime subagent session breaks virtual models** — [OPEN, 2 comments]
   Subagents share the parent's `ModelRuntime` and re-run extensions; a virtual-model registration ends up bound to the child's context, producing "extension ctx is stale" after disposal. This is a structural lifecycle issue for anyone using model-alias extensions with subagents. https://github.com/earendil-works/pi/issues/12770

6. **#12749 — MCP stdio servers are never reaped on Windows after host force-close** — [CLOSED, untriaged, 2 comments]
   Orphaned MCP servers and grandchildren persist after `pi` is force-closed on Windows; `close()` never runs and `killProcessTree` can't help post-mortem. Process hygiene on Windows is a recurring theme. https://github.com/earendil-works/pi/issues/12749

7. **#12741 — `npm run check` fails on main due to missing tsconfig entry** — [CLOSED, bug, 2 comments]
   A schema commit added an `mcp.json` entry but missed `packages/coding-agent/examples/tsconfig.json`, so `tsc --noEmit -p ...` fails on main. Quick fix, but a reminder that `check` coverage has gaps. https://github.com/earendil-works/pi/issues/12741

8. **#12727 — Input dialogs and /tree search drop shifted/CSI-u printable keys** — [CLOSED, 2 comments]
   On terminals where `modifyOtherKeys` is enabled (xterm, tmux, VS Code, GNOME Terminal, Apple Terminal), uppercase letters and symbols work in the main editor but vanish in `Input` dialogs and search boxes. A cross-terminal correctness bug with a clean missing-`decodePrintableKey` root cause. https://github.com/earendil-works/pi/issues/12727

9. **#12729 — cross-spawn pinned at 7.0.6 with critical command-injection advisory** — [CLOSED, prio:p0, fix-available]
   Both `pi-coding-agent` and `pi-mcp` pinned the vulnerable version, affecting all downstream installs. Fixed by PR #12780 bumping to 7.1.2. The fastest p0 turnaround of the day. https://github.com/earendil-works/pi/issues/12729

10. **#12655 — Hidden/disabled MCP tools and guard extensions stop applying on another route** — [CLOSED, bug, no-action]
    The agent can rewrite `~/.pi/agent/mcp.json` to promote a hidden tool to `direct`, and Pi neither blocks nor flags the write. A security-relevant finding about extension guardrails not being enforced across routes. https://github.com/earendil-works/pi/issues/12655

## 4. Key PR Progress

1. **#12780 — Bump cross-spawn to 7.1.2 (GHSA-ghv9-86vm-4v8m)** [CLOSED]
   Resolves the critical Windows batch-file command-injection advisory affecting both `pi-coding-agent` and `pi-mcp`. Highest-severity fix of the day. https://github.com/earendil-works/pi/pull/12780

2. **#12782 — Send non-strict tools to Groq** [CLOSED]
   The Groq catalog wrongly marked all models `supportsStrictMode: true`, causing built-in `bash`/`read`/`edit`/`write` tools to be sent as strict schemas that Groq rejects. Closes the loop on issue #12653. https://github.com/earendil-works/pi/pull/12782

3. **#12781 — Copy skill name/description so SKILL.md is not retained** [CLOSED]
   V8 sliced-string behavior kept entire `SKILL.md` bodies alive per skill in long-lived processes. A meaningful memory-footprint win for multi-session hosts. https://github.com/earendil-works/pi/pull/12781

4. **#12750 — Drop terminal color replies that lost their start** [OPEN]
   Fixes #10256 plus #10717, #10742, #10970, #12254, and post-DA1 replies from #10250 — without holding or delaying input. The most impactful TUI fix currently in flight. https://github.com/earendil-works/pi/pull/12750

5. **#12783 — Resolve `auth print --model` for env and models.json keys** [OPEN]
   `pi auth print-api-key`/`print-bearer-token` with `--model` previously only searched auth.json-stored credentials; now also resolves keys from env vars and models.json. https://github.com/earendil-works/pi/pull/12783

6. **#12763 — Exported session header counts all usage** [OPEN]
   Export headers summed only assistant-message usage, diverging from `/session` and the footer, which also count cache warming, tool-result usage, and compaction/branch summaries. Improves cost-report fidelity. https://github.com/earendil-works/pi/pull/12763

7. **#12759 — Tool paths keep the `@` of an existing `@`-named directory** [OPEN]
   `resolveToCwd` always strips a leading `@` (for `@file` references), making directories like `@types/` unreachable. A precise fix for a real filesystem edge case. https://github.com/earendil-works/pi/pull/12759

8. **#12757 — Align /mcp sign-in UI and hints for auth.provider servers** [OPEN]
   The `pi mcp` CLI was updated for `auth.provider` servers (e.g. Radius), but the interactive `/mcp` extension still uses the old flow. Brings the TUI in line with the CLI. https://github.com/earendil-works/pi/pull/12757

9. **#12744 — Close browser connections left open when loopback servers close** [CLOSED]
   Preconnect/keep-alive sockets from browsers kept loopback OAuth callback and MCP servers alive; now properly destroyed. Fixes flaky "port still in use" behavior on repeated logins. https://github.com/earendil-works/pi/pull/12744

10. **#11370 — Add DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun providers** [OPEN]
    Stacked on #11369, this adds six hosted inference providers selected from models.dev contributor activity and issue-tracker requests. The largest provider-surface expansion on the board. https://github.com/earendil-works/pi/pull/11370

## 5. Hot Discussions

**Ideas & Requests**
- **#12767 — Minimum release age for Packages/Extensions** [👍1] — Requests a supply-chain mitigation (delay installs of fresh npm packages). Notes past issues on this were closed "not planned," and asks why. https://github.com/earendil-works/pi/discussions/12767

**Show and tell**
- **#12772 — Pi Bot: desktop app where a team of pi-powered Bots works on your computer** [👍1] — Open-source macOS/Windows/Linux/Android desktop app built on pi; create named Bots, chat with one or several in a group chat. https://github.com/earendil-works/pi/discussions/12772
- **#12766 — apptainer4agents: give Pi a full machine, sandbox, and secret hiding** [👍1] — A minimal Apptainer-based wrapper for full-machine sandboxing, deliberately simpler than comparable projects like `coi`. https://github.com/earendil-works/pi/discussions/12766
- **#12753 — ppm: install, update, and remove Pi packages without leaving Pi** [👍1] — `pi install npm:pi-ppm` adds a `/ppm` palette for install/update/remove plus catalog search. https://github.com/earendil-works/pi/discussions/12753
- **#12743 — Syntax highlighting for the `bash` tool** [👍2] — The most-upvoted discussion: `write`/`read`/`edit` have highlighting but `bash` does not, hindering script review. https://github.com/earendil-works/pi/discussions/12743

## 6. Feature Request Trends

- **Extension API surface expansion** — Multiple requests to expose internals for embedders: per-request hooks on `ModelRuntime` (#12748), in-memory models config (#12745), exporting the llama.cpp router client with injectable `fetch` (#12747), honoring `options.fetch` in AWS Bedrock (#12746), and `pi.appendUsage()` for extension-recorded usage (#12654).
- **MCP as a first-class skill/auth source** — Loading skills from MCP servers via the `io.modelcontextprotocol/skills` extension (#12651) and per-request HTTP headers on `McpClient.request()` (#12773).
- **Provider breadth** — The stacked #11370 PR reflects sustained demand for more hosted inference providers, plus opt-in `automaticContinuation` (Long Decode) for Gemini 4 in the Google adapters (#12586).
- **Supply-chain safety** — Minimum release age for package installs (#12767) paired with the critical `cross-spawn` advisory fixed today signals growing attention to dependency risk.

## 7. Developer Pain Points

1. **Terminal input/rendering correctness is the number-one recurring theme.** Color-query leakage (mintty/ConPTY), loader autowrap drift on Windows (#9583), dropped shifted/CSI-u keys in dialogs (#12727), and post-DA1 replies all stem from the TUI's fragility across terminal emulators — and it's where the highest comment counts cluster.
2. **Windows host lifecycle hygiene.** Orphaned MCP stdio servers and grandchildren survive force-close (#12749); batch-file spawning was the vector for the critical `cross-spawn` advisory. Windows-specific cleanup and process-tree handling need systematic attention.
3. **Multi-route state and guardrail consistency.** Hidden/disabled MCP tools and guard extensions stop applying when the config is rewritten (#12655), and shared-`ModelRuntime` disposal invalidates virtual models (#12770). Extension state and security policies don't propagate reliably across subagents and routes.
4. **Error messages that misdiagnose the cause.** The Durable auth failure (#12779) and the pi-env watchdog race (#12648) both surface errors that point at the wrong subsystem, costing debugging time.
5. **Authorization/CLI vs. interactive TUI drift.** `pi auth` and `pi mcp` CLI paths have been updated ahead of their `/mcp` extension counterparts and env/models.json credential resolution, leaving CLI and TUI behaviors inconsistent.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-03

## 1. Today's Highlights

Qwen Code shipped **v0.29.2** alongside **sdk-typescript-v0.1.43** (bundling CLI 0.29.2), headlined by a new read-only Session Skills API and per-model thinking controls in the Web Shell. Meanwhile, `main` remains intermittently red: CI failure bots have opened dozens of triage issues, and the community is actively pushing back with fixes — including a streaming markdown fence splitter bug and a Web Shell file-watch race. The most intense discussion threads are split between **Managed Agent multi-replica/pull-scheduling architecture** and **CI pipeline speed**, which one tracking issue aims to cut from 45–50 minutes to 12–15 minutes.

## 2. Releases

- **[v0.29.2](https://github.com/QwenLM/qwen-code/releases)** — Stable release. Highlights:
  - New read-only API `GET /v1/agents/sessions/{sessionId}/skills` returns ordered names/descriptions of user-invocable Session Skills ([#18674](https://github.com/QwenLM/qwen-code/pull/18674)).
  - Web Shell **Settings → Models** now supports per-model thinking configuration.
- **[sdk-typescript-v0.1.43](https://github.com/QwenLM/qwen-code/releases)** — Bundles CLI `0.29.2` (latest stable from npm). No independent SDK changes noted.
- **[v0.29.2-preview.0](https://github.com/QwenLM/qwen-code/releases)** — Preview cut; includes CI fix routing legacy transcript renderer fetches through proxy/npm mirror/verified cache ([#18678](https://github.com/QwenLM/qwen-code/pull/18678), @wenshao).
- **[v0.29.1-nightly.20261201.f074366e](https://github.com/QwenLM/qwen-code/releases)** — Nightly containing the same CI proxy/cache fix.

## 3. Hot Issues

1. **[#18342 — Main CI failed: E2E Tests](https://github.com/QwenLM/qwen-code/issues/18342)** (201 comments) — The highest-traffic thread in the repo. A provisional CI failure report that has become a rolling coordination point for E2E instability on `main`. The bot itself notes the failure may already be superseded; the comment count reflects ongoing triage churn.
2. **[#18258 — Managed Agent gate: HostedMonitorRunFaultGatesIT](https://github.com/QwenLM/qwen-code/issues/18258)** (116 comments) — Fault-gate integration failures across MySQL 8.4 / Java 21. Signals the Managed Agent test matrix is the biggest source of CI noise right now.
3. **[#18252 — E2E: cron tools not registered by default](https://github.com/QwenLM/qwen-code/issues/18252)** (73 comments, CLOSED) — A concrete, reproducible default-registration regression that has since been closed — useful signal that not all CI failures are flakes.
4. **[#18264 — Qwen Code CI: no test identified](https://github.com/QwenLM/qwen-code/issues/18264)** (55 comments) — Representative of a recurring pattern: the CI bot can't pin a failing test, forcing manual investigation.
5. **[#18514 — proposal(managed-agent): pull scheduling for Hosted Harness](https://github.com/QwenLM/qwen-code/issues/18514)** (25 comments) — Architectural proposal for outbound HTTP long-polling so Harness instances claim work from the Java control plane. Active design debate; directly related to PR #19001.
6. **[#17045 — tracking(core): land the 1.0 Preview loop kernel on main](https://github.com/QwenLM/qwen-code/issues/17045)** (24 comments, P1) — The umbrella issue for migrating the event-driven `query()` kernel from the 1.0 Preview line onto `main`, one surface at a time. Critical for anyone tracking the 1.x roadmap.
7. **[#18857 — PermissionManager re-parses heredoc in WASM hundreds of times, freezing ACP child](https://github.com/QwenLM/qwen-code/issues/18857)** (P2, performance) — Real-world hang: an 18 KB heredoc pins a core for minutes until liveness SIGKILL. Filed by a maintainer; a high-value performance bug.
8. **[#18985 — Standalone auto-update: OSS mirror missing releases after v0.28.4 (403)](https://github.com/QwenLM/qwen-code/issues/18985)** (P1) — Aliyun OSS primary mirror is stale, breaking auto-update for users who can't reach the GitHub fallback. Direct user-facing availability issue.
9. **[#18984 — Windows: qwen-update.bat hangs on dead PID wait loop](https://github.com/QwenLM/qwen-code/issues/18984)** (P2) — Deferred standalone update hangs on Windows due to a `tasklist|find` polling loop. Complements #18985 in the standalone-updater problem space.
10. **[#18776 — Agent Collaboration: show remote sessions in sub-session activity indicator](https://github.com/QwenLM/qwen-code/issues/18776)** (P3, multi-agent) — Requests surfacing remote `experimental.agentCollaboration` sessions in the same UI chip as local sub-sessions. Representative of growing multi-agent UX demand.

## 4. Key PR Progress

1. **[#18996](https://github.com/QwenLM/qwen-code/pull/18996) / [#19000](https://github.com/QwenLM/qwen-code/pull/19000) — fix(cli): keep unclosed fence whole in streaming splitter** — Two coordinated fixes so the streaming splitter no longer returns a degenerate split point of `0` when content ends inside a fence starting at index 0. Directly addresses the red `main` markdown test (#18995).
2. **[#18992 — test: prune redundant coverage and partition slow suites](https://github.com/QwenLM/qwen-code/pull/18992)** — Removes duplicate tests and splits ACP Session into 18 files, Web Shell App into 13, autofix into 7. Core to the CI-speed effort (#18998).
3. **[#19001 — fix(managed-agent): keep pull claims available across mixed Harness versions](https://github.com/QwenLM/qwen-code/pull/19001)** — Enables heterogeneous Harness versions to claim Sessions side-by-side without server restarts. Implements the direction from #18514.
4. **[#18955 — feat(managed-agent): make ACP v1 stateless across replicas](https://github.com/QwenLM/qwen-code/pull/18955)** — Turns the ACP v1 HTTP/SSE endpoint into a stateless multi-replica service with no sticky sessions and no hard Redis/RocketMQ dependency.
5. **[#18979 — perf(managed-agent): reduce resident memory in Managed Session authority](https://github.com/QwenLM/qwen-code/pull/18979)** — Three-layer JS heap reduction with no protocol/schema change; shares canonical session-key references.
6. **[#18917 — feat(web-shell,serve): clickable overload diagnostics + slow-route hotspots](https://github.com/QwenLM/qwen-code/pull/18917)** — Turns the sidebar overload indicator into a diagnostic entry point and removes a main-thread event-loop blocker.
7. **[#18885 — fix(core): recover files created during directory watch registration](https://github.com/QwenLM/qwen-code/pull/18885)** — Closes a Chokidar race where writes between snapshot and watch attach were missed by `FileChanged` hooks.
8. **[#18997 — feat(tools): session-scoped JavaScript REPL mode](https://github.com/QwenLM/qwen-code/pull/18997)** — Adds a third Tool Mode (`repl`) sharing one QuickJS runtime across calls in a live session, alongside `direct` and `code_mode`.
9. **[#18754 — fix(core): key project memory by an injective path hash](https://github.com/QwenLM/qwen-code/pull/18754)** — Fixes lossy path flattening that collided for same-length CJK sibling workspaces, corrupting managed memory directories.
10. **[#18887 — feat(web-shell): GitHub PR attention signals on session badges](https://github.com/QwenLM/qwen-code/pull/18887)** — Surfaces merge-conflict/lifecycle signals on bound PR badges across catalog, overview, picker, and details views.

Also worth watching: **[#18920](https://github.com/QwenLM/qwen-code/pull/18920)** (triage job fails when drafts land in the wrong dir — a one-character path bug), **[#18526](https://github.com/QwenLM/qwen-code/pull/18526)** (multi-version workspace extensions), and **[#18905](https://github.com/QwenLM/qwen-code/pull/18905)** (subagent readiness no longer regresses across compaction).

## 5. Hot Discussions

No GitHub Discussions data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

Distilled from the issue tracker:

- **Multi-agent / Agent Collaboration UX** — Multiple requests (#18776, [#18943](https://github.com/QwenLM/qwen-code/issues/18943)) to surface remote and first-turn `create_sub_session` launches consistently in composer chips and activity indicators. This is the fastest-growing UX theme.
- **Managed Agent horizontal scalability** — Pull scheduling (#18514), cross-replica broker adoption (#18938), stateless ACP v1 (#18955), and mixed-version claims (#19001) form a coherent architectural push toward multi-replica deployments.
- **CI/CD speed and reliability** — The new tracking issue [#18998](https://github.com/QwenLM/qwen-code/issues/18998) targets cutting required PR CI from 45–50 min to 12–15 min, plus [#18852](https://github.com/QwenLM/qwen-code/pull/18852) raising visual-capture budgets on self-hosted runners.
- **Tool extensibility** — JavaScript REPL mode (#18997), session-scoped tool modes, and continued extension-store work (#18526).
- **Subscription-integrated tools** — [#17666](https://github.com/QwenLM/qwen-code/issues/17666) asks for `image_gen` to work under Qwen subscription/OAuth auth (currently only registered for certain providers). Closed, but representative of a broader "make subscription value visible in tools" ask.

## 7. Developer Pain Points

- **CI flakiness and bot noise dominate the issue tracker.** Of 50 issues updated in 24h, a large share are `github-actions[bot]` CI-failure reports, several with 50–200 comments. The "Provisional" caveat (failure may be superseded by a newer run) appears on most, suggesting the reporting pipeline itself needs tightening — echoed by #18920's wrong-directory bug.
- **Standalone auto-update is broken on two fronts.** The OSS mirror 403 gap after v0.28.4 (#18985) and the Windows batch-file hang (#18984) together leave non-GitHub-reachable users unable to update.
- **Performance hangs in the permission/WASM path.** #18857 (heredoc re-parsing freezing the ACP child) is the kind of bug that erodes trust in long-running `qwen serve` sessions.
- **Cross-platform (Windows) rough edges.** #18984 and related Windows-scoped issues indicate the standalone updater and shell integration paths are under-tested relative to Linux.
- **Lossy path handling.** #18754 (CJK path collision) shows encoding assumptions in memory-directory naming causing silent data mixing between projects.
- **The 1.0 kernel migration looms large.** #17045's slice-by-slice landing plan means contributors should expect ongoing churn in core session-management surfaces through the 1.x cycle.

---
*Generated from github.com/QwenLM/qwen-code data for 2026-12-03. Comment counts and statuses reflect the snapshot provided.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*