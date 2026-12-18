# AI Open Source Trends 2026-12-18

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-18 00:24 UTC

---

# AI Open Source Trends Report — 2026-12-18

## 1. Today's Highlights

Today's trending data reveals an overwhelming surge of **agentic skills frameworks** — OpenAI's `plugins`, Google's `gemini-skills`, and community projects like `superpowers`, `skills`, and `claude-code-best-practice` all trended simultaneously, signaling that major vendors are racing to standardize how agents acquire and reuse capabilities. The AI Agent category dominates total star counts, with NousResearch's `hermes-agent` (273K stars) and `Agent-Reach` (121K stars) leading a crowded field of personal agents that browse, reason, and act autonomously. Vectorless and reasoning-based RAG is emerging as a counter-trend to traditional vector databases, exemplified by `PageIndex` and `LEANN`. Meanwhile, agent memory and context persistence (`claude-mem`, `cognee`, `mem0`, `OpenViking`) have crystallized into their own competitive sub-segment. Notably, token-efficiency tooling (`caveman`, `headroom`, `ponytail`) reflects growing community concern over inference cost as agents scale.

---

## 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+1,248) | OpenAI's official plugins repository, defining how external tools integrate with OpenAI's agent stack. Its 1,248 stars in a single day mark it as the day's breakout infra release. |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Python | 0 (+265) | Official skills library for the Gemini API, SDK, and model/agent interactions. Signals Google formalizing a skills abstraction parallel to OpenAI's plugins. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+571) | An agentic skills framework and software development methodology. Notably language-agnostic and already being adopted across multiple agent CLIs. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,532 | The de facto local LLM runner, now supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Remains the top on-ramp for self-hosted inference. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,976 | The canonical model-definition framework for text, vision, audio, and multimodal models. Still the foundational layer nearly every other project builds upon. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,920 | The agent engineering platform, now positioning itself as the orchestration backbone for the agent era. Continues to hold the most mindshare in LLM app development. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,315 | The frontend stack for agents and generative UI across React, Angular, mobile, and Slack, plus the AG-UI Protocol. Critical bridge between agent backends and user-facing surfaces. |

---

## 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 273,939 | "The agent that grows with you" — a self-improving personal agent. At 273K stars it is the single largest agent project in today's dataset. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 121,720 | Gives agents "eyes" to read and search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu via one CLI with zero API fees. Solves the perennial agent data-access problem. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 324,375 | Agent harness performance optimization covering skills, instincts, memory, security, and research-first development across Claude Code, Codex, Cursor, and more. The highest-starred project in the entire dataset. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 89,206 | Open-source AI job search agent that scores jobs against your CV, tailors resumes, and preps interviews. A strong example of vertical agents moving into mainstream workflows. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+1,419) | Autonomous hacking agent for red teams. Its 1,419 stars today — the highest single-day gain in the trending list — shows offensive-security agents are now a hot niche. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,394 | Open-source personal AI assistant and agent harness that plans tasks, runs tools, self-evolves with memory. Multi-agent, multi-model, multi-channel, one-line install. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,835 | A lightweight open-source personal agent from HKUDS. Represents the "small, personal, local-first" counter-current to heavyweight agent stacks. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,271 | Rust coding agent for terminal, web, and desktop with any model, multi-agent fleets, MCP, and OS sandboxing. Notable as one of the few Rust-native agent runtimes gaining traction. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+1,347) | Skills for real engineers drawn from the author's `.agents` directory. Its 1,347 stars today show practitioner-authored skill packs are becoming a distribution format. |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | 0 (+1,265) | Community playbook for going from vibe coding to agentic engineering with Claude Code. Captures the emerging discipline of "agentic engineering." |

---

