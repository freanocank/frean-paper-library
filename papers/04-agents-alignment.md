# Agent 自我改进、对齐与具身智能

[返回文献库](../README_ZH.md) · [全部 PDF](../pdf-archive.md) · [来源编号](../discussion-sources.json)

各条目里的问题和研究设想是我收录文章的理由。具体方法和结论请以原文为准。

## P039 · EAU: Environment-Agent-User Co-evolution for Training User-Centric Agents

Min Cai et al. · 2026 预印本

[原文](https://arxiv.org/abs/2610.16523) · [外部 PDF](https://arxiv.org/pdf/2610.16523) · [库内 PDF](../pdfs/04-agents-alignment/P039-EAU-Environment-Agent-User-Co-evolution-for-Training-User-Centric-Agents.pdf)

论文提出的做法，公开代码实际实现了多少？哪些结果可以重复验证？

**研究主题**　Meta-Agent 据反馈修改模拟器、环境、奖励及 RL 配置

**研究关联**　区分研究框架、公开实现与可复现证据。

*收录依据 · 有讨论或历史检索记录（S10）*

---

## P040 · CoEvolve: Training LLM Agents via Agent-Data Mutual Evolution

Shidong Yang et al. · ACL 2026

[原文](https://aclanthology.org/2026.acl-long.1055/) · [外部 PDF](https://aclanthology.org/2026.acl-long.1055.pdf) · [库内 PDF](../pdfs/04-agents-alignment/P040-CoEvolve-Training-LLM-Agents-via-Agent-Data-Mutual-Evolution.pdf)

12 月 12 日，回答把 CoEvolve 与 EAU 放在一起，比较如何利用训练反馈生成新任务。

**研究主题**　轨迹反馈驱动数据与 Agent 共演化

**研究关联**　补充动态任务合成和自我改进对照。

*收录依据 · 原回答的论文清单或对比表（S10、S13、S16）*

---

## P041 · Agent-World: Scaling Real-World Environment Synthesis for Evolving General Agent Intelligence

Guanting Dong et al. · 2026 预印本

[原文](https://arxiv.org/abs/2604.18292) · [外部 PDF](https://arxiv.org/pdf/2604.18292) · [库内 PDF](../pdfs/04-agents-alignment/P041-Agent-World-Scaling-Real-World-Environment-Synthesis-for-Evolving-General-Agent-Intelligence.pdf)

同一张比较表用 Agent-World 说明如何根据能力缺口调整训练环境。

**研究主题**　合成可验证环境任务与能力缺口训练

**研究关联**　比较任务验证、环境合成和反馈速度。

*收录依据 · 原回答的论文清单或对比表（S10、S13、S16）*

---

## P042 · Eureka: Human-Level Reward Design via Coding Large Language Models

Yecheng Jason Ma et al. · ICLR 2024

[原文](https://arxiv.org/abs/2310.12931) · [外部 PDF](https://arxiv.org/pdf/2310.12931) · [库内 PDF](../pdfs/04-agents-alignment/P042-Eureka-Human-Level-Reward-Design-via-Coding-Large-Language-Models.pdf)

同一张比较表列出 Eureka，比较用模型生成奖励函数和调整训练环境的区别。

**研究主题**　利用 LLM 生成迭代奖励代码

**研究关联**　奖励设计与可验证反馈的基线。

*收录依据 · 原回答的论文清单或对比表（S10、S13、S16）*

---

## P043 · Pretraining Data Can Play a Large Role in Misalignment

Jacob Goldman-Wetzler et al. · Anthropic Alignment 2026-12-09

[原文](https://alignment.anthropic.com/2026/pretraining-misalignment/) · [研究笔记](../notes/04-agents-alignment/P043-Pretraining-Data-Can-Play-a-Large-Role-in-Misalignment.research-notes.md)

预训练数据过滤前后的行为差异怎么测？文中几个概率各自以什么为前提？

**研究主题**　预训练数据消融与失对齐

**研究关联**　研究训练数据、内部机制和行为变化。

*收录依据 · 有讨论或历史检索记录（S11）*

---

## P044 · OpenVLA: An Open-Source Vision-Language-Action Model

Moo Jin Kim et al. · CoRL 2024

[原文](https://arxiv.org/abs/2406.09246) · [外部 PDF](https://arxiv.org/pdf/2406.09246) · [库内 PDF](../pdfs/04-agents-alignment/P044-OpenVLA-An-Open-Source-Vision-Language-Action-Model.pdf)

通用模型能调用动作接口，和翻译时调用记忆库、术语库有什么相似之处？这是关联阅读，没找到对这篇文章的单独评语。

**研究主题**　开放权重视觉语言动作模型

**研究关联**　专用模型与通用模型加工具的对照。

*收录依据 · 关联阅读，未确认单独讨论（S05）*

---

<a id="p051"></a>

## P051 · Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity

Zhening Li et al. · arXiv · 2026

[原文](https://arxiv.org/abs/2609.26891)

框架只提供几个基础操作，智能体自己能搭出哪些工具？

**最早查到的记录**　2026-12-12 · 比较同期论文时，回答将 Harness as a Language 简称为 JAZ，并给出了预印本编号。

*收录依据 · S16 · [回查线索](06-pending.md)*

---

<a id="p052"></a>

## P052 · RLVR from Within: Learning to Ask to Elicit Intrinsic Rewards for Test-Time Reasoning

Kuang-Da Wang et al. · NeurIPS 2026 · Meta-Agents Workshop

[原文](https://rl-bandits-lab.github.io/AskR/) · [作者提供的全文](https://rl-bandits-lab.github.io/AskR/static/pdfs/AskR_paper.pdf)

没有外部标准答案时，模型能借助自己提出的子问题检查推理吗？

**最早查到的记录**　2026-12-12 · 同一次比较中，RLVR from Within 对应作者的 AskR 项目。项目页提供论文全文。

*收录依据 · S16 · [回查线索](06-pending.md)*

---

<a id="p053"></a>

## P053 · Search Pathology Diagnosis for Automated Discovery

Alistair Cheong Liang Chuen et al. · arXiv · 2026

[原文](https://arxiv.org/abs/2612.05687)

一轮实验到底提供了新证据，还是把试过的方案又跑了一遍？

**最早查到的记录**　2026-12-12 · 同一次比较中，Search Pathology 后面附有完整题名和预印本编号。

*收录依据 · S16 · [回查线索](06-pending.md)*

---

<a id="p055"></a>

## P055 · Homeopathic Learning: Diluting poisoned fine-tuning data can strengthen its effect

Matt Clarke et al. · arXiv · 2026

[原文](https://arxiv.org/abs/2611.10110) · [Anthropic 解读](https://alignment.anthropic.com/2026/homeopathic-learning/)

同一批有问题的样本混入正常数据后，为什么有时影响反而更大？

**最早查到的记录**　2026-11-17 · 讨论 Homeopathic Learning 时，原记录同时给出了 Anthropic 的文章和预印本编号。

*收录依据 · S18 · [回查线索](06-pending.md)*
