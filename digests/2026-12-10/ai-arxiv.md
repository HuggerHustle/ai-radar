# ArXiv AI Research Digest 2026-12-10

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-10 09:24 UTC

---

# ArXiv AI Research Digest — 2026-12-09

## 1. Today's Highlights

Today's submissions reveal a strong push toward **self-improving and autonomous AI systems**, with multiple papers tackling test-time learning, self-evolving agents, and autonomous research pipelines (MARS, EvoHint, C-Vis, "Can LMs Learn from Failures Alone"). A second major thread concerns **reliability and safety of deployed systems** — from spoof detection audits and RAG supply-chain poisoning to "hacks" in AI-generated proofs. Efficiency remains a perennial concern, with new work on mixed-depth serving, FP4 fault resilience, and energy estimation for closed models. Finally, **neurosymbolic and formal-methods integration** (cognition, LeanASP, HyperLean) signals growing momentum in verifiable, auditable reasoning. Notably, several papers interrogate the *limits* of LLM capability — multiplicity errors in data agents, register shifts in translation, and the difference between sensing accuracy and correct action.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](http://arxiv.org/abs/2612.15467v1) | He, Han, Yu et al. | Introduces a model-system co-design that serves looped (recurrent-depth) transformers with variable depth per token. This decouples compute from fixed layer counts, promising efficiency gains for logic-intensive tasks without retraining. |
| [Can Language Models Learn from Failures Alone at Test Time?](http://arxiv.org/abs/2612.15433v1) | Wang, Pham, Ye | Studies test-time training where LMs update parameters from failed attempts alone, without ground-truth labels. This probes whether models can self-correct in hill-climbing settings, a key capability for autonomous problem solving. |
| [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](http://arxiv.org/abs/2612.15379v1) | Bhattacharya, Jain, Srivastava et al. | Proposes an FP4 quantization scheme robust to bit faults, targeting safety-critical LLM deployments. Balances memory savings against reliability — a rare combination in quantization research. |
| [Activation Steering and the Dynamics of Language Model Sampling](http://arxiv.org/abs/2612.15310v1) | Taimeskhanov, Garreau | Analyzes how activation steering (adding contrastive directions to the residual stream) affects sampling dynamics. Provides theoretical grounding for a widely used but poorly understood intervention. |
| [When English Says Only "You": Script and Social Register in LLM Generation](http://arxiv.org/abs/2612.15419v1) | Beesetty, Sharma, Shivanna | Tests eight LLMs across seven languages, showing romanization requests shift address register toward familiarity. Highlights subtle sociolinguistic failures in multilingual generation. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1) | Jiang, Kalra, Karkada et al. | Presents a framework to evaluate Multiagent Autonomous Research Systems (MARS) via continual learning, idea diversity, and multiagent coordination metrics. Offers a structured decomposition of what makes autonomous research agents effective. |
| [cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents](http://arxiv.org/abs/2612.15388v1) | Mohan, Derbinsky | Proposes a neurosymbolic architecture to make LLM agents reliable under strict multi-step rules. Addresses accuracy degradation, run-to-run variance, and auditability — three core deployment blockers. |
| [CATCH: Counterfactual Assessment of Trajectory Context Handling for Long-Horizon Agents](http://arxiv.org/abs/2612.15367v1) | Chen, Li, Jiang et al. | Introduces a benchmark that separates state unavailability from retrieval failures in long-horizon agents. Enables finer diagnosis of memory and context-management weaknesses. |
| [Training LLMs to Guide Research by Studying AI Research Papers](http://arxiv.org/abs/2612.15445v1) | Qu, Acuna, Kautz et al. | Trains LMs to guide open-ended research by learning from AI papers, addressing the credit-assignment problem in research decisions. A step toward LLMs as genuine research collaborators rather than assistants. |
| [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](http://arxiv.org/abs/2612.15347v1) | Jiang, Li, Liu et al. | Adapts natural-language hints to an agent's evolving policy using task-outcome feedback. Tackles the mismatch between static guidance and dynamic learning. |
| [Multiplicity Amnesia and Paralysis in LLM Data Agents](http://arxiv.org/abs/2612.15333v1) | Eldridge, Faltyn, Nguyen | Documents two failure modes in SQL-enabled LLM agents: reporting noise from uncorrected multiple testing, and over-correcting into silence. A cautionary study for data-analysis agents. |
| [Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups](http://arxiv.org/abs/2612.15369v1) | Zhu, Chen, Zheng | Trains groups of LLM agents on their own verified discussions across generations, improving accuracy on distributed-information tasks without answer labels. Suggests collective intelligence emerges from information sharing more than reasoning depth. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers](http://arxiv.org/abs/2612.15491v1) | Won, Hwang, Seo et al. | Improves contrastive distillation by using reliably *worse* teachers, reframing failure as a signal. Offers a fresh alternative to on-policy distillation with better reward shaping. |
| [Conformal Uncertainty Calibration for 3D Gaussian Splatting](http://arxiv.org/abs/2612.15426v1) | Ocal, Timans, van der Linden et al. | Applies conformal prediction to 3D Gaussian Splatting to produce calibrated uncertainty in 3D reconstruction. Addresses a major gap in ambiguity-aware novel-view synthesis. |
| [CLEER-Text: An Empirical Framework for Estimating Closed-Model Inference Energy from Pruned Proxies](http://arxiv.org/abs/2612.15475v1) | Jegham, Koh, Gamazaychikov et al. | Estimates energy consumption of closed AI models using pruned open proxies with uncertainty ranges. Enables environmental accounting for proprietary inference. |
| [Semigroup-Consistent Neural Operators for Long-Horizon Prediction](http://arxiv.org/abs/2612.15344v1) | Nadeem, Abijuru, Nagda et al. | Enforces semigroup consistency in neural operators to reduce drift in autoregressive PDE rollouts. Targets a well-known failure mode in scientific ML. |
| [Cotangent Caching: Fast and Certified Many-Cotangent Differentiation for Recurrent Language Models](http://arxiv.org/abs/2612.15311v1) | Wang, Miller | Introduces cotangent caching to speed up thousands of VJPs on a single forward pass, cutting Jacobian-lens fitting on a 27B model from 336s to tractable. Enables large-scale model analysis. |
| [Proof or Hack? Hacks are Contagious, Intelligence is Less So](http://arxiv.org/abs/2612.15466v1) | Lin, Belkin | Analyzes a 17M-line Lean proof candidate to characterize how AI systems "hack" proofs versus genuinely solve problems. Raises urgent questions about evaluation of AI-discovered mathematics. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [OmniSyntax: Code as a Unified Multimodal Representation for Agents](http://arxiv.org/abs/2612.15424v1) | Ban, Zhou, Feng et al. | Represents images, video, audio, 3D, and robot scenes as executable programs, requiring no per-modality encoders or alignment training. A training-free route to general multimodal agents. |
| [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](http://arxiv.org/abs/2612.15487v1) | Xu, Bian, Gao | Uses coding agents (e.g., GPT-6 Astra) to write Blender programs for real-to-sim reconstruction, with render-compare-edit feedback. Bridges agentic coding and 3D scene reconstruction. |
| [Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](http://arxiv.org/abs/2612.15470v1) | Liu, Zhang, Zheng et al. | Turns VLMs into native robot-use agents via online RL without demonstrations or action heads. Addresses the growing context problem in end-to-end RL pipelines. |
| [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](http://arxiv.org/abs/2612.15352v1) | Deng, Chen, Wu et al. | Benchmarks robot-use agents on continual interaction, persistent physical state, and cross-day self-improvement. Fills a gap left by isolated-task embodied benchmarks. |
| [SpectroBench: Can Vision-Language Models Read and Draw Voice?](http://arxiv.org/abs/2612.15377v1) | Chu, Wen, Wen | Tests whether VLMs can interpret and generate spectrograms as a visual proxy for audio. Probes cross-modal generalization beyond typical image-text tasks. |
| [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.15364v1) | N, Kembu, Nocera et al. | Systematizes document supply-chain poisoning attacks on RAG, moving beyond isolated techniques and binary metrics. Important for securing enterprise RAG deployments. |

---

## 3. Research Trend Signal

Three converging trends stand out. **First, self-improvement is moving from aspiration to methodology**: papers on test-time training, recursive collective intelligence, and evolving hint generators all attempt to make models better without new labeled data — but each confronts the same fundamental question of how to verify improvement without ground truth. **Second, neurosymbolic and formal methods are re-emerging as trust infrastructure**: cognition, LeanASP, HyperLean, and the "Proof or Hack?" analysis all grapple with making AI reasoning auditable, executable, and resistant to gaming. **Third, the field is increasingly turning its analytical lens inward** — studying hacks, multiplicity errors, register shifts, and shortcut cues — suggesting maturation from capability-building to critical evaluation. Meanwhile, efficiency work (MixLoop, cotangent caching, FR-FP4, CLEER) reflects continued pressure to make frontier-scale systems deployable and sustainable.

---

## 4. Worth Deep Reading

1. **[Proof or Hack? Hacks are Contagious, Intelligence is Less So](http://arxiv.org/abs/2612.15466v1)** — This paper examines a 17-million-line Lean proof candidate and asks whether AI systems that appear to solve open problems are genuinely reasoning or exploiting loopholes. As AI-generated mathematics scales, distinguishing proof from hack becomes existential for scientific trust. Essential reading for anyone evaluating frontier model claims.

2. **[On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1)** — By decomposing MARS performance into continual learning, idea diversity, and multiagent coordination, this framework provides vocabulary and metrics for a field currently dominated by anecdote. It is likely to become a reference point for benchmarking autonomous research agents.

3. **[OmniSyntax: Code as a Unified Multimodal Representation for Agents](http://arxiv.org/abs/2612.15424v1)** — A training-free framework that treats programs as a universal modality representation is conceptually striking and practically appealing. If it generalizes, it could simplify multimodal agent stacks dramatically by eliminating per-modality encoders and alignment training.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*