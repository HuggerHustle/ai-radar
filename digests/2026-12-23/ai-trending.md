# AI Open Source Trends 2026-12-23

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-23 01:14 UTC

---

# AI Open Source Trends Report — 2026-12-23

---

## 1. Today's Highlights

AI open-source activity today is dominated by **agent harnesses and "skills" ecosystems** rather than raw model releases. NVIDIA's NOCA computer-use agent (+2,518 today) and a wave of skill/prompt packs (Google Skills, agentic-awesome-skills, MengTo/Skills, ui-ux-pro-max-skill) show the community is racing to build the *operating layer* around coding agents like Claude Code and Codex. On the infrastructure side, DeepSeek's 3FS distributed file system (+568) and jcode, a Rust coding-agent harness (+338), signal that performance and multi-agent throughput are becoming first-class concerns. Security is also heating up: NVIDIA/garak (+1,025) and OpenHack (+1,089) point to an emerging "agent red-teaming" category. Meanwhile, agentic finance (Vibe-Trading, TradingAgents) and local-first agent memory/context tools continue to accumulate massive star counts across topics.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0 (+2,518) | NVIDIA's Open Computer Agent — a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated machines. It is today's #1 trending repo, a strong signal that vendor-grade agent runtimes are consolidating around OS-level execution. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | 0 (+1,025) | The LLM vulnerability scanner, now trending as a foundational security tool for AI deployments. Its rise alongside OpenHack suggests "agent red-teaming" is becoming a mainstream dev discipline. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0 (+338) | A high-performance coding agent harness written in Rust, built for heavy multi-agent dev workflows. Rust-based agent tooling is a notable emerging stack for latency- and concurrency-sensitive pipelines. |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 0 (+568) | A high-performance distributed file system designed for AI training and inference workloads. Still trending strongly, it reflects sustained demand for storage layers tuned to LLM-scale I/O. |
| [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | 0 (+321) | An AI agent toolkit offering a unified LLM API, agent loop, TUI, and coding agent CLI. It competes directly with general-purpose harness stacks and is worth watching for its unified API angle. |
| [google/skills](https://github.com/google/skills) | Python | 0 (+117) | Agent Skills for Google products and technologies. Its appearance signals that major vendors are formally publishing skill packs to plug into third-party agent CLIs. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 275,510 | "The agent that grows with you" — a long-lived personal agent framework. Its scale (275k+ stars) underscores how entrenched agent frameworks have become as default starting points. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 122,994 | Gives AI agents "eyes" to read and search Twitter, Reddit, YouTube, GitHub, Bilibili, and XiaoHongShu via one CLI with zero API fees. It addresses the agent data-access bottleneck and is racking up enormous interest. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 326,890 | An agent harness performance optimization system covering skills, instincts, memory, security, and research-first development for Claude Code, Codex, OpenCode, and Cursor. It is the highest-starred project in today's dataset, reflecting the "meta-harness" trend. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0 (+828) | 3,913+ reusable AI agent skills for Claude Code, Codex, Cursor, and Gemini CLI, with local catalog discovery and plan preview. Trending today, it captures the "skill marketplace" wave. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 124,139 | Stealth browser infrastructure for AI agents, claiming 90.5% success through bot walls on Stealth Bench V2. Browser agents remain a durable category, with bot-evasion now a headline feature. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 42,427 (+838) | A personal trading agent from HKUDS, trending on both the day list and the ai-agent topic. Agentic finance is clearly a breakout vertical this cycle. |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | TypeScript | 41,817 | A coding agent with the IDE wired in, built by Stencil Labs. It reflects the push to embed agents directly into the editor experience. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,312 | An open-source Rust coding agent for terminal, web, and desktop with multi-agent fleets, MCP, plugins, and OS sandboxing. Rust agent tooling plus sandboxing shows maturity in production concerns. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | 0 (+1,089) | The self-described "#1 Open Source Pentest Harness." Trending strongly today, it represents the weaponization side of the agent-security story. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+802) | An open-source, local-first AI notepad for private meetings, with local SQLite, BYOK, and a native Rust/GPUI alternative to Granola. Local-first plus privacy is a recurring adoption driver. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) *(also listed above)* | Python | 0 (+828) | Doubles as an application-layer skill marketplace and a CLI/MCP tool. Its dual placement indicates skills are a horizontal layer across infrastructure and apps. |
| [hkubds/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) *(see Agents)* | Python | 42,427 (+838) | Personal trading agent trending today; a strong vertical application example. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 0 (+1,949) | Cinematic launch films and motion design generated from code, directed by your coding agent. Fast-rising today, it shows creative media generation as an agent application. |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | 0 (+417) | Real-time face swap and one-click video deepfake from a single image. A perennial trending repo, it keeps AI media synthesis on the community radar. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 78,546 | An LLM-powered multi-market stock analysis system with dashboards and scheduled runs. It pairs with Vibe-Trading to confirm finance as a hot AI app vertical. |
| [MengTo/Skills](https://github.com/MengTo/Skills) | HTML | 0 (+920) | Agent skills for designers and builders using Codex, Claude, and Cursor. Its rapid rise shows design-focused skill packs are finding a large audience. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,170 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. Still the canonical backbone for inference and training across the ecosystem. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,711 | "Train your own 64M LLM from scratch in 2 hours." A compact, educational pretraining project that keeps the from-scratch learning trend alive. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,395 | Step-by-step implementation of a ChatGPT-like LLM in PyTorch. A durable staple for practitioners learning the full training stack. |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | Python | 106,266 | Tensors and dynamic neural networks with strong GPU acceleration. Remains the default research and training framework. |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | C++ | 200,324 | An open-source machine learning framework for everyone. Still the most-starred ML framework in the dataset by raw count. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,525 | Build modular and scalable LLM applications in Rust. Notable for representing the Rust-native LLM app stack. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,712 | An LLM evaluation platform covering OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation tooling remains a quieter but essential category. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 413 | A reliable, minimal, scalable library for pretraining foundation and world models. Small but relevant for the world-model direction. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 223,133 | Knowledge infrastructure connecting agents to the web and to its Alexandria library. One of the highest-starred retrieval projects, it defines the "agent web access" category. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,870 | Persistent context across sessions for every agent, compressing session activity and reinjecting it later. Memory is emerging as a distinct product layer alongside RAG. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,802 | A RAG engine that has grown into "agent-native" context infrastructure. It reflects RAG's evolution from pipeline to persistent context service. |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Python | 89,318 | A hosted web scraping, extraction, and search API for AI agents, with a fully open-source Apache-2.0 crawler underneath. Web-to-context pipelines remain a top RAG need. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,932 | A high-performance, cloud-native vector database for scalable ANN search. The flagship OSS vector DB in this dataset. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,145 | A high-performance, massive-scale vector database and search engine. Continues to be a leading Rust-based vector store option. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,136 | An open-source agent memory SDK providing persistent long-term memory. Directly competes in the agent-memory niche with claude-mem. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,417 | A document index for "vectorless, reasoning-based RAG." A notable contrarian direction challenging the default vector-store assumption. |

---

## 3. Trend Signal Analysis

The single most explosive category today is **agent harnesses and skill packs**. NVIDIA/NOCA (+2,518), OpenHack (+1,089), MengTo/Skills (+920), agentic-awesome-skills (+828), and anarlog (+802) all surged in a single day, while ECC (326k stars), hermes-agent (275k), and Agent-Reach (122k) sit at the top of the cumulative leaderboard. The community is clearly optimizing *how agents run, what they can do, and how they're secured* rather than training new base models.

A second signal is **stack diversification**: Rust now appears repeatedly for agent tooling (jcode, Codewhale, anarlog, oh-my-pi's TypeScript notwithstanding), alongside Go and C++ in the storage/DB layer (3FS, ragflow, milvus). The Rust agent harness trend suggests a demand for lower-latency, sandboxed, multi-agent execution that scripting languages struggle with at scale.

Third, **security and evaluation** are surfacing as distinct categories: garak (+1,025), OpenHack (+1,089), and opencompass show that once agents ship, red-teaming and benchmarking follow. This mirrors the broader industry's post-deployment focus on reliability.

Finally, **agentic finance** (Vibe-Trading, TradingAgents, daily_stock_analysis) and **local-first memory/context** (claude-mem, cognee, anarlog, LEANN) are erupting as verticals. These connect to recent industry emphasis on long-context, persistent-memory, and privacy-preserving LLM deployments — the open-source ecosystem is racing to fill the memory, retrieval, and local-execution gaps left by closed platforms.

---

## 4. Community Hot Spots

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — The day's top trending repo, signaling that vendor-grade OS-level computer-use agents are becoming a standard runtime. Developers building desktop, browser, or terminal automation should evaluate it as a baseline.
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — With ~327k stars, this meta-harness for optimizing agent performance (skills, memory, security) is the clearest example of the "harness-of-harnesses" direction. Worth studying for anyone building on Claude Code, Codex, or Cursor.
- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — Solves the agent data-access problem across Twitter, Reddit, YouTube, GitHub, and more with zero API fees. A high-leverage dependency for agent builders tired of per-source scrapers.
- **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** & **[StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN)** — Both point to a rethinking of RAG: vectorless reasoning-based retrieval and 97% storage savings. Worth watching for teams frustrated with vector-store cost and complexity.
- **[NVIDIA/garak](https://github.com/NVIDIA/garak)** & **[openhackai/OpenHack](https://github.com/openhackai/OpenHack)** — The emerging agent red-teaming/security stack. As agents gain execution power, these tools are likely to become mandatory in CI pipelines.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*