# AI CLI Tools Community Digest 2026-12-21

> Generated: 2026-12-21 00:21 UTC | Tools covered: 7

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

# AI CLI Tools Cross-Comparison Report — 2026-12-21

---

## 1. Ecosystem Overview

The AI CLI tooling ecosystem has entered a **post-launch consolidation phase**: all major tools now ship on short release cadences (alphas, nightlies, patch releases), and community attention has shifted from "does this work?" to **reliability, cost control, and session continuity**. A striking cross-cutting pattern is that *no* tool shipped a headline feature today — the visible work is stabilization, packaging fixes, and triage. The most consistent dissatisfaction across every tracker is **opaque usage-allowance accounting and silent failures** (blocked domains, zero-tool subagents, cache invalidation, false-positive model downgrades), suggesting the industry has under-invested in observability relative to capability. Simultaneously, **multi-agent orchestration and cross-machine session portability** are emerging as the next competitive frontier, with users explicitly benchmarking tools against each other.

---

## 2. Activity Comparison

| Tool | Issues (updated today) | PRs (updated today) | Discussions | Releases (last 24h) | Community Channel Notes |
|---|---|---|---|---|---|
| **Claude Code** | 50 | 1 | N/A (none provided) | No | Issues-only community |
| **OpenAI Codex** | ~15 trending + more | ~15+ (bot sweep) | 12 active threads | `rust-v0.180.0-alpha.12` | Issues + Discussions |
| **Gemini CLI** | ~10 hot | 10 | N/A (none provided) | No | Issues + PRs only |
| **GitHub Copilot CLI** | 16 (12 open, 4 closed) | 0 | N/A (none provided) | No | Issues-only |
| **OpenCode** | 10 hot | 10+ (26-PR series) | N/A (none provided) | **v2.6.6** | Issues + PRs |
| **Pi** | 25 (+16 closed) | 10 | 3 threads | No | Issues + PRs + Discussions |
| **Qwen Code** | ~12 notable | 12 | N/A (none provided) | **v0.30.9** + nightly + SDK + Desktop | Issues + PRs |

**Observations:**
- **Claude Code** has by far the highest single-issue engagement (269 comments / 371 👍 on one issue) but is the least transparent in PR throughput (1 PR/24h), consistent with a closed-source product repo.
- **Qwen Code** and **OpenCode** are the most release-active today, both shipping versioned updates with packaging/performance fixes.
- **Codex** shows the clearest automated/maintainer pipeline (bot rebase sweep + 15+ PRs), whereas **Pi** and **Gemini CLI** show sustained human contributor activity on structure and correctness.
- **Copilot CLI** had zero PR activity — a mature-stabilization signal, or a bottleneck, depending on interpretation.
- **N/A discussions**: Claude Code, Gemini CLI, Copilot CLI, OpenCode, and Qwen Code did not surface Discussion data; this reflects channel structure (Issues/PRs only), not inactivity.

---

## 3. Shared Feature Directions

Several requirements appear independently across three or more communities — the strongest validation signal available.

