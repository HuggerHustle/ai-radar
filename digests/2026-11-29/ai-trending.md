# AI Open Source Trends 2026-11-29

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-29 01:57 UTC

---

# AI Open Source Trends Report
**Date: 2026-11-29**

---

## 1. Today's Highlights

The AI open-source ecosystem today is dominated by an aggressive convergence around **agent skills, harnesses, and context infrastructure** — the "plumbing" that makes coding agents (Claude Code, Codex, Cursor, Gemini CLI) actually useful. The single most explosive signal is the emergence of a **cross-vendor "Agent Skills" standard**: bundles like `Claude-BugHunter`, `obra/superpowers`, `google-labs-code/stitch-skills`, and `mvanhorn/last30days-skill` all adopt a portable skill format usable across multiple agent runtimes, suggesting skills are becoming a first-class distribution unit. Simultaneously, **context/token economics** has become a hot battleground, with token-compression tools (`caveman`, `headroom`) and vectorless RAG (`PageIndex`, `LEANN`) challenging the assumption that bigger context windows win. Traditional infra remains strong — `firecrawl` (+717 today) and `openvino` show the data-and-inference layer is still where the durable value sits. Notably, today's list is heavy on **vertical AI applications** (bug bounty, job search, stock analysis, video clipping, App Store compliance), indicating the ecosystem has shifted from "build an agent" to "ship a vertical agent."

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 212,350 (+717) | Knowledge infrastructure that lets agents search, scrape, and access 550+ data providers through one API. It's the de-facto web-data layer for agents and one of today's top gainers, signaling that retrieval quality is the new moat. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | (+113) | Open-source toolkit for optimizing and deploying AI inference across Intel hardware. Its presence on the trending list reflects continued demand for edge/on-prem inference optimization. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | (+215) | Cursor's official plugin specification and plugin set. Signals that IDE-agent vendors are formalizing extensibility, pushing plugin ecosystems as a competitive front. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | (+561) | "Making ALL Software Agent-Native" — turns any CLI into an agent-callable interface via a hub. A strong signal that the CLI is being re-imagined as the universal agent tool interface. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 312,523 | Agent harness performance optimization system spanning skills, memory, security, and research-first development across Claude Code, Codex, Cursor and more. Huge star count reflects intense interest in squeezing more out of agent harnesses. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 123,544 | Skill + local proxy that shortens agent answers and tool output while keeping originals recoverable. Token-efficiency tooling is emerging as a distinct infra category. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,308 | Build modular, scalable LLM applications in Rust. Represents the growing Rust-for-AI tooling niche. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | (+819) | An agentic skills framework and software development methodology that "just works." One of today's hottest repos, it embodies the shift toward reusable, portable agent skill packs. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 266,790 | "The agent that grows with you" — a self-improving personal agent. Its massive star base reflects NousResearch's strong community and the appetite for adaptive agents. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,126 | Open-source personal AI assistant and agent harness with memory, multi-agent, multi-model, and multi-channel support. Lightweight and one-line install, it targets the personal-agent mainstream. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,422 | A lightweight open-source personal agent. Part of HKUDS's rapid multi-repo expansion, it shows the lab shipping across the agent stack. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,223 | Rust coding agent for terminal, web, and desktop with multi-agent fleets, MCP, and OS sandboxing. Notable for bringing Rust performance/safety to the coding-agent space. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,036 | The frontend stack for agents and generative UI, plus makers of the AG-UI Protocol. It's the leading layer for putting agent UIs into real apps. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,295 | Open-source library for AI browser agents plus a hosted cloud. Remains the reference implementation for web-navigating agents. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | (+272) | The open-source agent for CI/CD reliability. A clear example of agents moving into DevOps/SRE verticals. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | (+1,367) | A Claude Code skill bundle for bug hunting and red-teaming: 85 skills, 16 slash commands, 681 disclosed-report patterns across 24 vulnerability classes. Today's #1 gainer and a template for high-value vertical skill packs. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 85,396 | Open-source AI job-search agent that scans boards, scores jobs 1–5 against your CV, and tailors resumes. Runs locally in Codex/OpenCode or as a Claude Code plugin — a fully verticalized agent. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,179 | LLM-powered multi-market stock analysis with multi-source data, news, dashboards, and scheduled runs. Shows finance as a top vertical for agentic apps. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 80,980 | Turns documents or topics into native PowerPoint decks with shapes, charts, narration, and custom templates. A strong example of generative-AI replacing Office workflows. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 146,243 | Generates HD short videos from a topic or keyword via automated AI workflows. A perennial favorite in the AI content-creation category. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | (+513) | Open-source OpusClip alternative — local-first AI clipping with MCP server and zero subscriptions. Riding the short-video boom with a privacy-first, self-hosted angle. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | (+908) | Playbook and pre-submission guard with 128 documented rejection patterns and 117 regulatory deadlines (EU AI Act, DSA, COPPA). An agent skill targeting a real, painful compliance niche. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 72,590 (+395) | Train your own 64M LLM from scratch in 2 hours. Its dual trending/topic presence shows continued hunger for from-scratch LLM education. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,332 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. Still the canonical training/inference backbone. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,212 | Implement a ChatGPT-like LLM in PyTorch step by step. A cornerstone of the "learn by building" movement. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,818 | Learn LLM inference systems on Apple Silicon by building a tiny vLLM + Qwen. Bridges systems engineering and LLM inference — a rare, valuable niche. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,653 | LLM evaluation platform supporting OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation is increasingly the gatekeeper for model adoption. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,421 | Get up and running with Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and more. The default local-model runtime continues to anchor the ecosystem. |
| [thinkwee/AgentsMeetRL](https://github.com/thinkwee/AgentsMeetRL) | HTML | 1,905 | Awesome list for Agentic RL. A signal that reinforcement learning for agents is becoming a distinct research thrust. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 94,874 | A RAG engine that grew into "context infrastructure" and an agent-native database. Reflects RAG maturing from pipeline to platform. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,596 | The memory layer for AI agents — drop-in persistent context for production. Memory is consolidating as a core primitive alongside retrieval. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 120,445 | Persistent cross-session context that captures, compresses, and re-injects agent activity. Works across Claude Code, Codex, Gemini, Hermes, Copilot and more — a cross-agent memory standard in the making. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,833 | Document index for vectorless, reasoning-based RAG. Challenges the vector-DB orthodoxy with a reasoning-first retrieval approach. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,844 | MLSys 2026 Best Paper — RAG on everything with 97% storage savings, fully private on-device. A standout efficiency result worth watching. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 35,754 | High-performance, massive-scale vector database and search engine. A durable leader in the vector-DB category. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,090 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 60–95% token savings on JSON. Token economics as a first-class RAG concern. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 42,984 | Self-evolving context database unifying agent memory, knowledge RAG, and skills. A major cloud vendor betting on unified context infrastructure. |

---

## 3. Trend Signal Analysis

**The dominant signal today is the standardization of "Agent Skills."** Repos like `obra/superpowers`, `google-labs-code/stitch-skills`, `mvanhorn/last30days-skill`, `Claude-BugHunter`, and `app-store-compliance` all ship as portable skill packs compatible with Claude Code, Codex, Cursor, Gemini CLI, and Antigravity. Skills are becoming the app-store unit of the agent era — small, composable, cross-runtime, and vertical. This is a direct response to the fragmentation of coding-agent runtimes over the past year: developers no longer want to bet on one vendor, so they write once and run everywhere.

**Second, token economics is the new performance frontier.** `caveman`, `headroom`, and `PageIndex` all attack the same problem — context is expensive and noisy. The shift from "bigger context windows" to "smarter context compression and vectorless reasoning" is notable; `LEANN`'s MLSys Best Paper (97% storage savings) and `PageIndex`'s reasoning-based retrieval suggest the research community is converging on efficiency-first RAG.

**Third, verticalization is in full swing.** Job search, stock analysis, video clipping, PPT generation, App Store compliance, CI/CD reliability — every one of today's top trending apps is a *vertical* agent, not a general framework. This mirrors the broader industry move from "build an agent" to "ship a product," and it maps to recent LLM releases (Kimi, GLM, MiniMax, DeepSeek, gpt-oss in `ollama`'s description) that have made capable base models cheap enough to wrap in domain logic.

