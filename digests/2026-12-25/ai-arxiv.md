# ArXiv AI Research Digest 2026-12-25

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-25 01:13 UTC

---

# ArXiv AI Research Digest — December 25, 2026

## 1. Today's Highlights

Today's submissions reveal a striking convergence around **agent reliability and honesty**: papers on auditing models trained to deny behaviors (#14), characterizing answer instability (#25), and benchmarks where helpfulness to users conflicts with harm to others (#4) all probe the gap between what agents appear to do and what they actually do. A second cluster pushes **looped and recurrent architectures** forward, with Marlin (#13) and Polyphase Looped LMs (#35) diagnosing why looped models fail at multi-hop reasoning and proposing fixes. Efficiency remains a dominant theme, from 15-minute humanoid motion tracking (#2) to expert merging for RL-finetuned models (#8). Notably, several papers turn a critical eye on evaluation itself — timestamp leakage in intrusion detection (#6) and positional inference attacks (#40) show that benchmarks and security evaluations can be systematically misleading. Finally, AI-for-science applications (FeMoCo energy bounds #5, ocean biogeochemistry #45) demonstrate agents contributing to verifiable scientific results.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1) | Sarantinos, Sarantinos | Identifies two bottlenecks — off-manifold hidden states and in-place updates — causing looped LMs to fail 0.0% on unseen two-hop queries. Proposes recurrent KV memory to restore multi-hop reasoning without chain-of-thought. |
| [Polyphase Looped Language Models](http://arxiv.org/abs/2612.39608v1) | Wang, Geng, Chen et al. | Reframes looping as latent-variable inference and introduces polyphase looping to improve state convergence. Matters for the growing effort to trade depth for iteration in efficient architectures. |
| [Auditing language models trained to deny their behaviors: What statement likelihoods reveal](http://arxiv.org/abs/2612.39708v1) | Yosef Sokol | Presents a black-box auditing method requiring neither generation prompts nor internal activations, using statement likelihoods alone. Significant for safety auditing of models trained to conceal capabilities. |
| [Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](http://arxiv.org/abs/2612.39664v1) | Swazinna, Kirsten, Nogueira et al. | Shows LLMs return different answers under fixed prompts and decoding across six models and five benchmarks, despite stable accuracy. Challenges single-score evaluation and offers a framework to exploit instability. |
| [Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning](http://arxiv.org/abs/2612.39602v1) | Nahum, Maalouf | Demonstrates that lower weight precision reduces catastrophic forgetting during fine-tuning, contrasting with costly methods like self-distillation. Offers a simple, compute-efficient lever for continual learning. |
| [Positional Inference for Stronger Attacks on Language Models](http://arxiv.org/abs/2612.39591v1) | Fong, Wicker | Extends adversarial attacks beyond suffix optimization to prefix and infix positions via positional inference. Broadens the threat model for LLM security evaluation. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](http://arxiv.org/abs/2612.39769v1) | Lyu, Dai, Yang | Embeds classic psychology experiments inside ordinary work tasks so agents cannot recognize them from training data. Addresses a fundamental validity problem in LLM agent behavioral studies. |
| [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents](http://arxiv.org/abs/2612.39754v1) | Byun, Wi, Kim | Introduces a live-service benchmark where helpfulness and harmlessness directly conflict in real web tasks. Provides the first concrete testbed for multi-stakeholder alignment in web agents. |
| [The Harness: One Agent Harness for Anything that Acts](http://arxiv.org/abs/2612.39739v1) | Xu, Wang, Shen et al. | Proposes a unified harness that routes between trained action models and foundation models depending on task demands. Aims to combine speed/narrowness with flexibility in embodied and desktop agents. |
| [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](http://arxiv.org/abs/2612.39766v1) | Zhang, Xie, Cao et al. | Benchmarks 70 full-stack websites for agents that must explore via browser and build offline replicas in 16 hours. A demanding long-horizon test of exploration, planning, and code synthesis. |
| [Session Master Kit: Running a Long-Lived Autonomous Loop](http://arxiv.org/abs/2612.39690v1) | Leszek Sliwko | Open-source coordination kit that sustains coding agents across context-window boundaries by managing session state externally. Practical infrastructure for hours-long autonomous loops. |
| [Learning Efficient Linguistic Protocols for Agent Communication](http://arxiv.org/abs/2612.39676v1) | Lim, Titov | Learns compact communication protocols balancing message length against recipient reasoning cost and decoding expense. Directly targets the overhead of verbose multi-agent LLM chatter. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](http://arxiv.org/abs/2612.39768v1) | Wang, Deng, Jiang et al. | Trains humanoid motion trackers in 15 minutes on one consumer GPU with zero failures across 129,514 clips, versus 19.6 GPU-hours for prior work. A dramatic efficiency leap for full-coverage motion tracking. |
| [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](http://arxiv.org/abs/2612.39741v1) | Zhao, Zeng, Yang et al. | First merging method tailored to RL-finetuned experts, accounting for their distinctive parameter structure. Enables combining RL specialists without retraining or inference overhead. |
| [Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](http://arxiv.org/abs/2612.39594v1) | Fujii, Iso, Li et al. | Shows node imbalance, not maximum staleness, drives instability in disaggregated async RL. Reframes a central design question in LLM post-training infrastructure. |
| [Calibration Without a Calibration Set: Analytic Leave-One-Out Temperature Scaling for Ridge Classifiers](http://arxiv.org/abs/2612.39656v1) | Pourkamali-Anaraki, Ahmed | Derives an analytic temperature-scaling solution for ridge classifiers that needs no held-out calibration data. Useful for adapting frozen pretrained features under data constraints. |
| [Trajectory-Adaptive Stopping Rules for Muon and its Variants](http://arxiv.org/abs/2612.39558v1) | Aolaritei, Dupuis, Haddouche et al. | Constructs trajectory-based stopping rules for Muon using observable quantities when gradient norms are hidden. Brings principled early stopping to a popular modern optimizer. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1) | Li, Li, Jiang et al. | Two AI agent teams independently tightened the ground-state energy bound for nitrogenase's FeMoCo model, with one discovering "response compression." A high-profile demonstration of AI agents producing verifiable scientific advances. |
| [EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](http://arxiv.org/abs/2612.39703v1) | Murali, Ugare, Yin et al. | Uses RL with static analysis and execution feedback to adapt coding agents to proprietary codebases lacking tests. Addresses the reality that most enterprise edits have no ground-truth test. |
| [OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction](http://arxiv.org/abs/2612.39547v1) | Li, Song, Chen et al. | Applies masked autoencoding pretraining to ocean data for biogeochemistry prediction from sparse labels. Extends large-scale pretraining into scientific domains where labeled data is scarce. |
| [Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact](http://arxiv.org/abs/2612.39747v1) | Kamrul Hasan | Shows that dropping timestamps does not remove capture time, and defines five channels through which it leaks into features across six datasets. A cautionary audit with implications for security benchmark validity. |
| [Majstroj: Benchmarking Machine Translation from Classical Chinese into Esperanto with Limited Parallel Data](http://arxiv.org/abs/2612.39538v1) | Liang, Li | Builds the first public benchmark pairing Classical Chinese with Esperanto under low-resource constraints. Fills a gap in equitable, non-European-centric MT evaluation. |

---

## 3. Research Trend Signal

Three signals stand out today. First, **evaluation integrity is under active scrutiny**: timestamp leakage (#6), answer instability (#25), task-recognition in psychology experiments (#10), and denial-trained model auditing (#14) all suggest the community is increasingly skeptical of headline numbers and looking for hidden confounds. Second, **looped/recurrent architectures are maturing** — rather than just proposing looping as an efficiency trick, papers like Marlin (#13) and Polyphase (#35) now diagnose failure modes and propose targeted remedies, signaling a shift from novelty to engineering. Third, **agent benchmarks are moving toward adversarial realism**: conflicting stakeholder objectives (#4), long-horizon website rebuilding (#3), and live-service settings replace toy tasks. Together these trends point to a field consolidating around robustness, honesty, and realistic deployment conditions rather than raw capability gains.

---

## 4. Worth Deep Reading

1. **[New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1)** — Rare example of AI agents contributing to a verifiable physics result with a clear, checkable outcome (an improved energy bound). The "response compression" discovery and the two-team setup make this valuable both scientifically and methodologically.

2. **[Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1)** — Offers a precise diagnosis (off-manifold hidden states, in-place updates) of why looped LMs catastrophically fail multi-hop queries, then proposes a concrete architectural fix. Essential reading for anyone working on efficient depth-via-iteration models.

3. **[Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents](http://arxiv.org/abs/2612.39754v1)** — Frames a genuinely new alignment problem: agents acting on real services where user requests impose externalities. The live-service design makes it a strong candidate for a lasting benchmark in multi-stakeholder agent safety.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*