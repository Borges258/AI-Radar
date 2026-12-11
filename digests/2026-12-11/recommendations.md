# 信息雷达 · 每日推荐 (2026-12-11)

> 共推荐 5 条高质量内容，按综合评分排序

## 每日摘要

今日资讯聚焦AI智能体与多模态前沿。dsh-go让DeepSeek Harness手机化运行；MI-MMSearch测试多模态搜索；Cognitive Zeitgeist探索工具对人认知影响；DocTwin应对生成式文档伪造；ASSAY优化智能体失败路径。从便携工具到学术基准，全面解析AI演进方向。

## 1. ccch1mneyyy/dsh-Go

- **来源**: GitHub
- **链接**: https://github.com/ccch1mneyyy/dsh-Go
- **概述**: dsh-go将DeepSeek Harness移植至手机，支持本机运行并远程操控电脑，实现口袋级AI算力与灵活控制。
- **摘要**: dsh-go — DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。
- **作者**: ccch1mneyyy
- **综合评分**: 87 (相关性 75% / 权威性 90% / 时效性 100% / 热度 100%)
- **推荐理由**: 手机端运行Harness，解放移动端算力。

## 2. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.17347v1
- **概述**: MI-MMSearch构建多图像视觉基准，评估多模态大模型利用外部搜索工具进行视觉问答及深度研究的能力。
- **摘要**: Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 多模态搜索新基准，评估MLLM深度研究。

## 3. Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.17326v1
- **概述**: Cognitive Zeitgeist提出交互框架，映射AI工具如何改变人类对社会行为的建模方式及信息获取策略。
- **摘要**: Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases such as Alzheimer's or other forms of dementia. The distribution of our cognitive efforts around how we process information splintered starting with the first songs, cave paintings and all the way to the written books, calculators, websites, mobile phones, Large Language Models (LLMs), Brain-Computer Interfaces (BCIs). This work addresses the spectrum of cognitive abilities impacted by use of multitude of our current and future technologies, providing the summary for future cognitive anthropologists to dig deeper. We offer a multidimensional framework to map the impact on human cognition in temporal, attentional, augmentation, diminishment, and other dimensions. Our framework builds upon analysis of over 160 papers and provides an overview of each tool in the proposed framework and its cognitive impact on each age group. Finally, we introduce KChart interactive tool to be able to track the impact on the human cognition and differentiate between multiple tools.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 洞察工具如何重塑人类社会认知模型。

## 4. DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.17277v1
- **概述**: DocTwin发布配对因子化数据集，专门针对生成式AI伪造的细微文档修改（如字体内改写）进行检测。
- **摘要**: Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of receipts, invoices, multilingual forms and technical documents and three attack scopes, from one spliced field through coupled, semantically consistent edits to a whole regenerated page. One unified evaluation harness asks state-of-the-art vision detectors, general MLLMs and forensics-tuned MLLMs the same questions on the same items: whether the page was altered and which field was, so the two model families can be compared directly on detection and localization. Across twelve zero-shot models, generative document forgery is unsolved: vision detectors are near chance at the page level, and the strongest MLLM flags one genuine page in three. Training on DocTwin lifts both families. A compact vision detector trained on it reaches 0.87 AUC against 0.77 for the best zero-shot model Claude Opus 5, at a fifth of its false-alarm rate (6% against 33%); fine-tuning on the same pages lifts Qwen3-VL-8B from 41% to 75% localization accuracy, above every zero-shot MLLM. As training data, DocTwin carries further than an existing generative training set: at equal size, a detector trained on DocTwin transfers to AIForge-Doc, an outside dataset forged with two unseen generators, while one trained on AIForge-Doc's own training split is at chance on DocTwin.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 85% / 热度 0%)
- **推荐理由**: 破解生成式AI文档伪造检测难题。

## 5. ASSAY: Testing Harness Edits Where the Agent Fails

- **来源**: ArXiv
- **链接**: http://arxiv.org/abs/2612.17171v1
- **概述**: ASSAY通过自动进化测试框架，分析智能体失败轨迹，自动编辑提示词、工具及控制逻辑以提升LLM智能体性能。
- **摘要**: Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it still helps. Across WebShop, ScienceWorld, AppWorld, and GAIA2 with Qwen3.8-27B and DeepSeek V4.1-Flash, ASSAY achieves the highest test score among the evolution methods in all eight settings we evaluate, on average 5.6 points above the strongest baseline under the same rollout budget.
- **综合评分**: 82 (相关性 100% / 权威性 100% / 时效性 84% / 热度 0%)
- **推荐理由**: 自动优化智能体，针对性修复失败路径。
