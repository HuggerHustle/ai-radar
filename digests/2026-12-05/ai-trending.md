# AI Open Source Trends 2026-12-05

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-05 02:51 UTC

---

# AI Open Source Trends Report — 2026-12-05

---

## 1. Today's Highlights

Agent infrastructure dominates today's signal: the trending list and topic search both show intense activity around **coding-agent harnesses, plugin ecosystems, and agent-facing browser/DevTools integration** (Cursor plugins, Chrome DevTools MCP, openui generative UI). A second clear wave is **context/memory economics** — projects like headroom, caveman, and claude-mem are all explicitly selling "fewer tokens, same answers," suggesting token cost optimization has become a first-class engineering discipline. RAG is visibly mutating from vector-store-centric pipelines toward **graph- and reasoning-based retrieval** (graphify, PageIndex, LEANN's 97% storage savings claim). Meanwhile, vertical agent applications — finance/trading (TradingAgents, Vibe-Trading, daily_stock_analysis), career ops, and presentation generation — are proliferating fast, indicating agents are moving from demos to domain tooling.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | 0 (+158 today) | Official Chrome DevTools bridge exposed to coding agents via MCP. A first-party signal that browser tooling is being redesigned for agent consumption, not just humans. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+279 today) | Cursor's plugin specification and official plugins. Strong early-day momentum (+279) shows the coding-agent plugin ecosystem is formalizing around a de facto standard. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | 0 (+231 today) | An open standard for generative UI. Worth watching as the frontend counterpart to agent protocols — if it gains adoption, agent-generated interfaces get a shared contract. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 189,138 | Local model runner supporting a broad model catalog (Kimi, GLM, DeepSeek, Qwen, etc.). Remains the default on-ramp for local inference and a stable anchor for the ecosystem. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 124,923 | Skill + local proxy that shortens agent answers and tool output while keeping originals recoverable. Token-efficiency tooling with a large star base — a proxy for how costly context has become. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,510 | Compresses tool outputs, logs, and RAG chunks before they hit the LLM (60–95% fewer tokens on JSON). Ships as library, proxy, and MCP server — infrastructure-shaped, not a toy. |
| [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) | Rust | 60,117 | Fast search API with AI-powered hybrid search. Bridges classic search infra and AI retrieval for apps that don't want a full vector stack. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,388 | Modular LLM application framework for Rust. Notable as part of the broader Rust-in-AI-infra trend alongside Codewhale and vector DBs. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 268,382 | "The agent that grows with you" — a general-purpose agent framework from NousResearch. Massive star count makes it one of the most visible agent projects in the dataset. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 316,629 | Agent harness performance optimization: skills, instincts, memory, security for Claude Code, Codex, Cursor and more. The single largest star count here signals harness-layer tooling is where attention is concentrated. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,176 (+215 today) | Agentic finance research framework, trending today. Appears in both trending and topic lists — dual-signal momentum for agentic finance. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,763 | Open-source browser agent infrastructure. A mature standard for giving agents web access; pairs naturally with today's DevTools-MCP trend. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 117,216 | One CLI to read/search Twitter, Reddit, YouTube, GitHub, Bilibili and more with zero API fees. Addresses the agent data-access bottleneck directly. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,211 | Rust coding agent for terminal/web/desktop with multi-agent fleets, MCP, and OS sandboxing. Notable as a Rust entrant in the coding-agent race. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,137 | Frontend stack for agents and generative UI (React, Angular, mobile, Slack); makers of the AG-UI Protocol. The UI-side complement to openui and plugin standardization. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+28 today) | Autonomous hacking agent for red teams, trending today. A security-domain agent worth tracking as offensive-security agentization matures. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 216,896 | Web knowledge infrastructure for agents, plus a curated "Alexandria" library. Sits between infra and application — the web-access layer agents increasingly depend on. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 147,577 | One-click HD short-video generation from a topic via AI workflows. A durable indicator that consumer content automation remains a top star magnet. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 125,176 (+215 today) | See Agents table; counted here as a vertical finance application. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 86,519 | AI job-search agent: scans boards, scores jobs against your CV, tailors resume/cover letter, tracks applications. A concrete, locally-runnable agent workflow outside coding. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 82,417 | Generates native PowerPoint decks (shapes, transitions, charts, narration, custom templates). Demonstrates agents producing real binary office artifacts, not just text. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 75,995 | LLM-powered multi-market stock analysis with news, dashboards, and zero-cost scheduling. Another data point in the agentic-finance cluster. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,635 | Personal trading agent from HKUDS. Reinforces the finance-agent surge alongside TradingAgents and daily_stock_analysis. |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | Python | 0 (+297 today) | Today's top-gaining trending repo; an open worker/agent project from Andrew Ng. Highest single-day gain in the trending list — worth immediate inspection. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,630 | The model-definition framework for text, vision, audio, and multimodal models. Still the canonical reference implementation layer for new model releases. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,563 | Step-by-step PyTorch implementation of a ChatGPT-like LLM. Remains the most-cited educational path into LLM internals. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,835 | Build a tiny vLLM + Qwen inference system on Apple Silicon, aimed at systems engineers. Notable for on-device inference education, a growing niche. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,675 | LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation breadth makes it a useful neutral benchmark harness. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | Zero-stall MoE inference via lookahead prediction and async DMA prefetch for SSD I/O. A niche but technically sharp inference-optimization signal. |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | Python | 567 | Universal LLM gateway with OpenAI/Anthropic-compatible endpoints and multi-provider load balancing. Small but symptomatic of multi-model routing becoming standard. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 160,250 | User-friendly AI interface supporting Ollama and OpenAI-compatible APIs, tagged under RAG. The de facto self-hosted chat front end and a common RAG entry point. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 157,130 | Turns codebases, docs, SQL schemas, and PDFs into a queryable knowledge graph with deterministic AST parsing — no vector store. A strong signal for graph-based, explainable retrieval. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,391 | The agent engineering platform, still the widest-adopted RAG/agent toolkit. Continues to function as the ecosystem's default integration layer. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,770 | Persistent cross-session context for agents, compressing session history and re-injecting relevant memory. Works across Claude Code, Codex, Gemini, Copilot and more — memory portability is the hook. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,176 | Agent-native database that grew from a RAG engine into context infrastructure. Representative of RAG engines absorbing agent-memory duties. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,510 | (Also infra) Chunk compression before LLM ingestion. Counted here for its direct RAG-cost angle. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,067 | Drop-in memory layer for agents and apps, built for production. One of the clearest "memory as infrastructure" plays. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,853 | MLSys 2026 Best Paper implementation claiming 97% storage savings for private, on-device RAG. A research-to-repo pipeline worth watching for edge RAG. |

