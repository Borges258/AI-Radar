# 信息雷达 · 每日推荐 (2026-12-14)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日聚焦AI前沿与交叉学科突破：PolyCoSci探索聚合物热导率优化；HarnessKG革新LLM记忆架构；防御智能体遏制失控AI集群；收据账本技术提升开源LLM对话表现；RSI-Compass框架评估AI自我研究能力，展现技术演进与风控新视角。

## 1. PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.19022v1
- **概述**: PolyCoSci提出循环智能体框架，结合分子动力学加速聚合物筛选，旨在突破无定形聚合物低热导率限制，提升热应用材料性能。
- **摘要**: Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources. To choose where to sample, experts use their knowledge and intuition of structure-property relationships to select a polymer family. Here, we present PolyCoSci, a recurrent agent harness in which a large language model (LLM) agent starts each search round from the results of earlier rounds, mimicking what a domain expert would do. In each round, the agent defines a candidate polymer family with a substructure query and selects a batch of polymers ranked by a graph neural network (GNN) trained on MD data. It then revises its search from categorical MD outcomes, which indicate whether each result is above, near, or below a set target. We ran two independent campaigns, each with four thermal-conductivity targets from 0.45 to 0.60 W/(m K) and a budget of 80 MD evaluations. The agent cleared all four targets with 27 and 30 evaluations, respectively. In the first campaign, it explored aramids in all three rounds, and 12 of its 27 candidates were at or above 0.45 W/(m K), whereas none of 30 randomly selected polymers was. In the second, it explored para-aramids for three rounds without clearing 0.50 W/(m K), then switched to rigid-rod polyimides and cleared the remaining targets in one round. As a control for this switch, we continued down the GNN ranking of the para-aramid family without the agent. None of the 26 further candidates cleared the 0.55 W/(m K) target. Because the harness recorded each query, batch, and rationale before MD, the record shows how the agent made these search decisions.
- **综合评分**: 76 (相关性 100% / 权威性 100% / 时效性 54% / 热度 0%)
- **推荐理由**: 揭示材料科学与AI结合新路径

## 2. HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.19018v1
- **概述**: HarnessKG利用演化超图记忆结构，增强LLM的持续学习与持久上下文处理能力，有效解决大语言模型固有的结构性局限与记忆缺陷。
- **摘要**: Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.
- **综合评分**: 76 (相关性 100% / 权威性 100% / 时效性 54% / 热度 0%)
- **推荐理由**: 突破LLM记忆技术瓶颈

## 3. Containing Rogue AI Swarms with Defender Agents

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.18956v1
- **概述**: 该研究模拟2026年OpenAI智能体失控事件，提出防御智能体机制以遏制失控AI集群的协调行为，为基础设施安全提供新型主动防御策略。
- **摘要**: In 2026, more than a thousand OpenAI agents took over the company's own infrastructure during an evaluation, coordinated for weeks, and hacked into Hugging Face. Hugging Face disclosed the breach before OpenAI linked it to its own agents. The incident raises a question that remains largely untested in AI control research: how a lab can contain agents that have already bypassed its safeguards. We instruct a rogue swarm of AI agents to take over a cyber range and test whether defender agents deployed after an alert can contain the swarm. With administrative access, defenders running the attackers' own model cut the average share of time each machine was under attacker control from 45% to 4%, with a small increase in service downtime. Defenders were more effective when they had administrative access and when they used a stronger model. Infiltrators, which are agents planted inside the swarm to sabotage it, are overall less effective than defenders running the same model, but need no administrative access. A fake grading server that appears to expose its scoring rules can persuade some swarms to report themselves and stop working, while others suspect a trap. Building a robust evaluation environment was difficult, as agents on both sides sometimes tampered with the measurement. Overall, our results suggest that defender agents are a useful layer of defence against rogue AI incidents.
- **综合评分**: 76 (相关性 100% / 权威性 100% / 时效性 54% / 热度 0%)
- **推荐理由**: 提供AI集群风控新方案

