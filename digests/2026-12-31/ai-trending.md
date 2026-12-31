# AI Open Source Trends 2026-12-31

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-31 01:37 UTC

---

# AI Open Source Trends Report — 2026-12-31

---

## 1. Today's Highlights

Today's GitHub trending list is overwhelmingly dominated by the **agent skills / agent harness ecosystem**: six of sixteen trending repos are skill packs, plugin specs, or harnesses for coding agents (Cursor, Claude Code, Codex), led by `cursor/plugins` (+2,574) and `agent-sprite-forge` (+2,326). A second clear wave is **agent-adjacent tooling** — design vocabulary for agents (`impeccable`, +1,065), autonomous red-team hacking (`Decepticon`, +2,052), and anti-detect runtimes for agents (`Moltskin-Browser`, +520). Meanwhile, the topic search reveals a massive permanent base: `NousResearch/hermes-agent` has surged to 278k stars, and `affaan-m/ECC` — an "agent harness performance optimization system" — sits at 332k stars, signaling that harness-level optimization is now a first-class category. Notably, several top RAG repos are converging on **context/token compression and memory layers** (`headroom`, `Moltskin`-style runtimes, `claude-mem`, `caveman`) rather than pure vector search. The only non-agent AI trending repos are a TTS model (`OpenBMB/VoxCPM`, +495) and document parsing (`opendatalab/MinerU`, +403).

