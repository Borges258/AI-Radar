# 信息雷达 · 每日推荐 (2026-12-09)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

本期聚焦AI前沿与实用工具：开源语音交互代理AmphionLive实现全双工实时对话；视频生成研究通过视觉程序强化时空控制；RL智能体OSCP优化状态变化预测提升学习效率；同时关注AI在谈判中的影响力评估，以及本地化多账户邮件客户端Minimail的开发进展。

## 1. Show HN: Minimail – A Gmail client for multiple accounts and AI agents

- **来源**: Hacker News
- **链接**: https://github.com/riseandignite/minimail
- **概述**: Minimail是一款本地运行的Gmail客户端，支持多账户管理并集成Claude Code，旨在解决现有软件过度推销AI功能的痛点，为用户提供更纯粹、高效的邮件体验。
- **摘要**: I have multiple Gmail accounts and got tired of Spark upselling me AI features. So I decided to build my own email client.<p>It runs locally, uses my Claude Code subscription and connects to Claude&#x2F;Codex when I need them. It&#x27;s free and open source.<p>How I use it:<p>1. All my Gmail accounts sit in one inbox<p>2. From time to time I ask Claude or Codex to read, draft or send something over MCP<p>3. Claude CLI does summaries, tags, drafts and auto-spam<p>4. Unsubscribe from promotions and marketing email in one click, snooze things, view mail as plain text and keep images off, so senders don&#x27;t know I opened it<p>What it can&#x27;t, yet:<p>1. It&#x27;s local, so no mobile support<p>2. Gmail only<p>3. No local models support. AI features use Claude CLI, so that text goes to Anthropic<p>You can run a quick demo without connecting anything: &quot;bun i &amp;&amp; bun run demo&quot;.
If you want to use it after, you have to create a Google Cloud OAuth client to connect Gmail, takes under 5 minutes.<p>I know that many spend hours in email every day and want to optimize&#x2F;automate different things.
I see Minimail as a primitive or starting point for others to build on.
So fork it and tell your Claude&#x2F;Codex what you wish your Gmail would do.<p>Any feedback is welcome.
- **作者**: nick_wolf
- **综合评分**: 85 (相关性 100% / 权威性 80% / 时效性 84% / 热度 53%)
- **推荐理由**: 本地高效管理多账户，拒绝臃肿AI捆绑

## 2. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.13684v1
- **概述**: AmphionLive是开源的全双工语音交互代理，发布数据集与模型，支持实时语音对话，为研究自然流畅的语音交互系统提供了完整的开发框架和测试工具。
- **摘要**: We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, $τ$-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io
- **综合评分**: 83 (相关性 100% / 权威性 100% / 时效性 89% / 热度 0%)
- **推荐理由**: 全双工开源语音代理，交互更自然

## 3. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.13678v1
- **概述**: 提出视觉程序作为统一词汇表，用于可控视频生成。通过引入布局、运动和时序的密集控制信号，显著提升了生成视频在时空维度上的精确度和创作自由度。
- **摘要**: Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing, stacking order, and camera movement) in a unified control space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents to author and revise predictably. We introduce Program2Video, which controls video with compact visual programs written in our domain-specific language (DSL), from which a compiler computes the motion. The compiled program is rasterized into a control video that can be previewed and edited before a video model is invoked. Heterogeneous controls compile into one shared vocabulary and can be combined, and users edit the programs directly, either as text or through an interactive control UI. For training, we extract keyframes from augmented professional motion-graphics templates, whose deterministic execution gives the exact geometry and timing of every entity, and fine-tune a pretrained video diffusion transformer with low-rank adapters. Trained solely on motion graphics, the model follows these programs more closely than existing controls, including on realistic videos and editing. On realistic and motion-graphics benchmarks with exact spatiotemporal references, Program2Video achieves better geometric and temporal accuracy than multiple baselines and commonly used input representations, which a user study and a VLM judge additionally confirm. On Physics-IQ Verified, it lifts the base model Wan 2.2 by +12 pts. Code and benchmarks will be released upon acceptance. Project webpage at https://program2video.github.io/
- **综合评分**: 83 (相关性 100% / 权威性 100% / 时效性 89% / 热度 0%)
- **推荐理由**: 视觉程序提升视频时空控制精度

## 4. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.13675v1
- **概述**: OSCP通过有序状态变化预测增强强化学习监督，帮助基于基础模型构建的智能体在有限环境交互中更高效地学习复杂任务，提升智能体决策能力。
- **摘要**: As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon task. We propose OSCP (Ordered State-Change Prediction), an auxiliary prediction method for RL of foundation model agents. In each policy update iteration, OSCP reuses the rollouts collected by the current policy, extracts task-relevant state changes from successful trajectories, and orders them in time to form auxiliary prediction targets. At multiple interaction steps, the interaction history and a prediction instruction form an auxiliary query, and the ordered state changes from that step until successful task termination serve as its target. The shared policy model learns to predict these targets with an autoregressive cross-entropy loss that is optimized jointly with the RL objective, so action learning also receives supervision from multi-step state evolution. With Qwen2.5-7B-Instruct, OSCP reaches average task success rates of 84.6% on ALFWorld and 73.9% on WebShop, outperforming GRPO by 9.5 and 5.8 percentage points and PaW by 6.5 and 3.4 percentage points, respectively. On ScienceWorld, it needs 40.6% fewer collected rollouts than GRPO to reach a 40% training success rate. OSCP requires no additional environment interaction or separate world model, and it adds no inference-time cost.
- **综合评分**: 83 (相关性 100% / 权威性 100% / 时效性 89% / 热度 0%)
- **推荐理由**: 状态预测优化智能体强化学习效率

## 5. Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.13673v1
- **概述**: 研究评估AI系统在战略对话中的说服与谈判能力，通过结果导向的过程分析，量化AI作为社会行动者对决策的影响，为理解人机交互中的社会行为提供新视角。
- **摘要**: AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judges can score the behavior, but agreement with human raters, their standard validation, shows that the judge scores as a rater would, not that what it scores corresponds to the actual outcome. We ask what recorded outcomes alone can establish about such a judge, using one simple test: given a theory-grounded rubric, do an LLM judge's reply-level and trajectory-level scores predict the final decision, at each stage of the interaction? In negotiation, under a strong reasoning judge, our rubric's scores cut held-out prediction error by 39.3% in the final quartile of the interaction. A generic natural-language-generation quality rubric, scored by the same judge, cuts it by 4.3%, and adds nothing beyond explicitly stated agreements and refusals, where ours still does. The behaviors our rubric scores predict success early in the interaction and failure late, an effect that whole-conversation scoring averages away. Human raters applying the same rubric agree with a lower-cost judge as closely as they agree with each other, and their scores predict the decisions comparably. With only the rubric swapped, the instrument transfers to persuasion for charitable donation, where the outcome is a human's decision to donate, cutting prediction error by 27.0% in the final quartile while the generic rubric under that same judge does no better than the base rate. The instrument gives developers behavior-level feedback and researchers a measure of how an agent's behavior relates to the decisions people make.
- **综合评分**: 83 (相关性 100% / 权威性 100% / 时效性 89% / 热度 0%)
- **推荐理由**: 量化AI谈判说服力，洞察社会交互