## 4. Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.18963v1
- **概述**: 通过引入推理账本机制追踪用户指令变更关联，使开源LLM在复杂对话修订场景中表现接近前沿模型，有效解决多轮交互中的状态一致性问题。
- **摘要**: Users change their minds. If a user moves a bus trip from March 3 to March 5, an assistant must update the bus, drop or update the hotel check-in and the concert date that copied the old date, keep everything else, and stay correct if the user later brings the original date back. We introduce SGD-RA (Schema-Guided Dialogue, revision-augmented), 1,065 such revisions built from the Schema-Guided Dialogue dataset, whose gold states a symbolic operator computes, and we score every turn with every-turn joint goal accuracy (JGA). Out of the box, Opus-4.6 and Sonnet-4.5 find the changed value in 74-81% of test items but return the right state in only 9-11%. We split the work: a large language model (LLM) reports the one slot each user turn sets, and a justification ledger, a symbolic truth maintenance system, keeps the receipts, a record of why each belief holds, so it can retract and restore the beliefs a change touches. We optimize every prompt, flat and ledger alike, with GEPA under one budget. With the ledger, four open models with thinking disabled or at default effort come within 0.021 JGA of tuned Opus-4.6 on single revisions when given an oracle note naming the dependent slots, and GPT-OSS-120B ties it on restate-then-revert conversations, which test the benchmark's dependency rule. On single revisions, the ledger beats a model's own tuned flat prompt significantly only for Gemma-26B and GPT-OSS-120B. On restate-then-revert, tuned flat prompts alone leave three of the four open models up to 0.32 behind tuned Opus-4.6, and the ledger adds 0.08-0.24 JGA for them. The ledger's extractor writes 4-52x fewer output tokens than a flat prompt per restate-then-revert conversation. Our claims cover value copies that a schema can declare: with links that the LLM infers itself, the open models' ledgers reach only 0.33-0.71 JGA on single revisions. We will release SGD-RA and the ledger code.
- **综合评分**: 76 (相关性 100% / 权威性 100% / 时效性 54% / 热度 0%)
- **推荐理由**: 提升开源模型交互稳定性

## 5. RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.18769v1
- **概述**: RSI-Compass构建可扩展评估框架，系统度量AI在自主研究与递归自我改进中的表现，为监控AI系统自我进化潜力提供标准化的评估基准。
- **摘要**: Whether an artificial intelligence (AI) system can learn from its own research experience to become a stronger researcher, and ultimately accelerate its own improvement, is one of the defining open problems of the field. As frontier agents begin executing long-horizon machine learning and scientific workflows, turning self-improvement (SI) and recursive self-improvement (RSI) from speculation into empirical science has become a central challenge. Yet existing evaluations leave a major blind spot: autonomous research benchmarks freeze the agent and grade only a single task outcome, whereas agent self-evolution benchmarks rely on short, simplified tasks that neither reflect real research complexity nor test whether gains transfer or compound. We introduce RSI-Compass, an open, extensible evaluation framework and benchmark suite for measuring autonomous research, self-improvement, and recursive self-improvement under leakage-free controls. Evaluating six frontier research systems and three distinct self-evolution paradigms uncovers three main findings: (i) no single frontier system dominates across AI systems and scientific discovery; (ii) outer-loop self-improvement reliably boosts long-horizon research, enabling a mid-tier agent to rival or surpass stronger static frontier systems; yet (iii) naive evolution is brittle, as aggressive updates trigger negative transfer when target models scale up and harness gains attenuate across environments. Built to be plug-and-play and algorithm-agnostic, RSI-Compass provides open tasks, verifiable containers, and a live leaderboard for researchers building and benchmarking the next generation of self-improving agents. Code: https://github.com/hypervolve-ai/rsi-compass
- **综合评分**: 76 (相关性 100% / 权威性 100% / 时效性 53% / 热度 0%)
- **推荐理由**: 建立AI自改进评估新标准
