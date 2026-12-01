# AI Open Source Trends 2026-12-01

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-01 09:51 UTC

---

# AI Open Source Trends Report — 2026-12-01

## 1. Today's Highlights

The AI open-source ecosystem today is dominated by **agent skills and harnesses** rather than raw model work: Claude Code skill bundles (Claude-BugHunter, superpowers, last30days-skill, stitch-skills) and coding-agent infrastructure (ECC, Codewhale, openclaude, caveman) are pulling the largest same-day star spikes. A second strong signal is **context/memory compression** — headroom, claude-mem, and caveman all target token reduction and persistent context, indicating the community is optimizing the cost and reliability layer around agents. Meanwhile, **local-first and personal agents** (nanobot, CowAgent, QwenPaw, autoclip) keep maturing into consumer-grade products. Traditional ML infrastructure (PyTorch, TensorFlow, scikit-learn) remains the long-tail backbone but shows no unusual daily momentum. Notably, "agent-native" positioning now appears in non-AI repos (CLI-Anything, opensre), suggesting agent-readiness is becoming a default design assumption.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | (+143) | Intel's open-source toolkit for optimizing and deploying AI inference across heterogeneous hardware. It remains a key deployment path for edge and on-prem inference workloads. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | (+247) | The official plugin specification and plugin set for the Cursor editor. It signals Cursor formalizing an extensibility ecosystem around its AI coding product. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 214,057 (+794) | Web scraping and knowledge infrastructure that feeds agents structured web data, plus the "Alexandria" content library. Its huge base and steady daily gains show it is becoming default agent tooling. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,333 | A Rust framework for building modular, scalable LLM applications. Worth watching as Rust gains traction in the LLM app layer for performance and safety. |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | Python | 565 | A universal LLM gateway exposing OpenAI/Anthropic-compatible endpoints with multi-provider translation and load balancing. Useful for teams avoiding provider lock-in. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 124,089 | A skill plus local proxy that compresses agent answers and tool output to cut token usage, with original content recoverable. It targets the fastest-growing cost center in agent workflows. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 81,221 | Compresses tool outputs, logs, files, and RAG chunks before they hit the LLM — 20% fewer tokens for coding agents, up to 95% for JSON. It is a library, proxy, and MCP server in one. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | Python | 5,824 | A systems-engineering tutorial building a tiny vLLM plus Qwen inference stack on Apple Silicon. Valuable for engineers learning inference internals hands-on. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | (+1,516) | A Claude Code skill bundle for bug hunting and red-team work with 85 skills and 681 disclosed-report patterns. It posted the single largest daily star gain today, showing appetite for security-focused agent skills. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | (+911) | An agentic skills framework and software development methodology. Its high same-day velocity reflects the rush to standardize how agents acquire reusable capabilities. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | (+723) | Aims to make all software "agent-native" via a CLI hub for agents. It is an early attempt to define the interface layer between agents and arbitrary tools. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 313,961 | An agent harness performance optimization system covering skills, memory, security, and research-first development across Claude Code, Codex, and Cursor. Its massive star base makes it a de facto reference harness. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 267,391 | Nous Research's "agent that grows with you," emphasizing adaptive personal agency. Backed by a well-known open-model lab, it carries weight in the open-agent community. |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | Python | 45,647 | A framework for building resilient, stateful agents as graphs. It remains the most widely adopted orchestration layer for production agent workflows. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 122,461 | Open-source browser agent infrastructure for automating web tasks. It is a core building block for web-operating agents and continues to compound adoption. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,158 | A lightweight personal AI assistant and agent harness with memory, skills, and multi-channel support. Its one-line install targets self-hosted personal agents. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | (+683) | Editorial-grade diagram generation for Claude Code, Codex, Copilot, and Cursor with 52 diagram types as self-contained HTML/SVG. It shows vertical "skill packs" for design output gaining real traction. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | (+763) | An agent skill that researches any topic across Reddit, X, YouTube, HN, and Polymarket, then synthesizes a grounded summary. It is a strong example of multi-source research automation. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | (+571) | A library of Agent Skills built for the Stitch MCP server and the open Agent Skills standard. Google Labs' entry lends credibility to skill standardization efforts. |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | (+741) | A local-first open-source alternative to OpusClip that turns long videos into shorts with captions and covers, plus an MCP server. It targets the fast-growing AI video editing niche with zero subscription. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 146,993 | Generates HD short videos from a topic or keyword using an automated AI workflow. Its enormous star base reflects durable demand for content-generation pipelines. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 85,838 | An AI job-search agent that scans boards, scores jobs against your CV, and tailors resumes and cover letters. It runs locally in Codex/OpenCode or as a Claude Code plugin. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 124,264 | An agentic finance research framework for trading analysis. It anchors the growing "agentic finance" application cluster. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,488 | A privacy-first, self-hosted knowledge workspace designed for human–agent collaboration. It represents the "agent-in-the-workspace" product direction. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,021 (+681) | Teaches training a 64M-parameter LLM from scratch in two hours. It is one of the most popular educational LLM projects and keeps pulling strong daily stars. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,459 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. It remains the canonical library for both inference and training. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 188,698 | A one-command local model runner now covering Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Its breadth of supported models cements it as the default local runtime. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 109,374 | A step-by-step PyTorch guide to implementing a ChatGPT-like LLM. It stays a top educational reference as new model architectures ship. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,660 | An LLM evaluation platform covering OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek, and more across 100+ datasets. Evaluation is increasingly critical as model counts proliferate. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 209 | A zero-stall MoE inference design using lookahead prediction and async DMA prefetching, optimized for SSD I/O. It is a fresh research direction in memory-bound inference. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 105,831 | The core tensor and neural network framework with strong GPU acceleration. It remains the substrate nearly all of the above is built on. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 94,988 | A RAG engine that has grown into "context infrastructure" and an agent-native database. It is one of the highest-starred retrieval systems in the ecosystem. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,015 | Captures agent session activity, compresses it with AI, and re-injects relevant context into future sessions across Claude Code, Codex, Gemini, and more. Persistent memory is a top agent pain point. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 69,833 | A drop-in memory layer giving agents persistent context, built for production. It is a leading choice for long-term agent memory. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 88,243 | An Apache-2.0 crawler powering a hosted scraping, extraction, and search API for agents, with a free tier. It pairs well with the agent web-access wave. |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,089 | A document processing and indexing platform for AI applications. It remains a staple for building retrieval pipelines. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 40,855 | A "vectorless," reasoning-based document index for RAG. It is a notable challenge to the default vector-search assumption. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,087 | A self-evolving context database unifying agent memory, knowledge RAG, and skills. It reflects the convergence of memory and retrieval into one layer. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 33,769 | An open-source AI memory platform giving agents persistent long-term memory using small models for free. It targets the cost-sensitive memory niche. |

