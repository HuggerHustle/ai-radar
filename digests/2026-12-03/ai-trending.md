# AI Open Source Trends 2026-12-03

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-02 16:43 UTC

---

# AI Open Source Trends Report — 2026-12-03

## 1. Today's Highlights

Today's trending board is overwhelmingly dominated by **agent skills and harnesses** — Claude Code, Codex, and Cursor skill bundles (Claude-BugHunter, superpowers, diagram-design, last30days-skill, stitch-skills) collectively pulled thousands of stars, signaling that "skills as a distribution format" has become the dominant pattern in the agent ecosystem. A second strong signal is **token economy**: projects like caveman and headroom explicitly market 20–95% token reduction, showing cost/latency optimization is now a first-class concern. Meanwhile, **agent memory and context persistence** (claude-mem, mem0, OpenViking, cognee) continue to consolidate as the fastest-growing infrastructure niche. Notably, several "all-in-one" agent platforms (nanobot, CowAgent, QwenPaw) are converging on lightweight, self-hosted personal assistants.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+975) | An agentic skills framework and software development methodology that works across coding agents. It's today's second-highest trending repo, validating skills frameworks as reusable infrastructure rather than one-off scripts. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 0 (+578) | "Making ALL Software Agent-Native" via a CLI-Hub that exposes any tool to agents. Gained 578 stars today, reflecting demand for universal agent-to-tool bridges. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+232) | The official Cursor plugin specification and plugin collection. Its appearance signals Cursor formalizing an extensibility layer, directly competing with Claude Code's skill ecosystem. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 315,091 | The agent harness performance optimization system covering skills, instincts, memory, security, and research-first development. With 315K stars it's one of the largest agent-harness projects tracked today. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,863 | The go-to local model runner now supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen and Gemma. Remains the default on-ramp for self-hosted inference. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 124,410 | A skill + local proxy that shortens agent answers and tool output while keeping every original recoverable. Its 124K stars underscore token-efficiency as a headline selling point. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 0 (+157) | Intel's open-source toolkit for optimizing and deploying AI inference. Steady daily traction (+157) shows continued enterprise edge-inference demand. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,357 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents, 60–95% for JSON. A library, proxy, and MCP server in one. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 0 (+1,593) | A Claude Code skill bundle for bug hunting and red-team work: 85 skills, 16 slash commands, 681 disclosed-report patterns across 24 vulnerability classes. Today's #1 trending repo by new stars (+1,593), showing security verticals are the hottest skill niche. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,729 | "The agent that grows with you" — a flagship general-purpose agent framework from Nous Research. Its 267K stars make it one of the largest agent projects in the ecosystem. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 215,082 (+842) | Knowledge infrastructure connecting agents to the web and to its Alexandria library. Added 842 stars today, confirming web-access tooling remains core agent plumbing. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,570 | Open-source browser agent infrastructure. Still the reference implementation for letting agents drive real browsers. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,124 | An open-source AI job-search agent that scans boards, scores jobs against your CV, and tailors ATS-friendly resumes. A strong example of vertical, human-in-the-loop agent design. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,497 | A lightweight open-source personal agent. Reflects the trend toward small, self-hostable personal assistants over heavyweight platforms. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,213 | An open-source Rust coding agent for terminal, web, and desktop with multi-agent fleets, MCP, and OS sandboxing. Rust-based coding agents are an emerging competitive stack. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,094 | The frontend stack for agents and generative UI, and makers of the AG-UI Protocol. Key for teams shipping agent UX in React/Angular/mobile. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 0 (+793) | An open-source, local-first OpusClip alternative for AI video clipping with an MCP server and zero subscriptions. Gained 793 stars today as a privacy-first creator tool. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,253 | Generates HD short videos from a topic or keyword via an automated AI workflow. A perennial leader in generative video automation. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 124,404 | "Towards Agentic Finance Research" — a multi-agent trading research framework. Part of a visible cluster of finance-focused agents trending today. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 81,966 | Turns documents or topics into native PowerPoint decks with real shapes, animations, charts, and narration. High-star vertical agent for office productivity. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,504 | "Your Personal Trading Agent" — another entry in the surging finance-agent vertical. |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 38,411 | A personal AI assistant that's easy to install and deploy on your machine or cloud, with multi-chat-app support. Signals the "personal agent" app race heating up. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,178 | An open-source personal AI assistant and agent harness with multi-agent, multi-model, multi-channel support and one-line install. |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | TypeScript | 0 (+466) | A privacy-first, open-source knowledge base blending docs and whiteboards, now agent-aware. Reappears on trending (+466) as an AI-ready workspace. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,722 (+557) | Train your own 64M LLM from scratch in 2 hours. Appears on both trending (+557) and topic search, showing sustained appetite for from-scratch LLM education. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,529 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. Still the canonical foundation for inference and training. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,455 | Implement a ChatGPT-like LLM in PyTorch step by step. A durable educational anchor in the LLM-learning space. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,830 | Learn LLM inference systems on Apple Silicon by building a tiny vLLM + Qwen. Notable for targeting systems engineers and Apple hardware specifically. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,664 | An LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation remains a critical, fast-moving niche. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,358 | Build modular and scalable LLM applications in Rust. Part of the broader Rust-for-AI tooling wave. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching, optimized for SSD I/O. A novel systems-level inference optimization worth watching. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,061 | A user-friendly AI interface supporting Ollama, OpenAI API, and more. The de facto self-hosted chat front-end at 160K stars. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,185 | Turns any codebase, docs, SQL schemas, configs, and PDFs into a queryable knowledge graph with no vector store. Its "no vector store" deterministic approach is a notable RAG counter-trend. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,332 | Persistent context across sessions for every agent, capturing and compressing session activity into future context. Agent memory is arguably today's hottest RAG sub-niche. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,062 | An agent-native database and RAG engine that grew into context infrastructure. Represents the "RAG becomes context infra" evolution. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,938 | The drop-in memory layer for AI agents, built for production. A category-defining project for persistent agent memory. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,144 | A self-evolving context database unifying agent memory, knowledge RAG, and skills. ByteDance/Volcengine's entry signals big-cloud interest in unified context stores. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,870 | A document index for vectorless, reasoning-based RAG. Another data point that "vectorless RAG" is gaining mindshare. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,851 | An MLSys2026 Best Paper project delivering 97% storage savings for private on-device RAG. Strong academic-to-OSS momentum. |

