# ArXiv AI Research Digest 2026-12-30

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-30 01:50 UTC

---

# ArXiv AI Research Digest — 2026-12-30

## 1. Today's Highlights

Today's submissions reveal a strong push toward **self-improving and self-regulating AI systems**, with multiple papers tackling recursive self-evolution, compute-optimal stopping criteria, and verification of what reinforcement learning actually rewards. A second major thread concerns **efficiency under resource constraints**: CPU-backed adapters that scale beyond GPU memory, non-intrusive patching of production inference engines, and millisecond-latency hybrid RAG. **Evaluation integrity** emerges as a recurring concern, with paired audits showing benchmark scores can rise while true accuracy falls, and new benchmarks targeting business-consequence red-teaming and code-to-video pipelines. Finally, **long-context and memory utilization** receive sustained attention, from RoPE-based data selection to multi-axis memory usage in conversational agents.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [LexA: Scaling Language Model Adaptation Beyond GPU Memory](http://arxiv.org/abs/2612.45385v1) | Woomin Song, JB Kim, Daewon Choi et al. | Introduces a CPU-resident embedding bank with a compact adapter that scales trainable capacity without proportional GPU memory growth. This matters because it decouples PEFT capacity from GPU constraints, enabling larger adaptation budgets on commodity hardware. |
| [Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1) | Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy et al. | Shows that SFT of Gemma 2 2B on GSM8K raises joint success by 9.11 points while lowering extracted-answer accuracy by 10.89 points. The paired audit methodology exposes a critical blind spot in single-metric evaluation of fine-tuned models. |
| [RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded](http://arxiv.org/abs/2612.45376v1) | Ely Sheikh | Demonstrates that intermediate RL checkpoints encode a recoverable record of the true reward signal, allowing outsiders to verify claimed training objectives. This is significant for transparency and accountability in model development. |
| [RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection](http://arxiv.org/abs/2612.45342v1) | Suyu Zhang, Pengtao Ma, Jinlin Yu et al. | Uses RoPE-based signals to identify training data with genuine long-range dependencies for context-window extension. This improves continued pretraining efficiency by avoiding length-inflated but dependency-poor data. |
| [Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](http://arxiv.org/abs/2612.45291v1) | Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram et al. | Argues that the under-studied "utilization" stage of memory management is where personalization gains are lost, and proposes multi-axis evaluation. This reframes memory research away from storage/retrieval toward actual downstream use. |
| [Learn from Your Better Self: On-Policy Recovery for Sparse Language Models](http://arxiv.org/abs/2612.45180v1) | Zhiyi Hong, Yi Yang, Quantong Qiu et al. | Introduces sparse on-policy distillation that uses the dense checkpoint's execution to correct sparse reasoning drift during autoregressive generation. This addresses a key failure mode that has limited sparse attention in reasoning-heavy tasks. |
| [Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages](http://arxiv.org/abs/2612.45210v1) | Raviraj Joshi | Evaluates 18 models on IndicQuest-v2 (3,471 parallel questions across 19 Indic languages) to test whether inference-time reasoning narrows the multilingual factual gap. The finding challenges assumptions that reasoning uniformly improves non-English accuracy. |
| [SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala](http://arxiv.org/abs/2612.45263v1) | Chamara Vishwajith, Kalupahana Kushan Sudheera, Dineth Jayakody | Presents a 32.85M-parameter decoder-only model trained from scratch using a compute-aware sizing heuristic for a low-resource language. It offers a reproducible template for language communities priced out of mainstream multilingual LLMs. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Reelvolve: Recursively Self-Evolving Code-Video Agents](http://arxiv.org/abs/2612.45391v1) | Merrick Lei, Yujia Zhang, Longbin Ji et al. | Tackles the dual failure modes of under-following and over-following in code-video agents through recursive self-evolution. This is central to making generative video pipelines controllable by symbolic scene programs. |
| [Constant Share: Compute-Optimal Recursive Self-Improvement](http://arxiv.org/abs/2612.45343v1) | Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad et al. | Provides a principled answer to when self-improving systems should stop improving and start deploying, based on hundreds of logged prompt-optimizer runs. This gives practitioners a budget-allocation rule for the improvement-vs-deployment tradeoff. |
| [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](http://arxiv.org/abs/2612.45306v1) | Sabrine Ennaji, Daria Smirnova, Maddie Gibbons et al. | Proposes bounding agent actions using evidence not selected by the agent itself, preventing capability-level-permitted but task-out-of-scope tool calls. This directly addresses adversarial manipulation and spontaneous overreach in deployed agents. |
| [The Cost of Autonomy for AI Agents with Hidden Errors](http://arxiv.org/abs/2612.45280v1) | Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik | Derives guarantees that total harm from an autonomous agent's undetected mistakes stays below a threshold with high probability. This provides a formal foundation for autonomy budgeting in high-stakes deployments. |
| [Decorum: Rule Evolution in Multi-Agent Forums](http://arxiv.org/abs/2612.45269v1) | Anthony Baez, Max Holschneider, Tawab Safi | Searches over organizational structures and evolving rules for teams of LLM agents in forum-style settings. This advances automated multi-agent system design beyond fixed topologies. |
| [Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](http://arxiv.org/abs/2612.45303v1) | Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy | Treats questions as predictions to guide evidence acquisition in multi-hop QA, using prediction-recorded-fact agreement as a signal. This offers a self-supervised mechanism for building symbolic world models from passages. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1) | Yilun Hua, Yoav Artzi | Presents a router that decides per-query whether a large teacher is needed, continuously updating the router and distilling into a small student. This operationalizes the autonomy-vs-learning tradeoff in online deployment. |
| [DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](http://arxiv.org/abs/2612.45354v1) | Jiakun Fan, Min Xiao, Jiahao Liu et al. | Restricts parallel speculative drafters to a retrieved KV subset rather than a local window, bounding cost without losing long-range context. This is a key enabler for speculative decoding at long sequence lengths. |
| [AcceleGrad#: Adaptive Geometry-Aware Acceleration](http://arxiv.org/abs/2612.45328v1) | Hanka Goralija, Francesco Tonin, Kimon Antonakopoulos et al. | Unifies online adaptivity, architecture-aware geometry, and acceleration in a single linear-coupling template. This systematizes a three-way design space that has largely been explored piecemeal. |
| [FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines](http://arxiv.org/abs/2612.45300v1) | Yifei Wu, Luping Wang, Jiyu Luo et al. | Enables local edits to schedulers, memory pools, and kernels without cold restarts that reload weights and recapture CUDA graphs. This removes a major throughput bottleneck for agent-driven optimization of serving stacks. |
| [Extracting a Bit More from Microscaling Formats](http://arxiv.org/abs/2612.45276v1) | Ian Colbert, Ryan Swann, Vage Egiazarian et al. | Introduces MXpand(4,6), a weight format that expands codeword choice within microscaling constraints. This preserves model quality at low precision, directly benefiting LLM serving memory and speed. |
| [Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games](http://arxiv.org/abs/2612.45316v1) | Xuheng Li, Qiwei Di, Qingyue Zhao et al. | Closes the gap to minimax optimality for computationally efficient RL in linear Markov games. This strengthens the theoretical foundation for multi-agent RL with function approximation. |
| [Efficient Agnostic Learning of DNFs with Queries](http://arxiv.org/abs/2612.45248v1) | Alexandru Gheorghiu | Improves the runtime for agnostically learning s-term DNFs with membership queries to n^{O(log n / log log n)}. This is a meaningful advance in a long-standing complexity question with implications for learning theory. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](http://arxiv.org/abs/2612.45348v1) | Yunqiao Yang, Yuhao Liu, Jiale Yuan et al. | Evaluates the full code-to-video pipeline including scene-program construction, not just video synthesis given a reference animation. This exposes a critical gap in benchmarks that assume the plan is provided. |
| [EvilBench: Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](http://arxiv.org/abs/2612.45258v1) | Xinping Lei, Kefan Yu, Jiajun Shi et al. | Measures whether red-team agents can translate technical compromise into concrete business outcomes like redirected payments. This raises the bar from capability demonstration to consequence-level evaluation. |
| [OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](http://arxiv.org/abs/2612.45239v1) | Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al. | Replaces the stop-and-wait half-duplex cycle with a unified model that stays responsive between requests. This is essential for robots that must perceive and act continuously in shared human environments. |
| [SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation](http://arxiv.org/abs/2612.45237v1) | Peijie Wang, Ming-Liang Zhang, Yinggao Wang et al. | Generates aligned diagram-solution pairs for solid geometry with verifiable symbolic solutions. This fills a data gap that has limited MLLMs on 3D spatial and mathematical reasoning. |
| [LARGE-TRE: Robot Task Planning with Behavior Trees through LLM Fine-Tuning and Genetic Programming](http://arxiv.org/abs/2612.45266v1) | Azizjon Kobilov, Peizhuo Yu, Jianglin Lan | Combines fine-tuned LLMs with genetic programming to produce behavior-tree plans for robots in unpredictable environments. This leverages the structure of behavior trees for verifiable, reactive execution. |
| [The Hate Detection Suite: A Dataset, Classifiers, Prompts, and API for Antisemitism Detection Online](http://arxiv.org/abs/2612.45229v1) | Adam Lehavi | Releases a complete stack—dataset, classifiers, prompts, and API—for antisemitism detection with subcategory coverage. This provides rare end-to-end infrastructure for a high-stakes, under-resourced detection problem. |
| [Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG](http://arxiv.org/abs/2612.45247v1) | Marawan Yakout, Tannistha Maiti | Profiles and reduces latency in a Rust-based hybrid RAG engine that routes between vector retrieval and SQL analytics. This provides actionable breakdowns of where hybrid RAG time is actually spent. |
| [Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space](http://arxiv.org/abs/2612.45361v1) | Winfried Ripken, Michael Plainer, Gregor Lied et al. | Shows that static MLFF datasets suffice to train flow maps that bypass sequential femtosecond integration. This could substantially accelerate molecular dynamics without sacrificing quantum-mechanical fidelity. |

---

## 3. Research Trend Signal

Three converging signals stand out. First, **self-improvement is maturing from aspiration to engineering discipline**: papers now ask when to stop improving (Constant Share), how to verify what was rewarded (RL Can Be Unscrambled), and how to iterate on production engines without costly restarts (FastRSI). Second, **evaluation is shifting from capability to consequence**: EvilBench measures business harm, CodeWorld-Bench measures the full pipeline rather than a provided plan, and paired audits reveal benchmark-accuracy divergence. Third, **efficiency research is increasingly about *where* computation lives**—CPU-resident adapters, retrieved KV subsets for speculative decoding, and expanded microscaling codewords all redistribute cost rather than simply compressing it. Together these suggest a field moving past "can it work" toward "can it be trusted, verified, and operated affordably at scale," with long-context memory utilization emerging as the next frontier.

---

## 4. Worth Deep Reading

1. **[RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded](http://arxiv.org/abs/2612.45376v1)** — This paper addresses a foundational trust problem: outsiders currently must take developers' word for what a model was rewarded for. Demonstrating that intermediate checkpoints encode a recoverable reward record has implications far beyond interpretability, touching on audit, regulation, and reproducibility. The methodology is likely to spawn a subfield of checkpoint forensics.

2. **[Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1)** — The finding that SFT raises joint success while *lowering* extracted-answer accuracy is a concrete, quantified warning against single-metric evaluation. The paired-audit methodology is simple enough to be widely adopted and should be required reading for anyone reporting fine-tuning results.

3. **[Constant Share: Compute-Optimal Recursive Self-Improvement](http://arxiv.org/abs/2612.45343v1)** — As recursive self-improvement moves from thought experiment to deployed practice, the question of when to stop improving and start deploying becomes economically decisive. Grounding the answer in hundreds of logged runs of real prompt optimizers (GEPA, HyperAgents) gives this paper unusual empirical weight for a resource-allocation question.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*