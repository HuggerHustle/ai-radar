# AI Open Source Trends 2026-11-30

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-30 02:37 UTC

---

# AI Open Source Trends Report — 2026-11-30

---

## 1. Today's Highlights

Today's trending board is overwhelmingly dominated by **agent skills and harnesses** rather than base models — the community is clearly pivoting from "which model" to "what the agent can do." Claude Code's ecosystem is the epicenter: skill bundles like *Claude-BugHunter* (+1,221), *superpowers* (+826), and *diagram-design* (+530) show developers treating skills as first-class, distributable software artifacts. A parallel surge is visible in **context/memory infrastructure** — *claude-mem*, *headroom*, and *OpenViking* all attack the same pain point: agents that forget, bloat, and waste tokens. Meanwhile, **CLI-Anything** (+622) and *opensre* (+309) push the thesis that *all* software — not just APIs — should become agent-native. On the vertical side, finance and trading agents (*TradingAgents*, *Vibe-Trading*, *daily_stock_analysis*) are clustering into a distinct "agentic finance" niche.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,543 | The de-facto local LLM runtime, now listing Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen and Gemma. Its breadth of supported models makes it the default entry point for self-hosted inference. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 213,035 (+655) | Search/scrape infrastructure exposing 550+ data providers through one API for agents. Today's +655 stars confirm that "agent-ready web data" is now core plumbing, not a nice-to-have. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 0 (+622) | "Making ALL Software Agent-Native" — turns arbitrary CLIs into callable agent tools via CLI-Hub. A strong signal that tool-calling is being generalized beyond bespoke MCP servers. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 0 (+101) | Intel's open toolkit for optimizing and deploying AI inference across edge and server. Continued steady traction reflects enterprise demand for hardware-portable deployment. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | 0 (+309) | Open-source agent for CI/CD reliability — automated incident triage and pipeline diagnosis. Positions agents squarely inside DevOps workflows rather than chat windows. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 150,158 | Still the reference "agent engineering platform." Its longevity shows the framework layer has consolidated even as the agent UX layer churns. |
| [alibaba/zvec](https://github.com/alibaba/zvec) | C++ | 16,305 | Lightweight, in-process vector database. Notable as a big-vendor entrant into embedded retrieval, competing directly with LanceDB. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | 0 (+1,221) | A Claude Code skill bundle for bug hunting and red-teaming: 85 skills, 16 slash commands, 681 disclosed-report patterns. Today's #1 gainer — security automation is the breakout agent vertical. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+826) | Agentic skills framework plus a software-development methodology. Its rapid rise suggests developers want opinionated *process*, not just raw agent capability. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,360 | Open-source browser agent infrastructure. Remains the canonical way to give agents hands on the web. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,028 | "The agent that grows with you" — the highest-starred repo in today's dataset. Nous Research's move into agent harnesses signals model labs moving up the stack. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,638 | Drop-in memory layer for agents, built for production. Memory is now treated as infrastructure, not a feature. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,220 | Rust coding agent for terminal/web/desktop with multi-agent fleets, MCP, and OS sandboxing. Rust + sandboxing signals growing emphasis on safe agent execution. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,054 | Frontend stack for agents and generative UI; makers of the AG-UI Protocol. Represents the emerging "agent frontend" layer. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 0 (+332) | Library of Agent Skills for the Stitch MCP server, following the open Agent Skills standard. Google Labs backing an open skills standard is a meaningful ecosystem play. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 0 (+557) | Open-source, local-first OpusClip alternative: turns long podcasts/courses into shorts with subtitles, covers, and captions. Zero-subscription positioning is driving fast adoption. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 124,141 | "Towards Agentic Finance Research" — multi-agent trading research framework. Anchors the fast-growing agentic-finance cluster. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 39,321 | Personal trading agent from the prolific HKUDS lab. Shows finance is becoming the most crowded agent application domain. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 85,554 | AI job-search agent that scans boards, scores jobs 1–5 against your CV, and tailors resumes. A clean example of vertical, high-utility agent apps. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 81,229 | Generates native PowerPoint decks (real shapes, transitions, charts, narration) from documents. Native-format output — not markdown slop — is the differentiator. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 146,594 | One-click HD short-video generation from a topic or keyword. A long-running favorite showing sustained appetite for automated content pipelines. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 0 (+530) | Editorial-grade diagram design skill for Claude Code, Codex, Copilot, Cursor and others; 52 diagram types, self-contained SVG. Its "no Mermaid slop" pitch resonated strongly today. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 0 (+552) | Agent skill that researches any topic across Reddit, X, YouTube, HN, and Polymarket, then synthesizes a grounded summary. Multi-source grounding as a packaged skill. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 73,048 (+353) | Train your own 64M LLM from scratch in ~2 hours. Its dual appearance on trending and topic search shows enduring demand for accessible from-scratch education. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,392 | The model-definition framework for text, vision, audio, and multimodal models. Remains the substrate nearly everything else builds on. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,755 | Tensors and dynamic neural networks with strong GPU acceleration. Unchanged in role, but still the training default. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,302 | Step-by-step PyTorch implementation of a ChatGPT-like LLM. Pairs with minimind as the two canonical "build it yourself" resources. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,821 | Build a tiny vLLM + Qwen inference system on Apple Silicon, aimed at systems engineers. Notable for treating *inference systems* as a learning target, not just models. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,313 | Modular, scalable LLM application framework in Rust. Part of the broader Rust-in-AI tooling wave. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,654 | LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation is increasingly a first-class engineering concern. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 120,673 | Persistent cross-session context for agents — captures sessions, compresses with AI, reinjects relevant context. Works across Claude Code, Codex, Gemini, Copilot and more. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 94,911 | An "agent-native database" that grew from a RAG engine into context infrastructure. Reflects RAG's evolution from pipeline to platform. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,159 | Compresses tool outputs, logs, files and RAG chunks before they hit the LLM — 20% fewer tokens for coding agents, 60–95% for JSON. Token economics as a product category. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 155,044 | Turns codebases, docs, SQL schemas, configs and PDFs into a queryable knowledge graph — no vector store, deterministic AST parsing. A direct challenge to embedding-first retrieval. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,023 | Self-evolving context database unifying agent memory, knowledge RAG and skills. ByteDance's entry into agent context infrastructure. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,844 | "Vectorless, reasoning-based RAG" document index. Another data point that the industry is questioning pure vector similarity. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,638 | The memory layer for AI agents — persistent, production-oriented context. (Also listed under Agents; memory sits at the RAG/agent boundary.) |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | Rust | 12,001 | Developer-friendly embedded retrieval library for multimodal AI. Competes with Alibaba's zvec in the embedded vector store space. |

---

## 3. Trend Signal Analysis

The dominant signal today is the **industrialization of agent skills**. Three of the top five trending repos (*Claude-BugHunter*, *superpowers*, *diagram-design*, plus *stitch-skills* and *last30days-skill*) are packaged skill bundles, and Google Labs publishing skills against an open standard suggests this is consolidating into a distribution format — not a Claude-only quirk. The second signal is **context economics**: *headroom*, *claude-mem*, and *OpenViking* all monetize or optimize the same scarce resource (tokens and session memory), while *Graphify* and *PageIndex* explicitly reject vector-store-first RAG in favor of graphs and reasoning. Third, **Rust and sandboxing** appear repeatedly (*Codewhale*, *rig*, *lancedb*, *qdrant*, *meilisearch*) — performance and safety are becoming table stakes for agent runtimes. Finally, the **vertical clustering in finance** (*TradingAgents*, *Vibe-Trading*, *daily_stock_analysis*, *OpenBB*, *Finance-LLMs*) is the clearest sign yet that agent frameworks have matured enough for domain-specific products. Notably, no frontier base-model release dominates today's board — the action has moved to what sits on top of models.

---

## 4. Community Hot Spots

- **Agent Skills as a distribution format** — [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [obra/superpowers](https://github.com/obra/superpowers), [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills): skills are becoming shippable, versioned products; the open standard from Google Labs is worth tracking for cross-agent compatibility.
- **Context compression & memory** — [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom), [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem), [volcengine/OpenViking](https://github.com/volcengine/OpenViking): token cost and cross-session recall are the two most acute agent pain points; expect rapid iteration and consolidation here.
- **Non-vector retrieval** — [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex): both attack embedding-first RAG's weaknesses (opacity, drift, cost). A genuine architectural debate worth following.
- **Agent-native CLIs & DevOps** — [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything), [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre): the thesis that every CLI becomes an agent tool is gaining traction fast; CI/CD is the first serious production beachhead.
- **Agentic finance** — [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents), [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading), [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis): the most crowded vertical application area today; useful as a case study in how quickly a domain gets saturated once frameworks stabilize.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*