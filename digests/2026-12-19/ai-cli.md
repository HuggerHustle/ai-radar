# AI CLI Tools Community Digest 2026-12-19

> Generated: 2026-12-19 00:19 UTC | Tools covered: 7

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

# Cross-Tool Comparison Report — AI CLI Tools Ecosystem
**Data date: 2026-12-19 | Sources: community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, Qwen Code**

---

## 1. Ecosystem Overview

The AI CLI landscape has matured into a two-speed market: a **frontier tier** (Claude Code, Codex, Gemini CLI, Copilot CLI) shipping weekly releases and security-hardening infrastructure, and a **velocity tier** (OpenCode, Pi, Qwen Code) iterating on UX, performance, and community-built extensions at a pace that outpaces documentation. Across all seven tools, the dominant engineering investment has shifted from "can the agent write code" to **reliability primitives**: session persistence, MCP lifecycle correctness, sandbox isolation, and truthful subagent reporting. A clear community-vs-core gap is emerging — users are building the "missing middle layer" (handoffs, quota HUDs, secret redaction, compaction guardrails) faster than vendors ship it natively. The most damaging defect class across the entire ecosystem is **silent data loss** (dropped tool arguments, orphaned sessions, truncated history), which erodes trust more than any missing feature.

---

## 2. Activity Comparison

| Tool | Issues (24h) | PRs (24h) | Discussions (24h) | Release Status |
|---|---|---|---|---|
| **Claude Code** | ~50 updated (10 highlighted) | 1 | N/A in source | **v2.1.353** — MCP Skills GA |
| **OpenAI Codex** | ~10 highlighted (high-engagement set) | 10 notable merged/closed | Multiple active (9+ surfaced) | **4× rust-v0.180.0-alpha** (.4/.5/.7/.8), no changelogs |
| **Gemini CLI** | ~10 highlighted | 10 notable | N/A in source | **v0.76.0-nightly** (MCP discovery + output caps) |
| **Copilot CLI** | 46 updated | **0** | N/A in source | **v1.0.129** + patch v1.0.129-5 |
| **OpenCode** | ~10 highlighted | 10 notable (~26 in wave) | N/A in source | **v2.6.4** — sessions sidebar |
| **Pi** | 29 touched (24 closed) | 10 notable | N/A in source | **No release** (last: 1.10.0) |
| **Qwen Code** | ~10 highlighted (heavy CI bot); 139-comment top issue | 10 notable | N/A in source | **No release** |

*Notes:* Codex and Gemini figures reflect digest-highlighted items, not full corpus counts. Pi's 24 closures indicate an aggressive triage day rather than low activity. No repo in this set had Issues/PRs disabled upstream.

---

## 3. Shared Feature Directions

