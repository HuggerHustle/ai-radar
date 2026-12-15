# AI Open Source Trends 2026-12-15

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-15 15:21 UTC

---

# AI Open Source Trends Report — 2026-12-15

---

## 1. Today's Highlights

The single dominant story today is the **"agent harness" layer**: a cluster of tools designed not to build agents, but to make existing agents (Claude Code, Codex, OpenCode, Gemini CLI, Copilot CLI) faster, cheaper, and context-aware is exploding. `context-mode` (+970 today) and `headroom` exemplify this trend of aggressively compressing or sandboxing tool output before it pollutes an agent's context window, while `claude-mem` provides persistent cross-session memory. Equally striking is the **skillification of software engineering** — `superpowers`, `mattpocock/skills`, and `affaan-m/ECC` all package engineering methodology as installable agent skills, signaling that prompt/context engineering is maturing into a portable artifact format. Meanwhile, HeyGen's `hyperframes` (+3,188 today) leads the trending list with an HTML-to-MP4 AI video editor, and NousResearch's `hermes-agent` (+671) marks a major research lab entering the consumer agent space. Vertical AI agents for finance (`Kronos`, `TradingAgents`, `daily_stock_analysis`) continue to accumulate serious momentum.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | 0 (+970) | A free local plugin that keeps tool output out of the coding agent's context window using a sandbox and SQLite FTS5 search, claiming 99% fewer bytes in context. It's today's clearest signal that context-window economics have become a first-class engineering problem across 10+ agent CLIs. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 190,243 | The de facto local model runner, now supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen and Gemma. Its continued dominance shows local inference remains the default on-ramp for self-hosted AI. |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 0 (+62) | OpenAI's official plugins repository, appearing on trending with modest but notable traction. Worth watching as the canonical extension surface for OpenAI's tooling ecosystem. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,464 | A modular Rust framework for building scalable LLM applications. Its presence highlights the steady migration of serious LLM infrastructure into the Rust ecosystem. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,107 | Compresses tool outputs, logs, files and RAG chunks before they reach the LLM — 20% fewer tokens for coding agents, 60-95% for JSON. Available as a library, proxy, or MCP server, it's a direct infrastructure answer to agent cost and context bloat. |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | Python | 123,570 | Stealth browser infrastructure for AI agents, claiming 90.5% success through bot walls on Stealth Bench V2. Its benchmark-first positioning reflects a maturing, measurable agent-tooling market. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,289 | The frontend stack for agents and generative UI across React, Angular, mobile and Slack, and maker of the AG-UI Protocol. It anchors the emerging "agent frontend" layer that most infra projects ignore. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 272,738 (+671) | "The agent that grows with you" from a major open-model research lab, appearing both on today's trending list and atop the LLM topic search. A heavyweight entrant worth tracking closely given NousResearch's model pedigree. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+589) | An agentic skills framework and software development methodology. Its rapid rise shows that "methodology as installable skill" is becoming a distinct, competitive category. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+904) | Real-engineer skills extracted straight from the author's `.agents` directory, trending strongly today. Signals that well-known individual developers are now shipping their personal agent configs as products. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 323,246 | An "agent harness performance optimization system" adding skills, instincts, memory and security across Claude Code, Codex, Opencode, Cursor and beyond. Its enormous star count makes it the flagship of the harness-optimization wave. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | JavaScript | 88,689 | An open-source AI job-search agent that scans boards, scores jobs 1-5 against your CV, and tailors ATS-friendly resumes. A strong example of a vertical consumer agent running locally inside existing AI CLIs. |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,349 | An open-source personal assistant and agent harness that plans tasks, runs tools, self-evolves with memory, and supports multi-agent/multi-model/multi-channel setups. Notable for its one-line install and self-evolution loop. |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | Rust | 41,262 | An open-source Rust coding agent for terminal, web and desktop with any model, multi-agent fleets, MCP, plugins and OS sandboxing. Represents the "Rust coding agent" challenger wave to incumbent JS/Python agents. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+1,689) | An autonomous hacking agent for red teams, one of today's top trending gainers. Its popularity underscores both demand for AI-driven security tooling and growing concern about autonomous offensive capabilities. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | 0 (+3,188) | Today's #1 trending repo: an open-source AI video editor where you write HTML and render MP4, editable with Claude Code, Codex, or a free Studio app. HeyGen open-sourcing its editing layer is a major commercial-vendor shift toward the agent ecosystem. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 149,265 | Generates HD short videos from a topic or keyword via an automated AI workflow. Its massive star base confirms AI content generation remains one of the highest-volume consumer use cases. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 126,401 | A framework for agentic finance research, formalizing multi-agent trading analysis. A leading indicator that agentic verticals are moving from demos to research-grade tooling. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 40,092 | A personal trading agent from HKUDS, complementing the lab's broader agent portfolio. Reinforces both HKUDS's prolific output and the finance-vertical agent boom. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | 77,372 | An LLM-powered multi-market stock analysis system with real-time news, decision dashboards and cost-free scheduled runs. Notable for its zero-cost scheduled-operation design. |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Python | 38,393 | A personal AI assistant that deploys locally or on the cloud and supports multiple chat apps with extensible capabilities. A clean example of the "own your assistant" application pattern. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,702 | An open-source, privacy-first, self-hosted knowledge workspace where humans and AI agents collaborate. Its agent-collaboration framing shows note-taking apps converging with agent memory layers. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 169,857 | The model-definition framework for state-of-the-art text, vision, audio and multimodal models, for both inference and training. Remains the undisputed backbone of open model work. |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Jupyter Notebook | 110,022 | Implements a ChatGPT-like LLM in PyTorch step by step. Its sustained popularity reflects durable demand for ground-up education rather than API-level usage. |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 77,064 | Train your own 64M LLM from scratch in two hours. A standout for accessible, hardware-friendly model training that lowers the barrier to real pretraining experience. |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Python | 0 (+321) | A foundation model for the "language of financial markets," trending today. Notable for applying foundation-model pretraining specifically to market data. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,693 | An LLM evaluation platform spanning OpenAI, Anthropic, Gemini, Qwen, GLM and DeepSeek across 100+ datasets covering reasoning, coding, science and safety. Evaluation breadth is becoming a competitive moat as model counts multiply. |
| [datamllab/OpenEBFM](https://github.com/datamllab/OpenEBFM) | Python | 634 | Open-source code for training and scaling energy-based foundation models. A rarer architectural bet outside the transformer mainstream, worth monitoring for research diversity. |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | Python | 208 | Zero-stall MoE inference via lookahead prediction and async DMA prefetching, optimized for SSD I/O with hybrid MLA + sliding-window attention. A deeply technical systems project that could matter for cost-efficient MoE serving. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 122,994 | Captures everything an agent does during sessions, compresses it with AI, and injects relevant context into future sessions, working across Claude Code, Codex, Gemini, Hermes and more. Persistent cross-session memory is the RAG category's most active sub-trend. |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | Python | 89,995 | A from-scratch tutorial on agent principles and practice (《从零开始构建智能体》). Shows the educational layer forming alongside tooling for the agent/RAG space. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,107 | Compresses RAG chunks and tool outputs before they reach the LLM, delivered as library, proxy, and MCP server. Bridges the RAG and infrastructure categories by attacking token cost directly. |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Python | 70,521 | The "memory layer for AI agents" — drop-in persistent context infrastructure built for production. Alongside claude-mem, it confirms agent memory has become a standalone funded category. |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | Python | 53,266 | LlamaIndex positions itself as "the document processing platform for AI," evolving beyond its RAG-framework origins. Its repositioning mirrors the whole category's move toward context infrastructure. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,559 | RAGFlow now describes itself as an "agent-native database" that grew from a RAG engine into context infrastructure. The framing shift is itself a trend signal worth noting. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,326 | A document index for "vectorless, reasoning-based RAG." A notable contrarian bet that directly challenges the vector-database orthodoxy this category is built on. |
| [Vvkmnn/awesome-ai-eval](https://github.com/Vvkmnn/awesome-ai-eval) | — | 131 | A curated list assessing reliability, accuracy and safety of LLMs, RAG pipelines and AI agents. Small but representative of rising demand for evaluation rigor in RAG systems. |

---

## 3. Trend Signal Analysis

**The explosive category is the agent harness/context layer.** The day's strongest gainers — `context-mode` (+970), `superpowers` (+589), `mattpocock/skills` (+904), `Decepticon` (+1,689) — are overwhelmingly tools that optimize, constrain, or steer *other* agents rather than build new ones. `headroom`, `claude-mem`, and `ECC` all attack the same underlying problem: agent context windows are expensive and pollutable, and whoever compresses, persists, or filters that context best wins. The fact that `context-mode` explicitly lists ten supported agent CLIs reveals how fragmented the harness ecosystem has become — and how much value now sits in the compatibility/shim layer above it.

**A second signal is "skills as artifacts."** `superpowers`, `mattpocock/skills`, and `ECC` all treat engineering methodology as installable, shareable units, and `obra` frames it as a full development methodology. This suggests prompt-and-process engineering is standardizing into a distributable format, similar to how Dockerfiles or npm packages standardized earlier layers.

**New directions worth flagging:** HTML-to-MP4 AI video (`hyperframes`) as a novel rendering abstraction; "vectorless reasoning-based RAG" (`PageIndex`) as an explicit challenge to vector-DB orthodoxy; and energy-based foundation models (`OpenEBFM`) as a non-transformer research bet. Decepticon's autonomous red-teaming rise (+1,689) also hints at growing mainstream engagement — and scrutiny — around offensive AI agents.

Notably, no single flagship LLM release dominates the list; momentum has clearly shifted downstream toward tooling and applications.

---

## 4. Community Hot Spots

- **Context compression & agent memory** — [`headroom`](https://github.com/headroomlabs-ai/headroom), [`context-mode`](https://github.com/mksglu/context-mode), [`claude-mem`](https://github.com/thedotmack/claude-mem), [`mem0`](https://github.com/mem0ai/mem0). The clearest, most crowded, and most immediately impactful battleground — token economics directly translate to money and latency.
- **Agent skills & harness optimization** — [`superpowers`](https://github.com/obra/superpowers), [`mattpocock/skills`](https://github.com/mattpocock/skills), [`ECC`](https://github.com/affaan-m/ECC). Watch for whether a de facto skill format or registry emerges; whoever standardizes this captures the layer above every agent CLI.
- **Vertical finance agents** — [`Kronos`](https://github.com/shiyu-coder/Kronos), [`TradingAgents`](https://github.com/TauricResearch/TradingAgents), [`Vibe-Trading`](https://github.com/HKUDS/Vibe-Trading), [`daily_stock_analysis`](https://github.com/ZhuLinsen/daily_stock_analysis). Repeated top-topic presence suggests finance is the first vertical where agentic tooling is reaching genuine user scale.
- **NousResearch's agent entry** — [`hermes-agent`](https://github.com/NousResearch/hermes-agent). A respected open-model lab moving into agents, appearing on both trending and topic lists; high signal on where research-grade labs see the next frontier.
- **Non-vector RAG architectures** — [`PageIndex`](https://github.com/VectifyAI/PageIndex) and the "context infrastructure" repositioning of [`ragflow`](https://github.com/infiniflow/ragflow) and [`llama_index`](https://github.com/run-llama/llama_index). Worth watching as a potential structural challenge to the vector-database paradigm.

---

*Note: All star counts and "today" gains are copied verbatim from the provided input; zero total-star values reflect projects shown only with a today-delta in the source data.*

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*