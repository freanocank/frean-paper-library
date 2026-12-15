# 个人风格、对话与长期记忆

[返回文献库](../README_ZH.md) · [全部 PDF](../pdf-archive.md) · [来源编号](../discussion-sources.json)

各条目里的问题和研究设想是我收录文章的理由。具体方法和结论请以原文为准。

## P031 · A Survey of Personalized Large Language Models: Progress and Future Directions

Jiahong Liu et al. · 2025 预印本

[原文](https://arxiv.org/abs/2502.11528) · [外部 PDF](https://arxiv.org/pdf/2502.11528) · [库内 PDF](../pdfs/03-personalization-memory/P031-A-Survey-of-Personalized-Large-Language-Models-Progress-and-Future-Directions.pdf)

整理个人语料前，得先想清楚哪些用来学表达，哪些留作查阅，哪些值得拿来微调。

**研究主题**　提示词、参数适配、偏好对齐

**研究关联**　Skill、RAG、LoRA 与长期记忆分工。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P032 · Customizing Large Language Model Generation Style using Parameter-Efficient Finetuning

Xinyue Liu, Harshita Diddee, Daphne Ippolito · INLG 2024

[原文](https://aclanthology.org/2024.inlg-main.34/) · [外部 PDF](https://aclanthology.org/2024.inlg-main.34.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P032-Customizing-Large-Language-Model-Generation-Style-using-Parameter-Efficient-Finetuning.pdf)

自然口播、日常聊天和 AI 参与起草的文章，分别能用来学到我表达里的哪一部分？

**研究主题**　LoRA 学习作者语言风格

**研究关联**　区分词汇句法风格、内容记忆与书面生成目标。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P033 · User-Specific Dialogue Generation with User Profile-Aware Pre-Training Model and Parameter-Efficient Fine-Tuning

Atsushi Otsuka et al. · 2024 预印本

[原文](https://arxiv.org/abs/2409.00887) · [外部 PDF](https://arxiv.org/pdf/2409.00887) · [库内 PDF](../pdfs/03-personalization-memory/P033-User-Specific-Dialogue-Generation-with-User-Profile-Aware-Pre-Training-Model-and-Parameter-Efficient.pdf)

学着回复日常消息，需要 9B 的模型吗？换成 4B、1.5B 或 0.5B 会差多少？

**研究主题**　小模型、真实用户对话、profile-aware PEFT

**研究关联**　比较 0.8B/2B/4B、检索和旗舰模型，不能以表层相似代替决策。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P034 · Personalized LLM for Generating Customized Responses to the Same Query from Different Users

Hang Zeng, Chaoyue Niu, Fan Wu, Chengfei Lv, Guihai Chen · CIKM 2025（[预印本说明](https://arxiv.org/abs/2412.11736)）

[原文](https://arxiv.org/abs/2412.11736) · [外部 PDF](https://arxiv.org/pdf/2412.11736) · [库内 PDF](../pdfs/03-personalization-memory/P034-Personalized-LLM-for-Generating-Customized-Responses-to-the-Same-Query-from-Different-Users.pdf)

不同熟人之间各有各的共同记忆。上下文装不下全部历史时，该挑哪几段？

**研究主题**　联系人特异性回复、真实微信、双塔架构；版本题名待核

**研究关联**　比较联系人身份、关系状态、历史检索的增益。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P035 · Do LLMs Recognize Your Preferences? Evaluating Personalized Preference Following in LLMs

Siyan Zhao et al. · ICLR 2025

[原文](https://arxiv.org/abs/2502.09597) · [外部 PDF](https://arxiv.org/pdf/2502.09597) · [库内 PDF](../pdfs/03-personalization-memory/P035-Do-LLMs-Recognize-Your-Preferences-Evaluating-Personalized-Preference-Following-in-LLMs.pdf)

同一条偏好，写进技能说明和用它微调模型，哪种办法更管用？

**研究主题**　PrefEval：长期对话偏好遵循

**研究关联**　区分显隐偏好与真实回复质量。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P036 · LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory

Di Wu et al. · ICLR 2025

[原文](https://arxiv.org/abs/2410.10813) · [外部 PDF](https://arxiv.org/pdf/2410.10813) · [库内 PDF](../pdfs/03-personalization-memory/P036-LongMemEval-Benchmarking-Chat-Assistants-on-Long-Term-Interactive-Memory.pdf)

跟不同的人说话，要记住不同的事。小模型能记住多少，哪些得临时查？

**研究主题**　跨会话记忆、时间推理、知识更新

**研究关联**　时间感知检索、关系摘要、近期和历史片段组合。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P037 · Toward Anthropomorphic Dialogue: A Closed-Loop Framework for Human-Like Chat Generation, Evaluation, and Preference Alignment

Wentao Liu et al. · 2026 预印本

[原文](https://arxiv.org/abs/2607.17191) · [外部 PDF](https://arxiv.org/pdf/2607.17191) · [库内 PDF](../pdfs/03-personalization-memory/P037-Toward-Anthropomorphic-Dialogue-A-Closed-Loop-Framework-for-Human-Like-Chat-Generation-Evaluation-an.pdf)

多人、多轮对话里，模型能跟上关系和场景的变化吗？

**研究主题**　AnthroDial：人格、关系、记忆、时机和多轮聊天

**研究关联**　复杂对话评测，区分风格和情境适配；数字回原文核对。

*收录依据 · 有讨论或历史检索记录（S02）*

---

## P038 · Can Your AI Twin Meet People for You? It Can Hold a Conversation. But What Does It Need to Judge Like You?

Wanghao Ye et al. · 2026 预印本

[原文](https://arxiv.org/abs/2611.28692) · [外部 PDF](https://arxiv.org/pdf/2611.28692) · [库内 PDF](../pdfs/03-personalization-memory/P038-Can-Your-AI-Twin-Meet-People-for-You-It-Can-Hold-a-Conversation-But-What-Does-It-Need-to-Judge-Like-.pdf)

同一句话换个人来问，模型知道我会怎么回吗？

**研究主题**　说话像本人不等于社交判断像本人

**研究关联**　分别测语言风格、社交判断与关系记忆。

*收录依据 · 有讨论或历史检索记录（S02）*

---

<a id="p050"></a>

## P050 · In-Context Personalized Alignment with Feedback History under Counterfactual Evaluation

Xisen Jin et al. · ICML 2025 · MoFA Workshop

[原文](https://openreview.net/forum?id=k7CXnlckfS) · [讨论所引版本](https://openreview.net/pdf/fc2be18a720940c8a9423e3e86eb4fc65e57cf22.pdf)

把同一个问题交给不同的人，模型能从各自过去的反馈里学会怎样回答吗？

**最早查到的记录**　2026-12-14 · 比较提示、检索和微调时，回答引用了这篇论文的风格偏好分类实验。

*收录依据 · S02 · [回查线索](06-pending.md)*

---

<a id="p059"></a>

## P059 · Small Is Enough: Per-User Style Rewriting of AI-Edited Text via LoRA Adapters

Antorweep Chakravorty · arXiv · 2026 · v2

[原文](https://arxiv.org/abs/2607.29238v2) · [外部 PDF](https://arxiv.org/pdf/2607.29238v2) · [arXiv 分发许可](https://arxiv.org/licenses/nonexclusive-distrib/1.0/)

把同一批 AI 改写稿交给不同大小的模型，哪一个既能保住原意，又能改回作者自己的口吻？

**研究主题**　个人润色模型的参数规模与 LoRA 微调

**研究关联**　研究用一位作者的科研写作比较四种规模的 Qwen2.5。读结果时，我想分开看内容保留、作者风格和读者感受到的 AI 痕迹。

*收录依据 · 2026-12-15 · S22*

---

<a id="p060"></a>

## P060 · TinyStyler: Efficient Few-Shot Text Style Transfer with Authorship Embeddings

Zachary Horvitz, Ajay Patel, Kanishk Singh, Chris Callison-Burch, Kathleen McKeown, Zhou Yu · Findings of EMNLP 2024 · arXiv v2

[正式发表版](https://aclanthology.org/2024.findings-emnlp.781/) · [arXiv v2](https://arxiv.org/abs/2406.15586v2) · [外部 PDF](https://arxiv.org/pdf/2406.15586v2) · [库内 PDF](../pdfs/03-personalization-memory/P060-TinyStyler-Efficient-Few-Shot-Text-Style-Transfer-with-Authorship-Embeddings.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

只给几段参考文字，一个小模型能学到多少个人表达习惯？

**研究主题**　少样本风格迁移与作者向量

**研究关联**　这篇论文把作者风格向量交给专门的改写模型。我想知道，原稿的主题换了之后，模型还能保留哪些用词和句式。

*收录依据 · 2026-12-15 · S22*

---

<a id="p061"></a>

## P061 · HyperStyler: Low-resource Authorship Style Transfer via Context-aware Style Navigation and Hypernetworks

Jongkyung Shin, Minguk Jeon, Chan Woo Park, Chiehyeon Lim · EMNLP 2026

[原文](https://aclanthology.org/2026.emnlp-main.1045/) · [外部 PDF](https://aclanthology.org/2026.emnlp-main.1045.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P061-HyperStyler-Low-resource-Authorship-Style-Transfer-via-Context-aware-Style-Navigation-and-Hypernetwo.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

同一个人回复朋友和解释技术问题时，用词和节奏都可能不同。模型能否根据眼前的内容，判断该参考哪种写法？

**研究主题**　按上下文选择作者的表达方式

**研究关联**　论文把选择风格和实现风格分成两步。可以据此比较两种做法，一种给出统一的作者特征，另一种按语境挑选参考表达。

*收录依据 · 2026-12-15 · S22*