---

## 3. Trend Signal Analysis

**Agent skills are the breakout format.** The single clearest signal today is the dominance of *skill bundles and harnesses*: Claude-BugHunter (+1,593), superpowers (+975), last30days-skill (+691), diagram-design (+807), stitch-skills (+399), and app-store-compliance (+395) all rank in today's top trending. These are not models or frameworks — they are packaged expertise distributed as installable skills for Claude Code, Codex, Cursor, and Gemini CLI. This marks the maturation of the agent ecosystem from "build an agent" to "equip an agent," and the highest-star repos are increasingly vertical (security, design, compliance, research).

**Token economy and context compression are the new optimization frontier.** caveman (124K stars) and headroom (81K stars) both explicitly advertise token reduction (20–95%), while claude-mem, mem0, OpenViking, and cognee compete on persistent memory. The community is converging on the insight that context — its size, cost, and persistence — is the real bottleneck, not raw model capability.

**Rust and Go are quietly gaining in agent/infra tooling.** Codewhale (Rust coding agent), rig (Rust LLM apps), qdrant/lancedb/paradedb (Rust), and ragflow (Go) show systems languages making inroads where performance and sandboxing matter.

**Vertical agents are proliferating fast**, especially in finance (TradingAgents, Vibe-Trading, daily_stock_analysis) and creative tooling (autoclip, MoneyPrinterTurbo, ppt-master). This aligns with a broader industry shift from general assistants toward domain-specific, human-in-the-loop agent products. The "vectorless RAG" thread (Graphify, PageIndex) also hints at pushback against default vector-store assumptions.

---

## 4. Community Hot Spots

- **Agent skill marketplaces** — [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [superpowers](https://github.com/obra/superpowers), [stitch-skills](https://github.com/google-labs-code/stitch-skills): the skill-distribution layer is forming in real time; early movers define conventions others will follow.
- **Agent memory & context persistence** — [claude-mem](https://github.com/thedotmack/claude-mem), [mem0](https://github.com/mem0ai/mem0), [OpenViking](https://github.com/volcengine/OpenViking): the most durable infrastructure bet today, spanning startups and big cloud.
- **Token/context compression** — [caveman](https://github.com/JuliusBrussee/caveman), [headroom](https://github.com/headroomlabs-ai/headroom): directly attacks agent cost and latency; likely to become a standard harness component.
- **Vectorless & graph-based RAG** — [graphify](https://github.com/Graphify-Labs/graphify), [PageIndex](https://github.com/VectifyAI/PageIndex): a credible counter-trend to vector-DB orthodoxy worth tracking for accuracy-sensitive use cases.
- **Finance & creator vertical agents** — [TradingAgents](https://github.com/TauricResearch/TradingAgents), [autoclip](https://github.com/zhouxiaoka/autoclip), [ppt-master](https://github.com/hugohe3/ppt-master): the clearest productization paths where agents meet real user demand.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*