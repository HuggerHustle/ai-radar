# ArXiv AI Research Digest 2026-12-15

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-15 15:21 UTC

---

# ArXiv AI Research Digest — 2026-12-15

## 1. Today's Highlights

Today's submissions reveal a strong push toward **making LLM inference practical at scale**: three papers (KV-Cheese, DEFECT, Coda) attack KV-cache pressure for long-context and agentic workloads from complementary angles — learned eviction, query-calibrated mixed-precision compression, and lossless offloading. **Agent reliability and evaluation** is a second major thrust, with new benchmarks for collaborative construction (ConstructionBench), preference-aware trip planning (PreferTripPlan), PCB co-design (DeepPCB), and sequential diagnosis of engineered systems. Several papers probe **metacognitive and behavioral failure modes** of LLMs — multi-turn failures, silent completion of unstated physical premises, and user responses to silent model updates. In safety-critical domains, **constrained RL and runtime monitoring** are maturing (SuperSafe for humanoid control, model-checked ternary logic for robot monitoring, Bayesian-RUA for epistemic control). Finally, **self-improvement and automated discovery** continue their arc, from Zevo's autonomous model development to automated quantum-enhanced telescope design.

---

## 2. Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1) | Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu et al. | Dissects multi-turn LLM failures (context loss, self-contradiction, failure to adapt) and links them to metacognitive deficiencies such as poor calibration and faulty self-assessment. Provides a diagnostic frame for a deployment-critical failure class that single-turn benchmarks systematically miss. |
| [Silent Completion: What Language Models Do with Unstated Physical Premises](http://arxiv.org/abs/2612.22952v1) | Arkan Kautsar, Shibo Jin | Shows that frontier LLMs can match reference answers to physics problems by silently filling in standard idealizations (frictionless ramps, uniform rods), invisible to final-answer grading. Exposes a key evaluation blind spot in physics reasoning benchmarks. |
| [Code-Switching Ability Emerges From Bilingual Pre-Training](http://arxiv.org/abs/2612.22901v1) | Dries Rooryck, Sara Kangaslahti, Nihal V. Nayak et al. | Investigates how multilingual LLMs acquire code-switching despite mixed-language text being a tiny fraction of pre-training data. Offers mechanistic insight into emergent multilingual behavior with implications for data curation. |
| [Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya](http://arxiv.org/abs/2612.22788v1) | Divyam Gupta | Audits safety alignment on semantically matched requests across Devanagari, Romanized Hindi, and Hinglish, finding failures concentrated in non-Devanagari script. Proposes a latent-gated repair that improves refusal behavior without degrading recognition. |
| [When Linguistic Annotations Hurt Downstream MT: Causal Evidence from Interlinear Glossed Bribri](http://arxiv.org/abs/2612.22789v1) | Ernesto Garcia-Estrada, Carlos Escolano, José A. R. Fonollosa | Provides causal evidence that generating intermediate morphosyntactic glosses can hurt translation for extremely low-resource languages, challenging a common pipeline assumption. Valuable for low-resource MT practitioners. |
| [Would You Notice? How Users Respond When a Large Language Model Assistant Is Silently Updated](http://arxiv.org/abs/2612.22758v1) | Zihan Chen, Di Zhu, Lei Nico Zheng | Observes real user behavior when a chatbot's underlying model is swapped without notice, grounded in instance-based learning theory. Raises transparency and trust questions for deployed AI assistants. |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1) | Wenrui Bao, Anh Dao, Chetan Choudhary et al. | Builds LLM-agent robot manipulation on analytic primitives with a frozen VLA as one more primitive, targeting robustness where end-to-end policies fail. A pragmatic architecture for combining classical control with learned perception. |
| [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](http://arxiv.org/abs/2612.22933v1) | Haoyan Yang, Sai Akhil Kogilathota, Xiang Li et al. | Introduces Zevo, a self-improving multi-agent system that turns language model development into a continuous feedback loop. A concrete step toward automating the researcher-in-the-loop that still dominates model improvement. |
| [PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](http://arxiv.org/abs/2612.22794v1) | Md Imbesat Hassan Rizvi, Subhabrata Dutta, Xiaodan Zhu et al. | Benchmarks LLM planners on rich preference structures — composition, priority, trade-offs, contextual scope, temporal ordering — expressed in natural language. Fills a gap between toy planning benchmarks and the messy preferences of real users. |
| [ConstructionBench: How Does Collaborative Visual Construction Scale?](http://arxiv.org/abs/2612.22831v1) | Jasin Cekinmez, Addison J. Wu, Thomas L. Griffiths et al. | Benchmarks teams of AI agents assembling jigsaw puzzles and 3D structures to study how planning, progress tracking, and coordination scale with team size. A rare controlled study of multi-agent scaling in physical-style tasks. |
| [ActiveTool Discovery and Retrieval for LLM Agents: From Relevance to Execution](http://arxiv.org/abs/2612.22756v1) | Mohammad Asadolahi, Amirfarhad Farhadi, Azadeh Zamanifar et al. | Frames tool discovery in large catalogs (MCP servers, Agent Skills) as an acquisition-control problem, separating which capability is needed from which tool to call. Directly relevant as tool ecosystems grow beyond retrieval-by-similarity. |
| [Evaluating Recursive Self-Improvement for Agent Token Efficiency](http://arxiv.org/abs/2612.22689v1) | Junle Li, Weijian Deng, Hehe Fan | Adapts five RSI methods to revise agent harnesses and measures whole-task token cost rather than response length. Reframes agent efficiency as a workflow-level problem, which is where real serving costs live. |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](http://arxiv.org/abs/2612.22802v1) | Wenhui Sun, Ming Zhao, Jianhua Lu | Targets the fact that exploratory reasoning and tool observations dominate resident context in long-horizon agents, causing prefix-cache thrashing. Proposes proactive learned eviction instead of reactive compression, tailored to agentic access patterns. |
| [DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving](http://arxiv.org/abs/2612.22714v1) | Hongyu Su, Kun Quan, Shuai Zhang et al. | Allocates KV-cache precision per key dimension calibrated to query error impact rather than heuristics or rotations. A principled take on the precision-allocation problem in long-context serving. |
| [Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](http://arxiv.org/abs/2612.22688v1) | Yikang Yue, Yuqi Xue, Chen Wang et al. | Attacks the host-GPU interconnect bottleneck in hierarchical KV caching while preserving losslessness. Complementary to compression-based approaches and relevant to any multi-session local serving setup. |
| [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](http://arxiv.org/abs/2612.22935v1) | Nengneng Yu, Peiqing Chen, Yuchen You et al. | Addresses decode-throughput collapse when expert caches compete with request state for GPU memory on consumer hardware. Practical systems work for self-hosted MoE serving under concurrent users and parallel agents. |
| [Weight-Space Programming Needs a Standard Library](http://arxiv.org/abs/2612.22773v1) | Chandrahas Aroori, Kirah Sapong | Argues autonomous coding agents fail at forward-pass-free weight-space programming and introduces wsp_toolkit with primitives across five static-algebra families. A call-to-arms plus concrete infrastructure for an underexplored agent capability. |
| [Inverse Folding with Assignment Flow Matching](http://arxiv.org/abs/2612.22708v1) | François Rozet, David Narganes-Carlon, Flaviu Cipcigan | Introduces InverseFlow, a message-passing flow-matching model that designs protein sequences in a fixed number of steps rather than autoregressively with length-dependent cost. A meaningful speedup for a core protein-design task. |
| [Closing the Horizon Gaps in Sample-Efficient Offline Reinforcement Learning with Function Approximation](http://arxiv.org/abs/2612.22753v1) | Sarina Xi, Tengyang Xie | Settles how sample complexity scales with horizon in offline RL under polynomial-expressivity assumptions. A theory contribution that sharpens the horizon dependence picture. |
| [The minimax regret of convex bandits on an interval](http://arxiv.org/abs/2612.22929v1) | Andrew Gao, William Gao | Determines the minimax expected regret for one-dimensional bandits with convex, round-changing losses to be Θ(√(T log(2T))). Resolves a clean open quantity in a classical setting. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](http://arxiv.org/abs/2612.22962v1) | Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu et al. | Jointly synthesizes a safe tracking policy and candidate forward invariant sets for diverse human motions under physical safety constraints. A strong example of constrained RL delivering on a genuinely safety-critical control problem. |
| [Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks](http://arxiv.org/abs/2612.22822v1) | Sai Sandeep Damera, Ryan Matheu, John S. Baras et al. | Uses Signal Temporal Logic to express task intent directly and builds a differentiable ternary-logic runtime monitor for learned policies. Bridges formal methods and learned control in a way that is actually deployable. |
| [Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](http://arxiv.org/abs/2612.22791v1) | Xiaojun Wu, Cehao Yang, Chengjin Xu et al. | Treats RGB-D back-projections and execution feedback as uncertain rather than point estimates, adding posterior-guided epistemic control to robot-use agents. Directly targets silent failures under calibration drift and sensor noise. |
| [Operator Language Model: a world model of PDEs with the precision of numerical solvers](http://arxiv.org/abs/2612.22806v1) | Juan Diego Toscano, Qile Jiang, George Em Karniadakis | Builds a world model over PDEs that accepts written descriptions, sparse measurements, and example solutions while matching numerical solver precision. Could reduce the per-problem code-writing cost currently borne by experts or LLMs. |
| [DeepPCB: Can AI Models Function as Practical PCB Co-Designers?](http://arxiv.org/abs/2612.22897v1) | Loren Ashfield, Daniel Rupawalla | Benchmarks 14 PCB layout tasks from 11 open-source designs with 107 engineer-defined criteria covering signal, power, and thermal concerns. A serious domain benchmark for a task where errors are physically consequential. |
| [An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems](http://arxiv.org/abs/2612.22815v1) | Francesco Compagno, Daira Pinto Prieto, Jan-Christoph Kalo et al. | Provides an interactive benchmark for sequential diagnosis where each probe changes the information state. Revives a classic AI problem in a form suited to modern agent evaluation. |
| [LLM Code Judging Declines Less Than Code Writing in Low-Resource Programming Languages](http://arxiv.org/abs/2612.22722v1) | Aayush Neupane, Janak Sharma | Tests six open models and finds judging code in low-resource languages degrades less than writing it. Suggests a practical asymmetry that could be exploited for low-resource code review pipelines. |
| [A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data](http://arxiv.org/abs/2612.22685v1) | Emanuele Nicoletti, Fabrizio Pittorino, Wesley Qi Tong Poh et al. | Catalogs "twin" cells sharing test conditions across public battery datasets to expose condition-level leakage in train/test splits. A useful, unglamorous fix for a reproducibility hazard in battery ML. |

---

## 3. Research Trend Signal

Three converging signals stand out today. First, **KV-cache economics is becoming the central systems bottleneck** for long-context and agentic serving: KV-Cheese, DEFECT, and Coda each attack it differently (learned eviction, calibrated precision, lossless offload), suggesting the field is past generic compression and into workload-aware, agent-specific cache management. Second, **agent evaluation is maturing into adversarial, multi-agent, and preference-rich territory** — ConstructionBench scales team size, PreferTripPlan encodes layered preferences, and ActiveTool Discovery stresses semantically distant tool needs, together signaling that single-task, single-agent benchmarks are no longer the frontier. Third, **metacognition and hidden failure modes** are being formalized: silent completion of physical premises, multi-turn metacognitive deficits, and unnoticed silent model swaps all point to a research community increasingly concerned not with peak capability but with the invisible gaps between benchmark performance and reliable deployment. Expect more work at the intersection of runtime monitoring, formal specification, and learned control.

---

## 4. Worth Deep Reading

1. **[The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1)** — Multi-turn failure is arguably the single largest gap between benchmark scores and real deployment quality, and this paper offers both a taxonomy and a mechanistic account tied to calibration and self-assessment. The framing is likely to shape how the community instruments and reports multi-turn evaluations going forward.

2. **[KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](http://arxiv.org/abs/2612.22802v1)** — Among today's three KV-cache papers, this one is the most novel in its problem framing: it identifies that agentic context is dominated by exploratory reasoning and tool observations, not user input, and that this breaks both compression heuristics and prefix caching. If agentic serving is the near-term workload, this is the paper whose assumptions are most worth stress-testing.

3. **[SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](http://arxiv.org/abs/2612.22962v1)** — Humanoid whole-body control with hard safety guarantees is a rare combination of an expressive, high-dimensional problem and a genuine correctness requirement. The joint synthesis of tracking policy and forward invariant sets is a technically substantive contribution that also serves as a template for constrained RL in other safety-critical robotics settings.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*