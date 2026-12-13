# 个人风格、对话与长期记忆

## P031 · A Survey of Personalized Large Language Models: Progress and Future Directions

Jiahong Liu et al. · 2025 预印本

[原文](https://arxiv.org/abs/2502.11528) · [PDF](https://arxiv.org/pdf/2502.11528)

**技术内容：** 提示词、参数适配、偏好对齐

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户希望统一语料，先决定数据用途再决定微调。

**研究关联：** Skill、RAG、LoRA 与长期记忆分工。

---

## P032 · Customizing Large Language Model Generation Style using Parameter-Efficient Finetuning

Xinyue Liu, Harshita Diddee, Daphne Ippolito · INLG 2024

[原文](https://aclanthology.org/2024.inlg-main.34/) · [PDF](https://aclanthology.org/2024.inlg-main.34.pdf)

**技术内容：** LoRA 学习作者语言风格

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户主要拥有自然口播与聊天，正式文章多为 AI 生成。

**研究关联：** 区分词汇句法风格、内容记忆与书面生成目标。

---

## P033 · User-Specific Dialogue Generation with User Profile-Aware Pre-Training Model and Parameter-Efficient Fine-Tuning

Atsushi Otsuka et al. · 2024 预印本

[原文](https://arxiv.org/abs/2409.00887) · [PDF](https://arxiv.org/pdf/2409.00887)

**技术内容：** 小模型、真实用户对话、profile-aware PEFT

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户提出聊天回复任务或无需 9B，可用 4B、1.5B 甚至 0.5B。

**研究关联：** 比较 0.8B/2B/4B、检索和旗舰模型，不能以表层相似代替决策。

---

## P034 · Personalized LLM for Generating Customized Responses to the Same Query from Different Users

Hang Zeng, Chaoyue Niu, Fan Wu, Chengfei Lv, Guihai Chen · 2024 预印本

[原文](https://arxiv.org/abs/2412.11736) · [PDF](https://arxiv.org/pdf/2412.11736)

**技术内容：** 联系人特异性回复、真实微信、双塔架构；版本题名待核

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户认为面对不同熟人拥有独特共同记忆，关系与历史影响回复，无法全部塞进 context。

**研究关联：** 比较联系人身份、关系状态、历史检索的增益。

---

## P035 · Do LLMs Recognize Your Preferences? Evaluating Personalized Preference Following in LLMs

Siyan Zhao et al. · ICLR 2025

[原文](https://arxiv.org/abs/2502.09597) · [PDF](https://arxiv.org/pdf/2502.09597)

**技术内容：** PrefEval：长期对话偏好遵循

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户要求以事实判断 Skill 与微调，而非为了训练而训练。

**研究关联：** 区分显隐偏好与真实回复质量。

---

## P036 · LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory

Di Wu et al. · ICLR 2025

[原文](https://arxiv.org/abs/2410.10813) · [PDF](https://arxiv.org/pdf/2410.10813)

**技术内容：** 跨会话记忆、时间推理、知识更新

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户指出每次发言须考虑具体关系和独有记忆，质疑小模型能否容纳全部。

**研究关联：** 时间感知检索、关系摘要、近期和历史片段组合。

---

## P037 · Toward Anthropomorphic Dialogue: A Closed-Loop Framework for Human-Like Chat Generation, Evaluation, and Preference Alignment

Wentao Liu et al. · 2026 预印本

[原文](https://arxiv.org/abs/2607.17191) · [PDF](https://arxiv.org/pdf/2607.17191)

**技术内容：** AnthroDial：人格、关系、记忆、时机和多轮聊天

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户明确寻找进入复杂人际场景的个性化聊天模型。

**研究关联：** 复杂对话评测，区分风格和情境适配；数字回原文核对。

---

## P038 · Can Your AI Twin Meet People for You? It Can Hold a Conversation. But What Does It Need to Judge Like You?

Wanghao Ye et al. · 2026 预印本

[原文](https://arxiv.org/abs/2611.28692) · [PDF](https://arxiv.org/pdf/2611.28692)

**技术内容：** 说话像本人不等于社交判断像本人

**讨论证据：** 明确讨论或历史检索支持（S02）

**当时的讨论：** 用户关心面对不同人怎样决定回复，而不仅是词句相似。

**研究关联：** 分别测语言风格、社交判断与关系记忆。

