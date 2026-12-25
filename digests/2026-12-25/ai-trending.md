# AI Open Source Trends 2026-12-25

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-25 01:13 UTC

---

# AI Open Source Trends Report — 2026-12-25

---

## 1. Today's Highlights

Today's trending board is dominated by **agent skills and agent harnesses** — a clear sign that the ecosystem has shifted from "building agents" to "equipping, sandboxing, and orchestrating them." Anthropic (`skills`, `sandbox-runtime`), Google (`skills`, `demolab`), and NVIDIA (`NOCA`) all pushed agent-facing infrastructure on the same day, an unusually strong signal of vendor alignment around the "skill + sandbox" paradigm. The breakout repo of the day is **stablyai/orca** (+3,035 stars), which lets users run fleets of coding bots on their own subscriptions — a direct response to the multi-agent, multi-CLI reality. Meanwhile, **NVIDIA/NOCA** (+1,669) and **pydantic/monty** (+118) point to computer-use agents and secure code execution as the next competitive frontier.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure (frameworks, SDKs, inference engines, dev tools, CLI)

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | 0 (+75) | A fast, lightweight AI gateway with a Rust core and Python SDK that unifies 100+ LLM APIs under an OpenAI-compatible format. Its cost tracking, guardrails, and load balancing make it the de facto routing layer for production LLM stacks. |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | TypeScript | 0 (+435) | A lightweight OS-level sandboxing tool enforcing filesystem and network restrictions on arbitrary processes without containers. Arriving alongside Anthropic's agent skills push, it addresses the critical need to safely execute AI-generated code. |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | 0 (+118) | A secure Python sandbox written in Rust, purpose-built for running AI-generated code. Its emergence from the Pydantic team signals growing demand for trusted execution environments inside agent pipelines. |
| [earendil-works/pi](https://github.com/earendil-works/pi) | TypeScript | 0 (+422) | An AI agent toolkit bundling a unified LLM API, agent loop, TUI, and coding-agent CLI. It competes in the crowded coding-agent space by offering the full stack in one package. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 0 (+444) | A hybrid code review tool combining deterministic pipelines with an LLM agent, battle-tested at Alibaba's scale. Precise line-level comments and a built-in multi-language security ruleset (NPE, XSS, SQL injection) give it enterprise credibility. |
| [google/skills](https://github.com/google/skills) | Python | 0 (+267) | Agent Skills for Google products and technologies, published directly by Google. Its appearance alongside Anthropic's equivalent repo shows "skills" are becoming a cross-vendor standard. |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | JavaScript | 0 (+560) | Skills, prompts, and scripts used to build and reproduce Gemini model demos. Valuable as a reference for developers wanting canonical Gemini demo patterns. |

### 🤖 AI Agents / Workflows (agent frameworks, automation, multi-agent systems)

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript | 0 (+3,035) | Orca runs a fleet of bots (Claude Code, Grok, Codex, etc.) on your own subscription across desktop, mobile, and remote runtime. Today's #1 trending repo by new stars — the "+3,035" spike shows massive appetite for multi-agent fleet management. |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0 (+1,669) | NVIDIA's Open Computer Agent is a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated machines. NVIDIA entering computer-use agents with a full open release is a major competitive signal against Anthropic and OpenAI. |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | 0 (+1,051) | A remote control layer for Claude Code, Codex, and other coding agents from any computer or phone. Its +1,051 jump reflects the "control your agent anywhere" trend. |
| [anthropics/skills](https://github.com/anthropics/skills) | Python | 0 (+414) | Anthropic's public repository for Agent Skills, the reference implementation of the skill format. Its release, paired with `sandbox-runtime`, formalizes how agents gain capabilities safely. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | 0 (+986) | Reverse engineers any website into a typed API client, working with Claude Code, Codex, Cursor, and OpenCode. It turns the web into structured tooling for agents — a clever bridge between scraping and typed SDKs. |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | TypeScript | 39,401 | The frontend stack for agents and generative UI, spanning React, Angular, Mobile, and Slack, and home of the AG-UI Protocol. It remains the leading answer to "how do I put an agent in my product's UI." |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | Python | 48,494 | An open-source personal AI assistant and agent harness that plans tasks, runs tools and skills, and self-evolves with memory. Its lightweight, one-line install makes it a popular self-hosted assistant choice. |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | Python | 50,983 | A lightweight open-source personal agent from HKUDS. It rides the wave of minimal, hackable personal agents that developers can extend themselves. |

### 📦 AI Applications (specific apps, vertical solutions)

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | 0 (+1,251) | An AI skill delivering design intelligence for building professional UI/UX across platforms. Today's #2 trending repo by new stars (+1,251) — evidence that "design skills for agents" is an underserved, high-demand niche. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+373) | An open-source, local-first AI notepad for private meetings, bot-free with local SQLite and BYOK. It positions itself as a native Rust/GPUI alternative to Granola, tapping the privacy-first meeting-tool market. |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | 0 (+450) | Real-time face swap and one-click video deepfake from a single image. Its continued trending (+450) underscores persistent demand — and unresolved ethics — around generative media. |
| [f/prompts.chat](https://github.com/f/prompts.chat) | MDX | 181,123 (+127) | Formerly Awesome ChatGPT Prompts, now a self-hostable community prompt platform for organizations. Its enormous star base shows prompt libraries remain a durable entry point for AI users. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 0 (+361) | An AI-powered personal news radar generating daily briefings in English and Chinese. It exemplifies the "AI digest agent" category that is quietly becoming a daily habit for knowledge workers. |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 86,743 | Turns documents or topics into native PowerPoint decks with real shapes, transitions, charts, and audio narration. Its 86.7k stars show document-to-deck generation is a proven vertical. |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Python | 150,707 | Generates HD short videos from a topic or keyword via automated AI workflows. With 150k+ stars, it remains the flagship of the AI short-video automation category. |

### 🧠 LLMs / Training (model weights, training frameworks, fine-tuning tools)

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [huggingface/transformers](https://github.com/huggingface/transformers) | Python | 170,247 | The model-definition framework for state-of-the-art text, vision, audio, and multimodal models. It remains the gravitational center of open model tooling across inference and training. |
| [ollama/ollama](https://github.com/ollama/ollama) | Go | 191,298 | Local model runner supporting Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, and Gemma. The breadth of its model list today is a snapshot of how fragmented the open-model landscape has become. |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | Python | 7,718 | An LLM evaluation platform covering OpenAI, Anthropic, Gemini, Qwen, GLM, DeepSeek, and more across 100+ datasets. As model releases multiply, standardized eval tooling grows more critical. |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | Rust | 9,541 | A library for building modular, scalable LLM applications in Rust. It reflects Rust's steady expansion into the LLM application layer alongside Python. |
| [galilai-group/stable-pretraining](https://github.com/galilai-group/stable-pretraining) | Python | 415 | A reliable, minimal, scalable library for pretraining foundation and world models. Small but strategically placed at the pretraining/world-model intersection. |
| [Li-Jinsong/DAEDAL](https://github.com/Li-Jinsong/DAEDAL) | Python | 175 | Official ICLR 2026 repo for training-free variable-length denoising in diffusion LLMs. A research signal that diffusion-based language modeling is gaining academic traction. |

### 🔍 RAG / Knowledge (vector databases, retrieval-augmented generation, knowledge management)

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 164,687 | Turns any codebase, docs, SQL schemas, configs, and PDFs into a queryable knowledge graph via a skill for Claude Code, Cursor, Codex, and Gemini CLI. Its "no vector store, deterministic AST parsing" approach challenges the vector-DB orthodoxy. |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | Python | 151,157 | The agent engineering platform, still the default orchestration layer for most LLM applications. Its repositioning around "agent engineering" mirrors the broader market shift. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 95,861 | An agent-native database that evolved from a RAG engine into context infrastructure. Its "RAG → context infrastructure" framing captures where the retrieval market is heading. |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | Python | 82,556 | Compresses tool outputs, logs, files, and RAG chunks before they reach the LLM — 60–95% token savings on JSON. Token efficiency is becoming a first-class RAG concern as agent context windows fill up. |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | Python | 41,427 | A document index for vectorless, reasoning-based RAG. It is one of several projects today explicitly betting against pure vector similarity. |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Python | 44,064 | A self-evolving context database unifying agent memory, knowledge RAG, and skills. ByteDance's Volcengine entering this space shows big-cloud interest in agent memory infrastructure. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Python | 34,164 | AI memory for agents, blending graph and vector approaches. It competes in the rapidly consolidating agent-memory layer. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | Rust | 36,182 | A high-performance, massive-scale vector database and search engine. It remains the leading Rust-native vector DB for production AI workloads. |

---

## 3. Trend Signal Analysis

**Agent skills and harnesses are the explosive category today.** Three of the top five trending repos by new stars — `orca` (+3,035), `NOCA` (+1,669), `ui-ux-pro-max-skill` (+1,251) — plus Google's and Anthropic's `skills` repos all orbit the same idea: agents need standardized, sandboxed, portable capabilities. The "skill" format is rapidly becoming a cross-vendor primitive, with Anthropic, Google, and third parties shipping compatible artifacts on the same day.

**New stacks appearing for the first time:** Rust is showing up everywhere in agent-adjacent infrastructure — `monty` (secure Python sandbox), `anarlog` (local-first notepad), `qdrant`, and `lancedb`. Meanwhile, **vectorless / graph-based RAG** is a genuinely new counter-trend: `graphify` ("no vector store"), `PageIndex` ("vectorless, reasoning-based RAG"), and `cognee` all reject or de-emphasize embeddings, suggesting the community is probing the limits of naive vector retrieval. Token compression (`headroom`, `caveman`) is another fresh niche, treating context as a scarce resource.

**Industry connection:** The simultaneous Google/Anthropic/NVIDIA agent-infrastructure releases imply the labs are racing to own the *runtime* layer now that model quality has converged. NVIDIA's `NOCA` marks its entry into computer-use agents, directly contesting Anthropic's and OpenAI's positions. The prominence of local-first, BYOK, and self-hosted tools (`anarlog`, `AnythingLLM`, `LibreChat`) suggests privacy and subscription-cost fatigue are shaping adoption as much as capability.

---

## 4. Community Hot Spots

- **[stablyai/orca](https://github.com/stablyai/orca)** — Today's runaway leader (+3,035). Multi-agent fleet management on your own subscription is the clearest product-market signal on the board; watch this space for orchestration competitors.
- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) + [pydantic/monty](https://github.com/pydantic/monty)** — Secure execution of AI-generated code is the unglamorous but essential prerequisite for autonomous agents. Two independent, high-quality entries in one day make this a direction worth tracking.
- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** — NVIDIA's open computer-use agent is a strategic shot across the bow at Anthropic and OpenAI; developers building desktop/browser automation should evaluate it early.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) + [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** — The "vectorless RAG" counter-movement is small but growing; worth experimenting with if your vector pipeline underperforms on structured or code-heavy corpora.
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** — Battle-tested, hybrid deterministic+LLM code review with a built-in security ruleset; a strong candidate for teams wanting enterprise-grade automated review without a vendor lock-in.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*