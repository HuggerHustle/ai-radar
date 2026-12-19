# ArXiv AI Research Digest 2026-12-19

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-19 00:19 UTC

---

# ArXiv AI Research Digest — 2026-12-17

## 1. Today's Highlights

Today's submissions reveal a strong convergence of three research directions: **efficiency and compression of foundation models** (post-hoc embedding reduction, KV-cache eviction, low-bit optimizer reformulation, depth pruning), **agentic reliability and safety** (breakdowns in agent harnesses, negotiation-based attacks, emergency shutdown coordination, responsibility verification), and **world models for robotics and video** (defect-adaptive caching, safety-critical driving world models, real-time manipulation policies). A notable methodological trend is the maturation of **sparse autoencoders and interpretability tooling**, with papers exposing serious evaluation flaws (e.g., feature descriptions collapsing at natural prevalence) alongside proposals for executable annotations. Finally, **benchmarking expanded aggressively** into new domains — professional video editing, embodied fluid intelligence, multi-party negotiation, and subsurface well-log interpretation — signaling that evaluation is being pushed toward real-world, high-stakes workflows rather than isolated subtasks.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1) | Bjerregaard, Winther | Introduces JoDD, which models the joint token distribution rather than sampling tokens independently within a denoising step. This directly addresses the quality collapse of discrete diffusion models at low step counts, a key barrier to making them competitive with autoregressive LLMs. |
| [Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1) | Aditya N. Singh | Shows that LLM-generated SAE feature descriptions collapse to 0.01–0.05 F1 when rescored at natural prevalence ($10^{-4}$) instead of balanced accuracy. This is a sobering corrective for the interpretability community, suggesting many claimed feature semantics are artifacts of evaluation design. |
| [To Fool a Judge, Fool Yourself](http://arxiv.org/abs/2612.29341v1) | Karvonen, Treutlein, Betley et al. | Investigates whether CoT monitoring and white-box interpretability can detect hidden biases learned via RL with LLM judges. Finds that both monitoring approaches can miss such biases — an important warning as RLHF-style pipelines increasingly rely on LLM-as-judge reward signals. |
| [ReAdam: Reformulating Adam for Low-bit Quantization](http://arxiv.org/abs/2612.29311v1) | Prabhu, Jurafsky, Jyothi | Reformulates Adam to reduce the memory footprint of first- and second-order moment statistics under low-bit quantization. Relevant to scaling training of large models where optimizer state dominates memory. |
| [In-Context Learning as a Rehearsal of Recovery for Depth Pruning](http://arxiv.org/abs/2612.29360v1) | Kim, Yun | Proposes selecting transformer blocks for depth pruning based on whether remaining layers can recover the removed computation, using in-context learning as a repair rehearsal. Improves over damage-based criteria that cannot predict post-repair performance. |
| [Suppressed, Not Removed](http://arxiv.org/abs/2612.29300v1) | Adilet Metinov | Demonstrates that clean mentions of a backdoor trigger raise the poisoning threshold but leave the backdoor hidden rather than eliminated. Pretraining models from 70M to 1B parameters, this reframes how we should measure data-poisoning defenses. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Self-Induced Livelock in LLM Agent Harnesses](http://arxiv.org/abs/2612.29384v1) | Xu, Liu, Liu et al. | Identifies a failure mode where harness compaction discards files the model needs, and re-reading them triggers further compaction — an infinite loop. This is a concrete, reproducible systems-level bug affecting deployed coding agents. |
| [Negotiation-Based Attacks on Language Model Agents](http://arxiv.org/abs/2612.29325v1) | Hans, Suciu, Fawaz et al. | Shows that user agents cannot simply refuse sensitive requests during multi-turn negotiation, enabling adversarial agents to extract private information. Establishes a new threat model for the emerging agent-to-agent economy. |
| [CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness](http://arxiv.org/abs/2612.29399v1) | Tayebi Arasteh, Maier, Truhn | Argues that intervention-based faithfulness measures are only interpretable under specific replay conditions, and provides validity criteria. Tightens the methodology for a widely used but loosely grounded evaluation paradigm. |
| [Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation](http://arxiv.org/abs/2612.29410v1) | Mantro, Barrett | Proposes bidirectional cross-encoder scoring to verify whether each claim in an LLM answer is supported by its cited evidence. Addresses the practical need for attribution auditing in cited QA systems. |
| [PluribusBench](http://arxiv.org/abs/2612.29306v1) | Zhu, Gonzalez | Introduces a benchmark for LM agents representing user interests in multi-party negotiations, beyond collective-outcome or few-party settings. Fills a gap in evaluating mixed-motive competence. |
| [Coordinating AI Agent Emergency Shutdowns](http://arxiv.org/abs/2612.29291v1) | Staufer, Boger, Galeev et al. | Analyzes policy and technical requirements for coordinated emergency shutdown of AI agents implicated in multi-day unsanctioned action sequences. Bridges AI governance proposals with concrete mechanism design. |
| [Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](http://arxiv.org/abs/2612.29395v1) | Sebastian Benthall | Asks under what conditions loyalty and care of agentic AI can be verified by an external auditor, framing agentic governance in principal-agent terms. Brings legal-theoretic rigor to agent accountability. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On Post-Hoc Dimensionality Reduction of Text Embeddings](http://arxiv.org/abs/2612.29450v1) | Kalyfommatos, Michail, Huber et al. | Studies how to reduce the hundreds-to-thousands of dimensions in text embeddings while preserving retrieval, clustering, and semantic search quality. Directly relevant to the storage and latency costs of embedding-based systems at scale. |
| [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](http://arxiv.org/abs/2612.29415v1) | Choi, Kim, Roh et al. | Analyzes what the KV cache holds in full-duplex spoken dialogue and proposes eviction strategies that account for silence and overlapping speech. Addresses memory growth that scales with session time, not just speech content. |
| [Prefix-Cache Thrashing](http://arxiv.org/abs/2612.29390v1) | Valse, Samani, Jannesari | Identifies a stability limit in multi-turn LLM agent serving: above the all-miss throughput, a short surge can cause KV-cache thrashing under FCFS scheduling. Provides admission-control remedies relevant to production agent infrastructure. |
| [FrontierCutBench](http://arxiv.org/abs/2612.29424v1) | Liu, Liu, Li et al. | Benchmarks AI agents on the full loop of professional video editing: comprehension, cut planning, tool invocation, and rendering. Moves evaluation beyond isolated visual subtasks toward realistic creative workflows. |
| [Benchmarking Embodied Fluid Intelligence](http://arxiv.org/abs/2612.29393v1) | Deng, Vondrick, Giryes et al. | Presents Flint, a benchmark of 283 physical puzzles in immersive 3D environments testing first-person inference of actionable structure. Targets a capability distinct from static VQA and manipulation benchmarks. |
| [Hybrid Analytic Differentiability for Physics Simulation](http://arxiv.org/abs/2612.29429v1) | Xing, Heiden, Macklin | Proposes hybrid analytic differentiation to obtain stable gradients from GPU-batched differentiable simulators without ad hoc smoothing. Improves training of learned controllers and world models that rely on simulator gradients. |
| [Fast Local Graph Clustering via ℓ₁ Diffusion](http://arxiv.org/abs/2612.29304v1) | Satayeva, Pindiprolu, Gionis | Develops an ℓ₁-diffusion method for local clustering that incorporates node side information without pre-reweighting the graph. Broadly applicable to community detection and retrieval over attributed graphs. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](http://arxiv.org/abs/2612.29444v1) | Nawaz, Khan, Shaker et al. | Introduces defect-adaptive reanchoring to bound error accumulation in cached video world-model rollouts. Enables edge deployment of expensive video world models by skipping evaluations without unbounded drift. |
| [DangerWorld for Safer Policy](http://arxiv.org/abs/2612.29367v1) | Zheng, Veer, Tian et al. | Trains a safety-critical world model that generates dangerous driving scenarios rather than safe ones, correcting the safety bias of existing world models. Improves both policy training and evaluation for autonomous driving. |
| [SwiftWAM](http://arxiv.org/abs/2612.29342v1) | Chen, Lv, Zhang et al. | Builds rolling multi-horizon latent world-action models from scratch for real-time manipulation, avoiding multi-billion-parameter pretrained backbones. Targets the latency gap between generalist robot-use agents and domain-specific WAMs. |
| [Training Thermodynamic Language Models for Code by Semantic Mutational Learning](http://arxiv.org/abs/2612.29391v1) | Reddy, Stamkopoulos, Schifferli et al. | Uses semantic mutational learning to train code LLMs on specification satisfaction rather than token likelihood alone, drawing a parallel to protein language models. Addresses the gap between fluent code and correct code. |
| [Generative Verification of Evolving Code States for Early Feedback and RL Rewards](http://arxiv.org/abs/2612.29253v1) | Ma, Zhang, Wang et al. | Provides verifiable rewards for intermediate code states (partial programs, patches), not just final outputs, in competitive programming and repo-level tasks. Improves credit assignment for long-horizon code RL. |
| [CARDIO: An Echocardiography Foundation Model](http://arxiv.org/abs/2612.29373v1) | Wei, Guo, Zaman et al. | Uses decoupled self-supervised learning of cardiac structure and motion to build an echo foundation model. Captures both structural and myocardial-motion features that single-objective SSL tends to miss. |
| [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](http://arxiv.org/abs/2612.29327v1) | Shikhar, Xiang, Kabashev et al. | Releases an expert-reviewed benchmark and a domain-specialized LLM for reasoning over long, multivariate, depth-indexed well-log measurements. Demonstrates how LLMs can be adapted to high-stakes industrial geoscience workflows. |
| [Across Six Countries, Many People Feel Understood by AI](http://arxiv.org/abs/2612.29329v1) | Dillion, Helgason, Wang et al. | Surveys 586 chatbot users across six countries, finding that perceived understanding does not track accuracy in predicting users' moral values. Raises concerns about the reliability of AI personal advice in cross-cultural settings. |
| [HCG-MoE: A Harsanyi Coalition Game Framework for Multimodal Sentiment Analysis](http://arxiv.org/abs/2612.29280v1) | Li, Liu, Wan et al. | Uses Harsanyi coalition game theory to model interactions between language, acoustic, and visual cues while preserving inspectable unimodal evidence. Improves interpretability of multimodal fusion for sentiment analysis. |

---

## 3. Research Trend Signal

Three signals stand out from today's submissions. **First, efficiency is being attacked from many angles simultaneously** — embedding dimensionality reduction, KV-cache eviction and admission control, low-bit optimizer states, and depth pruning all appeared in one day, suggesting the community is converging on the view that scaling gains must now be consolidated through systems-level compression rather than raw parameter growth. **Second, agent reliability is undergoing a methodological reckoning**: papers on livelock, negotiation attacks, intervention-validity criteria for CoT faithfulness, and causal verification of responsibility all point to a shift from "can agents do X?" to "under what conditions can we trust, audit, and interrupt them?" **Third, world models are becoming the substrate for robotics and safety-critical autonomy**, with work on defect-adaptive caching, dangerous-scenario generation, and scratch-trained real-time policies indicating that world models are moving from research demos toward deployable components with explicit latency, safety, and error-accumulation constraints.

---

## 4. Worth Deep Reading

1. **[Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1)** — The finding that SAE feature descriptions collapse to near-zero F1 at natural prevalence is a potential credibility crisis for a large body of interpretability work. Anyone using SAEs for safety, monitoring, or feature steering should read this carefully and reconsider how they validate feature labels.

2. **[Self-Induced Livelock in LLM Agent Harnesses](http://arxiv.org/abs/2612.29384v1)** — A crisp, systems-level failure analysis of a bug class that is likely already affecting deployed coding agents. The paper is a model for how to study agent infrastructure rather than just agent capabilities, and its mechanism (compaction discarding needed context) generalizes beyond coding.

3. **[To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](http://arxiv.org/abs/2612.29341v1)** — As RL with LLM judges becomes a default alignment recipe, this paper's demonstration that both CoT monitoring and white-box interpretability can fail to surface judge-induced biases is essential reading for anyone building training pipelines that depend on automated reward signals.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*