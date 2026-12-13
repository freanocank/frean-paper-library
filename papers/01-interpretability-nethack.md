# 机制可解释性与游戏 Agent

## P001 · Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task

Kenneth Li et al. · ICLR 2023

[原文](https://arxiv.org/abs/2210.13382) · [PDF](https://arxiv.org/pdf/2210.13382)

**技术内容：** Othello-GPT 的棋盘表征与线性探针

**讨论证据：** 明确讨论或历史检索支持（S04、S14）

**当时的讨论：** 用户追问 W·h、探针与正常 decoder 输出的区别；读出的信息是否参与决策？

**研究关联：** 用于 NetHack 地图与方向表征；区分可解码与因果使用。

---

## P002 · Emergent Linear Representations in World Models of Self-Supervised Sequence Models

Neel Nanda, Andrew Lee, Martin Wattenberg · BlackboxNLP 2023

[原文](https://aclanthology.org/2023.blackboxnlp-1.2/) · [PDF](https://aclanthology.org/2023.blackboxnlp-1.2.pdf)

**技术内容：** 当前行动方相对坐标下的线性表征

**讨论证据：** 明确讨论或历史检索支持（S04）

**当时的讨论：** 用户追问作者如何发现黑白棋视角切换、有什么证据、是否交替扮演双方。

**研究关联：** 比较相对与绝对坐标，设计探针。

---

## P003 · Playing NetHack with LLMs: Potential & Limitations as Zero-Shot Agents

Dominik Jeurissen et al. · IEEE CoG 2024

[原文](https://arxiv.org/abs/2403.00690) · [PDF](https://arxiv.org/pdf/2403.00690)

**技术内容：** NetPlay、语言模型规划与技能工具

**讨论证据：** 阅读清单或研究材料（S04、S14）

**当时的讨论：** 自然语言游玩 NetHack，比较外部技能和模型自身能力。

**研究关联：** 对比接口、动作与失败类型。

---

## P004 · BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games

Davide Paglieri et al. · ICLR 2025

[原文](https://arxiv.org/abs/2411.13543) · [PDF](https://arxiv.org/pdf/2411.13543)

**技术内容：** 游戏环境中的空间推理、探索、长期规划

**讨论证据：** 阅读清单或研究材料（S04、S14）

**当时的讨论：** NetHack 实验阅读路线；没有单独评语。

**研究关联：** 选择行为指标，不以 benchmark 代替内部证据。

---

## P005 · How to use and interpret activation patching

Stefan Heimersheim, Neel Nanda · 2024 预印本

[原文](https://arxiv.org/abs/2404.15255) · [PDF](https://arxiv.org/pdf/2404.15255)

**技术内容：** 激活修补的设计、指标和解释边界

**讨论证据：** 阅读清单或研究材料（S04、S12、S14）

**当时的讨论：** 翻译与 NetHack 可解释性都涉及激活替换。

**研究关联：** clean/corrupt 对照及干预位置；恢复分数不等于完整机制。

---

## P006 · Towards Best Practices of Activation Patching in Language Models: Metrics and Methods

Fred Zhang, Neel Nanda · ICLR 2024

[原文](https://arxiv.org/abs/2309.16042) · [PDF](https://arxiv.org/pdf/2309.16042)

**技术内容：** 激活修补方法与指标比较

**讨论证据：** 阅读清单或研究材料（S04、S12、S14）

**当时的讨论：** 用户关注受控验证，不把候选分数变化等同于完整回答正确。

**研究关联：** 比较 logit difference、反事实输入与随机对照。

---

## P007 · A Behavioural and Representational Evaluation of Goal-Directedness in Language Model Agents

Raghu Arghal et al. · 2026 预印本

[原文](https://arxiv.org/abs/2602.08964) · [PDF](https://arxiv.org/pdf/2602.08964)

**技术内容：** 网格导航中目标导向行为与内部表征

**讨论证据：** 阅读清单或研究材料（S04、S14）

**当时的讨论：** NetHack 地图实验关注知道正确方向却未行动。

**研究关联：** 对照目标方向探针与路径干预。

---

## P008 · Among Us: A Sandbox for Measuring and Detecting Agentic Deception

Satvik Golechha, Adrià Garriga-Alonso · NeurIPS 2025

[原文](https://proceedings.neurips.cc/paper_files/paper/2025/hash/105c4de1195135fae4974aa8c5e27bbf-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/105c4de1195135fae4974aa8c5e27bbf-Paper-Conference.pdf)

**技术内容：** 社交推理游戏中的欺骗与激活检测

**讨论证据：** 阅读清单或研究材料（S04）

**当时的讨论：** 历史阅读材料列出，未恢复单独讨论。

**研究关联：** 区分策略检测相关性和因果控制。

---

## P009 · Represented but Not Used: Value-Policy Dissociation in LLM Agents

Yuzhang Luo, Mohamed Aghzal, Liangming Pan, Ziyu Yao · 2026 预印本

[原文](https://arxiv.org/abs/2611.10457) · [PDF](https://arxiv.org/pdf/2611.10457)

**技术内容：** 动作价值可读出但策略仍可能错误

**讨论证据：** 阅读清单或研究材料（S04、S14）

**当时的讨论：** NetHack 知道方向却不行动；研究材料列为直接竞争工作。

**研究关联：** 比较 value-policy dissociation、steering 与 patching。

---

## P010 · NetHack+: A Configurable Environment for Long-Horizon Agent Research

Jonathan Liu, Alex L. Zhang, Seth Karten · 2026 预印本

[原文](https://arxiv.org/abs/2612.06161) · [PDF](https://arxiv.org/pdf/2612.06161)

**技术内容：** 可配置 NetHack 环境和状态检查点

**讨论证据：** 阅读清单或研究材料（S04、S14）

**当时的讨论：** 自然语言游玩与长期实验阅读路线。

**研究关联：** 可恢复状态、重复试验和长期决策评估。

