# AI Open Source Trends 2026-12-22

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-22 02:38 UTC

---

# AI Open Source Trends Report — 2026-12-22

## 1. Today's Highlights

Today's GitHub AI ecosystem is dominated by the **agent harness and skill layer** — a new meta-category of projects that optimize, extend, and armor coding agents (Claude Code, Codex, Cursor, Gemini CLI). The single largest surge belongs to `affaan-m/ECC`, a "performance optimization system" for agent harnesses that rocketed to 326K stars, signaling that the community now treats agent reliability and efficiency as infrastructure. Meanwhile, **local-first AI** continues its march: VoiceStudio (fully local ElevenLabs alternative), anarlog (local-first AI notepad), and techo5 (privacy-preserving voice satellite) all trended strongly. On the data layer, **vectorless RAG** is emerging as a real challenger to vector databases, with Graphify and PageIndex both pushing knowledge-graph-based retrieval. Finally, a wave of Chinese-language agent projects (Vibe-Trading, nanobot, CowAgent, DeepTutor) shows the Asia-Pacific developer base is now driving agent application diversity.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 326,362 (+616) | The agent harness performance optimization system covering skills, memory, security, and research-first development for Claude Code, Codex, Cursor and beyond. Its 326K-star base makes it the de-facto tuning layer for the entire agent-harness ecosystem. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | 0 (+678) | The LLM vulnerability scanner from NVIDIA, used to red-team and probe LLM deployments for prompt injection, jailbreaks, and hallucination. With LLM security now a board-level concern, garak's +678 today reflects surging demand for adversarial testing tooling. |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 0 (+396) | A high-performance distributed file system purpose-built for AI training and inference workloads. DeepSeek's continued investment in storage-layer infrastructure signals that proprietary model teams are open-sourcing their data plane. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0 (+442) | A high-performance coding agent harness written in Rust, designed for heavy multi-agent development workflows. Rust-based agent runtimes are a fresh 2026 pattern, echoing `Codewhale` and reflecting a push for lower-latency, sandboxed agent execution. |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript | 0 (+471) | An open framework for AI agents to share knowledge via portable, verifiable "Knowledge Images" mounted over MCP. Its local-first, no-vector-DB design represents a credible alternative to centralized memory backends. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,983 | The ubiquitous local model runner now supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Ollama remains the default on-ramp for local inference and continues to set the pace for consumer-grade model serving. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0 (+753) | A library of 3,899+ reusable AI agent skills for Claude Code, Codex, Cursor, and Gemini CLI, with local catalog discovery, agent-owned selection, and plan preview. Its +753 today is the top AI-trending gain and shows the "skill marketplace" concept has hit critical mass. |
| [MengTo/Skills](https://github.com/MengTo/Skills) | HTML | 0 (+505) | Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents, curated by DesignCode. Demonstrates that vertical, design-focused skill packs are an emerging distribution channel for agent capabilities. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 275,244 | "The agent that grows with you" — a persistent, evolving personal agent from Nous Research. With 275K stars, it's the highest-starred pure-agent project on the list and anchors the personal-agent category. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,447 | An open-source personal AI assistant and agent harness that plans tasks, runs tools and skills, and self-evolves with memory and knowledge. Its multi-model, multi-channel, one-line-install approach makes it a leading Chinese-language agent runtime. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,918 | A lightweight open-source personal agent from HKU Data Science. Represents the "small, focused, self-hosted agent" trend versus heavyweight frameworks. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 41,780 (+311) | "Your Personal Trading Agent" — a vertical agent for financial trading. Its +311 today shows vertical agent applications (finance, career, education) are where the next wave of adoption is happening. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 124,072 | Stealth browser infrastructure for AI agents, scoring 90.5% through bot walls on Stealth Bench V2 (#1 of 7). Browser control remains the killer capability for general-purpose agents. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 163,486 | Builds agentic workflows and RAG pipelines with rich model and tool support on one collaborative workspace. Dify remains the most-starred open-source agent workflow platform, bridging prototype and production. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | 0 (+1,640) | A fully-local, open-source ElevenLabs alternative offering voice cloning, voice design, video dubbing, dictation, transcription, and audiobook creation in 646 languages. Its +1,640 is one of today's largest single-day gains, confirming privacy-first voice AI is a breakout category. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 0 (+1,926) | Generates cinematic launch films and motion design from code, directed by your coding agent. The +1,926 gain — today's highest — shows agent-directed generative video is entering mainstream developer workflows. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+793) | An open-source, local-first AI notepad for private meetings, with local SQLite storage, BYOK, and a native Rust/GPUI alternative to Granola. Its bot-free, privacy-preserving design taps growing enterprise discomfort with cloud meeting AI. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 78,211 (+137) | An LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboards, and automated notifications, runnable at zero cost. Demonstrates vertical financial AI applications are maturing rapidly. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 89,922 | An open-source AI job search agent that scores job postings against your CV, tailors ATS-friendly resumes, preps interviews, and tracks applications. Runs locally in Claude Code and other agent CLIs — a template for vertical agent apps. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 86,081 | Turns documents or topics into native PowerPoint decks with real shapes, animations, charts, narration, and template support. Native-format output (not just images) is the differentiator that drove its adoption. |
| [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) | Go | 0 (+159) | Open firmware for the Echo Show 5 that replaces Android/Alexa with Alpine Linux, providing a local Home Assistant voice satellite with on-device wake word and OTA updates. A privacy-first, local-voice IoT pattern worth watching. |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | Svelte | 161,687 | A user-friendly AI interface supporting Ollama and OpenAI-compatible APIs. Still the default self-hosted chat front end and a bellwether for local LLM adoption. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jimmygong/minimind](https://github.com/jimmygong/minimind) | Python | 77,673 | Train your own 64M LLM from scratch in 2 hours. Remains the most accessible hands-on pretraining tutorial and continues to attract newcomers to from-scratch model building. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,515 | Build modular and scalable LLM applications in Rust. Reflects the broader Rust-in-AI trend visible across agent harnesses and vector stores today. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,709 | An LLM evaluation platform supporting OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek and others across 100+ datasets covering knowledge, reasoning, coding, long-context, and safety. Growing emphasis on safety evaluation aligns with garak's surge. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 398 | A reliable, minimal, scalable library for pretraining foundation and world models. A rising signal that "world model" pretraining is becoming a distinct practitioner concern. |
| [Eigenwise/atomic-agents](https://github.com/Eigenwise/atomic-agents) | Python | 6,374 | A framework for building AI agents atomically with composable primitives. Represents the push toward principled, testable agent construction rather than ad-hoc prompt chains. |
| [rafaelbrusck/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,347 | Implement a ChatGPT-like LLM in PyTorch from scratch, step by step. A durable reference that keeps re-entering trending as new learners arrive. |
| [testtimescaling/testtimescaling.github.io](https://github.com/testtimescaling/testtimescaling.github.io) | HTML | 114 | A survey on test-time scaling in LLMs covering the what, how, where, and how well. A useful read for teams optimizing inference-time reasoning budgets. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 163,645 | Turns any codebase, docs, SQL schemas, configs and PDFs into a queryable knowledge graph via a `/graphify` skill for Claude Code, Cursor, Codex and Gemini CLI. Its local deterministic AST parsing with no vector store is the clearest "vectorless RAG" signal today. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,413 | A document index for vectorless, reasoning-based RAG. Two vectorless-retrieval projects trending simultaneously suggests a genuine paradigm challenge to embedding-first pipelines. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,805 | The memory layer for AI agents, offering drop-in persistent memory infrastructure for production apps. Memory is consolidating as a standalone infrastructure category. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,121 | Open-source agent memory SDK giving AI agents persistent long-term memory for free. Competes directly with mem0 in the hot "agent memory" niche. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,940 | A self-evolving context database unifying agent memory, knowledge RAG, and skills. Volcano Engine's entry shows hyperscalers are now shipping agent-context infrastructure as open source. |
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | Go | 46,924 | High-performance, cloud-native vector database for scalable ANN search. Still the leading OSS vector DB by traction, anchoring the embedding-based side of retrieval. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,130 | High-performance, massive-scale vector database and search engine. Continues to be the Rust-based vector DB of choice for latency-sensitive deployments. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,879 | MLSys 2026 Best Paper implementation enabling RAG on personal devices with 97% storage savings and 100% privacy. The award citation gives it strong credibility signals for on-device retrieval. |

---

## 3. Trend Signal Analysis

**The agent harness/skill layer is the explosive category.** Today's single biggest gain — cinetic at +1,926, followed by VoiceStudio at +1,640 and agentic-awesome-skills at +753 — sits alongside a dense cluster of harness-optimization projects (ECC, jcode, knolo-core, anarlog). The community has shifted from *building* agents to *operating and tuning* them: skills catalogs, memory, security, and performance optimization. ECC's 326K stars, despite only +616 today, indicates it is the entrenched incumbent in this new layer.

**Vectorless RAG is a genuine new direction.** Graphify and PageIndex both trend with explicit "no vector store" positioning, arguing that reasoning-based and graph-based retrieval can beat embedding pipelines on code and structured documents. Coming the same week as LEANN's MLSys 2026 Best Paper on storage-efficient retrieval, this suggests retrieval architecture is entering a post-vector-database debate — though milvus and qdrant retain massive installed bases.

**Rust-eating-AI-infrastructure and local-first privacy are twin stack signals.** Rust now appears across agent runtimes (jcode, Codewhale), vector stores (qdrant, lancedb), and LLM app frameworks (rig). Simultaneously, VoiceStudio, anarlog, techo5, and Ollama all push fully local execution. The common driver is enterprise and consumer demand for data sovereignty as LLM deployment matures — a direct response to the cloud-heavy 2024-2025 wave.

**Vertical agents are the application frontier.** Trading (Vibe-Trading), career (career-ops), stock analysis, and tutoring (DeepTutor) show agents moving from general chat to domain-specific, workflow-complete products. The impressive adoption of Chinese-language projects (CowAgent, nanobot, ppt-master) further indicates the APAC open-source community is now a primary driver of agent-application diversity.

---

## 4. Community Hot Spots

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — The entrenched agent-harness optimization layer. Worth studying for anyone building on Claude Code, Codex, or Cursor; its 326K stars make it the reference implementation for harness performance, memory, and security.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** & **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — The vectorless RAG challenge. Developers evaluating retrieval stacks should benchmark these against embedding pipelines, especially for codebases and structured documents.
- **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)** — Local voice AI with a +1,640 single-day spike. A strong candidate for teams wanting ElevenLabs-class voice cloning without cloud dependency.
- **[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)** — Distributed filesystem for AI training/inference from a leading model lab. Signals that storage-layer tooling is becoming a first-class open-source concern for large-scale AI.
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — A template for vertical agents in finance. Its traction suggests domain-specific agents with real workflows (data, decisions, notifications) are where the next adoption wave will land.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*