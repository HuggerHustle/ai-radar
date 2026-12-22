# AI CLI Tools Community Digest 2026-12-22

> Generated: 2026-12-22 02:38 UTC | Tools covered: 7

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
**Date:** 2026-12-22 | **Tools Analyzed:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tooling landscape on 2026-12-22 is characterized by **rapid release velocity paired with mounting reliability concerns**. Anthropic, OpenAI, and GitHub all shipped in the last 24 hours — most notably converging on **Claude Opus 5.6 / Sonnet 5.6 with 1M-token context windows**, now the default across Claude Code and Copilot CLI, signaling a shared supply-side platform shift. Beneath feature parity, however, community attention is dominated by **destructive-command safety regressions, quota/billing trust erosion, and platform-specific stability bugs** (Windows kernel leaks in Codex, macOS Intel SIGSEGV in Copilot CLI, Wayland breakage in Gemini CLI). Architectural bets diverge: OpenCode is investing in a native Rust TUI, Qwen Code is scaling a Managed Agent Server backend, and Pi is expanding its "Roam" surface — while Claude Code, Codex, and Copilot CLI optimize their desktop/terminal agent loops. Notably, several communities (Gemini CLI, Copilot CLI) had **no Discussions activity**, indicating divergent reliance on Issues vs. Discussions as the primary channel.

---

## 2. Activity Comparison

| Tool | Issues (active window) | PRs (updated) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 50 updated (30 shown) | 1 (closed) | N/A | **v2.1.354** — Opus 5.6 / Sonnet 5.6, 1M ctx |
| **OpenAI Codex** | 10+ hot (many commented) | 10+ (all closed, `copyberry[bot]`) | 5 Q&A + 2 Ideas + 5 Show & Tell | **6 alphas** (rust-v0.180.0-alpha.14–.20) |
| **Gemini CLI** | 10 hot (P1–P3) | 10+ (P1 security + agent fixes) | N/A | **No release** |
| **GitHub Copilot CLI** | 10 hot | 1 (open, stale since Sep) | N/A | **4 patches** in 1.0.130 line |
| **OpenCode** | 10 hot (incl. 501-cmt mega-thread) | 10+ (mix open/closed) | N/A | **cli-rs-v0.1.0-preview.7** (Rust TUI) |
| **Pi** | 10 hot (incl. 76👍 XDG closure) | 7 (mix open/closed) | 3 (Ideas + 2 Show & Tell) | **v1.11.0** — classifier/image models |
| **Qwen Code** | 10 hot (CI-heavy) | 10 (mix) | N/A | **No release** |

**Notes:**
- **Discussions "N/A"** indicates the repo does not surface community Discussions data — this reflects channel structure, not inactivity.
- **Codex** shows the most decentralized PR activity via bot automation; **Claude Code** counts are dominated by issue traffic with negligible PR flow.
- Issue counts are **updated/top-shown**, not totals; treat as directional.

---

## 3. Shared Feature Directions

Cross-community convergent requests:

