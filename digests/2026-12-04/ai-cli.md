# AI CLI Tools Community Digest 2026-12-04

> Generated: 2026-12-03 20:57 UTC | Tools covered: 7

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
**Data as of 2026-12-04 | Sources: GitHub community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI tooling landscape in late 2026 is defined by rapid iteration cycles paired with a consistent trust deficit: every major tool shipped releases in the last 24 hours (ten alpha tags for Codex, patch releases for Claude Code and Copilot CLI, nightly fixes for Gemini CLI), yet community attention is overwhelmingly captured by reliability and correctness complaints rather than new features. Recurring themes cut across vendors — rate-limit accounting opacity, silent server-side changes, MCP session/OAuth lifecycle fragility, and agent orchestration failure modes that misreport success or hang indefinitely. Differentiation is now occurring less on model quality and more on **enterprise governance** (data retention, memory controls, sandbox enforcement), **agent observability** (usage attribution, subagent status), and **platform parity** (Windows/Linux edge cases repeatedly dominating trackers). A growing ecosystem of community-built tooling — session meshes, token attribution CLIs, voice layers — signals that first-party tooling has real gaps in cross-session coordination and usage transparency.

---

## 2. Activity Comparison

| Tool | Issues Activity | PR Activity | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | Very high — top issues 20–70 comments, multiple 90–160 👍 threads | 0 updated (none reported) | N/A (not provided) | v2.1.336 & v2.1.335 patch releases (enterprise settings, `mcp add --web`) |
| **OpenAI Codex** | High — top issues 16–42 comments; Windows cluster dominant | Very high — ~20+ PRs, majority from `copyberry[bot]` refactor sweep | Active — 1 Ideas, 1 Q&A, 7+ Show-and-tell | 10 alpha prereleases (0.175.0-alpha.16→.25); no stable |
| **Gemini CLI** | Moderate — top issues 4–14 comments; agent-subsystem heavy | High — 10+ PRs including multiple security fixes | N/A (not provided) | v0.73.0-nightly + cherry-picks to preview (0.73.0-preview.3) and stable (0.72.1) |
| **GitHub Copilot CLI** | Moderate — 6–10 comments on top threads | 0 updated (none reported) | N/A (not provided) | v1.0.121-0 (HTTPS ZIP plugin installs, unified `/settings`) + v1.0.120 series |
| **OpenCode** | High — top issues 16–26 comments; fresh v2.4.4 regression spike | High — 10+ PRs, many closing same-day regressions | N/A (not provided) | v2.4.4 (plugin HTTP response interception) |
| **Pi** | Moderate-high — 41 updates/24h; top issues 5–10 comments | Moderate — ~7 PRs, several in-progress | Minimal — 1 Show-and-tell | v1.8.0 (stateless MCP 2026-07-28); schema URL fixed same-day |
| **Qwen Code** | Very high volume, low signal — 7 of top 10 are automated CI-failure reports (44–138 comments) | High — 10+ PRs including CI unblocking and microVM sandbox work | N/A (not provided) | v0.29.3 + SDK TypeScript v0.1.44; nightly hardening |

> **Note on N/A:** Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code digests report no Discussions data for this window; these are marked N/A rather than inactive. Claude Code and Copilot CLI additionally report zero PR updates in the 24h window — likely reflecting internal review cadence rather than lack of activity.

---

## 3. Shared Feature Directions

The following requirements recur across **three or more** tool communities, indicating genuine ecosystem-level demand rather than vendor-specific noise:

