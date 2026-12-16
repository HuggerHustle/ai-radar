# AI Open Source Trends 2026-12-16

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-16 09:28 UTC

---

# AI Open Source Trends Report — 2026-12-16

## 1. Today's Highlights

Today's GitHub trending chart is dominated by **agent harnesses and coding-agent infrastructure** rather than new frontier models: `heygen-com/hyperframes` (~+3,193 stars) leads with an open-source AI video editor that renders HTML to MP4 via Claude Code/Codex, while `BitterSecurity/Decepticon` (+1,685) pushes autonomous red-team hacking agents into the mainstream. The topic search reveals an equally strong **context/memory economy** forming around agents — `mksglu/context-mode`, `thedotmack/claude-mem`, `mem0ai/mem0`, and `headroomlabs-ai/headroom` all attack the same problem: keeping tool output and session state out of (or compressible within) the LLM context window. Vector database activity has visibly shifted from "pure ANN search" toward **agent memory and context databases** (`volcengine/OpenViking`, `topoteretes/cognee`, `VectifyAI/PageIndex`'s vectorless reasoning RAG). Meanwhile, financial-domain agents (`shiyu-coder/Kronos`, `TauricResearch/TradingAgents`, `HKUDS/Vibe-Trading`) are forming a distinct vertical, and Rust-based coding agents (`codewhale-hq/Codewhale`) plus multi-language SDK maturation (`langchain4j`, `0xPlaygrounds/rig`) signal the ecosystem is hardening beyond Python.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+588) | An agentic skills framework and software development methodology that works across coding agents. It hit the trending list today, reflecting the surge of interest in reusable "skills" packaging as a de-facto standard for agent capability distribution. |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | 0 (+968) | A free, local plugin that keeps tool output out of the coding agent's context window using sandboxing and SQLite FTS5 search, claiming 99% fewer bytes in context. It supports 10+ agents (Claude Code, Codex, Gemini CLI, Copilot CLI, etc.) with zero telemetry — a strong signal that context bloat is now a first-class infrastructure concern. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+953) | "Skills for Real Engineers," published directly from the author's `.agents` directory. Its rapid rise alongside `obra/superpowers` shows the community converging on shareable skill directories as the unit of agent tooling. |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+106) | Official OpenAI plugins repository. Modest daily traction but strategically notable as the vendor-blessed extension surface for the OpenAI agent stack. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,268 | An open-source Rust coding agent for terminal, web, and desktop with any-model support, multi-agent fleets, MCP & plugins, OS sandboxing, and session receipts. Its Rust implementation targets the performance and sandboxing complaints that plague Python/Node agent runtimes. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,296 | The frontend stack for agents and generative UI across React, Angular, Mobile, and Slack, and the maker of the AG-UI Protocol. It remains the default answer for teams that need an agent-facing UI layer rather than another backend framework. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,469 | A library for building modular, scalable LLM applications in Rust. It is part of the visible Rust-ification of the agent stack alongside Codewhale and Qdrant. |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 41,239 | A coding agent with the IDE wired in, built by Stencil Labs. It represents the "IDE-native agent" pattern competing with terminal-first harnesses like Claude Code and Codex. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 273,291 (+672) | "The agent that grows with you" — the top project by total stars in the entire dataset and trending again today. NousResearch's push into agent harnesses (alongside Hermes models) makes this one of the most-watched agent projects in open source. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+1,685) | An autonomous hacking agent for red teams. +1,685 stars in a single day makes it the second-highest new-star gainer on trending and a marker of how quickly offensive-security agents are maturing. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 121,041 | Gives AI agents "eyes to see the entire internet" — read and search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu via one CLI with zero API fees. It solves the platform-access problem that blocks most consumer-facing agents. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,360 | An open-source personal AI assistant and agent harness that plans tasks, runs tools and skills, and self-evolves with memory and knowledge. Its multi-agent, multi-model, multi-channel design plus one-line install targets the self-hosted personal assistant niche. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,786 | A lightweight open-source personal agent from HKUDS. It reflects the lab's rapid expansion across agent infrastructure, RAG, and finance verticals (see DeepTutor and Vibe-Trading). |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 323,687 | The agent harness performance optimization system covering skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor, and beyond. Its enormous total star count signals that harness optimization itself is now a major OSS category. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 88,850 | An open-source AI job search agent with a shared hiring map, 1–5 CV scoring, ATS-friendly resume/cover-letter tailoring, and interview prep — all run locally in Claude Code/Codex. It is one of the clearest examples of a vertical agent with a data moat (shared job postings). |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 85,002 | Turns documents or topics into native PowerPoint decks with real shapes, transitions, charts, audio narration, and custom .pptx template support. Document-to-deck generation remains one of the highest-demand agent use cases. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | 0 (+3,193) | HeyGen's open-source AI video editor: edit your own footage or create/remake any video with Claude Code, Codex, or the free Studio app — write HTML, render MP4. At +3,193 stars it is the single biggest gainer on today's trending list, and it validates the "HTML as render target" pattern for generative video. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,401 | An LLM-powered multi-market stock analysis system with multi-source market data, real-time news, a decision dashboard, automated notifications, and cost-free scheduled runs. It shows the finance vertical is now crowded and production-oriented rather than demo-grade. |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Python | 0 (+76) | "Kronos: A Foundation Model for the Language of Financial Markets." Though small in daily stars, it is notable as an explicitly domain-trained foundation model for financial time series rather than a wrapper around a general LLM. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,342 | Generates HD short videos from a topic or keyword using an automated AI workflow. Its sustained high star count confirms short-form video generation as a perennial top-of-funnel AI application. |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | TypeScript | 54,464 | An AI workspace for models, agents, and productivity. It competes in the increasingly dense "local AI desktop client" category alongside Open WebUI and AnythingLLM. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,715 | An open-source, privacy-first, self-hosted knowledge workspace "where humans and AI agents work together." Its framing — agents as co-workers inside a note graph — is an early example of agent-native PKM. |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 67,751 | Lifelong personalized tutoring as an open-source application. It represents the education vertical's move from chatbot wrappers to persistent learner models. |
| [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) (DeepSeek Harness) | Dart | 57,856 | Puts the DeepSeek Harness in your pocket: run locally on a phone and remotely control your computer. Mobile-first agent control is a relatively new pattern appearing in the data, and DeepSeek-specific tooling continues to build its own ecosystem. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,339 | The standard local model runner, now listing Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Its model roster is a compact snapshot of which open-weight families currently matter. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,894 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models for both inference and training. It remains the reference implementation layer for essentially the entire open-weight ecosystem. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,161 | "Train your own 64M LLM from scratch in 2 hours." Its massive star count shows sustained demand for from-scratch LLM education as a counterweight to API-only development. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,044 | Implements a ChatGPT-like LLM in PyTorch step by step. It remains the canonical educational path into LLM internals. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,697 | An LLM evaluation platform supporting OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek, and more across 100+ datasets covering knowledge, reasoning, coding, science, language, long-context, and safety. Evaluation breadth is becoming a differentiator as model rosters diversify. |
| [Vvkmnn/awesome-ai-eval](https://github.com/Vvkmnn/awesome-ai-eval) | — | 131 | A curated list assessing reliability, accuracy, and safety of LLMs, RAG pipelines, and AI agents. Agent evaluation specifically (not just model eval) is an emerging gap this list addresses. |
| [zi-yue-1129/DATAGEN](https://github.com/zi-yue-1129/DATAGEN) | Python | 1,822 | An AI-driven multi-agent research assistant automating hypothesis generation, data analysis, and report writing. It sits at the intersection of multi-agent systems and automated science. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 208 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching, optimized for SSD I/O with hybrid MLA + sliding-window attention. It is a rare systems-level inference optimization project on an otherwise application-heavy list. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 220,889 | Knowledge infrastructure that connects agents to the web plus "Alexandria," its library of everything else. Its position near the top of the topic list confirms web-to-context pipelines as core agent infrastructure. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,590 | An agent-native database — a RAG engine that grew into context infrastructure. The repositioning from "RAG engine" to "context infrastructure" mirrors the broader market shift. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,568 | The memory layer for AI agents — drop-in memory infrastructure with context that persists, built for production. Persistent memory is arguably the single hottest sub-problem in the agent stack right now. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,067 | Persistent context across sessions for every agent: captures session activity, compresses it with AI, and re-injects relevant context into future sessions. Its 123K stars and broad agent compatibility signal cross-agent memory as a vendor-neutral need. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,727 | A self-evolving context database for AI agents unifying agent memory, knowledge RAG, and skills. Volcengine's entry shows cloud vendors now competing directly in the agent-context layer. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,340 | A document index for vectorless, reasoning-based RAG. It is a notable counter-trend to embedding-heavy pipelines and worth watching as reasoning models get cheaper. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 161,531 | Turns any codebase plus docs, SQL schemas, configs, and PDFs into a queryable knowledge graph via a `/graphify` skill, with deterministic local AST parsing and no vector store. Its "no vector store" stance plus 161K stars make it one of the strongest signals that graph-based context is back. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,152 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents, 60–95% for JSON, with the same answers. It is a direct, quantifiable response to context-window economics. |

---

## 3. Trend Signal Analysis

The most explosive attention today is not on models but on the **agent context economy**: how to feed agents, how to remember what they did, and how to stop them drowning in their own tool output. Four separate projects in the top tier — `context-mode`, `headroom`, `claude-mem`, and `mem0` — attack this from compression, persistence, and retrieval angles, while `graphify` and `PageIndex` propose doing it without vectors at all. This is a maturation signal: the ecosystem has largely settled on agent harnesses (Claude Code, Codex, Gemini CLI, OpenCode, Hermes) and is now optimizing around them rather than replacing them.

New patterns appearing for the first time in this dataset include **HTML-to-video rendering as an agent output format** (hyperframes), **mobile-first agent control** (dsh-Go putting DeepSeek Harness on a phone), **offensive-security agents** (Decepticon's +1,685 day), and **Rust coding agents** (Codewhale) alongside Rust RAG infrastructure (Rig, Qdrant, LanceDB). Domain foundation models are also emerging explicitly, with Kronos targeting financial-market language rather than general text.

The stacks are diversifying too: Java (`langchain4j`), Rust, Go, Dart, and TypeScript all appear in agent-adjacent roles. This aligns with the post-"agent skills" moment — the industry conversation has moved from "which model" to "which harness, which memory, which context budget," and the OSS community is building the plumbing accordingly.

---

## 4. Community Hot Spots

- **Agent context compression & memory** — `mksglu/context-mode`, `headroomlabs-ai/headroom`, `thedotmack/claude-mem`, `mem0ai/mem0`: token economics is now a first-class engineering problem with measurable savings (60–99%), and cross-agent compatibility is the battleground.
- **Agent skills as a distribution format** — `obra/superpowers`, `mattpocock/skills`, `openai/plugins`: shareable skill directories are emerging as the package-manager layer for agents; expect standardization pressure and directory-style registries.
- **Graph/vectorless RAG** — `Graphify-Labs/graphify`, `VectifyAI/PageIndex`: reasoning-based and knowledge-graph retrieval are credible alternatives to embedding pipelines, especially for codebases and structured documents.
- **Financial agents and domain foundation models** — `TauricResearch/TradingAgents`, `HKUDS/Vibe-Trading`, `shiyu-coder/Kronos`, `ZhuLinsen/daily_stock_analysis`: finance is the most crowded vertical agent space in this snapshot, with both wrapper-level products and purpose-trained models.
- **Rust and multi-language agent infrastructure** — `codewhale-hq/Codewhale`, `0xPlaygrounds/rig`, `langchain4j/langchain4j`: performance, sandboxing, and enterprise JVM integration are pulling agent tooling beyond Python/TypeScript, a gap worth building into.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*