# 信息雷达 · 每日推荐 (2026-12-04)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦LLM Agent安全与推理效率。重点解析多表面攻击风险及投机解码的外部性调控，深入探讨多智能体交接中的信息留存机制，并展示PaddleOCR在文档结构化及工业级人岗匹配小模型应用中的前沿进展，兼顾安全、效率与落地。

## 1. PaddlePaddle/PaddleOCR

- **来源**: GitHub
- **链接**: https://github.com/PaddlePaddle/PaddleOCR
- **概述**: PaddleOCR是一个轻量级工具包，能将任意PDF或图像文档转化为结构化数据，支持100多种语言，旨在弥合图像/PDF与大型语言模型之间的鸿沟。
- **摘要**: Turn any PDF or image document into structured data for your AI. A powerful, lightweight OCR toolkit that bridges the gap between images/PDFs and LLMs. Supports 100+ languages.
- **作者**: PaddlePaddle
- **综合评分**: 86 (相关性 75% / 权威性 95% / 时效性 87% / 热度 100%)
- **推荐理由**: 支持百种语言，高效实现文档与LLM互通。

## 2. Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.04309v1
- **概述**: 该研究指出LLM代理暴露多个攻击面（如用户消息、系统提示等），现有研究通常通过注入特定内容来测试安全性，强调了代理最薄弱环节决定其整体安全。
- **摘要**: Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind each malicious prompt to a fixed attack surface. In this paper, we systematically study how the attack surface affects success by delivering the same attack through different surfaces of an agent. We further study whether a chat LLM is vulnerable to such agentic-style multi-surface attacks when provided with a synthetic agentic context payload. Finally, we study what happens when an agent or LLM is attacked through multiple surfaces simultaneously. We evaluate nine common agent attack surfaces across five large language models and four existing benchmarks. Our extensive experiments show that routing the same malicious prompts through a more vulnerable surface can increase the attack success rate (ASR) by up to 100% relative to the baseline surface. We also show that chat LLMs are similarly vulnerable to agentic multi-surface attacks when we use fake agent-like context payloads. We find that attacking multiple surfaces simultaneously can significantly increase the ASR. However, attacking more surfaces does not necessarily yield a higher ASR and can even make an agent more resistant to attacks, as surfaces can interact both positively and negatively. Based on our findings, we propose a novel multi-surface attack (MSA) approach for any agent or chat LLM that can increase the attack success rate by up to 100%. Finally, we release a comprehensive multi-surface attack benchmark constructed by adapting attacks from four existing benchmarks using our methodology.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 77% / 热度 0%)
- **推荐理由**: 揭示LLM Agent最薄弱环节的安全风险。

## 3. Cadence: Regulating the Speculation Externality in LLM Serving

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.04294v1
- **概述**: 论文提出Cadence方法以调节LLM服务中投机解码带来的外部性成本，分析均值吞吐量下的潜在代价，优化小模型起草与目标模型验证的推理效率。
- **摘要**: Speculative decoding (SD) speeds up LLM inference: a small model drafts several tokens, which the target model verifies in one pass. Speculating for mean throughput hides a cost: every request in a batch waits through the same decode step, so one request's draft tokens can lengthen the step for all, while only requests whose draft tokens are accepted are repaid. We call this shared cost the speculation externality: the step's latency beyond one autoregressive (AR) step, which generates one token per request. Acceptance varies across requests and over time, and requests with too few accepted draft tokens regress, running slower than under AR decoding. In one step with 112 requests, SGLang's default SD (SGL-SD) raises throughput 13% over AR decoding while 26% of requests regress. We introduce Cadence, a per-step controller that caps each request's delay, the time it loses compared with AR steps. Every step generates at least one token per request, so the most a step can add to any request's delay is its latency beyond one AR step, known before drafting. The caps therefore reduce to one allowed step latency, set by the request closest to its cap. Within this limit, an all-or-none floor makes every speculative step verify each request's first draft token whenever there is headroom for one per request. Cadence then fills the rest of each possible step within this limit with the draft tokens expected to add the most utility, using one offline acceptance curve, the same for every request, and runs the one that an operator's utility scores highest. On Qwen3-32B under high load (33.8 requests/s on average), Cadence raises throughput 1.30x over AR decoding and 1.26x over SGL-SD while cutting the regression rate, the share of requests that regress, from SGL-SD's 31.4% to 0.53%.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 77% / 热度 0%)
- **推荐理由**: 创新调控投机解码成本，提升推理性价比。

