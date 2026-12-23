# 个人风格、对话与长期记忆

[返回文献库](../README_ZH.md) · [全部 PDF](../pdf-archive.md) · [来源编号](../discussion-sources.json)

各条目里的问题和研究设想是我收录文章的理由。具体方法和结论请以原文为准。

<a id="s23"></a>

## S23 · 微调一个小模型，能比用上写作 Skill 的前沿模型改得更像我吗？

2026 年 12 月 15 日

之前试过给小模型做游戏翻译润色微调。那次实验没能让我确信，微调后的小模型会比前沿模型更好。现在换成我自己的文章，为什么值得再试一次？

这个问题是在整理个人语料时冒出来的。聊天记录里有大量我自己说过的话，过去的改稿里还能看到我删了哪句、又把哪句改了回来。前沿模型用上写作 Skill，也能查找相近的旧稿，参考我确认过的修改意见，再按审稿流程检查一遍。同一批材料，拿去训练能多学到什么？

| 当时追问的问题 | 论文能回答到哪一步 |
| --- | --- |
| AI 把我的文字改得太平了，小模型能改回来吗？ | [Small Is Enough](#p059) 用一位作者的科研段落做了这个实验。它没有和整套写作 Skill 对照。 |
| 改得更像我，会不会连我的意思也改了？ | [TinyStyler](#p060) 的一组对照里，综合分更高的模型，语义相似度反而更低。 |
| 把过去写过的内容都交给前沿模型，微调还有优势吗？ | [Panza](#p063) 做过很接近的邮件实验。小模型一侧还用了检索，单靠这组结果很难说微调本身贡献了多少。 |
| 如果换成长文呢？ | [GRPO 长篇故事实验](#p064) 的早期版本把文风、内容和完整性分开打分。正式版换了对照组。 |
| 聊天记录那么多，直接拿来当范例够吗？ | [Catch Me If You Can?](#p065) 研究了日常作者在不同文体中有多难模仿。它没有验证用聊天记录训练后能否改好文章。 |

**讨论留下的实验设想**　挑几篇双方都没见过的中文初稿，连同各自的修订版一起留出。其余材料供两边使用。一边用微调小模型，另一边用前沿模型和完整的写作 Skill。打乱输出顺序，由我对照初稿盲评。先看事实、立场和语气轻重有没有变，再选哪版更像我，最后记录我改到愿意发表还要动多少处。原稿已经写得合意的段落也要放进去，看看谁知道什么时候该停手。

这五篇论文里没有一篇做完了上面这组对照。哪种方案更适合我的稿子，仍然是个待验证的问题。

---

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

**[S23 追问](#s23)**　作者用 73 段原文构造了 219 对样本，训练模型把 AI 改过的段落还原成作者的写法。这里有个收集语料时容易忽略的区别。原文能告诉模型我怎么写，改前改后的配对还能告诉它，我会把哪些改动撤回。实验中的配对是反向构造的，和本人实际做过的修改仍有区别。

*收录依据 · 2026-12-15 · S22、[S23](#s23)*

---

<a id="p060"></a>

## P060 · TinyStyler: Efficient Few-Shot Text Style Transfer with Authorship Embeddings

Zachary Horvitz, Ajay Patel, Kanishk Singh, Chris Callison-Burch, Kathleen McKeown, Zhou Yu · Findings of EMNLP 2024 · arXiv v2

[正式发表版](https://aclanthology.org/2024.findings-emnlp.781/) · [arXiv v2](https://arxiv.org/abs/2406.15586v2) · [外部 PDF](https://arxiv.org/pdf/2406.15586v2) · [库内 PDF](../pdfs/03-personalization-memory/P060-TinyStyler-Efficient-Few-Shot-Text-Style-Transfer-with-Authorship-Embeddings.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

只给几段参考文字，一个小模型能学到多少个人表达习惯？

**研究主题**　少样本风格迁移与作者向量

**研究关联**　这篇论文把作者风格向量交给专门的改写模型。我想知道，原稿的主题换了之后，模型还能保留哪些用词和句式。

**[S23 追问](#s23)**　表 2 的 Random 子集里，未重排的 TinyStyler 在 JOINT 上高于 GPT-4 Turbo（0.40 对 0.33），语义相似度 SIM 却更低（0.59 对 0.71）。这是 Reddit 文本上的作者向量迁移实验。给一个人单独训练 LoRA 能否得到同样的结果，还要另测。

*收录依据 · 2026-12-15 · S22、[S23](#s23)*

---

<a id="p061"></a>

## P061 · HyperStyler: Low-resource Authorship Style Transfer via Context-aware Style Navigation and Hypernetworks

Jongkyung Shin, Minguk Jeon, Chan Woo Park, Chiehyeon Lim · EMNLP 2026

[原文](https://aclanthology.org/2026.emnlp-main.1045/) · [外部 PDF](https://aclanthology.org/2026.emnlp-main.1045.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P061-HyperStyler-Low-resource-Authorship-Style-Transfer-via-Context-aware-Style-Navigation-and-Hypernetwo.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

同一个人回复朋友和解释技术问题时，用词和节奏都可能不同。模型能否根据眼前的内容，判断该参考哪种写法？

**研究主题**　按上下文选择作者的表达方式

**研究关联**　论文把选择风格和实现风格分成两步。可以据此比较两种做法，一种给出统一的作者特征，另一种按语境挑选参考表达。

*收录依据 · 2026-12-15 · S22*

---

<a id="p063"></a>

## P063 · Panza: Investigating the Feasibility of Fully-Local Personalized Text Generation

Armand Nicolicioiu, Eugenia Iofinova, Andrej Jovanovic, Eldar Kurtic, Mahdi Nikdan, Ilia Markov, Andrei Panferov, Nir Shavit, Dan Alistarh · Conference on Parsimony and Learning 2026 · PMLR 328 · pp. 104–130

[正式发表版](https://proceedings.mlr.press/v328/nicolicioiu26a.html) · [讨论所引预印本](https://arxiv.org/abs/2407.10994v4) · [外部 PDF](https://raw.githubusercontent.com/mlresearch/v328/main/assets/nicolicioiu26a/nicolicioiu26a.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P063-Panza-Investigating-the-Feasibility-of-Fully-Local-Personalized-Text-Generation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改） · [PMLR 出版协议](https://proceedings.mlr.press/pmlr-license-agreement.html)

把一个人过去的邮件都给 GPT-4o 看，它能写得和用这些邮件训练过的模型一样像本人吗？

**研究主题**　本地个性化邮件生成中的微调与检索

**研究关联**　正式版表 10 用两位用户的历史邮件做对照。Panza 在两位用户的 BLEU 和 MAUVE 上都高于拿到邮件历史的 GPT-4o。Panza 同时用了微调和检索，这张表也没有让两位用户盲选更愿意发出哪封邮件。要分清训练的贡献，可以再给两边相同的检索结果。

**版本说明**　讨论时引用的预印本题为 *Panza: Design and Analysis of a Fully-Local Personalized Text Writing Assistant*。其中的表 11 对应正式版表 10。

*收录依据 · 2026-12-15 · [S23](#s23)*

---

<a id="p064"></a>

## P064 · Capturing Classic Authorial Style in Long-Form Story Generation with GRPO Fine-Tuning

Jinlong Liu, Mohammed Bahja, Venelin Kovatchev, Mark Lee · CoNLL 2026 · pp. 526–543

[正式发表版](https://aclanthology.org/2026.conll-main.31/) · [讨论所引预印本](https://arxiv.org/html/2512.05747v1) · [外部 PDF](https://aclanthology.org/2026.conll-main.31.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P064-Capturing-Classic-Authorial-Style-in-Long-Form-Story-Generation-with-GRPO-Fine-Tuning.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

专门奖励模型模仿作家，故事会写得更像那位作家吗？情节还能讲完整吗？

**研究主题**　长篇故事生成中的作者风格、内容与完整性

**研究关联**　这项研究让模型模仿经典作家写故事。用来评估个人润色时，我更关心模型为了写得像我，会不会删掉推理中很重要的一步，或把一句猜测写成定论。

**版本说明**　讨论中的数字来自 [arXiv v1 表 3](https://arxiv.org/html/2512.05747v1)。8B 模型的风格分为 0.628，高于 GPT-4o 的 0.510 和 Claude 4 的 0.450，但内容和完整性两项低于 GPT-4o。CoNLL 正式版改用开放权重模型作对照，没有这组比较。引用这些数字时应注明 v1。

*收录依据 · 2026-12-15 · [S23](#s23)*

---

<a id="p065"></a>

## P065 · Catch Me If You Can? Not Yet: LLMs Still Struggle to Imitate the Implicit Writing Styles of Everyday Authors

Zhengxiang Wang, Nafis Irtiza Tripto, Solha Park, Zhenzhen Li, Jiawei Zhou · Findings of EMNLP 2025 · pp. 10040–10055

[正式发表版](https://aclanthology.org/2025.findings-emnlp.532/) · [外部 PDF](https://aclanthology.org/2025.findings-emnlp.532.pdf) · [库内 PDF](../pdfs/03-personalization-memory/P065-Catch-Me-If-You-Can-Not-Yet-LLMs-Still-Struggle-to-Imitate-the-Implicit-Writing-Styles-of-Everyday-A.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

模型看过几段我写的文字，换个话题以后，还能模仿那些连我自己都没总结过的习惯吗？

**研究主题**　少样本提示下日常作者的隐性写作风格

**研究关联**　研究覆盖四百多位作者，比较新闻、邮件、博客和论坛等文体。给出少量范例后，模型模仿非正式表达仍有困难。论文没有直接测试微调。对个人语料库来说，可以把聊天、随笔和正式文章分开评，额外测一次只给聊天范例时，文章会被改成什么样。

*收录依据 · 2026-12-15 · [S23](#s23)*

---

<a id="s26"></a>

## S26 · 模型能自己查原始记录以后，还需要提前替它挑好哪些信息？

2026 年 12 月 22 日

<a id="p085"></a>

## P085 · The bitter lesson for agent memory

Arjun Kumar · Hatchery · 2026-12-02 · 研究博客

[原文与交互图表](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [官方 Markdown 全文](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory.md) · [仓库全文](../markdown/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.md) · [研读笔记](../notes/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.research-notes.md)

摘要里写着“内存泄漏修好了”。一个月后想再跑一遍当时的命令，到哪里找场景名和循环次数？

**研究主题**　主动搜索、原始日志与记忆整理

**研究关联**　把两个问题分开测。一个是由谁决定查什么，另一个是用什么方法找候选。固定模型和检索工具，让 Agent 读完第一批结果再查一次，看看它能多找回多少关键证据。然后固定查询策略，单独比较有无向量检索。

*收录依据 · 2026-12-22 · [S26](#s26)*
