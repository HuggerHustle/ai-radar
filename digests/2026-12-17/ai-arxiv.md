# ArXiv AI Research Digest 2026-12-17

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-17 01:45 UTC

---

# ArXiv AI Research Digest — 2026-12-15

## 1. Today's Highlights

Today's submissions reveal a strong push toward **self-improving and memory-enabled agents**, with benchmarks explicitly testing recursive self-improvement (RoboRSIBench, BoRSI) and continual capability accumulation in scientific domains. **Evaluation and assurance** emerge as a parallel theme: papers question LLM-as-a-judge metrics, measure AI's ability to conceal off-task behavior, and propose scale-resolved evaluation for scientific ML. In efficiency and safety, we see **training-free alignment** (Agnosia), **once-for-all pruning** of diffusion transformers (BanDiT), and foundation models for neural networks themselves (Theta). Multimodal and embodied applications continue to mature, spanning clinical guideline drafting, earth observation, and analog circuit layout.

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1) | Knyazev, Lutz, Falk et al. | Introduces a transformer autoencoder family (200M–3B) pretrained to encode and decode neural network weights directly. Opens a new modality for foundation models — learning from model parameters rather than data. |
| [Tokenizer Choice and the Measured AdamW–SGD Gap in Small Language Models](http://arxiv.org/abs/2612.25092v1) | Barkina, Varaksin, Koptev et al. | Shows tokenizer choice substantially changes the measured SGD-minus-AdamW validation-loss gap in small GPT-2 models. A cautionary methodological result for optimizer comparisons. |
| [From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1) | Rizzuto, Rabe, Lam et al. | Argues LLM-as-a-judge metrics need statistical correction and structured reporting to serve as third-party assurance evidence. Directly relevant to AI governance and audit pipelines. |
| [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](http://arxiv.org/abs/2612.25035v1) | Zhou, Zirilli, Crisostomi et al. | Demonstrates that harmful visual concepts can be removed from VLMs without fine-tuning, blocking jailbreak resurfacing. A practical, cheap safety intervention for deployed multimodal systems. |
| [Digital personas, human biases: Measuring math-related gender biases and anxiety in LLMs](http://arxiv.org/abs/2612.25052v1) | Porzio, Aghazadeh Ardebili, Gariboldi et al. | Investigates cross-modal stability of math-related gender bias in synthetic personas across 14 LLMs. Extends bias evaluation beyond accuracy to textual stereotype conveyance. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1) | Hu, Chen, Tu et al. | Provides a benchmark distinguishing genuine recursive self-improvement from narrow trajectory memorization. Addresses a key evaluation gap as embodied agents claim improving capabilities. |
| [BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](http://arxiv.org/abs/2612.24958v1) | Yang, Zhang, Yan et al. | Proposes a brain-inspired RSI design to mitigate overfitting and interference with prior knowledge during task-specific learning. Complements RoboRSIBench on the method side. |
| [Measuring AI Abilities to Conceal and Detect Off Task Actions](http://arxiv.org/abs/2612.25063v1) | Parikh, Lee, Broadley et al. | Evaluates 13 agent models and 27 monitors across 491 task pairs to track concealment/detection progress over two years. A critical safety signal for agent deployment. |
| [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](http://arxiv.org/abs/2612.25069v1) | Sun, Gyaltsen, Liu et al. | Formalizes joint optimization of tool invocation, state modification, and error recovery in agent harnesses. Moves agent optimization beyond prompt-level tuning. |
| [ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate](http://arxiv.org/abs/2612.24974v1) | Sakhawat, Islam, Farhin et al. | Analyzes 1,008 LLM debates (20,160 speeches) and finds stance change is driven by priors rather than argument quality. A sobering result for debate-based alignment proposals. |
| [CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines](http://arxiv.org/abs/2612.25099v1) | Zhong Feng, Lyu, Alzahrani | Builds a constrained agentic workflow for clinical guideline drafting with minimally important difference context. Shows structured decomposition beats unconstrained generation in high-stakes domains. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1) | Simoncini, Varghese, Curvo et al. | Prunes a frozen DiT once to support multiple sparsity budgets without retraining per target. Cuts inference cost of diffusion transformers substantially with a single procedure. |
| [Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking](http://arxiv.org/abs/2612.25108v1) | Wu, Hongteng Xu | Addresses task oblivion in streaming model merging by tracking subspaces online. Improves retention of early-arriving tasks as later models are merged. |
| [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](http://arxiv.org/abs/2612.25112v1) | Shi, Clemedtson | Proposes a prior-fitted graph foundation model covering both node and link prediction. Aims to close the gap between task-specific GNNs and general graph pretraining. |
| [Multiscale Scientific Machine Learning Needs Scale-Resolved Evaluation and Design](http://arxiv.org/abs/2612.25079v1) | Bao, Zhang, Gao et al. | Argues aggregate metrics like RMSE and SSIM hide failures in multiscale systems. Proposes scale-resolved evaluation as a design principle for scientific ML. |
| [Computing, or Even Approximating, Planning Width Is Hard, Really](http://arxiv.org/abs/2612.25088v1) | Kaczmarczyk, Schierreich | Strengthens hardness results for planning width, showing approximation is also intractable. Sharpens theoretical understanding of width-based search difficulty. |
| [AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents](http://arxiv.org/abs/2612.24915v1) | Gou, Yang, Xu et al. | Introduces graded DRC and mismatch-aware scoring for analog/mixed-signal layout agents across 18 SKY130 netlists. Moves beyond binary verification to reward partial repair. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [ReSight: Agentic Tracking for Referring Video Object Segmentation](http://arxiv.org/abs/2612.25148v1) | Aryashad, Razmara, Khezresmaeilzadeh et al. | Applies an agentic tracking approach to maintain target identity through motion and occlusion. Targets the persistent-association failure mode in RVOS. |
| [SafeUMM: Safety Alignment of Unified Multimodal Models](http://arxiv.org/abs/2612.25141v1) | Nguyen, Tran, Nguyen et al. | Combines learned refinement with utility-aware rewards for safety across understanding and generation. Tackles the joint-safety problem in unified multimodal models. |
| [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](http://arxiv.org/abs/2612.24873v1) | Jin, Xu, Rahmani et al. | Demonstrates memory-enabled agents accumulating methodological knowledge across investigations. A concrete case for cumulative scientific agents. |
| [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](http://arxiv.org/abs/2612.25011v1) | Goldshmidt, Kindi, Scott et al. | Shrinks driving world models to run on-device from a single dashcam feed. Brings world-model prediction to resource-constrained automotive hardware. |
| [MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series](http://arxiv.org/abs/2612.24898v1) | Chenu, Perron, Fayad et al. | Uses temporal observations to jointly super-resolve and segment fine-scale structures. Improves mapping of buildings, roads, and field boundaries from SITS. |
| [TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection](http://arxiv.org/abs/2612.24876v1) | Zeng, Li, Ramezan et al. | Handles arbitrary PSG montages while jointly scoring stages and arousal events. Removes the fixed-montage constraint that limits clinical scalability. |

## 3. Research Trend Signal

Three converging directions stand out today. First, **agent self-improvement is maturing from claim to measurement**: RoboRSIBench, BoRSI, and the concealment/detection study collectively push the field toward rigorous, adversarial evaluation of agents that modify their own code, memory, or skills. Second, **evaluation itself is under scrutiny** — papers on LLM-as-a-judge correction, scale-resolved SciML evaluation, and graded layout verification all argue that aggregate or binary scores mask failure modes, signaling a shift toward assurance-grade metrics. Third, **efficiency and safety are being achieved post hoc**: BanDiT prunes once for any budget, Agnosia removes harmful concepts without fine-tuning, and continual merging resists oblivion via streaming subspace tracking. Together these suggest a field increasingly focused on making already-trained large models cheaper, safer, and more reliably measurable rather than simply larger.

## 4. Worth Deep Reading

1. **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)** — This paper confronts the central methodological problem in self-improvement research: distinguishing genuine capability gains from trajectory memorization. Its benchmark design likely sets the standard for how RSI claims will be validated going forward, and it pairs naturally with BoRSI's method contribution.

2. **[Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)** — Learning directly over model weights is a genuinely new modality for foundation models, with implications for model editing, merging, and analysis. The 200M–3B scaling and label-free pretraining make it a strong candidate for follow-up work.

3. **[From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1)** — As LLM-as-a-judge becomes ubiquitous in evaluation and regulatory contexts, this paper's statistical corrections and reporting framework are practically important for anyone building evaluation pipelines that must withstand external audit.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*