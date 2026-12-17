# AI CLI Tools Community Digest 2026-12-17

> Generated: 2026-12-17 01:45 UTC | Tools covered: 7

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
**Data window:** 2026-12-17 community digests · **Tools covered:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI landscape is in a **stabilization phase following a feature-explosion cycle**. The dominant story today is not new capabilities but **trust erosion at the operational layer**: shared quota economics (Codex), silent failures that masquerade as success (Gemini CLI, Claude Code), and session-state corruption around undo/fork (OpenCode, Pi). Meanwhile, vendors are quietly building the *governance and sandboxing* substrate — Guardian v3 shadow reviews (Codex), fail-closed sandbox policies (Gemini CLI), read-only teammate budgets (Qwen Code) — suggesting the next competitive axis is **reliable autonomy**, not raw model capability. Multi-platform parity (Windows ConPTY in Pi, AppContainer in Copilot CLI, Wayland in Gemini) remains a persistent, unglamorous tax on adoption. Overall, the ecosystem is maturing from "demo-able agents" toward "auditable agents," with the friction concentrated exactly where production teams pay the price.

---

## 2. Activity Comparison

| Tool | Issues (hot/tracked) | PRs (24h) | Discussions | Release Status | Notes |
|---|---|---|---|---|---|
| **Claude Code** | 10+ active, 1 dominant (#27302, 349c/543👍) | 1 (closed) | N/A (not provided) | 3 patches (v2.1.349–351) | MCP event subscriptions shipped |
| **OpenAI Codex** | 10+ active, 1 dominant (#58530, 189c/223👍) | 10+ (all `copyberry[bot]`, merged) | 15+ (Ideas/Q&A/Show&Tell active) | 2 alphas (0.179.x, 0.180.x) | Quota crisis dominates everything |
| **Gemini CLI** | 10+ active (p1s present) | 10+ (security-heavy) | N/A (not provided) | 1 nightly (v0.76.0) | Quiet release, loud issue tracker |
| **GitHub Copilot CLI** | 10 active, 2 platform-critical | 0 | N/A (not provided) | 3 releases (v1.0.128–129-1) | Agent Plugins 1.1 + regressions |
| **OpenCode** | 10+ active | 10+ (multi-server sweep) | N/A (not provided) | **No releases** | Heavy PR activity, zero shipping |
| **Pi** | 10 active (1 mega-thread, 104c) | 10+ (Windows + Canvas) | 1 (Show & Tell) | **No releases** | Canvas plugin series landing |
| **Qwen Code** | 10 active (CI-dominated) | 10+ (Web Shell burst) | N/A (not provided) | 1 release (v0.30.5) | Supersedes failed v0.30.4 |

**Read:** Claude Code and Codex have the **loudest single-thread engagement** (both ~200+ comments, 200+ reactions on one issue each). Qwen Code's issue tracker is **CI-noise-inflated** (#14724 has 792 comments — a bot-driven gate failure, not organic demand). OpenCode and Pi are **PR-dense but release-quiet**, indicating active development cycles mid-sprint. Copilot CLI's **zero-PR day** alongside three releases suggests a **vendor-controlled contribution model**.

---

## 3. Shared Feature Directions

Requirements surfacing independently across multiple communities:

| Theme | Tools | Specific Need |
|---|---|---|
| **Session-state integrity (undo/redo/fork)** | OpenCode (#71883, #71896, #62138), Claude Code (#98120, data-loss), Pi (#13259, #13243) | A coherent model for resurrecting, truncating, and forking conversation history without hidden state leaks |
| **Sandboxing & permission transparency** | Gemini CLI (#19873, #30579), Copilot CLI (#5777, #5783), Codex (#68680) | Users want to *know* what runs sandboxed, want fail-closed defaults, and want `ask` to actually ask |
| **Multi-account / multi-identity** | Claude Code (#27302, top-voted), Codex (#68617), Copilot CLI (#2107) | Same connector/host under multiple identities; stable env signals for MCP servers |
| **Windows as first-class platform** | Pi (#7547, 104c; #13225 ConPTY), Copilot CLI (#5591, #5473, #5734), Codex (#64618, #28507), Claude Code (#110817) | ConPTY, credential hygiene, process churn — Windows is consistently the weakest link |
| **Silent failures with no diagnostics** | Claude Code (#110817, #118035), Gemini CLI (#22323), Qwen Code (#14918, #19587), Pi (#12779) | Every tool has a class of "behavior changed with no user-visible explanation" bugs |
| **Context efficiency / compaction control** | Gemini CLI (#22745 AST, #19561), Codex (#64264), OpenCode (#71912), Qwen Code (#14215) | AST-aware reads, model-switch compaction, prompt-cache-friendly immutability |
| **Resource-hygiene contracts** | OpenCode (#6845, #70853, #63099), Claude Code (#117429 inotify), Pi (#13230) | Snapshot folders, inotify watches, background re-spawns — resource accounting isn't a first-class invariant |
| **Governance / repo-owned policy** | Codex (#67061, #66171, #37611), Gemini CLI (#18397 per-workspace policy) | Instruction inheritance, override semantics, enterprise capability gating |

---

## 4. Differentiation Analysis

**Claude Code — the platform-layer bet.**
Anthropic is shipping *architectural* features (MCP event subscriptions, plugin ecosystem) faster than competitors, but is paying for it with **observability debt**: the majority of its top issues are silent model swaps, unnamed hook failures, and invisible permission denials. Target user: teams with existing connector/plugin workflows. Approach: tight vertical integration with Anthropic's API and platform.

**OpenAI Codex — the economics battleground.**
Codex's community is uniquely **monetization-polarized**: the top two threads are quota grievances, not bugs. Underneath, the engineering pipeline (Guardian v3, image dedup, SDK ergonomics) is the most *infrastructure-forward* of the group — signs of a team bracing for enterprise/cost concerns. Target user: Plus/Pro subscribers with high inference budgets. Approach: shared-pool usage economics with opt-in telemetry for debugging.

**Gemini CLI — the security-hardening cycle.**
Today's Gemini activity is dominated by *patching*: path traversal in checkpoints (#30705), sandbox fail-closed (#30579), system-prompt telemetry leak (#30698), command-injection in CI scripts (#30702). This is a repo **repaying foundational debt** while API-compat and platform issues (Wayland, 128-tool ceiling) accumulate. Target user: Linux/macOS developers on Google Cloud. Approach: multi-surface (Desktop, VS Code, ACP) with a philosophical debate (#19873) over POSIX-tool affinity.

**GitHub Copilot CLI — the enterprise-integration play.**
Agent Plugins 1.1, Entra/SSO paths, and org-managed model defaults show Copilot CLI is optimized for **governed enterprise deployment**, not hobbyist experimentation. But this same enterprise focus exposes it to **credential-vault and auth-flakiness** issues with machine-wide blast radius. Target user: Microsoft 365 / GitHub Enterprise tenants.

**OpenCode — the mid-sprint hardener.**
Ten-plus PRs, all scoped fixes for multi-server isolation and session state — a *stability-focused* sprint. No releases, no discussions. Target user: power users running multiple endpoints concurrently.

**Pi — the extensibility polyglot.**
The Canvas plugin series (5 PRs landed same-day) and the pi-stack runtime discussion show Pi is **leaning into a modular runtime model**. Windows is a top engagement thread (104 comments). Target user: tinkerers building on Pi rather than consuming it.

**Qwen Code — the self-hosted infrastructure candidate.**
CI/CD noise and ECS infrastructure issues (#18603 container leaks, #10038 runner migration) dominate. Web Shell PRs from `wenshao` show a **UNIX-philosophy tool with serious devops overhead**. Target user: teams self-hosting on their own model infrastructure.

---

## 5. Community Momentum & Maturity

**Highest momentum (organic engagement):**
- **OpenAI Codex** — 500+ combined reactions on quota issues; the tracker is a *live referendum* on pricing.
- **Claude Code** —#27302 at 543👍 after ~10 months signals a durable, unresolved need with staying power.
- **Pi** — 104-comment Windows thread shows a hungry, opinionated user base.

**Fastest iteration velocity:**
- **Claude Code** (3 patches/day) and **Codex** (multiple alphas + 10 PRs/day) — both shipping continuously.
- **OpenCode** (10+ PRs, no releases) — sprint-mode hardening.
- **GitHub Copilot CLI** (3 releases in 24h) — but with **regression risk** (Intel Mac failure, frontmatter break) indicating release QA pressure.

**Maturity indicators:**
- **Most mature processes:** Codex (bot-authored PR pipeline, shadow-review infrastructure), Qwen Code (bot-filed CI issues, autofix PRs).
- **Least mature processes:** Qwen Code (CI thread with 792 comments indicates chronic flakiness), Copilot CLI (regressions shipping alongside features).
- **Longest-running unresolved issue:** Claude Code #27302 (since February) and Codex #28507 (since June) — both capacity/identity problems, not bugs; these are **product decisions, not engineering tasks.**

**Contribution model:**
- **Community-driven:** OpenCode, Pi, Gemini CLI (large external PR volume).
- **Vendor-controlled:** Codex (`copyberry[bot]` only), Copilot CLI (0 community PRs today), Claude Code (1 closed PR).

---

## 6. Trend Signals

**Signal 1 — Cost/limit transparency is now a first-class product surface.**
Codex's #67942 documents a **3x discrepancy between advertised and actual token weighting**; #68137 quantifies a 51% reduction. Users are building *measurement infrastructure* to audit vendor claims. **Implication:** vendoring teams must publish per-model token multipliers and provide self-service usage forensics, or lose high-spend accounts.

**Signal 2 — "Silent fallback" is the new security boundary.**
Across Claude Code (#118022, #118035), Gemini (#22323), and Copilot CLI (#5783), users cannot distinguish *completion from truncation*, *success from silent denial*, or *chosen model from substituted model*. **Implication:** agents that can't prove their own state are unsuitable for regulated/audited workflows regardless of capability.

**Signal 3 — Resource contracts are the emerging battleground.**
Snapshot folders at 169 GB (OpenCode), per-step RegExp compilation consuming 24–32% CPU (#63099), 30 process spawns/min (Copilot #5734), and persistent inotify watches (Claude Code #117429) form a class of **"agents that quietly tax your machine."** Expect resource budgets to become table stakes.

**Signal 4 — Windows parity is the largest unaddressed platform gap.**
Every tool with a Windows sub-community reported severe issues: ConPTY gaps (Pi), credential vault flood (Copilot), capacity/auth instability (Codex), hook failures (Claude Code). **Implication:** the enterprise Windows developer segment is under-served and being visibly alienated.

**Signal 5 — Sandboxing is converging on fail-closed defaults.**
Gemini's corrupt-policy fix (fail closed, #30579), Copilot's computer-use-off-by-default, Codex's credential-file masking (#68680) — three independent teams reached the same conclusion: **default-allow sandboxing is untenable**.

**Reference value for developers:**
1. **Instrument your agent loops** — if you can't detect MAX_TURNS-as-success, you can't automate safely.
2. **Treat session state as a schema** — undo/fork/history resurrection bugs (#71883, #98120, #13259) are a class, not incidents.
3. **Budget for platform tax** — assume Windows/Wayland/older-hardware regressions will block ~10–20% of your team.
4. **Audit vendor token-weighting claims** — measurement is now table stakes for cost governance.

---

*Report compiled from 2026-12-17 community digests across 7 AI CLI projects. N/A fields reflect upstream channel design, not inactivity.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-17 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

> Note: The PR dataset shows `Comments: undefined` (not captured in the export). Ranking below is based on attention proxies: recency of updates, cross-referencing Issues, and topical centrality to the ecosystem.

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|-----------|---------------|----------------------|--------|
| 1 | **mcp-builder fix** ([PR #1742](https://github.com/anthropics/skills/pull/1742)) | Fixes `streamable_http_client` import rename & custom headers for `mcp>=2.0.0` | Tied to [Issue #1668]; breaks core MCP connection script in `skills/mcp-builder` | OPEN (updated 2026-10-08) |
| 2 | **skill-creator eval isolation** ([PR #1298](https://github.com/anthropics/skills/pull/1298)) | Isolates trigger evals; fixes Windows subprocess + runtime failure handling | Addresses false-miss trigger scoring, a recurring theme in [Issue #556](https://github.com/anthropics/skills/issues/556) & [Issue #1352](https://github.com/anthropics/skills/issues/1352) | OPEN |
| 3 | **Notion spec-to-implementation + resume auditor** ([PR #1245](https://github.com/anthropics/skills/pull/1245)) | Turns product/tech specs into actionable Notion tasks; quantitative resume auditing | High-value workflow automation; long-open since June 2026 | OPEN |
| 4 | **pyxel retro game dev** ([PR #525](https://github.com/anthropics/skills/pull/525)) | 2D retro game building/debugging/playtesting in Python (pixel art, tilemaps, sound) | Oldest active PR (Mar 2026), still updated Dec 2026 — strong maintainer interest | OPEN |
| 5 | **document-typography** ([PR #514](https://github.com/anthropics/skills/pull/514)) | Typographic QC: prevents orphan wraps, widow paragraphs, numbering misalignment | Universal appeal — "affects every document Claude generates" | OPEN |
| 6 | **webapp-testing hardening** ([PR #1980](https://github.com/anthropics/skills/pull/1980)) | Removes `shell=True` (CWE-78 command injection) in `with_server.py` | Security-focused; complements element-reporting fixes in [PR #1976](https://github.com/anthropics/skills/pull/1976) | OPEN |
| 7 | **docx LibreOffice timeout fix** ([PR #1792](https://github.com/anthropics/skills/pull/1792)) | Reports timeout as error; verifies revision marks removed | Reliability fix for document pipeline | OPEN |
| 8 | **proofcore-contract-auditor** ([PR #1771](https://github.com/anthropics/skills/pull/1771)) | Solidity/Rust static analysis + audit proofs anchored on TON Blockchain | Novel Web3 vertical; community curiosity | OPEN |

---

## 2. Community Demand Trends (from Issues)

Distilled from the 15 highest-comment Issues:

- **Workflow / Enterprise Collaboration** — [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): org-wide skill sharing without manual `.skill` file transfer. Strongest signal of unmet need.
- **Evaluation & Trigger Reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (13 comments): `run_eval.py` yields 0% trigger rate. [Issue #1352](https://github.com/anthropics/skills/issues/1352) reports the same bug via parallel-worker UUID cross-matching. This is the *most replicated technical complaint*.
- **Skill Governance & Trust Boundaries** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments — the single most-discussed Issue): community skills impersonating `anthropic/` namespace. Indicates demand for **verified/signed skills**.
- **Context Efficiency** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill injects ~156k tokens in one call. Pushes toward token-budgeted/lazy-load skills.
- **Cross-Platform Robustness** — [Issue #1120](https://github.com/anthropics/skills/issues/1120): Windows `AF_UNIX` crash in xlsx. Windows support is a persistent gap.
- **Proposed New Directions** — `compact-memory` symbolic notation ([#1329](https://github.com/anthropics/skills/issues/1329)), Reasoning Quality Gate Pipeline ([#1385](https://github.com/anthropics/skills/issues/1385)), and `agent-governance` ([#412](https://github.com/anthropics/skills/issues/412), closed) suggest rising appetite for **agent self-management, safety, and quality-gating** skills.

**Top 3 anticipated directions:** (1) org-level sharing/distribution, (2) eval & trigger accuracy tooling, (3) trust/verification infrastructure.

---

## 3. High-Potential Pending Skills (Active PRs, Not Yet Merged)

PRs with sustained update activity (still being touched in late 2026) — likely to land:

| Skill | PR | Why It's Promising | Last Updated |
|-------|----|--------------------|--------------|
| **pyxel** | [#525](https://github.com/anthropics/skills/pull/525) | 9+ months of continued maintenance; author is upstream Pyxel creator (kitao) | 2026-12-13 |
| **document-typography** | [#514](https://github.com/anthropics/skills/pull/514) | Broad applicability; low-risk addition | 2026-03-13 |
| **scnet-hpc** | [#1615](https://github.com/anthropics/skills/pull/1615) | Niche but complete SSH+Slurm workflow; clean scope | 2026-08-24 |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Zero-cost Markdown→MP4 with voiceover; high demo appeal | 2026-09-15 |
| **Notion spec-to-impl** | [#1245](https://github.com/anthropics/skills/pull/1245) | Enterprise workflow value; still updated Oct 2026 | 2026-10-15 |
| **xlsx external-links fix** | [#2019](https://github.com/anthropics/skills/pull/2019) | Fixes #2013; correct scoping of defined names | 2026-11-03 |
| **docx orphaned-comment detection** | [#1734](https://github.com/anthropics/skills/pull/1734) | Document QC gap-filler | 2026-09-25 |
| **skill-creator packaging self-inclusion fix** | [#1796](https://github.com/anthropics/skills/pull/1796) | Fixes archive-includes-itself bug; widely felt | 2026-12-12 |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is reliability and trust at the infrastructure layer — accurate skill triggering, secure/isolated execution, and verified provenance — rather than new skill ideas themselves.**

Community members are increasingly treating Skills as production dependencies: they want evals that don't silently report 0%, namespaces they can trust, Windows parity, and token budgets that don't exhaust context. New-skill PRs (games, video, Web3) are plentiful, but the highest-engagement discussions cluster around **making the existing Skill system dependable and governable** — a maturation signal for the ecosystem.

---

# Claude Code Community Digest — 2026-12-17

## 1. Today's Highlights

Anthropic shipped three rapid-fire patch releases (v2.1.349 → v2.1.351) in the last 24 hours. The standout is **v2.1.349**, which introduces **opt-in MCP server event subscriptions** for Pro/Max/Ultra users and adds **Claude Platform**, a built-in plugin that searches Claude API docs on demand. Meanwhile, the community's longest-running feature request — multi-account Connector support (#27302) — continues its reign at 349 comments and 543 👍.

---

## 2. Releases

| Version | Key Changes |
|---|---|
| **v2.1.351** | Bug fixes and reliability improvements |
| **v2.1.350** | Bug fixes and reliability improvements |
| **v2.1.349** | • **MCP event subscriptions** (opt-in beta, Pro/Max/Ultra) — see [docs](https://code.claude.com/docs/en/mcp) · feedback via [#issues](https://github.com/anthropics/claude-code/issues)<br>• **Claude Platform** plugin — built-in plugin that searches Claude API docs as you work |

The MCP event subscription feature is the most architecturally significant change here, enabling Claude Code to react to server-side events rather than relying purely on request/response tool invocation. Expect community experimentation to ramp up over the coming days.

---

## 3. Hot Issues

1. **[#27302 – Support multiple Connector accounts](https://github.com/anthropics/claude-code/issues/27302)** `OPEN` · 349 comments · 👍 543
   The top-voted issue on the tracker, open since February. Users need to connect the same connector (GitHub, Slack, etc.) under different accounts simultaneously in Claude/Claude Code on web. The massive engagement signals this is a blocker for teams with multi-org workflows.

2. **[#103373 – Computer use `request_access` auto-denied in Projects threads](https://github.com/anthropics/claude-code/issues/103373)** `OPEN` · Windows · 11 comments
   Remote Control sessions driven from a Claude Projects thread silently auto-deny permission prompts. This breaks the remote computer-use workflow entirely for affected users — a security-relevant bug because denials are invisible.

3. **[#110817 – Desktop hook "gave no usable answer" on every tool call](https://github.com/anthropics/claude-code/issues/110817)** `OPEN` · Windows · 4 comments
   Every tool call shows a hook failure notice with no hook name, making it undebuggable. Highlights a broader gap: hook observability in the Desktop Code tab.

4. **[#116688 – Unicode escapes silently decoded in tool inputs](https://github.com/anthropics/claude-code/issues/116688)** `OPEN` · macOS · 3 comments
   The model writes `\uXXXX` escapes in Bash/Write tool inputs, and Claude Code decodes them before execution. A subtle correctness issue with potential security implications, since transcript and executed command diverge.

5. **[#88184 – `claude agents --json` reverts other programs' termios state](https://github.com/anthropics/claude-code/issues/88184)** `OPEN` · WSL · 3 comments
   On exit, Claude Code restores a stale startup termios snapshot, clobbering raw mode set by other programs. Reproducible with bare `openpty()` — a genuine terminal-hygiene bug.

6. **[#114408 – Plugin `InstructionsLoaded` hook doesn't fire](https://github.com/anthropics/claude-code/issues/114408)** `OPEN` · Linux · 3 comments
   Same hook works from `settings.json` but not from a plugin manifest. Plugin authors lose parity with core hook configuration — relevant as plugin ecosystem matures.

7. **[#107466 – Read tool misreports unencrypted PDFs as password-protected](https://github.com/anthropics/claude-code/issues/107466)** `OPEN` · Windows · 3 comments
   Only triggers when the `pages` parameter is set. Narrows the repro enough that this should be quick to fix, but PDF workflows are common in research/legal contexts.

8. **[#118035 – Default model silently changed from Opus to Fable 5.2](https://github.com/anthropics/claude-code/issues/118035)** `OPEN` · 1 comment
   A Max-plan user's explicitly-saved default was silently replaced. Model-selection trust issues are high-severity for power users; watch this one for confirmation/pattern.

9. **[#118022 – Safety classifier halts benign genealogy session; silent mid-session fallback](https://github.com/anthropics/claude-code/issues/118022)** `OPEN` · 1 comment
   Two false positives in one session plus an unannounced model downgrade. The "silent fallback" element is the more concerning part — users need visibility when the backend model changes.

10. **[#98120 – Forked Remote Control session can't reconnect; `/teleport` severs transcript chain](https://github.com/anthropics/claude-code/issues/98120)** `OPEN` · macOS · `data-loss`
    Tagged data-loss: a forked session writes `parentUuid: null` after `/teleport`, breaking the conversation chain. Rare but severe for anyone using Desktop + Remote Control forking workflows.

---

## 4. Key PR Progress

Only **one PR** was updated in the last 24 hours, and it has already been **closed**:

1. **[#40572 – Add support for global Hookify rules](https://github.com/anthropics/claude-code/pull/40572)** `CLOSED` · DeiAsPie
   Would have loaded Hookify rules from `~/.claude/` alongside project-level `.claude/`, enabling cross-project hook rules. Closed — worth watching whether maintainers implement an equivalent path, since global hook configuration is a recurring ask.

No other PRs moved in the last 24h. The pipeline is quiet on the community-contribution side; this is typical after a burst of releases.

---

## 5. Hot Discussions

No Discussion data was provided for this digest window — section omitted.

---

## 6. Feature Request Trends

Distilled from open issues and label patterns:

- **Multi-identity / multi-account connectors** — The dominant request by engagement. Teams want the same connector bound to different accounts in a single workspace ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Global-scope configuration** — Hookify global rules PR ([#40572](https://github.com/anthropics/claude-code/pull/40572)) reflects demand for `~/.claude/`-level config parity with project scope.
- **Desktop UX controls** — Requests to prevent computer-use from minimizing all windows ([#114964](https://github.com/anthropics/claude-code/issues/114964)), label sleeping Remote Control sessions with a wake button ([#113917](https://github.com/anthropics/claude-code/issues/113917)).
- **Hooks & plugin parity** — Plugin-scoped `InstructionsLoaded` ([#114408](https://github.com/anthropics/claude-code/issues/114408)) and reachable plugin disable flows ([#95372](https://github.com/anthropics/claude-code/issues/95372)) are recurring themes.
- **MCP subscriptions** — Now partially addressed in v2.1.349; expect follow-up requests for finer-grained filtering and non-beta availability.

---

## 7. Developer Pain Points

Recurring frustrations across the last 24h of issues:

1. **Silent failures with no diagnostics** — Hooks that don't name themselves ([#110817](https://github.com/anthropics/claude-code/issues/110817)), auto-denied permissions with no prompt ([#103373](https://github.com/anthropics/claude-code/issues/103373)), silent model swaps ([#118035](https://github.com/anthropics/claude-code/issues/118035), [#118022](https://github.com/anthropics/claude-code/issues/118022)). The theme: **behavior changes without user-visible explanation.**

2. **Identity mismatches between desktop and CLI** — Plugins provisioned by the desktop load as `@inline` but can't be disabled via CLI ([#95372](https://github.com/anthropics/claude-code/issues/95372)). The two surfaces disagree on who owns what.

3. **Output truncation on pipes and large payloads** — `claude plugin test` loses output tails yet exits 0 ([#103055](https://github.com/anthropics/claude-code/issues/103055), [#109252](https://github.com/anthropics/claude-code/issues/109252)). Breaks CI wrappers and scripted usage.

4. **Session-state bugs with real fallout** — Termios clobbering ([#88184](https://github.com/anthropics/claude-code/issues/88184)), transcript chain severing on `/teleport` ([#98120](https://github.com/anthropics/claude-code/issues/98120)), sleeping sessions invisible to search ([#115898](https://github.com/anthropics/claude-code/issues/115898)). Power users doing remote/forked workflows bear the brunt.

5. **Resource leaks** — Persistent inotify watches per repo directory for entire sessions ([#117429](https://github.com/anthropics/claude-code/issues/117429)). Matters at scale for monorepo users.

6. **Scheduling/routines fuzziness** — Fabricated "now + 365 days" next-fire times ([#95920](https://github.com/anthropics/claude-code/issues/95920)) and UI hiding one-shot cron jobs ([#116198](https://github.com/anthropics/claude-code/issues/116198)). Routine behavior is hard to trust when the UI misreports it.

---

*Links above point to `github.com/anthropics/claude-code`. Counts reflect data as of 2026-12-17.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-17

## 1. Today's Highlights

The Codex community is dominated by the **December 2026 shared ChatGPT/Codex quota rollout**, which has triggered the highest-engagement issue in the tracker (#58530, 189 comments, 223 👍) plus a wave of regression reports alleging 40–50%+ drops in usable allowance, overnight depletion, and early weekly resets. On the engineering side, the team continues landing infrastructure PRs around Guardian v3 shadow reviews, rollout image deduplication/storage, and TUI polish, with two alpha releases (0.179.0-alpha.5, 0.180.0-alpha.2) shipped in the last 24h. A second cluster of bugs concerns Codex Cloud/Desktop capacity and auth failures on Windows, and persistent MCP/audio-tool failures on macOS.

---

## 2. Releases

Two alpha releases in the last 24h; both are minimal notes with no published changelog detail:

- **rust-v0.180.0-alpha.2** — [Release](https://github.com/openai/codex/releases) (0.180.0-alpha.2)
- **rust-v0.179.0-alpha.5** — [Release](https://github.com/openai/codex/releases) (0.179.0-alpha.5)

Notably, issue #68454 reports a **GPT-6.3 Astra capability regression after updating to 0.178.0-alpha.5**, so users on the alpha channel should watch model-behavior changes across these builds.

---

## 3. Hot Issues

1. **[#58530](https://github.com/openai/codex/issues/58530) — Preserve ChatGPT High / Codex/Work access on Plus under December limits** (189 comments, 223 👍). The single most-engaged thread in the tracker; a structured appeal to keep high-capability model access for Plus subscribers during the quota merge. Community reaction is strongly supportive — this is the de facto coordination point for limit-related feedback.

2. **[#64618](https://github.com/openai/codex/issues/64618) — Windows Desktop: repeated capacity errors + 329–359s server-directed retries despite available Plus quota** (99 comments). Reproduced over native HTTP/SSE, suggesting a server-side capacity/routing problem rather than a client bug. High comment volume indicates broad Windows impact.

3. **[#28507](https://github.com/openai/codex/issues/28507) — "Selected model is at capacity" (Pro 5x, Windows)** (66 comments, 53 👍). A long-running (since June) capacity issue that remains open, now compounding with the December quota changes.

4. **[#66659](https://github.com/openai/codex/issues/66659) — macOS Dots: local project/thread ops fail with MCP -32000** (59 comments, 25 👍). Breaks the Dots workflow for Plus users on bundled CLI 0.176.0-alpha.10; a clear MCP integration regression.

5. **[#62212](https://github.com/openai/codex/issues/62212) — Unsupported audio tool output causes later text-only turns to return HTTP 400** (40 comments). Session-level poisoning bug: one bad audio tool result corrupts subsequent turns. Notable for being deterministic and reproducible.

6. **[#38128](https://github.com/openai/codex/issues/38128) — Remote Control blocks ChatGPT Android enrollment on GrapheneOS** (39 comments, 15 👍). Host enrollment succeeds but no client claims the pairing code — a safety-check/remote edge case affecting a privacy-focused OS community.

7. **[#68137](https://github.com/openai/codex/issues/68137) — Post-merge weekly usage: 51% fewer tokens at 12% used, early reset** (9 comments, **49 👍**). Quantitative measurement of the quota regression with effort-mix data; the high 👍-to-comment ratio signals strong silent agreement.

8. **[#67942](https://github.com/openai/codex/issues/67942) — GPT-6.3 Astra consumes weekly limit at ~same rate as 6.2 (measured 1.06x vs documented ~0.33x)** (9 comments). Documents a mismatch between advertised and actual token weighting on Pro — a billing-transparency concern.

9. **[#62938](https://github.com/openai/codex/issues/62938) — Stop the December shared ChatGPT/Codex limits** (18 comments, 15 👍). Filed deliberately as a separate customer-impact issue rather than a comment on #58530, arguing the merge penalizes paying users.

10. **[#67434](https://github.com/openai/codex/issues/67434) — Windows Dots: Desktop freezes for tens of seconds switching to existing Dot chat** (2 comments). Early-stage but a severe UX freeze on Microsoft Store builds.

Honorable mentions: [#68377](https://github.com/openai/codex/issues/68377) (overnight quota deductions, Plus), [#68537](https://github.com/openai/codex/issues/68537) (40% of 5h allowance in ~4 min), [#68245](https://github.com/openai/codex/issues/68245) (Codex Cloud HTTP 403), [#68715](https://github.com/openai/codex/issues/68715) (duplicate workspace / HTTP 432 sign-in failure).

---

## 4. Key PR Progress

All PRs below are `copyberry[bot]`-authored and marked CLOSED (merged/landed pipeline) unless noted.

1. **[#68714](https://github.com/openai/codex/pull/68714) — Use `incremental_tools` for regular GCP Responses.** Unifies tool-declaration handling for Vertex catalogs and removes the legacy `incremental_tools_legacy_gcp` path.

2. **[#68704](https://github.com/openai/codex/pull/68704) — Opt-in image blob storage for local rollouts.** `rollout_image_blobs` defaults to inline; when enabled, images are stored separately with references, preserving backward readability.

3. **[#68699](https://github.com/openai/codex/pull/68699) — Share model requests/responses with CLI bug reports.** Adds an experimental `modelRequestShare` field, opt-in only when session logs are included — relevant to debugging the capacity/regression issues above.

4. **[#68696](https://github.com/openai/codex/pull/68696) — `--forced-login-method` for `codex app-server`.** Restricts a directly launched server to `chatgpt` or `api` login, ignoring saved credentials for other methods.

5. **[#68695](https://github.com/openai/codex/pull/68695) — Persistent Guardian v3 shadow reviews.** Feature-flagged split (`guardianv3.shadow_variant_split`) assigns roots to persistent vs. dedicated-turn reviews with per-variant metrics.

6. **[#68693](https://github.com/openai/codex/pull/68693) + [#68692](https://github.com/openai/codex/pull/68692) + [#68691](https://github.com/openai/codex/pull/68691) — Guardian persistent reviewer infrastructure.** Queued subscribed posts, one shared thread across overlapping reviews, and a `ShadowMail` mailbox interface so a single reviewer turn can return per-request verdicts.

7. **[#68690](https://github.com/openai/codex/pull/68690) — TypeScript SDK prefers `--effort` when supported.** Avoids double-executing prompts by checking flag support before starting a turn.

8. **[#68685](https://github.com/openai/codex/pull/68685) + [#68674](https://github.com/openai/codex/pull/68674) — Content-hash image storage + deduplicating SQLite store.** Shares identical image bytes across rollouts while preserving per-thread ownership on deletion.

9. **[#68680](https://github.com/openai/codex/pull/68680) — Honor credential file masking in Linux sandbox profiles.** Resolves `mask_files` through the permission-profile inheritance chain for standalone `codex sandbox`; managed policy takes precedence.

10. **[#68701](https://github.com/openai/codex/pull/68701) + [#68698](https://github.com/openai/codex/pull/68698) + [#68676](https://github.com/openai/codex/pull/68676) — TUI/sidebar polish.** Partial transcripts aligned above the composer, persistent goal timer alignment for double-width terminals, and a macOS "Show in Finder" fix via `open -R`.

Also notable: [#68687](https://github.com/openai/codex/pull/68687) (preserve native filenames in `PathUri` joins — fixes a tab-in-filename symlink hazard), [#68684](https://github.com/openai/codex/pull/68684) (slow/failed hook timing logs), [#68671](https://github.com/openai/codex/pull/68671) (`env://` URIs for registered environments).

---

## 5. Hot Discussions

### Ideas
- **[#64264](https://github.com/openai/codex/discussions/64264) — Keeping long-running conversations on track while exploring related topics.** Proposes mechanisms to preserve direction across many-turn sessions.
- **[#66171](https://github.com/openai/codex/discussions/66171) — Hierarchical Projects with instruction inheritance, overrides, and reusable policies.** Extends the nested-folder model into governed, inheritable configuration.
- **[#67061](https://github.com/openai/codex/discussions/67061) — Beyond AGENTS.md: repository-owned governance as a first-class agent primitive.** Argues the next convention after `AGENTS.md` should govern how agents participate in engineering process state.
- **[#37611](https://github.com/openai/codex/discussions/37611) — Signed enterprise work orders for governed access to higher-capability models.** Enterprise-framed proposal for capability gating.
- **[#68484](https://github.com/openai/codex/discussions/68484) — Let me name a new branch before starting a Codex worktree chat.** Small DX request: choose base branch + name before the first prompt.

### Q&A
- **[#66591](https://github.com/openai/codex/discussions/66591) — Building a reliable autonomous engineering team with Claude Code + Codex** (25 comments). Most active discussion; coordinating two coding agents as a "team" rather than parallel runners.

### Show and tell
- **[#68589](https://github.com/openai/codex/discussions/68589) — Cloudhil:** free, account-less real STM32/NXP board execution for agent-written firmware.
- **[#68476](https://github.com/openai/codex/discussions/68476) — Buildlume:** local Xcode build queue giving Codex an exact artifact path.
- **[#68435](https://github.com/openai/codex/discussions/68435) — Codex Face Scan Harness:** sculpt/verify 3D faces from one portrait with measurable mesh deltas.
- **[#68638](https://github.com/openai/codex/discussions/68638) — Raven MCP app-server test:** reproducing a missed MCP handoff between sessions deterministically.
- **[#68627](https://github.com/openai/codex/discussions/68627) — AgentGraph:** detecting stale task records when commits land but delivery counters don't.
- **[#68596](https://github.com/openai/codex/discussions/68596) — GitSteam:** browse GitHub like Steam, built with Codex.
- **[#68578](https://github.com/openai/codex/discussions/68578) — Skycall:** macOS menu-bar app + Codex skill for resuming interrupted workflows.
- **[#64869](https://github.com/openai/codex/discussions/64869) — CSV comparison when suppliers move rows and columns** (three-row fixture methodology).

### General
- **[#68533](https://github.com/openai/codex/discussions/68533) — "Unacceptable Codex usage limit reduction."** Claims ~10% of previous effective value at the same price — the Discussion-side mirror of the quota backlash.

---

## 6. Feature Request Trends

1. **Quota/limit architecture (dominant trend).** Requests to decouple ChatGPT and Codex usage pools ([#68617](https://github.com/openai/codex/issues/68617), [#62938](https://github.com/openai/codex/issues/62938)), preserve high-effort model access on Plus ([#58530](https://github.com/openai/codex/issues/58530)), and make per-model token weighting match documentation ([#67942](https://github.com/openai/codex/issues/67942)).
2. **Workflow continuity / long-horizon sessions.** Goal-mode preservation for non-Persistent models ([#67707](https://github.com/openai/codex/issues/67707)), blocked→active goal transitions ([#29370](https://github.com/openai/codex/issues/29370)), and discussion proposals for keeping long conversations on track (#64264).
3. **Governance and configuration hierarchy.** Repo-owned governance primitives (#67061), hierarchical project instruction inheritance (#66171), and enterprise capability gating (#37611).
4. **Worktree/branch ergonomics.** Pre-naming branches before the first worktree prompt (#68484).
5. **Reliability telemetry.** CLI bug reports now optionally sharing model requests/responses ([#68699](https://github.com/openai/codex/pull/68699)) reflects demand for better diagnosis of the capacity/regression class of bugs.

---

## 7. Developer Pain Points

- **Shared quota merge is the #1 grievance.** Users report 40–51% fewer usable tokens at low usage percentages ([#68137](https://github.com/openai/codex/issues/68137), [#68537](https://github.com/openai/codex/issues/68537)), overnight depletion without active use ([#68377](https://github.com/openai/codex/issues/68377), [#68583](https://github.com/openai/codex/issues/68583)), early weekly resets, and misattributed activity to models the user didn't select. The volume and 👍 counts suggest this is a churn risk, not just noise.
- **Windows Desktop capacity/auth instability.** Persistent "model at capacity" errors with long server-directed retries ([#64618](https://github.com/openai/codex/issues/64618), [#28507](https://github.com/openai/codex/issues/28507), [#67378](https://github.com/openai/codex/issues/67378)) and Codex Cloud HTTP 403/432 sign-in failures ([#68245](https://github.com/openai/codex/issues/68245), [#68715](https://github.com/openai/codex/issues/68715)) form a coherent Windows reliability cluster.
- **macOS integration fragility.** MCP -32000 breaking Dots ([#66659](https://github.com/openai/codex/issues/66659)), Skydive connectivity/timeout failures ([#68518](https://github.com/openai/codex/issues/68518), [#68316](https://github.com/openai/codex/issues/68316)), and audio transcription aborting whole turns ([#68686](https://github.com/openai/codex/issues/68686)) point to tool-integration edge cases.
- **Model-behavior regressions and over-refusal.** Astra 6.3 capability regression post-alpha ([#68454](https://github.com/openai/codex/issues/68454)) and safety refusals blocking legitimate reproduction work ([#67402](https://github.com/openai/codex/issues/67402)); the latter escalated to a subscription cancellation thread ([#68328](https://github.com/openai/codex/issues/68328)).
- **Minor but persistent UX papercuts.** Windows taskbar unread badge stuck at 1 ([#51957](https://github.com/openai/codex/issues/51957)), Korean IME freeze in TUI dialogs ([#67839](https://github.com/openai/codex/issues/67839), since closed), and Dots chat-switch freezes ([#67434](https://github.com/openai/codex/issues/67434)).

---

*Generated from github.com/openai/codex activity for 2026-12-17. Comment/👍 counts are point-in-time snapshots.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-17

## 1. Today's Highlights

A quiet nightly cycle shipped (v0.76.0-nightly), but issue activity remains heavy: the `codebase_investigator` subagent reporting false "success" on MAX_TURNS interruptions (#22323, 14 comments) is the top discussion. A cluster of long-running agent reliability issues (Wayland browser failures, settings.json overrides being ignored, tmp-script littering) continues to dominate the tracker, while PR activity centers on security hardening — path traversal in checkpoints, sandbox policy fallback, and telemetry prompt gating.

## 2. Releases

**v0.76.0-nightly.20261217.g34a994f4e** — [PR #30876](https://github.com/google-gemini/gemini-cli/pull/30876)

- `fix(core)`: Made older tool response collapsing idempotent and batch-gated ([#30597](https://github.com/google-gemini/gemini-cli/pull/30597)) — prevents duplicate collapsing when the same response is processed across batches.
- `fix(ci)`: Scoped the linter cache by runtime and ignored `.gemini-linters` ([#30598](https://github.com/google-gemini/gemini-cli/pull/30598)) — avoids cross-runtime cache pollution in CI.

Routine nightly; no user-facing behavior changes beyond the collapsing fix.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent reports GOAL success after hitting MAX_TURNS** (p1, 14 comments). `codebase_investigator` returns `status: "success"` even when it terminated on turn limit before doing any analysis. Silent failure of the most safety-critical kind: orchestration can't tell truncation from completion. Highest-engagement issue today and a direct correctness bug.

2. **[#28018](https://github.com/google-gemini/gemini-cli/issues/28018) — Infinite auth loop on Google sign-in** (p1, CLOSED, 9 comments, 7 👍). Repeated re-authentication prompts; now closed, but the 👍 count shows it hit many users before resolution.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing for bash affinity** (p2, 9 comments). Proposal to lean into Gemini 3's native POSIX tool use (`grep`/`sed`/`awk`) behind a sandbox rather than suppressing it. Architecturally significant — this is the philosophical counterpoint to shell-restriction work.

4. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — browser_agent session takeover / lock recovery** (p3, 8 comments). Current fail-fast on locked persistent profiles makes the browser agent brittle in real workflows; requests automatic takeover of orphaned sessions.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware reads, search, and mapping (EPIC)** (p2, 7 comments). Tracks whether AST tooling reduces misaligned reads and token noise. Companion to [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) investigating `tilth`/`glyph`.

6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and subagents** (p2, 7 comments). Anecdotal but widely echoed: skills like `gradle`/`git` are only invoked when explicitly named. This is the discovery/triggering problem for the whole subagent feature surface.

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores settings.json overrides** (p2, 5 comments). `AgentRegistry` merges settings correctly at init but `maxTurns` overrides never reach the agent — a config-plumbing gap.

8. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — browser subagent fails on Wayland** (p1, 5 comments). Linux/Wayland users get a `Termination Reason: GOAL` with no usable browser session. Platform coverage gap on a p1.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive git/DB operations** (p2, 4 comments). Model reaches for `git reset` / `--force` when safer paths exist; wants guardrails around irreversible actions.

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (p2, 3 comments). Tool-count ceiling breaks large MCP setups; requests smarter scoping of enabled tools.

Also worth watching: **[#30582](https://github.com/google-gemini/gemini-cli/issues/30582)** — `/auth signout` doesn't clear CLI-saved API keys despite promising to (already paired with a fix PR below).

## 4. Key PR Progress

1. **[#30585](https://github.com/google-gemini/gemini-cli/pull/30585) — Clear saved Gemini API key on `/auth signout`** (CLOSED). Fixes #30582; `authLogoutCommand` now also calls `clearApiKey()` so API-key auth isn't silently retained in `HybridTokenStorage`.

2. **[#30705](https://github.com/google-gemini/gemini-cli/pull/30705) — Keep legacy checkpoint fallback inside checkpoint dir** (p1/security). Closes a path-traversal hole where a tag like `x/../../name` let `/chat resume` / `/chat delete` read or unlink `.json` files outside the project.

3. **[#30579](https://github.com/google-gemini/gemini-cli/pull/30579) — Fail-safe on corrupt sandbox policy file** (CLOSED). Previously a truncated `sandbox.toml` silently reverted to `DEFAULT_CONFIG`, dropping `readonly = true` and `allowOverrides = false`. Now fails closed.

4. **[#30591](https://github.com/google-gemini/gemini-cli/pull/30591) — Preserve synthetic binary ack turn when stripping thoughts** (p1). Fixes #30229: audio/video `read_file` responses broke on Gemini 2/3+ because thought-stripping removed the ack turn the inline data depended on.

5. **[#30875](https://github.com/google-gemini/gemini-cli/pull/30875) — Keep injected audio/video intact when truncating tool output**. Follow-on to #30180: `truncateFunctionResponsePart` was cutting base64 payloads over 64 KB under `__binary_injection__`, causing 400 "Base64 decoding failed" on files >48 KB.

6. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835) — Fail fast on MCP discovery error, separate discovery timeout** (p1). Fixes #28355's 10-minute silent hang by splitting connect/discovery timeouts from tool-execution timeouts.

7. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851) — Harden local subagent execution and failure feedback** (p2, maintainer-only). Addresses mid-stream retry history corruption and replaces raw JSON error dumps with structured feedback to the orchestrator — relevant to #22323's false-success class of bugs.

8. **[#30592](https://github.com/google-gemini/gemini-cli/pull/30592) — Abort SDK OAuth DCR fallback on revoked MCP tokens** (CLOSED). Stops bogus `.well-known` discovery and invalid RFC 7591 registration when an MCP server returns 401.

9. **[#30702](https://github.com/google-gemini/gemini-cli/pull/30702) — Use execFileSync argv arrays in skills CI script**. Removes shell-string interpolation of `BRANCH` from `process.argv[2]` in `.gemini/skills/ci/scripts/ci.mjs` — a real command-injection vector.

10. **[#30698](https://github.com/google-gemini/gemini-cli/pull/30698) — Gate `gen_ai.system_instructions` on `logPrompts`**. Prevents system instructions leaking to OTLP traces/logs when prompt logging is disabled — telemetry privacy fix.

Also: **[#30584](https://github.com/google-gemini/gemini-cli/pull/30584)** passes Code Assist account quota to ACP clients via `_meta` (CLOSED), and **[#30710](https://github.com/google-gemini/gemini-cli/pull/30710)** fixes stale IDE context when VS Code folders are deleted/renamed.

## 5. Hot Discussions

No Discussions data was provided in the source dataset, so this section is omitted.

## 6. Feature Request Trends

- **Subagent reliability & observability**: false-success reporting (#22323), trajectory visibility via `/chat share` (#22598), subagent eval strategy (#22601), shared memory / parallel collaboration (#18287), discovery via `settings.json` (#18285), curated in-repo agent examples (#18283). This is the single densest theme.
- **Context efficiency**: AST-aware read/search/mapping (#22745, #22746), "Tactful Extraction" token-frugal reads (#19561), persistent file-based task tracking to replace `WriteToDo` (#18836), native file tools for the task tracker (#21000).
- **Sandboxing & safety**: zero-dependency OS sandboxing for bash affinity (#19873), discouraging destructive git/DB operations (#22672), per-workspace policy instead of global (#18397).
- **Browser agent robustness**: session takeover/lock recovery (#22232), settings override plumbing (#22267), Wayland support (#21983).
- **Agent self-awareness**: accurate CLI flags, hotkeys, and self-execution guidance (#21432).
- **Ecosystem/MCP**: extension submissions (#29803), third-party trust infrastructure (#28589), tool-count scaling (#24246).

## 7. Developer Pain Points

- **Silent failures that masquerade as success**: the MAX_TURNS-as-GOAL bug (#22323) and Wayland browser "GOAL" terminations (#21983) mean developers can't trust agent status codes for automation.
- **Auth friction**: the Google sign-in loop (#28018) and `/auth signout` not clearing API keys (#30582) both erode trust in credential handling.
- **Configuration that doesn't take effect**: `settings.json` overrides ignored by the browser agent (#22267) is the canonical example; a truncated sandbox policy silently dropping restrictions (#30579) is the security-critical variant.
- **Workspace pollution**: the model spawning tmp scripts in random directories (#23571) forces manual cleanup before clean commits.
- **Platform gaps**: Wayland browser breakage on a p1 suggests Linux desktop coverage lags macOS/Windows.
- **Scale ceilings**: the 400 error past ~128 tools (#24246) bites teams with large MCP configurations, and MCP discovery hangs (10 min silent) block startup entirely (#30835).
- **Under-triggered capabilities**: skills and subagents exist but aren't invoked organically (#21968), so the feature investment goes unrealized without explicit prompting.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-17

## 1. Today's Highlights

This week's releases center on **Agent Plugins 1.1**, with portable hooks/skills and MCP profiles landing in v1.0.128, alongside new multimodal input (audio attachments for GPT-6.3 Astra) and project-scoped skill/MCP discovery via `.copilot/skills/`. However, the rollout has introduced **regressions**: strict skill frontmatter validation (v1.0.128) breaks VS Code-documented fields, and Intel Mac users report a hard startup failure. Windows credential clutter and tgrep process churn remain the dominant open issues.

## 2. Releases

**v1.0.129-1**
- **Added:** Load project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` in trusted workspaces.
- **Fixed:** "Access is denied" error when launching PowerShell or Git inside a Windows AppContainer; suggested resume command now reflects permissions.

**v1.0.129-0**
- **Added:** Computer Use is disabled by default when MCP sandboxing is enabled; new `sandbox.computerUseBypass` (with managed settings and `/sandbox` dialog support) to opt in unsandboxed.
- **Improved:** Clearer messaging when SSO blocks all Connectors.

**v1.0.128 / v1.0.128-2**
- **Added:** Agent Plugins 1.1 support (portable hooks, skills, MCP profiles, extensions). WAV/MP3/M4A/WebM/Ogg audio attachments with GPT-6.3 Astra.
- **Improved:** Organizations can configure new sessions to prefer a user's saved model over the org default; device-policy alternate-screen handling after settings load.

## 3. Hot Issues

1. **[#5611](https://github.com/github/copilot-cli/issues/5611)** — *Entra sign-in window ignores keyboard input on macOS.* High engagement (17 comments); a serious blocker for org users trying to authenticate. 👎 4 reactions signal broad impact.
2. **[#4764](https://github.com/github/copilot-cli/issues/4764)** — *Auto approval stops working after ~1 hour.* Now closed, but the long lifespan (Sep → Dec) highlights how permissions state degrades over time.
3. **[#5591](https://github.com/github/copilot-cli/issues/5591)** — *Windows Credential Manager flooded with `copilot-mcp-oauth`/`copilot-keychain-chunk` entries.* Causes `CredWrite error 8` that breaks **other** apps. High-severity platform issue.
4. **[#5473](https://github.com/github/copilot-cli/issues/5473)** — *Companion issue to #5591:* stale `copilot-keychain-chunk.*` creds exhaust the per-user vault. Same root cause, broad machine-wide blast radius.
5. **[#4735](https://github.com/github/copilot-cli/issues/4735)** — *Assistant text preceding tool calls is misclassified as reasoning and hidden.* Data-loss-in-UI bug with 5 👍 — strongly felt by users who lose visible output.
6. **[#5734](https://github.com/github/copilot-cli/issues/5734)** — *tgrep spawns/exits ~30 processes/min on Windows.* With 6 concurrent sessions, `CreateProcessW` contention blocks 3–5s per call. Significant perf regression.
7. **[#5774](https://github.com/github/copilot-cli/issues/5774)** — *Regression in 1.0.128: plugin skills fail to load with VS Code-documented frontmatter fields.* Direct fallout from strict skill validation in the latest release.
8. **[#568](https://github.com/github/copilot-cli/issues/568)** — *`copilot` should notify when an MCP server is disabled.* Long-standing UX gap (open since Nov 2025) with continued triage attention.
9. **[#5771](https://github.com/github/copilot-cli/issues/5771)** — *Windows Entra login fails with AADSTS65002 requesting Microsoft Graph token.* Blocks M365 Copilot model access; complements macOS auth issue #5611.
10. **[#5782](https://github.com/github/copilot-cli/issues/5782)** — *1.0.128 fails to start on Intel Macs (`unsupported thread-local, larger than 4GB`).* Hard launch failure on older hardware — a release-blocking regression.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours. **0 items reported.**

## 5. Hot Discussions

No discussion data was provided in the source dataset. Section omitted.

## 6. Feature Request Trends

- **Plugin/skill frontmatter compatibility** — Users want skill definitions to accept VS Code-documented fields (`user-invocable`, `argument-hint`) rather than strict rejection ([#5774](https://github.com/github/copilot-cli/issues/5774)).
- **MCP host/identity signals** — A stable environment variable so local MCP servers can detect they're running under Copilot CLI ([#2107](https://github.com/github/copilot-cli/issues/2107)).
- **Sandbox transparency** — Show whether `!` shell commands run inside or outside the sandbox ([#5777](https://github.com/github/copilot-cli/issues/5777)).
- **Cost controls for compaction** — Configurable compaction model / cheaper summarization routing ([#5775](https://github.com/github/copilot-cli/issues/5775)).
- **Multimodal expansion** — Native video/audiovisual understanding via GPT-6.3 Astra `video_read`, building on the new audio support ([#5788](https://github.com/github/copilot-cli/issues/5788)).
- **Persistent UI preferences** — Remember the raw transcript view across sessions rather than resetting each time ([#5780](https://github.com/github/copilot-cli/issues/5780)).
- **Streaming reasoning rendering** — Full-width live reasoning during streaming, matching post-completion display ([#5778](https://github.com/github/copilot-cli/issues/5778)).
- **Dismissible admin notices** — Suppress repeated managed-model notices to reduce session noise ([#5785](https://github.com/github/copilot-cli/issues/5785)).

## 7. Developer Pain Points

- **Windows credential hygiene** is the top platform issue: two independent reports ([#5591](https://github.com/github/copilot-cli/issues/5591), [#5473](https://github.com/github/copilot-cli/issues/5473)) describe credentials accumulating without cleanup, ultimately breaking **unrelated** tools machine-wide. Windows users are also hitting `os error 5` across AppContainer ([#5623](https://github.com/github/copilot-cli/issues/5623), fixed in 1.0.129-1) and Remote Control ([#5786](https://github.com/github/copilot-cli/issues/5786)) paths.
- **tgrep process filephoria** — Persistent daemon issues compound on Windows: 30 process spawns/min ([#5734](https://github.com/github/copilot-cli/issues/5734)), OOM on monorepos ([#3976](https://github.com/github/copilot-cli/issues/3976)), and orphaned `tgrep.exe` deadlocks ([#5787](https://github.com/github/copilot-cli/issues/5787)).
- **Auth flakiness across platforms** — macOS Entra keyboard input ([#5611](https://github.com/github/copilot-cli/issues/5611)) and Windows AADSTS65002 ([#5771](https://github.com/github/copilot-cli/issues/5771)) both block sign-in for enterprise users.
- **Release regressions on older hardware** — v1.0.128 fails on Intel Macs ([#5782](https://github.com/github/copilot-cli/issues/5782)), and strict skill validation breaks existing plugins ([#5774](https://github.com/github/copilot-cli/issues/5774)).
- **BYOK / model state sync** — Changing reasoning effort via `/model` updates the UI but sends stale `reasoning.effort` ([#5776](https://github.com/github/copilot-cli/issues/5776)); org-managed model defaults overwhelm user preference messages ([#5785](https://github.com/github/copilot-cli/issues/5785)).
- **Permissions semantics** — Assisted Permissions in autopilot denies pre-approved actions without offering an approval prompt ([#5783](https://github.com/github/copilot-cli/issues/5783)).

---
*Digest compiled from github.com/github/copilot-cli activity on 2026-12-17. All links point to the corresponding issue or release.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-17

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the tracker is highly active: the long-running `desktop` multi-server hardening push continues via a large PR cluster from `Hona`, while discussions around `/undo`/`/redo`/fork correctness (e.g., #71883, #71896) reveal a coherent class of session-state bugs in v2. The top-voted issue today remains **#64073** (Restore Foreground Subagent Execution, 50 comments, +27), signaling strong demand for more predictable agent orchestration.

---

## 2. Releases

No releases published in the last 24 hours. Omit.

---

## 3. Hot Issues (Top 10)

| # | Issue | Why it matters | Reaction |
|---|-------|----------------|----------|
| 1 | [#64073 — Restore Foreground Subagent Execution](https://github.com/anomalyco/opencode/issues/64073) | Highest-comment issue (50) and top-voted (+27). Users want subagents to run in foreground so they can observe/steer execution — critical for debugging and trust in v2. | Very strong; sustained across a month. |
| 2 | [#55446 — desktop/web: group sidebar sessions by project](https://github.com/anomalyco/opencode/issues/55446) | UI parity with Codex Projects view; flat session lists don't scale for multi-project users. 31 comments, +25. | Strong consensus; widely requested. |
| 3 | [#52941 — desktop: stale file contents after agent edits](https://github.com/anomalyco/opencode/issues/52941) | Reproduced; undermines trust in the Review pane since users can't see what the agent just changed. | Confirmed bug, active. |
| 4 | [#6845 — HUGE snapshot folder (169 GB)](https://github.com/anomalyco/opencode/issues/6845) | Storage blowup at `~/.local/share/opencode`; now CLOSED, so a fix landed. Highlights snapshot hygiene as a first-class concern. | Closed after months; community relief. |
| 5 | [#66110 — v2: new session sometimes uses built-in default model](https://github.com/anomalyco/opencode/issues/66110) | Reproduced on v2.4.1 Linux: `opencode/big-pickle` overrides configured model — a billing/correctness hazard. | Narrow scope but high severity. |
| 6 | [#70853 — shell: backgrounded timeout command re-runs every ~15s](https://github.com/anomalyco/opencode/issues/70853) | Reproduced, severity:high — a `sleep 600` spawned 7 processes; a Blender build "exploded" similarly. Silent resource amplification. | Closed, but pattern is concerning. |
| 7 | [#66602 — HTTP 200 context-overflow not classified, compaction stuck](https://github.com/anomalyco/opencode/issues/66602) | Chinese gateways return overflow as 200, so `classifyProviderFailure` never triggers shrink — sessions become unrecoverable. | Reproduced + closed; good catch for provider-error handling. |
| 8 | [#61711 — interrupted tool calls sent back with `{}` args](https://github.com/anomalyco/opencode/issues/61711) | Reproduced; corrupts conversation history and can make the model hallucinate arguments. | Longstanding; needs a fix. |
| 9 | [#63099 — `Tool.snapshot` compiles a RegExp per tool per rule per step](https://github.com/anomalyco/opencode/issues/63099) | 24–32% of service CPU burned on a trivial pattern; easy, measurable win. | Perf-oriented; low drama, high leverage. |
| 10 | [#68221 — hold push notifications while active on desktop](https://github.com/anomalyco/opencode/issues/68221) | Simple cross-device UX request (+3); indicative of growing multi-platform usage. | Modest votes, clear use case. |

Honorable mentions: [#44511 (snapshot redesign around mutation epochs)](https://github.com/anomalyco/opencode/issues/44511), [#62138 (/goal queued after /undo)](https://github.com/anomalyco/opencode/issues/62138), [#71902 (MCP teardown loses refresh token)](https://github.com/anomalyco/opencode/issues/71902).

---

## 4. Key PR Progress (Top 10)

The dominant thread today is a **multi-server isolation sweep** by `Hona`, plus a few standout feature PRs.

| # | PR | What it does |
|---|----|--------------|
| 1 | [#71912 — feat(core): compact on model switches](https://github.com/anomalyco/opencode/pull/71912) | Opt-in `experimental.model_switch_compaction` to shrink context at the destination model's threshold when conversations hop providers. |
| 2 | [#71919 — feat(session): persist `snoozedUntil`, unsnooze on input](https://github.com/anomalyco/opencode/pull/71919) | Server-persisted session snoozing behind `session_snooze` flag. |
| 3 | [#71920 — feat(desktop): session snoozing in Desktop Inbox](https://github.com/anomalyco/opencode/pull/71920) | UI counterpart to #71919; brings snooze to the Rune Desktop sidebar. |
| 4 | [#71435 — feat(core): add Perplexity web search](https://github.com/anomalyco/opencode/pull/71435) | New `perplexity` search provider via `POST /search` with `max_results`. |
| 5 | [#71907 — fix(desktop): isolate queue drafts, undo, and quotes per server](https://github.com/anomalyco/opencode/pull/71907) | Prevents cross-server leakage on same-ID sessions; also fixes UTF-8 caret panics. |
| 6 | [#71915 — fix(desktop,subagents): server-scope shells, followers, activity](https://github.com/anomalyco/opencode/pull/71915) | Background shells/activity popover scoped by `ServerKey`. |
| 7 | [#71916 — fix(desktop): scope fulltext search, agent rows, todos per server](https://github.com/anomalyco/opencode/pull/71916) | Prevents search/subagent/todo bleed across shared session IDs. |
| 8 | [#71889 — fix(session): stop stranded pending rows from showing Working](https://github.com/anomalyco/opencode/pull/71889) | Corrects a false "Working" indicator after drain/settle. |
| 9 | [#71906 — fix(desktop): guard UTF-8 links, worker unwinds, find queue](https://github.com/anomalyco/opencode/pull/71906) | Four reliability fixes; notable is the byte-level check preventing panics on non-ASCII inline code. |
| 10 | [#71924 — chore(desktop): bump rune pin to 1c573edf34](https://github.com/anomalyco/opencode/pull/71924) | Routine pin bump; worth flagging because it absorbs the fix path for the `build web` failure tracked in [#71878](https://github.com/anomalyco/opencode/issues/71878). |

---

## 5. Hot Discussions

No discussion data (Ideas / Q&A / Show and tell) was provided in the source payload. Section omitted.

---

## 6. Feature Request Trends

Distilled from Issues and PRs updated in the last 24h:

- **Agent orchestration control** — foreground subagents (#64073), queued multiple goals (#67642), snooze semantics (#71919/#71920). Users want explicit, inspectable control over what the agent is doing.
- **Multi-project / multi-server UX** — sidebar project grouping (#55446) and continued multi-server scoping fixes (#71907, #71915, #71916) reflect real users running against multiple endpoints/projects concurrently.
- **Cross-device awareness** — suppressing phone push while active on desktop (#68221) and TTS read-aloud ([#71882](https://github.com/anomalyco/opencode/issues/71882)) point to ambient, multi-device workflows.
- **Provider & search breadth** — Perplexity web search (#71435) and Go/DeepSeek provider opt-in friction ([#71643](https://github.com/anomalyco/opencode/issues/71643)) show demand for wider, verifiable provider coverage.
- **Session state integrity** — `/goal` after `/undo` (#62138), `/redo` spawning an unsolicited turn (#71896), forked sessions re-including undone turns (#71883). The community wants a coherent undo/redo/fork model.

---

## 7. Developer Pain Points

Recurring frustrations across the tracker, ordered by impact:

1. **Session-history correctness around undo/redo/fork.** Three separate today issues (#71883, #71896, #62138) share a root cause: hidden state (undo stack, fork notices, inbox rows) resurrects or leaks. This is the clearest v2 stabilization theme.
2. **Stale UI after agent edits.** Desktop Review pane and preview tabs don't reflect agent file writes (#52941). Kills trust in the diff view.
3. **Resource hygiene.** Snapshot folder growth (#6845, now closed), background shell re-spawns (#70853), and per-step RegExp compilation (#63099) are unrelated bugs but point to the same underlying issue — resource accounting isn't treated as a first-class contract.
4. **Provider error classification.** Chinese gateways returning context overflow as HTTP 200 (#66602) made compaction unrecoverable; similar fragility shows up in MCP errors blaming the authorization server when `{env:}` interpolation silently fails ([#70009](https://github.com/anomalyco/opencode/issues/70009)).
5. **MCP tool-call fidelity.** Intermittent parameter loss between intent and wire across multiple servers ([#71837](https://github.com/anomalyco/opencode/issues/71837)) and OAuth token rotation during teardown (#71902) make MCP integrations unreliable at the edges.
6. **Permission `ask` silently allowed.** [#71782](https://github.com/anomalyco/opencode/issues/71782) — escalate-to-ask executes without prompting. Security-relevant; worth tracking.

---

*Compiled from github.com/anomalyco/opencode — Issues and PRs updated 2026-12-16/17.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-17

## Today's Highlights

A high-volume day centered on **provider/schema correctness** and **Windows/terminal support**: Bedrock image handling in tool results (#8643), OpenAI-compatible schema normalization (#7010), and a fresh Windows/ConPTY terminal PR (#13225) all saw activity. The **Canvas** feature series (ERNDL-1643) landed in five parts, and a cluster of `pi-durable`, `p4`, and MCP edge-case fixes were triaged and closed. No new releases shipped in the last 24 hours.

## Releases

No new releases in the last 24 hours.

## Hot Issues

1. **[#7547](https://github.com/earendil-works/pi/issues/7547) — Windows usage patterns (104 comments)** — The single most active thread: how Pi should be run on Windows and where core should focus vs. delegate. High engagement signals Windows is a first-class but under-served platform.
2. **[#8643](https://github.com/earendil-works/pi/issues/8643) — Bedrock rejects images in `toolResult.content`** — OpenAI models on Bedrock fail on nested tool-result images; a fix + regression test already exist on a fork. 12 👍 make it the most-upvoted open issue today.
3. **[#8810](https://github.com/earendil-works/pi/issues/8810) — Extension providers intermittently ignored on fresh sessions** — `defaultProvider`/`defaultModel` from `settings.json` are silently bypassed when the provider is extension-registered. A follow-up PR (#13263) is already open.
4. **[#7010](https://github.com/earendil-works/pi/issues/7010) — Optional object tool schemas not normalized for OpenAI-compatible providers** — `required` is forwarded as-is, breaking strict providers. Foundational schema-correctness issue affecting `@earendil-works/pi-ai`.
5. **[#12779](https://github.com/earendil-works/pi/issues/12779) — `pi-durable` misleading auth error** — Missing API key surfaces as "Provider is not configured: radius," a real DX papercut for new users.
6. **[#12924](https://github.com/earendil-works/pi/issues/12924) — Env var expansion in `baseUrl` (models.json)** — Requests `$NAME`/`${NAME}` support to match `apiKey` behavior; a small but frequently needed config ergonomics win.
7. **[#13255](https://github.com/earendil-works/pi/issues/13255) — Fullscreen scroll position lost on terminal resize** — TUI usability regression affecting long sessions; low 👍 but high annoyance.
8. **[#13230](https://github.com/earendil-works/pi/issues/13230) — Keystroke latency grows with retained context** — Perf issue in the TUI even with `pi -ne`; relevant to long-lived sessions relying on auto-compaction.
9. **[#13233](https://github.com/earendil-works/pi/issues/13233) — `fdclone` hijacks the TTY on Debian/Ubuntu** — `commandExists('fd')` accepts `fdclone` and never falls back to `fdfind`; reproducible on 1.10.0 and a repeat of #2235.
10. **[#13259](https://github.com/earendil-works/pi/issues/13259) — Empty terminal message committed as the answer** — A turn can end in silence when the model stops on a text-less, tool-less message; fix PR #13260 is already up.

## Key PR Progress

1. **[#13225](https://github.com/earendil-works/pi/pull/13225) — Windows terminals via ConPTY + bundled console host** — Fills a long-standing gap (`ENOTSUP` on Windows daemons); foundational for Windows parity.
2. **[#13260](https://github.com/earendil-works/pi/pull/13260) — Fix silent empty-message answers (closes #13259)** — Prevents turns from settling `done` with nothing shown to the user.
3. **[#13261](https://github.com/earendil-works/pi/pull/13261) — Windows terminal review follow-ups** — Symmetry/duplication cleanup after #13225, informed by a multi-model review.
4. **[#12325](https://github.com/earendil-works/pi/pull/12325) — Newly enabled Copilot models stay hidden after `pi update --models`** — Fixes `filterModels` relying on a stale `availableModelIds`; still open and in progress.
5. **[#12969](https://github.com/earendil-works/pi/pull/12969) — Name the model in the system prompt** — Adds a `<model>` section so agents can self-identify; useful for multi-model workflows.
6. **[#13234](https://github.com/earendil-works/pi/pull/13234) — Run ACPv2 agents as selectable virtual models** — Exposes request-scoped streaming, retry suppression, and idle boundary commits to extensions.
7. **[#13239](https://github.com/earendil-works/pi/pull/13239) — Canvas 1/5: board kind, store, presence** — Server-side foundation of the Canvas plugin (`pi.canvas`).
8. **[#13249](https://github.com/earendil-works/pi/pull/13249) — Canvas 3/5: live board view** — Renders the board as a widget canvas; replaces the earlier #13245.
9. **[#13251](https://github.com/earendil-works/pi/pull/13251) — Canvas 4/5: follow a view; live agent shapes** — Collaborative camera-following and real-time agent drawing.
10. **[#13243](https://github.com/earendil-works/pi/pull/13243) — Queued message Cancel restores text to composer** — Prevents accidental loss of queued steer/follow-up messages.

## Hot Discussions

**Show and tell**
- **[#13241 — pi-stack: a virtual-memory runtime for small-context local models](https://github.com/earendil-works/pi/discussions/13241)** — A self-hosted stack built entirely from Pi extensions plus a thin runtime layer, targeting hours-long local-model coding sessions. Directly addresses the failure mode of context exhaustion in small-context models.

## Feature Request Trends

- **Provider/schema correctness**: Normalize optional object schemas (#7010), hoist tool-result images for Bedrock/OpenAI (#8643), support image `detail` for OpenAI completions/responses (#13231), and handle GH Copilot's `cost` attribute (#13248).
- **Config & environment ergonomics**: Env var expansion in `baseUrl` (#12924), override `auth.json` path via `PI_CODING_AGENT_AUTH_FILE` (#13257), and a `PI_STATE_DIR` to keep runtime files out of the agent directory (#13244).
- **Provider breadth**: Native Google Decisions API support (#13250) and ACPv2 agents as virtual models (#13234).
- **Durable/extension lifecycle**: Wait for extension work at run boundaries, including on failure or Stop (#13258).
- **CLI/TUI polish**: `/exit` alias for `/quit` (#4538), fullscreen scroll preservation (#13255), and latency under large retained context (#13230).

## Developer Pain Points

- **Windows remains a second-class citizen**: The 104-comment thread (#7547) plus the ConPTY PR (#13225) show sustained demand for parity, docs, and a clear support matrix.
- **Silent or misleading failures**: Empty answers (#13259), misleading auth errors (#12779), and extension providers being ignored (#8810) all erode trust in session startup and turn completion.
- **Schema/adapter mismatches**: Strict providers (Bedrock, Fireworks, OpenAI-compatible) reject schemas Pi emits without normalization — a recurring class of breakage (#7010, #8643, #13256, #13235).
- **TUI regressions and latency**: Scroll loss on resize (#13255) and keystroke lag with large context (#13230) hurt long-session usability.
- **Platform-specific tooling collisions**: `fdclone` vs `fdfind` on Debian/Ubuntu (#13233) and sandbox ownership checks breaking `p4` under bubblewrap (#13262).
- **Update/install edge cases**: `pi update --extensions` querying the registry for local `file:`/`link:` dependencies (#13246, #13247) and stale model catalogs after source builds (#13229).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-17

## 1. Today's Highlights

The project shipped **v0.30.5**, headlined by a new in-app PR detail view in Web Shell that surfaces changed files, CI status, and supports Merge, Auto-merge, and Draft PR actions. CI reliability remained a dominant theme, with multiple managed-agent and E2E failures triaged and closed within the day. Meanwhile, a burst of Web Shell PRs from `wenshao` landed, spanning retry governance, sidebar activity consolidation, and PR-watch triage improvements.

## 2. Releases

**v0.30.5** — Release v0.30.5
- **Web Shell PR detail view**: Pull requests now open in an in-app detail view showing changed files and CI status, with support for Merge, Auto-merge, and Draft PRs. ([#20625](https://github.com/QwenLM/qwen-code/pull/20625), [#20790](https://github.com/QwenLM/qwen-code/pull/20790))
- Note: v0.30.4's release workflow failed on 2026-12-16 ([#20975](https://github.com/QwenLM/qwen-code/issues/20975)), and v0.30.5 supersedes it.

## 3. Hot Issues

1. **[#14724](https://github.com/QwenLM/qwen-code/issues/14724) — Main CI failed: Managed Agent gate (OPEN, 792 comments)** — The longest-running CI failure thread in the tracker; a persistent "no test identified" gate failure that has accumulated enormous discussion. Its longevity signals a structural gap in the managed-agent test gating logic.
2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) — Main CI failed: Qwen Code CI (CLOSED, 30 comments)** — Closed same-day after the provisional failure was covered by a newer push run, illustrating the bot's "provisional report" workflow working as designed.
3. **[#20215](https://github.com/QwenLM/qwen-code/issues/20215) — Trim fixed SQL cost of Java ↔ Hosted Harness channel (CLOSED)** — Performance proposal to reduce per-Turn communication overhead between the Java control plane and pull-mode Harness workers.
4. **[#18603](https://github.com/QwenLM/qwen-code/issues/18603) — ECS runners leak containers until root disk fills (OPEN, P1)** — A production incident where hz9 hit 100% disk from `/var/lib/containerd`; missing `qwen-docker-cleanup` host service on hz7–hz11. High-severity infra risk.
5. **[#14215](https://github.com/QwenLM/qwen-code/issues/14215) — Context immutability for self-hosted models (OPEN, 👍1)** — Request for prompt-caching-friendly immutable context on slow self-hosted machines; the only issue in this batch with a positive reaction.
6. **[#20991](https://github.com/QwenLM/qwen-code/issues/20991) — Agent Team read-only teammates spin forever (OPEN, P1)** — Fresh bug: read-only Explore teammates loop on `task_list` against an empty list with no turn/time budget and ignore shutdown. Directly addressed by PR #20993.
7. **[#19444](https://github.com/QwenLM/qwen-code/issues/19444) — Avoid double ACP init on worktree session creation (OPEN)** — Measured 4.3–6.2s session creation latency in live daemon logs; a concrete, benchmarked performance target.
8. **[#19587](https://github.com/QwenLM/qwen-code/issues/19587) — Extension-provided `lspServers` never discovered (OPEN)** — Discovery runs before extensions load, so LSP servers silently never register. A clear ordering bug affecting the extension ecosystem.
9. **[#18302](https://github.com/QwenLM/qwen-code/issues/18302) — Archived conversations: search/filter/sort tracking (OPEN)** — Tracking issue coordinating phased improvements to Web Shell's archived session panel, following up on #17772.
10. **[#10038](https://github.com/QwenLM/qwen-code/issues/10038) — Move release workflows off GitHub-hosted runners (OPEN)** — Long-standing proposal to migrate release pipelines to ECS self-hosted pools after v0.22.1 queued behind 147 congested runs.

## 4. Key PR Progress

1. **[#20993](https://github.com/QwenLM/qwen-code/pull/20993) — Prevent read-only teammate spin loops** — Adds default per-message turn (50) and wall-clock (10 min) budgets to spawned teammates, plus interrupt handling for busy shutdowns. Direct fix for #20991.
2. **[#20957](https://github.com/QwenLM/qwen-code/pull/20957) — Harden PR Watch and Fix ownership** — Daemon now records explicit watch ownership for eligible sessions, persists it across restarts, and reconciles status.
3. **[#20989](https://github.com/QwenLM/qwen-code/pull/20989) — Curb double-retry amplification + live retry controls** — Governs repeated upstream retry loops and surfaces live model-retry status/recovery controls in Web Shell.
4. **[#20396](https://github.com/QwenLM/qwen-code/pull/20396) — Expand project `.mcp.json` env vars after approval** — Post-approval `${VAR}` and `${VAR:-default}` expansion while preserving the approval trust boundary from #4615.
5. **[#20556](https://github.com/QwenLM/qwen-code/pull/20556) — Shell mode composer UX and capability gating** — Makes shell mode discoverable via a Run command entry with terminal icon and `!` shortcut on desktop and mobile.
6. **[#20570](https://github.com/QwenLM/qwen-code/pull/20570) — Manual compression feedback, cancel, precise disabled reasons** — Daemon-backed compression now reports an ordered disabled reason (disconnected, busy turn, blocked write, etc.).
7. **[#20816](https://github.com/QwenLM/qwen-code/pull/20816) — Group sub-sessions by parent + batch follow-ups/stops** — Series C/3; depends on #20814 and must merge in order A → B → C.
8. **[#20280](https://github.com/QwenLM/qwen-code/pull/20280) — PR latest comment excerpts + sandboxed verification signals** — Zero-extra-API-request layers so developers can triage PRs from the sidebar without opening GitHub.
9. **[#20966](https://github.com/QwenLM/qwen-code/pull/20966) — Daemon issue navigation + metrics chart grouping** — Front-end-only operational affordances; actionable issue codes get localized jump actions.
10. **[#20882](https://github.com/QwenLM/qwen-code/pull/20882) — Renew CentOS Stream 10 root digest** — Autofix PR renewing three digest-pinned image references; flagged `needs-human`.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Web Shell session management at scale**: Search, workspace filtering, sorting, `archivedAt` timestamps, and pagination for archived conversations (#17772, #18302) — the most coordinated feature push.
- **Performance under concurrency**: Per-Turn Session lock load-testing (#20962), reduced SQL cost on the Java↔Harness channel (#20215), single-journal-transaction persistence (#20676), and cold-start latency (#19444).
- **Context/token management for self-hosted models**: Context immutability for prompt caching (#14215) and auto-memory catalog pruning playbooks for the >10K always-on-context warning (#16184).
- **Multi-agent robustness**: Turn/time budgets and shutdown semantics for Agent Team teammates (#20991).
- **Extension ecosystem correctness**: LSP server discovery ordering (#19587) and multi-version extension store follow-ups (#19465).

## 7. Developer Pain Points

- **CI flakiness and noise**: The dominant recurring frustration. Bot-filed "no test identified" failures (#14724, #20732, #20334, #20912) and flaky-test deflake requests (#20092) consume significant triage bandwidth; the "provisional report" pattern appears repeatedly.
- **Infrastructure hygiene**: ECS runners leaking containers until disks fill (#18603) and release pipelines queuing behind GitHub-hosted runner congestion (#10038) point to self-hosted capacity and cleanup gaps.
- **Silent failures with poor UX**: Failed managed-agent requests rendering as raw red text with no request ID (#14918), "Parent call not located" in trajectory views (#15140), and LSP servers silently not loading (#19587) — a pattern of errors lacking actionable context.
- **Latency on core flows**: Session creation (4.3–6.2s, #19444) and one-shot headless startup (#12405) remain measurable bottlenecks despite prior PTY removal work.
- **Release workflow reliability**: The v0.30.4 publish failure (#20975) highlights fragility in the release pipeline that #10038 aims to address.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*