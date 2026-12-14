# 机制可解释性与游戏 Agent

[返回文献库](../README_ZH.md) · [全部 PDF](../pdf-archive.md) · [来源编号](../discussion-sources.json)

各条目里的问题和研究设想是我收录文章的理由。具体方法和结论请以原文为准。

## P001 · Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task

Kenneth Li et al. · ICLR 2023

[原文](https://arxiv.org/abs/2210.13382) · [外部 PDF](https://arxiv.org/pdf/2210.13382) · [库内 PDF](../pdfs/01-interpretability-nethack/P001-Emergent-World-Representations-Exploring-a-Sequence-Model-Trained-on-a-Synthetic-Task.pdf)

从隐藏状态里读出棋局，和模型真的用它来落子，怎么区分？线性探针的输出和模型原来的解码结果又差在哪儿？

**研究主题**　Othello-GPT 的棋盘表征与线性探针

**研究关联**　在 NetHack 中分别测试模型是否记住地图，以及选方向时是否用到了地图。

*收录依据 · 有讨论或历史检索记录（S04、S14）*

---

## P002 · Emergent Linear Representations in World Models of Self-Supervised Sequence Models

Neel Nanda, Andrew Lee, Martin Wattenberg · BlackboxNLP 2023

[原文](https://aclanthology.org/2023.blackboxnlp-1.2/) · [外部 PDF](https://aclanthology.org/2023.blackboxnlp-1.2.pdf) · [库内 PDF](../pdfs/01-interpretability-nethack/P002-Emergent-Linear-Representations-in-World-Models-of-Self-Supervised-Sequence-Models.pdf)

作者怎么发现棋盘表征会随行棋方切换？有什么证据能区分绝对位置和当前行棋方的视角？

**研究主题**　当前行动方相对坐标下的线性表征

**研究关联**　比较相对与绝对坐标，设计探针。

*收录依据 · 有讨论或历史检索记录（S04）*

---

## P003 · Playing NetHack with LLMs: Potential & Limitations as Zero-Shot Agents

Dominik Jeurissen et al. · IEEE CoG 2024

[原文](https://arxiv.org/abs/2403.00690) · [外部 PDF](https://arxiv.org/pdf/2403.00690) · [库内 PDF](../pdfs/01-interpretability-nethack/P003-Playing-NetHack-with-LLMs-Potential-Limitations-as-Zero-Shot-Agents.pdf)

用自然语言玩 NetHack，哪些事是模型自己做的，哪些靠外部技能完成？

**研究主题**　NetPlay、语言模型规划与技能工具

**研究关联**　对比接口、动作与失败类型。

*收录依据 · 阅读清单（S04、S14）*

---

## P004 · BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games

Davide Paglieri et al. · ICLR 2025

[原文](https://arxiv.org/abs/2411.13543) · [外部 PDF](https://arxiv.org/pdf/2411.13543) · [库内 PDF](../pdfs/01-interpretability-nethack/P004-BALROG-Benchmarking-Agentic-LLM-and-VLM-Reasoning-On-Games.pdf)

比较游戏里的空间推理、探索和长期规划，能用哪些行为指标？这篇在阅读清单里，没找到单独的讨论记录。

**研究主题**　游戏环境中的空间推理、探索、长期规划

**研究关联**　选择行为指标，不以 benchmark 代替内部证据。

*收录依据 · 阅读清单（S04、S14）*

---

## P005 · How to use and interpret activation patching

Stefan Heimersheim, Neel Nanda · 2024 预印本

[原文](https://arxiv.org/abs/2404.15255) · [外部 PDF](https://arxiv.org/pdf/2404.15255) · [库内 PDF](../pdfs/01-interpretability-nethack/P005-How-to-use-and-interpret-activation-patching.pdf)

要比较翻译和 NetHack 两类任务里的激活替换，先得选好对照输入和干预位置。

**研究主题**　激活修补的设计、指标和解释边界

**研究关联**　clean/corrupt 对照及干预位置；恢复分数不等于完整机制。

*收录依据 · 阅读清单（S04、S12、S14）*

---

## P006 · Towards Best Practices of Activation Patching in Language Models: Metrics and Methods

Fred Zhang, Neel Nanda · ICLR 2024

[原文](https://arxiv.org/abs/2309.16042) · [外部 PDF](https://arxiv.org/pdf/2309.16042) · [库内 PDF](../pdfs/01-interpretability-nethack/P006-Towards-Best-Practices-of-Activation-Patching-in-Language-Models-Metrics-and-Methods.pdf)

候选词的分数变了，完整回答会跟着变对吗？

**研究主题**　激活修补方法与指标比较

**研究关联**　比较 logit difference、反事实输入与随机对照。

*收录依据 · 阅读清单（S04、S12、S14）*

---

## P007 · A Behavioural and Representational Evaluation of Goal-Directedness in Language Model Agents

Raghu Arghal et al. · ICML 2026（[预印本说明](https://arxiv.org/abs/2602.08964)）

[原文](https://arxiv.org/abs/2602.08964) · [外部 PDF](https://arxiv.org/pdf/2602.08964) · [库内 PDF](../pdfs/01-interpretability-nethack/P007-A-Behavioural-and-Representational-Evaluation-of-Goal-Directedness-in-Language-Model-Agents.pdf)

如果能读出正确的方向，为什么 Agent 还会走错？

**研究主题**　网格导航中目标导向行为与内部表征

**研究关联**　对照目标方向探针与路径干预。

*收录依据 · 阅读清单（S04、S14）*

---

## P008 · Among Us: A Sandbox for Measuring and Detecting Agentic Deception

Satvik Golechha, Adrià Garriga-Alonso · NeurIPS 2025

[原文](https://proceedings.neurips.cc/paper_files/paper/2025/hash/105c4de1195135fae4974aa8c5e27bbf-Abstract-Conference.html) · [外部 PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/105c4de1195135fae4974aa8c5e27bbf-Paper-Conference.pdf) · [库内 PDF](../pdfs/01-interpretability-nethack/P008-Among-Us-A-Sandbox-for-Measuring-and-Detecting-Agentic-Deception.pdf)

列在早期阅读清单里，没找到单独的讨论记录。可参考其中检测欺骗行为的方法。

**研究主题**　社交推理游戏中的欺骗与激活检测

**研究关联**　区分策略检测相关性和因果控制。

*收录依据 · 阅读清单（S04）*

---

## P009 · Represented but Not Used: Value-Policy Dissociation in LLM Agents

Yuzhang Luo, Mohamed Aghzal, Liangming Pan, Ziyu Yao · 2026 预印本

[原文](https://arxiv.org/abs/2611.10457) · [外部 PDF](https://arxiv.org/pdf/2611.10457) · [库内 PDF](../pdfs/01-interpretability-nethack/P009-Represented-but-Not-Used-Value-Policy-Dissociation-in-LLM-Agents.pdf)

NetHack 实验里有个相近的问题。模型能判断哪个方向更好，最后却未必往那边走。

**研究主题**　动作价值可读出但策略仍可能错误

**研究关联**　比较 value-policy dissociation、steering 与 patching。

*收录依据 · 阅读清单（S04、S14）*

---

## P010 · NetHack+: A Configurable Environment for Long-Horizon Agent Research

Jonathan Liu, Alex L. Zhang, Seth Karten · 2026 预印本

[原文](https://arxiv.org/abs/2612.06161) · [外部 PDF](https://arxiv.org/pdf/2612.06161) · [库内 PDF](../pdfs/01-interpretability-nethack/P010-NetHack-A-Configurable-Environment-for-Long-Horizon-Agent-Research.pdf)

要反复测试同一局面，能不能先保存环境状态，再从同一个位置开始？

**研究主题**　可配置 NetHack 环境和状态检查点

**研究关联**　可恢复状态、重复试验和长期决策评估。

*收录依据 · 阅读清单（S04、S14）*

---

<a id="p054"></a>

## P054 · Beneath the Surface of Chains-of-Thought: A Mechanistic Interpretation of Reasoning Operations in LLMs

Seogyeong Jeong et al. · EMNLP 2026

[原文](https://aclanthology.org/2026.emnlp-main.2644/) · [最初讨论的版本](https://arxiv.org/abs/2609.04753v1)

模型写出不同的推理步骤时，内部表征的变化能用字词和位置解释多少？

**最早查到的记录**　2026-09-18 · 学习笔记引用了 2609.04753v1。这里列出后来发表的 EMNLP 版本。

*收录依据 · S17 · [回查线索](06-pending.md)*
