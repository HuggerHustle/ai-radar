# AI Open Source Trends 2026-12-13

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-13 09:04 UTC

---

# AI Open Source Trends Report — 2026-12-13

---

## 1. Today's Highlights

Today's GitHub AI ecosystem is dominated by **agent context management and cost optimization** — a clear signal that the community has moved past "can agents do it?" into "can agents do it cheaply and reliably?" Three of the top five fastest-rising repos (`context-mode`, `ponytail`, `caveman`) all attack the same problem: shrinking what reaches the LLM's context window. Simultaneously, **NousResearch/hermes-agent** appeared on both the trending list and the `ai-agent` topic board with a massive 271,300-star footprint, cementing the "personal agent that grows with you" framing as the new default pitch. A second cluster is forming around **agent skills as a distribution format** — Cloudflare's `security-audit-skill` (+1,416 today) and Graphify's `/graphify` skill show that "skills" are becoming the packaging unit of choice across Claude Code, Codex, Cursor, and Gemini CLI. Finally, **agent-native memory infrastructure** (mem0, cognee, OpenViking, claude-mem) is converging with vector databases into a single "context layer" category.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [weave-os/router](https://github.com/weave-os/router) | Go | 0 (+293) | A model router for agentic systems that dispatches each prompt to the optimal model in under 50ms. Claims 40–70% cost reduction from a single endpoint swap, making it a drop-in lever for teams burning budget on frontier models. |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | 0 (+1,274) | A free, local plugin that keeps tool output out of the coding agent's context window using a sandbox plus SQLite FTS5 search, claiming 99% fewer bytes in context. Works across Claude Code, Codex, Gemini CLI, Copilot CLI and 8+ other agents with zero telemetry. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | JavaScript | 211,011 (+1,109) | Makes your AI agent "think like the laziest senior dev in the room" by discouraging unnecessary code generation. Its 211K-star total and 1,109 daily gain show the anti-overengineering prompt philosophy has hit mainstream adoption. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,993 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% token savings for coding agents and 60–95% for JSON. Ships as a library, proxy, and MCP server, covering all three deployment patterns teams actually use. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 126,458 | A skill plus local proxy for coding agents that shortens answers and tool output while keeping every original recoverable. Its "why use many token when few token do trick" framing has made it a meme-driven but genuinely useful entry in the context-reduction wave. |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | JavaScript | 0 (+1,416) | A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings. Cloudflare's entry legitimizes "skill" as a vendor distribution channel and drew the day's second-highest trending gain. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 322,044 | An agent harness performance optimization system covering skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, and Cursor. At 322K stars it is the single largest repo in today's dataset by star count. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 271,300 (+342) | "The agent that grows with you" — NousResearch's flagship personal agent, appearing on both the trending list and the ai-agent topic board. Its 271K-star total makes it the anchor project of the entire agent category today. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 0 (+1,090) | An AI autonomous penetration testing system that is self-hosted, model-agnostic, and produces evidence-backed findings. Positioned as the AGPL-3.0 community continuation of Autumn-27/ARTEX, it signals agentic security tooling going independent. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 119,942 | Gives AI agents the ability to read and search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu through one CLI with zero API fees. Its 119K stars reflect intense demand for cheap, broad web access for agents. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 88,171 | An open-source AI job search agent that scans job boards, scores each posting 1–5 against your CV, tailors ATS-friendly resumes, and preps interviews. Runs locally in Codex/OpenCode or as a Claude Code plugin — a template for vertical agent products. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,328 | An open-source personal AI assistant and agent harness that plans tasks, runs tools and skills, and self-evolves with memory and knowledge. Its multi-agent, multi-model, multi-channel design and one-line install make it a strong self-hosted alternative. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,251 | An open-source Rust coding agent for terminal, web, and desktop supporting any model, multi-agent fleets, MCP, plugins, OS sandboxing, and session receipts. Rust adoption here mirrors the broader systems-language shift in agent tooling. |
| [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | TypeScript | 0 (+229) | The open, self-hostable alternative to closed AI bots, described as production-ready and pluggable into any agent, model, or tool. CopilotKit's move from frontend SDKs into full bot infrastructure is a notable stack expansion. |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | Python | 0 (+927) | Delivers AI agents that work inside chats, with workflow, agent, knowledge base orchestration, and a plugin system spanning Discord, Slack, Telegram, WeChat, Feishu, DingTalk, QQ, WhatsApp, and Matrix. Its breadth of messaging integrations is the standout feature. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 84,257 | Turns documents or topics into real native PowerPoint decks with native shapes, transitions, animations, data-backed charts, and audio narration from speaker notes. Generating true `.pptx` files rather than images is the differentiator. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,262 | An LLM-powered multi-market stock analysis system with multi-source market data, real-time news, a decision dashboard, and automated notifications. Supports zero-cost scheduled runs, which drives its appeal for retail quant users. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 40,010 | A personal trading agent from the HKUDS lab. It joins a visible finance-agent cluster alongside daily_stock_analysis, TradingAgents, and microsoft/qlib, suggesting agentic finance is consolidating as a category. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 126,208 | "Towards Agentic Finance Research" — a multi-agent trading research framework. Its 126K stars confirm that finance is the most crowded vertical for agent frameworks today. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 148,990 | Generates HD short videos from a topic or keyword using an automated AI workflow with LLM scripting. One of the highest-starred application repos in the dataset, reflecting sustained short-form video demand. |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | TypeScript | 0 (+607) | An open-source real-time global intelligence dashboard, REST API, and MCP server covering geopolitics, conflicts, shipping chokepoints, markets, and country risk. Its MCP-first design makes it directly consumable by agents. |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | TypeScript | 54,383 | An AI workspace for models, agents, and productivity. It competes directly with LibreChat and open-webui in the self-hosted chat client segment. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 76,753 | Trains a 64M-parameter LLM from scratch in two hours, making end-to-end pretraining accessible on consumer hardware. It remains the go-to entry point for developers who want to understand the full training loop. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,912 | Implements a ChatGPT-like LLM in PyTorch step by step. Its 109K stars make it the dominant educational resource in the LLM training space. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,775 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models for both inference and training. It remains the substrate nearly every other project in this report builds on. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,038 | Local model runner supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. The appearance of Inkling and Kimi in its model list is a useful signal of which open weights are gaining traction. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,434 | Builds modular and scalable LLM applications in Rust. At 9.4K stars it is small but represents the growing Rust-native LLM application layer alongside Codewhale and gpui. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,691 | An LLM evaluation platform covering OpenAI, Anthropic, Gemini, Qwen, GLM, and DeepSeek across 100+ datasets spanning knowledge, reasoning, coding, science, and safety. Evaluation infrastructure is quietly becoming critical as model counts explode. |
| [Picovoice/picollm](https://github.com/Picovoice/picollm) | Python | 320 | On-device LLM inference powered by X-bit quantization. Low stars but a notable direction — extreme quantization for edge deployment. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 122,739 | Provides persistent context across sessions for every agent by capturing session activity, compressing it with AI, and re-injecting relevant context. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, and OpenCode. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,486 | Describes itself as an "agent-native database" — a RAG engine that grew into context infrastructure. The repositioning from RAG engine to context infrastructure mirrors the whole category's evolution. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 160,374 | Turns any codebase — with docs, SQL schemas, configs, and PDFs — into a queryable knowledge graph via a `/graphify` skill for Claude Code, Cursor, Codex, and Gemini CLI. Its explicit "no vector store" stance and local deterministic AST parsing make it a notable counter-current to embedding-based RAG. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,423 | The memory layer for AI agents, offering drop-in memory infrastructure with persistent context built for production. It is the most widely adopted dedicated agent-memory SDK. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,597 | A self-evolving context database for AI agents that unifies agent memory, knowledge RAG, and skills. Volcengine's entry signals cloud vendors moving to own the agent context layer. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,977 | An open-source agent memory SDK providing persistent long-term memory for free. It competes directly with mem0 in the emerging memory-SDK segment. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,142 | A document index for "vectorless, reasoning-based RAG." Like graphify, it bets against pure vector similarity, part of a visible reasoning-based retrieval counter-trend. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,859 | A high-performance, cloud-native vector database built for scalable vector ANN search. It remains the reference open-source vector DB at scale. |

---

## 3. Trend Signal Analysis

**Context economics is the breakout category.** The single most explosive theme today is not new model capability but *token reduction*. `context-mode` (+1,274), `ponytail` (+1,109), `caveman` (126K stars), and `headroom` all attack the same bottleneck from different angles: sandboxing tool output, suppressing unnecessary code, compressing JSON, and shortening answers. This is a direct market response to agentic coding sessions where tool output, not user prompts, dominates the bill. Expect this to consolidate into a standard "context layer" that sits between agent harnesses and model APIs.

**"Skills" have become a distribution format.** Cloudflare's `security-audit-skill` (+1,416), Graphify's `/graphify`, and ponytail's skill packaging all ship as portable skills targeting Claude Code, Codex, Cursor, and Gemini CLI simultaneously. Vendors are now publishing skills the way they once published npm packages — this is a genuine new supply chain forming.

**A vectorless counter-current is emerging.** Graphify explicitly rejects vector stores in favor of deterministic AST parsing, and PageIndex pitches "vectorless, reasoning-based RAG." Combined with the memory-SDK boom (mem0, cognee, OpenViking), the retrieval layer is splitting into embedding-based and reasoning/graph-based camps.

**Rust is quietly winning the agent substrate.** Codewhale (Rust coding agent), weave-os/router (Go), and Zed's `gpui` (Rust GPU UI) show systems languages taking over performance-critical agent infrastructure.

**Finance is the most crowded vertical**, with daily_stock_analysis, Vibe-Trading, TradingAgents, and qlib all present — agentic finance may be the first vertical to fully saturate.

---

## 4. Community Hot Spots

- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** — Highest daily gain (+1,274) of any AI repo today. If context reduction is the year's defining problem, this is the current front-runner; worth evaluating for any team running coding agents at scale.
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — A major vendor entering the "agent skill" format with machine-readable, independently verified findings. Watch this as a template for how enterprises will ship agent capabilities.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 160K stars with an explicit anti-vector-store architecture. If reasoning-based codebase understanding works, it reshapes how RAG is built for code.
- **[mem0ai/mem0](https://github.com/mem0ai/mem0) + [topoteretes/cognee](https://github.com/topoteretes/cognee) + [volcengine/OpenViking](https://github.com/volcengine/OpenViking)** — The agent-memory SDK race is heating up fast, with a cloud vendor now competing against pure-play startups. Memory is becoming table stakes, not a feature.
- **[weave-os/router](https://github.com/weave-os/router)** — Sub-50ms model routing with claimed 40–70% cost cuts. As agent fleets multiply, routing layers become the highest-leverage cost control point in the stack.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*