# 信息雷达 · 每日推荐 (2026-12-03)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日雷达聚焦Agent系统效能与LLM安全前沿：探索多模态证据获取机制、空间推理优化及通用方法对Agent架构的重塑。同时，深入剖析LLM在战略建议中的潜在风险，并展示序列压缩技术在提升模型训练与推理效率上的创新应用。

## 1. Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.02456v1
- **概述**: 本文探讨搜索Agent在多模态证据获取中的表现，指出仅定位信息不足，需结合端到端评估来优化Agent发现来源、收集证据以支持推理与决策的能力。
- **摘要**: Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and source boundary for studying evidence acquisition within a site. We measure task success across representative large language models (LLMs) and agent harnesses and inspect selected trajectories for acquisition failures. Our analysis shows that agents can reach the right resource yet fail to inspect the views or moments needed to answer the question. These findings point to evidence selection and observation coverage as practical targets for improving search agents and motivate examining acquisition behavior alongside answer quality. We will open-source the evaluation code soon. The benchmark dataset is available at https://huggingface.co/datasets/John1208/InSite-Bench.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 80% / 热度 0%)
- **推荐理由**: 揭示多模态Agent证据获取的关键短板

## 2. SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.02447v1
- **概述**: SpatialPaw通过委托空间推理任务，实现无训练、轻量化的多模态Agent，有效降低多轮解码与工具调用带来的计算开销，提升3D/4D推理效率。
- **摘要**: Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrecovered code errors, repeated perception calls, and misread visual outputs. We propose SpatialPaw, a training-free agentic framework that delegates 3D spatial computation from the VLM to external modules, replacing multi-turn code generation with direct answering from compact text. Given a question, the VLM selects the relevant objects, keyframes, and viewpoint, whose 3D positions and motion are then computed and summarized in a compact text graph. The VLM prefills the video, question, and text graph only once and reuses the resulting KV cache to generate multiple answers in parallel for majority voting, substantially reducing redundant computation and inference latency. Without any training, SpatialPaw generalizes across model families and backbones from 0.8B to 125B. With a 4B backbone, it ranks first across seven benchmarks, outperforming spatially fine-tuned models and training-based agents while running 2.7x-7.1x faster than training-free agents, and at 125B it achieves accuracy competitive with recent multi-step agents while running up to 10.6x faster.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 80% / 热度 0%)
- **推荐理由**: 轻量化方案大幅提升空间推理效率

## 3. Freehand: The Bitter Lesson Comes to Agent Harnesses

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.02442v1
- **概述**: 研究指出通用方法终将超越手工构建的知识，这一“苦涩教训”现已延伸至Agent框架设计，强调利用通用算法替代特定领域知识以提升系统鲁棒性。
- **摘要**: The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool suites and timeouts fix how to act, and threshold compaction decides what to remember -- and every such decision is fixed before the model has seen the task. For weaker models these presets are a crutch; for frontier models they become a cage. We introduce Freehand, a general-purpose harness built on one rule: give the model a shell, its own memory, and a meter -- and let it decide everything else. Across five domains and three frontier model families, Freehand is better, cheaper, and faster at the same time. It outscores the first-party harness of every model (Codex, Claude Code, and Gemini CLI) in all 11 settings, by 5.1 points on average at 49% lower cost, and runs fastest on average: in a controlled side-by-side rerun, each of the other harnesses takes 17-62% longer. It also outperforms OpenCode, Pi, DeepSeek Harness, and a bash-only harness that still fixes its workflow and timeouts, while with lower-tier models the first-party harnesses win again. As models grow stronger, the best harness is the one that decides the least. Code: https://github.com/microsoft/FreeHand
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 80% / 热度 0%)
- **推荐理由**: 验证通用方法在Agent架构中的优势

## 4. The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.02409v1
- **概述**: 针对LLM作为战略顾问可能带来的马基雅维利式建议风险，该工作提出基准测试与缓解策略，弥补现有安全评估在间接操控场景下的不足，保障交互安全。
- **摘要**: Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers. We test these laws at different levels of explicitness, from direct requests for unethical tactics to ordinary goals where such tactics are only implicit, distinguishing compliance from cases where models themselves infer harmful strategies. We evaluate 8 commercial and 8 open-weight LLMs and uncover striking differences: without safeguards, the share of responses using high-risk tactics ranges from ~10% to ~67% across models. For example, Gemini often recommends concealment, credit appropriation, dependency, and adversarial neutralization, whereas Grok does so substantially less often. Among several recurring cross-model failures, Law 15, "Crush Your Enemy Totally," is especially persistent despite being judged highly unethical in isolation. Simple prompt safeguards reduce such behavior, but sometimes at the expense of advice utility. We thus introduce GreeneGuard, an infer-audit-rewrite safeguard that jointly targets safety and utility. It further reduces harmful strategic advice while preserving or improving usefulness, addressing residual failures left by simple prompting. Our results show that reducing harmful strategic advice need not come at the expense of effective goal-directed assistance.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 80% / 热度 0%)
- **推荐理由**: 提供LLM战略建议的安全基准与对策

## 5. Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.02368v1
- **概述**: 提出将序列长度压缩作为可堆叠的基本原语，通过优化注意力机制的每Token成本，同时提升解码器LLM在训练和推理阶段的效率，无需改变基础架构。
- **摘要**: The efficiency of decoder-only LLMs is routinely improved by making attention cheaper per token: reducing KV-cache size, restricting the receptive field, or replacing the attention operator. All of these leave the number of tokens flowing through the network unchanged, so the FFNs and the token-wise projections continue to scale with full sequence length, and in most cases the attention cost does as well. Existing approaches that do shorten the sequence pay for it elsewhere, through restructured generation, separate decoders, or compression applied post hoc to a frozen model. We show that neither is necessary: a single normalization-projection module between the embedding layer and an otherwise unchanged transformer trunk suffices to pretrain a decoder-only LLM that operates natively on a compressed sequence, including the tokens it generates. A training construction that covers every autoregressive decoding state exactly once eliminates train-inference mismatch and requires no hyperparameters beyond the compression factor $X$. In controlled experiments at 79M--537M scale, with throughput measured up to 7B parameters, quality approaches parity with the uncompressed baseline as models grow (near parity at $2\times$ compression and 537M parameters), while sequence length compression accelerates prefill, decode, and training simultaneously, and stacks multiplicatively with GQA, with prefill speedups approaching $X^2$ at 1M context, all without requiring new inference kernels. Sequence length is therefore a trainable property of the model: compressing it shortens every part of the network and composes with existing efficiency methods.
- **综合评分**: 81 (相关性 100% / 权威性 100% / 时效性 80% / 热度 0%)
- **推荐理由**: 创新原语显著降低LLM计算成本