| Direction | Tools | Specific Shared Need |
|---|---|---|
| **Cross-machine / cross-device session portability** | Claude Code (#28300, #31992, #98937, #118789), Codex (#40558, #47196), Copilot CLI (#5656, #5825), OpenCode (#74108) | Resume, hand off, and move sessions between CLI↔CLI, cloud↔desktop, and desktop↔mobile without losing state |
| **Multi-agent / cross-session communication** | Claude Code (#28300 a2a protocol), Codex (Discussion #69040), Gemini CLI (#18287), Qwen Code (#15082) | Agents coordinating across machines/sessions; explicit requests for an Agent-to-Agent protocol |
| **Subagent reliability & correct status reporting** | Gemini CLI (#22323 MAX_TURNS as GOAL), Copilot CLI (#5822 zero-tool subagents), Codex (#68860 Astra subagent rejection) | Subagents that fail silently or misreport success undermine trust |
| **Usage-allowance / cost transparency** | Codex (#67784, #68148, #69357), Claude Code (#113496, #117436, #100082), Pi (#13419, #13413) | Separate accounting pools, no surprise depletions, no silent cache-invalidation costs |
| **Plugin/skill lifecycle & contracts** | Copilot CLI (#5774 validator drift, #5826 version pinning), Claude Code (plugin hook fixes), OpenCode (#74172 standalone screens), Pi (#13420) | Versioned plugins, documented frontmatter contracts, introspection APIs |
| **Sandboxing & destructive-command guardrails** | Gemini CLI (#19873, #22672, PR #30967), Codex (Skydive/sandbox errors), OpenCode (#74156) | Opt-in command substitution, OS-level sandboxing, protection against `git reset --force` |
| **Context efficiency / compaction control** | Pi (#7553, #12242, #13403), Gemini CLI (#22745 AST-aware), Claude Code (auto-compaction adjacent) | Tunable compaction, AST-aware reads, bounded summary growth |
| **Windows as a second-class citizen** | Codex (#69271 install, #69408 sandbox), Copilot CLI (#5656), OpenCode (#74156 WARP crash, #69658 MCP quoting), Qwen Code (#13065 PowerShell) | Install, sandbox, and dependency failures unique to Windows |

---

## 4. Differentiation Analysis

**Claude Code (Anthropic)** — *Highest-stakes enterprise workflows.* The tracker conveys a professional/e-commerce/dev-ops audience (Amazon block, drone/CCTV/ADB cyber false-positives, subagent model-routing). Its differentiation is deep integration (Claude in Chrome, Projects Beta) — but safety-filter overreach and billing opacity are its defining community risks. Target: developers whose workflows touch browser automation and regulated domains.

**OpenAI Codex** — *Platform-scale engineering with the heaviest automation.* Codex shows the most mature CI/PR automation (`copyberry[bot]` sweeps) and the broadest feature surface (app-server, TUI, Skydive computer-use, Guardian tests). Its differentiation is **architectural extensibility** — repository-owned governance (#65305), app-server protocols, model-selectable context injection. Target: power users building on top of Codex as a platform. Its weakness is entitlement/capability mismatches (Astra advertised-but-rejected).

**Gemini CLI (Google)** — *Subsystem correctness and context efficiency.* Gemini's tracker is unusually focused on **agent-internal observability** (misreported termination reasons, AST-aware tooling, tool-overload at >128 tools). Its differentiation is a research-leaning, self-awareness agenda (#21432, #22745 EPIC) — building the model to understand its own CLI surface. Target: users pushing context-efficiency and multi-MCP-tool workflows.

**GitHub Copilot CLI** — *Plugin ecosystem and IDE parity.* Copilot's defining theme is the **VS Code plugin/skill contract** — its sharpest bug (#5774) is a validator rejecting officially documented fields. It differentiates by inheriting GitHub's marketplace and IDE documentation as its spec. Target: IDE-native developers extending Copilot, sensitive to doc/behavior drift.

**OpenCode (Anomaly)** — *Desktop-first polish and performance engineering.* OpenCode is the most active on **UI/UX and rendering performance** (split-loader consolidation, first-frame wins, macOS overlay scrollbar fixes). Its differentiation is a GUI/Desktop emphasis absent from peers, paired with an active plugin-platform expansion push. Target: desktop-centric developers who value responsive UI.

**Pi (Earendil)** — *Long-session durability and vendor-neutrality.* Pi's standout issues are **cache invalidation economics and compaction pathology** — deeply technical, cost-aware concerns. Its major rename (p4→pi) signals a platform refactor. Target: users running extended sessions against mixed/local providers (llama.cpp, ChatGPT OAuth), who care most about cost determinism.

**Qwen Code (Alibaba)** — *Managed-agent infrastructure and modularity.* Qwen is the clearest on **enterprise managed-agent architecture** (capacity modeling, dynamic SSH nodes, workspace lease retries) and refactoring (#19476 serve extraction, ACP-bridge split). Target: teams deploying agents server-side. Its weakness is CI-noise drowning signal.

---

## 5. Community Momentum & Maturity

**Momentum ranking (qualitative, based on activity + open signal strength):**

| Tier | Tools | Rationale |
|---|---|---|
| **High momentum, iterating fast** | OpenCode (v2.6.6, 26-PR perf series), Qwen Code (multi-artifact release), Codex (alpha + 15 PRs + bot sweep) | Active shipping + structural refactoring |
| **High engagement, slower shipping** | Claude Code (50 issues, 1 PR) | Enormous user demand signal; release velocity opaque (closed-source) |
| **Steady, community-driven** | Gemini CLI (10 PRs, deep subsystem bugs), Pi (25 issues, major rename) | Human-contributed correctness + structure work |
| **Stabilized / slow cadence** | GitHub Copilot CLI (0 PRs, 16 issues) | Mature but possibly bottlenecked; plugin regression is the live story |

**Maturity signals:**
- **Most mature tooling discipline:** Codex and Qwen Code (automated CI, bot PR sweeps, nightly channels).
- **Most mature *community* responsiveness:** OpenCode and Pi — high PR-to-issue ratio on real user fixes (attachments, undo, scrollbars, scrollback).
- **Least mature / fastest-growing pains:** Copilot CLI (plugin contract instability on 1.0.128) and Claude Code (architectural gaps in session portability).
- **Most fragile ecosystems:** Every tool has a distinct "silent failure" class — Claude Code (safety false-positives + model downgrade), Codex (entitlement mismatch), Gemini (GOAL-as-success), Copilot (zero-tool subagents), OpenCode (`--auto` background stalls), Pi (cache invalidation), Qwen (streaming hangs).

**Verdict:** No tool is dominant. Codex leads on platform architecture; OpenCode and Qwen lead on shipping velocity; Claude Code leads on raw engagement but lags on issue closure transparency; Gemini, Pi, and Copilot occupy distinct correctness-focused niches.

---

## 6. Trend Signals

**For developers and technical decision-makers:**

1. **Session lifecycle is the next battleground.** Every single tool has an open cross-machine or cross-device continuity request. Teams should expect and demand session portability as a baseline requirement in 2027 tooling evaluations; today, *none* deliver it reliably.

2. **Cost observability is a trust crisis, not a pricing problem.** The recurring pattern — allowance collapses "in hours instead of days," subagents silently running on expensive parent models, MCP metadata invalidating prompt caches — means **cost predictability may soon outweigh raw capability** in tool selection for cost-sensitive teams. Validate cost behavior on real workloads before committing.

3. **Silent success-misreporting is the most dangerous bug class.** Gemini reporting `GOAL` on failure, Copilot subagents with zero tools producing plausible answers, Pi's `edit` corrupting files while reporting success — these are *automation-trust* failures. Any team running unattended agents should instrument for **grounded verification**, not status codes.

4. **Subagent orchestration is maturing but fragile.** Cross-tool demand for a2a protocols (Claude Code, Codex, Gemini, Qwen) is real, but current subagent reliability is inconsistent enough that multi-agent workflows should be treated as experimental.

5. **Plugin/skill ecosystems need supply-chain hygiene.** Version pinning (Copilot #5826), documented contracts (Copilot #5774), and introspection APIs (Pi, OpenCode) are emerging demands. Expect plugin versioning and signing to become table stakes.

6. **Windows remains the ecosystem's weakest link.** Independently, every tool shows Windows-specific install, sandbox, or dependency breakage. Teams standardizing on Windows should pilot-extensively before rollout.

7. **Safety filters are a recurring productivity tax.** Claude Code's Amazon/cyber blocks and Codex's manuscript cryptanalysis refusal show over-broad safety enforcement halting legitimate work — a latent governance risk for regulated-industry adopters.

8. **The "harness vs. model" separation debate is beginning.** Qwen Code #14004 (separate harness from subscription) and Pi's "harness tax" measurement (Discussion #13275) signal a coming industry conversation about **baseline context overhead and provider independence** — worth tracking for anyone modeling long-term tooling costs.

---

*Report compiled 2026-12-21. All counts reflect values shown in source digests for the preceding 24 hours. Where Discussion data was not provided, channels are marked N/A rather than inactive.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data snapshot: 2026-12-21 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by community attention)

| # | Skill / PR | Function | Discussion Highlights | Status |
|---|-----------|----------|----------------------|--------|
| 1 | **mcp-builder** — [#1742](https://github.com/anthropics/skills/pull/1742) | Scaffolds MCP servers; this PR fixes the `streamablehttp_client` → `streamable_http_client` rename in mcp≥2 and adds custom-header support | Breaking API change in MCP v2 broke the builder; parallel work on eval robustness in [#2211](https://github.com/anthropics/skills/pull/2211) | OPEN |
| 2 | **skill-creator** — [#1298](https://github.com/anthropics/skills/pull/1298), [#1681](https://github.com/anthropics/skills/pull/1681), [#1997](https://github.com/anthropics/skills/pull/1997) | Meta-skill for authoring/validating Skills; PRs fix trigger-eval isolation, Windows subprocess handling, standalone execution, and YAML frontmatter parsing | The most-patched skill in the repo — the community is effectively hardening the Skill-authoring toolchain itself | OPEN |
| 3 | **notion-spec-to-implementation + quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245) | Converts product/tech specs into actionable Notion tasks with acceptance criteria; plus a resume-auditing skill | Longest-lived open submission (since June); represents the "spec → task → execution" workflow automation niche | OPEN |
| 4 | **pyxel** — [#525](https://github.com/anthropics/skills/pull/525) | Retro game development in Python: pixel art, sprites, tilemaps, sound, input timing | Open since March, still updated in December — one of the longest-running community contributions | OPEN |
| 5 | **webapp-testing** — [#1980](https://github.com/anthropics/skills/pull/1980) | Browser-based web app testing; this PR removes `shell=True` from `with_server.py` to close a CWE-78 command-injection vector | Security hardening of an existing official skill | OPEN |
| 6 | **document skills (docx / pdf / xlsx / pptx)** — [#1792](https://github.com/anthropics/skills/pull/1792), [#1975](https://github.com/anthropics/skills/pull/1975), [#2019](https://github.com/anthropics/skills/pull/2019), [#2212](https://github.com/anthropics/skills/pull/2212), [#1734](https://github.com/anthropics/skills/pull/1734) | Office-format manipulation: LibreOffice timeout handling, thumbnail `--cols` validation, external-link detection, `/Kids` widget fields, orphaned comments | Highest volume of fix PRs — the document suite is the most heavily exercised skill family | OPEN |
| 7 | **web-artifacts-builder** — [#2214](https://github.com/anthropics/skills/pull/2214) | Builds web artifacts (React-based); this PR pins `react-resizable-panels` to major 3 to match vendored component exports | Dependency-drift class of bug; representative of the newly active contributor AdityaxDeore | OPEN |
| 8 | **slack-gif-creator** — [#2215](https://github.com/anthropics/skills/pull/2215) | Generates GIFs for Slack; PR fixes ndarray→RGB conversion in `add_frame()` that caused crashes 45–130 lines downstream | Classic silent-type-contract bug | OPEN |

**Pattern:** the "top" PRs are not new feature showcases — they are **fixes to existing official skills**. Community energy is concentrated on making what already ships actually work.

---

## 2. Community Demand Trends (from Issues)

| Direction | Evidence | Signal |
|-----------|----------|--------|
| **Security & trust boundaries** | [#492](https://github.com/anthropics/skills/issues/492) (47 comments, the single most-discussed issue): community skills distributed under the `anthropic/` namespace impersonate official skills | **Highest-engagement demand** — users want namespacing/signing/verification before they'll grant permissions |
| **Org-level skill sharing** | [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 👍8): users must manually Slack `.skill` files and re-upload | Demand for a shared skill library / direct share links |
| **Evaluation reliability** | [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 👍7): `run_eval.py` shows 0% trigger rate; [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs; [#1383](https://github.com/anthropics/skills/issues/1383): six reproducible eval failures | Skills can't be trusted to self-validate — **this is the ecosystem's core infrastructure gap** |
| **Context efficiency** | [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` skill injects ~156k tokens in one tool call; [#1329](https://github.com/anthropics/skills/issues/1329): `compact-memory` symbolic-notation proposal | Demand for lazy/on-demand skill loading and token-lean skill design |
| **Quality-gate / governance workflows** | [#1385](https://github.com/anthropics/skills/issues/1385): three-gate reasoning pipeline (calibration → adversarial review → verification); [#412](https://github.com/anthropics/skills/issues/412): agent-governance skill | Nascent but recurring "process discipline" category |
| **Cross-platform correctness** | [#1120](https://github.com/anthropics/skills/issues/1120): `xlsx` crashes on Windows due to `socket.AF_UNIX`; multiple skill-creator Windows bugs | Windows parity is an unmet baseline expectation |
| **Skill authoring best practice** | [#202](https://github.com/anthropics/skills/issues/202) (CLOSED): skill-creator reads like developer docs, not operational instructions | Token-efficiency as a design requirement, not a nicety |

---

## 3. High-Potential Pending Skills (active comment threads, unmerged)

These PRs have sustained multi-month activity and are the most likely to land:

- **[#525 pyxel](https://github.com/anthropics/skills/pull/525)** — updated 2026-12-13 (8 days before snapshot). Longest continuously-maintained submission; retro-game dev is a distinct, unserved niche.
- **[#1245 notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** — updated 2026-10-15. Broadest workflow-automation scope of any pending skill.
- **[#2211 / #2212 / #2214 / #2215](https://github.com/anthropics/skills/pull/2211)** — the AdityaxDeore batch (mcp-builder eval reporting, pdf `/Kids` fields, web-artifacts-builder pinning, slack-gif RGB). All updated 2026-12-19, two days before snapshot — **highest near-term merge velocity**.
- **[#1997 skill-creator YAML parsing](https://github.com/anthropics/skills/pull/1997)** — fixes metadata drift between `SKILL.md` YAML and eval commands; complements the broader skill-creator hardening cluster.
- **[#1681 skill-creator standalone execution](https://github.com/anthropics/skills/pull/1681)** — resolves `ModuleNotFoundError` when running `package_skill.py` directly; updated 2026-11-19.
- **[#2108 docs: snapshot status](https://github.com/anthropics/skills/pull/2108)** — clarifies the reference-vs-synced relationship for document skills; a docs PR but signals maintainer intent to formalize the export model.

**Convergence point:** three of the top pending items target **skill-creator**, and four target **document/MCP tooling** — the maintainers' likely near-term focus is toolchain correctness, not new skill categories.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is not for more Skills, but for a trustworthy Skills substrate** — secure namespacing, reliable trigger evaluation, token-efficient loading, and cross-platform correctness — because the ecosystem cannot scale on top of an authoring and distribution layer that currently mis-namespaces, mis-scores, and over-injects context.

---

# Claude Code Community Digest — 2026-12-21

## Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker remains highly active with 50 items updated. The dominant story is a prolonged regression: Claude in Chrome has been blocking all of `amazon.com` since 2026-12-05, now the single most-engaged issue in the project with 269 comments and 371 reactions. Meanwhile, cross-machine session continuity (resume, handoff, cloud↔desktop movement) is emerging as a clear cluster of user demand.

---

## Releases

No new releases in the last 24 hours.

---

## Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233)** — *Claude in Chrome blocks all of amazon.com* (269 comments, 371 👍). The standout issue of the period: since Dec 5, every Amazon domain (Ads console, KDP reports, product pages) is refused with "not allowed due to safety restrictions," despite working through Dec 4. High reaction volume signals a broad productivity impact on e-commerce workflows.

2. **[#28300](https://github.com/anthropics/claude-code/issues/28300)** — *Multi-agent collaboration across machines (Agent-to-Agent protocol)* (63 comments). A long-running enhancement request for cross-machine agent orchestration; sustained discussion indicates serious interest in distributed Claude Code deployments.

3. **[#100114](https://github.com/anthropics/claude-code/issues/100114)** — *Windows desktop: Remote Control not restored after relaunch* (27 comments, 18 👍). Sessions silently move to Archive on mobile after app restart, breaking the desktop↔mobile handoff. A reproducibility-backed bug with real user friction.

4. **[#31992](https://github.com/anthropics/claude-code/issues/31992)** — *Cross-machine session resume for CLI-to-CLI handoff* (24 comments, 26 👍). Directly complements #28300 and #98937; the 👍 ratio suggests this is a top-of-mind workflow gap for CLI users.

5. **[#86153](https://github.com/anthropics/claude-code/issues/86153)** — *Heredoc consistently used incorrectly* (13 comments). A model-behavior bug affecting shell-heavy workflows; less noisy but technically significant for anyone relying on generated bash.

6. **[#98937](https://github.com/anthropics/claude-code/issues/98937)** — *One-command session handoff to a teammate* (10 comments). Another entry in the session-continuity cluster, framed around collaborative debugging rather than personal multi-device use.

7. **[#113496](https://github.com/anthropics/claude-code/issues/113496)** — *Projects Beta bypasses promotional credits, consumes paid Usage credits* (3 comments). Cost/billing correctness issue with a notable complaint that support escalation is unavailable.

8. **[#117436](https://github.com/anthropics/claude-code/issues/117436)** — *Abnormal high token consumption in VS Code on Windows* (2 comments). Fresh (Dec 15) report of anomalous cost burn; worth watching as a potential regression.

9. **[#100082](https://github.com/anthropics/claude-code/issues/100082)** — *Subagent frontmatter model ignored — 1,149 of 1,371 ran on parent Opus* (closed, duplicate). A striking data point: model-routing configuration silently ignored, burning weekly limits far faster than intended.

10. **[#118789](https://github.com/anthropics/claude-code/issues/118789)** — *Move a session between computers and the cloud* (2 comments, opened Dec 19). The newest member of the session-portability family, reinforcing the trend.

**Also worth noting:** a cluster of closed `[Bug][cyber]` false-positive reports (#101405–#101416) from one reporter, all involving legitimate drone/CCTV/ADB development work silently halted and downgraded from Opus 5.5 to Opus 4.8.

---

## Key PR Progress

Only **one** pull request was updated in the last 24 hours:

- **[#95698](https://github.com/anthropics/claude-code/issues/95698)** — *fix(plugins): run ralph-wiggum and output-style .sh hooks through bash with a quoted path* (OPEN, by `claude[bot]`). Fixes three bundled plugins (`ralph-wiggum`, `output-style`) that registered hooks as bare, unquoted script paths, causing failures on paths with spaces or non-executable bits. Refs #95673 and closes half of #78490. Low visibility but a genuine correctness fix for the plugin ecosystem.

*No other PR activity to report.*

---

## Hot Discussions

No discussion data was provided for this period; this section is omitted.

---

## Feature Request Trends

Distilling the enhancement-labeled issues and cross-referencing duplicates:

- **Session portability & continuity** is the dominant theme. Four separate requests (#28300, #31992, #98937, #118789) all converge on the same underlying need: move/resume/hand off a session across machines, CLIs, teammates, and cloud↔desktop boundaries. This is the strongest organic demand signal in the tracker.
- **Agent orchestration** — multi-agent collaboration across machines (#28300) points toward distributed, protocol-level agent coordination.
- **UI/UX legibility** — surfacing session names in tab titles, lists, notifications, and permission prompts (#113319) and restoring the live token counter in the desktop Code tab (#100090, closed as duplicate/stale).
- **Localization** — Arabic interface support for Claude Desktop (#115115), noting the current 11-language roster omits Arabic.
- **Hook/plugin control** — letting a `prompt.submit` hook consume a prompt silently without the "Prompt dropped by a hook" row (#99417).

---

## Developer Pain Points

Recurring frustrations and high-frequency requests:

1. **Safety-filter false positives halt legitimate work.** The `[Bug][cyber]` cluster (#101405–#101416) shows authorized drone, CCTV/ML, and Android-device work being blocked, with silent model downgrade (Opus 5.5 → 4.8) and server-side reproducibility the reporter cannot control. The Amazon/Chrome block (#114233) is the highest-visibility instance of over-broad safety restrictions.

2. **Session state is fragile and non-portable.** Remote Control loss on Windows relaunch (#100114), archived-on-mobile sessions, and the four-issue cluster around cross-machine resume/handoff all indicate that session lifecycle is a systemic weak point.

3. **Cost/billing opacity and unexpected burns.** Promotional credits bypassed by Projects Beta (#113496), abnormal token consumption in VS Code (#117436), repeated-mistake token burn (#99560, closed), and the subagent-model-ignored case where 84% of subagents ran on the parent Opus model (#100082) — collectively a serious trust problem for cost-sensitive users.

4. **Silent misconfiguration.** Subagent `model:` frontmatter ignored (#100082) and `CLAUDE_CODE_EXTRA_BODY` breaking WebSearch/WebFetch (#99832, closed stale) show configuration being accepted but not honored, with no warning.

5. **Stale-issue churn.** A large share of today's updated issues carry the `stale` label and were closed by the inactivity bot, including bugs the reporter believes are still live (#99832 explicitly notes a follow-up after a bot closure). This erodes confidence that reports are being triaged on merit.

6. **Support escalation gaps.** Multiple reports cite unavailable or unresponsive escalation paths when billing or safety issues arise (#113496).

---

*Generated from github.com/anthropics/claude-code activity for 2026-12-21. Comment and reaction counts reflect values shown in the source data.*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-21

## 1. Today's Highlights

The Codex CLI pipeline continues to churn with a new alpha (`rust-v0.180.0-alpha.12`) while a large batch of bot-authored PRs was merged and closed, mostly focused on TUI polish, app-server account handling, and network restrictions. Community attention remains dominated by **usage-allowance complaints** (multiple rate-limit issues trending) and a **long-standing `request_user_input` timeout bug** that now has 230 👍. A second cluster of friction surrounds **Windows desktop installs/sandboxing** and **Skydive connectivity** failures.

## 2. Releases

- **`rust-v0.180.0-alpha.12`** — Alpha release, no changelog details provided beyond version bump. ([link](https://github.com/openai/codex/releases))

## 3. Hot Issues

1. **[#28969](https://github.com/openai/codex/issues/28969)** — *Add setting to disable auto-resolve in 60s for questions* (101 comments, 230 👍). The single most upvoted issue; users want `request_user_input` to block indefinitely rather than auto-resolve. Strong signal that Default mode's timeout behavior is a workflow blocker.
2. **[#68860](https://github.com/openai/codex/issues/68860)** — *GPT-6.3 Astra listed but native cloud subagent launch rejected* (52 comments). Model/account mismatch: Dot UI advertises Astra, but ChatGPT-account sessions reject it. Reproducible, high friction for subagent users.
3. **[#65305](https://github.com/openai/codex/issues/65305)** — *RFC: Repository-owned governance beyond AGENTS.md* (33 comments). Architectural proposal to make repo-level governance a first-class agent primitive. Pairs with Discussion #67061.
4. **[#67784](https://github.com/openai/codex/issues/67784)** — *Weekly allowance depleted in hours instead of 5–6 days* (29 comments). Flagship rate-limit regression report; anchor for the December allowance cluster.
5. **[#40558](https://github.com/openai/codex/issues/40558)** — *macOS Remote iOS: active-writer conflict blocks thread load* (24 comments). Cross-device session state bug affecting desktop ↔ iOS handoff.
6. **[#68518](https://github.com/openai/codex/issues/68518)** — *Skydive: every task fails with "Couldn't connect" on macOS* (23 comments). Computer-use feature effectively broken for affected Business users.
7. **[#63552](https://github.com/openai/codex/issues/63552)** — *macOS Desktop Work: OAuth MCP "Auth required" while CLI works* (14 comments). MCP auth parity gap between Desktop and CLI.
8. **[#67470](https://github.com/openai/codex/issues/67470)** — *Auto-compaction round-trips 85 MB of inline base64 audio; 4.2 GB rollout JSONL* (11 comments). Serious performance/storage bug with `input_audio` in long turns — network and disk bloat.
9. **[#37472](https://github.com/openai/codex/issues/37472)** — *Allow `request_user_input` in Default mode to wait indefinitely* (12 comments, 25 👍). Companion to #28969; the duplicated demand reinforces the trend.
10. **[#69271](https://github.com/openai/codex/issues/69271)** — *Windows desktop install fails: AppContainer access denied (0x80073CF6 / 0x80070005)* (11 comments). Blocks Pro users from installing the MSIX package entirely.

*Also notable:* #67707 (Goal mode regression), #68148 (Plus allowance spike), #69408 (Windows sandbox error 3), #23402 (LaTeX rendering), #47196 (session export/import).

## 4. Key PR Progress

Most PR activity today came from `copyberry[bot]`, suggesting an automated rebase/merge sweep. Highlights:

1. **[#69699](https://github.com/openai/codex/pull/69699)** — Extend DNS retry window before macOS artifact uploads (mitigates cached negative DNS ~75s).
2. **[#69695](https://github.com/openai/codex/pull/69695)** — Accept Cloudflare's Tor marker `T1` in `RequestCountry`, with regression test.
3. **[#69689](https://github.com/openai/codex/pull/69689)** — Use XL runner for x86-64 musl releases; verify no AVX/BMI2 requirement.
4. **[#69688](https://github.com/openai/codex/pull/69688)** — Reuse terminal startup width measurement to avoid creating a Windows console buffer that breaks alt-screen exit.
5. **[#69672](https://github.com/openai/codex/pull/69672)** — Enforce app-server network restrictions on TUI HTTP requests (Analytics etc.).
6. **[#69673](https://github.com/openai/codex/pull/69673)** — Use local app-server account for TUI Analytics; disable "View analytics" on remote connections.
7. **[#69666](https://github.com/openai/codex/pull/69666)** — Defer turn diff root discovery until first patch per environment (avoids unnecessary Git probing).
8. **[#69534](https://github.com/openai/codex/pull/69534)** — Add optional `intelligent_ui` and `delta_encoded` fields to app-server agent messages (wire-compatible, Serde-skipped).
9. **[#69573](https://github.com/openai/codex/pull/69573)** — Let models select additional context keys to inject eagerly (`injected_additional_context_keys`).
10. **[#69530](https://github.com/openai/codex/pull/69530)** — Opt-in `additional_context_getter` feature: models fetch deferred context by key on demand.

*Also:* #69577 (search rendered assistant Markdown in rollouts), #69562/#69546 (TUI replay/step-renderer fixes), #69541 (background local-daemon reconnect during Cloud), #69540 (link hover preview), #69534, and test coverage from #31823 (remote Guardian allow/deny).

## 5. Hot Discussions

**Ideas**
- [#69675](https://github.com/openai/codex/discussions/69675) — *Instant Mode within Codex to preserve shared usage allowance.* Proposal to keep lightweight Q&A from burning the coding quota.
- [#67061](https://github.com/openai/codex/discussions/67061) — *Beyond AGENTS.md: repository-owned governance as a first-class primitive.* Companion to Issue #65305; shaping the next convention layer.

**Q&A**
- [#69040](https://github.com/openai/codex/discussions/69040) — *How can multiple Codex sessions communicate?* Request for inter-session messaging/coordination (Claude Code parity cited).

**Show and tell**
- [#67065](https://github.com/openai/codex/discussions/67065) — *Darkmatter: observing software evolution through agentic engineering.*
- [#69423](https://github.com/openai/codex/discussions/69423) — *Two-worktree test for Codex handoffs that look complete but miss the fix.*
- [#69680](https://github.com/openai/codex/discussions/69680) — *Kioku: local SQLite memory for Codex CLI with native hooks and supersede history.*
- [#69572](https://github.com/openai/codex/discussions/69572) — *Portable 32-skill pack (.agents/skills + AGENTS.md).*
- [#69517](https://github.com/openai/codex/discussions/69517) — *Agent Hub: routing Slack/Discord/Telegram threads to local Codex sessions.*
- [#68638](https://github.com/openai/codex/discussions/68638) — *Using the Codex app-server as a test client for MCP handoff (Crowstamp).*
- [#69497](https://github.com/openai/codex/discussions/69497) — *"Can you clean up my PR?" — a prompt that matched neither GitHub skill.*
- [#69632](https://github.com/openai/codex/discussions/69632) — *Why are Codex and ChatGPT blocking research on a 300-year-old manuscript?* Cryptanalysis refusal overreach.

## 6. Feature Request Trends

1. **Indefinite / blocking `request_user_input`** — Issues #28969, #37472, #43759 all converge on making human-in-the-loop prompts block until answered, independent of Plan mode.
2. **Separate ChatGPT vs. Codex usage pools / "Instant mode"** — #69357, #68148, Discussion #69675; users want lightweight queries not to consume coding allowance.
3. **Repository-owned governance beyond AGENTS.md** — #65305 + Discussion #67061.
4. **Lossless portable session/project export-import** — #47196 (cross-device + Git workflows).
5. **Global tool allowlist per session** — #47652 (hard cap on callable tool sources).
6. **Worktree lifecycle management** — #54891 (`list`/`prune` for `~/.codex/worktrees`, stale registration cleanup).
7. **Cross-session communication/a2a** — Discussion #69040.
8. **Resumable Dots with verified wake/hand-back** — #68267; clearer semantics for "in progress."

## 7. Developer Pain Points

- **Rate-limit opacity and December regressions.** Multiple independent reports (#67784, #68148, #69357) describe allowances collapsing from ~5–6 days to hours, with no visible accounting. This is the dominant sentiment driver this week.
- **Platform breakage on Windows.** Install failures (#69271), sandbox errors (#69408), and Skydive connectivity only working on virtual displays (#69354) form a coherent Windows-desktop reliability cluster.
- **Account/model entitlement inconsistencies.** #68860 (Astra listed but rejected for ChatGPT accounts) and #63552 (OAuth MCP works in CLI, fails in Desktop) point to a systemic gap between advertised capability and account-scoped enforcement.
- **Runaway resource consumption.** #67470 (multi-GB network + 4.2 GB JSONL from inline audio) and #32431 (2.8 GB `logs_2.sqlite` causing jetsam kills + stale SingletonLock) show long-run sessions can degrade the environment.
- **TUI/terminal edge cases.** #69682 (Apple Terminal off-by-N rows), #45460 (Hyprland click-through overlay), plus several merged PRs targeting cursor/selection — small but recurring papercuts.
- **Cross-device session fidelity.** #40558 (active-writer conflict on iOS Remote), #47196 (no portable export) — users operating multiple surfaces lack a reliable continuity story.
- **Cryptanalysis/safety overreach.** Discussion #69632 highlights a policy refusal affecting legitimate historical research.

---
*Digest generated 2026-12-21 from openai/codex public activity in the preceding 24 hours.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-21

## Today's Highlights
A quiet release day (no new versions), but a busy issue tracker: the agent/subagent subsystem dominates attention, with a P1 bug showing subagent `MAX_TURNS` interruptions being misreported as `GOAL` success and a second P1 around the browser subagent failing on Wayland. Meanwhile, the OAuth2/MCP authentication surface is churning—a new origin-check regression (#30966) broke valid MCP servers, while PR #30977 adds RFC 8414 metadata discovery to fix adjacent sign-in gaps.

## Releases
No new releases in the last 24 hours.

## Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — P1: Subagent MAX_TURNS recovery reported as GOAL success** (14 comments, 👍2)
   The `codebase_investigator` subagent claims `status: "success"` / `Termination Reason: "GOAL"` despite hitting the turn limit before any analysis. High engagement; a correctness/observability bug that undermines trust in subagent results.

2. **[#30966](https://github.com/google-gemini/gemini-cli/issues/30966) — MCP OAuth origin check rejects valid servers** (4 comments)
   Since #30454, `/mcp auth` fails when authorization/token endpoints live on a different origin than the issuer—a real-world OAuth pattern. Fresh regression, likely to gain traction quickly.

3. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — P1: Browser subagent fails on Wayland** (5 comments)
   Browser agent terminates with `GOAL` but fails under Wayland. Linux desktop users are a meaningful segment; a P1 platform compatibility blocker.

4. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing + post-execution intent routing** (9 comments)
   Proposes letting Gemini 3 models lean into native bash affinity via POSIX tool chaining, sandboxed. Large-effort enhancement with sustained maintainer interest.

5. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) — Browser agent session takeover / lock recovery** (8 comments)
   `BrowserManager.ts` fails fast on locked profiles when `sessionMode: 'persistent'`. Resilience request for persistent browser sessions.

6. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — Assess AST-aware file reads, search, and mapping** (7 comments)
   EPIC exploring AST-aware tooling to cut turns and token noise. A key signal for where context-efficiency work is heading.

7. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini doesn't use skills/sub-agents enough** (7 comments)
   Anecdotal but resonant: model won't invoke custom skills unless explicitly instructed. Speaks directly to subagent orchestration reliability.

8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** (3 comments)
   Tool overload breaks requests; users want smarter scoping of enabled tools. Growing pain as MCP server adoption increases.

9. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) — Agent should discourage destructive behavior** (4 comments, 👍1)
   Model occasionally reaches for `git reset` / `--force` when safer paths exist. Safety/guardrails concern aligned with the sandboxing theme.

10. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) — get-shit-done output hook causes crash** (3 comments)
    Reproducible crash at output-hook completion. Niche but concrete crash report needing triage.

## Key PR Progress

1. **[#30956](https://github.com/google-gemini/gemini-cli/pull/30956) — Wrap MCP `resource_link` blocks in untrusted_context**
   Extends the untrusted boundary already applied to text/resource blocks to `resource_link` in `transformResourceLinkBlock`. Prompt-injection hardening for MCP content.

2. **[#30981](https://github.com/google-gemini/gemini-cli/pull/30981) — Fix param args patterns anchored on NUL bytes**
   `buildParamArgsPattern` used `\\0` instead of `\x00`, breaking param-narrowed "always allow" rules for edit/write tools. Fixes a subtle but high-impact approval bug.

3. **[#30978](https://github.com/google-gemini/gemini-cli/pull/30978) — P0: Clear `bundle/` before esbuild**
   Published 0.74.1 shipped 54 unreachable chunks (70.4 MB); nightlies failed with E413. Release-engineering P0 worth tracking.

4. **[#30979](https://github.com/google-gemini/gemini-cli/pull/30979) — Regenerate commit info before build:packages**
   Released packages carried parent-commit `GIT_COMMIT_INFO`. Small but important for release provenance.

5. **[#30977](https://github.com/google-gemini/gemini-cli/pull/30977) — Discover OAuth2 endpoints from `oauth2MetadataUrl` (RFC 8414)**
   Remote agents with metadata URLs but no explicit flow URLs can now sign in. Directly complementary to the #30966 regression.

6. **[#30980](https://github.com/google-gemini/gemini-cli/pull/30980) — Restore checkpoint index/worktree so `clean` can't delete resurrected files**
   Fixes a data-loss scenario in snapshot restore where `git clean -fd` deletes restored untracked files. High-severity correctness fix.

7. **[#30982](https://github.com/google-gemini/gemini-cli/pull/30982) — Stop `hardenHistory` mutating caller's durable history**
   Shallow clone shared `parts` array caused in-place mutations. Memory-safety issue for long sessions.

8. **[#30970](https://github.com/google-gemini/gemini-cli/pull/30970) — Accept JSONC in terminal setup keybindings**
   `/terminal-setup` now handles inline comments and trailing commas in VS Code `keybindings.json`, preserving comments on rewrite.

9. **[#30967](https://github.com/google-gemini/gemini-cli/pull/30967) — Configurable shell command substitution**
   Adds `security.allowCommandSubstitution` (default false). Opt-in for `$()`/backticks; explicit policy rules take precedence.

10. **[#30862](https://github.com/google-gemini/gemini-cli/pull/30862) — Clear terminal scrollback on `/clear`**
    Clears scrollback in inline mode while keeping viewport-only behavior elsewhere. Privacy/UX nitpick being resolved.

## Hot Discussions
No discussion data was provided—section omitted.

## Feature Request Trends
- **Subagent orchestration & visibility**: backgroundable local agents ([#22741](https://github.com/google-gemini/gemini-cli/issues/22741)), trajectory sharing via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), subagent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)), shared memory / parallel collaboration ([#18287](https://github.com/google-gemini/gemini-cli/issues/18287)), and eval frameworks ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)).
- **Context efficiency**: AST-aware reads/search ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746), [#22747](https://github.com/google-gemini/gemini-cli/issues/22747)), "Tactful Extraction" surgical reads ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)), and persistent file-based task tracking to replace WriteToDo ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836)).
- **Agent safety**: discouraging destructive commands ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)), OS sandboxing ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)), and configurable command substitution (PR #30967).
- **Self-awareness**: accurate CLI flags/hotkeys/self-execution ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)).

## Developer Pain Points
- **Silent/misleading success signals**: Agents reporting `GOAL` success when they actually failed (`MAX_TURNS` in #22323, Wayland failure in #21983) erodes confidence in automation.
- **OAuth/MCP authentication friction**: The new origin check (#30966) breaks valid servers; sign-in paths need to handle diverse metadata configurations (addressed by PR #30977).
- **Tool overload**: >128 tools trigger 400 errors (#24246)—as MCP adoption grows, scoping becomes critical.
- **Workspace hygiene**: Model creates tmp scripts in random locations (#23571), complicating clean commits.
- **Release engineering quality**: Bundle bloat and stale commit info in published packages (PRs #30978, #30979) point to CI/packaging gaps.
- **Interactive prompt hangs**: Agenting gets stuck on interactive prompts like `vite` scaffolding (#22465), suggesting missing non-interactive defaults.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-21

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity remains high (16 updated, 4 closed, 12 open). The dominant theme is **plugin/skill infrastructure fragility** following the 1.0.128 Agent Plugins 1.1 rollout — strict skill validation is now rejecting documented frontmatter fields, and skill resolution remains intermittent in headless mode. A secondary cluster of bugs centers on **background/async execution correctness** (async shells, background sub-agents, and BYOK thinking models), suggesting the background task subsystem needs attention.

---

## 2. Releases

No releases in the last 24 hours.

---

## 3. Hot Issues

1. **[#5774](https://github.com/github/copilot-cli/issues/5774)** — *Regression in 1.0.128: Plugin skills fail to load with VS Code-documented frontmatter fields* (👍9, 5 comments)
   The most-upvoted open issue today. Strict skill validation in 1.0.128 rejects `user-invocable` and `argument-hint`, fields that are officially documented for VS Code. This breaks plugin authors who followed the docs — a classic "validator vs. documentation drift" regression with real ecosystem impact.

2. **[#4838](https://github.com/github/copilot-cli/issues/4838)** — *`skill` tool intermittently fails in headless `-p` mode: "No model-invocable skills available"* (4 comments)
   Long-running (since Sept) intermittent failure where a skill is listed in `<available_skills>` yet still fails to resolve. Intermittent, non-deterministic failures in headless/CI contexts are among the hardest to debug and most damaging to automation reliability.

3. **[#3358](https://github.com/github/copilot-cli/issues/3358)** — *`/remote` toggle stops working in long-running sessions; off/on cycle does not recover* (👍6, 3 comments)
   Remote session state degrades silently mid-session with no recovery path short of abandoning the session. High annoyance factor for mobile-app-driven workflows.

4. **[#5656](https://github.com/github/copilot-cli/issues/5656)** — *`host.publishSession` fails when `workspace.yaml` cwd diverges from AHP catalog `working_directory`* (2 comments)
   Windows-specific session publication failure with a clear root cause (path identity mismatch). Indicates brittle coupling between workspace metadata and the AHP catalog.

5. **[#5822](https://github.com/github/copilot-cli/issues/5822)** — *Background sub-agents sometimes get no tools (`availableToolCount: 0`)*
   Background `task` agents intermittently start with zero tools and hallucinate answers from the prompt alone. This is a silent correctness failure — outputs look plausible but are ungrounded.

6. **[#5823](https://github.com/github/copilot-cli/issues/5823)** — *Fast async background shell completion delayed until longer concurrent shell finishes*
   Scheduler bug: completion notifications are serialized rather than event-driven, stalling turns. Directly harms parallel workflow throughput.

7. **[#5820](https://github.com/github/copilot-cli/issues/5820)** — *BYOK thinking-only model: turn from finished background shell sent with thinking disabled (400)*
   BYOK provider (Kimi K3.1 Pro) rejects requests because background-shell-triggered turns ignore thinking-only model constraints. Niche but blocks an entire class of BYOK integrations.

8. **[#5817](https://github.com/github/copilot-cli/issues/5817)** — *Resuming a session in a new process appears to rewrite conversation into prompt cache*
   Suggests prompt-cache invalidation on session resume, undermining cost/latency benefits. Worth watching for anyone running long-lived or multi-process sessions.

9. **[#5818](https://github.com/github/copilot-cli/issues/5818)** — *Repeated permission interruptions and unsupported subagent model block autonomous engineering*
   Windows/PowerShell user reporting that Autopilot still prompts repeatedly for authorized edits, defeating autonomous mode. Speaks to a broader "autonomy vs. permissions" tension.

10. **[#5826](https://github.com/github/copilot-cli/issues/5826)** — *Support semantic version selection for marketplace plugins* (new today)
    Currently only "latest" is installable; no pinning or rollback. A reasonable, low-controversy feature request that would materially improve plugin supply-chain hygiene.

**Also closed today:** [#4987](https://github.com/github/copilot-cli/issues/4987) (paste-to-attachment with no opt-out), [#2845](https://github.com/github/copilot-cli/issues/2845) (UI model name mismatch with custom agents), [#2173](https://github.com/github/copilot-cli/issues/2173) (SHELL tool can read files outside working directory), [#1123](https://github.com/github/copilot-cli/issues/1123) (auto-create missing directories).

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours, so there is no PR activity to report today.

---

## 5. Hot Discussions

No discussion data was provided for this period; this section is omitted.

---

## 6. Feature Request Trends

Distilling all open Issues and recent feature requests, the recurring directions are:

- **Plugin lifecycle management** — version pinning/rollback for marketplace plugins ([#5826](https://github.com/github/copilot-cli/issues/5826)), and stable, documented frontmatter contracts ([#5774](https://github.com/github/copilot-cli/issues/5774)).
- **Cross-device / session identity** — exposing device identity via REST APIs for work tracking across devices ([#5825](https://github.com/github/copilot-cli/issues/5825)).
- **Reliable headless/automation mode** — deterministic skill resolution in `-p` mode ([#4838](https://github.com/github/copilot-cli/issues/4838)).
- **Autonomous execution with fewer interruptions** — reducing redundant permission prompts in Autopilot ([#5818](https://github.com/github/copilot-cli/issues/5818)).
- **Background/async task correctness** — proper event-driven wakeups and tool provisioning for background shells and sub-agents ([#5823](https://github.com/github/copilot-cli/issues/5823), [#5822](https://github.com/github/copilot-cli/issues/5822)).

---

## 7. Developer Pain Points

- **Documentation/validator drift:** The 1.0.128 strict skill validation rejecting officially documented fields ([#5774](https://github.com/github/copilot-cli/issues/5774)) is the sharpest pain point — it penalizes users for following the docs.
- **Intermittent, non-deterministic failures:** Skills that "sometimes" don't load ([#4838](https://github.com/github/copilot-cli/issues/4838)) and background sub-agents that "sometimes" get zero tools ([#5822](https://github.com/github/copilot-cli/issues/5822)) erode trust in automation and are hard to reproduce.
- **Session state fragility:** Remote toggles that die mid-session with no recovery ([#3358](https://github.com/github/copilot-cli/issues/3358)), session publication failures on Windows ([#5656](https://github.com/github/copilot-cli/issues/5656)), and cache-rewriting on resume ([#5817](https://github.com/github/copilot-cli/issues/5817)) all point to brittle session lifecycle management.
- **BYOK integration gaps:** Thinking-only models breaking on background-shell-triggered turns ([#5820](https://github.com/github/copilot-cli/issues/5820)) signals incomplete handling of provider capability constraints.
- **Autonomy friction:** Users running Autopilot still face repeated permission interruptions, undercutting the value proposition of unattended operation ([#5818](https://github.com/github/copilot-cli/issues/5818)).

---

*Generated from github.com/github/copilot-cli activity on 2026-12-21. Issue counts: 16 updated (12 open, 4 closed), 0 PRs, 0 releases.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-21

## 1. Today's Highlights

OpenCode shipped **v2.6.6**, headlined by experimental GUI plugins on Web and remote servers (isolated per server while host plugins stay loaded). The issue tracker remains dominated by **Desktop/Windows stability and UX friction** (WARP D3D12 crashes, permission prompt dark patterns, window-reveal bugs), while the PR queue shows a clear maintainer push on **desktop/web performance and code deduplication** (26 rounds of split-loader consolidation) alongside targeted bug fixes for attachments, file-manager compatibility, and code-block rendering.

---

## 2. Releases

### v2.6.6
- **GUI plugins on Web and remote servers (experimental)**: GUI plugins now function in OpenCode Web and with remote servers in Desktop, isolated per server while the host server's plugins remain loaded. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))

> Note: The release notes also field an ecosystem-level question — Issue #74172 requests that GUI plugins be able to register **standalone application screens independent of sessions**, which would significantly expand the v2.6.6 plugin surface.

---

## 3. Hot Issues

1. **[#53382](https://github.com/anomalyco/opencode/issues/53382) — Resizable session content width in Desktop/Web** `[OPEN, 22 comments, 👍10]`
   The single most-discussed open issue. A long-running, repeatedly re-scoped request (with a prior unmerged wide-mode PR) for adjustable content width. High comment count reflects sustained user demand for layout control.

2. **[#44007](https://github.com/anomalyco/opencode/issues/44007) — TUI `--auto` stalls background tabs at permission requests** `[OPEN, reproduced, 16 comments, 👍11]`
   Auto-approval only applies to the selected session route, silently blocking background tabs. A correctness/automation hazard for multi-session TUI users; strong 👍 signal.

3. **[#72109](https://github.com/anomalyco/opencode/issues/72109) — Desktop permission prompt hides "Allow once" behind a dropdown** `[OPEN, 14 comments, 👍16]`
   The highest-👍 item in today's set: a UX dark-pattern concern that steers users toward permanent permissions. Notably a design/trust issue rather than a crash.

4. **[#63920](https://github.com/anomalyco/opencode/issues/63920) — Idle sessions gain `time_updated` after service restart, jump to top** `[OPEN, repro-simulated, 15 comments]`
   Session-list ordering corruption after background-service restarts. Annoying for power users with many sessions; triaged as reproduced.

5. **[#64869](https://github.com/anomalyco/opencode/issues/64869) — `edit` tool hangs indefinitely on one path in background service** `[OPEN, repro-simulated, macOS]`
   `write` succeeds instantly on the same file while `edit` stalls 30s–5min+. A serious core-reliability bug in long-running services.

6. **[#65106](https://github.com/anomalyco/opencode/issues/65106) — CLI `--param` still ignored for `METHOD /path` (regression; fix PR closed unmerged)** `[OPEN, Windows]`
   A process concern as much as a bug: the fix (#55706) was closed unmerged, the original issue closed as completed, yet the behavior remains broken. Signals triage/merge hygiene gaps.

7. **[#74156](https://github.com/anomalyco/opencode/issues/74156) — Desktop Windows fatal 0xC0000005 in `d3d10warp.dll` (WARP) on 2.6.6** `[OPEN, 5 comments]`
   A fresh crash report on the newest release: access violation through the D3D12 WARP software renderer on GTX 750 Ti. High-severity for Windows Desktop users with older GPUs.

8. **[#74042](https://github.com/anomalyco/opencode/issues/74042) — Update reports 2.6.6 but `opencode --version` shows 2.4.4** `[CLOSED, install-upgrade]`
   Install/upgrade path inconsistency. Closed quickly, but a recurring class of confusion around the v2 installer.

9. **[#74149](https://github.com/anomalyco/opencode/issues/74149) — `opencode-pty`: Unix finished responses wait for client close with no timeout** `[OPEN, reproduced, Linux]`
   Transport asymmetry vs. Windows' 2s wait. Part of a cluster (with #73945, #73946) of `opencode-pty` performance/backpressure findings — a sign the PTY subsystem is under active scrutiny.

10. **[#69658](https://github.com/anomalyco/opencode/issues/69658) — MCP: 2.5.1 mangles quoted args when command resolves to `.bat` (Windows)** `[OPEN]`
    Local MCP servers fail to spawn after upgrade due to argument quoting. Blocks a core extensibility path for Windows users.

---

## 4. Key PR Progress

1. **[#74193](https://github.com/anomalyco/opencode/pull/74193) — fix(desktop): invoke `AddCodeBlock` renderers for custom fenced languages** (Hona)
   Closes #74182; wires custom fenced-language code blocks into the existing `plugin_host::surfaces::code_block` path so plugin panels render instead of plain code. Directly complements the v2.6.6 plugin push.

2. **[#74194](https://github.com/anomalyco/opencode/pull/74194) — fix(desktop): restore removed attachments on undo** (Tarquinen)
   Follow-up to #74181: undo now restores the attachment *and* its linked mention in position, fixing the filename-only regression (#74189).

3. **[#74198](https://github.com/anomalyco/opencode/pull/74198) — fix(desktop): stop Backspace from removing favorite models** (Tarquinen)
   Key-repeat no longer wipes favorites once the search field is empty. Small but high-annoyance UX fix.

4. **[#74192](https://github.com/anomalyco/opencode/pull/74192) — fix(desktop): avoid false reveal error with non-Explorer Windows file managers** (Hona)
   Addresses #74183 (XYplorer): no more error toast when a third-party file manager successfully opens the path.

5. **[#74131](https://github.com/anomalyco/opencode/pull/74131) — fix(desktop): reveal a hidden window on a bare second launch** (ozysparda)
   Fixes #74130 by revealing hidden windows instead of only calling `bring_to_front()` on visible ones. Flagged `needs:compliance`.

6. **[#70116](https://github.com/anomalyco/opencode/pull/70116) — fix(core): cap shell output files at 128 MiB** (moritzWa)
   Closes #67112; prevents runaway commands from filling disk before the 7-day cleanup. Pairs with the related `spawnToFile` capping request (#74188).

7. **[#74187](https://github.com/anomalyco/opencode/pull/74187) — perf(core): debounce file-triggered config/instruction/skill/plugin reloads for 5s** (moritzWa)
   Related to #64274; stops the 100ms reload storm on every watched-file change. Meaningful for large repos with active editing.

8. **[#74191](https://github.com/anomalyco/opencode/pull/74191) — refactor(web): deduplicate WakeGate / `build_poll_waker` / `arm_deadline` into `surfaces::split`** (Hona)
   −2,063 net lines across 36 files, consolidating 25 duplicated lazy-loader definitions. The anchor of a 26-PR split-loader consolidation series (#74195, #74197, #74177…).

9. **[#74186](https://github.com/anomalyco/opencode/pull/74186) — chore(desktop): bump rune pin** (Hona)
   Claims −9.2% first frame (to 68.6 ms) and −2.1 MiB on large markdown documents. Forward-only pin bump with measurable rendering wins.

10. **[#74185](https://github.com/anomalyco/opencode/pull/74185) — perf(desktop): skip closed toolbar overlays, cache composer/tick stamps** (Hona)
    Targets streaming CPU cost (`App::view` at 32.4%, `TickFrame` 9.7% on M4) — directly improves the perceived responsiveness of active assistant streaming.

---

## 5. Hot Discussions

*No discussion data was provided for this period; section omitted.*

---

## 6. Feature Request Trends

- **Layout & UI customization**: Resizable session content width (#53382), folder-picker with path autocomplete/Tab completion (#74113), and sidebar spacing cleanup (#74196) point to a desire for finer-grained Desktop/Web layout control.
- **Plugin platform expansion**: GUI plugins registering **standalone application screens** (#74172) — the natural next step after v2.6.6's web/remote plugin isolation.
- **Session intelligence**: Auto-associating sessions with the active repository (#74108) and distinguishing active turns from background-shell waits in Recent (#72135).
- **Provider/model discovery**: Native Codex `model_catalog_url` support (#74199) and Ollama auto-probe reliability on Windows (#73471).
- **Attachment/media handling**: Scrollable attached-media panel with click-to-preview (#74065), plus undo/remove correctness for pasted images (#74189, #74180).

---

## 7. Developer Pain Points

1. **Windows Desktop instability**: WARP/D3D12 crashes (#74156), hidden-window relaunch (#74130), third-party file-manager false errors (#74183), and Ollama discovery failures (#73471) form a dense Windows-specific cluster.
2. **Permission UX and automation correctness**: The "Allow once" dark pattern (#72109) and `--auto` failing on background tabs (#44007) suggest permission handling is both a trust and an automation-reliability problem.
3. **Install/upgrade drift**: Version mismatch after installer run (#74042) and the `--param` regression whose fix was closed unmerged (#65106) erode confidence in the release/triage pipeline.
4. **Background-service reliability**: `edit` hangs (#64869) and idle-session timestamp churn (#63920) specifically affect long-running `serve --service` workflows.
5. **`opencode-pty` performance/backpressure**: A three-issue burst (#73945 `/proc` scans, #73946 `list` blocking, #74149 Unix no-timeout close) flags the PTY subsystem as a hot spot for Linux users scaling to many terminals.
6. **MCP/Windows argument quoting**: Broken local MCP server spawns after 2.5.1 (#69658) remain unaddressed — a blocker for the extensibility story on Windows.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-21

## 1. Today's Highlights

A busy triage day: 25 issues and 10 PRs saw activity, but the headline is a **major rename** — PR #12925 moves the `p4` project's namespaces, plugin IDs, and tool names over to `pi`, with `p4` retaining only the command and package. Compaction remains the dominant theme: a striking bug report (#12242) shows a compaction summary ballooning from 17k to 164k characters over nine cycles, while PR #13405 lands a fix for tool arguments being dropped from durable progress snapshots. No new releases shipped in the last 24h.

## 2. Releases

No new releases in the last 24h. (For context, the current line appears to be `pi-coding-agent` / `pi-ai` **1.10.0**, published 2026-12-11.)

## 3. Hot Issues

1. **[#7553 — Configurable thinking level/model for compaction](https://github.com/earendil-works/pi/issues/7553)** *(OPEN, inprogress, to-discuss, 👍5)* — The most-upvoted item today. Compaction currently inherits the session's thinking level, coupling summarization cost to normal turns. A long-running design discussion (14 comments) with clear user demand.

2. **[#12242 — Compaction summary grows on every update (17k → 164k chars)](https://github.com/earendil-works/pi/issues/12242)** *(OPEN, bug, 11 comments)* — A severe, reproducible pathology: the "PRESERVE all existing information" update prompt causes monotonic summary growth. One cycle took 588s and 75k output tokens. This is the single most consequential open bug for long-session users.

3. **[#13421 — Request-size overflow recovery can't shrink images](https://github.com/earendil-works/pi/issues/13421)** *(CLOSED)* — Image-heavy sessions brick on byte-limited local providers (e.g. llama.cpp's 8 MiB `--max-body`). The reporter notes the prior fix attempt (#5370) was closed unmerged, making this a regression-adjacent gap.

4. **[#13419 — codemode 'connecting' note invalidates Anthropic prompt cache](https://github.com/earendil-works/pi/issues/13419)** *(CLOSED)* — A late-connecting MCP server appends a system message that flips the cache prefix, silently costing users money on every session start. High-value catch.

5. **[#13413 — MCP connection metadata invalidates prompt cache without schema change](https://github.com/earendil-works/pi/issues/13413)** *(CLOSED)* — Same root family as #13419: cache-prefix instability from MCP connection lifecycle metadata. Reported on `1.10.0` with `supportsMidConvoSystemMessages: false` routes.

6. **[#13408 — Resume drops all built-in tools after ENOSPC tears a session line](https://github.com/earendil-works/pi/issues/13408)** *(CLOSED, bug)* — A torn JSONL write on a full disk silently strips the toolset on resume. Data-integrity-adjacent and worth a defensive-parsing fix.

7. **[#13424 — Tool-result images sent as a plain user turn](https://github.com/earendil-works/pi/issues/13424)** *(CLOSED)* — With `openai-completions`, images from tool results are emitted as `role: "user"`, so models interpret them as the person speaking. A correctness bug for multimodal tool use.

8. **[#13264 — Bundled opencode-go catalog is stale in pi-ai 1.10.0](https://github.com/earendil-works/pi/issues/13264)** *(CLOSED)* — Missing `deepseek-v4.1-flash-fast` and `muse-ember-1.1`, still listing a retired free tier. Highlights the friction of bundling provider catalogs into releases.

9. **[#13131 — edit inserts text at file start when whitespace-only oldText is missing](https://github.com/earendil-works/pi/issues/13131)** *(CLOSED)* — Fuzzy-match normalization trims whitespace to empty and then matches at position 0, silently corrupting files while reporting success. A sharp edge in the edit tool.

10. **[#13410 — ChatGPT sign-in lists OpenAI models its Codex catalog can't use](https://github.com/earendil-works/pi/issues/13410)** *(CLOSED)* — OAuth ChatGPT users see `gpt-4o-mini` and friends in the picker, then hit `model_not_in_accessible_catalog`. Model-list filtering needs to respect the auth path.

## 4. Key PR Progress

1. **[#12925 — rename p4's names to pi, with pi core's claim on pi](https://github.com/earendil-works/pi/pull/12925)** *(mitsuhiko, CLOSED)* — Built-in plugins (`plugin("pi.notes")`), kinds, interfaces, views, routes, stores, and tool names (`pi__notes__notes__add`) all migrate. `p4` keeps the command and package. The largest structural change in this batch.

2. **[#13405 — keep tool arguments when a call ends before its partial commits](https://github.com/earendil-works/pi/pull/13405)** *(Kiko0301, CLOSED)* — Directly fixes issue #13406: `toolcall_end` could remove the parser after `take()` captured changes, saving `{}` for `{"path":"src/a.ts"}`. Important for `pi.live` snapshot consumers.

3. **[#12895 — a Pi's files in the XDG base directories (ERNDL-1538)](https://github.com/earendil-works/pi/pull/12895)** *(mitsuhiko, CLOSED)* — Moves per-Pi files from `~/.pi/p4/<name>` into `~/.config`/`~/.local` by kind. A breaking layout change with a documented decision set (D1–D11).

4. **[#13423 — package Windows x64 and ARM64 server runtimes for pi-roam](https://github.com/earendil-works/pi/pull/13423)** *(carenthomas, OPEN)* — Nightly ships Windows daemons but no Windows Node runtimes, so fresh PowerShell installs can't start. Adds `.tar.gz` pieces with `node.exe` and `esbuild.exe`.

5. **[#13422 — bundle libatomic for Linux x64 and ARM64 installs](https://github.com/earendil-works/pi/pull/13422)** *(carenthomas, CLOSED)* — Fresh Debian 12.15 and Ubuntu 24.04.5 images fail `node --version` on missing `libatomic.so.1`; installer misattributes it to glibc. Bundling the Debian 12 library resolves it.

6. **[#13391 — keep overlay scrollbars off rows' trailing controls (ERNDL-1919)](https://github.com/earendil-works/pi/pull/13391)** *(cristinaponcela, CLOSED)* — macOS overlay scrollbars were drawing over Settings switches and values. Fix uses gutter/padding compensation inside the scroller's end edge.

7. **[#13378 — keep an answered request card in place while it's reread](https://github.com/earendil-works/pi/pull/13378)** *(cristinaponcela, CLOSED)* — Diagnosed frame-by-frame in Chromium: Inbox revisions collapsed each request card to its one-line state, causing jumpiness on Submit.

8. **[#13352 — no press on a first-run part still arriving](https://github.com/earendil-works/pi/pull/13352)** *(cristinaponcela, CLOSED)* — Clicks landing during the Pi Roam intro pressed tiles still rising into place, accidentally opening the tour or starting Coding. Follows up on #13356's skip/hurry work.

9. **[#13412 — after a skipped intro the dashed lines meet the tile and the slot](https://github.com/earendil-works/pi/pull/13412)** *(cristinaponcela, CLOSED)* — 8px misalignment because `translateY` never fires `ResizeObserver`. A small but representative polish fix for the entrance animation.

10. **[#13314 — improve onboarding app (ERNDL-1861)](https://github.com/earendil-works/pi/pull/13314)** *(gsppe, CLOSED)* — Rebuilds the "Show me around" tour as a single step-at-a-time walk ending in share-to-phone.

## 5. Hot Discussions

**Ideas**
- **[#1569 — Support video file input for models that accept video](https://github.com/earendil-works/pi/discussions/1569)** *(👍3)* — Gemini 2.5/3.1 accept video via the Google API, but `@file` only recognizes jpeg/png/gif/webp, so video falls through to UTF-8 text reading and fails. The type system needs a video content part.

**Show and tell**
- **[#13275 — Piⁿ, powered by Pi — measuring the harness tax after one "Hi"](https://github.com/earendil-works/pi/discussions/13275)** *(👍1)* — A local-first desktop workbench built on Pi, with a side-by-side measurement of baseline context cost across two fresh sessions. Useful methodology for anyone tracking harness overhead.

**Q&A**
- **[#13407 — Testing cache markers and cost estimates when switching Pi provider IDs](https://github.com/earendil-works/pi/discussions/13407)** *(👍1)* — Advice on debugging custom providers: inspect outgoing `cache_control` and `usage.cost.totalFromProvider` independently, using a replayed 27-token Sonnet fixture.

## 6. Feature Request Trends

- **Compaction configurability and control** — The strongest cluster: independent thinking level/model for compaction (#7553), preserving pre-compaction transcript visibility (#12565, #12120), and a per-Harness token estimator for thresholds (#13403). Users want compaction to be a first-class, tunable subsystem rather than an opaque background behavior.
- **Prompt-cache stability** — Three separate reports (#13419, #13413, #13409) all describe cache-prefix invalidation from incidental metadata: MCP connection notes, connection metadata, and wrong TTL fields for Moonshot. A systemic "don't perturb the prefix" audit is warranted.
- **Multimodal breadth** — Video input (#1569) plus image handling fixes (#13421, #13424) indicate demand for multimodal support that is both wider (video) and more correct (image shrinkage, role attribution).
- **Extensibility hooks** — Exposing registered tool definitions to extensions (#13420) and Code Mode store capacity introspection (#13404) point to a maturing plugin ecosystem that needs deeper introspection APIs.
- **Provider/catalog accuracy** — Stale bundled catalogs (#13264) and mismatched model lists after OAuth (#13410) show ongoing friction as the provider surface expands.

## 7. Developer Pain Points

1. **Compaction is a liability in long sessions.** Unbounded summary growth (#12242), inability to shrink images during overflow recovery (#13421), and lost transcript history (#12120, #12565) combine to make extended sessions fragile and expensive.
2. **Silent cache invalidation costs real money.** Multiple independent reports of prompt-cache prefix flips from MCP lifecycle events and incorrect retention fields (#13419, #13413, #13409) — hard to notice, easy to bill.
3. **Tools fail unsafely rather than loudly.** The `edit` fuzzy-match inserting at file start (#13131) and ENOSPC dropping all built-in tools on resume (#13408) both corrupt state while reporting success or producing baffling behavior.
4. **Byte-limited local providers are second-class citizens.** Image-heavy sessions against llama.cpp-family servers brick without a viable recovery path (#13421), echoing a previously closed-unmerged fix (#5370).
5. **Packaging gaps break fresh installs.** Missing `libatomic.so.1` on current Debian/Ubuntu images (#13422) and absent Windows Node runtimes in nightly (#13423) mean the installer fails before Pi ever runs — with misattributed error messages compounding the confusion.
6. **Provider metadata drifts faster than releases.** Stale bundled catalogs (#13264) and OAuth/model-list mismatches (#13410) force users to diagnose configuration problems that are really packaging problems.

---

*Digest generated from github.com/earendil-works/pi activity for 2026-12-21.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-21

## 1. Today's Highlights

Qwen Code shipped **v0.30.9** alongside its Desktop and TypeScript SDK companions, focused on stabilizing AOT installs (JavaScript workers now use the bundled interpreter) and improving `qwen serve` history deduplication. CI reliability remains the dominant theme, with a wave of auto-generated "Main CI failed" issues from `qwen-code-dev-bot` closing after triage. Meanwhile, contributor activity centers on `qwen serve` packaging, managed-agent capacity modeling, and ACP-bridge refactoring.

## 2. Releases

- **v0.30.9** ([release](https://github.com/QwenLM/qwen-code/releases)) — AOT installs now run JavaScript workers with the bundled interpreter, keep CLI relaunches on the compiled app, and report a missing interpreter instead of recursing ([#21495](https://github.com/QwenLM/qwen-code/pull/21495)). Also includes `qwen serve` enhancements.
- **v0.30.9-nightly.20261220** — Dedupes incomplete history reports by workspace ([#21362](https://github.com/QwenLM/qwen-code/pull/21362)) and fixes CLI JavaScript worker execution.
- **sdk-typescript-v0.1.59** — Bundles CLI 0.30.9 (previously 0.30.8).
- **desktop-v0.30.9 / v0.30.8** — Same serve/CLI fixes plus managed-agent historical binding settlement ([#18023](https://github.com/QwenLM/qwen-code/pull/18023)).

## 3. Hot Issues

1. **[#21268 — Evaluate Bun AOT for faster CLI/ACP cold starts](https://github.com/QwenLM/qwen-code/issues/21268)** (OPEN, 18 comments) — Follow-up to #11607, tracking concrete measurements for Bun's experimental AOT compiler to cut cold-start latency and memory.
2. **[#19476 — Move `qwen serve` into its own package](https://github.com/QwenLM/qwen-code/issues/19476)** (OPEN, P1, 12 comments) — `serve` currently reaches 197 modules inside the CLI package; a clean extraction is in progress.
3. **[#20832 — Main CI failure: session-retirement tests (+268 more)](https://github.com/QwenLM/qwen-code/issues/20832)** (OPEN, 7 comments) — Windows/Node 22 test flakiness still unresolved as an open triage item.
4. **[#5966 — Chinese IME input fails intermittently in 0.19.3 UI](https://github.com/QwenLM/qwen-code/issues/5966)** (OPEN, P2, 7 comments) — Long-standing rendering/IME bug, still awaiting info; notable for its age and severity.
5. **[#21400 — Configurable mid-stream retry budget for transport disconnects](https://github.com/QwenLM/qwen-code/issues/21400)** (OPEN, P2, 7 comments) — Follow-up to #7898; community wants user-tunable replay/continuation after partial output.
6. **[#18769 — TUI duplicate tool-call lines and stray blank lines](https://github.com/QwenLM/qwen-code/issues/18769)** (OPEN, P2, 6 comments) — Regression since ~v0.29.0 with clean session history.
7. **[#15082 — Managed Agent capacity and idle-reclamation model](https://github.com/QwenLM/qwen-code/issues/15082)** (OPEN, P2, 6 comments) — Core architectural question: how many Runtimes can a server hold, and when are they reclaimed.
8. **[#14203 — Request-tail memory catalog forces full prompt re-process on llama.cpp/Ollama](https://github.com/QwenLM/qwen-code/issues/14203)** (OPEN, P2, 👍2) — Performance bug causing full re-processing each step with hybrid models.
9. **[#14004 — Separate the agentic harness from the LLM subscription](https://github.com/QwenLM/qwen-code/issues/14004)** (OPEN, P3, 5 comments) — Structural conflict-of-interest argument; ongoing discussion topic.
10. **[#21641 — Refactor ACP-bridge: 211 flat top-level entries](https://github.com/QwenLM/qwen-code/issues/21641)** (OPEN, P3, 3 comments) — 129 test files plus 81 modules in one directory; organization proposal.
11. **[#18629 — Gemini 2.5 Pro/Flash capped at 8K output tokens](https://github.com/QwenLM/qwen-code/issues/18629)** (CLOSED, 4 comments) — Explicit fallback row overriding the catalog's 65,536 value; fixed by PR #21666.
12. **[#20352 — Deflake: daemon-housekeeping test flagged flaky](https://github.com/QwenLM/qwen-code/issues/20352)** (CLOSED) — Representative of the CI Failure Patrol's ongoing flakiness triage.

## 4. Key PR Progress

1. **[#21372 — Generic branch CI guard + automated Draft fix PR workflow](https://github.com/QwenLM/qwen-code/pull/21372)** — Repository-agnostic CI watching with per-repo opt-in; spans CLI, core runtime, settings, daemon, SDK, Web Shell.
2. **[#21597 — Extension plugins on the managed channel path](https://github.com/QwenLM/qwen-code/pull/21597)** — Adds optional managed-adapter factory to the channel plugin contract.
3. **[#21642 — Organize ACP-bridge into domain modules with collocated tests](https://github.com/QwenLM/qwen-code/pull/21642)** — Splits 211 flat entries into five domains; public subpath exports unchanged.
4. **[#13065 — Extract Windows update zips without PowerShell](https://github.com/QwenLM/qwen-code/pull/13065)** — Uses core's `yauzl` extractor instead of spawning PowerShell, avoiding PS7 module conflicts under Restricted policy.
5. **[#21666 — Fix Gemini 3/4 image model output cap](https://github.com/QwenLM/qwen-code/pull/21666)** — Image models now take catalog caps (4,096 for Gemini 3.1 Flash-Lite Image) instead of inheriting 64K from text families.
6. **[#21601 — Configurable mid-stream retry budget with exponential backoff](https://github.com/QwenLM/qwen-code/pull/21601)** — Adds `streamReplayMaxRetries`, `streamContinuationMaxRetries`, `streamRetryInitialDelayMs`, `streamRetryMaxDelayMs`.
7. **[#21607 — Dynamic remote SSH compute nodes and mirror pools](https://github.com/QwenLM/qwen-code/pull/21607)** — Extends managed-local beyond single-host; adds multi-harness workers.
8. **[#21535 — Lazy-load optional managed worker subsystems](https://github.com/QwenLM/qwen-code/pull/21535)** — Decouples full Config from worker closure for a slimmer initial bundle.
9. **[#21206 — Bounded daemon log viewer in Diagnostics](https://github.com/QwenLM/qwen-code/pull/21206)** — Read-only log tail viewer with dedicated daemon endpoint and SDK client.
10. **[#21606 — SSE read-idle watchdog + weak-network recovery](https://github.com/QwenLM/qwen-code/pull/21606)** — Targets half-open SSE stalls (UI hangs ~50s).
11. **[#20101 — Wait for worker cleanup on workspace revoke/reload](https://github.com/QwenLM/qwen-code/pull/20101)** — Ensures output directory removal completes before revoke/reload returns.
12. **[#20253 — Retry first external Workspace lease](https://github.com/QwenLM/qwen-code/pull/20253)** — Public API action to recheck an external Workspace Worker without posting a message.

## 5. Hot Discussions

No standalone GitHub Discussions data was provided in this dataset. Discussion activity is concentrated in Issues and PRs (see above).

## 6. Feature Request Trends

- **Tunable resilience**: configurable retry budgets (#21400, #21601), cross-network recovery (#21606), workspace lease retries (#20253).
- **Performance & startup**: Bun AOT evaluation (#21268), lazy-loading managed worker subsystems (#21535), fixing tail-catalog re-processing (#14203).
- **Managed Agent maturity**: capacity/idle-reclamation model (#15082), dynamic remote SSH nodes (#21607), TTL auto-removal of sub-sessions (#14289).
- **Modularity & cleanliness**: `qwen serve` extraction (#19476), ACP-bridge reorganization (#21641, #21642), extension plugins on managed channels (#21597).
- **Harness & policy concerns**: separating harness from subscription (#14004), capacity/admission transparency.

## 7. Developer Pain Points

- **CI flakiness dominates the issue tracker** — the `qwen-code-dev-bot` continues to file auto-generated "Main CI failed" issues, with many closing quickly but a persistent residual set (#20832, #21246, #21250, #21526). This consumes review bandwidth and hides real regressions.
- **Windows reliability** — recurring Windows-specific breakage appears in #20832 (Node 22 matrix) and #13065 (PowerShell 7 archive module conflicts). Windows update flow remains a fragile area.
- **TUI rendering regressions** — #5966 (Chinese IME, open since June 2026) and #18769 (duplicate tool-call lines since v0.29) signal long-lived UI quality issues that haven't been resolved.
- **Streaming instability** — partial-output disconnects (#21400, #21601) and half-open SSE stalls (#21606) show fragile transport handling under weak networks.
- **Directory sprawl / maintenance burden** — ACP-bridge at 211 flat entries (#21641) and `qwen serve`'s 197 outgoing module imports (#19476) reflect organic growth that maintainers are actively trying to tame.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*