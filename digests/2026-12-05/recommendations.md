# 信息雷达 · 每日推荐 (2026-12-05)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日聚焦AI前沿：视频扩散世界模型高效训练突破，50 GPU小时内实现复杂环境模拟；扩散模型自我强化创意生成新范式；LLM指令遵循评估工具PLAIDEval发布；NetHack+为长时程Agent研究提供可配置环境；USC AIHub展示高校共享生成式AI基础设施设计，涵盖GPU调度与模型集成，助力高校AI落地。

## 1. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.06312v1
- **概述**: 该论文提出一种自回归视频扩散方法，能在50 GPU小时内从零训练出可模拟复杂动态环境交互的表达能力世界模型，显著降低计算成本。
- **摘要**: Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 73% / 热度 0%)
- **推荐理由**: 低成本训练高表达力视频世界模型

## 2. Self-Reinforcing Creativity in Diffusion Generative Models

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.06302v1
- **概述**: 研究探索扩散生成模型中的自我强化创意机制，通过结合新颖性与有意义性维度，提升模型生成内容的创意质量与泛化能力。
- **摘要**: Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is achieved by rewarding the model for generating images that are perceptually distant from its original outputs, using a distance function derived from the model itself. At the same time, we keep its distribution close to the pre-trained one through a KL penalty. Despite using no external supervision or reward functions, our model preserves the pre-trained model's image quality while producing highly novel samples. We further show that existing reinforcement-learning methods for diffusion-model post-training can fine-tune such models directly, as they optimize KL-regularized reward objectives of the same form. These off-the-shelf methods can therefore use the model's own novelty signal to amplify its creative capacity, making the process self-reinforcing. We demonstrate our method across settings ranging from a simple two-dimensional distribution and unconditional MNIST generation to a large-scale text-to-image model. Across these domains, the fine-tuned models produce outputs that depart from the typical generations of their pretrained counterparts while preserving coherent structure. The resulting models generate such outputs through standard sampling, eliminating the need for per-sample optimization or specialized inference-time steering.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 73% / 热度 0%)
- **推荐理由**: 革新扩散模型创意生成范式

## 3. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.06258v1
- **概述**: PLAIDEval是一个基于提示级轴控制的指令遵循数据集，配合统一评估验证器，为大型语言模型的指令遵循能力提供标准化、细粒度的评估框架。
- **摘要**: Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning directives and in-context examples are rare, while unsolvable instructions are nearly absent. To address these gaps, we introduce PLAIDEval, a benchmark of 1,450 items in five splits: Base, Reason, ICL, Agentic, and Unsolvable. A synthetic pipeline generates each instruction together with its verifiers and a hardening filter selects the final items. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits. We release the benchmark and verifiers under the Apache 2.0 license at https://github.com/IBM/PLAIDEval.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 73% / 热度 0%)
- **推荐理由**: LLM指令遵循标准化评估新工具

## 4. NetHack+: A Configurable Environment for Long-Horizon Agent Research

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.06161v1
- **概述**: NetHack+是一个可配置的长时程Agent研究环境，支持强化学习、模仿学习和语言模型等多种算法，旨在解决长期决策基准测试中的配置灵活性问题。
- **摘要**: NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack Learning Environment (NLE) at 64 games per thread, and integrations into Gym and Prime Intellect's Verifiers. We accomplish this by refactoring NLE to allow saving and restoring game state, configurable game mechanics, and custom observation and action interfaces embedded in modern LLM harnesses (Prime Agent and Claude Code). We also package a new metric BAL$_{min}$ to reward balanced progression in dungeon depth and experience, motivated by successful human runs and designed to limit rewards for agents that descend without gaining experience. Experimentally, interface improvements and continual harness optimization yield modest gains in BAL$_{min}$, reaching approximately 1.5x baseline performance. To demonstrate the utility of checkpointing, we introduce Prime-Agent-Explore (PAE), an orchestrator-based search algorithm that selects saved checkpoints and guides subsequent exploration. Using 30 attempts with full vision, PAE reaches 11.4% BAL$_{min}$ and 34.7% BAL$_{max}$, improving over the single-life baseline by 8.6x and 3.5x, respectively, and exceeding the best of k independent lives with the same number of attempts by 1.6-2.8x. With fog-of-war, PAE reaches 6.0% BAL$_{min}$ and 30.9% BAL$_{max}$, against 4.0% and 13.2% for the strongest single-life entry on the BALROG leaderboard (GPT-6 Astra). We also evaluate PAE on MiniHack, Crafter, and TextWorld, where it improves over a single attempt on all three and reaches the highest reported score on TextWorld.
- **综合评分**: 79 (相关性 100% / 权威性 100% / 时效性 72% / 热度 0%)
- **推荐理由**: 灵活配置支持长时程Agent研究

## 5. USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.06141v1
- **概述**: USC AIHub是面向高校的共享生成式AI基础设施，通过实证分析其GPU容量管理、服务治理和模型集成设计，为高校提供可复用的AI资源调度方案。
- **摘要**: Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs. We characterize the platform through four representative workload families: academic question answering, agentic programming, retrieval-augmented generation (RAG), and multimodal image understanding, complemented by a concurrent inference benchmark. On 1,500 MMLU requests across five models, Nemotron achieves 92.7\% end-to-end task success, while GPT-OSS-20B achieves 91.3% with a median latency of 0.62 seconds. Direct GPT-OSS-20B generation passes 92.1% of HumanEval tasks, outperforming the evaluated Codex configurations while requiring substantially less runtime and fewer reported tokens in the first Codex run. RAG improves task success from 93.9% to 99.0% on knowledge-covered SciQ questions and from 14.6% to 53.1% on recent institutional-document questions under provisional AI-assisted grading. Both evaluated multimodal models correctly answer all 360 controlled synthetic visual questions and appropriately abstain when visual evidence is unavailable and abstention is permitted. A local vLLM benchmark demonstrates a 16.8-fold increase in output-token throughput across concurrency limits of 1--64, accompanied by increased first-token latency. This backend-only test excludes gateway overhead. These results characterize the capabilities and limitations of shared university AI infrastructure and highlight workload-dependent trade-offs among correctness, response coverage, retrieval effectiveness, and inference efficiency. The study provides an empirical foundation for institutional AI service deployment and future capacity planning.
- **综合评分**: 79 (相关性 100% / 权威性 100% / 时效性 72% / 热度 0%)
- **推荐理由**: 高校AI基础设施高效共享方案