## 4. What Survives Preregistered Testing in Multi-Agent Handoffs?

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.04274v1
- **概述**: 研究探讨在多智能体并行处理请求时，经过预注册测试后哪些信息能在子代理交接中幸存，关注编排器拆分请求后的信息一致性与完整性。
- **摘要**: A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge. We varied whether subagents see the full request or a brief, whether they return summaries or structured records, and whether the merger rereads the request. No interface effect held up across task sets. Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44). Visibility and handoff-form effects varied across three task sets (I^2 = 86% and 87%). Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating. A replication on five new models, including two GPT-6.1 tiers, added equivalence tests. Every interface contrast (visibility, rereading, handoff form) stayed within +/-10 points for the GPT-6.1 tiers, gpt-oss-20b and Gemma-4-12B. Only GLM-4.7-Flash differed, and only where its outputs hit the length limit. A single agent reading the whole request was the cheapest design for every model, never dominated on quality and cost. With GPT-6.1 it cost under a fifth of any parallel design. Builders should start from a single context and test handoff designs on many task sets.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 77% / 热度 0%)
- **推荐理由**: 量化多智能体交接中的信息留存与一致性。

## 5. Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.04106v1
- **概述**: 该文展示小语言模型在工业人岗匹配中的多任务后训练流程，从监督微调冷启动过渡到强化学习，解决大模型在招聘平台在线管道中部署困难的问题。
- **摘要**: Job-person matching is a core component of recruitment platforms. Large language models (LLMs) judge semantics better, yet deploying them here is difficult: online pipelines bound latency and concurrency, API and self-hosted inference costs scale with volume, and long chain-of-thought (CoT) tightens both. We study two scenarios and a low-cost path: resume screening must return a verdict in one minute, replacing a per-call external API with a self-hosted model; ad-invitation ranking must consume all JD-resume pairs in about ten minutes, so any slowdown misses the window. They leave one feasible region: a single small model with no-CoT inference. We build on Qwen3-4B and organize JD dimension extraction, dimension-level matching, and overall matching into a capability ladder, with independent samples and one distillation pipeline for two-stage training: an SFT cold start followed by GSPO-based reinforcement learning (RL). On stratified evaluation sets (4,388/3,587/4,093), SFT (E9) raises the exact-match rate of both structured tasks from 23.0/14.2 to 72.4/59.8, and RL4 further to 88.4/64.1; overall matching stays near 0.64. Dimension extraction exceeds Qwen3.7-Max and DeepSeek-V4-Pro, dimension-level matching trails them by 3.6-7.8 pp yet beats Qwen3.7-Plus and DeepSeek-V4-Flash, and overall matching trades wins and losses with all four. RL gains shrink with reward verifiability: largest on extraction; on noisy semantic judgment, SFT must come first, with RL as conditional refinement. Online experiments yield two re-ranking rules: the LLM re-ranking increment concentrates in a pCVR band, where in-band weighting helps, with limited cross-band gain; after rollout by job family, HR positive feedback rises in soft-semantic families and falls in hard-skill families, canceling out globally. LLM intervention in re-ranking should thus be opened by band and job family, not at full volume.
- **综合评分**: 80 (相关性 100% / 权威性 100% / 时效性 75% / 热度 0%)
- **推荐理由**: 小模型实现工业级人岗匹配的高效落地。