---

## 3. Trend Signal Analysis

The most explosive attention today is going to **agent harness and context-control tooling**, not to new models. ECC (316k stars), caveman, headroom, and claude-mem all attack the same problem from different angles: agents are expensive and forgetful, so the market is rewarding anything that shrinks context, persists memory, or squeezes more performance out of existing harnesses. This is a maturation signal — when the tooling layer around coding agents outshines the agents themselves, the ecosystem is optimizing cost and reliability rather than capability.

Second, **protocol and standard formation** is visibly underway: Cursor's plugin spec, openui's generative-UI standard, Chrome DevTools MCP, and CopilotKit's AG-UI Protocol are all attempts to define contracts between agents, tools, and interfaces. First-party entries (Chrome DevTools, Cursor) raise the odds one or two of these stick. Rust keeps appearing in serious infra (Codewhale, rig, multiple vector DBs), suggesting performance-sensitive AI infrastructure is diversifying away from Python.

Third, RAG is bifurcating: **vectorless/graph-based retrieval** (graphify, PageIndex, LEANN) challenges the default vector-store assumption, while a parallel cluster — firecrawl, Agent-Reach, browser-use — treats the live web as the knowledge base. Finally, **agentic finance** is today's most concentrated vertical, with TradingAgents trending and at least three finance projects in the top-40 of the topic search; combined with career-ops and ppt-master, vertical agents producing real artifacts (decks, applications, trade research) look like the next application wave.

---

## 4. Community Hot Spots

- **[andrewyng/openworker](https://github.com/andrewyng/openworker)** — Today's highest single-day gainer (+297) with a notable author; worth inspecting immediately for direction-setting signals on "open worker" agents.
- **[cursor/plugins](https://github.com/cursor/plugins) + [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — Two first-party standards efforts landing the same day; the plugin/MCP contract layer is where coding-agent differentiation is being decided.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) + [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — Vectorless, reasoning-based retrieval with explainable edges; a credible alternative architecture to vector stores for code and document knowledge.
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) / [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) / [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — The context-economics trio: compression, brevity proxies, and portable memory. High leverage for anyone running agents at scale.
- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** — The anchor of today's agentic-finance cluster; watch whether the vertical consolidates around one framework or fragments across TradingAgents, Vibe-Trading, and daily_stock_analysis.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*