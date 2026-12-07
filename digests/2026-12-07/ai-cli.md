# AI CLI Tools Community Digest 2026-12-07

> Generated: 2026-12-07 02:26 UTC | Tools covered: 7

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

**Analysis Date:** 2026-12-07 | **Sources:** Community digests for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem has entered a **consolidation-and-hardening phase**, where the dominant competitive axes are no longer raw model capability but **agent orchestration reliability, cost predictability, and platform parity**. Across all seven tools, community attention is converging on a remarkably similar set of frictions: runaway autonomous agents burning budget or looping, silent configuration failures, Windows/Linux sandbox breakage, and opaque quota accounting. Meanwhile, the release cadences diverge sharply — OpenAI Codex ships near-hourly Rust alphas, Qwen Code lands a coordinated CLI+SDK+Desktop release, while Claude Code, Copilot CLI, OpenCode, and Pi shipped nothing in the window, suggesting a mix of stabilization and (in Claude Code's case) unaddressed regressions. The emergence of community-built cost trackers (PromptBill), protocol standardization efforts (ACP, MCP Apps), and multi-agent handoff frameworks signals the ecosystem is now self-organizing around **interoperability and cost control** rather than vendor-driven features.

---

## 2. Activity Comparison

| Tool | Issues Activity (window) | PR Activity (window) | Discussions | Release Status |
|---|---|---|---|---|
| **Claude Code** | Very high (~10 hot issues; 147-comment lead thread) | **0 PRs updated** | N/A (not provided) | **None** |
| **OpenAI Codex** | Very high (10 hot issues; multiple regressions) | **10 PRs** (all `copyberry[bot]`, all closed) | Active (Q&A + 6 Show-and-tell items) | **7 alpha builds** (`rust-v0.176.0-alpha.23→29`) |
| **Gemini CLI** | High (~10 hot issues; p1 agent bugs) | **10 PRs** (fixes + 1 dependabot group) | N/A (not provided) | **1 nightly** (`v0.73.0-nightly.20261207`) |
| **GitHub Copilot CLI** | High (10 issues; ~7 fresh triage) | **0 PRs** | N/A (not provided) | **None** |
| **OpenCode** | Very high (10 hot issues; 443-comment mega-thread) | **10 PRs** (core hardening, Nix module) | N/A (not provided) | **None** (~v2.4.5 referenced) |
| **Pi** | Medium-high (24 issues updated; 10 hot) | **4 PRs** (2 closed, 2 open) | Active (1 flagship idea, 56 👍) | **None** |
| **Qwen Code** | High (10 hot issues; heavy CI noise) | **10 PRs** (perf, security, packaging) | N/A (not provided) | **3 releases** (CLI v0.29.5, SDK v0.1.46, Desktop v0.29.5) |

**Notes:**
- **PR counts reflect items updated/surfaced in the 24h window**, not total repo PR volume. Claude Code's zero-PR window is anomalous and significant given its open regressions.
- **Discussions marked "N/A"** where the digest source did not include discussion data — this reflects source availability, not repo inactivity.
- **OpenAI Codex** and **Gemini CLI** generate the most *machine-driven* activity (bot PRs, nightly builds); **OpenCode** and **Gemini CLI** generate the most *human* issue engagement by volume.

---

## 3. Shared Feature Directions

Four cross-cutting demands appear in **three or more** tool communities:

### A. Cost, Quota & Usage Transparency
*Appears in: Claude Code, OpenAI Codex, Copilot CLI, OpenCode, Qwen Code*
- Visible token budgets, counters, and warnings before context exhaustion (Codex #64392, #42357; OpenCode #68773)
- Accurate quota accounting — Claude Code's 60% weekly-limit burn (#113510) and Codex's 125%-in-13-hours report (#65931) mirror each other
- Model-routing visibility (Copilot #5688; Codex #66095)
- **Community response:** third-party trackers (PromptBill) emerging where vendor telemetry is insufficient.

### B. Multi-Agent Orchestration Control
*Appears in: Claude Code, OpenAI Codex, Gemini CLI, OpenCode, Pi*
- Runaway-subagent guards (Claude #113510/#114735; Pi #12879's 390-call grep loop; OpenCode #56862/#65316)
- Concurrency limits and subagent model discovery (Codex PRs #65972, #66068)
- Interrupt cascading into subagent trees (OpenCode PR #67302)
- Self-awareness/state for subagents (Gemini #21432, #21968)

### C. Silent Configuration Failures
*Appears in: Gemini CLI, Qwen Code, OpenCode, Pi, Copilot CLI*
- `mcp add` writing empty commands while reporting success (Gemini #30651 / Qwen #19273 — near-identical bugs)
- Config overrides ignored (Gemini #22267; OpenCode #32825; Pi #8810)
- Sandbox errors exiting 0 (Qwen #19272)
- **Pattern:** a reproducible class of "green success, broken state" bugs erodes automation trust.

### D. Platform Parity (Windows & Linux)
*Appears in: Claude Code, OpenAI Codex, Copilot CLI, OpenCode, Gemini CLI, Pi*
- **Windows:** sandbox config timeouts (Copilot #5686), blocked local commands (Codex #59941), console flashing (OpenCode #52266), keychain gaps (Copilot #2165)
- **Linux:** Wayland browser-agent failure (Gemini #21983), `NoNewPrivs` blocking sudo (Codex #63924), inotify leaks (OpenCode #64914), RPM packaging (Qwen #19292)

### E. Interoperability Standards (emerging)
*Appears in: Pi, OpenAI Codex, OpenCode*
- Agent Client Protocol (Pi #4444, 56 👍 — highest signal)
- MCP Apps integration (OpenCode #10884, 62 👍)
- Agent-agnostic config folders (Codex #9682)

---

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **Primary focus** | Browser-integrated agent (Chrome), enterprise workflows | Frontier model behavior, TUI refinement | Agent subsystem & safety | IDE/TUI parity, GitHub integration | Free-tier access + v2 platform | Protocol interop, local inference | Managed/hosted agents, subscription |
| **Target user** | Pro/enterprise, cloud + merchant workflows | Pro subscribers, VS Code users | Linux desktop, agent developers | Windows/Ubuntu devs | Cost-sensitive devs, Nix users | Power users, provider extensibility | VS Code / Desktop users, China market |
| **Technical approach** | Single-agent, safety-classifier gated | Rapid Rust release cadence, bot-driven PR pipeline | Nightly builds, agent harness | Self-extracting binary, PTY layer | Multi-provider, NixOS-native, Code Mode REPL | RPC mode + provider plugins, llama.cpp | Rust session scanner, QuickJS REPL |
| **Distinctive signal** | Zero PRs amid severe regression | Model-level GPT-6.2 regressions | p1 agent correctness bugs | Linux auth under-served since March | 443-comment free-tier thread | Quadratic startup with large configs | Silent-failure CLI bugs |

**Key divergence:** Claude Code and OpenAI Codex are optimizing **capability and safety at scale** (and paying for it in regression debt), while OpenCode, Pi, and Qwen Code are competing on **accessibility, extensibility, and cost** — targeting users priced out of or underserved by the majors. Copilot CLI sits in a **maintenance-heavy** posture, clearing backlog rather than shipping new capability.

---

## 5. Community Momentum & Maturity

**Highest raw engagement:**
- **OpenCode** — the free-tier mega-thread (#59387, 443 comments) is the single most active thread across all tools, indicating a large, vocal, cost-driven user base. Maturity: **growing fast, reliability-constrained.**
- **OpenAI Codex** — most *systematic* iteration: 7 alpha releases + 10 bot-authored PRs in 24h. Maturity: **high-velocity engineering, model-behavior trust eroding.**

**Most active maintainer responsiveness (in-window):**
- **Gemini CLI** and **OpenCode** — both landed 10 PRs addressing specific community issues (timeouts, session deletion, interrupt cascading). Indicates **healthy issue→fix loop.**
- **Copilot CLI** — closed 3 long-standing bugs (#2103, #2145, #5533) but shipped no releases; **backlog-clearing posture.**

**Concerning momentum signals:**
- **Claude Code** — zero PR activity *during* a severe Chrome/Amazon regression (147 comments, 180 👍) and a doubling of cost-control complaints. Maturity does not guarantee responsiveness; **this is the weakest responsiveness-to-severity ratio in the set.**
- **Pi** — only 4 PRs; flagship ACP discussion (#4444, 56 👍) unaddressed — high latent demand, **lower shipping velocity.**

**Rapid iterators (24h):** OpenAI Codex (7 builds), Qwen Code (3 releases), Gemini CLI (nightly).

**Mature-but-quiet:** Copilot CLI, Claude Code — high user counts, low novelty, mixed maintenance health.

---

## 6. Trend Signals

**1. Cost predictability is now table stakes.**
Across six of seven tools, runaway agent cost is a top-3 pain point. The absence of vendor-supplied budget guardrails is spawning third-party tooling (PromptBill) and forcing community mega-threads. *Implication for developers:* budget between 3× and 5× expected token spend on autonomous runs until guardrails mature.

**2. Autonomous agents need intent-level, not identity-level, deduplication.**
Pi's 390-call grep loop (#12879) is the canonical case: agents retry work with *varied call surfaces* that defeat naive dedup. This is an unsolved problem across the ecosystem and a clear opportunity for tooling that tracks *task intent* rather than *tool-call signatures*.

**3. "Silent success" is the dominant reliability failure mode.**
`mcp add` writing empty commands (Gemini/Qwen), sandbox failures exiting 0 (Qwen), config overrides ignored (Gemini/OpenCode/Pi) — a reproducible anti-pattern. *Reference value:* any tool author should treat **exit code + config-write + override-application** as separately verifiable assertions, not assumed invariants.

**4. Protocol standardization is the next competitive frontier.**
ACP (Pi), MCP Apps (OpenCode), and agent-agnostic skill folders (Codex) all point the same direction: **the tool best positioned as an embeddable component in a multi-agent workflow (not a walled garden) wins the integration layer.** Developers should watch ACP support as a hedge against vendor lock-in.

**5. Model-behavior regressions are replacing feature gaps as the primary complaint.**
GPT-6.2 early-termination (Codex), Opus 5.5 ignoring CLAUDE.md (Claude Code), Gemini agent hangs — the *model layer* is now the instability, not the CLI. *Implication:* pin model versions where possible (Codex #66095 requests exactly this); treat model upgrades as breaking changes.

**6. Headless/CI ergonomics remain a maturity gap.**
Misreported statuses (Gemini #30521), interactive prompts in non-interactive runs (Gemini #30527), and exit-code footguns (Qwen #19272) — the automation story is still maturing across all vendors.

**7. Free-tier reliability is a loyalty lever.**
OpenCode's 443-comment thread shows free-tier users are vocal, engaged, and willing to churn over quota failures. Vendors should treat free-tier reliability as acquisition-critical infrastructure, not a cost center.

---

## Bottom Line for Technical Decision-Makers

| If you prioritize… | Best current bet | Caveat |
|---|---|---|
| Rapid capability iteration | **OpenAI Codex**, **Qwen Code** | Model regressions; cost opacity |
| Maintainer responsiveness | **Gemini CLI**, **OpenCode** | Both still maturing on reliability |
| Enterprise safety controls | **Claude Code** | Zero-PR responsiveness during active regression — verify mitigations independently |
| Cost control | **Pi** (provider extensibility, local inference) | Lower shipping velocity |
| Windows/Ubuntu stability | *None fully safe* — Copilot CLI and Codex have active Windows blockers | Test before committing |

**Recommendation:** Adopt a **two-tool hedging strategy** — one frontier tool (Codex or Gemini CLI) for capability, one cost-controllable tool (OpenCode or Pi) for high-volume/autonomous work — and instrument cost tracking independently of vendor dashboards until quota visibility ships natively.

---

*Report compiled 2026-12-07. Data-derived from public issue/PR/release activity across seven repositories. "Window" = last 24 hours as reported by each digest.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills — Community Highlights Report
*Data as of 2026-12-07 | Source: github.com/anthropics/skills*

---

## 1. Top Skills Ranking (by discussion / attention)

> Note: Several PRs show `Comments: undefined` in the dataset, so ranking blends comment counts, recency of updates, and issue cross-references.

### 🥇 #492 — Security: Community skills distributed under `anthropic/` namespace
- **Type:** Issue (trust boundary vulnerability)
- **Function:** Flags that community-built skills are being published under the `anthropic/` namespace, letting them impersonate official skills and inherit user trust.
- **Discussion:** 46 comments, 3 👍 — the single most-discussed thread in the repo. Central debate: namespace ownership, verification badges, and how Claude Code surfaces provenance to users.
- **Status:** OPEN (created 2026-03-02, still active 2026-10-12)
- 🔗 [anthropics/skills Issue #492](https://github.com/anthropics/skills/issues/492)

### 🥈 #228 — Enable org-wide skill sharing in Claude.ai
- **Type:** Issue (feature request)
- **Function:** Requests a shared skill library so teams can distribute `.skill` files without manual Slack/Teams handoffs and per-user uploads.
- **Discussion:** 17 comments, 8 👍 — strong enterprise/team signal.
- **Status:** OPEN
- 🔗 [anthropics/skills Issue #228](https://github.com/anthropics/skills/issues/228)

### 🥉 #556 — `run_eval.py`: `claude -p` never triggers skills (0% trigger rate)
- **Type:** Issue (bug)
- **Function:** The skill-creator eval harness writes command files but no test query ever triggers the skill via `Skill`/`Read` tools.
- **Discussion:** 13 comments, 7 👍 — directly blocks reliable skill authoring.
- **Status:** OPEN
- 🔗 [anthropics/skills Issue #556](https://github.com/anthropics/skills/issues/556)

### #1298 — fix(skill-creator): isolate trigger evals & handle Windows/runtime failures
- **Type:** PR (fix)
- **Function:** Fixes false misses/invalid scores in trigger evaluation — worker races, `select()` on subprocess pipes failing on Windows, unrelated tools aborting scans.
- **Discussion:** High-traction fix targeting the same eval reliability problem as #556/#1352.
- **Status:** OPEN (2026-06-10 → 2026-09-16)
- 🔗 [anthropics/skills PR #1298](https://github.com/anthropics/skills/pull/1298)

### #1742 — fix(mcp-builder): support `mcp>=2` streamable_http_client + custom headers
- **Type:** PR (fix)
- **Function:** Updates `mcp-builder` for the `mcp>=2.0.0` rename (`streamablehttp_client` → `streamable_http_client`) and header config via `create_mcp_http_client`.
- **Discussion:** Fixes #1668; part of a cluster of MCP-builder modernization PRs.
- **Status:** OPEN (2026-09-08 → 2026-10-08)
- 🔗 [anthropics/skills PR #1742](https://github.com/anthropics/skills/pull/1742)

### #525 — Add `pyxel` skill for retro game development
- **Type:** PR (new skill)
- **Function:** Guides creating, debugging, and verifying retro games in Python with Pyxel — headless input-driven runs, frame inspection, state checks.
- **Discussion:** Long-lived proposal (Mar → Nov 2026), representative of the "creative/experimental skill" category.
- **Status:** OPEN
- 🔗 [anthropics/skills PR #525](https://github.com/anthropics/skills/pull/525)

### #514 — Add `document-typography` skill
- **Type:** PR (new skill)
- **Function:** Typographic QA for generated documents — prevents orphan wrap, widow paragraphs, numbering misalignment.
- **Discussion:** Broad cross-cutting utility, applies to every Claude-generated doc.
- **Status:** OPEN
- 🔗 [anthropics/skills PR #514](https://github.com/anthropics/skills/pull/514)

### #1245 — Add `notion-spec-to-implementation` + `quantitative-resume-auditor`
- **Type:** PR (new skills, dual)
- **Function:** (1) Converts Notion specs into implementable tasks with acceptance criteria; (2) audits resumes quantitatively.
- **Discussion:** Active through Oct 2026; notable as a "workflow bridge" skill.
- **Status:** OPEN
- 🔗 [anthropics/skills PR #1245](https://github.com/anthropics/skills/pull/1245)

---

## 2. Community Demand Trends (from Issues)

Distinct demand clusters are emerging:

| Direction | Signal | Representative Thread |
|---|---|---|
| **Trust & provenance / namespace safety** | Highest-comment thread; impersonation risk | [#492](https://github.com/anthropics/skills/issues/492) |
| **Team/org-level skill distribution** | Enterprise sharing workflows | [#228](https://github.com/anthropics/skills/issues/228) |
| **Reliable skill triggering & evaluation** | Repeated eval-harness bugs | [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) |
| **Agent memory / state compaction** | Symbolic notation proposal | [#1329](https://github.com/anthropics/skills/issues/1329) |
| **Output quality gates & review pipelines** | 3-gate calibration→adversarial→verify | [#1385](https://github.com/anthropics/skills/issues/1385) |
| **Agent governance / safety patterns** | Policy, threat detection, audit trails | [#412](https://github.com/anthropics/skills/issues/412) |
| **Platform/account-level features** | Email change to prevent data loss (21 👍) | [#1143](https://github.com/anthropics/skills/issues/1143) |
| **Skill metadata quality** | Frontmatter descriptions, "when to use" | [#2064](https://github.com/anthropics/skills/issues/2064) |
| **Cross-platform reliability** | Windows/AF_UNIX, docx XML, xlsx recalc | [#1120](https://github.com/anthropics/skills/issues/1120), [#2018](https://github.com/anthropics/skills/issues/2018) |

**Takeaways:** Demand is shifting from *"what skills exist"* toward *"how skills are trusted, triggered, distributed, and evaluated."* Infrastructure and governance issue threads now dominate raw skill proposals.

---

## 3. High-Potential Pending Skills (active, not yet merged)

Focused on PRs with concrete fixes or complete new skills and ongoing activity:

- **#1742** — `mcp-builder` mcp>=2 compatibility → [PR #1742](https://github.com/anthropics/skills/pull/1742)
- **#1298** — `skill-creator` trigger eval isolation + Windows fixes → [PR #1298](https://github.com/anthropics/skills/pull/1298)
- **#1245** — Notion spec-to-implementation + resume auditor → [PR #1245](https://github.com/anthropics/skills/pull/1245)
- **#1980** — `webapp-testing`: remove `shell=True` (CWE-78 command injection) → [PR #1980](https://github.com/anthropics/skills/pull/1980)
- **#1792** — `docx`: LibreOffice timeout reported as error + output verification → [PR #1792](https://github.com/anthropics/skills/pull/1792)
- **#2019** — `xlsx`: resolve worksheet-scoped defined names in external-link detection → [PR #2019](https://github.com/anthropics/skills/pull/2019)
- **#1681** — `skill-creator`: standalone `package_skill.py` execution fix → [PR #1681](https://github.com/anthropics/skills/pull/1681)
- **#1730** — `academy-guide`: replace dead `academy.claude.com` URLs (verified 200) → [PR #1730](https://github.com/anthropics/skills/pull/1730)
- **#1975** — `pptx`: validate `--cols` upfront in `thumbnail.py`

---

# Claude Code Community Digest — 2026-12-07

## 1. Today's Highlights

A major regression in **Claude in Chrome** continues to dominate the issue tracker: since 2026-12-05, all of `amazon.com` (including Seller Central, Vendor Central, KDP, Amazon Ads, and even the AWS Console) is blocked with "This site is not allowed due to safety restrictions." With 147 comments and 180 👍 on the lead report alone, plus multiple duplicates, this is the single most active topic. On the cost/agent-control front, two reports of runaway subagent spawning and budget burn (#113510, #114735) signal growing concern about autonomous agent behavior. No releases or PRs landed in the last 24h.

---

## 2. Releases

**None.** No new versions were published in the last 24 hours.

---

## 3. Hot Issues

1. **[#114233 — Claude in Chrome blocks all of amazon.com](https://github.com/anthropics/claude-code/issues/114233)** *(147 comments, 180 👍)* — The top-voted issue of the day. Regression began 2026-12-05 Pacific; previously worked through 2026-12-04. Affects browsing, reading, and editing Amazon pages in-session. Massive community engagement.

2. **[#114393 — Seller Central / Vendor Central blocked (Windows)](https://github.com/anthropics/claude-code/issues/114393)** *(13 comments)* — Same regression, platform-specific report. Shows the outage spans OSes and merchant workflows.

3. **[#114246 — Amazon + AWS Console blocked; "Always allow" doesn't override](https://github.com/anthropics/claude-code/issues/114246)** *(12 comments, 10 👍)* — Critical detail: site allowlists fail to bypass the safety restriction, indicating a policy-classifier issue rather than a per-site toggle.

4. **[#65858 — Native VSCode extension: in-session Ctrl+F search](https://github.com/anthropics/claude-code/issues/65858)** *(13 comments, 17 👍)* — Long-standing enhancement (open since June). Users want find/highlight/jump within the current conversation panel. High sustained demand.

5. **[#113510 — Single prompt spawns dozens of subagents, burns 60%+ of weekly limit](https://github.com/anthropics/claude-code/issues/113510)** *(2 comments)* — Linux/Ultra plan. 30–40 subagents per session spawned unprompted. Significant cost-control concern.

6. **[#114735 — Agent burned 16% of weekly plan in one session via redundant steps](https://github.com/anthropics/claude-code/issues/114735)** *(new today)* — Fresh report on Windows desktop Code tab. Reinforces the subagent/budget-burn theme with a concrete session ID.

7. **[#114268 — Auto-compact not triggering until 500k–750k tokens](https://github.com/anthropics/claude-code/issues/114268)** *(1 comment)* — Context indicator reaches 75%+ of a 1M window with no compaction, exhausting usage. Regression in cost/context management.

8. **[#106330 — Opus 5.5 ignores CLAUDE.md/MEMORY.md rules despite hooks](https://github.com/anthropics/claude-code/issues/106330)** *(5 comments)* — Instruction-adherence failure on Windows; enforcement hooks don't help. Undermines trust in project-level config.

9. **[#114295 — Commit/PR attribution must be OFF by default](https://github.com/anthropics/claude-code/issues/114295)** *(1 comment)* — User reports authorship rewritten via "Co-Authored-By: Claude" trailers and "Generated with Claude Code" footers without consent, and says it's not fully reversible.

10. **[#102351 — Auto mode fails closed on Edit/Write in working dir](https://github.com/anthropics/claude-code/issues/102351)** *(5 comments)* — Windows Git Bash; server-side auto mode classifier returns no verdict, blocking all edits with `automode-unavailable`.

*Also notable:* [#114730 allow sharing of projects](https://github.com/anthropics/claude-code/issues/114730), [#114732 MCP tool approvals unanswerable in project threads](https://github.com/anthropics/claude-code/issues/114732).

---

## 4. Key PR Progress

**None.** No pull requests were updated in the last 24 hours. The repository shows zero PR activity for this window — notable in itself, as it means the Chrome regression and cost-control issues remain unaddressed by merged or in-flight changes.

---

## 5. Hot Discussions

No dedicated Discussions data was provided in the source dataset. Skipping this section.

---

## 6. Feature Request Trends

Distilled from open issues in this window:

- **IDE/UX parity:** In-session text search (Ctrl+F) in the VSCode extension (#65858) and desktop session find (#111317, #114709) are repeated asks — users want first-class navigation in long conversations.
- **Browser pane controls:** Requests for a mute control and default-mute for agent-opened tabs (#114384) — quality-of-life for autonomous browsing.
- **Project collaboration:** Sharing projects between users (#114730) and cross-session code-to-chat linking (#114729).
- **Session model clarity:** Users want visual session types and control over whether threads start in the main session (#114733).
- **Opt-in attribution:** Commit/PR attribution should default to off (#114295).

Overall trend: users are asking for **more granular control and transparency** around sessions, agent autonomy, and shared workspaces.

---

## 7. Developer Pain Points

Recurring frustrations across the tracker:

1. **Claude in Chrome site-blocking regression** — The Amazon/AWS block (#114233, #114393, #114246) is the dominant pain point; allowlists and "Always allow" fail to override, and it affects merchant and cloud workflows broadly.
2. **Runaway agent cost & subagent spawning** — Unprompted multi-agent orchestration (#113510, #114735) burning weekly limits; auto-compact failing to protect budgets (#114268).
3. **Instruction/config non-adherence** — CLAUDE.md/MEMORY.md rules ignored even with hooks (#106330); subdirectory CLAUDE.md loading inconsistently (#90449).
4. **Windows platform friction** — Bash `\\` escaping (#110308), broken search (#111317, #114709), auto-mode edit failures (#102351), and phantom "update available" prompts (#18047, #106316).
5. **Remote Control reliability** — Crashed servers never re-claim sessions (#91087); bridge-pointer.json never written, rotating environments on restart (#96346).
6. **Trust & consent** — Unsolicited commit/PR attribution (#114295) and host-interrupted tool calls misreported as user refusals (#113925).

**Bottom line:** The community's attention is split between an urgent, unresolved Chrome/Amazon regression and a rising wave of complaints about autonomous agent cost and behavior control. Zero PR or release activity this window means these issues remain open and unmitigated.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex Community Digest — 2026-12-07

## 1. Today's Highlights

The Codex team continued its rapid Rust release cadence, shipping **seven `rust-v0.176.0-alpha.x` builds** in 24 hours, indicating active internal stabilization work. Community attention remains dominated by **GPT-6.2 model-behavior regressions** (early stopping, overengineering, tool-call failures) and **Windows desktop sandbox regressions**. A wave of TUI-focused PRs from the `copyberry[bot]` automation landed, improving transcript pagination, rendering performance, and agent concurrency tooling.

---

## 2. Releases

Seven alpha builds of the Rust CLI were published in the last 24 hours:

- [`rust-v0.176.0-alpha.23`](https://github.com/openai/codex/releases) through [`rust-v0.176.0-alpha.29`](https://github.com/openai/codex/releases)

No changelogs were provided beyond version bumps. The tight release cadence (roughly one every few hours) suggests iterative internal testing rather than feature milestones. Developers on stable channels should not expect actionable upgrade guidance from these alone.

---

## 3. Hot Issues

**1. [#61670](https://github.com/openai/codex/issues/61670) — [Windows] ChatGPT Dot can read Codex project chats but fails to relay messages** *(26 comments, 👍3)*
Cross-agent relay between ChatGPT "Dots" and Codex project chats is broken on Windows. High comment count suggests multiple users hitting the same integration gap between the Dot ecosystem and Codex sessions.

**2. [#59941](https://github.com/openai/codex/issues/59941) — CreateProcessSecurityEnvironment 0x8007000F blocks all local commands** *(23 comments)*
A regression introduced by a Windows desktop auto-update that blocks *every* local command, including trivial `Get-Location`. This is a severe blocker for Windows Desktop users and warrants urgent triage.

**3. [#56324](https://github.com/openai/codex/issues/56324) — "Selected model is at capacity" on ALL models for 2+ days (Pro plan)** *(15 comments)*
Account-wide capacity errors persisting for days despite support confirming no outage. Highlights a likely account-state or routing bug that disproportionately affects Pro subscribers.

**4. [#42587](https://github.com/openai/codex/issues/42587) — Add context-aware suggested next prompts to the composer** *(15 comments, 👍13)*
The highest-upvoted open enhancement in this batch. The community clearly wants Claude-Code-style proactive prompt suggestions across CLI, App, and IDE composers.

**5. [#63434](https://github.com/openai/codex/issues/63434) — GPT-6.2 SOL repeatedly stops before completing approved tasks** *(10 comments, 👍10)*
A high-signal model-behavior report that GPT-6.2 SOL abandons multi-step tasks despite remaining work. Strong agreement (10 upvotes) points to a systemic rather than user-specific issue.

**6. [#63328](https://github.com/openai/codex/issues/63328) — Codex plugin does not load (VS Code)** *(9 comments, 👍4)*
The IDE extension fails to load entirely for VS Code 1.147.0 users. Blocks the primary IDE workflow for affected developers.

**7. [#63924](https://github.com/openai/codex/issues/63924) — App-server inherits NoNewPrivs, blocking sudo in Full access (Linux)** *(8 comments, 👍3)*
Novel Linux sandbox interaction: even "Full access" mode cannot escalate privileges because the app-server inherits `NoNewPrivs`. Impacts Arch/Debian repackagers and Linux power users.

**8. [#64217](https://github.com/openai/codex/issues/64217) — Repeated cybersecurity/Daybreak blocks interrupt workflows** *(8 comments)*
Safety filters fire repeatedly with minimal diagnostics, breaking legitimate development workflows. Signals a need for better false-positive telemetry and user-facing explanations.

**9. [#64392](https://github.com/openai/codex/issues/64392) — "Maximum length" hit after 16 prompts, no counter or warning** *(5 comments, 👍1)*
Context exhaustion arrives faster than previous releases and without warning. Users are demanding visible token budgets and graceful degradation.

**10. [#65931](https://github.com/openai/codex/issues/65931) — Pro: ~125% weekly quota consumed in under 13 hours** *(3 comments)*
Quota accounting appears broken or model consumption is spiking unpredictably. Combined with [#42357](https://github.com/openai/codex/issues/42357) (cached input draining limits), this is a growing billing-trust concern.

---

## 4. Key PR Progress

All ten items below were authored by the `copyberry[bot]` automation account and are marked **CLOSED** (likely merged or superseded), reflecting a large batch of TUI and SDK refinement work.

**1. [#66092](https://github.com/openai/codex/pull/66092) — Fix transcript history pagination across TUI pane switches**
Prevents stale transcript data from rendering into the wrong conversation when a history request races a pane switch — a subtle but user-visible correctness fix.

**2. [#66091](https://github.com/openai/codex/pull/66091) — Expose local and Cloud tasks in TUI experimental menu**
Adds an opt-in `/agents` experience in the local TUI, including Cloud thread attribution at prewarm time.

**3. [#66086](https://github.com/openai/codex/pull/66086) — Preserve displayed thread on event channel detach**
Fixes a UI bug where transcripts lingered after their event channel was dropped, by tracking the selected thread key explicitly.

**4. [#66071](https://github.com/openai/codex/pull/66071) — Update TypeScript SDK build/lint/test tooling**
Migrates to `tsdown`, TypeScript 7.1, and Oxlint; adds `pnpm typecheck` for source/tests/samples. Meaningful developer-ergonomics improvement for SDK contributors.

**5. [#66068](https://github.com/openai/codex/pull/66068) — Add on-demand lookup for subagent model choices**
Introduces an off-by-default `list_agent_models` tool so agents can see live model options before calling `spawn_agent`.

**6. [#66061](https://github.com/openai/codex/pull/66061) — Coalesce queued TUI frame requests into a single draw**
Eliminates redundant renders and fixes a monotonic-instant / Tokio-timer mismatch causing premature deadline fires.

**7. [#66060](https://github.com/openai/codex/pull/66060) — Reduce rendering work for TUI patch previews**
Avoids rendering the full diff just to check visibility, and stops syntax-highlighting lines that will be discarded.

**8. [#66037](https://github.com/openai/codex/pull/66037) — Refresh TUI image previews when terminal cell size changes**
Fixes blurry/stale Sixel previews after terminal zoom, while preserving selection and Find state.

**9. [#65973](https://github.com/openai/codex/pull/65973) — Honor model-required Daybreak access in the TUI**
Corrects cases where the TUI showed "Daybreak off" even when a model required it; fixes side-chat access-program omission.

**10. [#65972](https://github.com/openai/codex/pull/65972) — Surface configurable agent concurrency limit in role instructions**
Lets agents see and adjust their concurrency slots via config tools — a step toward more autonomous multi-agent orchestration.

---

## 5. Hot Discussions

### Q&A

- **[#9682](https://github.com/openai/codex/discussions/9682) — Where can I configure the skill folder?** *(4 comments)*
  Users want an agent-agnostic folder for skills/instructions rather than a Codex-specific `.codex` path, citing multi-agent workflows (Claude, etc.).

- **[#66043](https://github.com/openai/codex/discussions/66043) — `OPENAI_API_KEY` missing despite being exported**
  Intermittent env-var detection failure in interactive CLI, while `codex exec` works — a reproducible inconsistency worth investigating.

- **[#4614](https://github.com/openai/codex/discussions/4614) — How do I check Codex usage set with VS Code?** *(👍4)*
  Recurring demand for clear usage/billing visibility inside the IDE extension.

- **[#3972](https://github.com/openai/codex/discussions/3972) — How to add a directory to the workspace?**
  Requests broader workspace roots so tools like `go build`/`go test` writing to GOPATH can function.

- **[#3402](https://github.com/openai/codex/discussions/3402) — How are you debugging/inspecting MCP servers?**
  Community knowledge-sharing on MCP debugging pain, since reliability varies widely.

### Ideas

- **[#66048](https://github.com/openai/codex/discussions/66048) — Autonomous GUI testing and real-world comparison with Claude**
  Proposes end-to-end GUI test automation and comparative evaluation vs. competing agents.

### Show and tell

- **[#64945](https://github.com/openai/codex/discussions/64945) — PromptBill: local-first Codex CLI token tracker**
  MIT-licensed CLI/MCP server that parses `~/.codex/sessions`, attributes tokens per Git repo, and generates client invoices. Directly addresses cost-transparency pain.

- **[#64655](https://github.com/openai/codex/discussions/64655) — DDK Session Mesh: P2P task handoff across Codex sessions**
  Enables recursive delegation and one-level-at-a-time review between sessions — an organic multi-agent framework.

- **[#65497](https://github.com/openai/codex/discussions/65497) — Stabilizing plugin marketplaces via immutable Git revisions**
  Field report on eliminating plugin fingerprint churn and repeated Hook re-approvals.

- **[#66021](https://github.com/openai/codex/discussions/66021) — Deterministic local execution + LLM collaboration study**
  Empirical study reframing cost reduction as a broader human/agent collaboration question.

- **[#66094](https://github.com/openai/codex/discussions/66094) — H0 Tape: a native language for agent readers**
  Experimental programming language optimized for compact agent-readable instructions.

- **[#65985](https://github.com/openai/codex/discussions/65985) — Testing one marketplace across host-specific manifests + 20 shared skills**
  Publisher experience report on manifest-portability challenges.

---

## 6. Feature Request Trends

Distilled from the last 24h of issues and discussions:

1. **Usage & billing transparency** — Repeated requests for visible token budgets, counters, warnings, and accurate quota accounting ([#64392](https://github.com/openai/codex/issues/64392), [#42357](https://github.com/openai/codex/issues/42357), [#57854](https://github.com/openai/codex/issues/57854), [#4614](https://github.com/openai/codex/discussions/4614), PromptBill).
2. **Proactive/composer intelligence** — Context-aware next-prompt suggestions across all surfaces ([#42587](https://github.com/openai/codex/issues/42587)).
3. **Agent-agnostic configuration** — Shared skill/instruction folders usable across Codex, Claude, and other agents ([#9682](https://github.com/openai/codex/discussions/9682)).
4. **Multi-agent orchestration** — Concurrency limits, subagent model discovery, P2P handoff ([#65972](https://github.com/openai/codex/pull/65972), [#66068](https://github.com/openai/codex/pull/66068), [#64655](https://github.com/openai/codex/discussions/64655)).
5. **Workspace / sandbox flexibility** — Broader writable roots, ability to disable sandbox restrictions, and predictable Full access ([#3972](https://github.com/openai/codex/discussions/3972), [#62118](https://github.com/openai/codex/issues/62118), [#63924](https://github.com/openai/codex/issues/63924)).
6. **Autonomous GUI testing** — End-to-end UI test capability ([#66048](https://github.com/openai/codex/discussions/66048)).
7. **Model-choice control** — Users want to pin/switch models and stop unexpected model upgrades ([#66095](https://github.com/openai/codex/issues/66095), [#59835](https://github.com/openai/codex/issues/59835)).

---

## 7. Developer Pain Points

- **GPT-6.2 model regressions are the dominant theme.** Multiple independent reports describe early task termination ([#63434](https://github.com/openai/codex/issues/63434)), overengineering and validation gaps ([#65805](https://github.com/openai/codex/issues/65805)), and deterministic tool-call failures ([#65652](https://github.com/openai/codex/issues/65652)). This is eroding confidence in default model selection.
- **Windows desktop breakage.** Two long-running blockers — `CreateProcessSecurityEnvironment 0x8007000F` ([#59941](https://github.com/openai/codex/issues/59941)) and Dot relay failure ([#61670](https://github.com/openai/codex/issues/61670)) — severely impact Windows users, with the former blocking *all* local commands.
- **Cost/quota unpredictability.** "Selected model is at capacity" persisting for days ([#56324](https://github.com/openai/codex/issues/56324)) and 125% weekly quota burned in 13 hours ([#65931](https://github.com/openai/codex/issues/65931)) undermine trust in the billing model.
- **Opaque safety filters.** Daybreak/cybersecurity blocks fire without actionable diagnostics ([#64217](https://github.com/openai/codex/issues/64217)).
- **Sandbox/privilege friction on Linux.** `NoNewPrivs` inheritance blocks sudo even in Full access mode ([#63924](https://github.com/openai/codex/issues/63924)), and cloud-browser sandbox disabling is ineffective ([#62118](https://github.com/openai/codex/issues/62118)).
- **Extension reliability.** Plugin load failures ([#63328](https://github.com/openai/codex/issues/63328)) and missing model entries after refresh ([#66095](https://github.com/openai/codex/issues/66095)) disrupt IDE workflows.
- **Environment/config inconsistencies.** Env vars detected by `codex exec` but not the interactive TUI ([#66043](https://github.com/openai/codex/discussions/66043)).

---

*Digest generated 2026-12-07 from `github.com/openai/codex`. All links point to public issues, PRs, discussions, and release pages.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-07

## 1. Today's Highlights

The agent subsystem dominates today's activity, with a cluster of high-priority (p1) bugs around subagent recovery, generalist agent hangs, and browser agent failures on Wayland drawing sustained maintainer attention. A new nightly (`v0.73.0-nightly.20261207`) shipped alongside a batch of triage-stage issues from the same reporter concerning leftover temp files and silent misconfiguration in `mcp add`. Meanwhile, several agent-infrastructure fixes are moving through the PR queue, covering MCP timeouts, session deletion edge cases, and headless error reporting.

## 2. Releases

- **v0.73.0-nightly.20261207.g8ba1fdb29** — Automated nightly build. [Full changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29). Corresponding version-bump PR: [#30662](https://github.com/google-gemini/gemini-cli/pull/30662).

## 3. Hot Issues

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) — Subagent recovery after MAX_TURNS reported as GOAL success** *(p1, 14 comments)*
   `codebase_investigator` reports `status: "success"` / `Termination Reason: "GOAL"` despite hitting the turn limit before any analysis. Most-commented issue today; correctness bug that silently hides truncation from users.

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) — Zero-dependency OS sandboxing & post-execution intent routing** *(p2, 9 comments)*
   Proposal to exploit Gemini 3's native bash affinity while containing risk via sandboxing. High community interest as a security/UX design discussion.

3. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409) — Generalist agent hangs** *(p1, 8 comments, 👍8)*
   The generalist agent hangs indefinitely on trivial tasks like folder creation; workaround is instructing the model not to defer to subagents. Highest upvote count on the board.

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) — AST-aware file reads, search, and mapping** *(p2, 7 comments)*
   EPIC tracking whether AST-aware tooling reduces misaligned reads and token noise. Related investigation: [#22746](https://github.com/google-gemini/gemini-cli/issues/22746).

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) — Gemini does not use skills and sub-agents enough** *(p2, 7 comments)*
   Anecdotal but widely felt: custom skills and subagents go unused unless explicitly invoked. Directly affects the value proposition of the agent platform.

6. **[#30652](https://github.com/google-gemini/gemini-cli/issues/30652) — `gemini --version` leaves orphaned tmp files** *(needs triage, 4 comments)*
   Fresh report: every `--version`/`--help` run drops `projects.json.<uuid>.tmp` files in `~/.gemini` that never get cleaned up.

7. **[#30651](https://github.com/google-gemini/gemini-cli/issues/30651) — `gemini mcp add` silently records empty command** *(needs triage, 3 comments)*
   `gemini mcp add srvA --command /bin/echo` exits 0 with a success message but writes malformed settings. Silent misconfiguration is a sharp edge for MCP users.

8. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) — Browser subagent fails on Wayland** *(p1, 4 comments, 👍1)*
   Linux desktop users on Wayland see the browser agent terminate with `GOAL` after failing. Notable platform-coverage gap.

9. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) — Browser Agent ignores `settings.json` overrides** *(p2, 5 comments)*
   `maxTurns` and similar overrides are read by `AgentRegistry` but never applied to the browser agent — a configuration-trust issue.

10. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) — 400 error with >128 tools** *(p2, 3 comments)*
    Tool-count ceiling triggers API errors; expectation is smarter scoping of enabled tools. Relevant as MCP server adoption grows.

Honorable mentions: [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) (discourage destructive git/DB operations), [#20079](https://github.com/google-gemini/gemini-cli/issues/20079) (symlinked agent files not recognized), [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) (tmp scripts scattered across the workspace).

## 4. Key PR Progress

1. **[#30660](https://github.com/google-gemini/gemini-cli/pull/30660)** — Skips terminal compatibility warnings (e.g. `256-color support not detected`) in non-interactive/headless mode. Reduces CI log noise.
2. **[#30661](https://github.com/google-gemini/gemini-cli/pull/30661)** — Fixes deletion of sessions with short or hyphenated IDs, unblocking `--delete-session` and `/resume` for named sessions.
3. **[#30524](https://github.com/google-gemini/gemini-cli/pull/30524)** — Keeps MCP `initialize.instructions` in Tier 1 system instructions so they reliably reach the model and survive MCP refreshes.
4. **[#30521](https://github.com/google-gemini/gemini-cli/pull/30521)** — Headless `stream-json` now reports error status and exit code for failed shell commands instead of `"status": "success"`.
5. **[#30527](https://github.com/google-gemini/gemini-cli/pull/30527)** — Propagates underlying errors in headless MCP diagnostics and stops suggesting interactive `/mcp list` in non-interactive runs ([#30517](https://github.com/google-gemini/gemini-cli/issues/30517)).
6. **[#30523](https://github.com/google-gemini/gemini-cli/pull/30523)** — Migrated Claude hooks with regex-alternation matchers (`startup|resume|...`) are split into literal entries so `HookPlanner.matchesTrigger` actually fires ([#30514](https://github.com/google-gemini/gemini-cli/issues/30514)).
7. **[#30529](https://github.com/google-gemini/gemini-cli/pull/30529)** — CI fix: `unassign-inactive-assignees` now recognizes cross-referenced PRs, preventing wrongful unassignment of active contributors ([#30092](https://github.com/google-gemini/gemini-cli/issues/30092)).
8. **[#30528](https://github.com/google-gemini/gemini-cli/pull/30528)** — Correctly classifies project-local installs launched from subdirectories or monorepo workspace packages ([#30393](https://github.com/google-gemini/gemini-cli/issues/30393)).
9. **[#30533](https://github.com/google-gemini/gemini-cli/pull/30533)** — Cancels media token-count requests with the turn, letting the CLI stop promptly on user cancellation.
10. **[#30659](https://github.com/google-gemini/gemini-cli/pull/30659)** — Dependabot: 66 npm dependency updates in one group bump (`simple-git` 4.1.0, `@octokit/rest` 22.0.1, etc.). Worth a careful CI pass.

Also of note: [#30526](https://github.com/google-gemini/gemini-cli/pull/30526) (npm 12 `allow-remote` fix for `npm ci`) and [#30404](https://github.com/google-gemini/gemini-cli/pull/30404) (checkpoint names with `.json` no longer mangled — closed).

## 5. Hot Discussions

No discussion data was provided for this digest.

## 6. Feature Request Trends

- **Agent orchestration & self-awareness**: Recurring asks for subagents to see their own state and CLI mechanics ([#21432](https://github.com/google-gemini/gemini-cli/issues/21432)), auto-use of skills/subagents ([#21968](https://github.com/google-gemini/gemini-cli/issues/21968)), trajectory sharing via `/chat share` ([#22598](https://github.com/google-gemini/gemini-cli/issues/22598)), and an eval strategy for subagents ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601)).
- **Context efficiency**: AST-aware reads/search/mapping ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745), [#22746](https://github.com/google-gemini/gemini-cli/issues/22746)) and "tactful extraction" token-frugal read hierarchies ([#19561](https://github.com/google-gemini/gemini-cli/issues/19561)).
- **Persistent task state**: Replacing in-context `WriteToDo` with file-based CRUD tracking ([#18836](https://github.com/google-gemini/gemini-cli/issues/18836), [#21000](https://github.com/google-gemini/gemini-cli/issues/21000)).
- **Safety guardrails**: Discouraging destructive git/DB operations ([#22672](https://github.com/google-gemini/gemini-cli/issues/22672)) and OS-level sandboxing ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)).
- **Per-workspace policy scoping** ([#18397](https://github.com/google-gemini/gemini-cli/issues/18397)) and agent discovery via `settings.json` ([#18285](https://github.com/google-gemini/gemini-cli/issues/18285)).

## 7. Developer Pain Points

- **Agent reliability is the top frustration**: hangs ([#21409](https://github.com/google-gemini/gemini-cli/issues/21409)), false-success terminations ([#22323](https://github.com/google-gemini/gemini-cli/issues/22323)), and browser agent failures on Wayland ([#21983](https://github.com/google-gemini/gemini-cli/issues/21983)) erode trust in the subagent layer.
- **Configuration that silently doesn't apply**: `settings.json` overrides ignored by the browser agent ([#22267](https://github.com/google-gemini/gemini-cli/issues/22267)), `mcp add` writing empty commands ([#30651](https://github.com/google-gemini/gemini-cli/issues/30651)), and symlinked agent files not detected ([#20079](https://github.com/google-gemini/gemini-cli/issues/20079)).
- **Workspace hygiene**: the model littering tmp scripts ([#23571](https://github.com/google-gemini/gemini-cli/issues/23571)) and the CLI leaving orphaned `.tmp` files in `~/.gemini` ([#30652](https://github.com/google-gemini/gemini-cli/issues/30652)) create cleanup burdens before commits.
- **Headless/CI ergonomics**: misreported success statuses ([#30521](https://github.com/google-gemini/gemini-cli/pull/30521)), interactive suggestions in non-interactive runs ([#30527](https://github.com/google-gemini/gemini-cli/pull/30527)), and stray terminal warnings ([#30660](https://github.com/google-gemini/gemini-cli/pull/30660)) all point to a still-maturing automation story.
- **Tool-count limits**: the >128-tool 400 error ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)) signals friction as MCP ecosystems expand.

---
*Generated from github.com/google-gemini/gemini-cli activity for 2026-12-07.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-07

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity was heavy: a cluster of fresh `triage` reports (#5685–#5690) exposes model-routing and sandboxing regressions, while a long-standing Ubuntu keychain bug (#2165) continues to accumulate upvotes (23 👍) and remains unresolved. Notably, several older rendering and input regressions (#2103, #2145, #5533) were closed today, indicating maintainers are clearing backlog.

## 2. Releases

No releases in the last 24 hours.

## 3. Hot Issues

1. **#2165 — Ubuntu keychain support is broken** ([link](https://github.com/github/copilot-cli/issues/2165))
   OPEN since March, updated yesterday with 8 comments and 23 👍. Two distinct bugs (bad docs + missing `secret-tool` handling) make Linux auth painful. Highest-engagement issue in today's set and a clear signal that Linux parity is under-served.

2. **#5686 — Desktop 1.6.x: "Timed out applying the Sandbox configuration"** ([link](https://github.com/github/copilot-cli/issues/5686))
   A regression introduced between desktop 1.5.0 and 1.6.1/1.6.2 (CLI 1.0.115-7 → 1.0.119-3) causes roughly half of new sessions to fail. High severity for Windows desktop users; retries only mask the problem.

3. **#5685 — `copilot --version` extracts 328 MB into `$HOME` before parsing flags** ([link](https://github.com/github/copilot-cli/issues/5685))
   A self-extracting binary perf/UX issue: ~1s and 328 MB written even for read-only invocations. Impacts CI, containers, and ephemeral HOME setups. Just filed, likely to gain traction.

4. **#5690 — Gemini 4 Neon: arrays of objects in `additionalProperties` maps arrive malformed** ([link](https://github.com/github/copilot-cli/issues/5690))
   Tool-call arguments corrupted (`null`/`false`/numbers replacing objects), breaking `ask_user` labeled options. Model-specific serialization bug — matters for anyone testing non-default models.

5. **#5689 — `task` tool starts background agent with an out-of-schema model** ([link](https://github.com/github/copilot-cli/issues/5689))
   The tool accepts a model not in its own schema list, starts an agent, then fails ~50 ms later. Schema validation gap and confusing failure mode for agent orchestration.

6. **#5688 — Show which model Fusion (Auto) is actually using** ([link](https://github.com/github/copilot-cli/issues/5688))
   Feature request for a footer/status indicator of the routed model in Auto mode. Observability ask — low complexity, high transparency value.

7. **#5687 — ACP vs non-ACP session titles diverge** ([link](https://github.com/github/copilot-cli/issues/5687))
   Same conversation yields different session titles across `--acp` and `--headless --stdio` modes. Consistency issue for tooling that keys on titles.

8. **#5533 — Scrolled-up timeline jumps forward as output arrives** ([link](https://github.com/github/copilot-cli/issues/5533))
   CLOSED today. Reading position lost while reviewing history or Ctrl+T reasoning. Long-standing terminal UX complaint now resolved.

9. **#2145 — Arrow-keying through history with `@(filename)` hangs** ([link](https://github.com/github/copilot-cli/issues/2145))
   CLOSED today. Windows input regression from CLI 1.0.8; resolved after ~9 months of backlog.

10. **#2103 — ANSI escape stripping garbles PTY-boundary output** ([link](https://github.com/github/copilot-cli/issues/2103))
    CLOSED today. Non-deterministic leakage of escape fragments (`1m`, `]8;;`, OSC 8 URLs) into captured output — a subtle bash-tool correctness fix.

*Also notable:* **#3643** (`/skills reload` vs `/skills list` mismatch, CLOSED) and **#5488** (skill budget truncation warning, CLOSED) round out today's cleanup wave.

## 4. Key PR Progress

No pull requests were updated in the last 24 hours.

## 5. Hot Discussions

No discussion data was provided for this period.

## 6. Feature Request Trends

- **Model transparency & control**: Explicit demand (#5688) for visibility into which model Auto/Fusion routes to, plus stricter validation of model selection in tools (#5689).
- **Platform parity**: Linux keychain/auth (#2165) remains the loudest cross-platform gap; Windows input and rendering bugs dominate the recently-closed queue.
- **Plugin/skill ergonomics**: Skill reload/list consistency (#3643) and better signaling when the skill catalog is truncated (#5488) point to growing reliance on the skills system.
- **Non-interactive/headless consistency**: ACP vs non-ACP divergence (#5687) reflects a broader need for predictable behavior across automation modes.

## 7. Developer Pain Points

1. **Linux authentication remains fragile** — incorrect docs and missing dependency handling (#2165) frustrate Ubuntu users; highest 👍 count of the day.
2. **Startup bloat in the self-extracting binary** — unconditional 328 MB extraction on `--version` (#5685) breaks containerized/CI usage patterns.
3. **Regression fatigue on the desktop app** — sandbox config timeouts (#5686) after an auto-update erode trust in release cadence.
4. **Rendering/input stability** — Though several bugs closed today (#2103, #2145, #5533), the volume of terminal-rendering and keyboard issues signals ongoing friction in the TUI layer.
5. **Model-routing surprises** — Silent or failing model selection (#5689, #5688, #5690) makes agent behavior hard to reason about, especially with non-default models.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-07

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but issue and PR activity remains very heavy. The dominant themes today are **free-tier reliability** (the mega-thread #59387 now at 443 comments), **Windows platform friction** (console flashing, Smart App Control blocking `rg.exe`, service startup failures), and **context/compaction correctness bugs** affecting subagents. On the PR side, core maintainers are actively hardening Code Mode, session interrupt cascading, and SDK dependency hygiene.

---

## 2. Releases

No new releases in the last 24 hours. *(Current latest referenced in issues: v2.4.5)*

---

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — [zen] Free tier issues mega-thread** (443 comments, 👍32)
   The canonical thread for free-tier quota problems: usage limits that never reset, `subscribe to Go` errors, and desktop client incompatibilities. Extremely high engagement — this is the community's single biggest ongoing pain point.

2. **[#52266](https://github.com/anomalyco/opencode/issues/52266) — Windows: console windows flash ~1/sec (re-report of #22414, #31629)** (23 comments, 👍9)
   `git.exe` and other console-subsystem processes spawn visible windows because `CREATE_NO_WINDOW` isn't passed. A long-standing regression re-reported twice — signals a platform-parity gap the team has struggled to close.

3. **[#10884](https://github.com/anomalyco/opencode/issues/10884) — [FEATURE]: MCP Apps support in desktop app** (17 comments, 👍62)
   Highest-upvoted open feature request. With MCP Apps spec stabilized, users want first-class app integration in the desktop client. Strong signal for roadmap prioritization.

4. **[#32825](https://github.com/anomalyco/opencode/issues/32825) — OPENCODE_CONFIG_DIR replaces global config in v2 services** (12 comments, 👍2)
   A config-loader split between legacy and v2/core paths that silently drops global config. Reproduced — a migration hazard for users on 2.x.

5. **[#56862](https://github.com/anomalyco/opencode/issues/56862) — Subagents failing with context compaction** (11 comments, 👍4)
   Subagents compact prematurely and lose their task context when reading large files. Directly affects reliability of multi-agent workflows.

6. **[#67371](https://github.com/anomalyco/opencode/issues/67371) — Explain the `*` external-directory prompt** (8 comments)
   Originally filed as a bug, reclassified as a UX/documentation gap around the shell-scanner fallback. Good example of unclear permission semantics.

7. **[#68513](https://github.com/anomalyco/opencode/issues/68513) — `@opencode-ai/sdk` pins `cross-spawn` 7.0.6 (3 advisories)** (3 comments, severity: high)
   Supply-chain security issue: exact pin on a vulnerable version affecting Windows consumers. Worth watching for a fast patch.

8. **[#68725](https://github.com/anomalyco/opencode/issues/68725) — macOS native app can't add 2.4+ servers** (3 comments)
   Pairing/password connections between 2.4.x clients and servers fail — a fresh regression in the newest desktop release.

9. **[#65316](https://github.com/anomalyco/opencode/issues/65316) — Parent reports completion while native subagent still works** (3 comments)
   Race condition in the subagent lifecycle producing premature "done" reports and duplicate assistant turns. Core orchestration correctness.

10. **[#64914](https://github.com/anomalyco/opencode/issues/64914) — Desktop leaks inotify instances on KDE** (2 comments)
    Electron main process exhausts per-user inotify limits, degrading the whole desktop session over time. Linux desktop stability concern.

---

## 4. Key PR Progress

1. **[#68804](https://github.com/anomalyco/opencode/pull/68804) — feat(core): concurrent REPL cells with psychoscript 0.14.3**
   Bumps psychoscript and enables concurrent Code Mode REPL cells behind the opt-in `codemode_repl` flag.

2. **[#67302](https://github.com/anomalyco/opencode/pull/67302) — fix(core): cascade session interrupt into subagent tree**
   Closes #66398: interrupting a parent session now stops child subagents (with an `interrupt_cascade` flag). Addresses a real runaway-agent complaint.

3. **[#68433](https://github.com/anomalyco/opencode/pull/68433) — fix(ai): stream reasoning_text deltas on every Responses route**
   Closes #68430; fixes missing reasoning stream events outside first-party OpenAI routing.

4. **[#67562](https://github.com/anomalyco/opencode/pull/67562) — fix(client): truncate committed revert at boundary message**
   Corrects transcript truncation logic on `session.revert.committed` — reverts previously cut by ID sort order rather than the boundary message.

5. **[#68798](https://github.com/anomalyco/opencode/pull/68798) — fix(core): rebuild Code Mode catalog as blocks with exact updates**
   Supersedes #68759; makes catalog updates equal to the diff of a freshly rendered catalog, eliminating stale counts/namespace drift.

6. **[#68796](https://github.com/anomalyco/opencode/pull/68796) — feat(nix): NixOS module for declarative server instances**
   Adds `nixosModules.default` running `opencode serve` as systemd services — meaningful for Nix/NixOS deployment users.

7. **[#68790](https://github.com/anomalyco/opencode/pull/68790) — fix(core): reload agents/commands edited through symlinked directories**
   Closes #58904; fixes stale config when agent directories are symlinks.

8. **[#68795](https://github.com/anomalyco/opencode/pull/68795) — fix(cli-rs): wait out lock directory Windows is still deleting**
   Native client port of #68770 — hardens Windows lock-directory races.

9. **[#68799](https://github.com/anomalyco/opencode/pull/68799) — refactor(core): release stale REPL/Claude session/live step entries**
   Closes three in-memory retention gaps in process-global registries — reduces long-session memory growth.

10. **[#68061](https://github.com/anomalyco/opencode/pull/68061) — feat(tui): syntax highlighting in permission prompts**
    Closes #54700 (also requested in #55486, #38526) — improves reviewability of commands before approval.

---

## 5. Hot Discussions

No GitHub Discussions data was provided for this digest; this section is omitted.

---

## 6. Feature Request Trends

Distilled from the issue set, the most-requested directions are:

- **MCP Apps integration** (#10884, 👍62): bring the stabilized MCP Apps spec into the desktop client as a first-class capability.
- **Explicit model allowlists / curated catalogs** (#64560): v2 can only subtract from the catalog via per-model `disabled: true`; users want first-class whitelists, ideally with OpenRouter presets.
- **Better permission/command transparency** (#67371, #68061): explain shell-scanner fallbacks (`*`) and syntax-highlight commands in permission prompts.
- **Provider plan/usage visibility** (#68773): surface Claude Agent 5-hour and weekly plan limits in the session Context tab.
- **Desktop UX polish** (#68724): collapsible provider groups in the model picker; also detachable-worktree opt-outs (#65784).
- **Richer stateless API surface** (#49549): `/api/experimental/generate` should accept `system`, `messages`, and `generation` like `LLM.request` does.

---

## 7. Developer Pain Points

- **Free-tier reliability is the #1 frustration.** Issue #59387 aggregates quota counters that never reset, misleading subscription prompts, and desktop-version lockouts — with 443 comments it clearly dominates community sentiment.
- **Windows platform friction is chronic.** Repeated reports of flashing console windows (#52266), unsigned `rg.exe` blocked by Smart App Control (#68489), background-service startup failures requiring manual `opencode service stop` (#62326), and lock-directory races (#68795).
- **Context compaction and subagent orchestration correctness.** Subagents compact prematurely (#56862, #68782), parents declare completion while children still run (#65316), and empty assistant turns reach strict providers causing unrecoverable 400s (#64771).
- **Session poisoning from bad message payloads.** A password-protected PDF (#68744) or an empty content block bricks a session permanently because the offending turn is replayed every request.
- **Config-loader divergence between legacy and v2 paths** (#32825) plus stale config with symlinked directories (#68790) create confusing, hard-to-diagnose environments.
- **Supply-chain hygiene expectations.** The `cross-spawn` exact pin with three advisories (#68513) drew immediate, detailed reporting — the community is watching SDK dependency posture.

---

*Generated for the OpenCode community — data as of 2026-12-07 from `github.com/anomalyco/opencode`.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi Community Digest — 2026-12-07

## 1. Today's Highlights

The Pi project saw a heavy triage day with 24 issues updated in the last 24 hours, though no new releases were published. Notable activity centers on **agent-loop safety** (a 390-call grep loop incident), **performance regressions** (quadratic startup time with large `models.json`), and continuing work on the **Agent Client Protocol (ACP)** discussion, which remains the most-upvoted community thread. Several bugs around MCP, TUI rendering, and provider defaulting were closed with fixes or accepted as known issues.

## 2. Releases

No new releases in the last 24 hours.

## 3. Hot Issues

1. **[#3200](https://github.com/earendil-works/pi/issues/3200)** — *Support video/audio content in prompt command.* Extending the `prompt` RPC to forward video and audio alongside images would unlock true multimodal workflows for models like Gemma 4 and GPT-4o. Long-running (since April) with 16 comments and 8 👍 — clearly a persistent community ask.

2. **[#8810](https://github.com/earendil-works/pi/issues/8810)** — *Extension-registered providers intermittently ignore defaultProvider/defaultModel.* A subtle race/ordering bug that silently routes users to the wrong provider on fresh sessions. 13 comments and 9 👍 suggest this bites real users in production. High priority for extension ecosystem reliability.

3. **[#10702](https://github.com/earendil-works/pi/issues/10702)** — *llama.cpp provider: graded reasoning_effort missing and thinking dropped on unload.* Two remaining gaps after #9528 leave the built-in llama.cpp provider incomplete. Important for local-inference users who rely on thinking controls.

4. **[#12879](https://github.com/earendil-works/pi/issues/12879)** — *Agent loop has no guard against repeated work with varied call surface (390-call grep loop).* A concrete, measured runaway-agent case: 390 near-identical grep calls on a nonexistent env-var. Highlights a gap between dedup-by-identity and dedup-by-intent. High signal for anyone running long agent sessions.

5. **[#12867](https://github.com/earendil-works/pi/issues/12867)** — *Startup time grows quadratically with custom models in models.json.* With ~6,600 models (OmniRoute gateway), startup hit 3+ minutes on a Raspberry Pi 4, all time in `applyModelsJson → findModelDefaults`. A clear algorithmic fix opportunity with real UX impact for large-provider users.

6. **[#12292](https://github.com/earendil-works/pi/issues/12292)** — *Let extension pickers opt out of OSC 7501 "blocked" status.* `select()` always marks the session blocked even for non-decision dialogs — misleading for terminals keying off blocked state. Small API surface change (`blocked?: BlockedStatus | false`).

7. **[#12865](https://github.com/earendil-works/pi/issues/12865)** — *openai-codex direct SSE closes near ~900s on Pi 1.8.0.* Reproducible socket termination at ~899s across 1.7.0 and 1.8.0. Points at a timeout or upstream keep-alive mismatch, not a regression.

8. **[#12873](https://github.com/earendil-works/pi/issues/12873)** — *authorizeMcp retries failed authorization code exchanges, wiping tokens and masking invalid_client.* In `packages/mcp/src/oauth/flow.ts`, error handling invalidates valid credentials on recoverable errors. A security- and UX-relevant MCP bug worth prioritizing.

9. **[#12860](https://github.com/earendil-works/pi/issues/12860)** — *Add SubQ (Savant, 4M context) as a provider.* A concrete, author-driven request with base URL, API key var, and model IDs specified. Signals demand for very-long-context providers.

10. **[#12875](https://github.com/earendil-works/pi/issues/12875)** — *Published `find.d.ts` uses `path.PlatformPath`, removed from `@types/node >=25`.* Breaks `skipLibCheck: false` consumers on Node 25/26 typings. A packaging hygiene issue that blocks strict-TS users upgrading Node.

## 4. Key PR Progress

1. **[#12877](https://github.com/earendil-works/pi/pull/12877)** (CLOSED) — *Normalize tool result output for OpenAI Responses API.* Prevents upstream `input/*/output must be string or array` validation failures by handling malformed/non-array content. Directly addresses a class of OpenAI Responses breakage.

2. **[#12859](https://github.com/earendil-works/pi/pull/12859)** (CLOSED) — *Gate `--model` forwarding on child-resolvable providers.* Fixes subagent model forwarding when the parent's provider comes from an extension but the child runs with `--no-extensions`. Fixes #12856.

3. **[#12825](https://github.com/earendil-works/pi/pull/12825)** (OPEN) — *Restore a new Pi from a backup through onboarding (ERNDL-1160).* Adds a "things layer" addition to support restore-from-backup during onboarding. Still open, design approved upstream.

4. **[#12614](https://github.com/earendil-works/pi/pull/12614)** (OPEN) — *Google AI Ultra plan.* Adds support for Google's AI Ultra subscription tier. No summary provided, but open and updated recently.

*Only 4 PRs were updated in the last 24 hours. Two are closed fixes and two are feature branches in flight.*

## 5. Hot Discussions

**Ideas**

- **[#4444](https://github.com/earendil-works/pi/discussions/4444)** — *Supporting the Agent Client Protocol (ACP).* 56 👍 and 5 comments. The thesis: Pi's RPC mode is pi-specific, so every editor integration requires a custom client. Adopting ACP — a standard agent-to-editor protocol — would make Pi embeddable in any ACP-compatible editor with no custom glue. This is by far the highest-signal community idea in the dataset and the closest thing to an ecosystem-level roadmap signal.

## 6. Feature Request Trends

- **Multimodal prompt surface:** Extending `prompt` beyond images to video/audio (#3200) to match modern model capabilities.
- **Provider ecosystem expansion & correctness:** Requests for new providers (#12860 SubQ 4M context, #12614 Google AI Ultra), plus reliability fixes for extension-registered providers ignoring `defaultProvider`/`defaultModel` (#8810) and llama.cpp thinking/effort gaps (#10702).
- **Agent loop safety and control:** Guarding against runaway repeated work (#12879) and richer `beforeToolCall` semantics so blocked calls can carry details (#12861).
- **TUI/editor ergonomics:** Configurable redo action (#12876), live-then-collapse thinking blocks (#12871), opt-out of OSC 7501 blocked status for pickers (#12292), and native terminal scrollback defaults (#12862).
- **Interoperability:** ACP support (#4444) to standardize editor/agent integration.
- **Long-horizon context management:** Lossless archive-based handoff/compaction (#12866) as an alternative to lossy `/compact` summarization.

## 7. Developer Pain Points

- **Performance cliffs with large configs:** Quadratic behavior in `applyModelsJson`/`findModelDefaults` makes Pi effectively unusable with large custom model catalogs (#12867).
- **Silent misrouting and state bugs:** Extension-registered providers falling back to the wrong default (#8810) and MCP OAuth retries wiping working tokens (#12873) — both are the kind of silent failures that are hard to debug from outside.
- **Terminal/TUI rendering fragility:** `ansiCodeLength` swallowing visible text after CSI sequences not ending in `m/G/K/H/J` (#12872), `visibleWidth` cache thrashing on box-drawing rows (#12869), and laggy native scrollback (#12862) — repeated friction for terminal-native users.
- **Type/Node compatibility breakage:** Published `.d.ts` files depending on removed `@types/node` symbols break strict consumers on Node 25/26 (#12875).
- **Runaway agent loops:** No guard against repeated work with varied call surfaces (#12879) — a real cost and latency risk for autonomous runs.
- **CLI surface inconsistency:** `--mode rpc` rejecting flags the general CLI accepts (#12874) creates integration mismatches for headless embedders.
- **Dependency security advisories:** `ws` and `minimatch` advisories in the 1.8.0 release lock (#12870) remain on downstream users' radars pending a patch.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest — 2026-12-07

## Today's Highlights

Qwen Code shipped **v0.29.5** alongside a TypeScript SDK release (v0.1.46) and Desktop build, headlined by **session-scoped JavaScript REPL tool mode** (one QuickJS runtime shared across calls in a live session) and an **opt-in confined Shell profile** for Hosted Agent Sessions. Behind the release, the long-running CI reliability saga on the Managed Agent gate continues to dominate issue activity, while a trio of P2 performance issues (#19232, #19309, #19315) reveals sustained focus on session management, caching, and Java Session Store SQL efficiency.

---

## Releases

**v0.29.5** (CLI)
- [Session-scoped JS REPL Tool Mode](https://github.com/QwenLM/qwen-code/pull/18997): one QuickJS runtime shared across tool calls within the same live session.
- **Opt-in confined Shell profile** for Hosted Agent Sessions: isolates shell commands with read-restricted scope.

**sdk-typescript-v0.1.46**
- Bundles CLI **v0.29.5** (built from source at the same branch/ref).

**desktop-v0.29.5**
- CI fix routing legacy transcript renderer fetches through proxy, npm registry mirror, and verified cache ([#19301 follow-up work by @wenshao](https://github.com/QwenLM/qwen-code/pull/19301)).

**v0.29.4-nightly.20261206.4ef193f0**
- Docs: Rust session scanner design marked implemented ([#19117](https://github.com/QwenLM/qwen-code/pull/19117)).
- Fix for managed-agent activation regression.

---

## Hot Issues

1. **[#18258 — Main CI failed: Managed Agent gate](https://github.com/QwenLM/qwen-code/issues/18258)** *(OPEN, 191 comments)* — The single longest-running open CI failure, involving `HostedMonitorRunFaultGatesIT` fault gates on MySQL. Still triaging with no resolution after ~2 weeks; the bot-driven noise speaks to systemic test flakiness in the Managed Agent harness.

2. **[#19232 — Stop losing settled Hosted Turns and shrink resident dispatch backlog](https://github.com/QwenLM/qwen-code/issues/19232)** *(P2, 20 comments)* — Measured resident-session dispatch backlog where Turns settle in the Harness journal but stay `ACCEPTED` in Java. A real correctness concern for managed-agent throughput.

3. **[#18342 — Main CI failed: E2E Tests (no test identified)](https://github.com/QwenLM/qwen-code/issues/18258)** *(CLOSED, 240 comments)* — The highest-comment thread in the window; eventually dismissed as provisional since a newer push covered it. Illustrative of the CI noise problem.

4. **[#19309 — Session restore rebuilds transcript index from scratch](https://github.com/QwenLM/qwen-code/issues/19309)** *(P2 by @wenshao)* — Web Shell `qwen serve` ignores its own transcript index cache on restore, causing slow loads for large sessions. Clear actionable perf bug.

5. **[#19272 — Sandbox startup errors still exit 0](https://github.com/QwenLM/qwen-code/issues/19272)** *(P2)* — `qwen --sandbox bogus -p hi` prints a red error but returns exit code 0. Breaks CI scripts relying on exit codes — a footgun for automation.

6. **[#19273 — `qwen mcp add` silently writes empty command](https://github.com/QwenLM/qwen-code/issues/19273)** *(P2)* — Unknown flag placed before the command is swallowed; settings get an empty `command` field while the CLI reports success. Another silent-failure class bug.

7. **[#19337 — Show weekly credit usage for Qwen Subscription login](https://github.com/QwenLM/qwen-code/issues/19337)** *(feature request)* — Requests `/usage` and `qwen usage --json` for subscription credit visibility. Early but fast-accumulating interest (4 comments within hours of filing).

8. **[#19255 — Support `web_search`/`web_fetch` in execution sandbox](https://github.com/QwenLM/qwen-code/issues/19255)** *(P2)* — Sandboxed sessions lose the built-in web search agent. Directly paired with PR #19322.

9. **[#19292 — Invalid RPM dependency metadata blocks Fedora 45 install](https://github.com/QwenLM/qwen-code/issues/19292)** *(P1, CLOSED)* — Desktop 0.29.1 RPM fails on Fedora 45 despite satisfied deps; resolved by [#19301](https://github.com/QwenLM/qwen-code/pull/19301).

10. **[#12059 — vscode-ide-companion remote-webview failure modes](https://github.com/QwenLM/qwen-code/issues/12059)** *(P3, carried from 2026-09)* — Long-running follow-up on forward-port Host gate, IPv6 CSP, and Remote-SSH/WSL. Still open after 3 months — signals a hard-to-close IDE integration gap.

---

## Key PR Progress

1. **[#19318 — Accelerate cold session artifact library scanning with Rust helper](https://github.com/QwenLM/qwen-code/pull/19318)** by @wenshao — Extends the native session-scanning helper with a cold-artifact subcommand and dual-track fast path across core services and daemon routes.

2. **[#19321 — Rust dual-track usage replay and token ledger aggregation](https://github.com/QwenLM/qwen-code/pull/19321)** by @wenshao — Fast paths for unpersisted transcript replay and monthly token ledger aggregation, with automatic JS fallback.

3. **[#19293 — Run bundled CLI under system Node on Linux](https://github.com/QwenLM/qwen-code/pull/19293)** by @yiliang114 — Fixes the VS Code companion's sharp SIGSEGV by avoiding the Electron-as-Node runtime for image processing. Addresses the P1 crash-loop in #19263.

4. **[#19322 — Admit `web_search` and `web_fetch` in the tool execution sandbox](https://github.com/QwenLM/qwen-code/pull/19322)** by @nc568 — Implements the ask from #19255; sandboxed sessions keep the built-in search agent.

5. **[#19298 — Clear high/critical production CVE audit findings](https://github.com/QwenLM/qwen-code/pull/19298)** by @yiliang114 — Upgrades `tar` to v8 and other prod deps to unblock the daily CVE audit (#18397).

6. **[#19301 — Make RPM dependency metadata resolvable](https://github.com/QwenLM/qwen-code/pull/19301)** by @yiliang114 — Fixes Tauri's RPM bundler emitting unparseable `Dependency::any` strings; closes #19292.

7. **[#19052 — Preserve selected approval policy in Plan mode](https://github.com/QwenLM/qwen-code/pull/19052)** — Plan mode now retains Shell/Monitor approval policy; YOLO skips confirmation only for read-only-unknown commands.

8. **[#19344 — Bound reconcile ledger reads, remove unused sync reader](https://github.com/QwenLM/qwen-code/pull/19344)** by @wenshao — Memory-bounds every converted daemon ledger reader and deduplicates async helpers; follow-up hardening from #19326.

9. **[#19245 — Show session hooks in the managed sidebar](https://github.com/QwenLM/qwen-code/pull/19245)** *(merged)* by @yiliang114 — Read-only WebShell half of the session Hooks feature, gated by the `hooks` session capability.

10. **[#19324 — Commit a journal transaction with fewer SQL statements](https://github.com/QwenLM/qwen-code/pull/19324)** *(merged)* by @doudouOUC — Item J2 of #19315: one locking read replaces five statements on the session row. Part of the broader managed-agent SQL cost reduction.

---

## Hot Discussions

*No Discussion data was provided in the source dataset; this section is omitted.*

---

## Feature Request Trends

- **Sandbox tool parity** — Repeated requests (#19255 / PR #19322) to bring `web_search` and `web_fetch` into the `tools.executionSandbox` allowlist so sandboxed sessions retain first-class search.
- **Subscription / usage visibility** — #19337 asks for weekly credit percentage, reset time, and a machine-readable `qwen usage --json`. Likely a growing theme as Qwen Subscription adoption expands.
- **Remote/workspace context for Hosted turns** — #13057 (carried) pushes for Hosted model turns to receive the remote Workspace's `QWEN.md`/`AGENTS.md` and rules; multi-agent roadmap driver.
- **CI/merge-gate optimization** — #18998 and #19159 track cutting PR CI from 45–50 min, with concrete asks around oxfmt, shellcheck, and incremental tests.
- **Bilingual design docs** — #17078 and #17302 show a steady background demand for zh-CN siblings under the `AGENTS.md` bilingual rule.

## Developer Pain Points

- **Silent CLI failures** — Two P2 bugs land in the same day (#19272 exit 0 despite sandbox failure; #19273 empty MCP command written with success message). Both break scripted/CI use and erode trust in exit codes.
- **CI flakiness and noise** — The Managed Agent gate (#18258, #18287, #18288) and E2E tests (#18342) generate hundreds of bot comments; maintainers are spending effort on triage rather than signal. #18998 tracks the broader remediation.
- **Performance regressions in session management** — #19309 (transcript index rebuild), #19307 (JS fallback for large attribution snapshots), and #19232 (settled Turns stuck `ACCEPTED`) point to caching and dispatch gaps surfacing at scale.
- **Desktop packaging friction** — RPM metadata (#19292) and Linux sharp SIGSEGV under Electron-as-Node (#16127, #19263) remain the top platform-specific blockers for VS Code / Desktop users on Linux.
- **Credential/PAT isolation debt** — #19346 formalizes the remaining CI/CD credential-isolation batches, evidencing ongoing security hardening across bot workflows and release pipelines.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*