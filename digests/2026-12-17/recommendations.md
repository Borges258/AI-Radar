# 信息雷达 · 每日推荐 (2026-12-17)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦AI Agent的进化与效率优化。重点包括：无需自我诊断即可从失败中学习的PinPatch，支持指代视频物体分割的ReSight，以及探索多目标递归自我改进的NavRSI。此外，还涵盖AI新闻多面向数据集及线性注意力层的稀疏记忆机制，展现从底层架构到应用场景的多元突破。

## 1. PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.25716v1
- **概述**: PinPatch提出了一种无需自我诊断的自进化代理程序，帮助基于小型开源LLM的智能体在长期交互式任务中通过失败经验提升表现，解决了小模型难以进行复杂自我反思的问题。
- **摘要**: Agents built on small open LLMs fail on long-horizon interactive tasks, and self-evolving agents try to learn from these failures by verbalized self-diagnosis, which small models do poorly. We present PinPatch, in which executable procedures induced from demonstrations do most of the acting and the LLM is consulted only to decide, repair or finish. PinPatch learns from failure without verbalization: probes on the frozen policy's hidden states, supervised only by episode outcomes, block actions that doom an episode, including ones hand-written guards miss, and assign credit for a failure to the procedure steps responsible, and credit-ordered edits are kept only if re-execution confirms them. With Qwen2.5-7B on four AgentGym environments, PinPatch outperforms all prompting baselines with far fewer LLM calls and, without training the policy, a model fine-tuned on 8.6k expert trajectories; the results hold across five model families. Our analysis also supports the premise of learning without self-diagnosis: ordering candidate repairs by the LLM's own diagnosis is no better than random, whereas outcome-supervised credit finds a repair in fewer tries. Code: https://github.com/BaiCubed/PinPatch.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 78% / 热度 0%)
- **推荐理由**: 无需自诊，助力小模型Agent高效进化

## 2. ReSight: Agentic Tracking for Referring Video Object Segmentation

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.25148v1
- **概述**: ReSight是一种针对指代视频物体分割的智能代理跟踪技术，能够根据文本描述在视频中持续分割并跟踪目标物体，有效解决物体运动过程中身份保持一致性的挑战。
- **摘要**: Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 精准跟踪，解决视频物体身份保持难题

## 3. NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.25663v1
- **概述**: NavRSI研究了大型语言模型代理的多目标递归自我改进导航，通过自动化优化代理运行框架（Harness），旨在提升代理能力并平衡不同优化目标，是RSI研究的重要方向。
- **摘要**: Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 77% / 热度 0%)
- **推荐理由**: 多目标优化，推进Agent框架递归改进

## 4. AINewsFacets: A Dataset of Multi-Faceted News Framing Analysis on AI Narratives

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.25662v1
- **概述**: AINewsFacets构建了一个多面向的新闻框架分析数据集，专门用于研究AI叙事在公众舆论中的呈现方式，帮助理解AI技术普及背景下社会观点的快速形成与变化。
- **摘要**: The recent ubiquity of AI has ushered in an era of both technological advancement and vast uncertainties. Public opinion is rapidly forming as these systems become integrated into daily life. Understanding how a topic is being discussed in the media can give insight into the rhetoric that the public is exposed to while their opinions are taking shape. What can be particularly informative is how the author of a news story frames the article, or how the author distorts the story with their own world views. This work presents a news framing dataset of 2,000 news articles discussing AI spanning a 21 month time frame with each article annotated along three facets: the topic, the framing dimensions, and the overall sentiment. Through this dataset, we complete an analysis to understand how AI is being discussed and the rhetoric which the public may be exposed to. We test the capacities of five large language models (LLMs) in a zero-shot setting in order to assess their potentials for automatic analysis. Additionally, we fine-tune both a standard transformer baseline and several LLMs on a partitioned subset of our dataset. Our results show that models are sensitive to prompts and paradigms across the facets of our typology, further supporting that frame-detection is a nuanced task which requires research into architectures and training objectives which can accurately encompass all three facets.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 77% / 热度 0%)
- **推荐理由**: 多维视角，洞察AI舆论叙事框架

## 5. Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.25687v1
- **概述**: 该研究提出了在线性注意力层中实现选择性记忆的方法，使模型在处理token时能智能决定保留哪些信息，解决了固定状态压缩模型在高效记忆关键信息方面的局限性。
- **摘要**: Linear-attention language models compress their input into a fixed-size state and while processing tokens must decide what information to retain. Such compressed attention models are particularly attractive for long form generation as in agentic workloads. An advance hint or question, as is available in many practical agentic tasks, should facilitate this selection. We test this hypothesis on multi-document question answering by placing the question before or after contexts containing relevant and irrelevant information. Contrary to expectation, both a recurrent model (RWKV-7 7.2B) and a hybrid model (Qwen3.5 0.8B) recall less when the question appears first. Low-rank adaptation on question-first data reverses this result, enabling selective retention at lengths far beyond fine-tuning and even beyond the pretrained context window. Fine-tuning makes state writing, erasing, and decay depend on question relevance, a behavior we call selective memory. Varying question reliability during training controls the trade-off between selectivity and breadth. Thus, linear-attention architectures support selective memory, but targeted adaptation is required to enable it.
- **综合评分**: 77 (相关性 90% / 权威性 100% / 时效性 78% / 热度 0%)
- **推荐理由**: 智能记忆，突破线性注意力信息瓶颈
