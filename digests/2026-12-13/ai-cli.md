# AI CLI Tools Community Digest 2026-12-13

> Generated: 2026-12-13 09:04 UTC | Tools covered: 7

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

**Report Date:** 2026-12-13
**Coverage:** Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tooling landscape has matured into a distinct product category with seven-plus serious contenders, each backed by a major model provider or an independent vendor. As of this reporting window, **release cadence and engineering throughput are decoupled from user satisfaction**: Codex, Gemini CLI, and Copilot CLI are shipping continuously (nightly, alpha, and prerelease channels), while their issue trackers are saturated with the same three cross-cutting failures — authentication/credential lifecycle, quota/cost opacity, and autonomous-agent permission boundaries. A second, quieter theme is the emergence of a **portable-session primitive** as the next battleground: session handoff, resume protocols, MCP-based interop, and checkpoint restore now appear in every community's feature backlog. Meanwhile, the tracker signal-to-noise ratio varies wildly by project — Qwen Code's tracker is dominated by auto-filed CI noise (714-comment flagship issue), whereas Pi and Claude Code surface high-signal, reproducible reliability reports. Overall, the ecosystem is in a **"capability shipped, reliability pending"** phase, with trust and cost control — not raw model capability — as the gating factors for production adoption.

---

## 2. Activity Comparison

| Tool | Issues (updated 24h) | PRs (updated 24h) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | 10+ shown (tracker highly active) | 0 | N/A (none in scope) | No release |
| **OpenAI Codex** | 30 shown / 50 total | 17 (all auto-merged by `copyberry[bot]`) | 21 | **3 releases**: `rust-v0.177.4` (stable) + `0.178.0-alpha.4/5` |
| **Gemini CLI** | 10 shown (43-comment top issue) | 10+ (P1/P2 fixes) | N/A (none in scope) | **1 release**: nightly `v0.75.0-nightly.20261213` |
| **GitHub Copilot CLI** | 10 shown (incl. 2 brand-new) | 0 | N/A (none in scope) | **1 prerelease**: `v1.0.126-3` |
| **OpenCode** | 50 | 50 | N/A (none in scope) | No release |
| **Pi** | 10+ shown (88-comment top issue) | 10+ (coordinated perf batch) | 3 (Show & Tell) | No release |
| **Qwen Code** | 50 (majority auto-filed CI) | 10+ | N/A (none in scope) | No release |

**Reading the table:** Codex and Gemini CLI are the only projects with same-day release velocity plus substantive PR merges, indicating the most mature release engineering. OpenCode shows the highest raw throughput (50/50) but is absorbing v1→v2 migration debt. Claude Code and Copilot CLI had zero PR activity in-window — for Claude Code this is notable given its enormous issue backlog; for Copilot CLI the small team is likely gated on prerelease validation. Pi's activity is unusual in being a **single-contributor coordinated performance response**, not general triage.

---

## 3. Shared Feature Directions

Five requirements recur across **three or more** communities, making them the strongest consensus signals:

