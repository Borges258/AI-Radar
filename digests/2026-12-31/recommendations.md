# 信息雷达 · 每日推荐 (2026-12-31)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦AI前沿与硬核极客探索。SpaceX与Anthropic的AI合作引发热议；复古计算挑战让LLM在VAX上运行；Openloss项目创新压缩基准评测开源模型。此外，两篇ArXiv论文分别探讨LLM驱动的状态条件算法设计及多模态决策模型的并行推理优化，展现AI在算法设计与推理效率上的最新突破。

## 1. SpaceX used Anthropic AI to train Grok

- **来源**: Hacker News
- **链接**: https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html
- **概述**: 报道了SpaceX使用Anthropic的AI技术来训练其AI模型Grok，揭示了不同科技企业间在AI基础设施与模型训练方面的潜在合作或技术流动。
- **摘要**: <a href="https:&#x2F;&#x2F;archive.ph&#x2F;G6gAj" rel="nofollow">https:&#x2F;&#x2F;archive.ph&#x2F;G6gAj</a>, <a href="https:&#x2F;&#x2F;unwall.app&#x2F;www.nytimes.com&#x2F;2026&#x2F;12&#x2F;30&#x2F;technology&#x2F;ai-elon-musk-spacex-anthropic-openai.html" rel="nofollow">https:&#x2F;&#x2F;unwall.app&#x2F;www.nytimes.com&#x2F;2026&#x2F;12&#x2F;30&#x2F;technology&#x2F;ai-...</a><p><a href="https:&#x2F;&#x2F;www.reuters.com&#x2F;business&#x2F;media-telecom&#x2F;spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30&#x2F;" rel="nofollow">https:&#x2F;&#x2F;www.reuters.com&#x2F;business&#x2F;media-telecom&#x2F;spacex-covert...</a>
- **作者**: mraniki
- **综合评分**: 82 (相关性 75% / 权威性 80% / 时效性 92% / 热度 89%)
- **推荐理由**: 揭秘AI巨头间的技术流动与合作

## 2. Show HN: LLM Inference on a VAX

- **来源**: Hacker News
- **链接**: https://github.com/dboreham/vaxllm
- **概述**: 作者探索LLM概念的历史可行性，通过在感恩节假期期间，尝试在古老的VAX计算机上运行LLM推理，展示了从早期硬件到现代AI的惊人技术跨度。
- **摘要**: I&#x27;d been wondering how far back in computer history it would have been plausible for someone to invent the LLM concept, given available hardware. Over the Thanksgiving holiday I resurrected my VAX (a little one: Vaxstation 4000) and gave Claude a VMS login. It was able to port inference code for simple models to DEC C and run some simple models. Not exactly ChatGPT though -- these models only understand children&#x27;s&#x27; stories.
- **作者**: dboreham
- **综合评分**: 82 (相关性 100% / 权威性 80% / 时效性 97% / 热度 16%)
- **推荐理由**: 复古硬件挑战LLM，极具极客趣味

## 3. Show HN: Openloss – Benchmarking 172 open-weight base LLMs by compression

- **来源**: Hacker News
- **链接**: https://openloss.com/
- **概述**: 介绍了一个名为Openloss的开源项目，它通过比特每字节（bits per byte）的压缩基准来评估172个开源基础LLM的性能，提供不同于传统困惑度的模型质量衡量方式。
- **摘要**: Hey HN! I scored various open-weight LLMs with perplexity-like scoring (bits per byte), similarly to the Anthropic and OpenAI posts<p>Only base models are scored (non-instruct), ideally pure next-token predictors although recently even base models undergo some chat &#x2F; instruction training before post-training (more on that on the website).<p>The scoring is subdivided into code, math, and blogs<p>Blogs is particularly interesting, as you can see how the public intuition that Gemma 31B and OG Llama 70B models are the most &quot;tasteful&quot; writers seems to emerge here too<p>Let me know what you think!
- **作者**: belluxx
- **综合评分**: 81 (相关性 100% / 权威性 80% / 时效性 90% / 热度 20%)
- **推荐理由**: 创新的LLM压缩评测基准

## 4. From $\mathcal{A}$ to $(\mathcal{A} \mid \boldsymbol{s})$: State-Conditioned Optimization Algorithm Design with Large Language Models

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.47763v1
- **概述**: 这篇ArXiv论文提出了一种新的LLM辅助算法设计框架，从无条件算法优化转向状态条件优化，旨在让LLM根据具体问题的实时状态动态生成和调整可执行的优化求解器。
- **摘要**: Large language models (LLMs) have reshaped automated algorithm design by evolving executable solvers for optimization. Yet most existing approaches search for an unconditional algorithm $\mathcal{A}$ rather than a state-conditioned algorithmic policy that adapts to the evolving optimization state $\boldsymbol{s}$. Such fixed, monolithic solvers may have limited adaptability to unfamiliar landscapes, dimensions, or tighter budgets. We introduce $\text{Meta}^2$, a bilevel framework for co-learning a compact library of search operators and a state-conditioned algorithm design policy. This moves the LLM one level higher, from designing a single solver to evolving the algorithm design space within which the policy learns to select operators, allocate budgets, and tune parameters. Our design enables a single trained policy to tailor algorithms to individual problem instances and adapt them as the optimization state evolves, with a shared blackboard preserving search continuity across operator switches. $\text{Meta}^2$ achieves the highest mean score among 19 methods on all test suites, including two zero-shot transfer benchmarks, while averaging $0.31$ s per task at test time. These results demonstrate the potential of state conditioning to overcome the generalization limits of static LLM-generated algorithms.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 81% / 热度 0%)
- **推荐理由**: LLM驱动动态算法设计的新范式

## 5. SingVL-S1: Unified Multimodal Decision Models with Efficient Shared-Prefix Parallel Inference

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.47735v1
- **概述**: 提出SingVL-S1模型，一种统一的多模态决策模型，通过高效的共享前缀并行推理机制，解决了大型多模态模型在结构化决策任务中因自回归解码而导致的效率低下问题。
- **摘要**: While large multimodal models excel at open-ended generation and reasoning, using them for frequent structured decision making remains inefficient due to autoregressive decoding. Building a unified multimodal decision model faces two core challenges: balancing the trade-off between bidirectional decision accuracy and shared-prefix efficiency across multiple questions, and developing effective training recipes to unify strong text reasoning and visual understanding into a single model. We introduce SingVL-S1, a family of open-source 4B and 27B multimodal decision models that unify Choice, Noul, and Score as single-token prediction. To train these models, we curate over 9.2M text and 5.5M multimodal examples and incorporate recursive data improvement for iterative data refinement. We then adopt a sample-train-merge paradigm with two-stage attention training and expert merging to integrate text and vision strengths into a unified model. At inference time, SingVL-S1 uses full bidirectional attention for single-question accuracy and switches to RI-Mask parallel execution with logical position alignment and per-branch state isolation to answer multiple shared-prefix questions in one forward pass. SingVL-S1 4B achieves state-of-the-art Decision Index Full scores of 59.35 on Text and 71.18 on Vision, surpassing the strongest 4B Vision baseline by 3.3 points, and ranks first across five external public benchmarks with a 78.47 overall average. On a single accelerator with a 10,000-token context and ten questions, RI-Mask reduces median local API latency from 2,452.4 ms to 1,061.1 ms, delivering a 2.31x speedup over prefix-cached batching and a 9.13x speedup over serial inference.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 81% / 热度 0%)
- **推荐理由**: 多模态模型并行推理效率提升
