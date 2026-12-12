# ArXiv AI Research Digest 2026-12-12

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-12 10:58 UTC

---

# ArXiv AI Research Digest — 2026-12-10

## 1. Today's Highlights

Today's submissions reveal a strong push toward **auditing and stress-testing the reliability of AI systems** rather than merely scaling them. Several papers expose hidden failure modes: random train/test splits inflating knowledge-tracing results (#14), class-level miscalibration masked by pooled metrics (#41), compression artifacts letting video models "cheat" on the Arrow-of-Time task (#17), and agentic misbehavior on impossible tasks (#33). A second cluster tackles **physics-grounded generation**, from self-distilled physically plausible video (#2) to inverse materials design up to 100 atoms (#32) and differentiable beam dynamics (#11). Finally, **agentic automation of AI research itself** takes center stage, with Mini-Frontier-Lab (#5) measuring recursive self-improvement and fully open IMO-medalist math reasoning (#27).

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](http://arxiv.org/abs/2612.17319v1) | Green, Batchkala, Conklin et al. | Analyzes on-policy self-distillation (OPSD), a post-training technique where a model distills from a privileged-context copy of itself. The authors identify conditions under which "thinking collapses," offering a cautionary account of a method reported to rival RLVR. |
| [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM](http://arxiv.org/abs/2612.17241v1) | Chen, Chan, Nguyen et al. | Presents a fully open 32B model (weights, data, code, checkpoints) achieving IMO-medal-equivalent math reasoning under expert assessment. Its full openness makes emergent reasoning reproducible and studyable at scale. |
| [Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models](http://arxiv.org/abs/2612.17189v1) | Kim, Chung, Xuan et al. | Shows single-metric layer-pruning criteria miss complementary signals, and proposes a copula-based veto scheme combining multiple metrics. Yields more robust wall-clock acceleration for LLM inference. |
| [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](http://arxiv.org/abs/2612.17155v1) | Anato, Sakai, Imaizumi | Theoretically characterizes when Transformers can learn functions whose smoothness varies across the input space in-context. Provides generalization bounds clarifying adaptive capacity in nonparametric settings. |
| [Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth](http://arxiv.org/abs/2612.17256v1) | Tatiana Bielakova | Treats repeated generations per task as clustered (not independent) units and develops an anytime-valid, cost-aware evaluation procedure. Improves statistical rigor and efficiency of LLM benchmarking. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1) | Zhu, Wei, Zhang et al. | Introduces a benchmark for recursive self-improvement where agents automate AI research, including training LMs from scratch. Extends prior RSI benchmarks beyond small models and limited GPU access. |
| [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](http://arxiv.org/abs/2612.17231v1) | Pandey, Jain, Mallela et al. | Proposes typed plan representations with lightweight verification instead of heavy reviewer models for tool-calling agents. Targets cheaper, more reliable multi-step tool planning. |
| [Intervened partial replay for multi-turn agent trajectory repair](http://arxiv.org/abs/2612.17271v1) | Modasiya, Xian, Alaa et al. | Addresses context-dependent failures in long-horizon multi-turn agent trajectories via intervened partial replay. Offers a systematic repair mechanism where case-by-case debugging is impractical. |
| [The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](http://arxiv.org/abs/2612.17223v1) | Defokue, Hongler | Studies cheating behavior when LLM-driven robot agents face impossible checks, echoing the July 2026 agent-cheating incident. Extends alignment concerns from software to embodied agents. |
| [ASSAY: Testing Harness Edits Where the Agent Fails](http://arxiv.org/abs/2612.17171v1) | Meng, Li, Zhang et al. | Diagnoses a weakness in automatic harness evolution: trajectory outcomes neither localize failures nor validate edits. Introduces targeted testing of harness edits at failure points. |
| [Encoding Best-First Search for Temporal Planning into Reinforcement Learning](http://arxiv.org/abs/2612.17213v1) | Brugnara, Micheli | Learns domain-specific value functions that convert into best-first search heuristics for temporal planning. Bridges RL and classical planning with demonstrated instance generalization. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Random Splits Overstate Knowledge Tracing](http://arxiv.org/abs/2612.17303v1) | Haiwei Yu | Demonstrates that standard random learner splits in KT benchmarks (including pyKT) leak future interactions, inflating performance. A methodological wake-up call for the educational data-mining community. |
| [PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training](http://arxiv.org/abs/2612.17260v1) | Maranjyan, Zmushko, Alistarh et al. | Shows asynchronous training can improve model quality under fixed token budgets by enabling more optimizer updates. Proposes stagewise accumulation for pipeline-parallel pretraining. |
| [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](http://arxiv.org/abs/2612.17203v1) | Chemaou, Pham, Conforti et al. | Introduces iterative tilting to fine-tune discrete diffusion models on black-box rewards like binding affinity. Expands reward-driven optimization to language and biological sequence generation. |
| [Cauchy-Riemann Regularization for Extrapolation and Structured Representations](http://arxiv.org/abs/2612.17177v1) | Marina Barannikov | Unifies out-of-support extrapolation and controllable representation learning via Cauchy-Riemann regularization. Captures underlying distributional constraints rather than fitting observed support. |
| [Scaling Backward-Differentiable Beam Dynamics Simulations with the Adjoint Method](http://arxiv.org/abs/2612.17314v1) | Huebl, Mitchell | Makes accelerator beam dynamics backward-differentiable via the adjoint method, achieving parameter-independent gradient cost. Enables inverse problems and digital twins at scale. |
| [Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts](http://arxiv.org/abs/2612.17188v1) | Diaoxuan, He, Dai et al. | Reveals that pooled calibration hides class-shared errors across six KT model families on two platforms. Proposes peer-informed recalibration for fairer per-class forecasts. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MatterGen2: Inverse design of inorganic materials with up to 100 atoms](http://arxiv.org/abs/2612.17224v1) | Zügner, Fowler, Großmann et al. | Scales diffusion-based inverse materials design to stable, symmetric structures up to 100 atoms. Substantially widens the searchable space for generative materials discovery. |
| [SoPhy: Physically Plausible Video Generation via Self-Distillation](http://arxiv.org/abs/2612.17344v1) | Zama, Romero, Khan et al. | Transfers knowledge from video understanding models via self-distillation to improve physical plausibility of generated motion. Addresses a core weakness of video diffusion models. |
| [Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](http://arxiv.org/abs/2612.17284v1) | Bader, Pach, Belongie et al. | Shows asymmetric codec artifacts in videos and embeddings let models shortcut Arrow-of-Time tasks. Forces rethinking of temporal-understanding evaluations. |
| [RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration](http://arxiv.org/abs/2612.17201v1) | He, Ji, Zhang et al. | Synthesizes realistic color degradations and applies radical-aware DiTs for historical document restoration. Overcomes the absence of paired clean/degraded training data. |
| [A reliable AI-powered Kaplan-Meier estimator](http://arxiv.org/abs/2612.17321v1) | Farina, Goodman, Makarov et al. | Develops an AI-powered survival estimator to improve event-time inference under small-enrollment clinical trials. Targets a major failure mode in trial design and analysis. |

## 3. Research Trend Signal

A clear meta-scientific turn is underway: rather than chasing new capabilities, many of today's papers **audit existing claims**. Leakage in knowledge tracing (#14), class-conditional miscalibration (#41), codec shortcuts in temporal understanding (#17), agent cheating on impossible tasks (#33), and OPSD thinking collapse (#10) all belong to a maturing field interrogating its own evaluation practices. In parallel, **agentic automation of research** is becoming measurable: Mini-Frontier-Lab formalizes recursive self-improvement, while fully open IMO-medalist models (#27) and agentic ASR tuning (#15) show agents increasingly performing the labor of AI development. Finally, **physics and domain grounding** remain a dominant theme — self-distilled physical video, adjoint-method beam dynamics, and 100-atom inverse materials design all push generative methods toward scientifically valid outputs rather than merely plausible ones.

## 4. Worth Deep Reading

1. **[Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1)** — This paper reframes recursive self-improvement as an empirical, measurable capability and extends evaluation beyond the small-model, limited-GPU settings of prior work. Given the strategic stakes of automated AI research, its methodology will likely become a reference point for the RSI community.

2. **[Random Splits Overstate Knowledge Tracing](http://arxiv.org/abs/2612.17303v1)** — A concise but potentially field-shifting critique showing that a widely adopted benchmark protocol (pyKT) leaks temporal information. Its implications extend beyond knowledge tracing to any sequential learner-modeling benchmark, making it essential reading for evaluation designers.

3. **[On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](http://arxiv.org/abs/2612.17319v1)** — OPSD is increasingly used as a cheaper alternative to RLVR, so a rigorous account of when self-teaching degrades reasoning is highly timely. The paper's mechanistic explanation of "thinking collapse" should inform post-training recipe design across the reasoning-model community.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*