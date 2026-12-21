# AI Open Source Trends 2026-12-21

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-21 00:21 UTC

---

# AI Open Source Trends Report — 2026-12-21

## 1. Today's Highlights

The agent ecosystem is clearly in a **harness-and-skills consolidation phase**: today's top projects (jcode, agentic-awesome-skills, Claude-Red, OpenHack, ECC) are all about *equipping* coding agents rather than building new models — the tooling layer around Claude Code, Codex, and Cursor is where the momentum is. A strong **local-first / privacy-preserving** current runs through the list (anarlog, VoiceStudio, LEANN, PageIndex), with vectorless RAG and Knowledge-Image-style portable context challenging the default "vector DB + embeddings" stack. **Offensive security automation** is emerging as a distinct vertical, with both Claude-Red and OpenHack pulling hundreds of stars today. Meanwhile, **Token efficiency** has become a first-class concern — caveman and headroom both target token reduction for coding agents, signaling cost/latency optimization as the new frontier. Google's simultaneous release of GNM (parametric human models) and harness2 shows big-lab interest in both embodied/perception stacks and agent evaluation tooling.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [antirez/ds4](https://github.com/antirez/ds4) | C | 0 (+202) | A DeepSeek 4 Flash/PRO local inference engine supporting Metal, CUDA, and ROCm. Authored by Redis creator antirez, it signals heavyweight interest in efficient local inference across all major GPU backends. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0 (+180) | A high-performance coding agent harness in Rust built for heavy multi-agent dev workflows. Its Rust foundation and multi-agent focus position it as infrastructure for teams running parallel agent fleets. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,352 | The frontend stack for agents and generative UI (React, Angular, Mobile, Slack), and makers of the AG-UI Protocol. It's the de facto frontend layer as agent UX standardizes around AG-UI. |
| [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | TypeScript | 0 (+57) | AG-UI is the Agent-User Interaction Protocol bringing agents into frontend applications. A protocol-layer bet on standardizing how agents talk to UIs — watch for ecosystem adoption. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,393 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents, 60–95% for JSON. Token-efficiency infrastructure with strong measured claims. |
| [trycua/cua](https://github.com/trycua/cua) | Rust | 36,563 | Open-source drivers, cross-OS sandboxes, and benchmarks for scaling computer-use agents. Provides the evaluation and data-generation substrate for computer-use 2.0. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 127,861 | "Why use many token when few token do trick" — a skill plus local proxy for coding agents that shortens answers and tool output while keeping originals recoverable. A viral framing of the token-economy trend. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 325,777 | An agent harness performance optimization system covering skills, instincts, memory, security, and research-first development for Claude Code, Codex, Cursor, and beyond. By far the largest project in today's data, it defines the "harness meta-layer" category. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 274,873 | "The agent that grows with you" from NousResearch. A top-of-chart agent framework from a lab known for open models, making it a likely reference implementation for self-improving agents. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,433 | Open-source personal AI assistant and agent harness that plans tasks, runs tools/skills, and self-evolves with memory. Multi-agent, multi-model, multi-channel, one-line install. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,297 | Open-source Rust coding agent for terminal, web, and desktop with any model, multi-agent fleets, MCP/plugins, OS sandboxing, and session receipts. Rust + sandboxing + auditability is a compelling enterprise combo. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0 (+613) | 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor, and Gemini CLI, with local catalog discovery and plan preview. The "skills marketplace" pattern is scaling fast — today's strongest trending signal. |
| [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) | Python | 0 (+188) | A curated library of offensive-security SKILL.md files priming Claude for expert-level methodology across attack surfaces (SQLi to EDR evasion). Marks security as a breakout vertical for agent skills. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,898 | A lightweight open-source personal agent from HKUDS. Fits the "small, personal, self-hosted" agent wave alongside CowAgent and QwenPaw. |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | 0 (+511) | The self-described #1 open-source pentest harness. Combines agentic automation with offensive security — a category gaining real traction today. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 89,698 | Open-source AI job search agent with a shared hiring map, CV scoring, ATS-friendly resume tailoring, and interview prep, running locally in Claude Code and Codex. A high-signal vertical agent with a clever shared-data moat. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 85,821 | Turns documents or topics into native PowerPoint decks with real shapes, animations, charts, and audio narration. Native .pptx output (not image slides) is the differentiator for office-workflow agents. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,739 | LLM-powered multi-market stock analysis with real-time news, decision dashboards, and zero-cost scheduled runs. Part of a visible agentic-finance cluster today. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 41,040 | "Your Personal Trading Agent" from HKUDS. Reinforces the finance-vertical agent trend alongside TradingAgents and daily_stock_analysis. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+533) | Open-source, local-first AI notepad for private meetings — bot-free, local SQLite, BYOK, native Rust/GPUI Granola alternative. Privacy-first meeting AI is a fast-growing niche. |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | 0 (+659) | Fully local ElevenLabs alternative with voice cloning, design, dubbing, dictation, transcription, and audiobooks in 646 languages. A strong open challenge to closed voice-gen SaaS. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,873 | The go-to local model runner, now listing Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. Its presence signals continued multi-vendor open-model proliferation. |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,059 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. Remains the canonical reference implementation layer for new architectures. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,603 | Train your own 64M LLM from scratch in two hours. A popular on-ramp for hands-on LLM training; low-cost reproducibility keeps it trending. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,270 | Step-by-step implementation of a ChatGPT-like LLM in PyTorch. The leading educational resource for understanding LLM internals. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,502 | Build modular, scalable LLM applications in Rust. Rust's rise in the LLM app layer mirrors the infra trend seen in jcode and Codewhale. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,708 | LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek across 100+ datasets. Evaluation tooling is increasingly load-bearing as model diversity grows. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 373 | A reliable, minimal, scalable library for pretraining foundation and world models. Small but notable for the "world models" angle. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 222,346 | Knowledge infrastructure connecting agents to the web plus "Alexandria," its library of everything else. Web-to-agent data plumbing at scale. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 163,222 | Turns codebases, docs, SQL schemas, configs, and PDFs into a queryable knowledge graph via local deterministic AST parsing — no vector store. The knowledge-graph-over-vectors alternative is gaining serious traction. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,730 | A RAG engine that has grown into "context infrastructure" / an agent-native database. A mature, production-grade RAG platform. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 123,608 | Persistent context across sessions for every agent — captures session activity, compresses it, and reinjects relevant context. Agent memory as a cross-tool standard is a major 2026 theme. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,761 | Drop-in memory layer for AI agents and apps, built for production persistence. The most established name in agent memory. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,407 | Document index for vectorless, reasoning-based RAG. Explicitly challenges the vector-DB default — a notable architectural signal. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | Python | 13,875 | MLSys 2026 Best Paper implementation offering 97% storage savings for private on-device RAG. Academic validation for extreme-efficiency retrieval. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 43,891 | Self-evolving context database unifying agent memory, knowledge RAG, and skills. A big-cloud entrant into unified context infrastructure. |

---

## 3. Trend Signal Analysis

The most explosive attention today is going to the **agent harness and skills layer**, not to models. ECC (325K stars), hermes-agent (274K), agentic-awesome-skills (+613 today), Claude-Red, and OpenHack all sell the same proposition: make an existing coding agent *better* through skills, memory, security, and orchestration. This is a maturing ecosystem — developers are no longer asking "which model," but "which harness and which skills."

Two genuinely new directions stand out. First, **vectorless and graph-based knowledge retrieval** (PageIndex, Graphify, LEANN, knolo-core's "Knowledge Image") is mounting a credible architectural challenge to the vector-DB orthodoxy, emphasizing determinism, portability, and storage savings. Second, **token efficiency as infrastructure** (caveman, headroom) reflects a post-scaling world where inference cost, not capability, is the binding constraint.

The stack itself is shifting **toward Rust and Go** (jcode, Codewhale, anarlog, cua, ds4) for performance- and sandboxing-sensitive agent tooling, while TypeScript consolidates the frontend/interaction layer via AG-UI. Offensive security is emerging as the first major non-coding agent vertical, with two dedicated skills/harness repos trending simultaneously. Finally, ties to recent releases are visible: DeepSeek 4 (ds4), the Inkling/Kimi/GLM/MiniMax/gpt-oss roster in Ollama, and the MLSys 2026 best-paper validation of LEANN all show open models and academic work feeding directly into the tooling boom.

## 4. Community Hot Spots

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — The dominant harness-optimization meta-layer with 325K stars; the reference point for anyone building on Claude Code, Codex, or Cursor. Watch its skill/instinct model as a de facto standard.
- **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** (+613 today) — The skills-marketplace pattern at 3,823+ skills with local catalog discovery; the highest-momentum trending project and a likely template for agent capability distribution.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) / [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — The vectorless/graph RAG camp. If deterministic, explainable retrieval keeps winning mindshare, this is where the next retrieval stack gets built.
- **[antirez/ds4](https://github.com/antirez/ds4)** — A high-profile C inference engine spanning Metal, CUDA, and ROCm for DeepSeek 4; worth tracking for local-inference portability and performance.
- **[SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) / [openhackai/OpenHack](https://github.com/openhackai/OpenHack)** — Offensive-security agents are the breakout vertical of the day; developers should evaluate both capability and the obvious dual-use/safety implications.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*