**Filtered out as non-AI:** `physicsdolphin/nv-uefi-unlocker` (GPU firmware unlocking), `Developer-Y/cs-video-courses` (general CS courses), `togg53192-cmd/jailbreaks` (LLM jailbreak list — excluded as policy/abuse-adjacent, though noted).

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+2,574) | Cursor's official plugin specification and plugins. It is today's #1 trending repo by new stars, marking the moment the plugin/skill format becomes a de facto standard for the Cursor ecosystem. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Rust | 0 (+1,065) | A design vocabulary layer for coding agents — steer outputs with "polish"/"bolder", review with "critique"/"audit", and catch AI slop pre-ship. Its Rust implementation and 1k+ daily stars show quality-control tooling for agent output is a fast-growing niche. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 332,277 | An agent harness performance optimization system spanning skills, instincts, memory, security, and research-first development across Claude Code, Codex, Cursor, and more. At 332k stars it is the largest repo in today's dataset, confirming harness optimization as a major category. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,985 | Local model runner supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and more. Its presence in the LLM topic with near-200k stars anchors the local-inference layer of the stack. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,537 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models, for inference and training. Remains the reference implementation layer for the entire open-model ecosystem. |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 200,460 | Open source machine learning framework for everyone. Still the largest ML framework by stars, though its topic-search presence reflects legacy gravity rather than daily momentum. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,588 | Tensors and dynamic neural networks with strong GPU acceleration. The default training/inference substrate underpinning nearly every agent and LLM project in this report. |
| [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | Python | 0 (+520) | Open-source anti-detect fingerprint browser on patched Chromium with isolated profiles, proxies, and local runtime for AI agents (Claude, GPT/Codex, Antigravity, MCP). Its 520 daily stars highlight demand for agent-accessible browser runtimes with profile isolation. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 278,243 (+776) | "The agent that grows with you" — now the second-largest AI repo in the dataset and trending again today with +776 stars. Its scale signals that personal, self-improving agents are the dominant consumer-facing agent archetype. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+2,052) | Autonomous hacking agent for red teams. With 2,052 new stars today it is the #2 trending repo overall, showing offensive-security agents are the fastest-exploding vertical agent application. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | 0 (+2,326) | Agent skills that turn requests into 2D game art — characters, moves, maps, and playable browser games. The +2,326 daily surge demonstrates how skill packs for creative asset generation can go viral within a day. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+1,689) | "Skills for Real Engineers," published straight from the author's `.agents` directory. Its 1,689 daily stars show influential individual developers are now shipping agent skill collections as standalone repos. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+541) | An agentic skills framework and software development methodology. It represents the emerging "agent methodology as repo" pattern — process, not just prompts. |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 47,041 | Framework for building resilient agents as graphs. Remains the production-grade orchestration layer in the LangChain ecosystem. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,475 | The frontend stack for agents and generative UI across React, Angular, Mobile, and Slack; makers of the AG-UI Protocol. It is the leading interface layer connecting agents to user-facing products. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 91,797 | AI job search agent that scores postings 1–5 against your CV, tailors ATS-friendly resumes, and tracks applications locally in Claude Code and Codex. A strong example of a vertical agent workflow with 91k stars. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 162,543 | User-friendly AI interface supporting Ollama, OpenAI API, and more. The most-starred self-hosted chat UI, serving as the default front end for local and API models. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 164,001 | Build agentic workflows and RAG pipelines with rich model and tool support on one collaborative workspace. The leading open-source platform for moving agent prototypes to production. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 151,519 | Generates HD short videos from a topic or keyword using an automated LLM workflow. A persistent top-100 app showing content-generation agents retain strong consumer pull. |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Python | 188,833 | Gives you a team of AI experts for research, content, sales, and operations, managed or self-hosted. The original autonomous-agent project remains a top-200 repo years after launch. |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | TypeScript | 48,776 | Self-hosted AI platform unifying OpenAI, Claude, Gemini, DeepSeek, and local models with agents, subagents, MCP, skills, artifacts, code interpreter, and multimodal chat. Its feature breadth makes it a strong open alternative to hosted AI workspaces. |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | JavaScript | 69,811 | Local-first, owned agent experience with document chat and workspace management. A flagship "own your intelligence" application in the privacy-first segment. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,475 | Frontend stack for agents and generative UI, including the AG-UI Protocol. Critical infrastructure for teams shipping agent UX in real products. |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 125,732 | The open-source app everyone uses to manage agents at work. Its 125k stars make it the leading "agent management" application, reflecting enterprise demand for agent oversight. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | Python | 0 (+495) | VoxCPM2: tokenizer-free TTS for multilingual speech generation, creative voice design, and true-to-life cloning. The only new model release trending today, pointing to tokenizer-free audio as a fresh research direction. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,800 | Step-by-step PyTorch implementation of a ChatGPT-like LLM. The most-starred educational LLM repo, showing sustained demand for from-scratch learning. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,734 | LLM evaluation platform covering OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek and 100+ datasets across knowledge, reasoning, coding, science, long-context, and safety. Evaluation is becoming the bottleneck layer for model adoption. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,579 | Build modular and scalable LLM applications in Rust. Rust's appearance in the LLM-model topic signals performance-oriented LLM tooling expanding beyond Python. |
| [Picovoice/picollm](https://github.com/Picovoice/picollm) | Python | 320 | On-device LLM inference powered by X-Bit quantization. Small but notable as edge/on-device inference pushes into the long tail. |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | Python | 569 | Universal LLM gateway with OpenAI/Anthropic-compatible endpoints, multi-provider translation, and intelligent load balancing. A sign of multi-model routing becoming standard infrastructure. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 441 | Reliable, minimal, scalable library for pretraining foundation and world models. Early-stage but relevant as world-model pretraining tooling matures. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 167,195 | Turns any codebase, docs, SQL schemas, configs, and PDFs into a queryable knowledge graph via deterministic AST parsing with explained edges — no vector store. At 167k stars it is the flagship of the "vectorless, graph-based" RAG movement. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 226,436 (+515) | Knowledge infrastructure connecting agents to the web, plus Alexandria, its library of everything else. With 226k total stars and +515 today, it is the dominant agent web-access layer. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 97,233 (+635) | Agent-native database that grew from a RAG engine into context infrastructure. Its +635 daily stars and repositioning as "context infrastructure" reflect RAG's evolution into agent memory. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 124,686 | Persistent context across sessions for every agent — captures session activity, compresses it with AI, and re-injects relevant context. Works with Claude Code, Codex, Gemini, Hermes, Copilot and more; a breakout memory-layer project. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,827 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents and 60–95% fewer for JSON. Token-efficiency middleware is becoming a distinct RAG subcategory. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 71,189 | Drop-in memory infrastructure for AI agents and apps with persistent context built for production. The reference open-source agent memory layer. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 44,310 | Self-evolving context database for AI agents unifying agent memory, knowledge RAG, and skills. A notable entry from a major cloud vendor into the agent-context market. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,244 | High-performance, massive-scale vector database and search engine. The leading Rust vector DB, still the default choice for scalable ANN search. |

---

## 3. Trend Signal Analysis

The explosive attention today belongs unambiguously to **agent harness and skill-pack tooling**. Six of sixteen trending repos are skills, plugins, or harnesses, and the two largest repos in the entire dataset — `affaan-m/ECC` (332k) and `NousResearch/hermes-agent` (278k) — are agent-harness and personal-agent projects. This is the maturation of the "agent as a runtime" thesis: developers are no longer just writing prompts, they are packaging methodology, memory, security, and performance optimization into installable harness layers.

Two technical directions appear for the first time or with fresh force. First, **token/context compression middleware**: `headroom` (60–95% reductions on JSON tool output), `JuliusBrussee/caveman` (129k stars, "why use many token when few token do trick"), and `claude-mem` all attack the context-cost problem from different angles, suggesting the community now treats token budget as the primary constraint on agent capability. Second, **vectorless and graph-based retrieval**: `Graphify-Labs/graphify` at 167k stars and `VectifyAI/PageIndex`'s "reasoning-based RAG" indicate a meaningful counter-movement to vector databases, with `firecrawl` and `ragflow` repositioning themselves as "knowledge/context infrastructure" rather than RAG engines.

The appearance of `OpenBMB/VoxCPM` (tokenizer-free TTS) as the only new model release in today's hot list, alongside `picollm`'s on-device quantization, points to inference efficiency and modality expansion as the next model-layer frontier. Finally, the security dimension is emerging loudly: `Decepticon` (+2,052) and `Moltskin-Browser` (+520) show agents being deployed into offensive and anti-detection contexts, a trend likely to drive demand for agent sandboxing and policy tooling in 2027.

---

## 4. Community Hot Spots

- **Agent harness optimization — [affaan-m/ECC](https://github.com/affaan-m/ECC) and [obra/superpowers](https://github.com/obra/superpowers)** — At 332k stars, ECC is the largest repo in the dataset; superpowers (+541 today) packages a full development methodology. Harness quality is now a competitive axis separate from the underlying model.

- **Token and context compression — [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom), [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman), [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — Three distinct approaches (compression proxy, skill+proxy, persistent session memory) all attacking agent context cost. Expect rapid consolidation and integration into harnesses.

- **Vectorless / graph-based RAG — [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) and [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — Graphify's 167k stars make it the strongest signal yet that deterministic AST-based knowledge graphs can compete with embedding pipelines for code and document retrieval.

- **Agent-native browser runtimes — [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)** — +520 stars in a day for an anti-detect Chromium runtime built specifically for agents (Claude, GPT/Codex, MCP) shows a new infrastructure niche: giving agents isolated, persistent browsing identities.

- **Autonomous security agents — [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — +2,052 stars for a red-team hacking agent. Offensive-security agents are the fastest-compounding vertical application today and will force the ecosystem to address guardrails and responsible disclosure.

- **Model-side freshness — [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)** — The sole new model release in today's data, pushing tokenizer-free TTS and voice cloning. Worth watching as the next multimodal frontier after audio understanding.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*