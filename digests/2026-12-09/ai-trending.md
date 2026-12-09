# AI Open Source Trends 2026-12-09

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-09 05:32 UTC

---

# AI Open Source Trends Report — 2026-12-09

## 1. Today's Highlights

Today's GitHub AI landscape is dominated by **agent harnesses, local inference engines, and the "context infrastructure" race**. The single biggest spike belongs to `RinDig/icm-architect` (+1,709 today), an agent-skill that treats folder structures as agent architecture — signaling that "skill packaging" has become a first-class distribution format. On the inference side, `magnitudedev/magnitude` (+1,409) and `jesdga95/basalt` (+618) both target running large models on everyday consumer hardware, reinforcing the "local-first AI" wave. Meanwhile, `thesysdev/openui` (+1,187) pushing a generative-UI open standard suggests the frontend layer for agents is consolidating. A notable new entrant is `BitterSecurity/Decepticon` (+714), an autonomous red-team hacking agent, showing offensive security is becoming a mainstream agent use case. Memory and RAG infrastructure (mem0, claude-mem, cognee, OpenViking) continue to accumulate enormous star counts, confirming that "persistent context" is the battleground of 2026.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Rust | 0 (+1,409) | Open source inference engine that spreads models across GPU, RAM, and SSD so they run on everyday Macs and PCs. Its 1,400+ star day makes it the standout local-inference launch, targeting Apple Silicon, NVIDIA, AMD, Intel, and CPU-only machines. |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | C++ | 0 (+618) | A local inference engine optimized specifically for NVIDIA Blackwell. The 600+ star spike suggests strong demand for hardware-tuned inference as Blackwell GPUs reach developers. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | 0 (+398) | Chrome DevTools exposed as an MCP server for coding agents. Official first-party tooling from the Chrome team validates MCP as the standard agent-tool interface. |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | 0 (+465) | Local UI to run and train LLMs and diffusion models, supporting GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, and FLUX. Remains the go-to for accessible fine-tuning across the newest model releases. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,670 | The default local model runner, now supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Its broad model roster reflects how fast the open-weight frontier is expanding. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,414 | Build modular and scalable LLM applications in Rust. A key signal that Rust is becoming a serious language for production LLM tooling. |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | JavaScript | 0 (+575) | Turns any website into a CLI and automates logged-in Chrome for AI agents (Claude Code, Cursor, MCP) with 170+ built-in adapters. Bridges the browser-automation and agent-tooling worlds with strong daily momentum. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 269,421 | "The agent that grows with you" — an agent framework from Nous Research. Its enormous star count reflects Nous Research's central position in the open agent ecosystem. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 319,675 | Agent harness performance optimization system covering skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, and Cursor. The highest-starred agent-harness project in the dataset. |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | TypeScript | 0 (+129) | The "original agent harness" for deploying multi-player swarms, coordinating autonomous workflows, and building conversational AI with adaptive memory and vector RAG. A strong example of the swarm/multi-agent trend. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+714) | Autonomous hacking agent for red-team operations. Its 700+ star debut shows offensive-security agents are moving from research to tooling. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,206 | The frontend stack for agents and generative UI across React, Angular, Mobile, and Slack; makers of the AG-UI Protocol. Central to the emerging agent-frontend standard layer. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 123,082 | Stealth browser infrastructure for AI agents, claiming 90.5% success through bot walls on Stealth Bench V2. Remains the leading browser-agent substrate. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,229 | Open-source Rust coding agent for terminal, web, and desktop with any model, multi-agent fleets, MCP, plugins, and OS sandboxing. Represents the Rust-coding-agent wave. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,643 | A lightweight open-source personal agent from HKUDS. Part of a broader push toward small, personal, always-on agents. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | 0 (+1,187) | The open standard for Generative UI. Its 1,100+ star day signals that generative-UI standardization is becoming urgent as agent frontends proliferate. |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Python | 0 (+1,709) | Agent skill that designs any process, idea, or problem into an ICM workspace, or restructures an existing folder into one. Today's top gainer, it embodies the "folder structure as agent architecture" concept. |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | Python | 82,535 (+219) | "Learn it. Build it. Ship it" — a hands-on AI engineering curriculum. Appears in both trending and ML topics, underscoring huge demand for practical AI education. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 148,455 | Generates HD short videos from a topic or keyword via automated AI workflow. A durable example of consumer-facing generative media. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 83,374 | Turns documents or topics into native PowerPoint decks with real shapes, transitions, charts, and audio narration. Vertical document-generation agents keep finding large audiences. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 76,937 | LLM-powered multi-market stock analysis with real-time news, decision dashboard, and cost-free scheduled runs. Finance remains the most crowded vertical for LLM agents. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,859 | A personal trading agent from HKUDS. Reinforces the trading-agent cluster alongside TradingAgents and Qlib. |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | Python | 0 (+247) | A new agentic project from Andrew Ng's ecosystem. Its 247-star day and the Ng brand make it one to watch in the "AI coworker" space. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,777 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. Remains the canonical reference for both inference and training. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,737 | Implement a ChatGPT-like LLM in PyTorch step by step. The definitive educational resource for understanding LLM internals. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,841 | Learn LLM inference-system engineering on Apple Silicon by building a tiny vLLM + Qwen. A new, fast-rising systems-education project. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,686 | LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, and DeepSeek across 100+ datasets. Evaluation is increasingly critical as model diversity explodes. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching, optimized for SSD I/O with hybrid MLA + sliding-window attention. A notable systems-level MoE optimization. |
| [Picovoice/picollm](https://github.com/Picovoice/picollm) | Python | 320 | On-device LLM inference powered by X-bit quantization. Part of the edge/on-device inference trend. |
| [LancerLab/croqtile](https://github.com/LancerLab/croqtile) | C++ | 67 | A next-gen AI-native kernel-programming DSL for maximizing productivity. Early but signals growing interest in AI-specific kernel DSLs. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,583 | User-friendly AI interface supporting Ollama and OpenAI APIs. The most-starred RAG-adjacent frontend, now a de facto standard self-hosted UI. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 158,740 | Turns any codebase, docs, SQL schemas, configs, and PDFs into a queryable knowledge graph with local AST parsing and no vector store. Its "vectorless" approach is a notable architectural counter-trend. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,244 | The memory layer for AI agents — drop-in persistent context for production. Memory is arguably the hottest RAG-adjacent subcategory right now. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 122,276 | Persistent context across sessions for every agent, compressing session activity and re-injecting relevant context. Works across Claude Code, Codex, Gemini, Copilot, and more. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,342 | An agent-native database that grew from a RAG engine into context infrastructure. Its reframing reflects RAG's evolution into broader context infrastructure. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,900 | Open-source AI memory platform giving agents persistent long-term memory with small models. Another strong memory-layer entrant. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,400 | Self-evolving context database unifying agent memory, knowledge RAG, and skills. A major cloud vendor betting on unified context infrastructure. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,938 | Document index for vectorless, reasoning-based RAG. Reinforces the emerging "reasoning over vectors" retrieval direction. |

---

## 3. Trend Signal Analysis

The clearest signal today is the **maturation of the agent harness as a product category**. Projects like ECC (319K stars), Hermes Agent (269K), and ruflo are no longer just frameworks — they are optimization and orchestration layers competing on memory, security, and skill ecosystems. The explosive debut of `icm-architect` (+1,709) shows that even *how you structure a folder* is now framed as agent architecture, meaning "skill packaging" is becoming a distribution format analogous to npm packages.

A second signal is the **local-inference surge**. Magnitude (+1,409), basalt (+618), unsloth (+465), and OpenCLI (+575) all point to developers demanding models that run on their own hardware, across heterogeneous accelerators (Blackwell, Apple Silicon, CPU). This aligns with recent open-weight releases (Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, gpt-oss) that make local deployment increasingly viable.

A third, newer signal is **vectorless / reasoning-based retrieval**. Graphify (158K), PageIndex, and ragflow's rebranding as "context infrastructure" suggest the community is questioning pure vector search in favor of knowledge graphs and reasoning-based retrieval. Finally, **offensive-security agents** (Decepticon, +714) mark red-teaming as a mainstream agent vertical, and **generative UI** (openui +1,187, CopilotKit/AG-UI) shows the frontend standard war for agents has begun.

---

## 4. Community Hot Spots

- **Agent memory & context infrastructure** — [mem0](https://github.com/mem0ai/mem0), [claude-mem](https://github.com/thedotmack/claude-mem), [cognee](https://github.com/topoteretes/cognee), [OpenViking](https://github.com/volcengine/OpenViking): persistent context is the defining competitive moat for agents; expect consolidation here.
- **Local inference engines for heterogeneous hardware** — [magnitude](https://github.com/magnitudedev/magnitude), [basalt](https://github.com/jesdga95/basalt), [unsloth](https://github.com/unslothai/unsloth): the "run it on my own machine" demand is accelerating faster than cloud tooling.
- **Agent skill packaging & harnesses** — [icm-architect](https://github.com/RinDig/icm-architect), [ECC](https://github.com/affaan-m/ECC), [ruflo](https://github.com/ruvnet/ruflo): watch for a de facto skill/package standard to emerge.
- **Generative UI standards** — [openui](https://github.com/thesysdev/openui), [CopilotKit](https://github.com/CopilotKit/CopilotKit): the agent-frontend layer is standardizing; early adopters may gain leverage.
- **Vectorless / reasoning-based RAG** — [Graphify](https://github.com/Graphify-Labs/graphify), [PageIndex](https://github.com/VectifyAI/PageIndex): a credible architectural challenger to pure vector search worth prototyping against.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*