---

## 3. Trend Signal Analysis

The clearest explosion today is around **agent skills and harnesses**. Claude-BugHunter (+1,516), superpowers (+911), last30days-skill (+763), and stitch-skills (+571) are all same-day standouts, and every one of them is a *skill bundle* rather than a model or framework. This suggests the community's center of gravity has shifted from "what model do I use" to "what capabilities can I plug into my agent." The appearance of Google Labs (stitch-skills) and Cursor (plugins) in the same lane indicates vendors are racing to define the skill/plugin standard — an open-standard play reminiscent of early MCP adoption.

A second emerging direction is **context and token economics**. caveman (124k stars), headroom (81k), and claude-mem (121k) all attack the same problem: agents are expensive and forgetful. Compression proxies, MCP servers, and session-memory layers are becoming a distinct infrastructure category, driven by real production cost pressure as agent sessions grow longer and tool outputs balloon.

New stack signals: Rust is quietly expanding in the LLM app layer (rig, Codewhale, lancedb, qdrant), and "vectorless RAG" (PageIndex) plus context databases (OpenViking, ragflow) challenge the default vector-store orthodoxy. Local-first personal agents (nanobot, CowAgent, QwenPaw, autoclip) continue to mature, consistent with the broader move toward self-hosted, privacy-preserving AI. Traditional ML frameworks show no unusual daily momentum, confirming that today's energy is concentrated in the agent and retrieval layers.

---

## 4. Community Hot Spots

- **Agent skill bundles** — [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [obra/superpowers](https://github.com/obra/superpowers), [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills): the highest same-day velocity today; worth studying for packaging, permissions, and reuse patterns.
- **Token/context compression** — [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) and [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom): directly attacks agent cost; a rare case where a proxy/skill can deliver measurable savings.
- **Agent memory layers** — [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem), [mem0ai/mem0](https://github.com/mem0ai/mem0), [topoteretes/cognee](https://github.com/topoteretes/cognee): persistent memory is the most-requested missing capability for coding and personal agents.
- **Local-first personal agents** — [HKUDS/nanobot](https://github.com/HKUDS/nanobot), [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent), [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw): self-hosted, multi-channel assistants are becoming consumer-ready.
- **Vectorless / context-database RAG** — [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex), [volcengine/OpenViking](https://github.com/volcengine/OpenViking), [infiniflow/ragflow](https://github.com/infiniflow/ragflow): a credible challenge to vector-store defaults worth benchmarking against.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*