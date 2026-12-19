# 信息雷达 · 每日推荐 (2026-12-19)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦AI前沿与垂直应用：从具身流体智能基准到全双工语音模型缓存优化，探索系统底层机制；同时涵盖深度剪枝恢复策略、油气测井LLM基准及LLM智能体谈判攻击研究，兼顾理论创新与安全防护，展现AI从通用能力向特定领域纵深发展的趋势。

## 1. Benchmarking Embodied Fluid Intelligence

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.29393v1
- **概述**: 研究具身流体智能，评估模型从第一视角推断并利用陌生环境可操作结构的能力，旨在提升智能体在沉浸式场景中的适应效率。
- **摘要**: We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 揭示具身智能环境交互新范式

## 2. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.29415v1
- **概述**: 提出DuplexKV方法，针对全双工语音模型随会话增长导致的KV缓存内存膨胀问题，理解并学习高效的缓存驱逐策略以优化长期对话性能。
- **摘要**: Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belongs to the user or to the agent. Eviction under a budget can also leave the model taking the turn while the reply loses its content, a failure that the next-token loss tracks poorly because the loss scores a given reply token by token rather than the reply that the model generates under eviction. We propose DuplexKV, a lightweight $L_0$-Gate trained jointly with the backbone under a fixed cache budget with an $L_0$-regularized objective and combined with attention and recency at inference, together with Judged Eviction Tuning (JET), which tunes the gate on an LLM judge's verdicts about the replies the model generates. On the user interruption task of Full-Duplex-Bench, DuplexKV with JET attains the highest judge score among prior eviction policies on both backbones even at small budgets, responding to almost every interruption, and its advantage grows as conversations become longer.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 解决全双工语音模型内存瓶颈

## 3. In-Context Learning as a Rehearsal of Recovery for Depth Pruning

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.29360v1
- **概述**: 探讨深度剪枝后的模型恢复机制，指出现有基于损坏度的准则无法区分剪枝块在恢复后的实际贡献，提出将上下文学习视为恢复演练的新视角。
- **摘要**: Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so practice falls back on heuristics such as dropping a contiguous block of late layers. We instead find a better set with a few forward passes, drawing on the view that in-context learning is an implicit weight update. We therefore score a removal by how much it hurts the model's in-context learning ability. Over 1.6K prune-and-repair runs on five language models, we find that this probe helps predict post-repair quality better than present-damage scores alone, and more so with demonstrations than without, as our view expects. The same runs show why the choice matters. At a fixed budget, the set of removed layers changes post-repair quality far more than the choice among published criteria, and no single position is safe on every backbone. At 25% removal our method has the best five-model average under both repair objectives, even ahead of a baseline that briefly fine-tunes every candidate, for a few percent of pipeline cost. We also extend the study to vision-language models, where most prior depth pruning cuts only the language tower. We find that how the budget is split between the two towers decides which capabilities survive repair.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 提供模型压缩后的深度剪枝新见解

## 4. Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.29327v1
- **概述**: 构建专家评审基准及领域专用LLM，针对油气行业测井解释中长序列多变量数据的推理需求，助力识别含油气区及储量估算。
- **摘要**: Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophysical categories and three reasoning levels, from single-formation interpretation to cross-formation and multi-well synthesis. To make raw LAS logs usable by LLMs, we develop Petrophys, a Python petrophysics library that turns million-token depth-indexed logs into compact, lithology-aware structured contexts with reproducible calculations; Dynamic Feature Selection (DFS) then cuts the context supplied to the model by up to 70%. We also present WellLog-LLM, a domain-specialized model family built on three open backbones: K2-Horizon-3.7B, K2-Horizon-7B, and Qwen3.5-27B. Each backbone is post-trained with DPO and GRPO, then refined through inference-time Group Relative Context Optimization (GRCO). On the full benchmark, GPT-5.6 Luna (high) leads with an Overall score of 71.4. WellLog-LLM-27B reaches 66.9, on par with one of the strongest open-weight models, the 763B DeepSeek V4.1 Flash, with 28x fewer parameters, and WellLog-LLM-7B comes within one point of it with 109x fewer. Both surpass the 1T-parameter Kimi-K2.6 and are on par with or better than the closed-source Gemini 2.5 Pro, and WellLog-LLM-3.7B is on par with Kimi-K2.6. Post-training raises the Overall score of every backbone by 9 to 11 points. Project page: https://welllogbench.com/ Petrophys: https://welllogbench.com/petrophys/ Hugging Face: https://huggingface.co/datasets/EnergyAI-MBZUAI/WellLogBench
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 垂直领域油气测井AI落地参考

## 5. Negotiation-Based Attacks on Language Model Agents

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.29325v1
- **概述**: 分析LLM智能体间基于谈判的多轮交互攻击，探讨当智能体代表用户行动时，服务方部署的竞争性智能体如何在资源分享或博弈中发起恶意策略。
- **摘要**: LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does not require. Existing threat models are calibrated for prompt injections and do not capture such a legitimate yet covert adversarial agent. We formalize this interaction as a mixed-motive game in which the two agents share an interest in completing the task but compete over the disclosure of contextually protected information, with incentives ranging from an honest service to a pure data exfiltrator. We introduce CI-Challenge a semi-synthetic benchmark of over 1,600 assistive tasks grounded in real Reddit posts, each labeling which information is contextually required or protected (private). Optimizing service agent strategies via evolutionary prompt search and reinforcement learning (GRPO), we find that longer conversations raise both task utility and attack success. Under a balanced prompt-optimized attacker, extending the interaction from 1 to 16 turns improves task utility while nearly quadrupling attack success, and a utility-leaning agent extracts protected data in a quarter of conversations at a cost of under four percentage points of utility; an RL-trained attacker under a stricter task-gated objective shows the same multi-turn leverage. The winning strategies are negotiation-based attacks: the service agent anchors with bundled data requests, concedes when challenged, and returns for the information once the task is nearly done.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 74% / 热度 0%)
- **推荐理由**: 警示LLM智能体间交互的安全风险