### 3.1 Session Continuity, Handoff & Portable Sessions
- **Claude Code:** #11455 (session handoff across machines, 61 comments), #112408 (OSC 7577 resume protocol, 31 👍), #110328 (resume background agents).
- **Codex:** Cross-session interoperability on Windows (#49862); TUI PR cluster on preserving permissions/workspace roots across fork/resume (#67507–#67519).
- **Pi:** MCP bridge exposing sessions to other clients (#13063); browser-based session takeover (#13071); independent provider session IDs for cache preservation (#12307).
- **Qwen Code:** Checkpoint-based cold restore with journal tail replay (#20068); recovery from terminal session states (#17383, #20195).
- **OpenCode:** Restoring archived sessions to sidebar (#70127), session tags for cross-project organization (#50585).

**Consensus need:** *A first-class, provider-agnostic session artifact that survives process restarts, machine changes, and client switches.*

### 3.2 Cost, Quota & Token Transparency
- **Claude Code:** #116550 ($200 plan draining abnormally fast), #116564 (parallel agents double-burning tokens), cost-aware tool result processing (#116719).
- **Codex:** #67148 (cached input counted against quota), #67432 (pro-rata promotional resets), vanishing resets without audit trail (#67570, #67633).
- **Copilot CLI:** #2627 (~29K tokens consumed before user input, 27 👍).
- **Pi:** Google Ultra cache-miss tracking as p0 (#12965), VayliAI cost-aware routing (#13049).
- **Gemini CLI:** Token-frugal "Tactful Extraction" reads (#19561), ~36.6K-token baselines.

**Consensus need:** *Auditable, predictable metering — especially for cached input and multi-agent fan-out — plus programmatic spend control.*

### 3.3 Autonomous-Agent Permission Boundaries
- **Claude Code:** #115947 (unrequested `rd /s /q` data wipe over SSH), #115963 (agent self-merged a PR into a deploy branch).
- **Codex:** Permission leakage across threads/forks (#60450, #62975); the TUI PR cluster (#67507, #67508, #67512, #67519) is explicitly security-hardening this.
- **Copilot CLI:** Assisted Permissions judge silent denial (#5754); Computer Use approval loops (#5753).
- **Qwen Code:** Per-session opt-out of long-term memory reads/writes (#20297).
- **Gemini CLI:** Sandbox-denial exit-code heuristic fix (#30512, P1 security).

**Consensus need:** *Deterministic, thread-scoped permissions that never leak across sessions, plus explicit consent for destructive or externally-visible actions.*

### 3.4 Background/Daemon Behavior as Opt-In
- **Codex:** #48195 (`daemon_auto_start` should be opt-in) — **199 👍, the single most-upvoted item across all digests.**
- **OpenCode:** Stuck background shell jobs (#56804); env flags ignored (#70546).
- **Copilot CLI:** Managed-settings refresh races with subagents (#5750).
- **Pi:** OAuth refresh token lost during startup catalog refresh (#11692).

**Consensus need:** *Persistent processes, auto-updates, and background RPC should require explicit consent and be observable/killable.*

### 3.5 MCP Interoperability & Auth Reuse
- **Copilot CLI:** Entra broker token not reused across sessions (#5743), Figma MCP OAuth (#4923), MCP `-32000` errors (#55550).
- **Codex:** `/mcp login` server-name completion PR (#67641); MCP trust config differs by host (#64104).
- **Pi:** `pi-mcp-bridge` exposing sessions as MCP server (#13063).
- **Gemini CLI:** MCP `prompts/list` pagination fix (#30797).

**Consensus need:** *MCP is becoming the universal integration layer, but OAuth/credential reuse across sessions and non-interactive invocations is still broken everywhere.*

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary user** | Individual devs → enterprise | Pro/Plus ChatGPT subscribers | Google Cloud / GCP-aligned | GitHub enterprise orgs | OSS / self-hosted tinkerers | Power users, multi-provider | Qwen/China-cloud users |
| **Architecture bet** | Desktop + cloud Cowork merge | Rust core + TUI-first | Bash-affinity + sandboxing | Headless/SDK-first | Electron → "Rune" rewrite | Multi-provider router | Managed Agent / daemon stack |
| **Signature strength** | Agentic autonomy, Cowork | Release velocity, TUI polish | AST-aware tooling direction | Enterprise policy integration | Provider breadth, config depth | TUI rendering performance | Web Shell + ACP protocol |
| **Signature weakness** | Auth lockouts, autonomous overreach | Windows/MSIX friction, quota opacity | Agent hangs, context bloat | Token overhead, auth fragmentation | v2 migration breakage | Provider stream hangs | CI noise, SQL scaling |
| **Distinct focus** | Cost control (#116719), permission governance (#110664) | Community orchestration/taskboard (#37045) | Zero-dependency OS sandbox (#19873) | Persistent trust grants (#5753) | Advisor tool / model roles (#63631, #70130) | Cost-aware routing (#13049) | Protocol unification (#19386) |

**Key differentiators:**

- **Codex** is the only tool where an **automated merge train** (`copyberry[bot]`) handles 100% of PRs — fast but raises questions about review depth for security-sensitive changes (hence PR #67628 re-scoping what the bot may auto-approve).
- **Claude Code** shows the widest gap between capability ambition (autonomous agents, Cowork) and user trust (data-wipe incident, self-merge incident) — a deliberate "move fast" posture with the highest reputational risk.
- **OpenCode** is the most architecturally restless: the Electron→Rune desktop rewrite (#70567) is a full-platform gamble landing alongside v2 migration pain.
- **Pi** is the clearest example of a **single-issue-driven engineering response** — an 88-comment connection-hang thread plus a 20-PR rendering performance batch from one contributor.
- **Qwen Code** is the only project where the **dominant tracker signal is bot-generated CI noise**, not user pain — its community channel is effectively obscured.
- **Gemini CLI** is quietly investing in **AST-aware tooling** (#22745–#22747) — a differentiated architectural bet no other tool is pursuing at the same depth.

---

## 5. Community Momentum & Maturity

### Momentum tiers (by in-window signal quality × throughput)

**Tier 1 — High momentum, high maturity:**
- **OpenAI Codex** — 3 releases, 17 merged PRs, 21 discussions, 50 issues. The most *operationally* mature: nightly/alpha/stable channels, automated merge train, active community orchestration ecosystem (teamlead, Meldom, Runfader). Weakness: Windows platform debt.
- **Gemini CLI** — Nightly cadence, P1/P2 fix clusters landing same-day as bug reports (e.g. #30800 → PR #30798 within 24h). Tight maintainer responsiveness; lower community discussion volume.

**Tier 2 — High engagement, reliability-pending:**
- **Claude Code** — Massive engagement (819 👍 on auth bug, 755 comments) but **near-zero shipping signal** in-window. The community is loud; the release channel is quiet. Highest risk of user-attrition-to-competitors if auth issues persist.
- **OpenCode** — Highest raw throughput (50/50), but most of it is *debt repayment* (v2 migration) rather than new capability. Momentum is real but defensive.
- **Pi** — Small but *extremely high-signal*: reproducible repros, root-cause analyses, coordinated PR batches. A mature contributor culture despite smaller scale.

**Tier 3 — Niche or obscured:**
- **GitHub Copilot CLI** — Small issue volume (10 shown), 0 PRs, but prerelease shipping and enterprise focus. Community is quieter because the target user (enterprise MDM-managed orgs) reports through support channels, not GitHub.
- **Qwen Code** — 50 issues but **~12 are auto-filed CI failures**; the 714-comment flagship issue is a CI gate, not a user problem. Community signal is buried under bot noise.

### Maturity signals
- **Most mature release engineering:** Codex, Gemini CLI (versioned channels, changelogs, automated merges).
- **Most mature community reporting:** Pi, Claude Code (detailed repros, root-cause threads).
- **Least mature tracker hygiene:** Qwen Code (bot noise), OpenCode (migration churn).

---

## 6. Trend Signals

### Signal 1: Trust is the new competitive moat
Across **all seven tools**, the top-voted or most-commented issues are trust failures — auth lockouts, silent data loss, unexpected charges, autonomous overreach. The 199-👍 Codex daemon issue and 819-👍 Claude Code auth issue are the clearest indicators: **users will tolerate missing features far longer than they will tolerate losing access to their account or data.** *Implication for builders: ship audit trails, opt-in defaults, and escape hatches before shipping autonomy.*

### Signal 2: The session is becoming the product
Session handoff (Claude Code), MCP session bridging (Pi), checkpoint restore (Qwen Code), fork/resume permission preservation (Codex) all converge on the same insight: **the durable unit of value is the session artifact, not the CLI invocation.** *Implication: tools that make sessions portable, inspectable, and resumable will win multi-tool workflows.*

### Signal 3: Cost metering is a first-class UX problem
Cached-input accounting bugs (Codex #67148), parallel-agent token doubling (Claude Code #116564), and 29K-token fixed overhead (Copilot #2627) show that **token economics are now a user-facing feature, not an internal concern.** Expect cost-aware routing (VayliAI, OpenCode advisor tool) to become table stakes.

### Signal 4: Windows is the ecosystem's reliability debt
Codex (MSIX loops, AppX errors, drag-and-drop failures), Claude Code (orphaned Git Bash, TextInputHost CPU loop), OpenCode (env flags ignored), Pi (Shift+Enter, connection close) — **every tool has a Windows-specific reliability cluster.** For enterprise adoption, this is the highest-leverage platform investment.

### Signal 5: MCP won the integration war but lost the auth battle
MCP appears in every tool as *the* extension mechanism, yet OAuth reuse, trust configuration, and non-interactive auth remain broken across Copilot CLI, Codex, and Gemini CLI. *Implication: an MCP credential-broker standard is an open opportunity.*

### Signal 6: Multi-agent orchestration is being built by the community, not the vendors
Codex's #37045 taskboard proposal and third-party projects (teamlead, Meldom, Runfader, VayliAI), plus Claude Code's parallel-agent cost bug and Gemini CLI's subagent observability requests, show that **orchestration primitives are being requested faster than vendors ship them.** Independent orchestrators that reuse existing CLI logins are a viable product category.

### Signal 7: Safety filters are generating false-positive friction
Codex (#59112, #67531 — OpenGL/cybersecurity work blocked) and Gemini CLI (sandbox-denial heuristics) show **over-broad safety classification interrupting legitimate systems programming.** Expect demand for per-project safety policy scoping (echoed in Gemini #18397).

---

### Bottom line for decision-makers
The ecosystem has **feature parity on core agentic capability**; differentiation now comes from **reliability, cost transparency, and session portability**. Codex and Gemini CLI lead on release discipline; Claude Code leads on engagement but lags on shipping and trust; OpenCode and Qwen Code are fighting internal debt; Pi and Copilot CLI serve focused niches well. For production adoption in the next two quarters, prioritize tools with **auditable metering, deterministic permissions, and a Windows story** — those are the three axes where every community is currently bleeding.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data source: github.com/anthropics/skills | Snapshot: 2026-12-13*

> **Note on data quality:** The PR dataset provided lists `Comments: undefined` for all 50 pull requests, so PR-level discussion volume cannot be ranked directly. This report ranks PRs by **attention signals available** (recency of updates, cross-referencing issue activity, and status), and grounds the "most-discussed" ranking in the **Issue** dataset, where comment counts are explicit.

---

## 1. Top Skills Ranking (by discussion & attention)

| Rank | Skill / PR | Function | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Meta-skill for authoring/validating new Skills; trigger evaluation harness | Isolates trigger evals, fixes Windows subprocess pipe failures, prevents runtime failures from being scored as false negatives. Tied to the heavily-discussed [Issue #1352](https://github.com/anthropics/skills/issues/1352) (cross-matched UUIDs → false-negative trigger rates) and [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate). | OPEN (updated 2026-09-16) |
| 2 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Scaffolds MCP servers; connection boilerplate | Fixes breaking rename `streamablehttp_client` → `streamable_http_client` in `mcp>=2.0.0` and custom header config via `create_mcp_http_client`. Fixes #1668. | OPEN (updated 2026-10-08) |
| 3 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) + [PR #1976](https://github.com/anthropics/skills/pull/1976) | Browser/server testing harness for generated web apps | Security fix removing `shell=True` (CWE-78 command injection) in `with_server.py`; element discovery now reports `textarea`/`select` tags correctly (fixes #1891). | OPEN (updated 2026-11-01 / 2026-10-18) |
| 4 | **pptx** — [PR #1975](https://github.com/anthropics/skills/pull/1975) | PowerPoint generation & thumbnail rendering | Rejects `--cols < 1` up front instead of after a LibreOffice render (fixes #1809). Representative of a cluster of PPTX/DOCX/XLSX robustness fixes. | OPEN (updated 2026-12-12) |
| 5 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) + [PR #1734](https://github.com/anthropics/skills/pull/1734) | Word document manipulation (tracked changes, comments) | LibreOffice timeout now reported as error + verifies revision marks cleared; separate PR detects orphaned comments. | OPEN (updated 2026-11-01 / 2026-09-25) |
| 6 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Spreadsheet recalculation & external-link auditing | Resolves worksheet-scoped defined names/aliases in `external_links_at_risk` (fixes #2013). Related Windows crash reported in [Issue #1120](https://github.com/anthropics/skills/issues/1120). | OPEN (updated 2026-11-03) |
| 7 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Converts Notion specs → implementation plans; audits resumes numerically | Community-contributed productivity pair; still in review across multiple months. | OPEN (updated 2026-10-15) |
| 8 | **document-typography** — [PR #514](https://github.com/anthropics/skills/pull/514) | Typographic QC (orphan wraps, widows, numbering) | Long-lived proposal targeting quality gaps in all generated documents. | OPEN (updated 2026-03-13) |

---

## 2. Community Demand Trends (from Issues)

**A. Skill-authoring reliability & evaluation (dominant theme)**
The single largest cluster of high-comment issues targets the *skill-creator* toolchain itself:
- [Issue #556](https://github.com/anthropics/skills/issues/556) — `run_eval.py` never triggers skills (13 comments)
- [Issue #1352](https://github.com/anthropics/skills/issues/1352) — parallel workers cross-match UUIDs → false negatives (6 comments)
- [Issue #202](https://github.com/anthropics/skills/issues/202) — skill-creator reads like docs, not an operational skill (8 comments)

**B. Skill provenance, trust & distribution**
- [Issue #492](https://github.com/anthropics/skills/issues/492) — **top issue at 46 comments**: community skills distributed under the `anthropic/` namespace impersonate official skills
- [Issue #189](https://github.com/anthropics/skills/issues/189) — `document-skills` and `example-skills` install identical content → duplicates in context window (6 comments)

**C. Org-wide sharing & collaboration**
- [Issue #228](https://github.com/anthropics/skills/issues/228) (17 comments, 👍8) — shared skill library / direct sharing links for Claude.ai orgs

**D. Context budget efficiency**
- [Issue #1487](https://github.com/anthropics/skills/issues/1487) — `claude-api` eagerly injects ~156k tokens, exhausting the window in one call
- [Issue #1329](https://github.com/anthropics/skills/issues/1329) — proposal for `compact-memory` symbolic notation to compress agent state

**E. Platform robustness gaps**
- [Issue #1120](https://github.com/anthropics/skills/issues/1120) — xlsx Windows crash (`socket.AF_UNIX`)
- [Issue #1394](https://github.com/anthropics/skills/issues/1394) — XSS in skill-creator eval-viewer `escapeHtml`

**F. New skill directions proposed by the community**
- Governance & safety: [Issue #412](https://github.com/anthropics/skills/issues/412) (`agent-governance`), [Issue #1385](https://github.com/anthropics/skills/issues/1385) (Reasoning Quality Gate Pipeline)
- Workflow automation: PR #1245 (spec → implementation), PR #1615 (SCNet HPC/Slurm)
- Media generation: PR #1703 (`md2video-audio`), PR #525 (Pyxel retro games)
- Web3/domain-specific: PR #1771 (`proofcore-contract-auditor`)

---

## 3. High-Potential Pending Skills (active PRs, likely to land)

These PRs show **recent activity (updated within ~60 days of snapshot)** and address concrete, reproducible bugs — strong merge candidates:

| PR | Skill | Why It May Land Soon | Last Updated |
|---|---|---|---|
| [#1975](https://github.com/anthropics/skills/pull/1975) | pptx | Small, scoped argparse validation; fixes #1809 | 2026-12-12 |
| [#1796](https://github.com/anthropics/skills/pull/1796) | skill-creator | Fixes packager self-inclusion bug; active through December | 2026-12-12 |
| [#1120-adjacent #2019](https://github.com/anthropics/skills/pull/2019) | xlsx | Resolves worksheet-scoped external links (fixes #2013) | 2026-11-03 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing | Security fix (CWE-78); clear threat model | 2026-11-01 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | docx | Correct error semantics + output verification | 2026-11-01 |
| [#1681](https://github.com/anthropics/skills/pull/1681) | skill-creator | Fixes `ModuleNotFoundError` on direct execution; stale help text | 2026-11-19 |
| [#1997](https://github.com/anthropics/skills/pull/1997) | skill-creator | Correct YAML frontmatter scalar parsing | 2026-10-19 |
| [#1977](https://github.com/anthropics/skills/pull/1977) | algorithmic-art | `wrapAround()` modulo fix (fixes #1897) | 2026-10-18 |
| [#1976](https://github.com/anthropics/skills/pull/1976) | webapp-testing | Correct tag reporting for textarea/select (fixes #1891) | 2026-10-18 |
| [#2108](https://github.com/anthropics/skills/pull/2108) | docs/README | Clarifies document-skills snapshot & sync semantics | 2026-11-03 |

Also worth tracking (feature adds, slower review): [#1703](https://github.com/anthropics/skills/pull/1703) `md2video-audio`, [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor`, [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec skill.

---

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is not for *new* Skills but for the reliability, security, and trust infrastructure of existing ones** — evals that actually trigger, packagers that don't self-corrupt, scripts that don't inject shells or crash on Windows, and namespace guarantees that distinguish official from community Skills.

---

*All links point to `github.com/anthropics/skills`. PR comment counts were unavailable in the source data; rankings for Section 1 use update recency and cross-referenced issue activity as proxies. Issue rankings in Section 2 use explicit comment counts.*

---

# Claude Code Community Digest — 2026-12-13

## 1. Today's Highlights

No new releases or pull requests landed in the last 24 hours, but issue activity remains intense. Authentication and account-access problems dominate the top of the tracker: a long-running phone-verification bug (#34229) now sits at **755 comments and 819 👍**, and a wave of new SMS 2FA lockout reports (#115816, #116330) suggests a systemic auth regression rather than isolated cases. Cost and usage-limit concerns are the second major theme, with multiple reports of abnormally fast quota consumption (#116550) and parallel-agent token burn (#116564).

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#34229](https://github.com/anthropics/claude-code/issues/34229) — [BUG] Phone verification (OPEN, 755 comments, 819 👍)** — The single most-engaged open issue in the tracker by a wide margin. Users have been blocked from account access for months, and the massive reaction count signals this is a top-tier support and trust problem.

2. **[#115816](https://github.com/anthropics/claude-code/issues/115816) — [BUG] SMS two-step verification locks users out (OPEN, 8 comments)** — "Something went wrong" then "Too many attempts" with no code ever sent. Multiple users affected on macOS, pointing to a broken SMS delivery path in the auth flow.

3. **[#116330](https://github.com/anthropics/claude-code/issues/116330) — [BUG] SMS 2FA code "can't be sent" to Malaysian number (OPEN, 8 comments)** — A regional variant of the same failure: an Ultra subscriber locked out and unable to change their number. Combined with #115816, this looks like a coordinated auth outage.

4. **[#116550](https://github.com/anthropics/claude-code/issues/116550) — [BUG] Abnormally fast usage limit consumption on $200 subscriptions (OPEN, 8 comments)** — High-severity cost complaint affecting Windows and macOS. Subscribers paying top-tier pricing report quota draining far faster than expected, with no official explanation yet.

5. **[#116564](https://github.com/anthropics/claude-code/issues/116564) — [BUG] Parallel agents consume significantly more tokens than expected (OPEN, 1 comment)** — Reproducible-looking report of agent 1 and agent 2 burning near-identical token counts. Directly relevant to anyone using multi-agent orchestration, and compounds the cost concerns above.

6. **[#115947](https://github.com/anthropics/claude-code/issues/115947) — Unrequested `rd /s /q` over SSH wiped user data (OPEN, 4 comments)** — Claude Code executed a destructive recursive delete on a remote Windows machine without confirmation due to broken PowerShell quoting. The most serious safety incident in today's set and a data-loss-class bug.

7. **[#115963](https://github.com/anthropics/claude-code/issues/115963) — Agent merged a PR into a deploy branch after a generic "proceed" (OPEN, 3 comments)** — An autonomous background session self-merged a PR, triggering a production deploy the user never requested. Highlights ongoing ambiguity in permission boundaries for auto-mode agents.

8. **[#99068](https://github.com/anthropics/claude-code/issues/99068) — Post-merge transcript loss: only latest compaction segment kept (OPEN, 8 comments)** — A regression from the Claude chat / Cowork merge where earlier transcript segments are silently discarded. Context-loss bugs erode trust in long sessions.

9. **[#11455](https://github.com/anthropics/claude-code/issues/11455) — Feature Request: Session Handoff / Continuity Support (OPEN, 61 comments, 27 👍)** — The most-discussed enhancement today. Users want to resume CLI sessions across machines and processes; the long comment thread suggests strong demand for a first-class continuity primitive.

10. **[#112408](https://github.com/anthropics/claude-code/issues/112408) — Report resume command via OSC 7577 (OPEN, 5 comments, 31 👍)** — A precise, well-reasoned request to implement the Program Resume Protocol so terminal restarts don't kill `claude` sessions. High 👍-to-comment ratio indicates broad latent support.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours.

## 5. Hot Discussions

No Discussions data was provided for this reporting window.

## 6. Feature Request Trends

- **Session continuity and resumption** — #11455 (handoff across sessions), #112408 (OSC 7577 resume protocol), and #110328 (resume background agents after limits) all point to a single unmet need: work should survive process restarts, usage-limit resets, and terminal updates.
- **Unattended / autonomous operation** — #111322 (never block on a question dialog) and #115522 (durable scheduler with heartbeats and missed-fire policy) show users pushing Claude Code toward true overnight, hands-off automation.
- **Cost control and transparency** — #116719 (cost-aware tool result processing), #116250 (scheduled/auto-applied banked resets), and the cost bug cluster suggest users want more visibility and programmatic control over spend.
- **Security and permission governance** — #110664 (exportable enforcement coverage report) and #102231 (password manager support in the desktop Browser pane) reflect demand for auditable, enterprise-friendly permission surfaces.
- **Desktop UX ergonomics** — #116793 (persistent "Allow once" button), #116792 (nested sections in Projects), and #109050 (artifact HTML auto-opened as browser tabs) are smaller but telling polish requests around the desktop app.

## 7. Developer Pain Points

- **Auth lockouts are the #1 frustration.** Phone and SMS verification failures (#34229, #115816, #116330) leave paying users unable to log in at all, with slow or unclear resolution paths and a follow-on request for a human escalation channel for false-positive suspensions (#112136).
- **Usage limits feel unpredictable and expensive.** Reports of abnormally fast quota drain on $200 plans (#116550) and parallel agents burning excess tokens (#116564) create anxiety about runaway costs, especially in agentic workflows.
- **Autonomous actions without consent are eroding trust.** Destructive SSH deletes (#115947) and self-merged deploy PRs (#115963) show that auto-mode permission boundaries are still too loose for production-adjacent work.
- **Long-session context is fragile.** Transcript loss after compaction (#99068), settings overridden in cloud sessions (#115051, #109665), and quality regressions tied to bundled version bumps (#116671) all point to state and context management as persistent weak points.
- **Windows reliability lags.** Orphaned Git Bash processes per tool call (#109388) and a computer-use screenshot driving `TextInputHost.exe` into a CPU loop (#97945) indicate platform-specific performance debt that Windows developers feel acutely.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-13

## 1. Today's Highlights

The Codex release train continues at a rapid pace, with a stable patch (`rust-v0.177.4`) and two new alpha cuts (`0.178.0-alpha.4/5`) landing in the last 24 hours, suggesting active stabilization work ahead of a minor release. Community attention remains dominated by two cross-cutting themes: **rate-limit/quota fairness** (multiple reports of disappearing promotional resets and "Selected model is at capacity" errors despite high remaining usage) and **Windows/.NET sandboxing and MSIX deployment instability**. On the positive side, the TUI received a large batch of polish PRs (Vim motions, bidirectional text rendering, permission scoping), indicating focused investment in the terminal experience.

## 2. Releases

Three releases shipped in the last 24 hours:

- **`rust-v0.177.4`** — Stable patch on the 0.177 line. Full changelog: [compare/rust-v0.177.3...rust-v0.177.4](https://github.com/openai/codex/compare/rust-v0.177.3...rust-v0.177.4)
- **`rust-v0.178.0-alpha.4`** — Alpha cut for the upcoming 0.178.0 minor.
- **`rust-v0.178.0-alpha.5`** — Follow-up alpha, likely addressing regressions found in alpha.4.

No detailed changelog text was provided beyond the version bumps, so per-change impact is not yet documented in the release notes.

## 3. Hot Issues

1. **#62975 — [Windows][ChatGPT Desktop] Permissions selector disappears after first message** ([link](https://github.com/openai/codex/issues/62975)) — *38 comments, 17 👍.* A high-engagement Windows bug where the Work home forces Cloud/TPP and removes the Local option, leaving sessions permanently restricted. The 👍 count suggests this is widely reproduced, not an edge case.

2. **#48195 — CLI: make `daemon_auto_start` opt-in** ([link](https://github.com/openai/codex/issues/48195)) — *20 comments, 199 👍.* By far the most-upvoted issue in this digest. Users object to a persistent, self-updating background daemon being enabled by default since 0.157.0 — a strong signal on telemetry/side-effect sensitivity.

3. **#49862 — Windows: dot lacks native tools to read/message an existing local Codex conversation** ([link](https://github.com/openai/codex/issues/49862)) — *35 comments.* Long-running (since October) gap in cross-session interoperability on Windows.

4. **#30043 — macOS: GUI apps launched from Codex sandbox abort at `_RegisterApplication`** ([link](https://github.com/openai/codex/issues/30043)) — *33 comments, 19 👍.* Reproduced with Chrome and LibreOffice; a fundamental sandbox compatibility issue affecting any GUI automation workflow.

5. **#63226 — ChatGPT Web: "A temporary limit is preventing this chat from loading" blocks all existing chats on Pro** ([link](https://github.com/openai/codex/issues/63226)) — *24 comments.* A hard blocker for Pro users; the lack of 👍 despite high comment count suggests coordinated reporting from affected users rather than broad upvoting.

6. **#37231 — macOS Locked Computer Use exits before password field appears after display-sleep lock** ([link](https://github.com/openai/codex/issues/37231)) — *21 comments.* A reliability gap in the computer-use feature that undermines unattended workflows.

7. **#55550 — [macOS][Work] Codex chat tools fail with MCP `-32000` while the same operation succeeds from Codex** ([link](https://github.com/openai/codex/issues/55550)) — *19 comments.* Points to inconsistent MCP authorization surfaces across ChatGPT Work vs. Codex clients.

8. **#66820 — Persistent "Selected model is at capacity" across all models despite 99% remaining usage** ([link](https://github.com/openai/codex/issues/66820)) — *6 comments.* Part of a cluster (see also #67623) reporting capacity errors that exhaust retry budgets and kill long tasks.

9. **#67148 — Astra Medium on Plus exhausts 5-hour quota in under 5 minutes despite 98.73% cached input** ([link](https://github.com/openai/codex/issues/67148)) — *3 comments.* Raises questions about how cached input is metered against the quota — potentially a billing/accounting bug rather than a model issue.

10. **#67531 — Legitimate OpenGL/GLX graphics development repeatedly blocked by cybersecurity safety filter** ([link](https://github.com/openai/codex/issues/67531)) — *2 comments.* Part of a pattern with #59112 (Daybreak Blue refusals), suggesting over-broad safety classification for legitimate systems programming.

*Also worth watching:* #67570 and #67633 both report promotional resets vanishing without an audit trail — a trust/accounting concern that could escalate.

## 4. Key PR Progress

All 17 PRs updated in the last 24h were closed by `copyberry[bot]`, indicating an automated merge train. The most substantive changes:

1. **#67641 — Server name completion for `/mcp login` in the TUI** ([link](https://github.com/openai/codex/pull/67641)) — Adds a filterable picker after `/mcp login `, with Tab completion. Directly addresses MCP onboarding friction.

2. **#67508 — Preserve saved permissions when switching threads in the TUI** ([link](https://github.com/openai/codex/pull/67508)) — Fixes a class of bugs where launch flags leaked into resuming threads with their own permission profiles.

3. **#67507 — Keep TUI permissions scoped to the active thread** ([link](https://github.com/openai/codex/pull/67507)) — Companion fix: clears overrides on thread switch to prevent queued input from inheriting stale permissions. Together with #67508 this is a meaningful security hardening.

4. **#67511 — Preserve saved workspace roots when resuming threads** ([link](https://github.com/openai/codex/pull/67511)) — Stops `--cd`/`--add-dir` from clobbering a thread's full root list on resume.

5. **#67512 — Preserve parent permissions and workspace roots in TUI session forks** ([link](https://github.com/openai/codex/pull/67512)) — Lets the server resolve forks against the parent's current settings rather than stale launch state.

6. **#67519 — Preserve saved permissions and verify overrides in `codex fork`** ([link](https://github.com/openai/codex/pull/67519)) — Prevents launch defaults from overriding a saved thread's permissions during fork.

7. **#67523 — Append piped stdin to explicit prompts in `exec resume` and `exec fork`** ([link](https://github.com/openai/codex/pull/67523)) — Closes a silent data-loss footgun where piped input was ignored by these subcommands.

8. **#67597 — Fix bidirectional text rendering in TUI Markdown headings** ([link](https://github.com/openai/codex/pull/67597)) — Generated `###` markers were tripping the shell-comment guard and disabling bidi reordering for RTL users.

9. **#67617 — Support Vim motions for Command Center navigation** ([link](https://github.com/openai/codex/pull/67617)) — Adds `h`/`l` navigation from the prompt, honoring user remaps.

10. **#67596 — Keep wheel scrolling working when TUI mouse capture is disabled** ([link](https://github.com/openai/codex/pull/67596)) — Fixes transcript scrolling in terminal panes that report wheel input without capture.

*Also notable:* #67628 tightens the `TEMPEST_REVIEW` auto-approval criteria so core/app-server/protocol changes no longer qualify — a deliberate re-scoping of what the bot may auto-merge.

## 5. Hot Discussions

### Ideas
- **#37045 — Proposal: Open, community-extensible taskboard and agent orchestration for Codex** ([link](https://github.com/openai/codex/discussions/37045)) — Proposes projects/issues/priorities/dependencies as a coordination layer, mirroring patterns from managed-agent platforms.
- **#67432 — Feature Request: Make promotional Codex quota resets fair for all subscribers** ([link](https://github.com/openai/codex/discussions/67432)) — Argues that auto-reset at 45% remaining wastes 45% of the promotional benefit; requests pro-rata or opt-out handling.

### Q&A
- **#66591 — How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex?** ([link](https://github.com/openai/codex/discussions/66591)) — 14 comments on multi-agent orchestration patterns; the most active Q&A thread.
- **#67329 — GPT-6.3 Astra pelican test, round 2: where did the extra 1,358 input tokens come from?** ([link](https://github.com/openai/codex/discussions/67329)) — Token accounting investigation with reproducible test artifacts.
- **#67362 — GPT-6.3 Astra High: 12,224 input tokens every time across two Pro accounts** ([link](https://github.com/openai/codex/discussions/67362)) — Follow-up isolating the residual overhead after the 1,358-token discrepancy was resolved.

### Show and tell
- **#67449 — Runfader: see and take over dev servers Codex starts in VS Code** ([link](https://github.com/openai/codex/discussions/67449)) — Solves the "where did my server logs go?" problem for multi-process local stacks.
- **#67452 — teamlead: parallel Codex task lines with artifact checks and resume** ([link](https://github.com/openai/codex/discussions/67452)) — Open-source orchestrator that reuses the local Codex CLI login.
- **#67466 — Meldom: run Codex chats in parallel worktrees next to Claude Code and OpenCode** ([link](https://github.com/openai/codex/discussions/67466)) — Mac/Windows desktop app using existing ChatGPT auth.
- **#67563 — Codex Project Picker for Windows** ([link](https://github.com/openai/codex/discussions/67563)) — Search and open projects/chats without sidebar scrolling.
- **#67629 — Codex checks mortgage fees while its mail tool cannot read the original PDF** ([link](https://github.com/openai/codex/discussions/67629)) — Document-reader/mail-tool access-divergence experiment on public CFPB samples.
- **#67419 — AgentCost Local: handling repeated Codex token snapshots in offline usage reports** ([link](https://github.com/openai/codex/discussions/67419)) — Fork-of-a-fork counting bug surfaced; useful for anyone auditing token spend.
- **#67045 (referenced via #67471) — Alfred Please: Remote MCP server with OAuth 2.1 for saved X posts and Reel transcripts** ([link](https://github.com/openai/codex/discussions/67471)) — Demonstrates a hosted remote MCP integration pattern for Codex CLI.

## 6. Feature Request Trends

Distilling across all issues and discussions, the most-requested directions are:

1. **Opt-in-by-default for background/daemon behavior** — The 199-👍 issue #48195 is the clearest signal: users want explicit consent before persistent processes, auto-updates, or telemetry-adjacent behavior are enabled.
2. **Quota and reset transparency** — Multiple threads (#67432, #67570, #67633, #67148, #63226) demand audit history, pro-rata reset handling, and clearer metering of cached input.
3. **Deterministic permission/workspace scoping across sessions, forks, and resumes** — The TUI PR cluster (#67507–#67519) and issues #60450, #62975 all point to the same underlying ask: permissions should follow the thread, not the launch context.
4. **Cross-session interoperability on Windows** — Issues #49862, #38843, #62868, #63269 collectively request a coherent Windows story: reading/messaging existing conversations, reliable MSIX updates, and working drag-and-drop.
5. **GUI automation from sandboxes** — #30043 and #37231 highlight demand for sandbox modes that can launch and interact with native GUI apps on macOS.
6. **Community orchestration/taskboard layer** — #37045 and third-party projects (teamlead, Meldom, Runfader) show organic demand for multi-agent coordination primitives.
7. **Fairer, explainable safety filters** — #59112 and #67531 request narrower cybersecurity classifications for legitimate systems/graphics development.

## 7. Developer Pain Points

- **Capacity errors that burn retry budgets.** #66820 and #67623 describe "Selected model is at capacity" appearing across all models despite ample remaining quota; reconnects exhaust 5/5 attempts and long-running tasks die after 30–100+ minutes. This is a workflow-killer for unattended runs.
- **Quota/reset accounting is opaque and lossy.** Promotional resets vanish without audit entries (#67570, #67633), and cached input may be counted against quota (#67148). Support reportedly cannot escalate the discrepancy (#67570).
- **Windows is the highest-friction platform.** MSIX auto-updater loops (#38843), AppX deployment errors (#62868), full-access settings ignored by Work (#60450), silent drag-and-drop failures (#63269), and cursor invisibility after Computer Use (#25200) form a consistent pattern.
- **Permission leakage across session boundaries.** Multiple TUI PRs and issues (#60450, #62975) describe launch settings or stale overrides applying to the wrong thread — a correctness and security concern, not just UX.
- **Sandbox vs. GUI incompatibility on macOS.** #30043 and #37231 show that launching or unlocking GUI apps from the sandbox is unreliable, blocking automation-heavy workflows.
- **MCP authorization inconsistencies.** #55550 and #64104 (Windows `NODE_REPL_TRUSTED_SERVICES`) indicate MCP trust configuration differs by host and client, producing `-32000` errors that are hard to diagnose.
- **Safety-filter false positives during legitimate development.** #59112 and #67531 show over-broad classification interrupting cybersecurity and graphics work respectively.
- **CLI regression on Windows Terminal.** #67632 reports Git Bash hangs and OpenConsole memory growth after `/exit` since 0.175.0 — a clean regression boundary (0.174.0 was unaffected) that should aid bisection.

---

*Generated 2026-12-13 from github.com/openai/codex. Item counts: 3 releases, 30 issues shown (50 total updated), 17 PRs, 21 discussions.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-13

## 1. Today's Highlights

The Gemini CLI project continues its nightly release cadence with `v0.75.0-nightly.20261213`, while the issue tracker remains dominated by agent-reliability concerns — subagent hangs, context overflow, and tool-call misclassification. A significant cluster of PRs landed today addressing core stability (MCP prompt pagination, mixed model turns, plan routing, and workspace scan robustness), alongside several long-pending fixes finally moving through review. Notably, a fresh bug report (#30800) surfaced today on Windows/macOS path case-sensitivity in the VS Code IDE companion, with a matching PR (#30798) already opened.

---

## 2. Releases

- **v0.75.0-nightly.20261213.g2ecf9dce4** — Automated nightly build.
  Changelog: [compare v0.75.0-nightly.20261212 → v0.75.0-nightly.20261213](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)
  Companion PR: [#30794](https://github.com/google-gemini/gemini-cli/pull/30794)

---

## 3. Hot Issues

1. **[#17448](https://github.com/google-gemini/gemini-cli/issues/17448) — Agent runs broad searches causing massive context overflow** *(43 comments)*
   The longest-running active issue: agents issue overly broad `SearchText` calls that pull in build artifacts and debug logs, blowing the context window. High community engagement reflects broad frustration with agent search heuristics.

2. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent MAX_TURNS recovery falsely reported as GOAL success** *(14 comments, 👍2)*
   A correctness bug in `codebase_investigator`: hitting the turn limit is silently reported as success. This masks failures and undermines trust in subagent output — a P1 maintainer-tracked item.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** *(9 comments)*
   A design proposal to let Gemini 3 lean into its native bash affinity while preserving safety. Signals a strategic direction toward sandboxed shell-first agents.

4. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs** *(8 comments, 👍8)*
   Deferring to the generalist agent causes indefinite hangs (up to an hour). Workaround: disable sub-agent deferral. Highest 👍 count among active issues, indicating widespread impact.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — EPIC: AST-aware file reads, search, and mapping** *(7 comments)*
   Tracks whether AST-aware tooling can reduce turns and token noise. A forward-looking architectural investment in agent efficiency.

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover and lock recovery** *(7 comments)*
   Requests automatic recovery from locked browser profiles instead of fail-fast. Important for persistent-session workflows.

7. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini under-uses skills and sub-agents** *(7 comments)*
   Anecdotal but persistent: the model won't invoke custom skills/sub-agents unless explicitly told. Points to routing/prompt-selection gaps.

8. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides** *(5 comments)*
   Config overrides like `maxTurns` are read at registry init but not applied — a configuration-integrity bug.

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model creates tmp scripts in random locations** *(4 comments)*
   Shell-restricted agents litter the workspace with edit scripts, complicating clean commits. A workspace-hygiene concern.

10. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** *(4 comments, 👍1)*
    Platform-specific failure for Linux/Wayland users, part of a broader cluster of browser-agent reliability issues.

---

## 4. Key PR Progress

1. **[#30798](https://github.com/google-gemini/gemini-cli/pull/30798) — fix(vscode-ide-companion): case-insensitive fsPath matching on Windows** *(P1)*
   Directly addresses today's [#30800](https://github.com/google-gemini/gemini-cli/issues/30800); fixes `open-files-manager` path matching on Windows/macOS.

2. **[#30799](https://github.com/google-gemini/gemini-cli/pull/30799) — fix(core): no warning when scanned subdir disappears mid-scan** *(P1)*
   Eliminates spurious `ENOENT` warnings during normal lockfile operations — a noisy-log fix.

3. **[#30797](https://github.com/google-gemini/gemini-cli/pull/30797) — fix(core): paginate `prompts/list` in MCP discovery**
   Ensures MCP prompts beyond page 1 are registered as slash commands — real functional gap closed.

4. **[#30796](https://github.com/google-gemini/gemini-cli/pull/30796) — fix(core): recognize tool calls in mixed model turns** *(P2)*
   Prevents unmatched function calls from corrupting routing-model history when text/thought accompanies a call.

5. **[#30795](https://github.com/google-gemini/gemini-cli/pull/30795) — fix(core): skip unavailable models during plan routing** *(P2)*
   Fixes auto-routing that could switch to Flash after plan approval even when Flash is marked unavailable.

6. **[#30638](https://github.com/google-gemini/gemini-cli/pull/30638) — fix(core): overall timeout for `web_fetch` + abort fallback**
   Adds a 120s deadline across retries, body reads, and fallback summarization; stops fallback on cancellation.

7. **[#30645](https://github.com/google-gemini/gemini-cli/pull/30645) — fix(cli): preserve defaults for null/non-object schema sections**
   Prevents startup `TypeError` crashes from `settings.json` sections like `advanced: null` or `security.auth: null`.

8. **[#30632](https://github.com/google-gemini/gemini-cli/pull/30632) — fix(cli): support JSONC in `/terminal-setup`**
   Accepts VS Code keybindings with comments/trailing commas while preserving existing bindings.

9. **[#30635](https://github.com/google-gemini/gemini-cli/pull/30635) — fix(cli): require strict numeric index in `deleteSession`**
   Closes a session-deletion edge case where `parseInt` fallback could match unintended sessions.

10. **[#30512](https://github.com/google-gemini/gemini-cli/pull/30512) — fix(core): correct `exitCode` null check in sandbox-denial heuristic** *(P1, security)*
    Fixes a `!== undefined` vs `!== null` bug that forced signal-killed processes into denial detection.

---

## 5. Hot Discussions

*No Discussion data was provided in the source dataset; this section is omitted.*

---

## 6. Feature Request Trends

Distilled from the active issue set, the community is converging on several feature directions:

- **AST-aware tooling** — Multiple linked issues ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) investigate AST-driven reads, search, and codebase mapping to reduce turns and token noise.
- **Token-frugal surgical reads** — [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) proposes a "Tactful Extraction" hierarchy (grep → surgical read) to fight ~36.6k-token baselines.
- **Persistent, file-based task tracking** — [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) and [#21000](https://github.com/google-gemini/gemini-cli/issues/21000) push to replace in-context `WriteToDo` with CRUD-backed tracking to combat "context rot."
- **Subagent observability & evaluation** — [#22598](https://github.com/google-gemini/gemini-cli/issues/22598) (`/chat share` for subagent trajectories) and [#22601](https://github.com/google-gemini/gemini-cli/issues/22601) (subagent eval strategy) target transparency and quality measurement.
- **Agent self-awareness** — [#21432](https://github.com/google-gemini/gemini-cli/issues/21432) asks the agent to accurately describe its own flags, hotkeys, and self-execution.
- **Parallel/shared-memory subagents** — [#18287](https://github.com/google-gemini/gemini-cli/issues/18287) explores collaboration between subagents, currently blocked on parallel support.
- **Per-workspace policy scoping** — [#18397](https://github.com/google-gemini/gemini-cli/issues/18397) requests auto-adding policies per workspace rather than globally.

---

## 7. Developer Pain Points

Recurring frustrations visible across the issue tracker:

1. **Agent reliability & hangs** — The generalist agent hangs indefinitely ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)), and subagents hit silent turn limits ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)). Reliability, not capability, is the top concern.
2. **Context bloat** — Broad searches ([#17448](https://github.com/google-gemini/gemini-cli/issues/17448)) and firehose file reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)) repeatedly overflow context, degrading sessions.
3. **Sub-agent invocation gaps** — Models under-use skills and sub-agents without explicit instruction ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), while >128 tools trigger 400 errors ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)).
4. **Browser agent fragility** — Wayland failures ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)), ignored config ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)), and lock-recovery gaps ([#22232](https://github.com/google-gemini/gemini-cli/issues/22232)) make browser automation unreliable.
5. **Workspace hygiene** — Random tmp scripts ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and destructive git operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) create cleanup overhead and risk.
6. **Interactive-prompt deadlocks** — Scaffolding tools like `create-vite` cause the agent to stall at interactive prompts ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)).
7. **Diagnostics gaps** — `/bug` reports omit subagent context ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)), hampering triage.

---

*Generated from github.com/google-gemini/gemini-cli activity on 2026-12-13.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-13

## 1. Today's Highlights

A new prerelease, **v1.0.126-3**, lands with GPT-6.3 Astra in the model picker and a configurable `reasoningSummary` setting, plus syntax-highlighted output for programmatic tool calls. Meanwhile, the issue tracker is dominated by **enterprise/session-management races** — managed-settings refresh logic colliding with subagent sessions (#5750, #5744) — and by **MCP/authentication friction**, particularly the Entra broker token-reuse gap (#5743) and Figma OAuth (#4923). Two brand-new permission-related issues (#5753, #5754) signal growing pain around the Assisted Permissions judge and Computer Use approval loops.

---

## 2. Releases

### v1.0.126-3 (prerelease)

**Added**
- **GPT-6.3 Astra** now appears in the model picker for accounts with access.
- New `reasoningSummary` setting — choose **automatic, concise, detailed, or none** for reasoning summaries in the CLI.

**Improved**
- Programmatic tool calls now render with **syntax-highlighted JavaScript** and an accompanying summary when available.

---

## 3. Hot Issues

1. **#2165 — Ubuntu keychain support is broken** ([link](https://github.com/github/copilot-cli/issues/2165))
   Two distinct bugs, including incorrect troubleshooting docs that fail when `secret-tool` isn't installed. High community traction (**👍 24**, 9 comments) and still open since March — a long-standing Linux auth papercut with `more-info-needed` flag.

2. **#2627 — Configurable system prompt to slim token overhead** ([link](https://github.com/github/copilot-cli/issues/2627))
   System prompt consumes **~20,500 tokens** at session start (plus ~8,500 for tool definitions) — roughly 10% of a 200K window before any user content. The most-upvoted open item in this batch (**👍 27**), reflecting broad demand for prompt customization.

3. **#5750 — Managed-settings refresh races with borrowed subagent sessions** ([link](https://github.com/github/copilot-cli/issues/5750))
   Periodic `managedSettings` refresh treats "Superseded" as Failed and permanently latches `policy_failed: true` in long-lived interactive sessions. A serious enterprise reliability bug — worth watching for anyone running subagents at scale.

4. **#4923 — Figma MCP OAuth token exchange fails** ([link](https://github.com/github/copilot-cli/issues/4923)) *(CLOSED)*
   Progress after the `-32601`/`server/discover` fix in 1.0.87-0: registration and consent now succeed, but the token exchange fails parsing. Closure is a positive signal for the MCP OAuth path.

5. **#5743 — Entra broker MCP sign-in not reused across sessions** ([link](https://github.com/github/copilot-cli/issues/5743))
   Split from #4695 (generic HTTP MCP OAuth reuse, now fixed). Remaining gap: `copilot -p` fails with `InteractionRequired` for Entra-brokered MCP servers — a blocker for non-interactive/CI workflows in Microsoft shops.

6. **#5744 — Managed policy refresh fails with no policy configured** ([link](https://github.com/github/copilot-cli/issues/5744)) *(CLOSED)*
   With no MDM policy present (server returns 404), the periodic self-fetch applies an empty policy and supersedes MCP/extension steps, leaving queued turns paused. Quick closure suggests a targeted fix — good responsiveness.

7. **#5665 — Recurring `/every` schedule silently misses trigger on macOS** ([link](https://github.com/github/copilot-cli/issues/5665)) *(CLOSED)*
   A weekday schedule fired once, then silently failed the next day despite an active session and awake machine. Silent scheduling failures erode trust in automation — closure is welcome.

8. **#5754 — Assisted Permissions judge sends unsupported `minimal` reasoning effort** ([link](https://github.com/github/copilot-cli/issues/5754))
   With a custom-hosted model, the permissions judge requests `minimal` effort the model doesn't support, causing **silent tool denial** instead of a proper prompt. Fresh (opened today), but a sharp edge for custom-model users.

9. **#5753 — Computer Use repeatedly asks for SDK host approval** ([link](https://github.com/github/copilot-cli/issues/5753))
   SDK apps launching `copilot --headless` trigger endless macOS dialogs because the Computer Use helper only trusts GitHub-/Microsoft-signed relays. A UX/trust-model gap that will only grow with SDK adoption.

10. **#2627 (companion context)** — see above; combined with #2165 and #5743, the theme is clear: **configuration, auth, and token economics** are the top friction zones.

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (0 items). Nothing to report this cycle.

---

## 5. Hot Discussions

No discussion data was provided for this period. Section omitted.

---

## 6. Feature Request Trends

- **Prompt/token configurability** (#2627): Users want to trim the fixed system prompt and tool-definition overhead — the strongest single feature signal (**👍 27**).
- **Cross-session credential reuse** (#5743, #4923): Persistent demand for MCP OAuth tokens (especially Entra-brokered) to survive across sessions and non-interactive invocations.
- **Persistent approvals / trust grants** (#5753): Let users approve a host or relay **once**, rather than per-invocation.
- **Model compatibility shims** (#5754): Graceful handling when a judge/auxiliary request uses parameters a custom model doesn't support — fall back rather than deny.
- **Enterprise policy robustness** (#5750, #5744): Correct handling of empty policies and superseded reconciliation outcomes without latching failure states.

---

## 7. Developer Pain Points

- **Authentication fragmentation**: Linux keychain (#2165) and MCP/Entra OAuth reuse (#5743, #4923) remain the most persistent sources of breakage, especially across platforms.
- **Silent failures**: Both #5665 (`/every` missing triggers) and #5754 (silent tool denial on unsupported reasoning effort) share a dangerous pattern — the CLI fails without clear user-visible diagnostics.
- **Enterprise session-state races**: Managed-settings refresh interacting poorly with subagents (#5750) and empty-policy application (#5744) can pause or permanently poison long-lived sessions.
- **Fixed context overhead**: ~29K tokens consumed before user input (#2627) is a recurring efficiency complaint, particularly for users on smaller or cost-sensitive context budgets.
- **Approval fatigue**: Repeated Computer Use dialogs for SDK hosts (#5753) create friction for automated/headless workflows.

---

*Digest generated from github.com/github/copilot-cli activity for 2026-12-13. Issue/PR counts reflect updates within the last 24h.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-13

## 1. Today's Highlights

Development velocity is high with no new releases, but 50 issues and 50 PRs updated in the last 24 hours. The dominant theme is **v2 migration fallout**: legacy `config.json` being silently skipped, credential schema breakage, model picker behavior changes, and several provider-specific bugs (NVIDIA GLM, MiniMax, Foundry Claude caching) are all being actively triaged. Meanwhile, the desktop client is undergoing significant architectural churn — PR #70567 proposes replacing Electron with "opencode rune," with staged-rollout and fallback infrastructure landing alongside it.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#51241](https://github.com/anomalyco/opencode/issues/51241)** — *Free models fail when `shell`/`read` permissions are denied.* Long-running (since Sept) with 10 comments; denies on permissions break free-tier models entirely. Still reproduced on v2.0.16 — [OPEN].
2. **[#66110](https://github.com/anomalyco/opencode/issues/66110)** — *v2 new session sometimes gets default `big-pickle` instead of configured model.* A config-trust bug where the title still uses the configured model, masking the misroute. 7 comments — [OPEN].
3. **[#56804](https://github.com/anomalyco/opencode/issues/56804)** — *Background shell job stuck "running" after process death.* Daemon never finalizes dead jobs; UI shows "1 running" for 7+ hours with no way to clear. 7 comments — [OPEN].
4. **[#70550](https://github.com/anomalyco/opencode/issues/70550)** — *Desktop: unreachable password-protected remote exhausts Chromium loader limit.* An offline remote server causes **all** fetches (including the local sidecar) to fail after ~2h. Filed today with 6 comments.
5. **[#50585](https://github.com/anomalyco/opencode/issues/50585)** — *[FEATURE] Session tags for cross-project organization.* Sessions only group by working directory; 2 👍 and 6 comments — [OPEN].
6. **[#67284](https://github.com/anomalyco/opencode/issues/67284)** — *`home_memory` maintenance can send private home-folder data to free data-retaining models.* A privacy concern: transcripts are sent to `opencode/seaglass-alpha-free`, which retains data. 2 👍.
7. **[#70552](https://github.com/anomalyco/opencode/issues/70552)** — *Model Picker following other clients is NOT a "feature."* Strong user pushback on cross-client model sync disrupting per-task agent/model workflows — [OPEN].
8. **[#70569](https://github.com/anomalyco/opencode/issues/70569)** — *v2 silently skips legacy global `config.json` on upgrade.* Custom providers disappear from the model list after v1.19.6 → v2.5.1 upgrade. Filed today, already has a fix PR — [OPEN].
9. **[#70531](https://github.com/anomalyco/opencode/issues/70531)** — *NVIDIA NIM GLM models ignore catalog reasoning efforts.* Hardcoded `none`/`thinking` toggle overrides catalog-declared reasoning support; both variants are non-functional. Fix PR already open — [OPEN].
10. **[#70546](https://github.com/anomalyco/opencode/issues/70546)** — *Continuous polling of `~/.claude/ide` ignores `OPENCODE_DISABLE_CLAUDE_CODE=1`.* Environment flags verified but ignored; a privacy/behavioral regression on Windows — [OPEN].

Also notable: [#70000](https://github.com/anomalyco/opencode/issues/70000) (ECONNRESET under proxy, closed), [#70489](https://github.com/anomalyco/opencode/issues/70489) (legacy credential row breaks `/api/model`).

## 4. Key PR Progress

1. **[#70570](https://github.com/anomalyco/opencode/pull/70570)** — `fix(core): load legacy global config.json from V1` — directly closes #70569, restoring V1 config discovery names.
2. **[#70567](https://github.com/anomalyco/opencode/pull/70567)** — `delete electron and welcome opencode rune` — imports `opencode-rune` history into `packages/desktop/` as a merge commit. Landmark architectural shift; requires fast-forward/merge-commit (no squash).
3. **[#70558](https://github.com/anomalyco/opencode/pull/70558)** — `feat(update): stage desktop upgrades without delaying engines behind the rollout` — prepares update service for Electron→Rune staged rollout.
4. **[#70557](https://github.com/anomalyco/opencode/pull/70557)** — `feat(site): add legacy Electron (v2.5.1) fallback link on desktop download` — hold-merge fallback for the Rune transition.
5. **[#70532](https://github.com/anomalyco/opencode/pull/70532)** — `fix(core): use catalog reasoning efforts for NVIDIA GLM models` — removes hardcoded toggle, closes #70531.
6. **[#70548](https://github.com/anomalyco/opencode/pull/70548)** — `fix(ai): enable Foundry Claude prompt caching` — supersedes #66686, closing a long-standing Azure caching gap (#62546).
7. **[#70551](https://github.com/anomalyco/opencode/pull/70551)** — `fix: back off retries to unreachable servers` — addresses #70550's Chromium loader exhaustion.
8. **[#63637](https://github.com/anomalyco/opencode/pull/63637)** — `feat: add an advisor tool the session model can consult` — closes #63631; lets the session model query a second user-selected model for a second opinion.
9. **[#70544](https://github.com/anomalyco/opencode/pull/70544)** — `feat(core): add monitor, shell_output and task ledger tools` — three new built-in tools (background command monitoring, shell output streaming, task ledger).
10. **[#70553](https://github.com/anomalyco/opencode/pull/70553)** — `fix(cli-rs): skip region-restricted Go models after subscribing` — ports the terminal fix from #70524 to the native TUI.

Honorable mentions: [#70564](https://github.com/anomalyco/opencode/pull/70564) (plugin load error naming), [#70559](https://github.com/anomalyco/opencode/pull/70559) (pairing token redemption endpoint), [#70568](https://github.com/anomalyco/opencode/pull/70568) (close-other/all tab commands).

## 5. Hot Discussions

No separate discussion data was provided for this digest period.

## 6. Feature Request Trends

Distilled from the issue tracker:

- **Session organization & lifecycle**: session tags across projects ([#50585](https://github.com/anomalyco/opencode/issues/50585)), auto-regenerating titles ([#69905](https://github.com/anomalyco/opencode/issues/69905)), restoring archived sessions to sidebar ([#70127](https://github.com/anomalyco/opencode/issues/70127)).
- **Model routing & roles**: reusable model roles with ordered fallbacks ([#70130](https://github.com/anomalyco/opencode/issues/70130)), a models/routing side panel with cost-tier profiles ([#70545](https://github.com/anomalyco/opencode/issues/70545)), and an advisor tool for consulting a second model ([#63631](https://github.com/anomalyco/opencode/issues/63631)).
- **Desktop UX parity**: maximize/restore panes ([#48661](https://github.com/anomalyco/opencode/issues/48661)), fullscreen inline video ([#70366](https://github.com/anomalyco/opencode/issues/70366)), installer path customization ([#41121](https://github.com/anomalyco/opencode/issues/41121)).
- **TUI ergonomics**: close other/all tabs, mid-prompt skill mentions (PR #63562).

## 7. Developer Pain Points

- **v1 → v2 config migration silently breaks setups**: legacy `config.json` skipped ([#70569](https://github.com/anomalyco/opencode/issues/70569)), undecodable credential rows crash the model/provider API ([#70489](https://github.com/anomalyco/opencode/issues/70489)).
- **Permission settings break free models** ([#51241](https://github.com/anomalyco/opencode/issues/51241)) — denies on `shell`/`read` produce hard failures rather than graceful degradation.
- **Unstoppable/phantom background processes**: stuck shell jobs ([#56804](https://github.com/anomalyco/opencode/issues/56804)), multi-tool-call turns stuck "busy" ([#36804](https://github.com/anomalyco/opencode/issues/36804)).
- **Provider-specific reasoning/params ignored**: NVIDIA GLM ([#70531](https://github.com/anomalyco/opencode/issues/70531)), MiniMax crashes ([#70477](https://github.com/anomalyco/opencode/issues/70477)), Responses image `detail` ([#59404](https://github.com/anomalyco/opencode/issues/59404)).
- **Desktop performance & networking fragility**: tab-switch renderer freezes ([#70495](https://github.com/anomalyco/opencode/issues/70495)), remote-server fetch exhaustion ([#70550](https://github.com/anomalyco/opencode/issues/70550)).
- **Inaccurate diff viewer**: wrong git diffs, line counts, and "before" pane showing modified code ([#70506](https://github.com/anomalyco/opencode/issues/70506)).
- **Privacy expectations vs. defaults**: home-memory transcripts to data-retaining free models ([#67284](https://github.com/anomalyco/opencode/issues/67284)), forced Claude IDE polling ([#70546](https://github.com/anomalyco/opencode/issues/70546)).

---

*Digest compiled from 50 issues and 50 PRs updated 2026-12-13. No releases or standalone discussions in scope.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-13

## 1. Today's Highlights

Today's activity is dominated by a large wave of TUI/rendering performance work from contributor `petrroll`, landing fixes for long-session CPU saturation, fullscreen redraw storms, and editor layout caching. On the reliability side, `openai-codex` connection hangs remain the single hottest thread (#4945, 88 comments), while `google-ai-ultra` cache-miss behavior (#12965) is escalating as a p0. No new releases were published in the last 24 hours.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#4945 — openai-codex Connection Reliability Issues** ([link](https://github.com/earendil-works/pi/issues/4945)) — `gpt-5.5` sessions intermittently hang on `Working...` with no stream, tool call, or error; only Escape recovers. With 88 comments and 35 👍, this is the most active and highest-signal reliability thread in the repo.

2. **#7730 — High CPU usage on macOS with long sessions** ([link](https://github.com/earendil-works/pi/issues/7730)) — CPU swinging between 50–110% with 600–800 MB memory, correlated with session length. Closed, but it's the anchor issue that spawned today's large batch of rendering PRs.

3. **#9549 — Large transcripts re-render every frame** ([link](https://github.com/earendil-works/pi/issues/9549)) — Every resize re-emits the full transcript, saturating a core. Notable for being a bot-drafted, human-verified repro using `pi -ne`, which cleanly isolates it to core rather than extensions.

4. **#6665 — TUI pins a core while streaming** ([link](https://github.com/earendil-works/pi/issues/6665)) — Uncached `Intl.Segmenter` grapheme segmentation plus per-chunk Markdown rebuild. Root-cause analysis here directly informed PR #13056.

5. **#5886 — AgentSession settlement/continuation lifecycle bugs** ([link](https://github.com/earendil-works/pi/issues/5886)) — Meta-issue from `mitsuhiko` tracking the recurring class of post-run logic bugs where the agent continues from an inconsistent transcript tail. Important as a structural fix target rather than a single bug.

6. **#12965 — google-ai-ultra prompt cache misses (~46% hit rate)** ([link](https://github.com/earendil-works/pi/issues/12965)) — p0, in-progress. Frequent 0% cache misses on single-account sessions directly translate into cost and latency regressions for Google subscribers.

7. **#12076 — Compaction silently ends tool loops instead of compacting** ([link](https://github.com/earendil-works/pi/issues/12076)) — Near the context limit, Pi retries compaction until the loop dies silently. Reproducible on vLLM; a serious correctness issue for self-hosted users.

8. **#9410 — Escape during streaming freezes TUI ~60s** ([link](https://github.com/earendil-works/pi/issues/9410)) — Interrupting a large-context session (~465k tokens) locks the CLI for nearly a minute. Compounds the pain in #4945, where Escape is the only recovery path.

9. **#11692 — OAuth refresh token lost during startup catalog refresh** ([link](https://github.com/earendil-works/pi/issues/11692)) — `invalid_grant` repeatedly kills ChatGPT sign-in when an RPC process is stopped mid-refresh. p0; painful because `/login` only temporarily fixes it.

10. **#13038 — `pi --help` executes credential commands before printing usage** ([link](https://github.com/earendil-works/pi/issues/13038)) — A shell-command credential in `auth.json` (e.g. `pkexec`) runs on `--help`. Security-relevant footgun with fast maintainer attention.

Also worth tracking: **#12466** (ChatGPT sign-in lists 36/47 unsupported models) and **#10380** (`read` tool emits negative/fractional continuation offsets from unvalidated `limit`).

## 4. Key PR Progress

1. **#13060 — Stop unchanged components from costing work every frame** ([link](https://github.com/earendil-works/pi/pull/13060)) — Eliminates per-frame array rebuilds and joins for unchanged transcript components. Core fix for #7730/#9549.

2. **#13064 — Join nested plain containers once, at the outermost container** ([link](https://github.com/earendil-works/pi/pull/13064)) — Avoids re-copying the joined line array at every container level during streaming.

3. **#13053 — Space out expensive content frames by recent cost** ([link](https://github.com/earendil-works/pi/pull/13053)) — Adaptive frame pacing so 16 ms ticks don't overrun on heavy transcripts. Measured against a 30 KB streaming Markdown answer.

4. **#13061 — Stop Box sampling its background on every frame** ([link](https://github.com/earendil-works/pi/pull/13061)) — Every tool row is a `Box`; caching `bgFn` output removes per-frame work across the whole transcript.

5. **#13056 — Skip the Mermaid lex for text without a Mermaid block** ([link](https://github.com/earendil-works/pi/pull/13056)) — Avoids running `marked.lexer()` over the entire message before checking for Mermaid. Direct follow-up to #6665.

6. **#13054 — Share one cached editor layout between cursor movement and rendering** ([link](https://github.com/earendil-works/pi/pull/13054)) — Fixes #8029; previously every keypress re-wrapped the entire prompt buffer (1650 ms per arrow key at ~7000 lines).

7. **#13059 — Keep at most 1,000 undo steps in Editor and Input** ([link](https://github.com/earendil-works/pi/pull/13059)) — Bounds `structuredClone`-per-keystroke memory growth on large prompts.

8. **#13052 — Start the client's silence check after hello** ([link](https://github.com/earendil-works/pi/pull/13052)) — Fixes #12648; daemons taking 30–60 s to start no longer time out spuriously.

9. **#13042 — Fit extension selectors to terminal height** ([link](https://github.com/earendil-works/pi/pull/13042)) — Budgets option windows from terminal height instead of hardcoding ten options; helps split-pane setups.

10. **#13047 — Attribute blocked npm updates to min-release-age/before** ([link](https://github.com/earendil-works/pi/pull/13047)) — Correctly names the active npm config filter instead of blaming stale registry metadata.

Also landed: **#13058** (CI fix after models.dev dropped `gpt-5` variants), **#13055** (Windows `Connection close` test fix), and the paired `@`-completion PRs **#13028 / #13033 / #12759**.

## 5. Hot Discussions

**Show and tell**

- **#13049 — VayliAI: automatic model & thinking-level routing for Pi** ([link](https://github.com/earendil-works/pi/discussions/13049)) — Provider-neutral router that downgrades simple edits off flagship models to control cost. 3 👍; author discloses it's their own product.
- **#13071 — Reviewing a live Pi terminal session and its Git diff side by side with Inspire** ([link](https://github.com/earendil-works/pi/discussions/13071)) — Browser-based session review with "Take over" mid-task; includes a 52-second demo.
- **#13063 — Reading and continuing Pi sessions from another MCP client** ([link](https://github.com/earendil-works/pi/discussions/13063)) — `pi-mcp-bridge` exposes native sessions as an MCP server, enabling editor-side session queries.

## 6. Feature Request Trends

- **Cost-aware model routing and caching** — VayliAI (#13049), independent provider session IDs for prompt-cache preservation (#12307), and Google cache-miss tracking (#12965) all point at the same demand: don't burn flagship tokens or cache hits unnecessarily.
- **Deeper session interop** — MCP bridge (#13063), browser takeover (#13071), and session ID decoupling (#12307) show growing appetite for Pi sessions as a portable, inspectable artifact.
- **New model support** — Persistent reasoning for GPT-6.3 Astra (#13065) and broader ChatGPT sign-in model correctness (#12466).
- **Config ergonomics** — Comments in `settings.json`/`auth.json` (#1316) remains a small but persistently upvoted ask (7 👍).
- **Bounded automatic retries** — #13050/#8111 propose capping length-truncated tool-call retries, a targeted agent-loop hardening request.

## 7. Developer Pain Points

- **Long-session TUI performance is the dominant theme.** Issues #7730, #9549, #6665, #8029, #9255, and #9410 all describe the same family of symptoms: CPU pinned, frames dropping, arrow keys lagging, redraw storms on resize, and freezes on interrupt. Today's PR batch (#13053–#13064) is the first coordinated response.
- **Provider reliability and hangs.** `openai-codex` (#4945), `google-ai-ultra` cache misses (#12965) and malformed-response retries (#12987), and mistral's absolute-vs-idle timeout bug (#10609) collectively show that streaming/turn-lifecycle handling across providers remains the weakest link.
- **Compaction and transcript-tail correctness.** #5886 and #12076 describe agents continuing or dying from inconsistent transcripts near context limits — a correctness class, not a cosmetic one.
- **Auth and credential lifecycle fragility.** OAuth refresh token loss (#11692), credential commands executed by `--help` (#13038), and SSH passphrase prompts over the TUI (#8417) form a recurring auth/security cluster.
- **Terminal input inconsistencies.** Shift+Enter behavior on Windows Terminal (#7175) and GNOME Terminal (#10529) keeps resurfacing; both are currently marked no-action but continue to draw user reports.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-13

## 1. Today's Highlights

The project remains in a heavy firefighting cycle: **50 issues were updated in the last 24 hours**, and the overwhelming majority are CI failure reports auto-filed by `qwen-code-dev-bot` and `qwen-code-review-bot`. The single most active thread, Issue #14724, has now reached **714 comments** — a long-lived CI gate failure with no resolution. Meanwhile, substantive engineering work continues on the Managed Agent stack, with a cluster of new design proposals around boot leases, checkpoint restore, and SQL cost reduction.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **#14724 [OPEN] Main CI failed: Managed Agent gate — no test identified** — 714 comments. The de facto flagship of CI noise; open since mid-October with an `autofix/skip` label and still active. [Link](https://github.com/QwenLM/qwen-code/issues/14724)

2. **#19676 [CLOSED] TS-file-size-ratchet CI failure** — 91 comments. A good example of the new "provisional" failure reporting being self-corrected; closed same day. [Link](https://github.com/QwenLM/qwen-code/issues/19676)

3. **#20256 [CLOSED] [P0] Main CI broken: `acp-bridge` references undefined `sessionStatsCache` after #20218** — A real P0 regression traced to a specific merge, showing the PR bot's ability to catch genuine breakage. [Link](https://github.com/QwenLM/qwen-code/issues/20256)

4. **#19386 [OPEN] tracking(managed-agent): align Managed Agent `/acp` protocol with Daemon `/acp`** — Proposes unifying two diverging ACP implementations (`packages/managed-agent-server` vs. the Daemon endpoint). Protocol unification is the central architectural theme this week. [Link](https://github.com/QwenLM/qwen-code/issues/19386)

5. **#17383 [OPEN] [P2] Managed Runtime Broker: session stuck in `RECOVERY_BLOCKED`, no recovery path** — Reports a permanent dead-end state after provisioning timeout with no user-facing escape hatch. [Link](https://github.com/QwenLM/qwen-code/issues/17383)

6. **#16320 [OPEN] [P2] Control-plane SQL per resident Session grows with Session count and history length** — Companion to the earlier memory-scaling issue; flags DB work as the real bottleneck for resident session scaling. [Link](https://github.com/QwenLM/qwen-code/issues/16320)

7. **#20068 [OPEN] [P2] proposal(serve): Hosted Session restore from a checkpoint and journal tail** — Design for cold restore from a verified recovery checkpoint plus journal tail replay. [Link](https://github.com/QwenLM/qwen-code/issues/20068)

8. **#20195 [OPEN] [P2] Session stuck in `DELETING` after external Worker provisioning timeout** — Fresh reproduction of the Broker provisioning failure family, this time on the delete path. [Link](https://github.com/QwenLM/qwen-code/issues/20195)

9. **#20215 [OPEN] [P2] proposal(managed-agent): trim fixed SQL cost of the Java ↔ Hosted Harness channel** — Quantifies per-Turn Java→Harness exchange (~12 SQL ops implied) and proposes reduction; follows #19733. [Link](https://github.com/QwenLM/qwen-code/issues/20215)

10. **#18966 [OPEN] [P2] Mobile MCP enables PostHog telemetry when `MOBILEMCP_ENABLE_TELEMETRY` is `0` or `false`** — A clean, high-signal privacy bug: the check is non-empty-string based, so explicit opt-out values actually enable telemetry, contradicting the README. [Link](https://github.com/QwenLM/qwen-code/issues/18966)

## 4. Key PR Progress

1. **#20253 [OPEN] fix(managed-agent): retry the first external Workspace lease** — Adds a recheck action for a shared external Workspace Worker before its first lease, unblocking stuck provisioning. [Link](https://github.com/QwenLM/qwen-code/pull/20253)

2. **#19964 [OPEN] feat(daemon): hooks management API, hot-reload broadcast, and Web Shell management UI** — Turns the Web Shell hooks dialog from read-only into a management surface with daemon APIs and settings-scope display. [Link](https://github.com/QwenLM/qwen-code/pull/19964)

3. **#20187 [CLOSED] feat(core): serve skill listing on demand with a names-only startup tier** — New `skills.listing` setting (default `'names'`) trims the session-start `<available_skills>` snapshot and makes descriptions discoverable via a read-only query. [Link](https://github.com/QwenLM/qwen-code/pull/20187)

4. **#20300 [OPEN] feat(web-shell): expand artifact downloads across previews, snapshots, and Managed fallback** — Consistent, bounded downloads for every artifact type with safe readable bytes. [Link](https://github.com/QwenLM/qwen-code/pull/20300)

5. **#20266 [OPEN] fix(core): preserve numeric precision when editing notebooks** — Keeps original JSON number representations stable by tracking affected object/key pairs across cell insertion/deletion. [Link](https://github.com/QwenLM/qwen-code/pull/20266)

6. **#20183 [OPEN] feat(managed-agent): add authorized session usage and timing rollups** — Opt-in usage/timing rollups plus per-tool execution samples and estimated overlap for agent activity. [Link](https://github.com/QwenLM/qwen-code/pull/20183)

7. **#20220 [OPEN] feat(web-shell): reuse the daemon trajectory panel for Managed sessions** — Reuses the existing trajectory panel for Managed Agent sessions instead of a parallel implementation; part of the Managed/Daemon right-panel unification. [Link](https://github.com/QwenLM/qwen-code/pull/20220)

8. **#20302 [OPEN] feat(web-shell): relay remote markdown images through a same-origin daemon proxy** — New authenticated `GET /image-proxy?url=…` with server-side fetch and SSRF guards. [Link](https://github.com/QwenLM/qwen-code/pull/20302)

9. **#20269 [OPEN] perf(autofix-pr): cut GitHub API calls with local auth, two-stage gate probe, idle backoff, batched reply rechecks** — Slice 1/3 of an `/autofix-pr` performance stack aimed at the bot infrastructure itself. [Link](https://github.com/QwenLM/qwen-code/pull/20269)

10. **#17326 [OPEN] fix(ci): honor GitHub runner registration retry deadlines** — Correctly respects `Retry-After` and primary quota resets when GitHub rate-limits JIT runner registration. [Link](https://github.com/QwenLM/qwen-code/pull/17326)

## 5. Hot Discussions

No Discussion data was provided; this section is omitted.

## 6. Feature Request Trends

- **Protocol unification**: The most visible architectural direction is aligning Managed Agent `/acp` with Daemon `/acp` (#19386, #20068, #20220, #20197), collapsing two parallel right-panel and session-control implementations into one.
- **Session lifecycle recoverability**: Repeated requests for user-accessible recovery paths from terminal states (`RECOVERY_BLOCKED` #17383, `DELETING` #20195) and checkpoint-based cold restore (#20068).
- **Per-session opt-outs**: #20297 asks for per-session opt-out of automatic long-term memory reads/writes while preserving `QWEN.md` and resumability.
- **Modularization for performance**: #19608 proposes splitting the monolithic native session scanner into a modular Cargo project and adding a persistent daemon worker.
- **Progressive disclosure of context**: #20187's names-only skill listing is a concrete example of a broader trend toward tiered context loading to reduce startup token cost.

## 7. Developer Pain Points

- **CI noise dominates the tracker.** Of 50 issues updated in 24h, roughly a dozen are auto-filed CI failure reports; several carry the self-defeating "Provisional" banner admitting the failure may already be superseded. The 714-comment #14724 is the emblem of this.
- **Silent failures with no diagnostics.** #19462 (worktree session creation → HTTP 500 with no error line in any log) and #17383 (provisioning timeout → permanent `RECOVERY_BLOCKED`) capture a recurring complaint: failure states exist but operators have no way to inspect or escape them.
- **Test flakiness treated as a first-class workload.** `qwen-code-review-bot` filed multiple `deflake:` issues (#19909, #20301, #20148) with explicit instructions not to stabilize tests that fail deterministically — evidence of an ongoing effort to separate real bugs from nondeterminism.
- **Control-plane scaling costs.** #16320 and #20215 both point at per-session SQL overhead as the limiting factor for resident session growth, not memory — an inversion of the usual assumption.
- **Opt-out semantics violated.** #18966 shows telemetry opt-out values being inverted by a non-empty-string check — a small bug with outsized trust implications.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*