| Requirement | Tools | Specific Needs |
|---|---|---|
| **Session persistence & resume reliability** | Claude Code, Codex, OpenCode, Copilot CLI | Missing `/resume` entries (#89512 CC), single-writer lock regression (#46652 Codex), idle-session reordering (#63920 OC), ACP parity for resumption |
| **Compaction / context-rot control** | Codex, Pi, Gemini CLI | `/handover` command (#64787 Codex), compaction summary bloat 17k→164k (#12242 Pi), file-based persistent task state (#18836 Gemini) |
| **Persistent usage / quota visibility** | Codex, Copilot CLI | 5h/7d HUD (#24182 Codex), cacheburn tool, cost surfacing in ACP (#4363 Copilot) |
| **MCP lifecycle & transport robustness** | Claude Code, Gemini CLI, OpenCode, Copilot CLI, Pi | Lazy reconnect skipping `tools/list` (#108287 CC), 128-tool API ceiling (#24246 Gemini), subprocess multiplication (#37844 OC), stdio orphan processes (Pi), WebMCP preference (#5765 Copilot) |
| **Permission safety defaults** | OpenCode, Copilot CLI, Claude Code | "Allow once" primary action (#72109 OC), approve-once for SDK hosts (#5753 Copilot), fine-grained policy escape hatches (#114233 CC) |
| **Multi-agent orchestration** | Codex, Gemini CLI, Qwen Code, Claude Code | Cross-session messaging (#69040 Codex), subagent truthfulness (#22323 Gemini), subagent trajectory sharing (#22598 Gemini) |
| **Proxy / restricted-environment support** | OpenCode, Pi | First-class proxy settings (#73236 OC), proxy/port workarounds (#13315 Pi) |
| **Terminal / TUI ergonomics** | All seven | Vim motions in transcript (Codex #69257), Zellij detection (#13327 Pi), emoji-width drift (#105454 CC), terminal profiles (#13323 Pi) |

**Cross-cutting signal:** subagent/skill *invocation reliability* — the model not using available tools unless explicitly prompted (#21968 Gemini) and skills failing under short names (#118605 CC) — appears independently in at least three trackers, suggesting a shared orchestration-layer deficiency rather than tool-specific bugs.

---

## 4. Differentiation Analysis

**Claude Code — the extensibility leader, consolidating on MCP.** Positioning: capabilities-first, now shipping MCP Skills as a first-class extension surface. Target: power users and Agent SDK integrators. Technical approach favors **server-side policy enforcement** (e.g., `reasoning_extraction` classifier), which produces the ecosystem's most visible trust incidents (#118619 session bricking, Amazon blanket block). Highest issue volume but thinnest issue-to-PR throughput (1 PR vs. 50 issues) — a growing community concern.

**OpenAI Codex — security and review-automation focused.** Positioning: enterprise-grade review pipeline. Roughly half of today's notable PRs target **Guardian v3 shadow-review** and **Linux sandbox hardening** (fd-pinned bind mounts, TOCTOU closures). Target: security-conscious teams and multi-machine workflows. Weakness: Desktop is under-featured versus CLI (multi-repo #11956 with 58 👍 explicitly benchmarked against Claude Code), and `0.155.1`'s single-writer lock regression is corrosive for a session-based product.

**Gemini CLI — agent-runtime hardening with a subagent problem.** Positioning: Google-ecosystem agent runtime. Technical approach is **defensive**: fail-fast MCP discovery, post-escaping byte caps, client-side 128-function cap. Target: Google Cloud / MCP-heavy users. The standout weakness is **truthfulness** — subagents reporting `GOAL` success on `MAX_TURNS` (#22323) is the most trust-damaging issue in this digest set.

**Copilot CLI — ACP-first, editor-integration oriented.** Positioning: the IDE-adjacent CLI. The dominant request cluster is **ACP/headless parity** (usage reporting, mid-turn steering, fusion-tier routing) driven by Zed et al. Target: GitHub/VS Code-native developers. Relay model: **zero community PRs, all changes via direct releases** — fastest ship cadence for features, but no visible contribution surface. Notable regression: Intel Mac startup failure (#5782) and 1.0.128 skill-frontmatter strictness (#5774) rejecting officially documented fields.

**OpenCode — velocity and UX craft.** Positioning: the performance-and-polish play. v2.6.4's sessions sidebar directly answers a recurring complaint; a single contributor (Hona) is driving a coordinated ~26-PR perf/refactor wave on the Rust desktop codebase. Target: individual power users and desktop-first workflows. Risks: free-tier quota confusion (the loudest complaint cluster), Windows `%APPDATA%` startup fragility, and **review bandwidth concentration** on one contributor's refactor wave.

**Pi — triage discipline and Windows robustness.** Positioning: extension-author platform. Aggressive maintenance (24/29 issues closed) and a stacked PR series for Windows/Pi Roam env failures. Target: extension developers and headless/scripting use. Weakness: **silent failures** (`pi -p` exit 0 with empty output #13319) plus compaction correctness as the #1 reliability theme.

**Qwen Code — CI/performance engineering.** Positioning: serve/daemon and Web Shell. Heavy CI bot activity dominates the tracker (139- and 81-comment failure reports) with an admitted **attribution gap** — failures reported without naming culprit tests, generating triage debt. Strongest forward signal: a coherent perf-as-first-class-goal program (Bun AOT evaluation, milestone instrumentation, ETag caching).

---

## 5. Community Momentum & Maturity

**Momentum (iteration speed):**
1. **OpenCode** — v2.6.4 feature ship + ~26-PR coordinated wave; fastest visible shipping velocity, but concentrated authorship.
2. **Copilot CLI** — two releases in 24h, zero PRs; high ship rate, low community contribution surface.
3. **Codex** — four alphas in a day plus 10 merged PRs; pre-release churn consistent with Guardian v3 dogfooding.
4. **Pi** — massive triage throughput (24 closures) and stacked PR series; maturity signal of disciplined maintenance rather than feature sprinting.

**Community engagement (depth of discussion):**
- **Claude Code** has the deepest engagement (260-comment Amazon thread, 358 👍) — its community is large and vocal, but issue-to-PR throughput is the weakest, producing stale-closure distrust (tracked explicitly by users; PR #68423 targets the sweep).
- **Codex** shows the highest *upvote-to-comment* ratio on well-understood asks (#11956 58 👍, #11747 57 👍) — a signal of a community with clear, unfixed priorities rather than bugs.
- **Qwen Code**'s 139-comment CI issue is an **inverted engagement signal**: volume driven by bot-generated reports, not humans — evidence of a triage/auto-close gap, not community vitality.

**Maturity verdict:**
- Most mature process: **Pi** (closure discipline) and **Codex** (security-PR cadence).
- Least mature triage: **Qwen Code** (CI noise > real breakage) and **Claude Code** (issue accumulation > PR landing).
- Best balance of velocity and community surface: **OpenCode**.

---

## 6. Trend Signals

1. **Reliability is the new feature frontier.** The highest-engagement issues across the set are not feature requests but defect classes: silent data loss (CC #117229/#117290/#117301; Pi #13319; Gemini subagent false GOAL #22323; OC undo data-loss #64632), session corruption (Codex WSL orphaning #62735, OC #63920), and sandbox leaks (CC `.git/config.lock` #116167). **Dropped tool arguments** (CC #117301) is the single highest-risk class for anyone driving agents headlessly.

2. **MCP is now core infrastructure, but not yet reliable.** It appears in every tracker's pain points: lifecycle (stdio reconnect skipping `tools/list`), transport (HTTP POST failures), limits (128-tool API ceiling), naming (63-char truncation collisions), and runtime (subprocess multiplication). **Recommendation for decision-makers:** treat MCP layer stability as a vendor-evaluation criterion, and pin/instrument it in production pipelines.

3. **The community is outbuilding the core.** Third-party tools (cacheburn quota HUD, hushout secret redaction, Pairloom cross-agent handoff, agent-ctx-doctor) fill gaps vendors haven't shipped. **This is a build-vs-buy signal:** teams running agents in production should budget for an internal "missing middle layer" or adopt these community tools deliberately.

4. **Safety enforcement without recourse backfires.** Blanket policy blocks (CC Amazon #114233, Kindle Previewer #113153) and opaque quota behavior (OC reset-time sliding, #72478) generate community distrust. The lesson: **fine-grained, user-visible overrides and accurate trust surfacing** (Codex #68860 model listed but rejected; #69244 tier-wide capacity errors) are now table stakes.

5. **Compaction is the silent long-session killer.** Three independent Pi issues (#12242, #12803, #13304) plus Codex's `/handover` demand and Gemini's persistent-task-state proposal all converge: long sessions degrade after compaction with no native way to preserve what matters. **Benchmarking compaction fidelity (summary growth, token accounting on reasoning models) should be on every evaluation rubric for long-running agents.**

6. **Performance and cold-start are becoming first-class metrics.** Qwen's `2223s collect vs 1372s test` (#10908), OC's SQLite disk-write concern (#71940), Bun AOT evaluation (#21268), and Codex's TUI perf PRs signal that **startup latency, memory, and I/O are now tracked explicitly** — the ecosystem is optimizing the agent loop, not just the model call.

7. **Windows and localized-platform correctness is a persistent under-investment.** Recurring cross-tool: Copilot's credential-vault exhaustion (#5473) and Intel Mac failure (#5782), Codex WSL migration (#62735), Pi's EPERM `/@` crash (#13335) and German-locale `schtasks` (#13328), OC's `%APPDATA%` startup failure (#56016). Teams on mixed-platform fleets should weight platform-parity bugs heavily in tool selection.

---

*Prepared for technical decision-makers and developers. Figures reflect digest-highlighted items; full corpus counts may differ. Cross-tool issue numbers are stable GitHub references for verification.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-19 · Source: [github.com/anthropics/skills](https://github.com/anthropics/skills)*

---

## 1. Top Skills Ranking

The repository's PRs are dominated by *fixes to existing official skills* rather than brand-new submissions — a sign the ecosystem has moved into a hardening phase. Ranked by community attention and cross-referenced issue activity:

| # | Skill / PR | Functionality | Discussion Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | Scaffolds MCP server connections (HTTP/streamable transports, headers) | Breaking API rename in `mcp>=2.0.0` (`streamablehttp_client` → `streamable_http_client`); custom headers now require `create_mcp_http_client`. Fixes #1668. Authored by Kuldeeep18 (also active on skill-creator fixes). | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | Meta-skill for authoring/validating Skills, incl. trigger evals | Multi-platform reliability: per-worker probe contention, `select()` on subprocess pipes fails on Windows, unrelated tools poisoning scan results. Ties to issues #556, #1352, #1383. | OPEN |
| 3 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Retro 2D game dev in Python (pixel art, sprites, tilemaps, sound, Pyxel Cube) | Longest-lived open PR (created 2026-03, still updated 2026-12-13). Targets the `example-skills` marketplace plugin. | OPEN |
| 4 | **notion-spec-to-implementation** + **quantitative-resume-auditor** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | Spec → Notion task breakdown with acceptance criteria; résumé quantitative audit | Two-for-one submission; notable for crossing into productivity/HR domains rather than dev tooling. | OPEN |
| 5 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | Browser/server test harness (`with_server.py`) | Security hardening: removes `shell=True` command-injection risk (CWE-78). Complementary fixes in #1976 (element discovery for textarea/select). | OPEN |
| 6 | **docx** — [PR #1792](https://github.com/anthropics/skills/pull/1792) | Word document manipulation (accept changes, revision marks) | Correctness fix: LibreOffice timeouts now reported as errors; success only claimed after verifying `w:ins`/`w:del`/`w:moveFrom`/`w:moveTo` removal. | OPEN |
| 7 | **xlsx** — [PR #2019](https://github.com/anthropics/skills/pull/2019) | Excel recalculation (`recalc.py`) | False negatives in `external_links_at_risk`: worksheet-scoped defined names and aliases were missed. | OPEN |
| 8 | **pptx** — [PR #1975](https://github.com/anthropics/skills/pull/1975) | PowerPoint generation (thumbnail rendering) | Input validation: `--cols 0`/negative now fails at argparse instead of after a LibreOffice render. Fixes #1809. | OPEN |

**Pattern:** The top of the list is split between (a) **document-skills trio (docx/xlsx/pptx)** receiving steady correctness patches — often from the same repeat contributors (gerardrecinto, TINGyu123644) — and (b) **platform plumbing** (mcp-builder, skill-creator, webapp-testing) where cross-OS and API-version breakage is the dominant theme.

---

## 2. Community Demand Trends

From the issue tracker, five clear demand clusters emerge:

1. **Skill distribution & trust boundaries** — [Issue #492](https://github.com/anthropics/skills/issues/492) (47 comments) is the single hottest issue: community skills shipping under the `anthropic/` namespace enable impersonation and privilege escalation. Related: [Issue #189](https://github.com/anthropics/skills/issues/189) (duplicate content across `document-skills` and `example-skills` plugins) and [Issue #228](https://github.com/anthropics/skills/issues/228) (org-wide skill sharing in Claude.ai, 8 👍).
2. **Trigger-eval reliability** — [Issue #556](https://github.com/anthropics/skills/issues/556) (0% trigger rate across all queries), [Issue #1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-match skill UUIDs), and [Issue #1383](https://github.com/anthropics/skills/issues/1383) all point to the same unmet need: **a trustworthy, deterministic way to verify a Skill actually fires.** This is the most technically concentrated demand in the repo.
3. **Context-window economics** — [Issue #1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects ~156k tokens in a single tool call. Also [Issue #2064](https://github.com/anthropics/skills/issues/2064) (descriptions fail the "when to use" test) and [Issue #202](https://github.com/anthropics/skills/issues/202) (skill-creator reads like docs, not operational instructions). Demand for **lazy-loading and token-efficient skill design**.
4. **Cross-platform robustness** — [Issue #1120](https://github.com/anthropics/skills/issues/1120) (Windows `AF_UNIX` crash in xlsx), plus Windows failures across skill-creator evals. The community is effectively doing Anthropic's platform QA.
5. **New Skill directions proposed** — governance/safety patterns ([Issue #412](https://github.com/anthropics/skills/issues/412)), compact symbolic memory ([Issue #1329](https://github.com/anthropics/skills/issues/1329)), reasoning quality gates ([Issue #1385](https://github.com/anthropics/skills/issues/1385)). Notably, all three are **meta-cognitive / agent-infrastructure** proposals, not task-domain skills.

*Outlier:* [Issue #1143](https://github.com/anthropics/skills/issues/1143) (account email change, 22 👍) — highest raw upvote count in the list, but off-topic for Skills; reflects general Claude-platform frustration spilling into this repo.

---

## 3. High-Potential Pending Skills

Active, unmerged PRs with sustained engagement or repeat-author credibility — candidates to land soon:

- **[PR #1742](https://github.com/anthropics/skills/pull/1742)** — mcp-builder fix. Blocks any user on `mcp>=2.0.0`; fixes a linked issue (#1668). *Highest likelihood.*
- **[PR #1298](https://github.com/anthropics/skills/pull/1298)** — skill-creator eval isolation + Windows support. Addresses three separate filed issues (#556, #1352, #1383) in one patch. *High impact if merged.*
- **[PR #1681](https://github.com/anthropics/skills/pull/1681)** — skill-creator `package_skill.py` standalone execution (`ModuleNotFoundError`). Small, self-contained, from a repeat contributor. *Low-risk merge.*
- **[PR #1997](https://github.com/anthropics/skills/pull/1997)** — skill-creator YAML frontmatter scalar parsing. Directly affects eval accuracy; complements #1298.
- **[PR #525](https://github.com/anthropics/skills/pull/525)** — pyxel skill. Nine months open, still receiving updates; a pure *new skill* rather than a fix, which may explain slower review.
- **[PR #1771](https://github.com/anthropics/skills/pull/1771)** — proofcore-contract-auditor (Solidity/Rust static analysis + TON anchoring). Most novel new-skill proposal; third-party protocol dependency may complicate review.
- **[PR #514](https://github.com/anthropics/skills/pull/514)** — document-typography skill (orphans, widows, numbering). Broad-appeal quality-of-life skill.

*Note:* A striking number of top PRs show `Comments: undefined` — indicating the repo's PR discussion is largely happening in linked **Issues** rather than on the PRs themselves. Issue-side activity (#556, #1352, #1383) is the better leading indicator of what will merge.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for new Skills, but for a trustworthy way to author, test, and isolate them — trigger-eval correctness, cross-platform reliability, and namespace/trust boundaries now dominate every other concern in the repository.**

---

# Claude Code Community Digest — 2026-12-19

## 1. Today's Highlights

A quiet release day: v2.1.353 shipped with **MCP-server Skills now generally available**, plus new `earlier_results` JSON output and a `ctrl+x d` keybinding for denying blocked sites/commands. The community's attention remains dominated by **Issue #114233**, the Amazon-wide "safety restrictions" block in Claude in Chrome, which now has 260 comments and 358 👍 and appears to be the largest active thread in the repo. Meanwhile, a cluster of correctness bugs around tool-use streaming, glob resolution, and session persistence (`#117229`, `#117290`, `#117301`, `#117877`, `#113398`) continues to attract reproducible reports.

## 2. Releases

**v2.1.353** (last 24h)
- **Skills from MCP servers are now generally available** — MCP-backed skills exit preview and become a first-class extension surface.
- Added `earlier_results` to `claude -p --output-format json` — exposes answers from earlier turns when background work starts a new turn.
- Added `ctrl+x d` to deny a blocked site or command and continue to the next prompt.
- (Release notes truncated in source data; additional items may exist.)

Notable adjacent signal: `#118605` (CLOSED, has repro) reports that **plugin skills fail to run under their short `/skill` name** on 2.1.353, even though autocomplete inserts that name — a likely follow-up fix target given the MCP Skills GA.

## 3. Hot Issues

1. **#114233 [OPEN] Claude in Chrome blocks all of amazon.com** — MacOS regression since 2026-12-05: every amazon.com URL (Ads, KDP, product pages) returns "not allowed due to safety restrictions." 260 comments / 358 👍. This is the single most-engaged issue in today's set; the blast radius (seller tooling, KDP reporting) makes it high-priority. https://github.com/anthropics/claude-code/issues/114233
2. **#42700 [OPEN] TTS readback + voice mode for Remote Control** — Long-running accessibility enhancement (60 comments / 102 👍) for spoken responses and voice control in remote sessions. Steady demand from a11y-focused users. https://github.com/anthropics/claude-code/issues/42700
3. **#118619 [OPEN] Reasoning leaked into visible output; session permanently blocked by `reasoning_extraction` classifier** — A long session degenerates into an unusable state where every message is refused regardless of model. Severe correctness/safety interaction; freshly filed 2026-12-18. https://github.com/anthropics/claude-code/issues/118619
4. **#117229 [OPEN] Completed assistant answer alongside `tool_use` silently dropped** — When the post-tool follow-up is empty or thinking-only, user-visible text is lost. Windows, has repro. Directly degrades trust in long agentic runs. https://github.com/anthropics/claude-code/issues/117229
5. **#117290 [OPEN] Multi-text-block reply drops earlier blocks in final CLI result** — Only the last text block prints. Same author/repro cluster as #117229 and #117301; suggests a shared streaming/aggregation root cause. https://github.com/anthropics/claude-code/issues/117290
6. **#117301 [OPEN] Streamed `tool_use` input supplied in `content_block_start` without `input_json_delta` is wiped to `{}`** — API-shape mismatch silently zeroes tool arguments. High-risk for MCP/tool authors. https://github.com/anthropics/claude-code/issues/117301
7. **#117877 [OPEN] Glob resolves folder-containing patterns against cwd instead of `path`** — Companion to #104991 (one-level `*/` globs); together they show the Glob tool's path anchoring is inconsistent when `path` is inside the working directory. https://github.com/anthropics/claude-code/issues/117877
8. **#113398 [OPEN] Interrupting a resumed turn writes an orphaned `parentUuid`, dropping history on next resume** — Session-integrity bug: interrupted resumes silently truncate conversation history. Particularly painful for Agent SDK users. https://github.com/anthropics/claude-code/issues/113398
9. **#108287 [OPEN] Lazily reconnected stdio MCP server never sends `tools/list`; `tools/list_changed` ignored** — Reproduced across at least six versions (2.1.160 → 2.1.319). Tools added later stay invisible; a fundamental MCP lifecycle gap. https://github.com/anthropics/claude-code/issues/108287
10. **#91812 [OPEN] HTTP MCP: "Error POSTing to endpoint" despite valid `tools/list` response** — Google Docs MCP (official Google endpoint) fails on Windows. Shows HTTP MCP transport robustness is still uneven across providers. https://github.com/anthropics/claude-code/issues/91812

*Also notable:* `#116167` (Linux sandbox `.git/config.lock` placeholder leaks to host, blocking all git config writes), `#117298` (Windows MSIX Store build loses session list), `#116087` (`/model` picker incomplete on first launch until restart), `#113153` (Computer Use policy blocking Kindle Previewer, an authoring tool for the user's own EPUBs), `#112928` (macOS 27 updates require permanent Background App Activity).

## 4. Key PR Progress

Only one PR was updated in the last 24h:

1. **#68423 [OPEN] fix(scripts): don't auto-close assigned issues in sweep** — `scripts/sweep.ts`'s `markStale` correctly skips assigned issues, but `closeExpired` does not, so owned issues can still be swept closed. Relevant directly to this repo's issue hygiene (see #106483's stale auto-close and #113153/#91831's stale closures cited by users). https://github.com/anthropics/claude-code/pull/68423

*Context:* The one-PR trickle contrasts sharply with 50 issues updated in 24h. The repo's issue-to-PR throughput remains a visible community concern, echoed in stale-closure complaints (`#106483` explicitly re-opens a bug auto-closed by the sweep).

## 5. Hot Discussions

No Discussions data was provided in the source dataset. Section omitted.

## 6. Feature Request Trends

Distilled from today's issues:

- **Session-state and usage observability** — Persistent indicators for context-window use, 5-hour quota, and weekly allowance, especially on mobile/web (`#90559`). Related: undocumented "Classify session states" and its privacy/cost implications (`#60955`, 25 👍).
- **Accessibility & input ergonomics** — TTS readback and voice mode (`#42700`, 102 👍); caret placement on click in mod `Input` fields (`#116701`); themeable inline-code color overrides (`#73837`, 29 👍).
- **Desktop app polish** — Copy-path / reference-in-reply actions for inline screenshots (`#111598`); update-on-launch without standing Background App Activity permission (`#112928`); better handling of Apple's MSIX-style packaging on Windows.
- **Agent-view & remote-control refinements** — Restart semantics for backgrounded sessions (`#118091`); correct `SubagentStop` block delivery after `SubagentHandback` (`#112859`).
- **Policy escape hatches** — Users increasingly request fine-grained allow/deny controls when policy blocks legitimate work (Amazon sellers, Kindle Previewer authors) — see `#114233`, `#113153`.

## 7. Developer Pain Points

Recurring frustrations across the dataset:

1. **Silent data loss in agentic pipelines** — Three separate reproducible bugs (#117229, #117290, #117301) share a theme: completed model output or tool arguments vanish without error. For anyone driving Claude Code headlessly or via the Agent SDK, this is the most damaging class of defect.
2. **Session persistence fragility** — Missing `/resume` entries despite intact local JSONL (#89512); history dropped after interrupted resumed turns (#113398); Windows MSIX updates losing the session list (#117298). Resume reliability is a repeated theme.
3. **MCP lifecycle and transport robustness** — Lazy stdio reconnects skip `tools/list` and ignore list-changed notifications (#108287), HTTP MCP POST failures occur despite valid server responses (#91812), and plugin short-name skill resolution broke on the Skills-GA release (#118605). MCP is now core infrastructure; its reliability is not yet matching its prominence.
4. **Policy blocks without workable recourse** — The Amazon block (#114233) and Kindle Previewer policy (#113153) show users hitting blanket restrictions on legitimate professional workflows with no documented override (`ctrl+x d` in v2.1.353 is a partial answer, but only for prompts, not page access in Chrome).
5. **Stale-closure distrust in issue triage** — #106483 was auto-closed stale while still reproducing; #91831's successor #113153 cites the same pattern. Community members now explicitly track "re-opened after stale close" cases, and PR #68423 targets exactly this.
6. **Sandbox/host boundary leaks** — The Linux `.git/config.lock` placeholder written to the real filesystem (#116167) blocks unrelated git operations on the host; environment isolation is expected to be airtight.
7. **Platform-specific keyboard/terminal behavior** — Mouse-wheel pairing in alternate-screen apps (#109866) and emoji-width drift in `claude agents` rows (#105454) point to insufficient terminal/Unicode matrix testing across platforms.

---

*Generated from github.com/anthropics/claude-code data for 2026-12-19. Release notes for v2.1.353 were truncated in the source feed; verify against the official release page for completeness.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-19

## 1. Today's Highlights

The Codex team shipped four rapid-fire `rust-v0.180.0-alpha` builds (alpha.4, .5, .7, .8) within a single day, signaling active pre-release churn on the Rust core. Meanwhile, the issue tracker is dominated by two themes: **Guardian v3 / shadow-review infrastructure** PRs (a dozen merged same-day "copyberry" projections) and a cluster of **Windows/WSL storage-migration regressions** that are silently orphaning user chat history. Community discussion continues to push hard on **multi-agent handoffs and persistent usage transparency**, with several third-party tools (cacheburn, hushout, aops, Agent Canvas) surfacing over the past 24 hours.

---

## 2. Releases

Four alpha builds landed in the last 24h:

- **rust-v0.180.0-alpha.8** — https://github.com/openai/codex/releases
- **rust-v0.180.0-alpha.7**
- **rust-v0.180.0-alpha.5**
- **rust-v0.180.0-alpha.4**

No changelogs were included beyond the version strings. The absence of release notes across four builds suggests these are internal iteration points rather than feature drops. Users on stable/`0.179.x` should not treat these as upgrade targets; the alpha cadence here is consistent with dogfooding Guardian v3 and remote-executor reconciliation work (see Section 4).

---

## 3. Hot Issues

The ten most consequential issues updated today, ordered by community weight:

1. **#62212 — Unsupported audio tool output corrupts later text turns (HTTP 400)** · 41 comments · 👍9
   *Why it matters:* A desktop bug with poisoning behavior — one bad audio tool result bricks subsequent text-only turns in the same session. High comment count reflects non-trivial repro difficulty and cross-surface impact.
   https://github.com/openai/codex/issues/62212

2. **#11956 — Multi-repo support** · 24 comments · 👍58
   *Why it matters:* The single most-upvoted open enhancement. Users explicitly cite Claude Code's multi-directory handling as the reason they stay in the CLI. This is the loudest signal that Desktop is under-featured for cross-service work.
   https://github.com/openai/codex/issues/11956

3. **#68860 — GPT-6.3 Astra listed but native subagent launch rejected** · 30 comments · 👍18
   *Why it matters:* Model advertised in Dots but rejected for ChatGPT accounts = broken trust loop. Fast escalation (18 upvotes in <48h) suggests wide reproducibility.
   https://github.com/openai/codex/issues/68860

4. **#24182 — Persist 5h/weekly usage limits in UI** · 18 comments · 👍20
   *Why it matters:* Users don't want to open Settings to check quota. A one-line UX fix with outsized impact on long-session workflows.
   https://github.com/openai/codex/issues/24182

5. **#11747 — `/add-dir` mid-session slash command** · 14 comments · 👍57
   *Why it matters:* `--add-dir` exists at launch; only the mid-session story is missing. High upvote/comment ratio = clean, well-understood ask that keeps getting reset.
   https://github.com/openai/codex/issues/11747

6. **#62735 — Windows/WSL auto-migration leaves projects with no chats** · 14 comments · 👍2
   *Why it matters:* Data-loss class bug triggered by an automatic update. This is the highest-severity issue in the tracker this week.
   https://github.com/openai/codex/issues/62735

7. **#40973 — Android Remote can't open VS Code-owned thread; writer lock stuck** · 13 comments · 👍8
   *Why it matters:* Cross-surface concurrency bug spanning macOS, Android Remote, and VS Code. Directly related to #46652's single-writer lock regression below.
   https://github.com/openai/codex/issues/40973

8. **#46652 — Resumed conversations single-writer locked across windows/machines** · 9 comments · 👍10
   *Why it matters:* A **regression** introduced in `0.155.1`. Users on multi-machine workflows are now hard-blocked. Regressions in resumption are especially corrosive for a session-based product.
   https://github.com/openai/codex/issues/46652

9. **#23402 / #23654 — LaTeX rendering (`$...$` and `\(...\)`) not supported** · 7/2 comments · 👍17
   *Why it matters:* Two separate issues tracking the same gap. Blocks technical/academic use cases in Desktop, vs. other agents that render math natively.
   https://github.com/openai/codex/issues/23402 · https://github.com/openai/codex/issues/23654

10. **#69244 — Cloud 403 + account-level "model at capacity" across Pro and Plus** · 3 comments (fresh) · 👍0
    *Why it matters:* New today but crossed subscription tiers — pattern suggests provisioning/routing state, not user error. One to watch for escalation.
    https://github.com/openai/codex/issues/69244

---

## 4. Key PR Progress

Ten PRs of note merged/closed today. Taken together, they reveal the team's current priorities:

1. **#69251 — One-time model fallback after eligible cyber refusal**
   Adds automatic provider-hint–scoped fallback for text-only user turns. This is the first concrete "safety-driven reroute" plumbing in the codebase.
   https://github.com/openai/codex/pull/69251

2. **#69268 — Plugin reconciliation for registered remote executors**
   Advertises `plugin/reconcile` on `--remote` executors with local ChatGPT auth, gated on managed config and Plugin Service auth.
   https://github.com/openai/codex/pull/69268

3. **#69245 — Replay actor history for persistent Guardian shadow reviews**
   Persistent shadow reviewers now receive actor transcript separately from action mail — core to Guardian v3's review model.
   https://github.com/openai/codex/pull/69245

4. **#69232 — Limit Guardian v3 evidence to user intent**
   Restricts topic channels to user messages, verified answers, and manual approvals — removes assistant/tool noise that could be misread as authorization.
   https://github.com/openai/codex/pull/69232

5. **#69238 — Budget transcript evidence for incoming Guardian review mail**
   Prevents context-window blowout when overlapping review requests arrive mid-turn.
   https://github.com/openai/codex/pull/69238

6. **#69252 — Pin directories between nested writable mounts (Linux sandbox)**
   Bind-mounts intervening directories to prevent rename-based escapes of nested writable roots.
   https://github.com/openai/codex/pull/69252

7. **#69225 — Pin Linux sandbox bind sources with file descriptors**
   Closes a TOCTOU window where a renamed host directory could apply restrictions to the wrong tree.
   https://github.com/openai/codex/pull/69225

8. **#69250 — Refactor child-thread environment inheritance from snapshots**
   Moves indexing by environment ID into `TurnEnvironmentSnapshot`; child threads reuse executor but require fresh startup on workspace override.
   https://github.com/openai/codex/pull/69250

9. **#69247 — Verify executor-installed workspace plugin hooks before trusting them**
   Closes a gap where the app server would skip download and trust already-installed-but-maybe-tampered hooks.
   https://github.com/openai/codex/pull/69247

10. **#69257 — Vim counts for motions and yanks in transcript select mode**
    `10k`, `2w`, `y`, etc. in the TUI. Small but high-leverage for power users; part of a burst of TUI polish PRs (#69262, #69270).
    https://github.com/openai/codex/pull/69257

**Pattern read:** Roughly half of today's notable PRs are Guardian v3 or Linux sandbox hardening — a security-plus-review-automation push. The remaining half splits between remote-executor/plugin plumbing and TUI ergonomics.

---

## 5. Hot Discussions

Grouped by category, up to ten items:

### Ideas

- **#67061 — Beyond AGENTS.md: Repository-Owned Governance as a First-Class Primitive** (3 comments · 👍1)
  Proposes a convention for how agents *govern* the engineering process, not just read instructions. The most architecturally ambitious idea in the tracker.
  https://github.com/openai/codex/discussions/67061

- **#64787 — `/handover` slash command** (3 comments · 👍1)
  Explicit context-preserving session handoff. Adjacent to compaction but semantically distinct: compaction guesses what to keep; handover lets the user decide.
  https://github.com/openai/codex/discussions/64787

- **#68267 — Make blocked Dot work resumable with verified wake or explicit hand-back** (4 comments)
  Clarifies the "what happens between turns" gap. Directly related to emerging multi-agent orchestration patterns.
  https://github.com/openai/codex/discussions/68267

- **#69161 — Cross-tool config protection & content-hashed project trust for `.codex/config.toml`** (0 comments · 👍1)
  Well-researched hardening proposal that verifies the current `PROTECTED_METADATA_PATH_NAMES` implementation and proposes the next layer of defense.
  https://github.com/openai/codex/discussions/69161

### Q&A

- **#66591 — Building a reliable autonomous engineering team with Claude Code + Codex** (27 comments · 👍1)
  By far the most active discussion today. Community is actively coordinating two competing agent stacks into one pipeline.
  https://github.com/openai/codex/discussions/66591

- **#69040 — How can multiple Codex sessions communicate with each other?** (2 comments)
  Direct gap identification: Claude Code sessions can coordinate; Codex sessions can't. Signals a genuinely missing primitive.
  https://github.com/openai/codex/discussions/69040

- **#69050 — What do you do while a long agent task is running?** (0 comments)
  Casual but revealing — users are actively seeking patterns for parallel agent work.
  https://github.com/openai/codex/discussions/69050

### Show and tell

- **#69002 — Pairloom: Claude Code → person → Codex handoff over MCP** (1 comment)
  Structured cross-agent handoff with human-in-the-loop send. Fills the exact gap `/handover` (#64787) asks for natively.
  https://github.com/openai/codex/discussions/69002

- **#69130 — cacheburn: live 5h/7d quota & prompt-cache HUD + cleaner** (0 comments)
  Zero-dependency local CLI reading `rollout-*.jsonl` off disk. Directly addresses the persistent-usage-visibility ask in #24182.
  https://github.com/openai/codex/discussions/69130

- **#69166 — hushout: redacting secrets from tool output with Codex hooks** (0 comments)
  MIT-licensed hook that scrubs recognized secrets before the model sees them. Notes experimental Codex support — worth community testing.
  https://github.com/openai/codex/discussions/69166

- **#69053 — Agent Coding Guardrails: restore repo rules after compaction + diff check** (0 comments)
  Hooks that re-inject repo rules post-compaction and catch `as any`-style slips. Very practical.
  https://github.com/openai/codex/discussions/69053

- **#69029 — agent-ctx-doctor: catch 32 KiB AGENTS.md truncation** (0 comments)
  Addresses a silent truncation foot-gun on large repos. Zero-dep Node CLI.
  https://github.com/openai/codex/discussions/69029

**Theme:** The community is now building the *missing middle layer* — handoffs, quota visibility, secret redaction, compaction guardrails — that native Codex hasn't yet shipped.

---

## 6. Feature Request Trends

Distilled from Issues + Discussions:

1. **Multi-directory / multi-repo context** (#11956, #11747) — the top-voted ask; explicitly benchmarked against Claude Code.
2. **Persistent usage & quota visibility** (#24182, #38911, plus cacheburn tooling) — a persistent 5h/7d HUD, and task-level outcome-to-usage correlation.
3. **Session handoff & continuation primitives** (#64787 `/handover`, #67692 auto-branching, #69040 cross-session messaging, #69002 Pairloom).
4. **Richer rendering** (#23402, #23654 LaTeX; #15499, #14576 Markdown link/image correctness) — technical writers blocked by Markdown gaps.
5. **Cross-surface continuity** (#40973 Android Remote ↔ VS Code, #66569 Desktop ↔ VS Code Agent Host) — users lose sessions at surface boundaries.
6. **Platform parity** (#68349 Skydive on Linux — 8 upvotes in 4 days and climbing).
7. **Multi-agent orchestration** (#66591, #69040, #68267) — talking *between* agents, not just to one.
8. **Governance conventions beyond AGENTS.md** (#67061) — repo-owned policy primitives.

---

## 7. Developer Pain Points

The recurring frustrations cutting across today's data:

- **Windows/WSL storage migration keeps orphaning chats** (#62735, #64716). Two separate reports describe existing projects silently showing "No chats" after automatic updates. Users are hand-recovering history via `sqlite_home` overrides — unacceptable for a production tool, and the lack of a rollback path compounds it.

- **Session resumption is now single-writer locked** (#46652, #40973). A `0.155.1` regression made multi-window and multi-machine resumption hostile. Android Remote gets stuck holding the lock. Users on laptop + desktop workflows are effectively broken.

- **Context decay without escape hatches.** Multiple signals (#64787 `/handover`, #69053, #69029) point to the same pain: long sessions degrade after compaction, and there is no native way to preserve what actually matters.

- **Cross-surface, cross-agent friction.** Threads die at boundaries (#66569, #40973), and agents can't talk to each other (#69040), while users are beginning to run *both* Claude Code and Codex in the same repo (#66591, #69002). The ecosystem is coalescing faster than the product.

- **Under-featured Desktop relative to CLI.** Multi-repo (#11956), mid-session `/add-dir` (#11747), LaTeX (#23402/#23654), usage HUD (#24182) — a coherent cluster of "Desktop can't do what CLI can" requests. Users cite Claude Code unflatteringly when filing these.

- **Trust surfacing bugs.** #68860 (model listed but rejected) and #69244 (account-level capacity errors across tiers) both erode the confidence that what the UI shows matches what the backend will do.

- **Opaque quota behavior.** #24182 and cacheburn (#69130) together demonstrate that users have resorted to reading `rollout-*.jsonl` off disk just to see usage. That's a UX gap, not a data gap.

---

*Digest generated from openai/codex repository activity for 2026-12-19. GitHub links preserved for each item; issue numbers and PR numbers are stable references.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-19

## 1. Today's Highlights

A quiet nightly cycle focused on hardening the agent runtime: the latest nightly tightens MCP discovery fail-fast behavior and enforces byte caps on tool output. Meanwhile, the issue tracker is dominated by subagent correctness problems — most notably a P1 where subagents report `GOAL` success despite hitting `MAX_TURNS`, hiding real interruptions — alongside a surge of PRs fixing tool-cap 400 errors, background log PID collisions, and session isolation.

## 2. Releases

**v0.76.0-nightly.20261218.gd2cc59adf** — [Release](https://github.com/google-gemini/gemini-cli/releases)
- `fix(core)`: Fail fast on MCP discovery errors and separate the discovery timeout ([#30835](https://github.com/google-gemini/gemini-cli/pull/30835))
- `fix(core)`: Enforce tool output byte cap on JSON-escaped UTF-8 length (by @ssabat94)

Both changes are reliability-focused: MCP failures surface immediately instead of stalling, and output caps are now measured post-escaping so JSON-heavy tool results can't blow past intended limits.

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success (P1, 14 comments)** The most-discussed issue today. `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` even when it hit the turn limit before analyzing anything — meaning orchestrators silently accept failed work. Directly undermines trust in subagent results.

2. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland (P1)** Browser agent reports `Termination Reason: GOAL` but fails under Wayland. A platform-specific P1 worth watching for Linux users.

3. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing (P2, 9 comments)** Proposal to let Gemini 3's native bash affinity flourish safely by sandboxing execution and routing intent after the fact. Ambitious, widely discussed.

4. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools (P2)** Now has a matching fix PR ([#30934](https://github.com/google-gemini/gemini-cli/pull/30934)) — the Gemini API's hard 128-function-declaration ceiling crashes the CLI when tool counts grow. A blocker for heavy MCP users.

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini doesn't use skills/subagents enough (P2)** Anecdotal but resonant: the model ignores custom skills and subagents unless explicitly told. Points to a discovery/triggering problem in agent orchestration.

6. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Discourage destructive agent behavior (P2)** The model occasionally reaches for `git reset`/`--force` and risky DB operations when safer paths exist. Safety-adjacent and low-effort to improve.

7. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover / lock recovery (P3, 8 comments)** `BrowserManager`'s fail-fast strategy on locked profiles is too rigid; requests automatic lock recovery for persistent sessions.

8. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and mapping (P2)** Epic investigating whether AST tools cut turns and token noise. If validated, this is a structural efficiency win (companions [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)).

9. **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465) — Stuck at interactive prompt creating Vite app (P2)** A concrete UX failure: the agent doesn't detect interactive prompts and hangs. Good candidate for a behavioral eval.

10. **[#22741](https://github.com/google-gemini/gemini-cli/issues/22741) — Backgroundable local subagents (Ctrl+B) (P3)** Simple ergonomics request: send exploration/lint subagents to the background. Low complexity, +2 👍.

## 4. Key PR Progress

1. **[#30934](https://github.com/google-gemini/gemini-cli/pull/30934) — Cap function declarations at 128 (P2)** Direct fix for the #24246 400-error crash; enforces the Gemini API limit client-side so heavy tool setups degrade gracefully.

2. **[#30924](https://github.com/google-gemini/gemini-cli/pull/30924) — Preserve oversized single-line tail in `read_background_output`** Fixes silent data loss (empty output for one giant line, dropped first lines at boundaries) and corrects a misleading "Full Log Output" label. `help wanted`.

3. **[#30929](https://github.com/google-gemini/gemini-cli/pull/30929) — Prevent `execStreaming` cancellation hangs** Aborted commands could leave async generators waiting indefinitely on stream close. Fixes [#30901](https://github.com/google-gemini/gemini-cli/issues/30901).

4. **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927) / [#30928](https://github.com/google-gemini/gemini-cli/pull/30928) — Background log collisions on PID reuse** Two competing fixes for [#30902](https://github.com/google-gemini/gemini-cli/issues/30902); log paths keyed on PID can collide after OS reuse, losing or misreading output.

5. **[#30867](https://github.com/google-gemini/gemini-cli/pull/30867) — Keep truncated MCP tool names unique** Names >63 chars collapsed to identical registry IDs and silently overwrote each other in `ToolRegistry`. Important for MCP-heavy users.

6. **[#30851](https://github.com/google-gemini/gemini-cli/pull/30851) — Harden local subagent execution (P2, XL)** Addresses retry history corruption, chat compression failures, and replaces raw JSON error dumps with structured, actionable feedback to the orchestrator.

7. **[#30895](https://github.com/google-gemini/gemini-cli/pull/30895) — Isolate remote agent state by parent session/endpoint** Prevents A2A `contextId`/`taskId` leaking across parent sessions — a correctness and privacy fix for remote agents.

8. **[#30866](https://github.com/google-gemini/gemini-cli/pull/30866) — Resolve absolute/tilde `customIgnoreFilePaths`** Ignore paths with absolute or `~/` prefixes were silently joined onto `projectRoot`, leaving intended-hidden files readable. Fixes part of [#30808](https://github.com/google-gemini/gemini-cli/issues/30808).

9. **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926) — Harden `uniq`/ripgrep checks in `commandSafety`** Replaces blanket `uniq` allowlisting with argument-aware validation, rejecting output operands and workspace-escaping paths. Security hardening for shell execution.

10. **[#30932](https://github.com/google-gemini/gemini-cli/pull/30932) — Protect concurrent sessions during cleanup** `cleanupExpiredSessions()` could unlink live header-only/resumed/subagent session files from another terminal; includes header recovery.

*Notable security-adjacent activity:* [#30906](https://github.com/google-gemini/gemini-cli/pull/30906) is a disclosed PoC report to Google's OSS VRP about the `Trigger E2E` workflow running PR code with a repository secret (do not merge).

## 5. Hot Discussions

No Discussion data was provided in the source snapshot; this section is omitted.

## 6. Feature Request Trends

- **Subagent orchestration maturation** — the largest cluster by far: backgroundable agents ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), parallel/shared-memory collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)), subagent trajectory sharing via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), subagent eval strategy ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)), and curated in-repo examples ([#18283](https://github.com/google-gemini/gemini-cli/issues/18283), [#22600](https://github.com/google-gemini/gemini-cli/issues/22600)).
- **Token-frugal context engineering** — AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)) and "Tactful Extraction" surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)) target the ~36.6k-token baseline per turn.
- **Persistent task state** — replacing in-context `WriteToDo` with file-based CRUD tracking to survive context rot and session boundaries ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Sandboxing + safety** — the zero-dependency OS sandbox proposal ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)) and destructive-command guardrails ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)).
- **Self-awareness and agent UX** — accurate CLI flags/hotkeys knowledge ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)) and per-workspace policy scoping ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)).

## 7. Developer Pain Points

- **Subagent reliability and truthfulness**: success reporting lies ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)), Wayland browser failures ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)), and skills not being invoked autonomously ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)) erode confidence in delegation.
- **Tool-count and naming limits**: the 128-function-declaration API ceiling ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) and 63-char MCP name truncation collisions ([#30867](https://github.com/google-gemini/gemini-cli/pull/30867)) punish large MCP setups.
- **Background/process lifecycle bugs**: PID-reuse log collisions ([#30902](https://github.com/google-gemini/gemini-cli/issues/30902)), cancellation hangs ([#30901](https://github.com/google-gemini/gemini-cli/issues/30901)), signal-killed tasks shown as green `Exit Code: 0` ([#30943](https://github.com/google-gemini/gemini-cli/issues/30943)), and `read_background_output` data loss ([#30924](https://github.com/google-gemini/gemini-cli/pull/30924)) form a clear cluster of process-management defects.
- **Workspace hygiene**: agents spawning stray tmp scripts in random directories ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and destructive git/DB commands ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) create cleanup and safety overhead.
- **Interactive prompt hangs**: agents getting stuck on prompts during scaffolding ([#22465](https://github.com/google-gemini/gemini-cli/issues/22465)) and output-hook crashes near completion ([#22186](https://github.com/google-gemini/gemini-cli/issues/22186)).
- **Cloud Shell auth friction**: "Requested entity was not found" with Lab Accounts ([#18062](https://github.com/google-gemini/gemini-cli/issues/18062)) remains a P2 blocker for onboarding in Google Cloud environments.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-19

## 1. Today's Highlights

Copilot CLI shipped **v1.0.129**, introducing persistent folder access via `/add-dir <dir> --save`, project-scoped skills (`.copilot/skills/`) and MCP config (`.copilot/mcp-config`), plus a follow-up patch (`v1.0.129-5`). The issue tracker remains active with **46 items updated in the last 24h**, dominated by ACP/headless parity gaps, plugin skill validation regressions, and platform-specific (Windows/macOS) failures. No pull requests were updated in the last 24 hours.

## 2. Releases

**v1.0.129** (2026-12-18)
- **Saved folder access**: persist directory permissions across sessions in the same repo using `/add-dir <dir> --save`; manage with `/list-dirs` and `/remove-dir`.
- **Project-local configuration**: load skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config`.
- **v1.0.129-5**: follow-up patch with unspecified fixes/changes.

## 3. Hot Issues

| # | Issue | Why it matters |
|---|-------|----------------|
| [#5473](https://github.com/github/copilot-cli/issues/5473) | Windows `copilot-keychain-chunk.*` entries accumulate and exhaust Credential Manager | Cross-application blast radius — once the vault fills, *every* app on the machine fails to store credentials. High-severity platform bug (👍3, 5 comments). |
| [#5220](https://github.com/github/copilot-cli/issues/5220) | 1-hour prompt cache TTL option for Claude models | Top-voted item (👍29) — the 5-minute default cache expires during normal human-paced interactivity, causing repeated full-conversation re-ingestion and cost creep. |
| [#5774](https://github.com/github/copilot-cli/issues/5774) | Regression in 1.0.128: plugin skills fail to load with VS Code-documented frontmatter fields | Strict validation in 1.0.128 rejects `user-invocable`/`argument-hint` — a breaking change for plugin authors following official docs (👍8). |
| [#5283](https://github.com/github/copilot-cli/issues/5283) | Remote environment hosting blocked by remote-control policy on Copilot Free | Blocks remote workflows for personal accounts despite local settings appearing enabled (👍12, 7 comments — most-discussed open issue). |
| [#5782](https://github.com/github/copilot-cli/issues/5782) | 1.0.128 fails to start on Intel Macs (`unsupported thread-local, larger than 4GB`) | Hard startup failure on 2019-era Intel MacBooks — install-breaking for a segment of the user base. |
| [#5580](https://github.com/github/copilot-cli/issues/5580) | Windows sandbox blocks direct TCP despite hostname/IP allowlist | `SocketErrorCode: AccessDenied` (10013) undermines enterprise allowlist workflows against internal services like Nexus. |
| [#5604](https://github.com/github/copilot-cli/issues/5604) | ACP mode ignores `fusionTier=high`, uses Standard routing | Behavioral divergence between `-p` and `--acp` means ACP clients silently get different (lower-tier) model routing — a correctness/reproducibility issue. |
| [#5783](https://github.com/github/copilot-cli/issues/5783) | Assisted Permissions in autopilot denies pre-approved actions | Autopilot mode can deny actions the user already approved in chat, with no approval prompt — breaks unattended workflows. |
| [#5793](https://github.com/github/copilot-cli/issues/5793) | 400 "Missing namespace for function_call" on OpenAI Responses API after dynamic MCP tool calls | Mixed-model + dynamic tool registration is an emerging pattern; this blocks it. |
| [#5765](https://github.com/github/copilot-cli/issues/5765) | Copilot CLI ignores WebMCP tools, clicks through UI instead | Featured request: prefer WebMCP tool invocation over simulated browser interaction for reliability and speed. |

**Notable closures**: [#4233](https://github.com/github/copilot-cli/issues/4233) (ACP `usage_update` emission), [#2590](https://github.com/github/copilot-cli/issues/2590) (Marketplace plugins via ACP), [#5198](https://github.com/github/copilot-cli/issues/5198) (mid-turn steering in ACP), [#5655](https://github.com/github/copilot-cli/issues/5655) (`toolName` mismatch between `preToolUse` and `permissionRequest`), and [#5712](https://github.com/github/copilot-cli/issues/5712) (trusted VS Code workspace skipping MCP trust prompt) — suggesting an active ACP/plugins hardening push.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours (total: 0 items). The project appears to be landing changes via direct releases rather than visible community PRs during this window.

## 5. Hot Discussions

No Discussions data was provided in this dataset; section omitted.

## 6. Feature Request Trends

Distilled from the current issue set:

1. **ACP/headless parity with interactive mode** — the single largest cluster. Requests include usage/cost reporting ([#4363](https://github.com/github/copilot-cli/issues/4363)), mid-turn steering ([#5198](https://github.com/github/copilot-cli/issues/5198)), plugin availability ([#2590](https://github.com/github/copilot-cli/issues/2590)), and correct fusion-tier routing ([#5604](https://github.com/github/copilot-cli/issues/5604)). Editor integrations (Zed et al.) are the driving consumer.
2. **Cache/cost control** — configurable prompt-cache TTL ([#5220](https://github.com/github/copilot-cli/issues/5220), 👍29) and session cost surfacing ([#4363](https://github.com/github/copilot-cli/issues/4363)) reflect growing cost-awareness in agentic loops.
3. **Terminal-native memory & model visibility** — manage personal memories from headless terminals ([#5797](https://github.com/github/copilot-cli/issues/5797)) and display the active Fusion/Auto model in the footer ([#5688](https://github.com/github/copilot-cli/issues/5688)).
4. **Tool-call hooks & MCP observability** — unified `toolName` semantics ([#5655](https://github.com/github/copilot-cli/issues/5655), closed) and OTel lifecycle metadata including transport/command/host ([#5659](https://github.com/github/copilot-cli/issues/5659), closed).
5. **Permission ergonomics** — approve-once semantics for SDK/Computer Use hosts ([#5753](https://github.com/github/copilot-cli/issues/5753)) and reliable assisted-permission behavior in autopilot ([#5783](https://github.com/github/copilot-cli/issues/5783)).

## 7. Developer Pain Points

- **Platform-specific breakage is recurring.** Three distinct Windows/macOS issues in one cycle: credential-vault exhaustion ([#5473](https://github.com/github/copilot-cli/issues/5473)), sandbox TCP denial ([#5580](https://github.com/github/copilot-cli/issues/5580)), Intel Mac startup failure ([#5782](https://github.com/github/copilot-cli/issues/5782)), and WezTerm paste breakage during elicitation prompts ([#3347](https://github.com/github/copilot-cli/issues/3347)).
- **Silent fallbacks and divergence erode trust.** Reasoning effort `xhigh` silently downgrading to `medium` ([#3823](https://github.com/github/copilot-cli/issues/3823)), ACP ignoring `fusionTier` ([#5604](https://github.com/github/copilot-cli/issues/5604)), and failed ACP permission requests recorded as user denials that end the agent's turn ([#5514](https://github.com/github/copilot-cli/issues/5514)) all produce behavior users can't predict or explain.
- **Context accounting is inaccurate at the edges.** A pasted PDF estimated at ~620k tokens vs. ~31k real caused unnecessary compaction ([#5517](https://github.com/github/copilot-cli/issues/5517)) — the same class of bug previously reported for images (#2936).
- **Strict validation without a migration path.** 1.0.128's skill frontmatter validation ([#5774](https://github.com/github/copilot-cli/issues/5774)) rejects fields the official VS Code documentation tells authors to use — a documentation/implementation mismatch that breaks existing plugins.
- **Permissions friction in unattended modes.** Repeated macOS approval dialogs for SDK-launched headless sessions ([#5753](https://github.com/github/copilot-cli/issues/5753)) and autopilot denying pre-approved actions ([#5783](https://github.com/github/copilot-cli/issues/5783)) undermine the core value proposition of unattended agent runs.

---
*Source: github.com/github/copilot-cli — data captured 2026-12-19. 46 issues updated in last 24h; 0 PRs; releases v1.0.129 and v1.0.129-5.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-19

## 1. Today's Highlights

OpenCode v2.6.4 shipped with the long-requested **consolidated sessions sidebar** (top Tabs or a clean ungrouped sidebar, with optional project grouping and shared sections). Meanwhile, the issue tracker is dominated by **free-tier quota confusion** (multiple reports of reset times being postponed without restoring access) and a cluster of **Desktop/web UI regressions** (Android Chrome hang, Firefox double-scroll, right-drag handling, completion sound firing on every step). Notably, two long-standing core bugs — MCP subprocess multiplication (#37844) and consecutive user messages breaking strict Mistral-style templates (#19840) — both received PRs/updates today.

## 2. Releases

**v2.6.4** — Sessions sidebar is back and consolidated. Users can now choose between the classic top Tabs layout or a sidebar showing a clean, ungrouped list of open tabs in their own order (or all recent sessions). Additional structure options include grouping open tabs by project and adding shared sections. This directly addresses a recurring UX complaint about session navigation in V2.

## 3. Hot Issues

1. **[#63920](https://github.com/anomalyco/opencode/issues/63920)** — Idle sessions gain `time_updated` after a service restart and jump to the top of the list. *14 comments.* Reproduced and simulated; a storage-layer bug that quietly corrupts the session ordering users rely on. High engagement because it's silent and confusing.
2. **[#37844](https://github.com/anomalyco/opencode/issues/37844)** — Core: cached locations multiply MCP subprocesses. *11 comments, 2 👍.* A live snapshot showed ~10 repeated MCP process groups under one healthy service. Resource-exhaustion risk for multi-workspace users; now addressed by a PR (see #73253).
3. **[#72478](https://github.com/anomalyco/opencode/issues/72478)** — Usage limit hit too fast, reset times keep sliding (7 → 10 → 1). *10 comments.* Closed/pending-close, but emblematic of the free-tier quota complaints flooding the tracker today.
4. **[#40689](https://github.com/anomalyco/opencode/issues/40689)** — Feature: autocomplete skill invocations in the middle of a prompt (currently only at prompt start). *10 comments, 5 👍.* Strongly upvoted workflow improvement for power users.
5. **[#72109](https://github.com/anomalyco/opencode/issues/72109)** — Desktop permission prompt hides "Allow once" behind a dropdown, steering users toward "Always allow." *8 comments, 11 👍 — highest upvote count in this batch.* A meaningful security-UX concern; already has a fix PR (#73250).
6. **[#65992](https://github.com/anomalyco/opencode/issues/65992)** — Desktop: option to keep models in provider groups or disable the "Recent" section in the model picker. *7 comments, 5 👍.* Repeated complaint that "Recent" destroys muscle memory for provider-organized model lists.
7. **[#72929](https://github.com/anomalyco/opencode/issues/72929)** — Accepted tool call not executed for 101 minutes while user away; executes 32s after interaction. *6 comments.* A striking, hard-to-explain stall pattern suggesting scheduler/background-throttle interference.
8. **[#71940](https://github.com/anomalyco/opencode/issues/71940)** — macOS: `opencode-cli serve` exceeds the 24.86 KB/s disk-write limit due to many small SQLite commits during agent turns. *6 comments.* Power-consumption/SSD-wear concern with clear technical detail.
9. **[#64632](https://github.com/anomalyco/opencode/issues/64632)** — **Undo deletes ignored files (.env, build/) when the undone step edited .gitignore.** *4 comments, severity:high.* Data-loss bug: redo does not restore the files. This is one of the most serious open issues in the tracker.
10. **[#56016](https://github.com/anomalyco/opencode/issues/56016)** — Desktop (Windows): "failed to start server" when `%APPDATA%` cannot execute programs. *5 comments.* Persistent Windows deployment blocker caused by the CLI copy-to-APPDATA startup model.

Also worth watching: **[#73207](https://github.com/anomalyco/opencode/issues/73207)** (completion sound fires per intermediate step on macOS 2.6.1) and **[#73189](https://github.com/anomalyco/opencode/issues/73189)** (Android: OpenAI stream ends without `finish_reason`, ECONNRESET).

## 4. Key PR Progress

1. **[#73253](https://github.com/anomalyco/opencode/pull/73253)** — `feat(core)`: pool global and fixed-cwd local MCP servers by default. Closes #37844. Directly attacks the MCP subprocess explosion — high-impact resource fix.
2. **[#73250](https://github.com/anomalyco/opencode/pull/73250)** — `fix(desktop)`: make "Allow once" the primary permission action. Fixes #72109; swaps the split-button default away from "Always allow." Quick, high-value security-UX win.
3. **[#73258](https://github.com/anomalyco/opencode/pull/73258)** — `feat(goal)`: handle over-limit objectives in the composer. Keeps the user's prompt visible instead of losing it when `/goal` exceeds 4,000 characters; closes #73254.
4. **[#73257](https://github.com/anomalyco/opencode/pull/73257)** — `fix(desktop)`: preserve failed slash-command drafts after draft promotion and with waiting attachments. Complements #73258 on the draft-loss problem.
5. **[#73236](https://github.com/anomalyco/opencode/pull/73236)** — `feat(desktop)`: add proxy settings for requests and subprocesses. New Settings › Network with one proxy address and two independent switches — a notable enterprise/network-restricted-environment feature.
6. **[#73234](https://github.com/anomalyco/opencode/pull/73234)** — `fix(desktop)`: forward right mouse button press, drag moves, and release in browser pane. Closes #73232; restores right-drag gestures (mouse gestures, canvas apps) in the embedded browser.
7. **[#73260](https://github.com/anomalyco/opencode/pull/73260)** — `refactor(desktop)`: move six state machines into `opencode-runtime`. Part of a sustained architectural push (see #73256, #73263) separating headless logic from the desktop shell.
8. **[#73273](https://github.com/anomalyco/opencode/pull/73273)** — `perf(desktop)`: stack-buffer per-frame view keys across 32 files. Eliminates ~40 transient `format!` heap allocations per frame while keeping retained keys byte-identical.
9. **[#73272](https://github.com/anomalyco/opencode/pull/73272)** — `perf(desktop)`: FxHash, zero-alloc keys/case folding, and outlining in `opencode-pickers`. One of a large "Wave 14" performance series targeting hashing and monomorphization overhead.
10. **[#73256](https://github.com/anomalyco/opencode/pull/73256)** — `refactor(desktop)`: extract `opencode-feature-plugin-dormancy` crate. Extracts 7 decoupled plugin dormancy/sweep/poll-gating modules into a standalone Tier-2 crate.

*Pattern note:* PRs #73248–#73273 are almost entirely from a single contributor (Hona) driving a coordinated performance/refactor wave on the desktop Rust codebase — worth noting for review bandwidth.

## 5. Hot Discussions

No Discussions data was provided in the source dataset, so this section is omitted.

## 6. Feature Request Trends

- **Session/tab organization & customization**: consolidated sidebar (shipped in v2.6.4), per-tab custom accent colors (#54364), keep models in provider groups / disable "Recent" (#65992). Users want their workspace layout to be stable and personalized.
- **Prompt-composer ergonomics**: mid-prompt skill autocomplete (#40689), `/goal` over-limit handling (#73258), draft preservation on failure (#73257).
- **Network/proxy configurability** (#73236) — first-class proxy settings for both HTTP requests and subprocesses.
- **Permission granularity & safety defaults**: "Allow once" as primary action (#72109/#73250) reflects demand for safer defaults.
- **Storage/undo correctness**: undo deleting ignored files (#64632) and session ordering stability (#63920) show demand for trustworthy state management over new surface features.

## 7. Developer Pain Points

1. **Free-tier quota behavior is the loudest complaint today.** Multiple issues (#72478, #73057, #73062, #73063) report reset times that keep postponing without restoring access — including Russian-language reports. The volume and repetition suggest a systemic quota/reset bug, not user error.
2. **Desktop UI regressions across platforms**: Android Chrome hang on reload (#72972), Firefox double-scroll per wheel notch (#73216), mobile model-picker chevron not collapsing (#73214), right-drag not reaching pages (#73232), completion sound per intermediate step (#73207), and video preview crashing the GUI (#72769).
3. **Resource consumption**: MCP subprocess multiplication (#37844), excessive SQLite disk writes on macOS (#71940), and the general request to shrink the binary vs. Bun (#73038).
4. **Windows startup fragility**: the copy-CLI-to-`%APPDATA%` model breaks when that path can't execute programs (#56016).
5. **Strict chat-template incompatibility**: consecutive `user` messages break Mistral-style Jinja templates (#19840, #73194) — a long-lived core issue resurfacing with new providers.
6. **Session storage integrity**: idle sessions reordering after restarts (#63920) and the high-severity undo data-loss bug (#64632).

---
*Generated from GitHub activity for anomalyco/opencode on 2026-12-19. Comment counts and reactions as reported in the source data.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-19

## Today's Highlights

A notably heavy triage day: the maintainers closed 24 of the 29 issues touched in the last 24 hours, including long-standing items like the ModelScope provider request (#8393) and the weekend-closed connection error thread (#3679). Meanwhile, community work is converging on two durable themes: **compaction correctness** (summary growth, token accounting, and summary fidelity) and **Windows/Pi Roam environment robustness**, with a stacked PR series from @petrroll addressing directory-listing and MCP stdio lifecycle failures. A number of UI/UX polish PRs for pi-roam's onboarding and Home view also landed or were revised.

## Releases

No new releases in the last 24h. The most recent shipped artifacts referenced in today's issues are `@earendil-works/pi-ai@1.10.0` and `pi 1.10.0` (on Bun 1.4.4).

## Hot Issues

1. **#12242 — Compaction summary grows 17k → 164k chars over nine compactions** [OPEN]
   The most consequential open bug right now: the update prompt instructs the model to "PRESERVE all existing information," producing unbounded growth and a 588-second, 75k-token ninth compaction. It ties directly into token-accounting complaints elsewhere. 8 comments and still open — clearly not yet resolved.
   https://github.com/earendil-works/pi/issues/12242

2. **#12770 — Disposing a subagent session breaks parent virtual models ("extension ctx is stale")** [OPEN]
   Subagents share the parent's `ModelRuntime` and reload extensions, so a `registerVirtualModel()` call in the child replaces the parent's route and binds it to a dead context. This is an architectural issue for anyone building model-alias or routing extensions. 5 comments.
   https://github.com/earendil-works/pi/issues/12770

3. **#13258 — pi-durable: support extension work at run boundaries** [OPEN]
   Requests that Durable await extension work even on failure or user Stop — motivated by a Git-snapshot undo/redo extension. This is one of the few forward-looking feature issues still open after the triage sweep.
   https://github.com/earendil-works/pi/issues/13258

4. **#13264 — Bundled opencode-go catalog in pi-ai 1.10.0 is stale** [CLOSED, 👍1]
   Missing `deepseek-v4.1-flash-fast` and `muse-ember-1.1`, still lists `muse-ember-1.1-free`. The author included an AI disclosure. Catalog staleness in shipped bundles undermines provider support out of the box.
   https://github.com/earendil-works/pi/issues/13264

5. **#12803 — Compaction keeps far more than `keepRecentTokens` with OpenAI Responses reasoning models** [CLOSED]
   `estimateTokens()` sizes thinking blocks by `block.thinking.length`, which is empty for OpenAI Responses with `store: false` — the real payload lives in the encrypted `thinkingSignature`. This is the token-accounting counterpart to #12242.
   https://github.com/earendil-works/pi/issues/12803

6. **#13304 — Compaction summaries incorrectly include failed file reads** [CLOSED]
   A failed read (ENOENT) is recorded as read in the summary, which can cause the model to silently skip those files on later turns. Small bug, potentially serious downstream effects on agent reliability.
   https://github.com/earendil-works/pi/issues/13304

7. **#13309 — Codemode halts with "grammar tool input ... changed non-monotonically"** [CLOSED]
   Intermittent turn-stopping failure on the OpenAI Responses transport (GPT-6.3 Astra, Astra Fast, Sol), requiring manual intervention. The str
   https://github.com/earendil-works/pi/issues/13309

8. **#13127 — Every 429 becomes "ChatGPT usage limit" in openai-codex-responses** [CLOSED]
   Non-ChatGPT models behind an OpenAI-compatible proxy report the wrong quota error, misdirecting users debugging 429s. Provider-agnostic error classification is the underlying ask.
   https://github.com/earendil-works/pi/issues/13127

9. **#13321 — p4 Machines over SSH: AGENTS.md/mcp.json fail with "chord: this context carries no worker host"** [CLOSED]
   Pi Roam logs a repeated harness-context error on SSH hosts, breaking config loading. Notable because it's part of a cluster of Pi Roam environment issues surfacing this week.
   https://github.com/earendil-works/pi/issues/13321

10. **#13319 — `pi -p` exits 0 with empty output on DeepSeek token-limit stop** [CLOSED]
    HTTP 200, `stopReason: "length"`, zero bytes on stdout and stderr. Silent-empty-output behavior is dangerous for scripting and CI use; combined with #13315 (port restrictions) and #3679, it points to a rough edge in headless/proxied deployments.
    https://github.com/earendil-works/pi/issues/13319

## Key PR Progress

1. **#13335 — fix(durable): directory readers report entries they can't read instead of failing the page** [OPEN]
   Fixes the Windows `@/` EPERM crash on files like `C:\DumpStack.log.tmp` by making `lstat` failures non-fatal per entry.
   https://github.com/earendil-works/pi/pull/13335

2. **#13336 — fix(env, pi-roam): report unreadable entries; Windows daemon lists from scan** [OPEN, stacked on #13335]
   Propagates the Durable `DirPage.unreadable` change through pi-env and Pi Roam.
   https://github.com/earendil-works/pi/pull/13336

3. **#13333 — fix(env, pi-roam): MCP stdio servers start through pi-env's daemon** [OPEN]
   Fixes Windows process-tree leaks where `npx`/`uvx`/`.cmd` launchers exit before `taskkill /T` can reach them.
   https://github.com/earendil-works/pi/pull/13333

4. **#13328 — fix(env): agent Windows service status reads no schtasks text** [OPEN]
   Replaces English "Running" string matching (broken on localized Windows, e.g. German "Wird ausgeführt") with locale-independent detection.
   https://github.com/earendil-works/pi/pull/13328

5. **#13323 — feat(env, pi-roam, p2): terminal profiles** [OPEN]
   Lets a machine declare which shell its commands and terminals should use, replacing two hand-synchronized hard-wired shell choices across Node and Rust.
   https://github.com/earendil-works/pi/pull/13323

6. **#13312 — fix(ai): do not retry terminal HTTP errors on openai-codex SSE transport** [OPEN]
   Fixes #12153: 400/401/403/404 responses were caught and retried by the transport-failure catch block. Important for latency and error correctness on Codex.
   https://github.com/earendil-works/pi/pull/13312

7. **#13320 — feat(pi-roam): animated working mark builds a cube from Pi pieces** [OPEN]
   Replaces the braille comet with a 27-piece animated 3×3×3 cube; a run's line turns as a prism. Purely visual, but a noticeable identity change for the TUI.
   https://github.com/earendil-works/pi/pull/13320

8. **#13318 — feat(coding-agent): extensions observe individual follow-up submissions** [CLOSED, shared anyway]
   Author notes it is auto-closed but shared for implementation/regression-test value, referencing #10317 and #12333. Useful groundwork for mobile/client integrations.
   https://github.com/earendil-works/pi/pull/13318

9. **#13325 — fix(p4): pin Node v26.13.1 for Windows x64 and arm64** [CLOSED]
   Completes the pins missing for Windows (macOS/Linux and pi-env Windows daemons were already pinned). Same change resubmitted as #13324 after closure.
   https://github.com/earendil-works/pi/pull/13325

10. **#13305 — feat(pi-roam): returning Home is the first-run page in returning mode** [CLOSED]
    Restructures Home so the returning view and the first-run view share layout, eliminating movement/resize glitches. Part of a cluster of onboarding refinements (#13308, #13314, #13306, #13292).
    https://github.com/earendil-works/pi/pull/13305

## Feature Request Trends

- **Provider coverage and catalog freshness**: built-in providers beyond the current set (#8393 ModelScope), and reliable bundled catalogs for opencode-go and Nix-pinned model catalogs (#13264, #13334).
- **Extension lifecycle control**: deferred tool exposure via `settings.json` (#13313) and durable extension execution at run boundaries (#13258).
- **Terminal/UX configuration**: opt-out of auto-opening OSC 8 links in fullscreen (#13303), detection of Zellij's native terminal (#13327), and terminal profiles per machine (#13323).
- **Client observability**: RPC delivery vs. acceptance distinction for queued inputs (#13310) and per-submission follow-up events for extension authors (#13318).
- **Resilience in restricted environments**: proxy/port workarounds (#13315) and correct retry classification on alternative transports (#12153).

## Developer Pain Points

1. **Compaction is the #1 reliability theme.** Three separate issues this cycle (#12242, #12803, #13304) describe summary bloat, incorrect token estimation for OpenAI Responses reasoning models, and summaries asserting files were read when they weren't. The "PRESERVE all existing information" instruction is producing explicitly worse outcomes over long sessions.

2. **Windows and Pi Roam environment fragility.** A stacked series (#13326 → #13332/#13335 → #13336) all stem from one reproducible failure: `@/` autocomplete breaking on unreadable Windows system files. Combined with MCP stdio orphan processes (#13333) and localized `schtasks` parsing (#13328), cross-platform correctness is a visible, sustained maintenance load.

3. **Silent failures and misleading errors.** `pi -p` exiting 0 with no output (#13319), generic "ChatGPT usage limit" for non-ChatGPT 429s (#13127), and a blank `/handoff` editor on failed generation (#13331) all share a root cause: errors are classified or surfaced incorrectly, making debugging expensive.

4. **Config source-of-truth drift.** Package install and `pi update --extensions` read different npm configs (#13307); the Nix model catalog lags the resolver default (#13334); bundled provider catalogs ship stale (#13264). Developers want one authoritative configuration surface.

5. **Platform detection gaps.** Zellij's native terminal (#13327), macOS git-branch polling gated to WSL (#13311), and `grep`/`find` disagreeing on `.gitignore` outside git repos (#13271) show that capability and environment detection remains ad hoc rather than generalized.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-19

## 1. Today's Highlights

No new releases landed in the last 24 hours, but CI instability continues to dominate: the `qwen-code-dev-bot` filed fresh failure reports (#21250, #21314, #21246) across core, `qwen serve`, and the Managed Agent gate. Meanwhile, the Web Shell and serve performance track maintained heavy momentum, with wenshao landing a dense batch of perf/UX PRs (#21215, #21219, #21207, #21304, #21293) covering ETag caching, autofix watch scaling, and Managed Agent startup latency. Community attention also converged on two behavioral regressions: the unchanged-read dedup stub (#21297) and streamed-reply pauses in Managed Agent (#21254).

## 2. Releases

No new releases in the last 24h.

## 3. Hot Issues

1. **[#19676](https://github.com/QwenLM/qwen-code/issues/19676)** — Main CI failure in `ts-file-size-ratchet.test.js` (139 comments). The single most-commented issue in the window; the size ratchet keeps tripping as production files grow, making it a proxy signal for the codebase's bulk-expansion problem.
2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — Main CI failed with "no test identified" (81 comments). Highlights a gap in failure attribution: the bot reports a break without naming the culprit test, forcing manual triage.
3. **[#17045](https://github.com/QwenLM/qwen-code/issues/17045)** — Tracking: land the 1.0 Preview loop kernel on `main` one surface at a time (28 comments, P1). The architectural centerpiece of the 1.x roadmap — event-driven `query()` kernel migration.
4. **[#21250](https://github.com/QwenLM/qwen-code/issues/21250)** — New Managed Agent gate failure: `WorkspaceCreationAdmissionLockMySqlIT` locking resolution (22 comments). Fresh evidence that MySQL-backed admission locking is a fragile area.
5. **[#21314](https://github.com/QwenLM/qwen-code/issues/21314)** — `run-qwen-serve.live-discovery-retry.test.ts` HTTPS list retry warning (16 comments). Serve discovery retry logic is flaky under test conditions.
6. **[#10908](https://github.com/QwenLM/qwen-code/issues/10908)** — CI test time bound by module import cost, not scheduling (11 comments, P2). Quantifies the pain: `cli` spent 2223s collecting vs 1372s testing — a structural build-health issue.
7. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** — Tracking: move `qwen serve` into its own `@qwen-code/serve` package (9 comments, P1). 197 intra-package imports make this a high-risk refactor with broad payoff.
8. **[#21254](https://github.com/QwenLM/qwen-code/issues/21254)** — Perf: reduce pause between streamed replies when a Turn consumes queued input (5 comments, P2). User-visible latency >1s at turn transitions in Managed Agent.
9. **[#21297](https://github.com/QwenLM/qwen-code/issues/21297)** — Unchanged-read dedup now stubs ranged re-reads and cannot be disabled; non-thinking models loop on it (4 comments, P2). A functional regression that strikes directly at agent reliability.
10. **[#21268](https://github.com/QwenLM/qwen-code/issues/21268)** — Evaluate Bun AOT for faster CLI/ACP cold starts and lower memory (5 comments, P3). Future-facing: positiones startup latency and memory as first-class metrics.

## 4. Key PR Progress

1. **[#21104](https://github.com/QwenLM/qwen-code/pull/21104)** — feat(ci): diff-scoped production folder-shape guardrail. Restricts new structural drift to changed files only — pragmatic CI hygiene.
2. **[#21215](https://github.com/QwenLM/qwen-code/pull/21215)** — perf(serve): scheduled-task fast ETag, worktree ancestor lstat dedup, sidecar mask rebuild. Session-list path optimization with A/B evidence.
3. **[#21310](https://github.com/QwenLM/qwen-code/pull/21310)** — fix(web-shell): remove mock-route RPC storm and cold-boot tax behind E2E smoke timeouts. Directly targeted at the recurring Web Shell E2E flakiness.
4. **[#21227](https://github.com/QwenLM/qwen-code/pull/21227)** — feat(core,acp-bridge,cli): turn critical-path timing and milestones. Introduces per-turn milestone instrumentation — exactly the observability the perf backlog needs.
5. **[#21231](https://github.com/QwenLM/qwen-code/pull/21231)** — feat(core): track memory usage and rank private indexes. Memory ledger + index ranking on a 1,300-topic fixture.
6. **[#21097](https://github.com/QwenLM/qwen-code/pull/21097)** — perf(serve): lazy worktree standby pool and `hooksPath` fast path. Cuts session-create latency.
7. **[#21219](https://github.com/QwenLM/qwen-code/pull/21219)** — perf(serve): scale autofix-pr watches with incremental delta, hot/cold tiering, weak ETag 304. Watch scalability under many concurrent PRs.
8. **[#21304](https://github.com/QwenLM/qwen-code/pull/21304)** — refactor(channels): share managed channel ledger, driver, and protocol helpers. De-duplicates the reliability state machine across Legacy daemon and Managed Agent paths.
9. **[#21293](https://github.com/QwenLM/qwen-code/pull/21293)** — perf(managed): speed up local Managed Agent startup and graceful shutdown. Zero-wait work-poll handshake reduces control-plane admission overhead on H2 and MySQL/MariaDB.
10. **[#21207](https://github.com/QwenLM/qwen-code/pull/21207)** — feat(sdk,web-shell): surface ACP tree memory pressure, perf snapshot, and workspace runtime stop. Surfaces operational signals in the Daemon Status dashboard.

## 5. Hot Discussions

No discussion data was provided for this window; section omitted.

## 6. Feature Request Trends

- **Serve/ACP feature parity**: `tools.executionSandbox` support in `qwen serve`/ACP for the VS Code Companion ([#19577](https://github.com/QwenLM/qwen-code/issues/19577)); standard ACP `elicitation/form` for `ask_user_question` ([#21136](https://github.com/QwenLM/qwen-code/issues/21136)).
- **Performance as a first-class goal**: latency and memory reduction requests span Bun AOT evaluation for cold starts ([#21268](https://github.com/QwenLM/qwen-code/issues/21268)), streamed-reply transition pauses ([#21254](https://github.com/QwenLM/qwen-code/issues/21254)), and warmed-binding reuse to avoid redundant Worker attestation ([#20699](https://github.com/QwenLM/qwen-code/issues/20699)).
- **SDK depth**: in-process MCP tool runtime for the Java SDK ([#21298](https://github.com/QwenLM/qwen-code/issues/21298)) — letting Java apps register local tool handlers without spawning a separate MCP server.

## 7. Developer Pain Points

- **CI noise and attribution failures**: the bot-authored "Provisional" CI reports dominate the issue tracker (#19676, #20732, #21250, #21314, #20832, #16860). Many explicitly note the failure may already be superseded, yet they accumulate hundreds of comments — signaling a triage/auto-close gap rather than real breakage.
- **Test collection cost outweighs execution**: import overhead, not scheduling, bound CI time (#10908: 2223s collect vs 1372s test). This drags feedback cycles even when tests pass.
- **Flaky-test churn**: repeated deflake filings (#21329, #21328, #21311) and the "autofix/skip" label indicate the patrol tooling is generating more work than it resolves.
- **Behavioral regressions in core agent logic**: the unchanged-read dedup stub ([#21297](https://github.com/QwenLM/qwen-code/issues/21297)) can loop non-thinking models; prose loss in the task-notification leak filter ([#21274](https://github.com/QwenLM/qwen-code/issues/21274)). These are high-impact, low-visibility correctness bugs.
- **Package boundary debt**: `qwen serve`'s 197 intra-CLI imports ([#19476](https://github.com/QwenLM/qwen-code/issues/19476)) make modularization risky and slow, compounding as the daemon surface grows.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*