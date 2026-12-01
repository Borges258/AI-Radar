# 信息雷达 · 每日推荐 (2026-12-01)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦AI前沿：多模态大模型遭遇越狱攻击挑战，研究者提出SelfGuard防御方案；LLM的规范性研究探讨其集体行为对机构的影响；Lean证明重构中自托管智能体展现潜力；Prefix-LM优化推理效率；小模型在方向推理微调上的表现引发思考，涵盖安全、伦理与性能优化多维热点。

## 1. SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2611.41910v1
- **概述**: 该论文提出SelfGuard，一种自监督偏差建模方法，专门用于检测多模态大语言模型中利用细微跨模态线索的越狱攻击，增强模型安全性。
- **摘要**: Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while detectors trained on known patterns often fail to generalize. In this paper, we cast multi-modal jailbreak detection as self-supervised deviation modeling and learn generalizable deviation signals from benign data only. We propose SelfGuard, a self-supervised framework, which models benign multi-modal regularities and learns to score structured violations via controlled pseudo-harmful deviations. SelfGuard synthesizes pseudo-harmful samples via controlled transformations that target three signature cues, cross-modal semantic inconsistency, format manipulation, and semantic toxicity. It then learns complementary deviation statistics through multi-task self-supervised learning, including misalignment discrimination, reconstruction-based toxicity modeling, and contrastive format modeling. At inference, SelfGuard performs multi-view deviation estimation by aggregating task-specific deviation scores to identify departures from benign multi-modal regularities. Extensive experiments on various benchmarks show the effectiveness of our method. The code is available at https://github.com/jingchenchen/SelfGuard.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 86% / 热度 0%)
- **推荐理由**: 防御多模态越狱的关键突破

## 2. In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2611.41836v1
- **概述**: 研究探索大语言模型中的规范性，认为当AI系统融入机构时，需从集体行为视角而非单一行为出发，研究其政治、法律或社会规范的影响。
- **摘要**: As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for understanding and steering the emergent behaviour of AI and human-AI collectives, but existing definitions are poorly suited to the task. As Westra et al. (2024) argue for animals, prevailing definitions presuppose a human norm psychology, including shared intentionality and advanced belief attribution. Applied to AI, this framing restricts the search to norms produced by human-like cognition and misses norm-like processes that arise through different means. We propose a cognition-agnostic, behavioural definition that looks for norms in group-level regularities rather than individual psychological capacities. Following comparative work, a regularity is normative only if it is socially maintained; we operationalise social maintenance as three measurable properties: minimal social interaction (information flow), a stake, and the means to affect that stake. We add a multiple-equilibria criterion, under which different communities under similar conditions can converge on different stable regularities; this captures the arbitrariness characteristic of norms. The definition yields three tests that can be run on any multi-agent system. We apply them to two LLM case studies and argue that current research either seeks human-like psychology in LLMs or loads stakes into agents explicitly, and so cannot reveal the stakes LLMs bring with them. We propose a two-step approach that first detects normative regularities behaviourally and then investigates the mechanisms behind them, including emulated stakes inherited through training.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 洞察AI集体行为的社会影响

## 3. A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2611.41820v1
- **概述**: 介绍一个基于开放权重模型的自托管、时间预算智能体，用于Lean定理证明重构，作为通用LLM智能体框架在形式化证明任务中的应用案例。
- **摘要**: We describe our open-track entry in the Lean Refactor Arena, a general LLM agent harness for formal theorem proving and proof refactoring rather than a trained model: it applies to any Lean 4 proof (including Mathlib-based projects), and its prompts contain no proof techniques or content written for particular problems. A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it. The agent edits the reference proof through tools that compile and score it in the problem's own Lean project, and every valid proof is kept as a scored candidate. Each problem runs a discovery and then a refinement phase; long conversations are rebuilt from checkpoints, model-free passes improve the best candidate, and the final choice compiles candidates on every Lean version the problem lists. All problems run concurrently in one job that ends within the 48-hour limit, setup included (the submitted proofs took 47.8 hours from the first setup step, selection included). Self-hosting on A100 required three compatibility fixes, and the context length at which a conversation is rebuilt has a sweet spot: shorter contexts score less per request, while longer ones overflow the GPU KV cache and evict cached prefixes at 60 concurrent problems (at 80k, throughput falls from about 1,700 to 530 output tokens/s). The submitted run uses 60k with CPU KV offloading. The submitted proofs score 79.25 Combined (62.48% length reduction, 76.96% heartbeat reduction, 98.3% zero-shot), and every one is fully checked by Lean's kernel. Code: https://github.com/grenadeComing/lean-refactor-arena
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 形式化证明的智能体创新

## 4. Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2611.41819v1
- **概述**: 提出Prefix-LM，一种前缀不变Transformer架构，通过宽度自适应的渐进推理，解决LLM自回归生成中资源消耗与token难度不均的问题。
- **摘要**: LLMs require a significant amount of resources during autoregressive generation, but not all tokens are equal. Token prediction is a task of varying difficulty, but monolithic architectures allocate the same compute regardless of the difficulty of prediction. Progressive inference, where representations are incrementally computed and refined as needed, can address this challenge. This has traditionally been achieved through early-exiting methods that operate along the depth dimension of the network. Elastic networks that operate along the width dimension can select a different computational budget per input, but the resulting outputs cannot be progressively refined. We identify the missing property as prefix invariance: the intermediate representations of smaller submodels are prefixes of larger ones. To this end, we propose Prefix-LM: an architectural design that achieves prefix invariance by enforcing block-triangular maps, enabling KV cache sharing and full reuse of intermediate computations. We apply Prefix-LM at the 1B scale, demonstrating practical speedups and establishing prefix invariance as a useful foundation for adaptive computation.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 显著提升推理效率的架构

## 5. Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2611.41807v1
- **概述**: 探讨小语言模型能否通过微调可靠地进行基本方向推理，针对现有研究指出的小模型在此类任务上准确率远低于大模型的差距进行分析。
- **摘要**: Cohn and Blackwell (2024, 2025) found that small language models achieve substantially lower accuracy than large language models on cardinal direction reasoning tasks. This capability gap poses a substantial barrier to deploying spatially-aware autonomous agents on resource-constrained edge devices (e.g., real-time embodied robotics and local navigation agents). In this paper, we investigate whether small language models can be fine-tuned to reliably perform cardinal direction reasoning. Through a controlled, 11-part diagnostic ablation study on the benchmark of Cohn and Blackwell (2024) (hereafter referred to as the COSIT-CD benchmark), we evaluate a 1-billion-parameter model (gemma-3-1b-it) to reverse-engineer its spatial learning mechanics. We discover that text-based small language models do not possess an inherent capacity for cardinal direction reasoning; rather, their spatial deduction relies heavily on discrete syntactic pattern matching. We demonstrate that while In-Context Learning and generic spatial datasets (StepGame) fail to bridge this reasoning gap, targeted weight updates can teach the model to correctly apply conflicting spatial rules and ignore irrelevant vocabulary. Ultimately, we define the "Minimum Viable Dataset", a rigorously curated framework designed to isolate the exact syntactic thresholds required for cardinal direction reasoning. By explicitly mapping these syntactic structures, our model trained on this dataset achieves 100.00% accuracy on the COSIT-CD benchmark, demonstrating that reliable, domain-specific spatial logic can be embedded directly into highly constrained architectures. All scripts, datasets, and experimental results are publicly available at our GitHub repository (https://github.com/EncodedMind/Can-Small-Language-Models-reason-about-cardinal-directions).
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 小模型能力边界的新探索