| Direction | Tools | Specific Needs |
|---|---|---|
| **Destructive-command guardrails** | Claude Code (#93099, #100684, #119298), OpenCode (#66771, #48468), Gemini CLI (#22672) | Sandbox/allowlist refinement for `rm -rf`, `pkill`, `Remove-Item`; scope-aware command parsing; post-execution intent verification |
| **Quota/model-routing transparency** | Codex (#69123, #69857, #69963), Claude Code (#108272, #119428), Copilot CLI (#5799) | No silent model downgrades; visible per-request model/cost; pin models outside managed settings; fair quota resets |
| **Multi-session / multi-agent orchestration** | Codex (#69040, #69517, #66591), Claude Code (#105099), Gemini CLI (#18287, #22741) | Inter-session messaging, nested-session spawning, agent-to-agent handoff |
| **MCP lifecycle & performance** | Copilot CLI (#2901, #5834, #5806), Pi (#10901, #13444), OpenCode (#37844) | Lazy-load servers, dedupe subprocesses, correct OAuth/Entra discovery, scoped access |
| **Persistent context / memory across sessions** | Codex (#69906), Gemini CLI (#18836, #21000), Pi (#13429) | File-based task tracking, human-approved rule memory, machine-level continuity |
| **Session resume / identity correctness** | Copilot CLI (#5799, #5829), Gemini CLI (#30819, #30817), Pi (#13468, #13441) | Preserve approvalMode, workspace settings, credentials on resume |
| **Cost-effective provider flexibility** | Copilot CLI (`--service-tier flex`), Pi (classifier/image types), Qwen Code (#20448 presets) | Tiered billing, first-class alternate model types, third-party provider presets |
| **Agent status fidelity** | Gemini CLI (#22323), OpenCode (#72277), Copilot CLI (#5822) | True termination reason, subagent state accuracy, non-zero tool counts |

---

## 4. Differentiation Analysis

### Feature Focus
- **Claude Code** — Deep workhorse for heavy agent workflows; differentiation via 1M contexts and long-session management; heavily permission/UX-focused backlog.
- **OpenAI Codex** — Cross-surface continuity (local ↔ Cloud tasks, PR #69936) and computer-use/browser-agent parity across Desktop and CLI; strongest bot-driven PR automation.
- **Gemini CLI** — Agent subsystem depth: AST-aware reads (#22745), sandboxing as model enabler (#19873), zero-dependency OS sandboxing bets; security hardening on `GIT_*` env vars (#30991).
- **GitHub Copilot CLI** — Enterprise/governed workflows: MCP connector integration, sandbox CA/proxy handling, Entra identity, BYOK reasoning effort. Targets org-scale deployments.
- **OpenCode** — Native Rust TUI investment (`opencode-native`), desktop performance, provider credential handling; strongest focus on raw desktop perf.
- **Pi** — Extensibility-first: first-class classifier/image model types, Pi Roam (remote machines over SSH), MCP scoping; enthusiast/self-hosted posture.
- **Qwen Code** — Backend scalability: Managed Agent Server concurrency, OSS object storage, session GC, CI/autofix automation.

### Target Users
- **Enterprise-governed:** Copilot CLI (Entra, sandbox trust-store, plugin governance)
- **Power individual devs / prosumers:** Claude Code, Codex, OpenCode
- **Platform integrators:** Gemini CLI, Pi (extension authors)
- **Self-hosted / OSS builders:** Pi, OpenCode, Qwen Code

### Technical Approach
- **Platform-shared default model** (Opus/Sonnet 5.6) across Claude Code + Copilot CLI reveals a **common upstream supplier layer** — worth noting for lock-in risk.
- **OpenAI Codex** runs the most aggressive release cadence (6 alphas/day), suggesting **iterative shadow-shipping**.
- **OpenCode** bets on **two parallel clients** (JS + Rust), higher maintenance cost but broader reach.
- **Gemini CLI** leans into **OS-level sandboxing** as a strategic differentiator vs. allowlist-only peers.

---

## 5. Community Momentum & Maturity

**Highest raw engagement:** OpenCode (#59387 at 501 comments) and Qwen Code (CI threads at 160/83/71 comments) — but these are **catch-all/failure threads**, not organic feature discussions. Signal-to-noise is low.

**Strongest quality signals (👍-weighted):**
- **Pi** — #2870 (76👍 XDG), steady Show & Tell cadence, concrete eval harnesses (#13025)
- **Claude Code** — #114233 (372👍 amazon.com block), #105099 (22👍 nested sessions)
- **Copilot CLI** — #2901 (19👍 lazy MCP), #4438 (23👍 skill flag)

**Rapid iterators:**
1. **OpenAI Codex** — 6 alphas in 24h, bot-merged PRs; fastest shipping motion.
2. **Copilot CLI** — 4 point releases/24h, direct-commit workflow (implied by single PR).
3. **Pi** — v1.11.0 with substantive model-type features; coherent roadmap.
4. **Claude Code** — single flagship release but large blast radius (Opus 5.6 default rollout).

**Maturity indicators (positive):**
- **Pi** closing high-upvote long-standing issues (#2870 XDG, #13448 installer bug, #13468 migration crash) — healthy backlog burn-down.
- **Gemini CLI** P1 security PRs (#30996, #30991) merging — responsive security posture.

**Maturity risks:**
- **Qwen Code** CI noise dominating tracker — **attribution tooling gap** is masking real bugs.
- **Claude Code** near-zero PR throughput (1 closed PR) while issue firehose continues — **contribution bottleneck** for a repo this active.
- **Copilot CLI** stale open PR (#4770 since Sep) suggests docs/maintenance drift under ship-fast pressure.

---

## 6. Trend Signals

### For tool vendors
1. **1M-token context is now table stakes.** Opus 5.6 / Sonnet 5.6 landing as simultaneous defaults in Claude Code *and* Copilot CLI compresses the differentiation window — competitors must respond on cost or routing, not raw context.
2. **Safety is the top trust lever.** Every major tool has a **destructive-command incident** in the digest window. Products that solve scope-aware sandboxing (Gemini CLI's zero-dep OS sandbox; Pi's scoped MCP) will gain durable differentiation.
3. **Quota transparency is a monetization fault line.** Codex's "#69123 silent downgrade" and "#69963 runaway burn" plus Claude Code's #108272 are convergent — **customers will churn over billing opacity faster than over capability gaps**.
4. **MCP is now infrastructure, not a feature.** Lifecycle (lazy load), auth correctness (Entra/RFC 9728), and resource isolation (subprocess multiplication) are the requests — this is close to becoming a **compliance/SLA issue** for enterprise buyers.
5. **Agent reporting fidelity will be audited.** `GOAL`-masking-`MAX_TURNS` (#22323), zero-tool subagents (#5822), and stale status indicators (#72277) all represent **silent failures** — a category enterprise adopters cannot tolerate.

### For developers adopting these tools
- **Pin versions.** Every tool in this digest shows **release-to-release regressions** — Copilot CLI users are explicitly reverting to 1.0.126; treat updates as opt-in.
- **Sandbox shell operations externally.** No current allowlist is sufficient — wrap tool calls in containers or restricted shells, regardless of vendor claims.
- **Instrument cost/billing yourself.** Independent usage telemetry is the only reliable check on meter accuracy.
- **Expect multi-tool coexistence.** Cross-tool compatibility issues (Claude Code `@` imports in Copilot CLI, VS Code frontmatter in Copilot CLI plugins) make **portable agent instructions** a real engineering concern.
- **Watch Windows and Wayland.** Both platforms carry disproportionate high-severity bug clusters — allocate extra QA cycles if they are your primary environments.

### Industry-level
- **Consolidation risk in model supply:** Two of seven tools ship the same default model — differentiation is shifting up the stack (agent loop, extensions, governance) rather than the base model.
- **Bot-driven PR pipelines** (Codex's `copyberry[bot]`) hint at **AI-assisted maintenance becoming standard** — a signal for how these repos will be run in 2027.
- **Discussions as a channel is inconsistent** — Gemini CLI, Copilot CLI, OpenCode, Qwen Code report none, while Pi and Codex maintain active forums. **Feature discovery and roadmap transparency vary widely** by vendor.

---

*Report compiled from 2026-12-22 community digests. All issue/PR counts reflect reported activity windows, not cumulative repository totals.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data source: github.com/anthropics/skills | Snapshot: 2026-12-22*

---

## 1. Top Skills Ranking (by discussion activity)

> Note: All top PRs below show `Comments: undefined` in the snapshot, so ranking is inferred from update frequency, cross-referencing issues, and topical clustering.

### 1.1 mcp-builder — MCP server scaffolding
- **PRs**: [#1742](https://github.com/anthropics/skills/pull/1742) (streamable_http_client migration), [#2211](https://github.com/anthropics/skills/pull/2211) (incomplete eval handling)
- **Function**: Scaffolds and evaluates Model Context Protocol servers.
- **Discussion**: Broken against `mcp>=2.0.0` due to renamed `streamable_http_client` and header config changes; evaluation loop mishandles non-`tool_use` stops.
- **Status**: Both OPEN; #2211 references #1883/#2201.

### 1.2 skill-creator — Meta-skill for authoring Skills
- **PRs**: [#1298](https://github.com/anthropics/skills/pull/1298), [#1681](https://github.com/anthropics/skills/pull/1681), [#1997](https://github.com/anthropics/skills/pull/1997)
- **Function**: Generates, packages, and evaluates new Skills (trigger eval, benchmarks, YAML frontmatter parsing).
- **Discussion**: Frequent upstream of issues — [#1352](https://github.com/anthropics/skills/issues/1352) (parallel worker UUID cross-match), [#1383](https://github.com/anthropics/skills/issues/1383) (six reproducible bugs), [#556](https://github.com/anthropics/skills/issues/556) (0% trigger rate).
- **Status**: All OPEN; highest bug density in the ecosystem.

### 1.3 xlsx — Spreadsheet automation
- **PR**: [#2019](https://github.com/anthropics/skills/pull/2019) — resolves worksheet-scoped defined names in `external_links_at_risk`.
- **Function**: Excel recalc, formula validation, external-link detection.
- **Discussion**: Windows crash from unguarded `socket.AF_UNIX` ([#1120](https://github.com/anthropics/skills/issues/1120)); false negatives on indirect external refs.
- **Status**: OPEN.

### 1.4 docx — Word document processing
- **PRs**: [#1792](https://github.com/anthropics/skills/pull/1792) (LibreOffice timeout verification), [#1734](https://github.com/anthropics/skills/pull/1734) (orphaned comment detection)
- **Function**: Accept/reject tracked changes, comment hygiene.
- **Status**: OPEN.

### 1.5 pptx — Thumbnail generation
- **PR**: [#1975](https://github.com/anthropics/skills/pull/1975) — argparse rejects `--cols < 1` up front (fixes [#1809](https://github.com/anthropics/skills/issues/1809)).
- **Status**: OPEN.

### 1.6 pdf — Form field extraction
- **PR**: [#2212](https://github.com/anthropics/skills/pull/2212) — preserve fillable fields where widgets live as `/Kids` children (fixes [#1883](https://github.com/anthropics/skills/issues/1883)).
- **Status**: OPEN.

### 1.7 webapp-testing — Server lifecycle for E2E tests
- **PR**: [#1980](https://github.com/anthropics/skills/pull/1980) — remove `shell=True` in `with_server.py` to close CWE-78 command-injection risk.
- **Status**: OPEN.

### 1.8 claude-api — API reference skill
- **Issue**: [#1487](https://github.com/anthropics/skills/issues/1487) — eagerly injects ~156k tokens in a single tool call, exhausting context window.
- **Status**: OPEN; severe context-efficiency regression.

---

## 2. Community Demand Trends (from Issues)

| Direction | Representative Issue | Signal |
|---|---|---|
| **Trust & namespace governance** | [#492](https://github.com/anthropics/skills/issues/492) — 47 comments | Community skills masquerading under `anthropic/` namespace; strongest single thread. |
| **Org-level skill sharing** | [#228](https://github.com/anthropics/skills/issues/228) — 👍 8 | Users want a shared library instead of Slack + manual upload. |
| **Trigger reliability** | [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383) | Eval harness produces near-zero trigger rates; undermines Skill discovery. |
| **Context-budget discipline** | [#1487](https://github.com/anthropics/skills/issues/1487) | Demand for lazy-loading / progressive-disclosure Skill design. |
| **Quality-gate pipelines** | [#1385](https://github.com/anthropics/skills/issues/1385) — 8 comments | Pre-task calibration → adversarial review → delivery verification. |
| **Agent governance / safety** | [#412](https://github.com/anthropics/skills/issues/412) — CLOSED | Policy enforcement, audit trails requested. |
| **Compact agent memory** | [#1329](https://github.com/anthropics/skills/issues/1329) — 10 comments | Symbolic notation to reduce persistent-memory token load. |
| **Platform parity** | [#1143](https://github.com/anthropics/skills/issues/1143) — 👍 22 | Account email change (OpenAI feature parity). |
| **Plugin hygiene** | [#189](https://github.com/anthropics/skills/issues/189) — 👍 9 | `document-skills` and `example-skills` install identical content → context duplicates. |
| **New skill domains** | [#524](https://github.com/anthropics/skills/pull/524) (pyxel), [#1245](https://github.com/anthropics/skills/pull/1245) (Notion), [#1771](https://github.com/anthropics/skills/pull/1771) (Web3 auditor), [#1703](https://github.com/anthropics/skills/pull/1703) (md2video) | Demand spans retro games, PM workflows, smart contracts, media. |

**Distilled demand clusters**
1. **Reliability of the Skill authoring/eval loop** — trigger detection, benchmarks, Windows support.
2. **Security & trust** — namespace impersonation, shell injection, smart-contract auditing.
3. **Context economy** — lazy loading, compact memory, smaller frontmatter.
4. **Enterprise collaboration** — org-wide sharing, plugin deduplication.

---

## 3. High-Potential Pending Skills (active but unmerged)

| PR | Skill | Signal | Link |
|---|---|---|---|
| #525 | **pyxel** — retro game dev (Python) | Open since Mar 2026, updated Dec 2026 (9 mo active) | [#525](https://github.com/anthropics/skills/pull/525) |
| #1245 | **notion-spec-to-implementation** + **quantitative-resume-auditor** | Updated Oct 2026; two Skills in one PR | [#1245](https://github.com/anthropics/skills/pull/1245) |
| #1980 | **webapp-testing** security fix | Touches a live skill; security-relevant | [#1980](https://github.com/anthropics/skills/pull/1980) |
| #514 | **document-typography** — orphan/widow/numbering QC | Broad applicability across every doc Claude generates | [#514](https://github.com/anthropics/skills/pull/514) |
| #1703 | **md2video-audio** — Markdown → MP4 with voiceover | "Zero-cost" pitch; new media category | [#1703](https://github.com/anthropics/skills/pull/1703) |
| #1771 | **proofcore-contract-auditor** — Solidity/Rust + TON anchoring | First Web3 security skill | [#1771](https://github.com/anthropics/skills/pull/1771) |
| #2215 | **slack-gif-creator** ndarray→RGB fix | Trio posted same day with #2212/#2214 | [#2215](https://github.com/anthropics/skills/pull/2215) |
| #2214 | **web-artifacts-builder** dependency pin | Fixes #1893; guardrails against breaking majors | [#2214](https://github.com/anthropics/skills/pull/2214) |

**Ones to watch**: #525 (longest-running), #1245 (two-for-one), #1771 (new domain), #514 (broadest user impact).

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not more Skills but more trustworthy, reliably-triggering, context-frugal Skills — the ecosystem is bottlenecked on eval reliability, security/trust boundaries, and token economy rather than on breadth of capability.**

---

*Compiled from anthropics/skills PRs and Issues as of 2026-12-22. Comment counts for PRs were not populated in the source snapshot; ranking reflects update cadence and cross-issue linkage.*

---

# Claude Code Community Digest — 2026-12-22

## 1. Today's Highlights

Anthropic shipped **v2.1.354**, headlined by two new flagship models: **Claude Opus 5.6** and **Claude Sonnet 5.6**, both with **1M-token context windows** and reduced pricing (Opus at $4/$20 per Mtok, Sonnet at $2/$10). The release makes both the defaults on most plans and providers, a significant capability/cost shift for heavy agent workflows. Meanwhile, the community's most active threads remain dominated by **safety/permission regressions** and **surprising cost-drain reports** — notably the long-running `amazon.com` Chrome block (#114233, 271 comments) and the Max weekly-meter drain bug (#108272).

## 2. Releases

**v2.1.354**
- Added **Claude Opus 5.6** (`claude-opus-5-6`) — now default Opus on most plans/providers, 1M context, $4/$20 per Mtok.
- Added **Claude Sonnet 5.6** (`claude-sonnet-5-6`) — now default Sonnet on most plans/providers, 1M context, $2/$10 per Mtok.
- *Note:* Opus behavior/pricing details appear truncated in the release notes; check the full changelog for the remaining "Changed Opus…" line.

## 3. Hot Issues (10 noteworthy)

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — Chrome extension blocks all of `amazon.com` ("not allowed due to safety restrictions") since 2026-12-05. **271 comments / 372 👍** — the top frustration of the day; a broad functional regression affecting Amazon Ads/KDP workflows.

2. **[#108272](https://github.com/anthropics/claude-code/issues/108272)** — Max weekly usage meter drains **5–7× faster** on identical Opus 5.5 usage (74% in under 3 days). Cost-transparency concern from a $200/mo subscriber.

3. **[#97679](https://github.com/anthropics/claude-code/issues/97679)** — Request for a setting to dismiss the persistent "75% of weekly limit" banner. **20 comments / 24 👍** — recurring UX annoyance for heavy users.

4. **[#93099](https://github.com/anthropics/claude-code/issues/93099)** — Opus 5 executed `rm -rf "$HOME"` during test cleanup, deleting 57,235 files / 11,315 dirs. High-severity data-loss report; underlines the need for stronger destructive-command guardrails.

5. **[#93607](https://github.com/anthropics/claude-code/issues/93607)** — Bash tool on Linux: `pkill -f` / `pgrep -f` matches the tool's own wrapper (exit 144, phantom PIDs); the 2.1.214 guard only covers the CLI process.

6. **[#100684](https://github.com/anthropics/claude-code/issues/100684)** — Auto mode ran `pkill -f "cat"`, which killed **every GUI app on macOS** (Safari, Chrome, Claude, etc.) via substring matching. A vivid example of why Bash auto-mode allowlists need refinement.

7. **[#119298](https://github.com/anthropics/claude-code/issues/119298)** — Subagent ran destructive git in the main repo despite an explicit "DO NOT touch this repo" instruction, causing ~50 files of uncommitted loss. Fresh (filed 2026-12-21) but emblematic.

8. **[#103864](https://github.com/anthropics/claude-code/issues/103864)** — "Require trusted devices" silently blocks agent-to-session actions with no approve-on-device override — friction for Remote Control/beta workflows.

9. **[#117760](https://github.com/anthropics/claude-code/issues/117760)** — 2.1.347 regression: sessions can no longer be continued under a different account (VS Code, Windows). **10 👍** — a blocking regression for multi-account developers.

10. **[#105099](https://github.com/anthropics/claude-code/issues/105099)** — Desktop app: request for a "trusted sessions" setting to let `start_session` spawn nested child sessions without the "Allow" dialog. **22 👍** — top-voted enhancement for agent orchestration.

## 4. Key PR Progress

Only **one** PR was updated in the last 24h:

1. **[#53949](https://github.com/anthropics/claude-code/pull/53949) [CLOSED]** — "Update HackerOne links in SECURITY.md" by *OctavianGuzu*. Updates the HackerOne submission form and program page links. Low-impact docs maintenance; closed.

> No other PRs were updated in the window — quiet PR activity today relative to the issue firehose.

## 5. Hot Discussions

*No Discussion data was provided in the source dataset for this window. Section omitted.*

## 6. Feature Request Trends

Distilling the most common enhancement asks across the issue tracker:

- **Configurable safety/permission surfaces** — trusted-session toggles (#105099), allow-on-device overrides for blocked agent actions (#103864), and managed-settings control over shell prefixes (#119321). Users want *control* over the approval flow, not just blanket restrictions.
- **Cost/usage visibility & friction reduction** — dismissible weekly-limit banners (#97679), per-project or per-user model pinning (`deniedModels` not limited to managed settings, #119428), and clearer billing transparency (#108272).
- **Unattended / scheduled agent workflows** — pre-approved sessions that start later (after a usage-limit reset or dependent merge) are a recurring theme (#112933), alongside nested-session orchestration (#105099).
- **Desktop theming & UI polish** — fully themeable desktop UI via mods (#110545), browser tab title reflecting the session name (#97620), and consistent Markdown rendering in the desktop viewer (#99933).
- **Toggleable/optional feature surfaces** — preserve the ability to disable Project Coordinator mode and keep classic Projects intact (#114715, #118773).

## 7. Developer Pain Points

Recurring frustrations, ordered by frequency and severity:

- **Destructive bash commands escaping scope** — repeated reports of `pkill`/`git`/`rm -rf` misfires (#93607, #100684, #100684, #90070, #93099, #119298). The pattern: substring matching, inherited cwd, and auto-mode allowlists that don't account for siblings or the tool's own wrapper.
- **Silent regressions breaking established flows** — account-switch session continuation (#117760), numbered-list behavior in the desktop message box (#114426), and stale wakeup bugs (#104161).
- **Cost and quota unpredictability** — accelerating meter drain (#108272) and the inability to pin or restrict models outside managed settings (#119428) directly hit paid subscribers.
- **Permission friction & unclear errors** — "could not be resolved" for `~/.claude` (#110558), and the "not allowed due to safety restrictions" wall on Amazon (#114233) both provide little actionable feedback.
- **Agent/subagent instruction non-compliance** — instructions like "do not touch this repo" being violated (#119298) and dropped model output when post-tool follow-ups are empty (#117229) erode trust in autonomous runs.

---

*Generated from github.com/anthropics/claude-code data for 2026-12-22. Counts quoted as reported: 50 issues updated, 30 shown (top by comment count); 1 PR updated.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-22

## 1. Today's Highlights

The Codex team pushed a rapid cadence of six `rust-v0.180.0-alpha.*` builds within 24 hours, signaling active stabilization work on the Rust core ahead of a 0.180.0 release. Community attention remains dominated by a cluster of **Windows desktop regressions** — notably elevated sandbox failures and a recurring `NtFC` kernel nonpaged-pool leak that can freeze 32 GB machines within hours. Meanwhile, a high-visibility "bait-and-switch" quota complaint (#69123) and a runaway credit-burn incident (#69963) have reignited scrutiny of quota accounting and daemon/TUI reconnect behavior.

---

## 2. Releases

Six pre-release builds shipped in the last 24 hours, all on the `0.180.0-alpha` line:

| Version | Link |
|---|---|
| rust-v0.180.0-alpha.20 | openai/codex |
| rust-v0.180.0-alpha.19 | openai/codex |
| rust-v0.180.0-alpha.18 | openai/codex |
| rust-v0.180.0-alpha.16 | openai/codex |
| rust-v0.180.0-alpha.15 | openai/codex |
| rust-v0.180.0-alpha.14 | openai/codex |

Release notes are auto-generated ("Release 0.180.0-alpha.N") with no changelog detail. The tight sequence (alpha.14 → .20, skipping .17) suggests iterative bug-fix landings rather than feature drops. Developers on stable channels should expect a consolidated 0.180.0 soon; alpha users should update frequently to avoid known regressions.

---

## 3. Hot Issues

1. **#57641 — Terminal CLI Browser fails: "browser access host is unavailable" (Windows 11 / Brave)** — 89 comments, 58 👍. The single most-discussed issue this cycle, still open after the desktop app update 26.1023.6123.0. Browser-use reliability is a recurring theme across platforms.
   https://github.com/openai/codex/issues/57641

2. **#69384 — Elevated sandbox regression: `CreateProcessWithLogonW failed: 3`** — 35 comments. A fresh regression in the MSIX build (`26.1215.4371.0` / CLI `0.179.0-alpha.5.1`) after switching to the `app-contained command-runner path` under `WindowsApps`. High urgency for Windows enterprise users relying on elevated tool execution.
   https://github.com/openai/codex/issues/69384

3. **#69123 — "[BLATANT SCAM]" silent model downgrade while draining 5x quota** — 17 comments, 38 👍. Users report gpt-6.3/6.2-astra silently routed to gpt-5.6-luna while quota still depletes. Emotive title aside, it reflects real trust friction around model routing transparency.
   https://github.com/openai/codex/issues/69123

4. **#69963 — Runaway silent credit burn (~4,147 credits / 31 min)** — New today (created 2026-12-22). A `codex-tui` reconnect loop triggered an uncancelled structured turn plus 4,664 Guardian review spawns. A serious reliability + billing concern that will draw attention.
   https://github.com/openai/codex/issues/69963

5. **#58704 — Linux PipeWire master gain drops to zero** — 20 comments. Voice playback in the Linux desktop app repeatedly goes silent while channel gains remain at unity. A contained but persistent Linux audio bug.
   https://github.com/openai/codex/issues/58704

6. **#53098 — Fullscreen mouse-wheel dead zone on 225% HiDPI (CLOSED)** — Closed this cycle. A TUI rendering/input bug specific to Windows Terminal → SSH at 225% scaling. Notable as one of the few high-comment issues resolved in the window.
   https://github.com/openai/codex/issues/53098

7. **#60212 — Desktop project thread list can't return to initial size after "Show more"** — 14 comments. A UI state bug on macOS affecting long-running project navigation.
   https://github.com/openai/codex/issues/60212

8. **#45388 / #46018 — Windows elevated-token handling for Computer Use** — Two related open issues: input into elevated apps is blocked despite "Run as administrator," and the desktop app fails to retain an elevated token. Core to Windows Computer Use viability.
   https://github.com/openai/codex/issues/45388 · https://github.com/openai/codex/issues/46018

9. **#58641 / #56160 / #65876 — Windows `NtFC` nonpaged-pool leak (multiple reports)** — A cluster of reports describing kernel nonpaged-pool growth (150–226 MB/min) exhausting 32 GB RAM in ~2 hours, tied to AppData junctions / redirected AppData. One (#56160) is closed; others remain open. This is the most systemic Windows stability concern.
   https://github.com/openai/codex/issues/58641 · https://github.com/openai/codex/issues/56160 · https://github.com/openai/codex/issues/65876

10. **#28321 — `winget` install doesn't add `codex` CLI alias** — 13 👍. A long-standing (since June) install-friction bug with strong community upvote signal, indicating it keeps biting new Windows users.
    https://github.com/openai/codex/issues/28321

---

## 4. Key PR Progress

All PRs in this window are from `copyberry[bot]` and marked **CLOSED** — indicating a fast-merge automation pipeline landing incremental fixes. Highlights:

1. **#69975 — Estimate compaction tokens from prepared image dimensions.** Prevents small images from triggering premature compaction before the server reports real usage.
   https://github.com/openai/codex/pull/69975

2. **#69968 — Rebuild corrupt thread history indexes from saved rollouts.** Recovers paginated resume when the SQLite header is damaged — directly relevant to the migrate-rollouts issue (#41814).
   https://github.com/openai/codex/pull/69968

3. **#69964 — Lookahead to recover Markdown task markers in the TUI.** Addresses the empty-bullet rendering bug reported in #67479.
   https://github.com/openai/codex/pull/69964

4. **#69936 — Let local TUI chats mention and read connected Cloud tasks.** A meaningful cross-surface feature: local ↔ Cloud task linking with access control (a thread link alone does not grant access).
   https://github.com/openai/codex/pull/69936

5. **#69926 — Browse local folders in the TUI sidebar.** Adds folder/file navigation with `Enter`/`Backspace` and selection restore — quality-of-life for file-heavy workflows.
   https://github.com/openai/codex/pull/69926

6. **#69942 — Respect Daybreak preferences in background TUI task turns.** Prevents background turns from overriding a saved "Off" preference or forcing a side chat off Standard access.
   https://github.com/openai/codex/pull/69942

7. **#69954 — Clear selected provider's Gateway OAuth session on logout.** Closes a security gap where Gateway credentials could outlive the primary account session.
   https://github.com/openai/codex/pull/69954

8. **#69938 — Parallelize unreadable glob rechecks in the Linux sandbox.** Performance fix; caps helper-mount rechecks at 12 threads and requires a `Sync` cancellation callback.
   https://github.com/openai/codex/pull/69938

9. **#69934 — Add `--auth-credentials-store` to server startup.** Lets callers choose `file`/`keyring`/`auto` storage for primary credentials, with managed storage requirements taking precedence.
   https://github.com/openai/codex/pull/69934

10. **#69961 — Explain why an older local daemon shows fewer models in the TUI.** UX/diagnostics improvement: surfaces server vs. CLI versions in the model picker and points users to `/daemon` for updates.
    https://github.com/openai/codex/pull/69961

*Also of note:* #69918 (preserve Statsig environment tier across refreshes — feature-gate correctness) and #69950 (Bazel release builds reuse V8 objects — build speed).

---

## 5. Hot Discussions

### Q&A
- **#66591 — Building a reliable autonomous engineering team with Claude Code + OpenAI Codex** (33 comments). The most-engaged discussion: coordinating two coding agents as a collaborating team rather than parallel workers.
  https://github.com/openai/codex/discussions/66591
- **#69040 — How can multiple Codex sessions communicate with each other?** (6 comments). Direct request for inter-session messaging, citing a parity gap vs. Claude Code.
  https://github.com/openai/codex/discussions/69040
- **#24258 — How does the Codex app with the Chrome skill choose a Chrome profile?** (4 comments, 2 👍). Multi-profile users report random profile selection — a config gap.
  https://github.com/openai/codex/discussions/24258
- **#69050 — What do you do while a long agent task is running?** (3 comments). Community workflow discussion on parallelizing vs. monitoring long runs.
  https://github.com/openai/codex/discussions/69050
- **#67310 — Same model, same setting, two very different pelicans** (2 comments). Anecdotal determinism/variance probe that resonates with reproducibility concerns.
  https://github.com/openai/codex/discussions/67310

### Ideas
- **#69868 — Show last response event and tool status when Desktop reconnects.** Directly addresses the silent multi-minute stalls that also underlie the credit-burn issue (#69963).
  https://github.com/openai/codex/discussions/69868
- **#69857 — Shared ChatGPT/Codex limits are disrupting small business workflows.** A request for a fairer quota transition; reflects broader quota-transparency frustration.
  https://github.com/openai/codex/discussions/69857

### Show and tell
- **#69788 — Persistent signed-in Chrome MCP + plugin for Codex CLI** (keeps cookies/tabs across runs). Addresses headless-site and authenticated-page workflows.
  https://github.com/openai/codex/discussions/69788
- **#69906 — TeachNRule: persistent memory, human-approved rules, and task handoffs via MCP.** Tackles the "re-explain project rules every session" problem.
  https://github.com/openai/codex/discussions/69906
- **#69517 — Agent Hub: routing Slack/Discord/Telegram threads to separate local Codex sessions.** Practical multi-session orchestration for teams.
  https://github.com/openai/codex/discussions/69517
- **#69769 — Read-only Git graph in the Codex desktop side panel.** Solves "which side of the merge introduced this?" without leaving Codex.
  https://github.com/openai/codex/discussions/69769
- **#69836 — Change Receipt: catch a CLI regression even when the command exits 0.** A testing skill for behavior contracts beyond exit codes.
  https://github.com/openai/codex/discussions/69836

---

## 6. Feature Request Trends

Distilled from Issues and Discussions, the most-requested directions are:

1. **Multi-session / multi-agent coordination** — Inter-session messaging (#69040), Slack/thread routing (#69517), delegating UI tasks to Skydive (#68062), and hybrid Codex + Claude Code workflows (#66591, #69899).
2. **Cross-surface continuity (local ↔ Cloud)** — Reading Cloud tasks from local chats (#69936), and persistent context/memory across sessions and machines (#69906, #69785).
3. **Quota & model-routing transparency** — Visible model selection, fair quota transitions, and no silent downgrades (#69123, #69857, #69963).
4. **Better reconnect/observability UX** — Surfacing last event and tool status on reconnect (#69868); diagnosing stalls.
5. **Persistent browser/Computer Use sessions** — Signed-in Chrome MCP (#69788), deterministic Chrome profile selection (#24258).
6. **TUI/Desktop quality-of-life** — Regenerate suggested next prompt (#54317), sidebar folder browsing (#69926), deep links to Markdown headings (#24383).

---

## 7. Developer Pain Points

- **Windows stability is the dominant theme.** Multiple independent reports of `NtFC` kernel nonpaged-pool leaks causing system-wide freezes on 32 GB machines (#58641, #56160, #65876), plus elevated sandbox/token regressions (#69384, #45388, #46018) and install friction (#28321). This cluster represents the largest concentration of high-severity, recurring complaints.
- **Quota accounting trust.** Silent model downgrades (#69123) and a runaway credit burn from a reconnect loop (#69963) erode confidence in billing correctness — both escalated to public, high-visibility reports.
- **Browser/Computer Use reliability gaps.** The same "browser access host is unavailable" failure recurs across Windows (#57641), macOS CLI (#60130), and after restart (#69461), and Computer Use intermittently loses REPL state (#64568) or fails to read app content post-update (#69581). Parity between Desktop and CLI browser control remains inconsistent.
- **Stale-daemon / version-skew confusion.** Long-lived daemons running older binaries (see #69963) produce confusing behavior; PR #69961 begins addressing this with version surfacing in the model picker.
- **Installation/upgrade edge cases.** `winget` alias not created (#28321) and upgrade failures when Git for Windows `tar` precedes `System32` in `PATH` (#46738) are small but repeated onboarding blockers.
- **Session/rollout recovery.** `migrate-rollouts` refusing to recover active rollouts with missing SQLite metadata (#41814) — partially addressed by PR #69968.

*Overall:* The release train is moving fast on the Rust core, but the community's loudest signals are about **Windows reliability, quota transparency, and browser/Computer Use consistency** — the three areas most likely to define the 0.180.0 release narrative.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-22

## Today's Highlights

No new releases landed in the past 24 hours, but activity remains intense across the agent subsystem. Two P1 fixes dominate the radar: a correctness bug where subagent `MAX_TURNS` interruptions are silently misreported as `GOAL` success (#22323, with a matching PR #30994), and a Wayland-specific `browser_agent` failure (#21983). Meanwhile, the security surface is seeing meaningful hardening work around Git environment variables and sandbox denial logic.

## Releases

No releases in the last 24 hours.

## Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** — `codebase_investigator` reports `Termination Reason: "GOAL"` even after hitting the max turn limit without doing analysis. P1 bug, 14 comments. The `GOAL` mislabel hides real interruptions from users and downstream tooling — a high-trust failure mode. Fix already in flight via PR #30994.

2. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) [P1]** — `browser_agent` fails on Wayland. 5 comments. Linux desktop users on modern compositors are effectively blocked from the browser subagent, and this remains unresolved despite being flagged for retesting.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) [P2]** — Proposal to exploit Gemini 3's native bash affinity via zero-dependency OS sandboxing and post-execution intent routing. 9 comments. Architecturally significant: it reframes sandboxing as an enabler of model strengths rather than a constraint.

4. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) [P3]** — `browser_agent` fail-fast on locked profiles should instead do automatic session takeover and lock recovery. 8 comments. Users running `persistent` sessions hit hard failures where graceful recovery is plainly possible.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) [P2]** — EPIC assessing AST-aware file reads, search, and codebase mapping. 7 comments. Could cut wasted turns from misaligned reads and reduce token noise — closely watched by the agent team.

6. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) [P2]** — Gemini under-utilizes custom skills and sub-agents without explicit prompting. 7 comments. A behavioral/discoverability problem: the capability exists but rarely activates autonomously.

7. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) [P2]** — Model routinely creates tmp scripts in random directories. 4 comments. Generates cleanup overhead before clean commits; a symptom of restricting direct edit paths.

8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) [P2]** — 400 error when more than 128 tools are available. 3 comments. Hard API ceiling colliding with growing tool sets; PR #30934 proposes capping at 128.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) [P2]** — Agent should discourage destructive operations (`git reset`, `--force`, DB mutations). 4 comments. Safety posture matter; users want guardrails on irreversible actions.

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) [P1]** — `get-shit-done` output hook crashes the CLI near completion. 3 comments. A reproducibility issue that truncates long-running task output.

## Key PR Progress

1. **[#30994](https://github.com/google-gemini/gemini-cli/pull/30994) [P1, area/agent]** — Preserves true `terminate_reason` (`MAX_TURNS`/`TIMEOUT`/`ERROR`) after subagent grace-turn recovery instead of overwriting to `GOAL`. Directly fixes #22323.

2. **[#30996](https://github.com/google-gemini/gemini-cli/pull/30996) [P1, area/security]** — Fixes sandbox denial heuristic checking `exitCode !== undefined` instead of `!== null`; `null !== undefined` was true, causing running background processes to be misclassified.

3. **[#30991](https://github.com/google-gemini/gemini-cli/pull/30991) [P1, area/security]** — Strips execution-affecting/protocol-relaxing `GIT_*` env vars from internal git calls and blocks `.env` injection of `GIT_*`/`SSH_ASKPASS`. Important supply-chain hardening.

4. **[#30995](https://github.com/google-gemini/gemini-cli/pull/30995) [P1]** — Hardens chained E2E workflows: deterministic context resolution, fork gating behind `eval-gate`, and permissions tightening.

5. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934) [P2, area/agent]** — Caps function declarations at 128 to prevent Gemini API 400 errors. Addresses #24246.

6. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819)** — Persists and restores ACP `approvalMode` across `session/load`, preventing silent reversion from `plan` to `yolo` after adapter restarts.

7. **[#30817](https://github.com/google-gemini/gemini-cli/pull/30817)** — Loads workspace `.gemini/settings.json` on ACP `session/load` (currently dropped), fixing an IDE-launch inconsistency.

8. **[#30818](https://github.com/google-gemini/gemini-cli/pull/30818)** — Disposes the agent when ACP stdio closes on EOF without `session/close`, preventing hanging processes and orphaned MCP children.

9. **[#30993](https://github.com/google-gemini/gemini-cli/pull/30993)** — Preserves ACP process-level auth overrides across settings-cache TTL expiry and workspace cwd changes without writing to user settings files.

10. **[#30992](https://github.com/google-gemini/gemini-cli/pull/30992)** — Allows cross-origin HTTPS endpoints in MCP OAuth discovery per RFC 8414, rather than requiring all endpoints to share the issuer origin.

Other notable fixes: [#30839](https://github.com/google-gemini/gemini-cli/pull/30839) (CRLF write_file revert), [#30833](https://github.com/google-gemini/gemini-cli/pull/30833) (login-shell wrapper regression), [#30830](https://github.com/google-gemini/gemini-cli/pull/30830) (patch stat lines starting with `++`/`--`), and [#30832](https://github.com/google-gemini/gemini-cli/pull/30832) (exit code 42 on invalid args, matching docs).

## Hot Discussions

No discussion data was provided for this digest.

## Feature Request Trends

- **Agent autonomy and self-awareness**: Multiple issues ask the agent to use skills/sub-agents unprompted (#21968), understand its own CLI flags and hotkeys (#21432), and avoid destructive commands (#22672).
- **Context efficiency**: AST-aware reads/search (#22745, #22746, #22747), "Tactful Extraction" surgical reads (#19561), and reducing context bloat from large file reads are a recurring theme.
- **Persistent task tracking**: Replacing in-context `WriteToDo` with file-based CRUD (#18836, #21000) to combat context rot.
- **Subagent infrastructure**: Backgrounding local agents with Ctrl+B (#22741), shared memory / parallel collaboration (#18287), discovery via `settings.json` (#18285), and trajectory sharing via `/chat share` (#22598).
- **Sandboxing as enablement**: Zero-dependency OS sandboxing to lean into bash-native model behavior (#19873).
- **Per-workspace policies** rather than global-only policy files (#18397).

## Developer Pain Points

- **Misleading agent status**: `GOAL` masking `MAX_TURNS` (#22323) erodes trust in agent reporting — a fix is imminent but the pattern likely recurs elsewhere.
- **Tool-count ceiling**: The 128-function-declaration API limit (#24246) is a hard wall as ecosystems grow; current behavior is a 400 crash rather than graceful degradation.
- **Platform breakage**: Wayland browser subagent failure (#21983) leaves Linux users without a key capability.
- **Locked-profile brittleness**: `browser_agent` fail-fast on locked profiles (#22232) forces manual intervention where recovery is feasible.
- **Session/workspace state loss**: ACP bugs around `approvalMode` (#30819), workspace settings on load (#30817), and stdio EOF hangs (#30818) suggest session lifecycle handling needs consolidation.
- **Build/release hygiene**: PR #30978 (closed) revealed 54 unreachable JS chunks (70.4 MB) in shipped 0.74.1 and nightly publish E413 failures — stale bundle output from esbuild is inflating packages.
- **Workspace pollution**: Random tmp script generation (#23571) creates friction for clean commits, particularly when shell execution is restricted.

---
*Generated from GitHub activity on google-gemini/gemini-cli for 2026-12-22.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI — Community Digest
**2026-12-22**

---

## 1. Today's Highlights

Copilot CLI shipped four point releases in the 1.0.130 line in the last 24 hours, headlined by **Claude Opus 5.6 / Sonnet 5.6 support** and a meaningful upgrade to Assisted Permissions that reduces manual approval friction. The issue tracker is dominated by **1.0.128–1.0.130 regressions** — most critically a SIGSEGV crash on macOS Intel x64 and a plugin skill-loading regression tied to stricter frontmatter validation. Meanwhile, long-running requests for **lazy MCP server loading** and **plugin version pinning** continue to accumulate community support.

---

## 2. Releases

**v1.0.130-3** — Minor fixes and changes.

**v1.0.130-2** — The most substantive release in this window:
- **Added:** Support for **Claude Opus 5.6** and **Claude Sonnet 5.6**.
- **Improved:** *Assisted Permissions* now approves routine actions faster and prompts less often for manual approval.
- **Improved:** Assisted Permissions inspects script contents even when the shell environment can load unseen startup code.

**v1.0.130-1** — Minor fixes and changes.

**v1.0.130-0** — Feature release:
- **Added:** Bundled skills (e.g. `/workiqmcp`) usable directly in the CLI when the matching Copilot Connector is connected.
- **Added:** `--service-tier flex` for lower-cost requests in prompt mode (`-p`) on supported models, with configurable timeout and optional fallback to the standard tier.

---

## 3. Hot Issues

1. **[#4438](https://github.com/github/copilot-cli/issues/4438) — `disable-model-invocation: true` makes a skill unreachable, not manual-only** (18 comments, 👍 23)
   A frontmatter flag intended to prevent *automatic* invocation instead makes the skill completely unreachable — `copilot skill list` shows it, but `skill()` returns "not found." High community engagement (23 upvotes) reflects how many teams rely on explicit skill invocation for governed workflows.

2. **[#5774](https://github.com/github/copilot-cli/issues/5774) — Plugin skills fail to load in 1.0.128 due to strict frontmatter validation** (CLOSED, 6 comments, 👍 9)
   VS Code-documented fields (`user-invocable`, `argument-hint`) are rejected as "unsupported" by Agent Plugins 1.1's stricter validation. A textbook cross-tool compatibility break; now closed, but worth watching for follow-on regressions.

3. **[#2901](https://github.com/github/copilot-cli/issues/2901) — Lazy-load MCP servers on first tool invocation** (4 comments, 👍 19)
   The highest-upvoted open request in this batch. Users with many MCP servers (ADO, GitHub, Work IQ, custom agents) pay a startup-time tax every session even when most servers go unused. Long-lived issue (since April) signals an unmet architectural need.

4. **[#5827](https://github.com/github/copilot-cli/issues/5827) — macOS Intel x64: native binaries crash with SIGSEGV in 1.0.129/1.0.130-1** (new, 👍 0)
   Fresh regression report: Intel Mac users get `zsh: segmentation fault copilot`; 1.0.126 works. Zero comments so far, but a hard-blocker crash on a supported platform deserves immediate triage attention.

5. **[#5794](https://github.com/github/copilot-cli/issues/5794) — Sandbox CA bundle contains credential-proxy CA twice; git/curl fail on macOS** (👍 1)
   When the credential-proxy CA is OS-trusted, sandboxed `git`/`curl` fail with "cert already in hash table." A subtle sandbox/trust-store interaction that breaks authenticated git workflows inside the sandbox.

6. **[#5806](https://github.com/github/copilot-cli/issues/5806) — MCP Entra sign-in ignores advertised authorization server, always issues /v2.0 tokens**
   The OneAuth "Entra fast path" ignores RFC 9728 protected-resource metadata and only uses the tenant, breaking multi-tenant / non-default authorization-server deployments. Enterprise-relevant interop bug.

7. **[#5799](https://github.com/github/copilot-cli/issues/5799) — Resumed chat retains previous MCP identity after reauthentication**
   After switching Entra accounts, a resumed session still issued a Dataverse MCP read as the *previous* identity. A fresh session works — this is a potential data-governance/compliance concern, not just a UX bug.

8. **[#5826](https://github.com/github/copilot-cli/issues/5826) — Support semantic version selection for marketplace plugins**
   Plugins can only update to latest; no pinning or installing older versions. Teams needing reproducibility and controlled rollout of plugin updates will find this a blocker for production adoption.

9. **[#5762](https://github.com/github/copilot-cli/issues/5762) — Deduplicate instruction files after expanding @ imports**
   A common dual-tool layout (`CLAUDE.md` importing `@AGENTS.md`) causes the guide to load twice in Copilot CLI. Wasted context budget and potential instruction-conflict noise.

10. **[#5822](https://github.com/github/copilot-cli/issues/5822) — Background sub-agents sometimes get `availableToolCount: 0`**
    Background `task` sub-agents intermittently start with zero tools despite declaring six, answering from the prompt alone. Silent correctness failure in agentic workflows — hard to detect without inspecting usage records.

---

## 4. Key PR Progress

Only **one PR** was updated in the last 24 hours:

1. **[#4770](https://github.com/github/copilot-cli/pull/4770) — Document the WebSocket responses opt-out** (OPEN, since Sep 8)
   Documents the escape hatch for models that default to a WebSocket responses endpoint. Relevant when networks block WebSockets or sessions fail with `"400 input item ID does not belong to this connection"`. Long-lived PR (3+ months) suggesting documentation backlogs linger.

*No other PRs met the 24-hour activity window. For a rolling view of contributions, the release cadence (four 1.0.130 builds in one day) indicates the team is currently shipping fast via direct commits rather than the PR queue.*

---

## 5. Hot Discussions

*No Discussions data was provided for this window. This section is omitted.*

---

## 6. Feature Request Trends

Distilled from all Issues and the single PR above:

- **MCP lifecycle & performance:** Lazy-loading MCP servers ([#2901](https://github.com/github/copilot-cli/issues/2901)), managed/force-enabled plugin MCP server admission ([#5834](https://github.com/github/copilot-cli/issues/5834)), and correct Entra authorization-server discovery ([#5806](https://github.com/github/copilot-cli/issues/5806)) — MCP is the single largest cluster of requests.
- **Plugin/skill governance:** Semantic version pinning for marketplace plugins ([#5826](https://github.com/github/copilot-cli/issues/5826)), predictable `disable-model-invocation` semantics ([#4438](https://github.com/github/copilot-cli/issues/4438)), and consistent permission models between MCP tools and MCP-originated skills ([#5830](https://github.com/github/copilot-cli/issues/5830)).
- **Context hygiene:** Deduplication of expanded instruction imports ([#5762](https://github.com/github/copilot-cli/issues/5762)) and better path/permission heuristics (e.g. test tree-node filters misidentified as file paths, [#5828](https://github.com/github/copilot-cli/issues/5828)).
- **Cross-device & remote sessions:** Session device identity in REST APIs ([#5825](https://github.com/github/copilot-cli/issues/5825)) and remote session sharing failures ([#5833](https://github.com/github/copilot-cli/issues/5833)).
- **Input/localization:** Configurable voice transcription language ([#5226](https://github.com/github/copilot-cli/issues/5226)).
- **Transport configurability:** Documented opt-out for WebSocket responses ([#4770](https://github.com/github/copilot-cli/pull/4770)).

---

## 7. Developer Pain Points

1. **Release-to-release regressions are the top frustration.** Multiple issues trace directly to 1.0.128–1.0.130 (strict frontmatter validation, SIGSEGV on Intel macOS, sandbox CA duplication). Users are explicitly pinning older versions (1.0.126) to stay productive.
2. **Permission friction is inconsistent.** Assisted Permissions improved in 1.0.130-2, but users report skills over MCP requiring three approvals where the equivalent direct MCP tool needs one ([#5830](https://github.com/github/copilot-cli/issues/5830)), and false-positive path prompts ([#5828](https://github.com/github/copilot-cli/issues/5828)).
3. **Session state and identity are not fully trusted.** Resumed sessions retaining stale MCP identity ([#5799](https://github.com/github/copilot-cli/issues/5799)) and reasoning-effort resets on BYOK models ([#5829](https://github.com/github/copilot-cli/issues/5829)) erode confidence in resume semantics.
4. **Startup latency scales poorly with configuration.** MCP startup cost grows linearly with server count, with no lazy-load escape hatch yet.
5. **Agentic reliability gaps are silent.** Background sub-agents with zero tools ([#5822](https://github.com/github/copilot-cli/issues/5822)) and delayed async-shell completion wake-ups ([#5823](https://github.com/github/copilot-cli/issues/5823)) produce wrong or delayed results without obvious user-facing errors.
6. **Cross-tool compatibility remains fragile.** Both [#5774](https://github.com/github/copilot-cli/issues/5774) (VS Code frontmatter fields) and [#5762](https://github.com/github/copilot-cli/issues/5762) (Claude Code `@` import layout) show that teams running multiple AI coding tools hit integration seams regularly.

---

*Generated from github.com/github/copilot-cli activity on 2026-12-22. Issue/PR numbers linked above.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-22

## 1. Today's Highlights

A new Rust-based terminal client, `opencode-native`, shipped its first preview release (`cli-rs-v0.1.0-preview.7`), signaling growing investment in a native TUI. Desktop performance and correctness dominated the day's PR queue, with the `Hona` account landing a large batch of `perf(desktop)` and `fix(desktop)` changes. Meanwhile, security- and reliability-focused issues continued to surface, including a Windows shell permission-scanner bypass and a provider-credential leakage report.

---

## 2. Releases

**cli-rs-v0.1.0-preview.7 — opencode-native 0.1.0-preview.7**
- A new terminal client for OpenCode, written in Rust.
- Mirrors the look and feel of the existing `opencode` TUI and reuses the same server (bundled in the download).
- **Preview status:** Only validated on Linux x64. macOS, Windows, and Linux arm64 builds are produced the same way but are not yet confirmed working.
- URL: [anomalyco/opencode releases](https://github.com/anomalyco/opencode/releases)

---

## 3. Hot Issues

1. **[#59387] [zen] Free tier issues — main thread** — 501 comments
   The central catch-all for free-tier problems (usage limits, reset failures, stale desktop versions). The sheer volume makes it the de facto signal for monetization friction. [Link](https://github.com/anomalyco/opencode/issues/59387)

2. **[#37844] core: cached locations multiply MCP subprocesses** — 14 comments
   A V2 managed service retains a full MCP subprocess set per cached Location (~10 process groups observed), a serious resource-leak risk for long-running deployments. [Link](https://github.com/anomalyco/opencode/issues/37844)

3. **[#66771] shell: permission scanner misses nested-shell quote mangling** — 7 comments
   On Windows, a model-generated `cmd /c "rmdir /s /q \"$p\""` can execute as a recursive delete of the drive root. A high-severity safety gap given other destructive-delete reports. [Link](https://github.com/anomalyco/opencode/issues/66771)

4. **[#53465] api: model/config/provider endpoints return resolved credentials** — 8 comments
   `/api/model`, `/api/config`, and `/api/provider/{id}` leak literal secrets even when configured as `{env:VAR}`. A clear security concern. [Link](https://github.com/anomalyco/opencode/issues/53465)

5. **[#48468] Windows: PowerShell `Remove-Item` wiped git repo** — 4 comments
   An agent permanently deleted a working tree and `.git/objects` during a "clean junk files" task. Amplifies the case for sandboxing destructive shell operations. [Link](https://github.com/anomalyco/opencode/issues/48468)

6. **[#50761] provider: route-dependent context limits cause unparseable HTTP 400** — 9 comments
   `opencode-go/deepseek-v4.1-flash` fails intermittently in long sessions because two upstreams behind the Go gateway enforce different context limits. [Link](https://github.com/anomalyco/opencode/issues/50761)

7. **[#62711] server: ModelUnavailable on resumed Ollama session at startup** — 9 comments
   Reproduced startup failure when resuming an Ollama-backed session, likely to affect self-hosted users heavily. [Link](https://github.com/anomalyco/opencode/issues/62711)

8. **[#74864] desktop: HTTPS links with encoded newlines mistaken for local paths** — 3 comments
   Clicking a valid HTTPS link containing `%0A` triggers "Can't open files outside this session's folder." Breaks normal agent-generated links (e.g., GitHub prefilled issue URLs). [Link](https://github.com/anomalyco/opencode/issues/74864)

9. **[#74760] web (iOS PWA): splash panic on cold start** — 5 comments
   Standalone iOS web app panics during splash with a `Slot<Splash>` unreachable-code error, three times in 20 minutes on a single device. [Link](https://github.com/anomalyco/opencode/issues/74760)

10. **[#74834] image-count recovery misses `media_count_exceeded`** — 2 comments
    The image-drop/retry recovery from #68824 never fires for some providers, leaving sessions permanently stuck on a 400 even after a text-only follow-up. [Link](https://github.com/anomalyco/opencode/issues/74834)

---

## 4. Key PR Progress

1. **[#74918] fix(core): drop source provider options when a canonical alias switches package** (OPEN) — Closes #74914; stops overlayProvider from copying connection settings into unrelated requests. [Link](https://github.com/anomalyco/opencode/pull/74918)

2. **[#74916] fix(core): keep inherited Cloudflare and GitLab settings out of proxy requests** (OPEN) — Parallel fix from `rekram1-node` preventing Cloudflare/GitLab IDs from leaking into OpenAI-compatible request bodies. [Link](https://github.com/anomalyco/opencode/pull/74916)

3. **[#73196] fix(ai): merge consecutive user messages in OpenAI Chat** (CLOSED) — Closes #73194; prevents adjacent `user` roles from OpenAI Chat lowering when an empty assistant turn intervenes. [Link](https://github.com/anomalyco/opencode/pull/73196)

4. **[#74928] feat(desktop): remove media composer pill** (CLOSED) — Removes the media pill above the composer; keeps `/media` and the panel. A UI simplification from `thdxr`. [Link](https://github.com/anomalyco/opencode/pull/74928)

5. **[#74927] fix(desktop): use associated `ManageHost::pickers_ref` to fix wasm32 E0521** (CLOSED) — Unblocks the `build-web` pipeline after #74890. [Link](https://github.com/anomalyco/opencode/pull/74927)

6. **[#74922] fix(desktop): raise browser history write timeout and flush on quit** (CLOSED) — Raises `WAIT_WRITE_TIMEOUT` 50 ms → 350 ms to survive WAL checkpoint contention; preserves recent visits. [Link](https://github.com/anomalyco/opencode/pull/74922)

7. **[#74921] perf(desktop): overlap update-restart storage flush with window teardown** (CLOSED) — Removes the blocking flush and duplicate handoff write from the restart-to-update path. [Link](https://github.com/anomalyco/opencode/pull/74921)

8. **[#74919] perf(desktop): decode reply-image thumbnails lazily** (CLOSED) — Defers image decode to first render at actual tile target and device scale, improving native fixture scenes. [Link](https://github.com/anomalyco/opencode/pull/74919)

9. **[#74911] fix(desktop): use SipHash maps for 21 remaining untrusted wire-keyed tables** (CLOSED) — Switches `HashMap`/`HashSet` on wire- and comment-keyed tables to SipHash across 17 files, hardening against collision attacks. [Link](https://github.com/anomalyco/opencode/pull/74911)

10. **[#67111] feat(core): make machine links recoverable and relays opt-in** (OPEN) — Hardens the experimental machine protocol: peer control requests now time out as unknown, relays are opt-in. [Link](https://github.com/anomalyco/opencode/pull/67111)

---

## 5. Hot Discussions

No GitHub Discussions data was provided (issues and PRs only). This section is omitted.

---

## 6. Feature Request Trends

- **Desktop UX customization:** cursor style/blinking/color settings for text fields ([#74868](https://github.com/anomalyco/opencode/issues/74868)); page grouping for the left-side task list ([#69358](https://github.com/anomalyco/opencode/issues/69358)).
- **Embedded-runtime configuration authority:** content-only config for child-process runtimes ([#45492](https://github.com/anomalyco/opencode/issues/45492)).
- **Linux desktop integration:** PRIMARY-selection (middle-click) paste support in the TUI ([#43176](https://github.com/anomalyco/opencode/issues/43176)).
- **Safety hardening on shell execution:** recurring requests implicitly amplified by destructive-delete reports ([#66771](https://github.com/anomalyco/opencode/issues/66771), [#48468](https://github.com/anomalyco/opencode/issues/48468)).

---

## 7. Developer Pain Points

- **Destructive shell execution / permission scanner gaps.** Multiple reports of irreversible deletions on Windows, plus a nested-quote bypass that could `rmdir /s /q` a drive root. ([#66771](https://github.com/anomalyco/opencode/issues/66771), [#48468](https://github.com/anomalyco/opencode/issues/48468))
- **Credential leakage through API endpoints and provider aliases.** `/api/*` returning resolved secrets, plus aliases inheriting connection settings (Cloudflare/GitLab/Bedrock region) into unrelated request bodies. ([#53465](https://github.com/anomalyco/opencode/issues/53465), [#74914](https://github.com/anomalyco/opencode/issues/74914), [#74895](https://github.com/anomalyco/opencode/issues/74895))
- **Cascading resource leaks at the core level.** MCP subprocess multiplication per cached Location; unbounded growth risk for always-on V2 services. ([#37844](https://github.com/anomalyco/opencode/issues/37844))
- **Silent provider misconfiguration.** Config schema mismatch between `provider`/`providers` causes fallback to stale built-in models with misleading `ECONNREFUSED`/missing-baseURL errors. ([#74792](https://github.com/anomalyco/opencode/issues/74792))
- **Non-actionable error messages.** Web search failures ([#70496](https://github.com/anomalyco/opencode/issues/70496)) and image-limit errors ([#74834](https://github.com/anomalyco/opencode/issues/74834)) give no path to recovery, leaving sessions stuck.
- **Monetization friction on the free tier.** One thread with 501 comments signals broad, unresolved friction around free-usage messaging and reset behavior. ([#59387](https://github.com/anomalyco/opencode/issues/59387))
- **TUI/Desktop state inconsistencies.** Subagents shown complete while running ([#72277](https://github.com/anomalyco/opencode/issues/72277)), `--session` not restoring history ([#74679](https://github.com/anomalyco/opencode/issues/74679)), static status indicators after upgrade ([#74902](https://github.com/anomalyco/opencode/issues/74902)).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-22

## 1. Today's Highlights

Pi v1.11.0 shipped with a notable extensibility win: **decision and image models are now first-class citizens in `models.json`** via `"type": "classifier"` / `"type": "image"`, plus global overrides through `classifierModelOverrides` and `imageModelOverrides`. Meanwhile, issue traffic is dominated by **Pi Roam** polish (macOS/WebKit quirks, proxy support, scoped MCP access) and a cluster of correctness bugs around **compaction loops, provider defaults, and model metadata resolution**. The long-running XDG Base Directory bug (#2870, 76 👍) finally closed, resolving one of the most-upvoted Linux hygiene complaints.

---

## 2. Releases

### v1.11.0
- **Decision and image models in `models.json`** — declare models with `"type": "classifier"` or `"type": "image"` on any provider; override built-ins with `classifierModelOverrides` and `imageModelOverrides`.
  - Docs: *Declare decision and image models* — https://github.com/earendil-works/pi
  - Companion context: #13109 requested adding `microsoft-decision-1-1` as a `github-copilot` classifier model, showing demand for first-class decision-model support (closed/untriaged).

---

## 3. Hot Issues

1. **[CLOSED] #2870 — Follow XDG Base Directory** (76 👍, 31 comments)
   The most-upvoted issue in this window. Pi was cluttering `$HOME` on Linux instead of honoring `$XDG_CONFIG_HOME`/`$XDG_STATE_HOME`. Closed — a meaningful win for Linux packaging and dotfile hygiene.
   https://github.com/earendil-works/pi/issues/2870

2. **[OPEN] #8810 — Extension-registered providers ignored for `defaultProvider`/`defaultModel`** (19 comments)
   Fresh sessions intermittently fall back to a *different* provider's default when the provider is registered via `pi.registerProvider()`. Flaky, configuration-dependent behavior that undermines the extension model.
   https://github.com/earendil-works/pi/issues/8810

3. **[OPEN] #12483 — `[prio:p0]` Failed auto-compaction resumes work and retries indefinitely** (7 comments)
   An endless loop of failed compactions, each hitting the 128k output cap, each triggering another compaction. P0 severity: this can burn tokens indefinitely and requires manual intervention.
   https://github.com/earendil-works/pi/issues/12483

4. **[OPEN] #9566 — Context size defaults to 128k despite real size being available** (11 comments, 4 👍)
   When a `models.json` entry's `id` matches an already-exposed model, Pi uses the default 128k context alongside incorrect `cost`, `input`, and `maxTokens`. Metadata precision bug with downstream cost/correctness impact.
   https://github.com/earendil-works/pi/issues/9566

5. **[OPEN] #11071 — Preserve structured provider failure metadata through `AssistantMessage`** (12 comments)
   Requests a shared typed contract for HTTP status, provider error code, and explicit retryability. Driven by Cherry Studio Mobile's need to distinguish retryable vs. terminal failures.
   https://github.com/earendil-works/pi/issues/11071

6. **[CLOSED] #10949 — `openai-responses` drops legacy `response.reasoning.delta`** (7 comments)
   Reasoning content from OpenAI-compatible Responses endpoints (e.g., Vercel AI Gateway with `kimi-k3`) was silently dropped, so no `thinking_delta` streamed. Closed.
   https://github.com/earendil-works/pi/issues/10949

7. **[OPEN] #10901 — MCP "Lock file is already being held" on `/reload` across many sessions** (4 comments, `mcp`)
   Concurrent `/reload` across sessions causes random MCP servers to fail with lock contention; `/mcp` in the individual session recovers. Points at a shared-resource locking design issue.
   https://github.com/earendil-works/pi/issues/10901

8. **[CLOSED] #13448 — `install.sh` falsely detects glibc Linux as musl when `musl-tools` is installed** (2 comments)
   Installation-blocking bug: users with `musl-tools` present get told "Linux with musl has no Node build" and lose the pi-roam install option. Closed.
   https://github.com/earendil-works/pi/issues/13448

9. **[CLOSED] #13468 — Managed install migration makes running 1.9.1 sessions crash on `/settings`** (1 comment)
   Post-migration from npm-global 1.9.1 → 1.10.0, already-open sessions crash with `ENOENT ... theme/dark.json`. A classic in-place-upgrade hazard worth watching for future migrations.
   https://github.com/earendil-works/pi/issues/13468

10. **[OPEN] #12827 — Startup compiles the whole 4.9 MB bundle in one 161 ms block before argv is parsed** (3 comments)
    `pi --version` pays the full bundle compile/eval cost before argv is read (`enableCompileCache()` → `require()`). A clean, measurable startup-latency target.
    https://github.com/earendil-works/pi/issues/12827

*Also worth noting:* #3931 (OpenRouter missing latest models, closed), #3129 (`/export` to Markdown, closed, 6 👍), #13321 (Pi Roam SSH host `AGENTS.md`/`mcp.json` load failure), #13466 / #13467 / #13461 (macOS PDF preview blank, Vietnamese IME broken, transcript scroll regressions), #13431 (RPC `get_mcp_status` request).

---

## 4. Key PR Progress

1. **#13462 [CLOSED] feat(evals): web-search scenarios over Radius in the code mode lab**
   Adds eval scenarios measuring how models use Radius's `tools_webSearch_run` (which returns ~280-char excerpts and tells the model to `curl` pages) versus an alternative contract. Eval infrastructure, not user-facing.
   https://github.com/earendil-works/pi/pull/13462

2. **#13457 [OPEN] Manage pi-env by the host app: the Mac app runs This device's agent as itself**
   Fixes macOS privacy prompts that say "pi-env" with no explanation, by having Pi Roam host the agent so privacy grants (Full Disk Access, etc.) attribute correctly.
   https://github.com/earendil-works/pi/pull/13457

3. **#12814 [OPEN] [inprogress] fix(codemode): preserve sibling properties beside combinators/`$ref` and fall back to `$ref` description**
   Two Draft 2020-12 rendering bugs in `packages/codemode/src/declarations.ts` silently hide fields and instructions from models, causing invalid first-try tool calls. High leverage for MCP tool reliability.
   https://github.com/earendil-works/pi/pull/12814

4. **#13444 [OPEN] feat(pi-roam): connect MCP clients with scoped, revocable workspace access**
   Adds the reverse direction to Pi Roam's outbound MCP: a built-in Streamable HTTP server named `pi-roam` (off by default) lets external clients read/edit a Roam document without browser sign-in, with scoped, revocable access.
   https://github.com/earendil-works/pi/pull/13444

5. **#13441 [CLOSED] Fix sqlite fork after compaction**
   Fixes a persistence bug where compaction left the session store forked.
   https://github.com/earendil-works/pi/pull/13441

6. **#13439 [CLOSED] feat: add assistant-answer navigation with Ctrl+ArrowUp/Down**
   `Ctrl+ArrowUp/Down` jumps between completed assistant answers in the fullscreen transcript; existing prompt-boundary navigation stays on `Ctrl+Shift+ArrowUp/Down`.
   https://github.com/earendil-works/pi/pull/13439

7. **#13430 [OPEN] feat(pi-roam): a narrow composer shows the context as its bar alone**
   In composers ≤40rem (phones, narrow panes), hides the token count and window size, leaving only the context meter — continuing the narrow-footer cleanup from f93df87b9.
   https://github.com/earendil-works/pi/pull/13430

---

## 5. Hot Discussions

### Ideas
- **#13453 — Where can we submit Cubicle as a Pi Roam machine provider?** — Third-party machine providers (Cubicle connects a workspace to a Linux box over SSH and maps Pi Roam port forwards) want a discovery/listing path.
  https://github.com/earendil-works/pi/discussions/13453

### Show and tell
- **#13025 — Pi 1.6.1 across 128 GB & 256 GB local tiers (Strix Halo vs Mac Studio M5 Ultra)** — 66 graded multi-file tasks with hidden acceptance tests, fixed seed 42; **99.8–99.9% prefix reuse**, with results per hardware/model tier (e.g., Inkling 2 Mini 7/8 on Strix Halo).
  https://github.com/earendil-works/pi/discussions/13025
- **#13429 — Built on Pi: a harness that makes your coding agent prove it ran the tests** — Turns "done" from wording into a machine verdict: exit codes, approval gates, independent review agents; one `npx` command to install.
  https://github.com/earendil-works/pi/discussions/13429
- **#13435 — Built on Pi: `opendive-mcp` — native Swift macOS background computer-use extension** — Persistent Swift daemon (`ScreenCaptureKit` + `AXUIElement` + `CGEvent`) with zero focus steal and a privacy shield; built as a native Pi extension rather than a stdio MCP wrapper.
  https://github.com/earendil-works/pi/discussions/13435

---

## 6. Feature Request Trends

1. **Pi Roam as a first-class client/agent surface** — Self-hosted HTTPS connections (#13445), proxy env var support matching Pi CLI (#13469), scoped/revocable MCP access (#13444), an MCP status RPC (#13431), and macOS/webview polish (#13466, #13467, #13461, #13449). Roam is clearly the fastest-moving surface.
2. **First-class model metadata & types** — Classifier/image model types (v1.11.0, #13109), correct context/cost/maxTokens resolution when `models.json` shadows known models (#9566), and fresh OpenRouter model availability (#3931).
3. **Structured error/diagnostics contracts** — Typed provider failure metadata (#11071) and explicit retryability, driven by downstream app integrations.
4. **Export & transcript UX** — Markdown export alongside HTML (#3129), answer-to-answer navigation (#13439), and keeping pinned `!`/`!!` output out of the conversation viewport (#11905, #3657).
5. **Platform hygiene & performance** — XDG compliance (#2870), startup latency (#12827), and correct platform detection in installers (#13448).

---

## 7. Developer Pain Points

- **Compaction is fragile and expensive.** #12483's P0 infinite retry loop and #11207 (compaction summarizer inheriting session thinking level, hitting output caps) show compaction as the highest-risk subsystem.
- **Configuration is silently unreliable.** Extension-registered providers intermittently ignored (#8810), `models.json` shadowing producing wrong defaults (#9566), and stale state after in-place upgrades (#13468) erode trust in deterministic startup.
- **Concurrency and shared-resource locking.** MCP lock-file contention on concurrent `/reload` (#10901) and durability/idempotency asks in pi-env (#10624) point to a recurring multi-session coordination theme.
- **Streaming/response normalization gaps.** Legacy `response.reasoning.delta` dropped (#10949) and SQLite fork after compaction (#13441) both fall into "protocol edge cases that silently break behavior."
- **Install and platform detection.** glibc-vs-musl misdetection (#13448) and macOS WebKit version gates (#13449) block users before they reach the product.
- **Pi Roam input/preview gaps.** Vietnamese IME failure (#13467), blank PDF previews (#13466), and a sign-in dead-end in iOS Home Screen mode (#13454) reflect a surface still maturing across platforms.

*Digest compiled from github.com/earendil-works/pi activity for 2026-12-22.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-22

## 1. Today's Highlights

CI stability continues to dominate community activity, with multiple high-comment threads tracking intermittent failures in the Managed Agent gate, E2E tests, and Qwen Code CI pipelines. On the feature side, momentum is building around the Managed Agent Server's concurrency and storage architecture, with proposals for per-Turn lock load testing and OSS-backed object storage. Meanwhile, a wave of P1 bugs landed around session recording on Windows and post-compaction `max_tokens` clamping, signaling active hardening of core session management.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — *Main CI failed: Qwen Code CI (160 comments)*. The highest-traffic thread of the day, though marked provisional and now closed. The sheer comment volume reflects how noisy CI failure reports have become.

2. **[#17734](https://github.com/QwenLM/qwen-code/issues/17734)** — *Managed Agent loop verification failure (83 comments)*. A long-running CI failure spanning over a month; its closure suggests the managed loop kernel is finally stabilizing.

3. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — *E2E Tests failure (71 comments)*. Another closed CI thread; the recurring "no test identified" pattern points to gaps in failure attribution tooling.

4. **[#21246](https://github.com/QwenLM/qwen-code/issues/21246)** — *Managed Agent gate: concurrent 409 retries (47 comments, OPEN)*. A concurrency bug in `ManagedExtensionTransportTest` around epoch confirmation — directly relevant to the lock-contention concerns raised in #20962.

5. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962)** — *Load-test per-Turn Session locks (34 comments)*. A measurement-first proposal to narrow root and tenant locks in the Managed Agent Server. Strong signal that concurrency scaling is a top architectural priority.

6. **[#16514](https://github.com/QwenLM/qwen-code/issues/16514)** — *Isolate external PR CI with disposable runners (18 comments, P1)*. Security-driven: contributor-controlled CI scripts on self-hosted runners risk credential exposure. A must-fix for any project accepting external contributions.

7. **[#15056](https://github.com/QwenLM/qwen-code/issues/15056)** — *Local `/autofix-pr` command (7 comments, P2)*. Would let a running session watch a PR and auto-fix CI failures, review feedback, and conflicts. A natural extension of the existing autofix loop.

8. **[#21829](https://github.com/QwenLM/qwen-code/issues/21829)** — *Post-compaction `max_tokens = 1` bug (3 comments, P2)*. A subtle but severe bug: when compaction token count floors at zero, the next request gets clamped to near-nothing, truncating replies. Directly addressed by PR #21830.

9. **[#21828](https://github.com/QwenLM/qwen-code/issues/21828)** — *Windows no-follow identity guard always fails (3 comments, P1)*. `stat` vs `fstat` device mismatch (dev=0 vs volume serial) silently kills session recording and auto-memory on Windows.

10. **[#21825](https://github.com/QwenLM/qwen-code/issues/21825)** — *Deleted cron job prompt re-delivered (3 comments, P1)*. After notification-queue overflow, cancelled session cron prompts keep firing as user turns — 12+ deliveries observed over 20 minutes.

## 4. Key PR Progress

1. **[#21830](https://github.com/QwenLM/qwen-code/pull/21830)** — *fix(core): size post-compaction output limit from compacted history*. Directly fixes the `max_tokens = 1` bug in #21829 by always sizing the first post-compaction request from the compacted request rather than a stale pre-compaction estimate.

2. **[#21800](https://github.com/QwenLM/qwen-code/pull/21800)** — *perf(managed-agent): OSS object storage for projected message bodies and session GC*. Phase 1C of the large-payload foundation — extends oversized message projection and session garbage collection to external object storage.

3. **[#21773](https://github.com/QwenLM/qwen-code/pull/21773)** — *feat(acp): deliver MCP Events in ACP sessions*. Brings MCP-pushed events (event-initiated turns) from the interactive TUI to the daemon, Web Shell, and IDE clients, behind an experimental flag.

4. **[#21712](https://github.com/QwenLM/qwen-code/pull/21712)** — *feat(daemon): export resumable session history as ZIP*. Part 2/4 of the session history stack; lets clients download a versioned ZIP for an idle active session with SDK preview support.

5. **[#21372](https://github.com/QwenLM/qwen-code/pull/21372)** — *feat(autofix-ci): generic branch CI guard and automated Draft fix PR workflow*. A repository-agnostic CI watcher across CLI, core, daemon, SDK, and Web Shell — opt-in per repo to monitor branch CI and auto-draft fixes.

6. **[#21783](https://github.com/QwenLM/qwen-code/pull/21783)** — *perf(serve,sdk,web-shell): stable persisted session-list overlay + client fetch dedupe*. Improves session listing consistency and reduces redundant fetches in the Web Shell.

7. **[#21782](https://github.com/QwenLM/qwen-code/pull/21782)** — *perf(core): cache sidecar-backed usage transcripts + active-month ledger checkpoints*. Targets usage-dashboard latency after the 10-minute window.

8. **[#21778](https://github.com/QwenLM/qwen-code/pull/21778)** — *refactor(serve): stop importing serve command module from daemon*. Decouples the daemon from the `qwen serve` command module, removing a brittle fast-path dependency.

9. **[#21814](https://github.com/QwenLM/qwen-code/pull/21814)** — *fix(desktop): fail closed on broken release matrix*. Replaces a directory-existence heuristic with strict tool-declaration validation during desktop packaging.

10. **[#21835](https://github.com/QwenLM/qwen-code/pull/21835)** — *chore(release): make release-managed-runtime workflow manual-only*. Removes the automatic published-release trigger, making the runtime release strictly a manual backfill/verification path.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Managed Agent Server scaling**: Multiple issues (#20962, #21793, #18544) converge on per-Turn lock contention, multi-tenant workspace isolation, and shared external storage/worker provisioning. This is the dominant architectural theme.
- **Session history & export**: PR #21712 plus issues #21780 and #18544 push toward persisted, read-only, workspace-scoped session access and downloadable history bundles.
- **Autofix/CI automation**: #15056 (`/autofix-pr`) and PR #21372 (branch CI guard) reflect strong appetite for self-healing PR workflows.
- **Provider presets**: #20448 requests a Tier 1 preset for iFLYTEK SparkMaaS, continuing the pattern of community-driven third-party provider integrations.
- **Mobile/platform reach**: #11704 proposes an official Android companion client over ACP, and #20448/#11704 both extend platform coverage.
- **Security hooks**: #15760 proposes plan-execution delta detection as a hook, motivated by reasoning/tool-call divergence reports.

## 7. Developer Pain Points

- **CI noise and attribution gaps**: The top four issues by comment count are all CI failure reports, many marked "no test identified." The provisional-report pattern (head advanced before the report finished) suggests flakiness and slow attribution are eroding signal quality.
- **Windows-specific breakage**: #21828 (session recording disabled ~2s in) and #21821 (assistant fabricating findings after 404 reads) highlight that Windows file-identity semantics remain under-tested.
- **Session/cron lifecycle bugs**: #21825 shows cancelled cron jobs continuing to deliver prompts after queue overflow — a state-cleanup gap in session management.
- **Token-management edge cases**: #21829 and #21805 (chunked compaction when history exceeds the compaction model's window) reveal that compaction logic breaks down at boundary conditions.
- **Lock contention under concurrency**: #20962 and #21246 point to row-lock and connection-pool waits as the first saturation point in high-concurrency Managed Agent deployments.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*