## 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 221,417 | Knowledge infrastructure connecting agents to the web, plus the "Alexandria" content library. Now a default dependency in many agent stacks. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,585 | Generates HD short videos from a topic or keyword via an automated AI workflow. A durable example of consumer-facing generative media tooling. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 126,594 | Agentic finance research platform applying LLM agents to trading analysis. Rides the broader wave of domain-specific trading agents. |
| [commaai/openpilot](https://github.com/commaai/openpilot) | Python | 0 (+218) | Operating system for robotics that upgrades driver assistance on 300+ supported cars. Still the flagship open-source embodied-AI deployment. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,493 | LLM-powered multi-market stock analysis with real-time news and automated notifications, running at zero cost on a schedule. |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | C# | 0 (+386) | Open-source C#/.NET IDE with debugging, profiling, and tools designed for AI coding agents. Notable as one of the first IDEs explicitly architected around agent consumers. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 85,328 | Turns documents or topics into native PowerPoint decks with real shapes, transitions, charts, and narration. Demonstrates agents producing true native file formats rather than images. |

---

## 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,128 | Step-by-step PyTorch implementation of a ChatGPT-like LLM. Remains the definitive learning resource for LLM internals. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,102 | The dominant deep learning framework with strong GPU acceleration. Unchanged as the substrate for nearly all training work. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,337 | Train your own 64M LLM from scratch in two hours. Its popularity reflects enduring demand for cheap, reproducible training demos. |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 200,221 | The long-standing open-source ML framework. Still the most-starred ML project overall despite PyTorch's research dominance. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,485 | Builds modular and scalable LLM applications in Rust. Part of Rust's quiet encroachment on the LLM toolchain. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,699 | LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, and DeepSeek across 100+ datasets. Essential as model diversity explodes. |
| [thinkwee/AgentsMeetRL](https://github.com/thinkwee/AgentsMeetRL) | HTML | 1,919 | Curated list for agentic reinforcement learning. Signals RL as the next frontier for agent capability improvement. |

---

## 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,645 | Agent-native database that evolved from a RAG engine into context infrastructure. One of the most-starred retrieval systems in the ecosystem. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,251 | Persistent context across sessions for every agent, compressing session activity and reinjecting relevant context. Works across Claude Code, Codex, Gemini, Copilot, and more. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,121 | Open-source web crawler powering a hosted extraction and search API for AI agents, Apache-2.0 and self-hostable. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,232 | Compresses tool outputs, logs, files, and RAG chunks with 20–95% token reduction at equivalent answer quality. Directly addresses agent cost economics. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,645 | Drop-in memory infrastructure for AI agents and apps. The best-known dedicated agent-memory layer in production use. |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | JavaScript | 69,353 | Local-first agent experience you fully own. A leading self-hosted alternative to rented intelligence. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,376 | Document index for vectorless, reasoning-based RAG. Represents the emerging "no vector store" RAG school of thought. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,876 | MLSys2026 best-paper RAG achieving 97% storage savings while staying fast, accurate, and 100% private on-device. Strong signal for on-device retrieval. |

---

## 3. Trend Signal Analysis

The dominant signal today is **skills standardization**. OpenAI (`plugins`), Google (`gemini-skills`), and independent practitioners (`mattpocock/skills`, `obra/superpowers`, `claude-code-best-practice`) all trended in the same 24-hour window. This is not coincidence — it reflects vendor competition over how agents discover, compose, and reuse capabilities. Skills are becoming a packaging format, much as container images standardized deployment a decade ago.

Second, **agent harness optimization** is now a first-class category. `ECC` (324K stars) optimizes skills, memory, and security across Claude Code, Codex, Cursor, and Opencode; `caveman` compresses tokens; `headroom` compresses RAG chunks. As agent sessions grow longer, cost and context management have become the binding constraints.

Third, **agent memory** has consolidated into recognizable shape — `claude-mem`, `mem0`, `cognee`, and Alibaba's `OpenViking` compete on persistence, with some now unifying memory, RAG, and skills into single context infrastructures. Fourth, **vectorless RAG** (`PageIndex`, `LEANN`) challenges the assumption that retrieval requires embeddings, trading compute for storage and privacy.

Finally, **Rust is quietly appearing across the stack** — Codewhale, rig, LanceDB, Qdrant, meilisearch — suggesting performance-sensitive agent and retrieval components increasingly favor Rust over Python. No explicit new frontier-model release appears in this data, but the naming (Kimi, GLM, MiniMax, DeepSeek in Ollama) indicates the multi-model era is fully upon us.

---

## 4. Community Hot Spots

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — 324K stars and cross-tool compatibility make it the most consequential single project in today's dataset. Anyone running agents at scale should understand its skills/instincts/memory model.
- **Skills frameworks: [openai/plugins](https://github.com/openai/plugins) & [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** — Both giants shipped skills abstractions within a day of each other. Expect this to become the integration layer of 2027.
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — Highest single-day star gain (+1,419) despite zero base stars. Autonomous red-team agents are a rapidly opening, under-supplied niche.
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) & [mem0ai/mem0](https://github.com/mem0ai/mem0)** — Persistent agent memory is the clearest infrastructure gap. Cross-tool support (`claude-mem`) versus production maturity (`mem0`) defines the current competitive axis.
- **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) & [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — Vectorless and on-device RAG are worth watching as privacy regulation and edge deployment pressure grow.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*