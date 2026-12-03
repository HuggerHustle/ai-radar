# AI Open Source Trends 2026-12-04

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-03 20:57 UTC

---

# AI Open Source Trends Report — 2026-12-04

## 1. Today's Highlights

Today's trending data is overwhelmingly dominated by **agent skills and harness infrastructure** rather than model releases. The top three trending repos — Claude-BugHunter (+1,418), obra/superpowers (+906), and HKUDS/CLI-Anything (+588) — all target the "make coding agents more capable" layer. A second wave focuses on **context engineering**: Firecrawl, Claude-Mem, Headroom, and Graphify attack web access, session memory, token compression, and code-graph grounding respectively. Meanwhile, RAG infrastructure is visibly shifting away from brute-force vector search, with PageIndex (vectorless reasoning-based RAG) and LEANN (97% storage savings) signaling a "retrieval efficiency" correction. The agentic verticals — finance, career ops, video clipping, and even mobile DeepSeek harnesses — are proliferating fast.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,158 (+969) | Web-scraping and knowledge infrastructure that connects agents to the live web plus its "Alexandria" library. Double-listed on trending and topic search today, reinforcing its role as de-facto agent-retrieval plumbing. |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 0 (+1,418) | A Claude Code skill bundle with 85 skills, 16 slash commands, and 681 disclosed-report patterns for red-team work. Topped the trending list today, showing security tooling is a breakout agent-skill niche. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+906) | An agentic skills framework paired with a software-development methodology. Second-highest today gainer, evidence that "skill packs" are becoming a standalone product category. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 0 (+588) | Aims to make every piece of software agent-native via a CLI hub at clianything.cc. Notable for pushing the "CLI as agent interface" thesis. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+287) | Cursor's official plugin specification and first-party plugins. Signals the IDE is formalizing an extension ecosystem around agent behavior. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 0 (+128) | Intel's toolkit for optimizing and deploying AI inference across hardware. Steady appearance reflects durable demand for deployment-side tooling. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | 0 (+366) | Open-source agent for CI/CD reliability. Points to agentic automation reaching the platform-engineering layer. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | 0 (+399) | An App Store / Play rejection-prevention playbook plus an AI-coding-agent skill, tracking 117 deadlines including EU AI Act and COPPA. Interesting blend of regulatory compliance and agent skill packaging. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 315,842 | An agent-harness performance system covering skills, instincts, memory, and security across Claude Code, Codex, Cursor, and more. The single highest-starred repo in today's dataset, underscoring harness optimization as the hottest layer. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,347 | AI job-search agent that scans boards, scores jobs 1–5 against your CV, and tailors ATS-friendly resumes. Runs locally in Codex, OpenCode, or as a Claude Code plugin — a strong vertical-agent exemplar. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,194 | Converts documents or topics into native PowerPoint decks with real shapes, transitions, and audio narration. Notable for producing true .pptx output rather than HTML approximations. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,838 | LLM-driven multi-market stock analysis with real-time news, dashboards, and cost-free scheduled runs. Shows finance remains a thriving agent vertical. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,529 | A lightweight open-source personal agent. HKUDS appears in four repos today, marking it as one of the most prolific agent labs. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,205 | Personal AI assistant and agent harness with memory, self-evolution, multi-agent and multi-channel support. One-line install lowers the entry barrier considerably. |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 38,462 | Personal AI assistant deployable locally or on cloud, supporting multiple chat apps. Extends the Qwen/AgentScope ecosystem into consumer-facing assistants. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,121 | Frontend stack for agents and generative UI across React, Angular, Mobile, and Slack; makers of the AG-UI Protocol. The go-to layer for embedding agents in end-user interfaces. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,439 | Generates HD short videos from a topic or keyword via an automated AI workflow. Remains one of the highest-starred media-generation apps in the dataset. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 124,600 | Agentic finance research framework. Reflects the ongoing convergence of LLM agents and quantitative trading. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 0 (+702) | Open-source, local-first OpusClip alternative with an MCP server and zero subscriptions, auto-clipping long videos into shorts. Trending today on the strength of privacy-first, no-subscription positioning. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 0 (+687) | Agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, and 15+ other sources. A rare "social search" skill with strong single-day traction. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 0 (+761) | Editorial diagram design skill for Claude Code, Codex, Copilot, Cursor, and others, with 54 self-contained HTML+SVG diagram types. Notable as a design-quality play against "Mermaid slop." |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | Python | 65,400 | Lifelong personalized tutoring system. Education is emerging as another clear vertical for persistent-memory agents. |
| [acon96/home-llm](https://github.com/acon96/home-llm) | Python | 1,509 | Home Assistant integration plus a model for controlling smart homes via local LLM. Small but indicative of on-device agent control. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 0 (+512) | Trains a 64M LLM from scratch in two hours. Trending today for making from-scratch LLM training genuinely accessible. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,507 | Step-by-step PyTorch implementation of a ChatGPT-like LLM. A perennial reference now reinforced by minimind's momentum. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,010 | Local model runner supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma, and gpt-oss. Its model list is a useful barometer of which open weights matter right now. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | Teaches LLM inference-system internals on Apple Silicon by building a tiny vLLM plus Qwen. Fills a real gap for systems engineers. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,668 | LLM evaluation platform covering 100+ datasets across knowledge, reasoning, coding, and safety. Evaluation keeps gaining importance as model count grows. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,375 | Modular, scalable LLM application framework in Rust. Rust's presence here suggests growing appetite for performance-oriented LLM tooling. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,574 | Persistent cross-session context for agents, compressing session activity and reinjecting relevant memory. Works across Claude Code, Codex, Gemini, Copilot, OpenCode, and more. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,660 | Turns codebases, docs, SQL schemas, and PDFs into a queryable knowledge graph using deterministic AST parsing — no vector store. A direct challenge to embedding-first retrieval. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,113 | RAG engine that has evolved into "agent-native" context infrastructure. The framing shift from RAG engine to context database is itself a signal. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 88,448 | Apache-2.0 crawler powering a hosted scraping/extraction/search API for agents. Open-core scraping remains a high-demand category. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,454 | Compresses tool outputs, logs, files, and RAG chunks before they hit the LLM — 60–95% fewer tokens on JSON with equivalent answers. Token-cost optimization is now a first-class concern. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,011 | Drop-in memory infrastructure for AI agents and apps, built for production. Persistent memory is consolidating into dedicated infrastructure rather than ad-hoc solutions. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,881 | Vectorless, reasoning-based document index for RAG. Represents a genuine architectural alternative to embedding pipelines. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,855 | MLSys 2026 Best Paper implementation delivering 97% storage savings for fully private, on-device RAG. Academic validation plus practical packaging makes this one to watch. |

---

## 3. Trend Signal Analysis

**Agent skills are the breakout category.** The three biggest trending gainers today — Claude-BugHunter, superpowers, and last30days-skill — are all *skills* rather than frameworks or models. The pattern of bundling domain expertise (bug-hunting patterns, social search, diagram design, App Store compliance) into installable agent skills is becoming a recognizable product form, and several of today's skills explicitly target multiple harnesses simultaneously (Claude Code, Codex, Cursor, Gemini CLI, Copilot).

**Context engineering is replacing naive RAG.** Today's list shows memory (claude-mem, mem0, cognee), compression (headroom, caveman), and graph-based grounding (graphify) all trending together. Meanwhile PageIndex and LEANN explicitly market themselves as *vectorless* or storage-efficient alternatives. This suggests the community is responding to real cost and accuracy ceilings in embedding-based retrieval.

**CLI and local-first are the new interface bets.** HKUDS/CLI-Anything frames CLIs as the universal agent interface, while autoclip, career-ops, LEANN, and home-llm all emphasize local execution, privacy, and zero-subscription models. Combined with dsh-Go running DeepSeek on phones, there's a clear push toward agents that live on the user's device rather than in someone else's cloud.

**Multi-harness compatibility is table stakes.** Nearly every high-momentum skill or memory tool lists Claude Code, Codex, Cursor, Gemini CLI, and OpenCode as supported. Framework lock-in is being actively rejected at the tooling layer.

---

## 4. Community Hot Spots

- **Agent skills / skill bundles** — [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [superpowers](https://github.com/obra/superpowers), [stitch-skills](https://github.com/google-labs-code/stitch-skills), [last30days-skill](https://github.com/mvanhorn/last30days-skill). Fastest-moving niche; the format is still unstandardized, so early skill authors can capture outsized mindshare.

- **Token compression and cost control** — [headroom](https://github.com/headroomlabs-ai/headroom) and [caveman](https://github.com/JuliusBrussee/caveman) both target token reduction with measurable savings. Anyone running agents at scale should benchmark these before their next bill.

- **Vectorless / efficient RAG** — [PageIndex](https://github.com/VectifyAI/PageIndex), [LEANN](https://github.com/StarTrail-org/LEANN), and [Graphify](https://github.com/Graphify-Labs/graphify). A genuine architectural shift worth investigating if you're building retrieval systems and hitting cost or accuracy walls.

- **Persistent agent memory** — [claude-mem](https://github.com/thedotmack/claude-mem), [mem0](https://github.com/mem0ai/mem0), and [cognee](https://github.com/topoteretes/cognee). Memory is becoming a distinct infrastructure layer rather than a feature, with strong cross-harness portability as the differentiator.

- **Local-first vertical agents** — [autoclip](https://github.com/zhouxiaoka/autoclip), [career-ops](https://github.com/career-ops-hq/career-ops), and [home-llm](https://github.com/acon96/home-llm). The "privacy-first, no-subscription" positioning is resonating with users wary of recurring SaaS costs; expect more OpusClip-style incumbents to face OSS challengers.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*