---

## 4. Community Hot Spots

- **Cross-runtime Agent Skills** — [`obra/superpowers`](https://github.com/obra/superpowers) and [`google-labs-code/stitch-skills`](https://github.com/google-labs-code/stitch-skills). The "write once, run on any coding agent" pattern is the highest-leverage direction right now; skill authors who nail portability will capture outsized mindshare.

- **Token/Context Compression** — [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) and [`headroomlabs-ai/headroom`](https://github.com/headroomlabs-ai/headroom). As agent sessions grow long, compression tooling becomes mandatory; expect this to become a standard layer in every agent stack.

- **Vectorless / Efficient RAG** — [`VectifyAI/PageIndex`](https://github.com/VectifyAI/PageIndex) and [`StarTrail-org/LEANN`](https://github.com/StarTrail-org/LEANN). Reasoning-based retrieval and storage-efficient indexing challenge the vector-DB default — worth prototyping against your current RAG pipeline.

- **Persistent Agent Memory** — [`mem0ai/mem0`](https://github.com/mem0ai/mem0) and [`thedotmack/claude-mem`](https://github.com/thedotmack/claude-mem). Cross-session memory is consolidating into a shared primitive; `claude-mem`'s cross-agent compatibility makes it a strong integration candidate.

- **Vertical Skill Packs with Real Compliance/Legal Weight** — [`mjmirza/app-store-compliance`](https://github.com/mjmirza/app-store-compliance) and [`elementalsouls/Claude-BugHunter`](https://github.com/elementalsouls/Claude-BugHunter). Skills that encode regulated, high-stakes domain knowledge (EU AI Act deadlines, vulnerability classes) show where the durable value in agent skills will accrue.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*