| Direction | Tools Requesting | Specific Needs |
|---|---|---|
| **Usage/cost transparency & attribution** | Claude Code (#105240), Codex (#33685, #2251, `tokenpenny`), OpenCode (#68057), Pi (#12803, #12807) | Per-branch token attribution, honest quota accounting, no silent weekly-limit drain, explainable compaction costs |
| **MCP lifecycle reliability** | Copilot CLI (#4695, #5651, #5636), OpenCode (#66577, #53226), Pi (#12798), Claude Code (#113617), Gemini CLI (#30391) | OAuth token reuse across sessions, server-down resilience, slow-start tolerance, token scoping to issuing URL |
| **Agent/subagent observability** | Gemini CLI (#22323, #22598, #21763), Pi (#11071), Codex (session-mesh tooling), Claude Code (#102214) | Honest status reporting, shareable trajectories, typed failure metadata, cross-session coordination |
| **Project/session organization in UI** | OpenCode (#55446), Codex (#56507, #49741), Claude Code (#88516, #112486) | Group sessions by project, separate Codex/ChatGPT sidebars, tokenized session-history search |
| **Permission/approval UX hardening** | OpenCode (#38526, #68056, #68040), Copilot CLI (#5655), Codex (#65563, #65339), Gemini CLI (#30478) | FIFO-queued prompts, syntax-highlighted long commands, scoped approvals, approval-regression testing |
| **Sandbox & network enforcement correctness** | Codex (#53278, #56663, #61788), Copilot CLI (#5662), Gemini CLI (#19873), Qwen Code (#18858) | Network toggles honored, Windows sandbox parity, policy-bound queue submissions, isolated `/verify-pr` |
| **Windows/platform parity** | Codex (largest cluster), OpenCode (#52266), Copilot CLI (#5662), Pi (#11854), Claude Code (Desktop notifications) | No console-flash spawns, working relaunch, orphan process cleanup, sandbox + shell integration |
| **Enterprise memory/governance controls** | Copilot CLI (#1719, #2930), Claude Code (#59248), Gemini CLI (#18397) | Admin deletion/audit of repo-wide memory, local-only memory, per-workspace policy scoping, retention opt-in |

---

## 4. Differentiation Analysis

**Target users & positioning:**

- **Claude Code** — Enterprise-forward, with the deepest admin/console integration (managed hooks, custom Bedrock/GCP base URLs) but the sharpest trust backlash around **data retention** (#59248) and **issue-triage automation** (#87647, 159 👍). Targets orgs willing to trade transparency for managed control.
- **OpenAI Codex** — Broadest surface area (CLI + Windows Desktop + ChatGPT Web + Computer Use), heaviest investment in **multi-model and multi-agent infrastructure** (per-model tool catalogs, Guardian reviewer forks, Apps MCP). Alpha cadence (10 tags/24h) suggests the fastest-moving engineering org, but Windows sandbox unreliability is the single largest complaint cluster in the entire ecosystem.
- **Gemini CLI** — Most **security-conscious PR stream** this cycle (SSRF fix, MCP token binding, tool-approval binding) and strongest alignment with sandboxed shell-native agents (design proposal #19873). Targets developers comfortable with a research-forward, AST-aware roadmap.
- **GitHub Copilot CLI** — Enterprise/CI-focused with the most mature **supply-chain story** (HTTPS ZIP plugin installs with SHA-256 verification) and governance tooling. Weakest on remote MCP OAuth reliability.
- **OpenCode** — Fastest **plugin/extensibility** innovation (`session.http.request` response interception, blob-store attachments) but visibly struggling with **release quality** — v2.4.4 introduced same-day crashes and regressions.
- **Pi** — Provider-breadth specialist (six new hosted providers in flight) targeting power users who run long autonomous sessions; suffers most from **thinking-block fragility** across OpenAI/Anthropic/DeepSeek.
- **Qwen Code** — Smallest Western footprint but aggressive on **sandboxed verification** (bwrap + microVM) and remote session access; CI noise currently obscures its community signal.

**Technical approach divergence:** Codex and Pi lead on multi-agent orchestration; Gemini CLI and Qwen Code lead on isolation/verification infrastructure; Claude Code and Copilot CLI lead on enterprise policy plumbing; OpenCode leads on plugin extensibility.

---

## 5. Community Momentum & Maturity

**Momentum (velocity of iteration + engagement intensity):**

| Tier | Tools | Evidence |
|---|---|---|
| **Fastest iterating** | OpenAI Codex, OpenCode, Qwen Code | 10 alpha tags/24h; same-day regression fix PRs; nightly + microVM work in flight |
| **High engagement, mature cadence** | Claude Code, Gemini CLI | Top issues with 99–159 👍; multiple security PRs landing cleanly |
| **Steady, enterprise-paced** | Copilot CLI, Pi | Weekly-versioned releases with focused feature drops (plugin integrity, MCP protocol) |

**Maturity signals:**

- **Most mature community feedback loops:** Claude Code and Gemini CLI — high-quality, specific, reproducible issues with clear engagement counts.
- **Most mature release discipline:** Copilot CLI — semantic versioning, integrity verification, unified settings.
- **Least mature release quality (despite velocity):** OpenCode — v2.4.4 cited in multiple same-day crash/regression reports; "regression archaeology" (re-reporting of previously fixed issues) noted.
- **Weakest signal-to-noise:** Qwen Code — 7 of top 10 issues are automated CI failures, drowning out genuine P1 bugs (#18631, #18489).

**Community-built tooling as a maturity signal:** Codex's ecosystem (walkie, tokenpenny, DDK Session Mesh) and Pi's (pi-slate TUI) demonstrate that first-party gaps — usage attribution, session coordination, alternative frontends — are large enough to sustain third-party development.

---

## 6. Trend Signals

**For technical decision-makers evaluating AI CLI adoption:**

1. **Data retention is a first-class enterprise blocker.** Claude Code's silent transcript cleanup (#59248) is the highest-engagement issue across all tools. Any vendor without explicit retention opt-in and recovery paths will face procurement friction.

2. **MCP is now the dominant integration surface — and its weakest link.** OAuth lifecycle, token scoping, and server-down resilience recur across five of seven tools. Expect MCP reliability to become a purchasing criterion.

3. **Rate-limit accounting opacity is eroding trust.** Claude Code (#105240), Codex (#33685), and OpenCode (#68057) all report quota anomalies with no explanation. Vendors should treat usage transparency as a trust feature, not a cost center.

4. **Agent orchestration correctness — not capability — is the frontier.** Silent success-on-failure (#22323), indefinite hangs (#21409), and misreported subagent status are the top issues in Gemini CLI and a growing cluster elsewhere. Reliable status signals will differentiate tools more than raw agent capability.

5. **Windows remains the industry's weakest platform.** Codex, OpenCode, Copilot CLI, Pi, and Claude Code all report Windows-specific defects dominating their trackers. Cross-platform parity is an unresolved competitive opportunity.

6. **Silent server-side changes are a trust hazard.** Claude Code's `claude-artifacts` MCP swap (#113617) and DataGrip confirmation removal (#113636) broke unattended workflows without client updates. Versioned, observable rollouts should become a vendor commitment.

7. **Community tooling signals unmet product needs.** Session observability (tokenpenny), multi-session orchestration (DDK), and alternative TUIs (pi-slate) indicate first-party gaps in usage attribution and cross-session coordination — likely candidates for native features in 2027.

8. **Supply-chain security is maturing unevenly.** Copilot CLI's SHA-256-verified plugin installs and Gemini CLI's SSRF/token-binding fixes show leadership; other tools have not yet matched this rigor.

---

*Report compiled from vendor community digests dated 2026-12-04. Comment and reaction counts reflect a single 24-hour window and should be interpreted as directional rather than absolute measures of community sentiment.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-04 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (Most-Discussed PRs)

> Note: The PR dataset shows `Comments: undefined` for all entries (likely an export gap), so ranking below reflects overall community attention signals — recency, update activity, and cross-referencing in Issues.

| Rank | Skill / PR | Functionality | Discussion Highlights | Status |
|------|-----------|---------------|----------------------|--------|
| 1 | **[#1742 — fix(mcp-builder)](https://github.com/anthropics/skills/pull/1742)** | Fixes MCP ≥2.0 breaking change: `streamablehttp_client` → `streamable_http_client`, plus custom HTTP header support | Resolves Issue #1668; API migration pain for MCP integrators | OPEN |
| 2 | **[#1298 — fix(skill-creator): isolate trigger evals](https://github.com/anthropics/skills/pull/1298)** | Fixes false-miss trigger scoring, Windows subprocess pipe failures, runtime error handling | Directly addresses recurring trigger-eval complaints (#556, #1352) | OPEN |
| 3 | **[#1980 — webapp-testing: avoid shell=True](https://github.com/anthropics/skills/pull/1980)** | Removes `shell=True` command injection risk (CWE-78) in `with_server.py` | Security-hardening PR; part of a broader security review wave | OPEN |
| 4 | **[#1245 — notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245)** | Two new skills: Notion spec → task breakdown; resume quantitative auditing | Bundled dual-skill submission; active since June, updated Oct | OPEN |
| 5 | **[#1792 — fix(docx): report LibreOffice timeout as error](https://github.com/anthropics/skills/pull/1792)** | Correctly surfaces `soffice` timeouts and verifies revision-mark removal in output DOCX | Reliability fix for document pipeline | OPEN |
| 6 | **[#1771 — proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Solidity/Rust static analysis + Merkle-proof anchoring on TON blockchain | First Web3/blockchain-focused Skill proposal | OPEN |
| 7 | **[#514 — document-typography](https://github.com/anthropics/skills/pull/514)** | Prevents orphan wraps, widow headers, and numbering misalignment in generated docs | Broad-appeal typographic QC; long-open since March | OPEN |
| 8 | **[#1681 — fix(skill-creator): direct execution support](https://github.com/anthropics/skills/pull/1681)** | Fixes `ModuleNotFoundError` when running `package_skill.py` standalone; updates usage paths | Same author as #1742 — active skill-creator contributor | OPEN |

**Pattern:** The top PRs skew heavily toward **correctness/security fixes to existing official skills** (mcp-builder, skill-creator, webapp-testing, docx) rather than brand-new skills — a sign the ecosystem is entering a hardening phase.

---

## 2. Community Demand Trends (from Issues)

Distilled demand clusters, ranked by comment volume and 👍:

1. **Trust & Distribution Security** — [Issue #492](https://github.com/anthropics/skills/issues/492) (46 comments, the single hottest Issue): community skills distributed under the `anthropic/` namespace enable trust-boundary abuse and permission escalation. Tied to [#189](https://github.com/anthropics/skills/issues/189) (duplicate plugin content, 9👍).
2. **Skill Sharing / Org-Wide Library** — [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8👍): users want a shared skill library or direct share link instead of manual `.skill` file exchange.
3. **Trigger Evaluation Reliability** — [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7👍) and [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments): `run_eval.py` reports 0% trigger rate; parallel workers cross-match UUIDs → false negatives.
4. **Context Budget Efficiency** — [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill eagerly injects ~156k tokens in one tool call; [#1329](https://github.com/anthropics/skills/issues/1329): proposal for `compact-memory` symbolic notation to shrink agent state.
5. **Reasoning/Quality Gates** — [#1385](https://github.com/anthropics/skills/issues/1385) (8 comments): three-gate pipeline (calibration → adversarial review → delivery verification) for output quality.
6. **Skill Authoring Best Practice** — [#202](https://github.com/anthropics/skills/issues/202) (CLOSED): skill-creator reads like human docs, not operational instructions — token-inefficient; [#2064](https://github.com/anthropics/skills/issues/2064): frontmatter descriptions say *what* but not *when to use*.
7. **Data Integrity in Document Skills** — [#2018](https://github.com/anthropics/skills/issues/2018) (invalid XML from `merge_runs.py`), [#1868](https://github.com/anthropics/skills/issues/1868) (gradient off-by-one), [#2013](https://github.com/anthropics/skills/pull/2019) (xlsx external-link false negatives).

**Directional takeaway:** Demand is shifting from *"more skills"* → *"trustworthy, discoverable, token-efficient skills with reliable evals."*

---

## 3. High-Potential Pending Skills (Active PRs, Not Yet Merged)

| PR | Skill | Why It May Land Soon |
|----|-------|---------------------|
| **[#2019 — fix(xlsx)](https://github.com/anthropics/skills/pull/2019)** | Worksheet-scoped defined-name resolution in `external_links_at_risk` | Fixes open Issue #2013; concrete, scoped bug fix |
| **[#1997 — fix(skill-creator): YAML frontmatter parsing](https://github.com/anthropics/skills/pull/1997)** | Correct scalar parsing (quotes, escapes, continuations) | Directly improves description-optimization accuracy |
| **[#1975 / #1976 / #1977 — gerardrecinto trio](https://github.com/anthropics/skills/pull/1975)** | `--cols` validation, textarea/select reporting, `wrapAround()` modulo fix | Three small, clearly-motivated fixes each closing a filed Issue (#1809, #1891, #1897) |
| **[#1950 — docs(claude-api)](https://github.com/anthropics/skills/pull/1950)** | Corrects `pause_turn` guidance for Python SDK ≥1.1.0 | Documentation-only, low merge risk |
| **[#2108 — docs: clarify snapshot status](https://github.com/anthropics/skills/pull/2108)** | Documents export milestones & `~/.claude/skills/synced/` relationship | Governance/clarity PR; aligns with #189/#492 trust concerns |
| **[#1703 — md2video-audio](https://github.com/anthropics/skills/pull/1703)** | Markdown → MP4 with Marp slides + TTS voiceover | Novel creative pipeline; zero-cost positioning |
| **[#1615 — scnet-hpc](https://github.com/anthropics/skills/pull/1615)** | SCNet HPC cluster ops via SSH + Slurm profiles | Niche but well-scoped enterprise/infra use case |
| **[#525 — pyxel](https://github.com/anthropics/skills/pull/525)** | Retro game dev/debug with frame inspection | Long-lived (March) but still updated Nov — persistent author |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is no longer for new Skill categories, but for trust, reliability, and efficiency in the Skills that already exist — secure distribution under the `anthropic/` namespace, accurate trigger evaluation, and token-frugal context injection.**

---

*All links point to `github.com/anthropics/skills`. Report generated for Claude Code ecosystem analysis.*

---

# Claude Code Community Digest — 2026-12-04

## 1. Today's Highlights

Two patch releases landed in the last 24 hours: **v2.1.336** extends enterprise-managed settings (hooks, status line, custom Bedrock/GCP base URLs), while **v2.1.335** adds `claude mcp add --web` for remote MCP connectors and Tab completion across several slash-command arguments. Community attention remains dominated by **#59248** (silent transcript retention cleanup, 69 comments / 49 👍) and **#87647** (mass auto-closure of `has repro` issues, 159 👍), both signaling ongoing trust concerns around data retention and issue triage. No pull requests were updated in the last 24 hours.

---

## 2. Releases

**v2.1.336**
- Enterprise-managed settings from the Anthropic Enterprise Admin Console now apply hooks and a status line in Claude Code, including hooks already saved in the console.
- Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform, and Microsoft (per truncated notes).

**v2.1.335**
- New `claude mcp add --web` command to register a remote MCP server as a claude.ai connector from the terminal (paid plans).
- Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, and `/color` arguments; Enter now executes the selected item in these menus plus `/plugin` and `/config`.

---

## 3. Hot Issues

1. **[#59248](https://github.com/anthropics/claude-code/issues/59248)** — *Silent retention cleanup deletes session transcripts* (OPEN, 69 comments, 49 👍). Users lose the ability to resume or recover transcripts older than the current session with no warning, opt-in, or recovery path. The top-engagement issue today and the clearest data-loss escalation in months.
2. **[#87647](https://github.com/anthropics/claude-code/issues/87647)** — *6k+ `has repro` issues auto-closed since March 2026* (OPEN, 28 comments, 159 👍). Highest 👍 count in the set; reflects sustained frustration with issue lifecycle automation, despite carve-outs for `has repro`/`data-loss`/`high-priority`.
3. **[#38005](https://github.com/anthropics/claude-code/issues/38005)** — *RTL support for Hebrew & Arabic in Desktop/Cowork* (OPEN, 52 comments, 99 👍). Long-running accessibility gap with strong, steady demand; a duplicate (#16814, 84 👍) was closed today, consolidating momentum here.
4. **[#18467](https://github.com/anthropics/claude-code/issues/18467)** — *Personal-account repos invisible in Claude web* (OPEN, 41 comments, 89 👍). Org repos work, personal repos don't — a reproducible GitHub App scoping bug blocking a core web workflow.
5. **[#105240](https://github.com/anthropics/claude-code/issues/105240)** — *Max 5x weekly usage hit 94% in <48h* (OPEN, 21 comments). Sudden usage-accounting spikes since mid-October; cost/quota transparency concern for power users on WSL.
6. **[#38179](https://github.com/anthropics/claude-code/issues/38179)** — *Native Bitbucket integration* (OPEN, 17 comments, 95 👍). Second-highest 👍 in the set; enterprise users want parity beyond GitHub/GitLab.
7. **[#113617](https://github.com/anthropics/claude-code/issues/113617)** — *claude-artifacts MCP replaced built-in ArtifactData server-side* (OPEN, 5 comments). A server-side swap with no client update broke unattended `--bg` writers — a notable silent-rollout regression from 2026-12-02.
8. **[#89812](https://github.com/anthropics/claude-code/issues/89812)** — *Linux Desktop daily re-login (`session_stale_relogin`)* (OPEN, 22 comments). Elevated-auth session expiry forces near-daily sign-ins and double prompts during Cowork folder grants.
9. **[#10621](https://github.com/anthropics/claude-code/issues/10621)** — *Require double ESC in Vim mode to clear Plan Mode message* (OPEN, 30 comments, 31 👍). Small but persistent UX papercut: single ESC destroys in-progress input for Vim users.
10. **[#97368](https://github.com/anthropics/claude-code/issues/97368)** — *Desktop turn-complete notifications fire only intermittently (macOS)* (OPEN, 8 comments). Notification reliability is a recurring desktop theme (see also #100867, #113636).

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (total: 0 items). Nothing to report in this section.

---

## 5. Hot Discussions

No discussion data was provided in this dataset. Section omitted.

---

## 6. Feature Request Trends

- **Code-host expansion beyond GitHub**: Native Bitbucket support ([#38179](https://github.com/anthropics/claude-code/issues/38179), 95 👍), self-hosted Gitea/generic Git hosts for cloud sessions ([#97380](https://github.com/anthropics/claude-code/issues/97380)), and first-class Forgejo/Gitea integration across desktop/CLI/cloud ([#106412](https://github.com/anthropics/claude-code/issues/106412)).
- **Internationalization & accessibility**: RTL rendering for Hebrew/Arabic ([#38005](https://github.com/anthropics/claude-code/issues/38005), [#16814](https://github.com/anthropics/claude-code/issues/16814)).
- **Agent workflow control**: Capture out-of-scope findings as follow-ups instead of asking "should I also fix…?" ([#112120](https://github.com/anthropics/claude-code/issues/112120)); surface remote-control sessions in agent view ([#102214](https://github.com/anthropics/claude-code/issues/102214)).
- **Session/project organization**: Tokenized session-history search ([#88516](https://github.com/anthropics/claude-code/issues/88516)); stacked thread tabs and classic-vs-coordinator project choice ([#112486](https://github.com/anthropics/claude-code/issues/112486), [#112816](https://github.com/anthropics/claude-code/issues/112816)); account-memory opt-out toggle for coordinator projects ([#112801](https://github.com/anthropics/claude-code/issues/112801)).
- **Terminal/TUI ergonomics**: Decouple mouse capture from the fullscreen renderer on macOS Terminal.app ([#90698](https://github.com/anthropics/claude-code/issues/90698)).

---

## 7. Developer Pain Points

- **Data retention and recovery**: Silent transcript cleanup ([#59248](https://github.com/anthropics/claude-code/issues/59248)) is the top complaint — no warning, no opt-in, no recovery.
- **Issue-triage trust deficit**: Mass auto-closure of `has repro` issues ([#87647](https://github.com/anthropics/claude-code/issues/87647), 159 👍) continues to erode confidence in the tracker.
- **Auth/session friction**: Daily re-logins on Linux Desktop ([#89812](https://github.com/anthropics/claude-code/issues/89812)), Android Play Integrity rejections on rooted devices ([#105770](https://github.com/anthropics/claude-code/issues/105770)), and a broken Team appeal flow ([#113768](https://github.com/anthropics/claude-code/issues/113768)).
- **Silent server-side changes**: The `claude-artifacts` MCP swap ([#113617](https://github.com/anthropics/claude-code/issues/113617)) broke unattended workflows without a client update; DataGrip MCP write confirmations vanished post-2026-11-30 ([#113636](https://github.com/anthropics/claude-code/issues/113636)).
- **Usage/cost transparency**: Max 5x quota exhaustion in under 48 hours ([#105240](https://github.com/anthropics/claude-code/issues/105240)) without a clear accounting explanation.
- **Config scoping leakage**: Model/effort picks bleeding across projects in the desktop Code tab ([#97292](https://github.com/anthropics/claude-code/issues/97292)); `permissions.defaultMode` overriding inherited modes ([#113805](https://github.com/anthropics/claude-code/issues/113805)).
- **Notification reliability**: Inconsistent turn-complete notifications on macOS Desktop ([#97368](https://github.com/anthropics/claude-code/issues/97368), [#100867](https://github.com/anthropics/claude-code/issues/100867)).
- **Terminal integration edge cases**: Mouse escape sequences injected as text in browser terminals ([#66289](https://github.com/anthropics/claude-code/issues/66289)); TCP 4-tuple collision stalling streams ([#108016](https://github.com/anthropics/claude-code/issues/108016)).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-04

## 1. Today's Highlights

The repository saw a rapid-fire series of `0.175.0-alpha` releases (alpha.16 through alpha.25) in the last 24 hours, signaling active stabilization work on the next minor version. Windows platform reliability remains the dominant theme across issues — sandbox network enforcement, Computer Use initialization, and session/relaunch bugs dominate the top-commented threads. A large batch of test-refactoring PRs landed, suggesting the team is consolidating configuration test infrastructure ahead of the alpha promotion.

---

## 2. Releases

Ten prerelease tags were published in the last 24 hours, all within the `rust-v0.175.0-alpha` series:

- [rust-v0.175.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.25)
- [rust-v0.175.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.24)
- [rust-v0.175.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.23)
- [rust-v0.175.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.22)
- [rust-v0.175.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.21)
- [rust-v0.175.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.20)
- [rust-v0.175.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.19)
- [rust-v0.175.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.18)
- [rust-v0.175.0-alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.17)
- [rust-v0.175.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.16)

**Note:** Release notes are auto-generated and contain no changelog detail. The high cadence (10 tags/24h) is characteristic of CI-driven alpha iteration rather than user-facing feature drops; no stable release is indicated.

---

## 3. Hot Issues

1. **[#50182](https://github.com/openai/codex/issues/50182) — `codex cloud` fails to discover current Cloud environments** (42 comments, 35 👍)
   The most-engaged issue this cycle. Cloud environment discovery broken on `codex-cli 0.160.0` with ChatGPT auth despite successful token refresh. High reaction count suggests broad reproducibility; likely a backend/CLI contract mismatch.

2. **[#53278](https://github.com/openai/codex/issues/53278) — Windows Desktop applies `networkAccess=false` despite network enabled** (36 comments)
   Sandbox policy not honoring the user's network toggle — a security-adjacent correctness bug. Persistent since October; sustained comment volume indicates it remains unfixed.

3. **[#62722](https://github.com/openai/codex/issues/62722) — Windows quick relaunch fails with "Connection for host ID local not found"** (35 comments, 9 👍)
   Session lifecycle bug in the Microsoft Store build. Blocks the common quit-and-relaunch workflow; notable 👍 ratio for a Windows-specific defect.

4. **[#33685](https://github.com/openai/codex/issues/33685) — Weekly limit draining at old 5-hour rate** (32 comments, 18 👍)
   Rate-limit accounting regression affecting Plus users on GPT-5.5 High. Long-running (since July) with strong community agreement — a billing/trust concern rather than a crash.

5. **[#35659](https://github.com/openai/codex/issues/35659) — Computer Use leaves ScreenCaptureKit stream at ~56 FPS, high WindowServer GPU** (19 comments)
   Resource leak in the macOS Computer Use runtime. Performance/battery impact makes this a quality-of-life blocker for desktop users.

6. **[#63226](https://github.com/openai/codex/issues/63226) — "Temporary limit" error blocks all existing ChatGPT web chats on Pro** (16 comments)
   Cross-surface regression (Web + Pro tier) with a precise incident window (Nov 22–23). Zero 👍 but high comment count — likely users seeking status updates rather than endorsing.

7. **[#41031](https://github.com/openai/codex/issues/41031) — Linux: locked Secret Service keyring makes sessions unusable and hangs exit** (10 comments)
   Auth/keyring integration bug on Fedora/Wayland. Niche but severe — renders CLI unusable in a common Linux desktop configuration.

8. **[#64953](https://github.com/openai/codex/issues/64953) — Desktop ignores mandatory AGENTS.md startup instructions on Windows 11** (8 comments)
   Model-behavior/hooks bug where SessionStart context delivery is verified but instructions are not honored. Directly undermines the AGENTS.md contract developers rely on.

9. **[#49741](https://github.com/openai/codex/issues/49741) — Codex sessions appear in ChatGPT Recents** (8 comments, 7 👍)
   Privacy/UX cross-contamination between Codex and ChatGPT session lists. High 👍 ratio signals strong user preference for separation (reinforced by feature request #56507).

10. **[#65566](https://github.com/openai/codex/issues/65566) — Repeated cyber safety blocks interrupt authorized code reviews** (2 comments, new)
    Fresh report on `codex-cli 0.173.0` with `gpt-6.1-sol`. Part of a growing cluster (#58184, #65309) around safety-check false positives on legitimate security work — worth watching as it affects Pro/dev users.

---

## 4. Key PR Progress

Nearly all PRs in this window are from `copyberry[bot]`, indicating a coordinated automated/refactor sweep by the core team. Notable items:

1. **[#65564](https://github.com/openai/codex/pull/65564) — Per-model overrides of the Code Mode tool catalog format**
   Allows a model to select its own `ALL_TOOLS` format while preserving the runtime default. Directly relevant to multi-model support.

2. **[#65563](https://github.com/openai/codex/pull/65563) — Scope `--approve-for-me` to the initial conversation**
   Fixes a permission bug where the flag leaked into later conversations and forced embedded-server use on fresh launches/forks. Security-relevant.

3. **[#65572](https://github.com/openai/codex/pull/65572) — Show long first WebSocket retry waits**
   Release builds suppressed the first reconnect notice; long server-directed waits left users thinking Codex had hung. UX reliability fix.

4. **[#65570](https://github.com/openai/codex/pull/65570) — Record request authorization denials in turn analytics**
   Distinguishes explicit provider authorization denials from generic HTTP 403 failures — improves diagnostics for auth debugging.

5. **[#65571](https://github.com/openai/codex/pull/65571) — Groundwork for caching web search metadata per turn**
   Introduces experimental v2 records for queries, visited URLs, and result links. Prepares per-turn web-search caching.

6. **[#65560](https://github.com/openai/codex/pull/65560) — Turn milestone on matching direct Apps tool start**
   Emits a `DirectAppsToolStart` watch once per turn for host-owned Apps MCP calls — observability for the Apps integration.

7. **[#65569](https://github.com/openai/codex/pull/65569) — Skip Guardian history checkpoints for reviewer forks**
   Prevents redundant checkpoint writes for trusted Guardian reviewers whose context is already in `replacement_history`.

8. **[#65551](https://github.com/openai/codex/pull/65551) — Preserve hosted multi-agent skill guidance with custom mode hints**
   Fixes loss of the "read the hosted skill first" instruction when multi-agent mode hints are overridden.

9. **[#65531](https://github.com/openai/codex/pull/65531) — Skip guardian history checkpoints in reviewer compaction**
   Companion to #65569 for the compaction path — consistent checkpoint behavior across fork and compaction.

10. **[#65544](https://github.com/openai/codex/pull/65544) — Deduplicate agent and MCP configuration tests** (plus siblings #65575, #65562, #65555, #65554, #65552, #65550, #65545, #65540, #65533)
    A broad test-consolidation sweep: shared `load_base_config` helpers, `test_case` parameterization, and full-TOML round-trip assertions. Not user-facing, but signals the team is hardening config infrastructure before the `0.175.0` promotion.

---

## 5. Hot Discussions

### Ideas
- **[#65339](https://github.com/openai/codex/discussions/65339) — Reusable approval regression tests?**
  Independent researcher (AgentConform) proposes a harness to verify Codex honors approval decisions while preserving unrelated restrictions; reports three reproduced outcomes on Debian with Codex CLI 0.167.0. Relevant to the `--approve-for-me` scoping work in PR #65563.

### Q&A
- **[#24258](https://github.com/openai/codex/discussions/24258) — How does the Codex app with Chrome skill choose a Chrome profile?**
  Multiple profiles lead to apparently random selection; no configuration hook exists. Mirrors issues [#40470](https://github.com/openai/codex/issues/40470) and [#31540](https://github.com/openai/codex/issues/31540) — a recurring, unresolved gap.

### Show and tell
- **[#65489](https://github.com/openai/codex/discussions/65489) — `walkie`**: MIT/Python voice layer that announces which VS Code Codex session is waiting and accepts voice "yes" replies.
- **[#65461](https://github.com/openai/codex/discussions/65461) — `tokenpenny`**: zero-config local CLI (`npx tokenpenny`) that attributes token usage to branch/PR from Codex session logs.
- **[#64655](https://github.com/openai/codex/discussions/64655) — DDK Session Mesh**: peer-to-peer recursive task delegation and one-level review across Codex sessions.
- **[#65497](https://github.com/openai/codex/discussions/65497) — Field report on stabilizing plugin marketplaces** via immutable Git revisions to stop fingerprint churn and Hook re-approval prompts.
- **[#63143](https://github.com/openai/codex/discussions/63143) — Codex Engineering Kit**: seeking 3–5 Windows beta testers (v1.1.0-beta.2).
- **[#65467](https://github.com/openai/codex/discussions/65467) — VS Sports Polls**: browser app built with Codex (F1-themed poll).
- **[#2251](https://github.com/openai/codex/discussions/2251) — Codex usage limits**: long-running thread (57 👍) questioning whether Plus limits match the ChatGPT app's 3000 Thinking/week.
- **[#61788](https://github.com/openai/codex/discussions/61788) — Windows sandbox protection gaps**: 38-scenario security audit across privacy/interaction/system categories.

*(Note: #49920 appears to be unrelated mobile-app marketing spam.)*

### Show and tell (community tooling cluster — worth flagging)
A distinct pattern emerges: **session observability tooling** (`tokenpenny`, `walkie`) and **multi-session orchestration** (`DDK`) are being built because Codex lacks native usage attribution and cross-session coordination. Plugin marketplace stability (#65497) is a second emerging theme.

---

## 6. Feature Request Trends

Distilled from Issues and Discussions, the most-requested directions are:

1. **Deterministic browser/profile targeting** — Repeated requests ([#40470](https://github.com/openai/codex/issues/40470), [#24258](https://github.com/openai/codex/discussions/24258), [#31540](https://github.com/openai/codex/issues/31540)) to explicitly select which Chrome profile/window Codex controls.
2. **Session separation & attribution** — Separate Codex/ChatGPT sidebars ([#56507](https://github.com/openai/codex/issues/56507)), keep Codex out of ChatGPT Recents ([#49741](https://github.com/openai/codex/issues/49741)), and externally attribute token usage per branch (`tokenpenny`).
3. **Policy-bound, immutable permission enforcement** — App Server request for policy-bound queue submissions with read-only enforcement ([#64480](https://github.com/openai/codex/issues/64480)), echoing sandbox concerns in [#61788](https://github.com/openai/codex/discussions/61788).
4. **TUI ergonomics** — Keyboard action to open local Markdown images from alt text ([#65556](https://github.com/openai/codex/issues/65556)) and clipboard forwarding to remote viewers ([#65422](https://github.com/openai/codex/issues/65422)).
5. **Multi-participant messaging integration** — iMessage/RCS group-text support for Dots ([#60448](https://github.com/openai/codex/issues/60448)).
6. **Approval/authorization regression testing** — Community-proposed harness ([#65339](https://github.com/openai/codex/discussions/65339)) for verifying agent permission behavior.

---

## 7. Developer Pain Points

1. **Windows sandbox and permission enforcement is unreliable.** Network access toggles ignored ([#53278](https://github.com/openai/codex/issues/53278)), "Full access" silently downgraded to workspace-write ([#56663](https://github.com/openai/codex/issues/56663)), and a documented security audit of gaps ([#61788](https://github.com/openai/codex/discussions/61788)) make Windows sandboxing the single largest cluster of complaints this cycle.

2. **Unreliable rate-limit accounting.** The weekly limit drains at the old 5-hour rate ([#33685](https://github.com/openai/codex/issues/33685)) and recurring "temporary limit" errors block Pro/Web chat access ([#63226](https://github.com/openai/codex/issues/63226)). Billing-adjacent trust issues with the highest 👍 counts.

3. **Safety-check false positives on legitimate security/code-review work.** Clustered reports ([#58184](https://github.com/openai/codex/issues/58184), [#65309](https://github.com/openai/codex/issues/65309), [#65566](https://github.com/openai/codex/issues/65566)) show `cyber_policy` interruptions disrupting C++ ABI debugging and authorized reviews. The existence of a "Daybreak" broader-access program signals the team is aware but the friction is unresolved.

4. **Resource leaks in Computer Use.** macOS ScreenCaptureKit streams left running at ~56 FPS ([#35659](https://github.com/openai/codex/issues/35659)) and Windows Computer Use failing to enumerate native VCL windows ([#27874](https://github.com/openai/codex/issues/27874), [#64104](https://github.com/openai/codex/issues/64104)) — Computer Use performs well for some apps but is unreliable for others.

5. **Session lifecycle fragility.** Windows quick-relaunch host-ID errors ([#62722](https://github.com/openai/codex/issues/62722)), stale plugin roots after updates ([#57038](https://github.com/openai/codex/issues/57038)), Linux keyring-hangs ([#41031](https://github.com/openai/codex/issues/41031)), and Homebrew upgrade-prompt loops ([#65485](https://github.com/openai/codex/issues/65485), CLOSED) collectively indicate that session start/resume/update paths need hardening.

6. **Instruction-following gaps undermine AGENTS.md.** [#64953](https://github.com/openai/codex/issues/64953) reports verified SessionStart delivery yet ignored startup instructions on Windows 11 — a trust issue for developers who codify rules in AGENTS.md.

7. **MCP/endpoint integration friction.** YNAB OAuth completing but transport closing during initialization ([#64239](https://github.com/openai/codex/issues/64239)) and TLS 1.3-only custom Responses endpoints failing on macOS ([#62501](https://github.com/openai/codex/issues/62501)) point to connectivity edge cases in custom/custom-model setups.

8. **Usage transparency gap.** The popularity of community-built `tokenpenny` and the long-running limits thread ([#2251](https://github.com/openai/codex/discussions/2251)) show developers lack native visibility into where tokens are spent — a clear candidate for a first-party feature.

---

*Digest generated from github.com/openai/codex data as of 2026-12-04. Note: all releases in this window are alpha prereleases with auto-generated notes; treat version numbers as indicative of iteration cadence rather than stable feature delivery.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-04

## Today's Highlights
A quiet nightly cycle centered on a single stability fix: web search now has a time limit and aborts cleanly instead of hanging indefinitely, cherry-picked into both the preview and stable patch channels. Meanwhile, the agent subsystem continues to dominate community attention—subagent turn-limit reporting, generalist-agent hangs, and browser-agent configuration gaps remain the most active threads. The community is also showing growing momentum around AST-aware tooling and security hardening (SSRF, MCP token scoping).

---

## Releases
**v0.73.0-nightly.20261203.gd2d10b90a**
- `fix(core)`: Added a time limit to `google_web_search` and stopped retries on abort — addresses the indefinite hang reported in [#29594](https://github.com/google-gemini/gemini-cli/issues/29594). Previously, a stalled model request or repeated retryable errors could leave the agent stuck on a single tool call for minutes or until user cancellation.
- New contributor: **@sanvisasanapuri** (first contribution via [#30415](https://github.com/google-gemini/gemini-cli/pull/30415)).
- Cherry-picks landed for both preview (`0.73.0-preview.3`, [PR #30598](https://github.com/google-gemini/gemini-cli/pull/30598)) and stable (`0.72.1`, [PR #30593](https://github.com/google-gemini/gemini-cli/pull/30593)).

---

## Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success** (P1, 14 comments, 👍2)
   The `codebase_investigator` subagent reports `status: "success"` / `Termination Reason: "GOAL"` despite hitting its max turn limit before doing any analysis. This silently masks interruptions—a correctness problem for anyone relying on subagent status for orchestration. Top-commented issue of the day.

2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs** (P1, 8 comments, 👍8)
   Any deferral to the generalist agent (even simple folder creation) hangs indefinitely—one user waited an hour. Workaround: instruct the model not to use subagents. Highest 👍 count among issues, indicating broad user impact.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing & post-execution intent routing** (P2, 9 comments)
   A design proposal to exploit Gemini 3's native bash affinity while preserving security/UX. Reflects the maintainer team's strategic interest in sandboxed shell-native agent operation.

4. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini underuses skills and sub-agents** (P2, 7 comments)
   Anecdotal but notable: the model won't invoke custom skills/subagents unless explicitly instructed, even for closely related tasks. Directly undermines the value of the custom-agent ecosystem.

5. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — Assess AST-aware file reads, search, and mapping** (P2, 7 comments)
   EPIC investigating whether AST-aware tools can cut turns, reduce token noise, and improve codebase navigation. A signal of where agent tooling may head next.

6. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent resilience: session takeover & lock recovery** (P3, 6 comments)
   The `BrowserManager` uses fail-fast on locked profiles; users want automatic takeover and orphan-process recovery for persistent sessions.

7. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser agent ignores `settings.json` overrides** (P2, 5 comments)
   `maxTurns` and other config overrides are silently ignored despite `AgentRegistry` merging them correctly—a config-plumbing bug.

8. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) — Model litters workspace with temp scripts** (P2, 4 comments)
   When restricted to shell execution, the model scatters edit scripts across directories, creating cleanup overhead before clean commits.

9. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (P2, 3 comments)
   Tool-count scaling problem: the agent should intelligently scope enabled tools rather than failing outright.

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive agent behavior** (P2, 3 comments, 👍1)
    The model sometimes reaches for `git reset`/`--force` when safer alternatives exist. Safety guardrails request with maintainer attention.

*Also worth noting:* [#22741](https://github.com/google-gemini/gemini-cli/issues/22741) (backgroundable local agents via Ctrl+B) is a small issue with outsized 👍2 signal for a 1-comment thread.

---

## Key PR Progress

1. **[#30477](https://github.com/google-gemini/gemini-cli/pull/30477) — Prevent SSRF via DNS hostnames and redirects**
   Revives #27739: a URL passing initial private-IP checks could redirect (directly or via proxy) to loopback/link-local targets. Significant security hardening for `web-fetch`.

2. **[#30475](https://github.com/google-gemini/gemini-cli/pull/30475) — Bind stored MCP OAuth tokens to issuing server URL** (fixes [#30391](https://github.com/google-gemini/gemini-cli/issues/30391))
   Withholds tokens instead of replaying them when an MCP server URL is repointed to a different origin; prompts re-auth. Closes a token-exfiltration vector.

3. **[#30478](https://github.com/google-gemini/gemini-cli/pull/30478) — Bind MCP tool approvals to tool definitions**
   `ProceedAlways*` approvals were remembered by name only; on `tools/list_changed`, stale approvals silently covered re-registered tools. Fixes an approval-bypass risk.

4. **[#30415](https://github.com/google-gemini/gemini-cli/pull/30415) — Time limit for web search, no retries on abort** (merged, P1)
   The release-driving fix for the web-search hang; see Releases.

5. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597) — Idempotent, batch-gated tool response collapsing**
   Makes `collapseOlderFunctionResponses` idempotent and gates memory-pressure collapsing behind a reclaimable-byte threshold, preserving implicit prompt caching in long sessions.

6. **[#30533](https://github.com/google-gemini/gemini-cli/pull/30533) — Cancel media token counts with the turn**
   Propagates the turn's abort signal into media token-count HTTP requests, letting the CLI stop before model generation.

7. **[#30353](https://github.com/google-gemini/gemini-cli/pull/30353) — Standardize ACP token usage tracking** (closed; fixes [#24280](https://github.com/google-gemini/gemini-cli/issues/24280), [#27985](https://github.com/google-gemini/gemini-cli/issues/27985))
   Preserves `PromptResponse.usage` on cancelled turns so ACP clients don't lose token accounting.

8. **[#30468](https://github.com/google-gemini/gemini-cli/pull/30468) — Match binary assets across all workspace directories in `read_many_files`**
   Regression fix from #30211: explicitly requested images/PDFs/audio in added directories or absolute paths were being skipped.

9. **[#30527](https://github.com/google-gemini/gemini-cli/pull/30527) — Propagate underlying errors in headless MCP diagnostics** (fixes [#30517](https://github.com/google-gemini/gemini-cli/issues/30517))
   Stops suppressing root-cause errors and suggesting interactive `/mcp list` in non-interactive runs.

10. **[#30603](https://github.com/google-gemini/gemini-cli/pull/30603) — Docs: delegating to an external CLI agent**
    Documents `!{...}` shell injection for calling a second terminal agent, covering failure modes (interactive flags blocking injection, unbounded stdout flooding prompts). Notably, no dedicated feature flag—it's the same mechanism as context gathering.

---

## Hot Discussions
No discussion data was provided for this period; this section is omitted.

---

## Feature Request Trends
- **Subagent observability & control**: Shareable subagent trajectories via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), backgroundable agents with Ctrl+B ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), subagent context in `/bug` reports ([#21763](https://github.com/google-gemini/gemini-cli/issues/21763)), and shared memory / parallel subagent collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)).
- **AST-aware code intelligence**: A cluster of investigations ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) targeting precise method-bound reads, token-frugal "Tactful Extraction" ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)), and AST-grep-style search.
- **Persistent task tracking**: Replacing in-context `WriteToDo` with file-based CRUD ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)) to combat context rot.
- **Agent self-awareness**: Accurate knowledge of its own CLI flags, hotkeys, and invocation ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).
- **Per-workspace policy scoping** rather than global-only policy additions ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).

---

## Developer Pain Points
1. **Silent failure modes in agent orchestration** — The top two issues ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323), [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)) are both "looks fine but isn't": success reported on interrupted subagents, and indefinite hangs on generalist deferral. Trust in agent status signals is eroding.
2. **Config that doesn't take effect** — Browser agent ignoring `settings.json` ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)), symlinked agent files not recognized ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)), and tool-count limits producing hard 400s ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) all point to plumbing gaps between user intent and runtime behavior.
3. **Workspace hygiene** — Temp script scatter ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and destructive git operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) create cleanup and safety burdens.
4. **Under-triggering of custom tooling** — Skills and subagents don't self-invoke ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), reducing the payoff of investing in custom agents.
5. **Browser agent reliability on Linux/Wayland** ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) and lock-session fragility ([#22232](https://github.com/google-gemini/gemini-cli/issues/22232)) remain recurring platform-specific friction.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-04

## 1. Today's Highlights

The Copilot CLI team shipped **v1.0.121-0**, bringing HTTPS ZIP-based marketplace plugin installs with optional SHA-256 integrity verification and a unified `/settings`//`config` dashboard. Meanwhile, v1.0.120 expanded extension loading (`--extension-preload`) and blind-evaluation tooling (`--blind` with `--model`). The issue tracker remains highly active, with OAuth/token-refresh reliability for remote MCP servers and session lifecycle problems (stale locks, hung remote switches) dominating community attention.

## 2. Releases

**v1.0.121-0**
- **Added:** Install marketplace plugins from HTTPS ZIP archives, with optional SHA-256 verification — a meaningful step toward supply-chain-aware extension distribution.
- **Improved:** Unified `/settings` and `/config` dashboard across sessions; `/settings theme` and `/config theme` now open a live-preview theme picker. Expandable timeline rows with chevrons.
- 🔗 [Releases](https://github.com/github/copilot-cli/releases)

**v1.0.120 / 1.0.120-1 / 1.0.120-2**
- **Added:** Repeatable `--extension-preload` flag to load trusted Node.js modules before extensions start (local sessions); `--blind` with `--model` to hide model selection during blind evaluations; per-user extension approval scoped across repositories.
- **Fixed:** Duplicate MCP policy warnings on plugin reload overlapping `/cd` directory changes; non-interactive `--remote` now warns on stderr that remote control needs an interactive session; MCP registry-policy server handling.

## 3. Hot Issues

1. **#4805 [CLOSED] — Stale `inuse.<pid>.lock` makes sessions unrevivable** (6 comments). A crashed host leaves a lock that's never reclaimed on open, blocking otherwise-valid session replays. High-impact for anyone relying on session resume. [Link](https://github.com/github/copilot-cli/issues/4805)
2. **#4695 [OPEN] — MCP OAuth tokens not reliably reused across sessions** (6 comments, 👍2). Duplicate cache-key entries force repeated re-auth for HTTP OAuth MCP servers. Community-backed reliability concern. [Link](https://github.com/github/copilot-cli/issues/4695)
3. **#5577 [CLOSED] — Remote CLI session switch hangs with memory leak and auth log storm** (5 comments). Local machine becomes unusable during remote handoff — a severe multi-machine workflow blocker. [Link](https://github.com/github/copilot-cli/issues/5577)
4. **#5651 [OPEN] — Remote MCP servers demand repeated interactive re-sign-in** (1 comment). Persisted OAuth credentials become unreadable; users report re-auth ≥5×/day across all Entra ID–protected servers. [Link](https://github.com/github/copilot-cli/issues/5651)
5. **#5636 [OPEN] — Remote MCP connection closes at access-token expiry** (2 comments). List-change subscription recovery gives up before refresh completes; agent wrongly reports server "down." [Link](https://github.com/github/copilot-cli/issues/5636)
6. **#2930 [OPEN] — Feature Request: Local auto-memory (agent-initiated, no remote storage)** (3 comments, 👍3). Enterprise/org tenants with Copilot Memory disabled have no way to accumulate knowledge. [Link](https://github.com/github/copilot-cli/issues/2930)
7. **#1719 [OPEN] — Admin controls for repo-wide memories (delete/audit)** (👍7, highest reactions shown). Repo-wide agent memories persist for all users with no deletion or governance path — a top enterprise concern. [Link](https://github.com/github/copilot-cli/issues/1719)
8. **#5664 [OPEN] — Final answer hidden; Opus 5.5 `narration` rendered as reasoning** (0 comments). Since 1.0.118, `task_complete` no longer repeats the summary — a serious trust/UX regression in output rendering. [Link](https://github.com/github/copilot-cli/issues/5664)
9. **#5662 [OPEN] — Windows `--sandbox` gives PowerShell open stdin, pathless `rg` blocks indefinitely** (0 comments). Sandbox + shell integration deadlock stalling sessions on Windows. [Link](https://github.com/github/copilot-cli/issues/5662)
10. **#5620 [OPEN] — `edit` tool omitted from model catalog in non-interactive mode** (1 comment). Despite explicit `--available-tools`, the model can't modify files — breaks scripted/CI workflows. [Link](https://github.com/github/copilot-cli/issues/5620)

## 4. Key PR Progress

No pull request data was provided for the last 24h (0 items updated), so this section is omitted.

## 5. Hot Discussions

No Discussions data was provided, so this section is omitted.

## 6. Feature Request Trends

- **Governance & data residency for memory:** Requests for local-only agent memory (#2930) and admin deletion/audit of repo-wide memories (#1719) point to enterprise adoption friction.
- **Configurability of hard-coded defaults:** Voice transcription language (#5226), per-session image cap beyond 50 (#5669, #5111), and restoring full persistent reasoning output (#5666).
- **Observability/extensibility depth:** Skill-level OTel spans (#3725), delivery-context enrichment of native spans (#4967), documented/stable `gen_ai.tool.call.arguments` schema (#5661), and tool call IDs in hook payloads (#5261).
- **Extension/plugin surface consistency:** Secure install (already shipped in 1.0.121), consistent `toolName` across hooks (#5655), and dedicated agent-switch events (#2838).

## 7. Developer Pain Points

- **OAuth/token lifecycle reliability for remote MCP** is the single largest cluster (#4695, #5651, #5636, #5632): repeated re-auth, short-lived token expiry breaking tool availability, and confidential-client secret gaps.
- **Session lifecycle fragility:** Stale locks (#4805), hung remote switches with memory growth (#5577), and silently missed `/every` schedules (#5665).
- **Rendering/output trust:** Hidden final answers (#5664), reasoning blocks that no longer auto-collapse (#5531), and clipboard stripping leading whitespace (#5663).
- **Non-interactive/CI parity gaps:** `edit` missing from the tool catalog (#5620) and remote requiring interactivity (#1.0.120-2 stderr warning) frustrate automation users.
- **Platform-specific sandbox/shell issues** on Windows (#5662) continue to surface as sandbox adoption grows.

---
*Digest compiled 2026-12-04 from github.com/github/copilot-cli. PR and Discussion sections reflect available data (none reported in the 24h window).*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-04

## 1. Today's Highlights

Release **v2.4.4** ships a notable plugin API addition: `session.http.request` hooks can now set `event.response` to intercept and answer model HTTP requests directly, enabling custom gateways, mocks, and request interception. Meanwhile, the issue tracker is dominated by a spike of **v2.4.4 desktop/Windows regressions** (tab persistence, permission modals, terminal environment inheritance) alongside a clustering of **Anthropic-compatible provider bugs** around dropped thinking blocks — several of which already have fix PRs in flight (e.g., #68071).

## 2. Releases

**v2.4.4**
- **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))

> ⚠️ Note: v2.4.4 is also the version cited in multiple fresh crash/regression reports today (see #68012, #67907, #68048).

## 3. Hot Issues

1. **[#55446] Group sidebar sessions by project like Codex Projects view** — [link](https://github.com/anomalyco/opencode/issues/55446) — Top community request today (26 comments, 16 👍). Users want collapsible per-project groups in the session sidebar instead of a flat recency list, matching the Codex app's UX.

2. **[#52266] Windows: every spawned console process flashes a black window** — [link](https://github.com/anomalyco/opencode/issues/52266) — Long-running Windows pain point (16 comments): missing `CREATE_NO_WINDOW` on spawn causes ~1 visible console flash per second from `git.exe` and friends.

3. **[#43039] [v2] Add no-password flag for `opencode2 serve`** — [link](https://github.com/anomalyco/opencode/issues/43039) — High-approval feature request (43 👍): v2 introduced mandatory auth for `serve`, breaking workflows that v1 supported without any flag.

4. **[#68012] Version 2.4.4 crashes on Ubuntu 26.04 (SIGILL on Bun)** — [link](https://github.com/anomalyco/opencode/issues/68012) — Fresh crash-on-startup report inside and outside `bwrap`; a hard blocker for Linux users on v2.4.4.

5. **[#66577] MCP: slow-starting local server fails under default protocol** — [link](https://github.com/anomalyco/opencode/issues/66577) — Regression from 2.4.0: `auto` protocol probes with a 5s budget, then falls back to `initialize` on the same stdio connection, breaking legitimately slow servers.

6. **[#49550] Agent-level `request.body`/`request.settings` never reach the provider** — [link](https://github.com/anomalyco/opencode/issues/49550) — Config is populated and tested but silently dropped on the request path, undermining agent-level provider customization.

7. **[#38526] Improve shell command permission request UX** — [link](https://github.com/anomalyco/opencode/issues/38526) — Long commands render unreadably in permission prompts; a recurring theme echoed by several new desktop issues today.

8. **[#68056] Desktop permission modal replaces the request instead of queueing FIFO** — [link](https://github.com/anomalyco/opencode/issues/68056) — A newly arriving permission request swaps content mid-read; a real safety/UX hazard on Desktop.

9. **[#68013] Desktop terminal inherits `TERM_PROGRAM=WarpTerminal`** — [link](https://github.com/anomalyco/opencode/issues/68013) — Environment leakage from the launching shell breaks prompts (Oh My Posh uses Warp-specific cursor escapes). Good example of PTY inheritance design gaps.

10. **[#68057] DeepSeek v4.1 Flash usage accounting anomaly** — [link](https://github.com/anomalyco/opencode/issues/68057) — Users report monthly usage spiking far beyond 5-hour limits, suggesting a metering/counting bug with Go inference.

## 4. Key PR Progress

1. **[#68071] fix(ai): send unsigned thinking back to GLM and DeepSeek models** — [link](https://github.com/anomalyco/opencode/pull/68071) — Fixes #68060; restores reasoning continuity for Anthropic-compatible gateways returning empty signatures.

2. **[#68067] fix(core): keep MCP skills listed while their server is down** — [link](https://github.com/anomalyco/opencode/pull/68067) — Skills now behave like tools: last-known listing persists across reconnects and mid-session drops.

3. **[#67909] feat(core): store pasted attachments in the blob store and give the agent a path** — [link](https://github.com/anomalyco/opencode/pull/67909) — Pasted/uploaded attachments become real files in the shared blob store, unifies media API, retires SQLite blob table.

4. **[#68068] fix(core): fail an MCP tool call whose reply stream is lost instead of waiting for the deadline** — [link](https://github.com/anomalyco/opencode/pull/68068) — Prevents SSE-stream hang scenarios where the client waited until timeout after a dropped reply.

5. **[#66889] fix(core): hide the subagent tool from sessions at the depth limit** — [link](https://github.com/anomalyco/opencode/pull/66889) — Closes #53356; stops offering `subagent` beyond `experimental.subagent_depth`.

6. **[#67381] fix(core): offer `agent()` and `llm()` only when an implementation is registered** — [link](https://github.com/anomalyco/opencode/pull/67381) — Fixes Code Mode failure when `codemode_agents` was toggled at runtime.

7. **[#68062] fix(schema): accept `compatibility.requireSignature` in model/provider config** — [link](https://github.com/anomalyco/opencode/pull/68062) — Companion fix for #68060, gives users a config escape hatch for signature-required models.

8. **[#68061] feat(tui): syntax highlighting commands in permission prompts** — [link](https://github.com/anomalyco/opencode/pull/68061) — Closes #54700; brings parity with `write`/`edit` tools, improving readability for long commands.

9. **[#68054] fix(app): keep saving persisted stores edited inside a transition** — [link](https://github.com/anomalyco/opencode/pull/68054) — Fixes #68048; desktop tab-strip edits inside `startTransition` now persist correctly.

10. **[#63542] fix(desktop): recover the SSH service when its port is taken** — [link](https://github.com/anomalyco/opencode/pull/63542) — Improves reconnect reliability for dropped SSH sessions (closes #54059, #63815).

## 5. Hot Discussions

No Discussions data was provided in the source — section omitted.

## 6. Feature Request Trends

- **Project/workspace organization in UI** — Grouping sessions by project (#55446) and surfacing workspace/subscription state (#68019) reflect a desire for first-class multi-project navigation.
- **Flexible server authentication** — The high-approval #43039 urges restoring a no-auth mode for `serve`, showing friction from v2's default-on auth.
- **Better file-format coverage** — Drag-and-drop for Office files (.docx/.xlsx) (#27689) signals demand for richer attachment handling beyond code.
- **Permission UX improvements** — Multiple requests (#38526, #68056, #68040) converge on scrollable, syntax-highlighted, FIFO-queued permission prompts.
- **Provider configuration ergonomics** — Requests to prioritize providers from detected env vars (#67207) and to expose custom provider config (#67907) show config friction.
- **TUI ergonomics** — Bounded reasoning previews (#68058) and shell-command highlighting (#54700) aim to keep the transcript readable.

## 7. Developer Pain Points

- **Windows spawn behavior** — Visible console flashes from every spawned process (#52266) remain unfixed across multiple reports.
- **v2.4.x stability on Linux/macOS** — Crashes on Ubuntu 26.04 (#68012), broken AMD provider config (#67907), and duplicate subscription entries (#68019) indicate release quality concerns.
- **Regression archaeology** — Issues like #52266 note "re-report of #22414, #31629," suggesting prior fixes didn't stick or were reverted.
- **MCP lifecycle reliability** — Servers not restarting after transport errors (#53226) and slow-start handshake failures (#66577) disrupt tool availability mid-session.
- **Permission prompt usability** — Long commands filling the window (#68040), modals swapping content (#68056), and sound spam with auto-approve (#48579) collectively degrade the approval workflow.
- **Silent config drops** — Agent-level request config (#49550) and dropped thinking blocks (#68060) both represent cases where user intent is silently ignored at the provider boundary.
- **Session/job state tracking** — Subagent jobs stuck `running` after completion (#67916) and desktop tab persistence failures (#68048) point to state-management edge cases in v2.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-04

## 1. Today's Highlights

Pi v1.8.0 shipped with stateless MCP 2026-07-28 protocol support, but the accompanying `mcp.json` schema URL 404'd and was fixed within hours (#12800). A notable regression landed in the same release: `gemini-2.5-pro` inherited Flash pricing (#12806). The issue tracker stayed hot with 41 updates in 24h, dominated by reasoning/thinking-block handling bugs across OpenAI, Anthropic, and DeepSeek providers.

## 2. Releases

**v1.8.0**
- **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions):** Pi now speaks the stateless MCP revision, working with servers that reject `initialize`, or with any server when `"protocol": "2026-07-28"` is explicitly set.
- New `mcp.json` schema introduced (link initially broken, see #12800).

## 3. Hot Issues

1. **[#11071](https://github.com/earendil-works/pi/issues/11071) — Preserve structured provider failure metadata in `AssistantMessage`** (10 💬, OPEN). Requests a shared typed contract for HTTP status, provider error codes, and retryability on terminal error events. Driven by Cherry Studio Mobile's need for reliable retry logic.

2. **[#10162](https://github.com/earendil-works/pi/issues/10162) — Too many input images stop the agent task** (10 💬, OPEN). Breaks long-running agent sessions ("baby-sitting a PR, QA testing") when image count grows. A direct hit on Pi's core value prop of indefinite autonomous runs.

3. **[#12367](https://github.com/earendil-works/pi/issues/12367) — OpenAI drops reasoning items (`prefix_mismatch`)** (7 💬, CLOSED, prio:p0). Regression introduced in 1.6.0; reasoning items silently dropped mid-session in the TUI. Closed quickly but widely felt.

4. **[#11226](https://github.com/earendil-works/pi/issues/11226) — Codemode script fails when a top-level variable is named `tools`** (6 💬, 👍2, CLOSED). Sharp edge for codemode users; reporter offered a PR. Shows how name collisions in generated code break silently.

5. **[#10640](https://github.com/earendil-works/pi/issues/10640) — Fullscreen TUI swallows middle-click** (5 💬, 👍2, OPEN). `TuiAltScreen` consumes all SGR mouse sequences without fallback, breaking composer paste and legacy overlay components.

6. **[#12794](https://github.com/earendil-works/pi/issues/12794) — `deepseek-v4.1-flash` thinking loops since 1.5.0** (3 💬, CLOSED). Runaway thinking blocks repeating a 60-char window up to ~1500 times (211K chars in one block). 0/24 sessions affected on 1.4.0 vs. widespread on 1.5.0 — a clean bisect.

7. **[#12165](https://github.com/earendil-works/pi/issues/12165) — `searchTools()` returns full tool descriptions (~25% of session context)** (3 💬, OPEN). Measured in a real 3-day session: 73 calls cost ~950KB. Concrete data on context bloat from tool discovery.

8. **[#12803](https://github.com/earendil-works/pi/issues/12803) — Compaction over-retains tokens with OpenAI Responses reasoning models** (2 💬, CLOSED). `estimateTokens()` sizes thinking blocks by `thinking.length`, which is empty when `store: false`, so encrypted reasoning in `thinkingSignature` is undercounted.

9. **[#12800](https://github.com/earendil-works/pi/issues/12800) — `mcp.json` schema URL 404s** (2 💬, 👍2, CLOSED). Shipped in the 1.8.0 docs; fast community catch and fix.

10. **[#12716](https://github.com/earendil-works/pi/issues/12716) — Duplicate compaction summaries for the same slice** (2 💬, CLOSED). Two compactions 9s apart with identical `firstKeptEntryId` — a missing in-flight guard. Subtle correctness bug with cost implications.

## 4. Key PR Progress

1. **[#12798](https://github.com/earendil-works/pi/pull/12798) — Keep `/mcp` session changes when an extension re-registers its MCP server** (OPEN, inprogress). Fixes session-scoped "Disable" and exposure changes being dropped when extensions re-register the same server.

2. **[#12796](https://github.com/earendil-works/pi/pull/12796) — Register editor and footer before first paint** (OPEN). Adds `registerEditor()`/`registerFooter()` so extensions replacing UI components don't flash defaults on the first frame.

3. **[#11854](https://github.com/earendil-works/pi/pull/11854) — Kill whole process trees of bash commands on Windows** (OPEN, inprogress). `taskkill /T` misses orphaned descendants; includes a repro with backgrounded loops.

4. **[#11370](https://github.com/earendil-works/pi/pull/11370) — Add DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, StepFun providers** (OPEN). Six hosted inference providers chosen by models.dev contributor activity; stacked on #11369.

5. **[#12614](https://github.com/earendil-works/pi/pull/12614) — Google AI Ultra plan support** (OPEN).

6. **[#12795](https://github.com/earendil-works/pi/pull/12795) — Feat/orchestrator state** (OPEN). No description provided yet.

7. **[#12768](https://github.com/earendil-works/pi/pull/12768) — Add p4 reference artifacts** (CLOSED). Docs refresh covering the p4 page API, component specs, and interface-to-families migration.

## 5. Hot Discussions

**Show and tell**
- **[#12665 — pi-slate](https://github.com/earendil-works/pi/discussions/12665)** (👍1): A minimal TUI for Pi with Kitty Graphics-based richer visuals and personal statistics. Signals demand for community-built alternative frontends.

## 6. Feature Request Trends

- **Provider breadth & accuracy:** Requests to add OpenCode Go decision models (#12484), discard stale `opencode-go` catalogs (#12717), correct `openai-codex` `contextWindow` defaults (#12804), fix `gemini-2.5-pro` pricing (#12806), and add six new hosted providers (#11370). Model catalog fidelity is a recurring theme.
- **Structured error/metadata contracts:** Typed provider failure metadata (#11071) and preserving completed Responses items across stream interruptions (#12799).
- **TUI extensibility:** Deeper layout control (#12699), pre-paint editor/footer registration (#12796), middle-click fallback (#10640), and resize relayout (#12670).
- **Context economy:** Ranking tweaks for `tool_search` (#12801) and trimming `searchTools()` output (#12165).

## 7. Developer Pain Points

- **Thinking/reasoning block fragility across providers:** Empty thinking text with valid signatures (#12718), mid-session thinking-off 400s on Haiku 5.5 (#12703), dropped reasoning items (#12367), undercounted encrypted reasoning in compaction (#12803), and DeepSeek runaway thinking loops (#12794). This cluster is the single largest source of friction.
- **Compaction correctness and cost:** Duplicate compaction entries (#12716), model-switch reusing prior usage (#12723), and token estimation mismatches (#12803) undermine trust in long sessions.
- **Silent failures:** Invalid `keybindings.json` loads with no warning (#12739); explicit prompt templates skipped by suffix with no diagnostic (#12731); `session_shutdown` never fires when using `AgentSession` directly (#12797).
- **Windows quirks:** Backslash mangling in Git Bash (#12709) and orphaned process trees (#11854).
- **Performance at scale:** Per-`registerProvider` full model-runtime refresh (#12807) and `openai-codex` transport crashes at ~600K tokens (#12805).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-04

## 1. Today's Highlights

The Qwen Code project shipped **v0.29.3** alongside bundled SDK TypeScript **v0.1.44**, with the Web Shell gaining a richer streaming status line (estimate tooltip, clickable stop button, Esc cancel hints, localized elapsed time). Meanwhile, CI stability remains the dominant community concern: a large share of the top-commented issues are automated `Main CI failed` reports spanning E2E tests, Managed Agent gates, and cross-platform (Windows/MySQL/RocketMQ) verification lanes. On the feature side, momentum is building around **Managed Agent external workspace sessions**, **remote session access**, and **sandboxed `/verify-pr` execution**.

## 2. Releases

- **v0.29.3** — Standard release; release notes generated via repo config. No detailed changelog body provided beyond the tag.
- **sdk-typescript-v0.1.44** — Bundles CLI `0.29.3` (built from the `v0.29.3` source tag), published to [npm](https://www.npmjs.com/package/@qwen-code/sdk/v/0.1.44). Original release run: [actions/runs/47032562401](https://github.com/QwenLM/qwen-code/actions/runs/47032562401).
- **v0.29.2-nightly.20261202.6a8017e8** — Nightly build; includes CI verification hardening (`ci(verify): finish the cancel with force-cancel`) by @wenshao ([#18716](https://github.com/QwenLM/qwen-code/pull/18716)) and managed-agent work.

**Web Shell improvements** ([#18703](https://github.com/QwenLM/qwen-code/pull/18703)): streaming status line now shows an estimate tooltip, a clickable stop button, clearer Esc cancel hints, localized elapsed time across all four locales, and completed Chinese localization coverage.

## 3. Hot Issues

1. **[#18258](https://github.com/QwenLM/qwen-code/issues/18258)** — Managed Agent gate CI failure (`HostedMonitorRunFaultGatesIT`), 138 comments. The single most-discussed issue; the "fabricate on MySQL" fault gate keeps flapping.
2. **[#18252](https://github.com/QwenLM/qwen-code/issues/18252)** — E2E `cli/cron-tools.test.ts` failure, 91 comments. Cron tool registration by default remains a recurring red.
3. **[#18264](https://github.com/QwenLM/qwen-code/issues/18264)** (CLOSED) — Qwen Code CI "no test identified", 82 comments. Notable for closure — a rare resolved CI report.
4. **[#18269](https://github.com/QwenLM/qwen-code/issues/18269)** — Managed Agent hook-cancel fault gates on MySQL, 46 comments. Highlights the complexity of async hook drain semantics.
5. **[#18288](https://github.com/QwenLM/qwen-code/issues/18288)** — Managed Agent gate "no test identified", 44 comments.
6. **[#19056](https://github.com/QwenLM/qwen-code/issues/19056)** — E2E `qwen-serve-web-shell-live-journal-recovery.test.ts` repair-once behavior, 43 comments. Directly relevant to serve-mode reliability.
7. **[#18449](https://github.com/QwenLM/qwen-code/issues/18449)** (CLOSED) — Managed Agent loop verification, 25 comments.
8. **[#16346](https://github.com/QwenLM/qwen-code/issues/16346)** (CLOSED) — `ClassSizeRatchetTest` size ratchet, 23 comments. Oldest of the batch (Nov 4), finally closed.
9. **[#18631](https://github.com/QwenLM/qwen-code/issues/18631)** — **P1 bug**: External Workspace first-file turns stall and lose the original Harness attachment, 14 comments. Real user-facing session-management defect.
10. **[#18489](https://github.com/QwenLM/qwen-code/issues/18489)** — **P1 performance bug**: `qwen serve` v0.28.7 worktree retention freezes the event loop for 6–8 minutes via O(N²) `regularFiles.includes` on 300k-file `.qwen` snapshots, 4 comments. A severe daemon-scalability regression worth watching.

## 4. Key PR Progress

1. **[#19119](https://github.com/QwenLM/qwen-code/pull/19119)** — `feat(serve,web-shell)`: direct remote session access + read-only Host view (Phase 1 of proposal #19004). Enables browser access to remote sub-sessions without breaking daemon connections.
2. **[#19101](https://github.com/QwenLM/qwen-code/pull/19101)** — `perf(build)`: adopt TypeScript 7.0.2 native Go compiler via dual-track alias, keeping 5.8.3 for tooling. A notable build-performance experiment.
3. **[#19128](https://github.com/QwenLM/qwen-code/pull/19128)** — `fix`: unblock main's unit lanes (duplicate Hosted shard entry + stale Code Mode exposure test). Directly addresses the CI noise flooding the issue tracker.
4. **[#18858](https://github.com/QwenLM/qwen-code/pull/18858)** — `feat(verify-pr)`: host-orchestrated Bubblewrap (`bwrap`) sandbox backend for trusted-shared-kernel rounds.
5. **[#18581](https://github.com/QwenLM/qwen-code/pull/18581)** (CLOSED) — `feat(verify-pr)`: standard guest init/runner + offline ext4 image derivation, completing Phase 2 microVM pieces.
6. **[#18555](https://github.com/QwenLM/qwen-code/pull/18555)** (CLOSED) — `fix(web-shell)`: surface branch `sourceWarnings` even when the follow-up switch fails or aborts.
7. **[#18086](https://github.com/QwenLM/qwen-code/pull/18086)** — `fix(core)`: count pending message once after compaction and preserve output floor (fixes #15486).
8. **[#16870](https://github.com/QwenLM/qwen-code/pull/16870)** — `fix(core)`: don't classify a command read-only when a redirection hides part of it (e.g. `git branch < /dev/null -D main`).
9. **[#18572](https://github.com/QwenLM/qwen-code/pull/18572)** — `fix(core)`: recognize extension Mod metadata in hook validation, eliminating false unsupported-hook warnings.
10. **[#16891](https://github.com/QwenLM/qwen-code/pull/16891)** — `fix(managed-agent)`: align `serverRevision` ceiling across contract, management, and persistence layers.

## 5. Hot Discussions

No GitHub Discussions data was provided in the source dataset; this section is omitted.

## 6. Feature Request Trends

- **Managed Agent / External Workspace flexibility** — Multiple issues push for richer session topology: pinned `AgentDefinition` revisions ([#18416](https://github.com/QwenLM/qwen-code/issues/18416)), sharing a worker across distinct working directories ([#18544](https://github.com/QwenLM/qwen-code/issues/18544)), and configurable control ports for containerized runtime workers ([#18501](https://github.com/QwenLM/qwen-code/issues/18501)).
- **Remote / multi-workspace access** — Direct remote session access and read-only Host views ([#19119](https://github.com/QwenLM/qwen-code/pull/19119)) reflect demand for operating Qwen Code beyond a single local machine.
- **Sandboxed verification** — Sustained investment in `/verify-pr` isolation (bwrap, microVM ext4 images) suggests a roadmap toward hardened, reproducible PR verification.
- **Native embedding examples** — Requests for minimal, Dockerized native examples ([#18430](https://github.com/QwenLM/qwen-code/issues/18430)) signal adoption beyond the core team.

## 7. Developer Pain Points

- **CI flakiness is the #1 noise source.** Automated `Main CI failed` reports dominate the issue tracker (7+ of the top 10), often with the "Provisional / main advanced past this head" caveat — suggesting race conditions between report generation and push runs.
- **Cross-platform instability.** Windows (`windows-latest, Node 22.x`), MySQL 8.4, RocketMQ 5.5.1, and macOS shards all appear in failure reports, indicating uneven platform coverage.
- **Serve-mode performance at scale.** [#18489](https://github.com/QwenLM/qwen-code/issues/18489) documents 6–8 minute event-loop freezes with 23 workspaces — a serious blocker for long-running daemons. [#18465](https://github.com/QwenLM/qwen-code/issues/18465) reports `os.cpus()` returning 0 on Android/Termux, causing `ratio=Infinity` and permanent session rejection.
- **Configuration/behavior inconsistencies.** Multiple P3 follow-ups ([#18423](https://github.com/QwenLM/qwen-code/issues/18423), [#18446](https://github.com/QwenLM/qwen-code/issues/18446), [#18553](https://github.com/QwenLM/qwen-code/issues/18553)) show reviewers repeatedly catching edge cases in prompt history, worktree recovery, and branch warnings — a sign of rapid feature velocity outpacing test coverage.
- **Documentation drift.** [#18524](https://github.com/QwenLM/qwen-code/issues/18524) flags the developer guide still recommending `npm install` at root instead of the pnpm lockfile used by CI.

---
*Generated from github.com/QwenLM/qwen-code activity on 2026-12-03/04.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*