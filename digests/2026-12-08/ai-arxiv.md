# ArXiv AI Research Digest 2026-12-08

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-08 07:03 UTC

---

# ArXiv AI Research Digest — 2026-12-07

## 1. Today's Highlights

Today's submissions reveal a strong push toward **efficiency and controllability** across the AI stack: FP8 training is being extended to sensitive multitask RL, token-efficient reasoning gains native fine-grained control, and visual token pruning becomes training-free. A second major thread concerns **trustworthiness and verification**, with papers on extracting GPT-2's full parameters, repairing uncertain reasoning step dependencies, and auditing agent tool-integration contracts that silently convert failures into successes. **Agentic memory and long-horizon learning** also feature prominently through the new DejaVuBench, while **scientific and multimodal applications** — from RANS turbulence modeling to mmWave RIS allocation and NFL world models — show foundation-model techniques diffusing into specialized domains.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [CoSR: Memory-Efficient FP8 Training for Multitask Reinforcement Learning](http://arxiv.org/abs/2612.10972v1) | Yuliang Cai, Qiyang Zhou, Yuanjian Wu et al. | Introduces memory-efficient FP8 training tailored to multitask RL, addressing the instability caused by bootstrapping, nonstationary targets, and policy-data feedback loops. Matters because low-precision training has been largely unsafe for RL, and this opens the door to cheaper large-scale RL post-training. |
| [Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs](http://arxiv.org/abs/2612.10965v1) | Weiyang Huang, Xuefeng Bai, Kehai Chen et al. | Reveals and exploits native fine-grained controllability of reasoning effort in LLMs/MLLMs without extra post-training or supervision construction. Enables dynamic reasoning budgets that cut token cost while matching task difficulty. |
| [Full-parameter Extraction of GPT-2](http://arxiv.org/abs/2612.10948v1) | Shi Tang, Sunan Wang | Extracts all 124M parameters of GPT-2 small using ~7.5×10⁸ queries in about 15 hours on a single A100. A stark demonstration of model-stealing risk that raises the bar for deployment security of hosted models. |
| [JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](http://arxiv.org/abs/2612.10937v1) | Chao Li, Yong Guan, Yingying Yu et al. | Casts LLM-judge weighting as a portfolio optimization problem, where each judge's return is correctness minus chance level. Provides a principled alternative to equal or accuracy-based weighting for scalable annotation pipelines. |
| [When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches](http://arxiv.org/abs/2612.10927v1) | Yanxi Xu, Geng-Ming Jiang | Studies how stale momentum under the Muon optimizer causes avoidable forgetting when pretraining data mixtures change at stage boundaries. Offers practical insight for staged pretraining schedules used in most frontier LLMs. |
| [Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning via Spectral-Block Parameterized Quantum Circuits](http://arxiv.org/abs/2612.10917v1) | Zhaoqun Sun, Ningyi Xie, Jinshan Zhang et al. | Proposes a spectral PEFT method that uses parameterized quantum circuits to cover spectral structure while keeping the trainable budget small. A notable bridge between quantum computing and efficient LLM adaptation. |
| [PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](http://arxiv.org/abs/2612.10880v1) | Yushan Wei, Yimeng Chen, Jen-tse Huang et al. | Introduces a benchmark for emotional framing in LLM-generated long-form news. Important as LLMs increasingly mediate journalism and recommendation, where emotional slant shapes public perception. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](http://arxiv.org/abs/2612.10884v1) | Dongyang Fan, Alex Gronskiy, JP Vasseur et al. | Presents six ultra-long-horizon task suites spanning data science, finance, APIs, ticketing, optimization, and software engineering to test agentic memory. Reveals whether experience transfer actually works over long horizons — a critical gap for deployable agents. |
| [Folio: Retractable Nogoods and Shared Lemmas for Multi-Branch LLM Reasoning](http://arxiv.org/abs/2612.10848v1) | Jiahao Luo, Wenhao Xie, Shan Wang et al. | Makes multi-branch test-time search robust by allowing nogood pruning to be retracted when verifiers are fallible and by sharing lemmas across branches. Addresses a key failure mode where a single bad verifier permanently prunes correct reasoning paths. |
| [Verifying and Repairing LLM Reasoning When Step Dependencies Are Uncertain](http://arxiv.org/abs/2612.10817v1) | Zekai Wu, Yuchen Fang, Xiaodong Chen et al. | Tackles the fact that graph-based reasoning verifiers trust compiled dependency edges even though compilers omit many dependencies. Improves verification and repair reliability when step dependencies are uncertain. |
| [How to Train Your Swarm: Counterfactual Credit for Scalable Communication](http://arxiv.org/abs/2612.10834v1) | Xuefei Julie Wang, Yisong Yue | Post-trains swarm agents to communicate using counterfactual credit assignment, rather than relying on prompting or orchestrator training. Shows how much more effective swarms become when communication is learned end-to-end. |
| [Proximal Actor-Critic](http://arxiv.org/abs/2612.10857v1) | Zikang Shan, Han Zhong, Xiaoyu Chen et al. | Revisits actor-critic methods for LLM RL, where critics are often abandoned due to cost, via a proximal formulation for better credit assignment. Potentially revives value-based credit assignment for long-horizon, multi-turn tool-use RL. |
| [When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations](http://arxiv.org/abs/2612.10809v1) | Tairan Dan | Audits nine conversion paths across five open-source agent frameworks, finding cases where failed tool results are silently treated as successful. A sobering reliability finding for anyone building production agents. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [GUAVA: GUiding Adaptation to Virtually Any Modality](http://arxiv.org/abs/2612.10961v1) | Michelle Li, Milan Ganai, Marco Pavone | Provides a method for adapting foundation models to physical-world modalities absent from internet-scale pretraining. Broadens foundation-model applicability to sensing domains that will never appear in web data. |
| [CrossReplay: Prefix Caching Across Hybrid Language Models](http://arxiv.org/abs/2612.10955v1) | Zimo Zhang, Yirui Liu, Zhan Qin et al. | Enables prefix-state transfer across hybrid (attention + recurrent) models in multi-agent workflows, where intermediate recurrent states are typically unavailable. Cuts redundant prefill cost in cross-model agent pipelines. |
| [PLD-Prune: Training-Free Visual Token Reduction via Pseudo-Label-Guided Logit Decomposition](http://arxiv.org/abs/2612.10826v1) | Shuai Lyu, Guoxin Zhang, Ruiling Gao et al. | Reduces redundant visual tokens in VLMs without training, using pseudo-label-guided logit decomposition instead of saliency or similarity heuristics. Directly lowers inference cost for high-resolution vision-language tasks. |
| [TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs](http://arxiv.org/abs/2612.10823v1) | Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al. | Improves on depth pruning for Diffusion Transformers by selectively looping blocks rather than removing them, preserving generation quality at lower parameter counts. A practical efficiency win for DiT deployment. |
| [Deblurring Is Solved: An Open Framework for Making Motion Deblurring Reproducible and Accessible](http://arxiv.org/abs/2612.10878v1) | Nikita Alutis, Egor Chistov, Dmitriy Vatolin | Documents that identical NAFNet-64 weights score 33.08 vs 33.71 dB depending on test-time options, and offers an open framework for reproducible evaluation. A valuable reproducibility corrective for a benchmark-saturated subfield. |
| [FedInteract: Shapley Interactions Shape Learning Coalitions in Federated Learning](http://arxiv.org/abs/2612.10914v1) | Manuel Röder, Frank-Michael Schleif | Moves beyond single-score client valuation by using Shapley interactions to capture complementary client pairs in federated learning. Better captures the coalition structure of real FL deployments. |
| [Quantitative Convergence and Uniform Error Bounds for Third-Order Langevin Samplers](http://arxiv.org/abs/2612.10950v1) | Yahui Wang, Yingli Wang, Yinhao Wu | Provides quantitative forgetting and sampling-accuracy bounds for third-order Langevin samplers under smooth, strongly convex potentials. Strengthens the theoretical footing of samplers used in diffusion-style generative modeling. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](http://arxiv.org/abs/2612.10971v1) | Wenbin Che, Hongce Zhang | Uses evolutionary skill learning from verification trajectories to automatically generate high-quality SystemVerilog Assertions. Automates a labor-intensive hardware verification bottleneck requiring deep RTL and temporal-reasoning expertise. |
| [Structured Intervention Modeling and Reinforcement Alignment for Cognitive Behavioral Therapy Counseling](http://arxiv.org/abs/2612.10964v1) | Wenjie Zheng, Qiming Xie, Jianfei Yu et al. | Combines structured CBT intervention modeling with reinforcement alignment to produce framework-faithful counseling dialogue. Addresses the situational-fidelity gap in LLM-synthesized therapy data amid mental-health service shortages. |
| [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](http://arxiv.org/abs/2612.10940v1) | Xuhang Chen, Yinghao Li, Zhizhao Liang et al. | Achieves generalizable humanoid loco-manipulation from a single demonstration using exocentric imagination rather than expensive real-world data collection. Reduces the data burden for general-purpose humanoid robots. |
| [VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting](http://arxiv.org/abs/2612.10951v1) | Yuru Xiao, Qiaowei Miao, Kui Jiang et al. | Addresses the depth-resolution dilemma in feed-forward Gaussian Splatting for unbounded urban-scale scenes via hierarchical voxelization. Advances scalable 3D reconstruction for city-scale environments. |
| [StreamScribe: Streaming Audio-Visual Dense Video Captioning for Long Videos](http://arxiv.org/abs/2612.10902v1) | Yuancheng Wei, Linli Yao, Lei Li et al. | Extends audio-visual dense video captioning from sub-five-minute clips to long-form streaming video. Fills a major gap since real-world video is long and continuously eventful. |
| [Generative Trajectory Forecasting and Relational Graph Reinforcement Learning for Scalable mmWave RIS Allocation](http://arxiv.org/abs/2612.10903v1) | Martin Mark Zan, Markus Rupp, Stefan Schwarz | Combines generative trajectory forecasting with relational graph RL to dynamically assign RIS resources across multi-cell mmWave networks. Targets blockage mitigation at infrastructure scale. |
| [HRFlowNet: Hierarchical Reaction-Driven GFlowNet for Million-Scale Building-Block Libraries](http://arxiv.org/abs/2612.10833v1) | Kai Zhao, Haiyang Yu, Renjie Wang et al. | Scales reaction-driven GFlowNets to million-scale building-block libraries for synthetically accessible molecular design. Directly attacks the synthetic-accessibility bottleneck in generative drug design. |
| [BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design](http://arxiv.org/abs/2612.10870v1) | Guozheng Sun, Xiuyuan Hu, Guoqing Liu et al. | Balances efficient low-fidelity and accurate high-fidelity binding-affinity oracles via budget-aware dual-fidelity RL. Makes de novo design practical under realistic computational budgets. |
| [Kolmogorov-Arnold Networks for RANS Turbulence Modeling: A Posteriori Training for Closed-Form Corrections](http://arxiv.org/abs/2612.10832v1) | Kherlen Jigjid, Nguyen Anh Khoa Doan, Richard P. Dwight | Extends a posteriori adjoint training — previously limited to black-box neural networks — to KANs, yielding closed-form RANS turbulence corrections. Combines interpretability with the accuracy of adjoint-trained data-driven models. |
| [NFL-World: A Multimodal World Model for Understanding American Football Plays](http://arxiv.org/abs/2612.10827v1) | Haisen Kang, Chen Xu, Michael J. Lopez et al. | Learns compact predictive game-state representations from synchronized video and player tracking for American football. A clean template for multimodal world models in sports analytics. |

---

## 3. Research Trend Signal

Three converging directions stand out today. First, **precision and efficiency are being pushed into previously unsafe territory**: FP8 training for multitask RL, token-efficient reasoning with native controllability, and training-free visual token pruning all suggest the field is no longer content with efficiency wins confined to inference or supervised training. Second, **agent reliability is shifting from capability demos to forensic auditing** — DejaVuBench probes whether agents genuinely learn from experience, Folio and dependency-uncertain verification address brittle reasoning repair, and the agent-integration contract study exposes silent failure-to-success conversions. Third, **security and trust in hosted models is maturing**: full-parameter extraction of GPT-2 and judge-weighting-as-portfolio both treat deployed models as adversarial surfaces rather than static artifacts. Together these signals point to a research community increasingly focused on making capable systems *dependable*, not merely stronger — and on measuring that dependability rigorously rather than anecdotally.

---

## 4. Worth Deep Reading

1. **[Full-parameter Extraction of GPT-2](http://arxiv.org/abs/2612.10948v1)** — Extracting every parameter of a 124M model in ~15 hours on one A100 is a concrete, reproducible result with immediate implications for anyone serving models behind APIs. The methodology likely generalizes to larger models and should inform threat models for model hosting.

2. **[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](http://arxiv.org/abs/2612.10884v1)** — Agentic memory is widely claimed but rarely rigorously tested. Six ultra-long-horizon suites provide a much-needed stress test, and the finding on whether experience transfer actually occurs will shape how memory architectures are designed and evaluated.

3. **[When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations](http://arxiv.org/abs/2612.10809v1)** — Silent failure-to-success conversion across nine conversion paths in five popular frameworks is the kind of systemic bug that undermines trust in agent deployments. Short, empirical, and directly actionable for framework maintainers.

*Compiled from 50 ArXiv submissions (cs.AI, cs.CL, cs.LG) dated 2026-12-07.*

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*