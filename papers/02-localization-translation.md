# 机器翻译、本地化与微调

[返回文献库](../README_ZH.md) · [全部 PDF](../pdf-archive.md) · [来源编号](../discussion-sources.json)

各条目里的问题和研究设想是我收录文章的理由。具体方法和结论请以原文为准。

## P011 · Scaling Laws for Neural Machine Translation

Behrooz Ghorbani et al. · 2021 预印本

[原文](https://arxiv.org/abs/2109.07740) · [外部 PDF](https://arxiv.org/pdf/2109.07740) · [库内 PDF](../pdfs/02-localization-translation/P011-Scaling-Laws-for-Neural-Machine-Translation.pdf)

模型越大，翻译质量能提高多少？多花的钱到了哪一步就不划算了？

**研究主题**　模型规模、交叉熵与翻译质量

**研究关联**　区分经验 scaling law、实际人评和商业价值。

*收录依据 · 有讨论或历史检索记录（S08）*

---

## P012 · A Paradigm Shift in Machine Translation: Boosting Translation Performance of Large Language Models

Haoran Xu et al. · ICLR 2024（[预印本说明](https://arxiv.org/abs/2309.11674)）

[原文](https://arxiv.org/abs/2309.11674) · [外部 PDF](https://arxiv.org/pdf/2309.11674) · [库内 PDF](../pdfs/02-localization-translation/P012-A-Paradigm-Shift-in-Machine-Translation-Boosting-Translation-Performance-of-Large-Language-Models.pdf)

做过 4B 模型的翻译微调后，我想知道小模型有多大机会追上通用模型。

**研究主题**　ALMA：单语与高质量平行数据分阶段微调

**研究关联**　历史微调基线；该 arXiv ID 并非 Riva Translate。

*收录依据 · 有讨论或历史检索记录（S06、S07）*

---

## P013 · MT2: Towards a Multi-Task Machine Translation Model with Translation-Specific In-Context Learning

Chunyou Li et al. · EMNLP 2023

[原文](https://aclanthology.org/2023.emnlp-main.532/) · [外部 PDF](https://aclanthology.org/2023.emnlp-main.532.pdf) · [库内 PDF](../pdfs/02-localization-translation/P013-MT2-Towards-a-Multi-Task-Machine-Translation-Model-with-Translation-Specific-In-Context-Learning.pdf)

翻译记忆库、术语库和具身智能里的动作接口，能不能都看作模型做决定时可用的上下文？

**研究主题**　句级、文档级、TM、术语上下文任务统一

**研究关联**　对照 ICL、检索与 LoRA。

*收录依据 · 有讨论或历史检索记录（S05）*

---

## P014 · How Much Data is Enough Data? Fine-Tuning Large Language Models for In-House Translation: Performance Evaluation Across Multiple Dataset Sizes

Inacio Vieira et al. · AMTA 2024

[原文](https://aclanthology.org/2024.amta-research.20/) · [外部 PDF](https://aclanthology.org/2024.amta-research.20.pdf) · [库内 PDF](../pdfs/02-localization-translation/P014-How-Much-Data-is-Enough-Data-Fine-Tuning-Large-Language-Models-for-In-House-Translation-Performance-.pdf)

企业翻译项目用了多少数据做微调？和原版相比，译文到底改善了多少？

**研究主题**　不同语料规模下的企业翻译微调

**研究关联**　设计语料规模、质量与成本曲线。

*收录依据 · 有讨论或历史检索记录（S06）*

---

## P015 · Test-Time Scaling of Reasoning Models for Machine Translation

Zihao Li, Shaoxiong Ji, Jörg Tiedemann · EACL 2026

[原文](https://aclanthology.org/2026.eacl-long.133/) · [外部 PDF](https://aclanthology.org/2026.eacl-long.133.pdf) · [库内 PDF](../pdfs/02-localization-translation/P015-Test-Time-Scaling-of-Reasoning-Models-for-Machine-Translation.pdf)

给通用模型更多推理时间，能不能省掉一部分专门的翻译微调？

**研究主题**　直接翻译、推理和后编辑的预算

**研究关联**　比较质量、推理成本和多步修正。

*收录依据 · 有讨论或历史检索记录（S08）*

---

## P016 · Findings of the WMT25 General Machine Translation Shared Task: Time to Stop Evaluating on Easy Test Sets

Tom Kocmi et al. · WMT 2025

[原文](https://aclanthology.org/2025.wmt-1.22/) · [外部 PDF](https://aclanthology.org/2025.wmt-1.22.pdf) · [库内 PDF](../pdfs/02-localization-translation/P016-Findings-of-the-WMT25-General-Machine-Translation-Shared-Task-Time-to-Stop-Evaluating-on-Easy-Test-S.pdf)

自动评分差不多的两个模型，拿到真实文档里，译员能看出区别吗？

**研究主题**　测试难度、文档级翻译与人评

**研究关联**　选取有区分度的盲评集。

*收录依据 · 有讨论或历史检索记录（S07、S08）*

---

## P017 · Findings of the WMT26 General Machine Translation Shared Task: Contrastive Dynamic Human Evaluation at Scale

Tom Kocmi et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.48/) · [外部 PDF](https://aclanthology.org/2026.wmt-main.48.pdf) · [库内 PDF](../pdfs/02-localization-translation/P017-Findings-of-the-WMT26-General-Machine-Translation-Shared-Task-Contrastive-Dynamic-Human-Evaluation-a.pdf)

草稿里用 Gemini 的排名讨论通用模型的竞争力。要先核对榜单怎样划分第一梯队。

**研究主题**　通用翻译评测与动态人评

**研究关联**　核对原表和第一梯队统计定义；不推广到全部游戏任务。

*收录依据 · 有讨论或历史检索记录（S20、S01）*

---

## P018 · Findings of the WMT26 Terminology Translation Task: The Hard Part is Finding the Terms, Not Using Them

Adrian Charkiewicz et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.51/) · [外部 PDF](https://aclanthology.org/2026.wmt-main.51.pdf) · [库内 PDF](../pdfs/02-localization-translation/P018-Findings-of-the-WMT26-Terminology-Translation-Task-The-Hard-Part-is-Finding-the-Terms-Not-Using-Them.pdf)

项目术语一直在变。每次翻译前，从术语库和翻译记忆库里找对词有多难？

**研究主题**　显式术语和双语例句提取

**研究关联**　区分检索召回、术语遵循和整体质量。

*收录依据 · 有讨论或历史检索记录（S08、S09）*

---

## P019 · RWS at WMT26 Terminology Translation Task

Jon Cambra Guinea, Andrea Alfieri · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.112/) · [外部 PDF](https://aclanthology.org/2026.wmt-main.112.pdf) · [库内 PDF](../pdfs/02-localization-translation/P019-RWS-at-WMT26-Terminology-Translation-Task.pdf)

给模型看术语和双语例句，有多少工作可以省去专项训练？

**研究主题**　提示中注入术语及双语例句

**研究关联**　作为无微调的术语适配基线。

*收录依据 · 有讨论或历史检索记录（S08、S09）*

---

## P020 · Fine-Tuning LLMs for Translation: General Forgetting Mitigation Does Not Preserve MT-Specific Instruction Following

Niklas Scholz et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.36/) · [外部 PDF](https://aclanthology.org/2026.wmt-main.36.pdf) · [库内 PDF](../pdfs/02-localization-translation/P020-Fine-Tuning-LLMs-for-Translation-General-Forgetting-Mitigation-Does-Not-Preserve-MT-Specific-Instruc.pdf)

用同一批交付文本，怎么比较微调和补充上下文两种做法？

**研究主题**　翻译微调和指令遵循退化

**研究关联**　对照术语、格式、漏译和语体。

*收录依据 · 有讨论或历史检索记录（S05、S09）*

---

## P021 · TARL: A Terminology-Aware Agentic Repair Loop for Language-Agnostic Translation

Shivam Mhaskar et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.119/) · [外部 PDF](https://aclanthology.org/2026.wmt-main.119.pdf) · [库内 PDF](../pdfs/02-localization-translation/P021-TARL-A-Terminology-Aware-Agentic-Repair-Loop-for-Language-Agnostic-Translation.pdf)

这篇来自本地化自动检查的阅读清单，没找到单篇评语。

**研究主题**　翻译、验证、术语锁定和修复循环

**研究关联**　比较错误定位、修复和人工介入。

*收录依据 · 阅读清单（S09）*

---

## P022 · Hy-MT3: More Accurate, Robust and Practical Multilingual Translation Models in the Wild

Mao Zheng et al. · 2026 预印本

[原文](https://arxiv.org/abs/2611.27673) · [外部 PDF](https://arxiv.org/pdf/2611.27673) · [库内 PDF](../pdfs/02-localization-translation/P022-Hy-MT3-More-Accurate-Robust-and-Practical-Multilingual-Translation-Models-in-the-Wild.pdf)

英德翻译最初考虑继续训练 Hy-MT3，后来把重点放到了通用模型和上下文上。

**研究主题**　专用多语模型及游戏本地化评测

**研究关联**　比较质量、部署成本、更新速度。

*收录依据 · 有讨论或历史检索记录（S05、S07）*

---

## P023 · SHIFT: Selected Helpful Informative Frame for Video-guided Machine Translation

Boyu Guan et al. · EMNLP 2025

[原文](https://aclanthology.org/2025.emnlp-main.161/) · [外部 PDF](https://aclanthology.org/2025.emnlp-main.161.pdf) · [库内 PDF](../pdfs/02-localization-translation/P023-SHIFT-Selected-Helpful-Informative-Frame-for-Video-guided-Machine-Translation.pdf)

给模型一句台词和一段视频，它能自己找到翻译这句话需要的画面吗？

**研究主题**　按需判断视觉信息并选择关键帧

**研究关联**　第七稿直接引用 SHIFT，讨论如何从视频里选取与台词相关的画面。

*收录依据 · 第七稿的原始引用（S20、S01）*

---

## P024 · (Perhaps) Beyond Human Translation: Harnessing Multi-Agent Collaboration for Translating Ultra-Long Literary Texts

Minghao Wu et al. · TACL 2025

[原文](https://aclanthology.org/2025.tacl-1.42/) · [外部 PDF](https://aclanthology.org/2025.tacl-1.42.pdf) · [库内 PDF](../pdfs/02-localization-translation/P024-Perhaps-Beyond-Human-Translation-Harnessing-Multi-Agent-Collaboration-for-Translating-Ultra-Long-Lit.pdf)

如果 Agent 能直接读项目、查译例、翻译、审校和回写，哪些步骤还需要译员打开传统翻译软件？

**研究主题**　TransAgents 多角色协作翻译长篇文本

**研究关联**　对照长文一致性及传统 CAT 界面是否必要。

*收录依据 · 有讨论或历史检索记录（S20、S01、S08）*

---

## P025 · How Good Are LLMs for Literary Translation, Really? Literary Translation Evaluation with Humans and LLMs

Ran Zhang, Wei Zhao, Steffen Eger · NAACL 2025

[原文](https://aclanthology.org/2025.naacl-long.548/) · [外部 PDF](https://aclanthology.org/2025.naacl-long.548.pdf) · [库内 PDF](../pdfs/02-localization-translation/P025-How-Good-Are-LLMs-for-Literary-Translation-Really-Literary-Translation-Evaluation-with-Humans-and-LL.pdf)

读者更喜欢的译文，为什么有时自动分反而低？

**研究主题**　文学翻译人评与自动评估

**研究关联**　原稿里关于读者偏好的引文见 [P049](#p049)。本篇由 Zhang 等人发表于 NAACL 2025。

*收录依据 · 有讨论或历史检索记录（S08）*

---

## P026 · Has Machine Translation Evaluation Achieved Human Parity? The Human Reference and the Limits of Progress

Lorenzo Proietti, Stefano Perrella, Roberto Navigli · ACL 2025

[原文](https://aclanthology.org/2025.acl-short.63/) · [外部 PDF](https://aclanthology.org/2025.acl-short.63.pdf) · [库内 PDF](../pdfs/02-localization-translation/P026-Has-Machine-Translation-Evaluation-Achieved-Human-Parity-The-Human-Reference-and-the-Limits-of-Progr.pdf)

12 月 1 日，回答在讨论翻译质量上限时列出这篇论文，建议从第 3 节看人类参照的局限。

**研究主题**　自动翻译指标与人类评估基线

**研究关联**　核查人类基线和置信区间。

*收录依据 · 原回答的论文清单或对比表（S08）*

---

## P027 · Validating Quality Estimation in a Computer-Aided Translation Workflow: Speed, Cost and Quality Trade-off

Fernando Alva-Manchego et al. · MT Summit 2021

[原文](https://aclanthology.org/2021.mtsummit-up.22/) · [外部 PDF](https://aclanthology.org/2021.mtsummit-up.22.pdf) · [库内 PDF](../pdfs/02-localization-translation/P027-Validating-Quality-Estimation-in-a-Computer-Aided-Translation-Workflow-Speed-Cost-and-Quality-Trade-.pdf)

如果只把低分译文交给译员，不同用途的文本该把门槛放在哪儿？

**研究主题**　APE-QUEST 的质量阈值和人工后编辑

**研究关联**　比较全文复核与风险触发复核的成本、漏检。

*收录依据 · 有讨论或历史检索记录（S20、S01）*

---

## P028 · Neural Machine Translation Quality and Post-Editing Performance

Vilém Zouhar et al. · EMNLP 2021

[原文](https://aclanthology.org/2021.emnlp-main.801/) · [外部 PDF](https://aclanthology.org/2021.emnlp-main.801.pdf) · [库内 PDF](../pdfs/02-localization-translation/P028-Neural-Machine-Translation-Quality-and-Post-Editing-Performance.pdf)

即使每句话都翻对了，译员逐句确认还要花多长时间？

**研究主题**　机译质量、改动量及实际耗时

**研究关联**　比较人审工时、自动指标与成本。

*收录依据 · 有讨论或历史检索记录（S20、S01）*

---

## P029 · Translate Smart, not Hard: Cascaded Translation Systems with Quality-Aware Deferral

António Farinhas et al. · EMNLP 2025

[原文](https://aclanthology.org/2025.emnlp-main.1358/) · [外部 PDF](https://aclanthology.org/2025.emnlp-main.1358.pdf) · [库内 PDF](../pdfs/02-localization-translation/P029-Translate-Smart-not-Hard-Cascaded-Translation-Systems-with-Quality-Aware-Deferral.pdf)

小模型把意思译反了，句子却很流畅，检查器能发现吗？

**研究主题**　小模型翻译、QE 路由到大模型重译

**研究关联**　比较漏检率、重译比例、训练与推理费。

*收录依据 · 有讨论或历史检索记录（S20、S01）*

---

## P030 · Understanding Pre-Editing for Black-Box Neural Machine Translation

Rei Miyata, Atsushi Fujita · EACL 2021

[原文](https://aclanthology.org/2021.eacl-main.132/) · [外部 PDF](https://aclanthology.org/2021.eacl-main.132.pdf) · [库内 PDF](../pdfs/02-localization-translation/P030-Understanding-Pre-Editing-for-Black-Box-Neural-Machine-Translation.pdf)

翻译前先改原文，能改善多少译文？更早试译会不会反过来影响创作，是我在草稿里继续追问的事。

**研究主题**　为改善机译而最小改写原文

**研究关联**　第七稿引用 Miyata 和 Fujita 的译前编辑研究。进一步推到试译如何影响创作，属于稿件中的设想。

*收录依据 · 第七稿的原始引用（S20、S01）*

---

<a id="p048"></a>

## P048 · Prompting Large Language Models with Human Error Markings for Self-Correcting Machine Translation

Nathaniel Berger et al. · EAMT 2024

[原文](https://aclanthology.org/2024.eamt-1.54/)

如果把译员标过的错误也留在翻译记忆库里，下一句能少改几处？

**最早查到的记录**　2026-12-13 · 12 月 13 日改稿时，回答提到用译员标错、模型参考旧译纠错的研究替换跨领域引文。第七稿的引用指向 Berger 等人。

*收录依据 · S20、S01 · [回查线索](06-pending.md)*

---

<a id="p049"></a>

## P049 · AI translation of literary texts is ’fine’, but readers still prefer human translations

Yves Ferstler et al. · Findings of EMNLP 2026

[原文](https://aclanthology.org/2026.findings-emnlp.2138/) · [预印本](https://arxiv.org/abs/2606.26040)

读者选中的译文和自动评测排在前面的译文，为什么有时会相反？

**最早查到的记录**　2026-12-13 · 先在写作讨论中提到逐段比较小说译文，次日的原稿保留了这段论述。原稿链接指向 Ferstler 等人的论文。

*收录依据 · S15、S20、S01 · [回查线索](06-pending.md)*

---

## P058 · Enhancing LLM generalization to high-difficulty reading comprehension through fine-tuning with intermediate-complexity data

Kunpeng Zhou, Kun Wang, Tao Wu, Jia Zhang · Scientific Reports 16, Article 37588 (2026)

[原文](https://www.nature.com/articles/s41598-026-66422-3) · [出版方 PDF](https://www.nature.com/articles/s41598-026-66422-3.pdf) · [AERC 数据集](https://github.com/zhoukunpeng504/aerc-dataset) · [独立研读笔记](../notes/02-localization-translation/P058-AERC-High-Difficulty-English-Reading-Comprehension.research-notes.md)

用 RACE 这样的中等难度阅读理解数据微调，能否提高模型在 TEM8/CATTI 高难度阅读题上的表现？这种跨难度迁移能否帮助我们观察翻译微调对其他语言任务的影响？

**研究主题**　AERC 高难度英语阅读理解基准、LoRA、跨数据集迁移与数据规模效应。

**研究关联**　作为英德翻译微调的外部英语阅读理解评估工具；不把 AERC 分数当作翻译质量指标，也不把同域 MRC 迁移外推为通用能力迁移。

*收录依据 · 当前对话精读与归档（S21）*


---

<a id="s24"></a>

# 几条游戏文本一起翻译，会互相影响吗？

一批文本共用项目资料，可以少发几遍相同的内容。可在模型写到第十条时，前九条译文也已经出现在它能读到的上下文里。怎么判断它沿用了项目术语，还是碰巧重复了刚写过的词？

先看 [P066](#p066) 和 [P067](#p067)，两篇分别动了另一条输入和前一个答案。[P068](#p068) 到 [P071](#p071) 讨论怎样验证内部机制。[P072](#p072) 起是批量提示和翻译上下文的研究。

<a id="p066"></a>

## P066 · Efficient but Vulnerable: Benchmarking and Defending LLM Batch Prompting Attack

Murong Yue, Ziyu Yao · ACL Findings 2025

[原文](https://aclanthology.org/2025.findings-acl.245/) · [外部 PDF](https://aclanthology.org/2025.findings-acl.245.pdf) · [库内 PDF](../pdfs/02-localization-translation/P066-Efficient-but-Vulnerable-Benchmarking-and-Defending-LLM-Batch-Prompting-Attack.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

同一批里有一条指令写给了所有问题，其他答案会受影响吗？

**研究主题**　批量提示中的指令干扰

**研究关联**　附录 H 固定第一题答案，改动另一题里的指令，再逐个替换注意力头的激活。普通译文没有这类指令，是否会引起类似干扰还需要另测。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p067"></a>

## P067 · Written Once, Read Differently: How Language Models’ Own Answers Steer Their Next Ones

Marcus Armstrong · arXiv 2611.03198 · 2026

[原文](https://arxiv.org/abs/2611.03198) · [外部 PDF](https://arxiv.org/pdf/2611.03198)

模型刚答过一道题，这个回答会改变它对下一题的判断吗？

**研究主题**　先前回答对后续判断的影响

**研究关联**　作者强制第一问回答 Yes 或 No，比较同一对象的第二问。多轮问答给出了控制前一个答案的办法，单次生成多条译文仍需单独验证。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p068"></a>

## P068 · The Intrusion Pathway: How Non-Evidential Context Degrades Language Model Performance

Dikshant Kukreja, Gautam Gupta, Avni Mittal, Avinash Anand, Kritarth Prasad, Zhengkui Wang, Timothy Liu, Rajiv Ratn Shah, Aik Beng Ng, Simon See, Erik Cambria · arXiv 2611.07778 · 2026

[原文](https://arxiv.org/abs/2611.07778) · [外部 PDF](https://arxiv.org/pdf/2611.07778) · [库内 PDF](../pdfs/02-localization-translation/P068-The-Intrusion-Pathway-How-Non-Evidential-Context-Degrades-Language-Model-Performance.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

一段话连备选答案都没提到，为什么还会干扰判断？

**研究主题**　无关上下文与有效证据

**研究关联**　作者在事实回忆等任务上区分两类注意力头。翻译里，同一个词可能反复出现却指向不同事物，这类干扰值得另测。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p069"></a>

## P069 · Llama See, Llama Do: A Mechanistic Perspective on Contextual Entrainment and Distraction in LLMs

Jingcheng Niu, Xingdi Yuan, Tong Wang, Hamidreza Saghir, Amir H. Abdi · ACL 2025

[原文](https://aclanthology.org/2025.acl-long.791/) · [外部 PDF](https://aclanthology.org/2025.acl-long.791.pdf) · [库内 PDF](../pdfs/02-localization-translation/P069-Llama-See-Llama-Do-A-Mechanistic-Perspective-on-Contextual-Entrainment-and-Distraction-in-LLMs.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

某个词出现过一次，模型就更愿意再写一次吗？

**研究主题**　上下文中出现过的词元

**研究关联**　作者用随机词元和注意力头干预检验复现偏好。统计术语一致性时，还要检查同一个词在两处的意思是否相同。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p070"></a>

## P070 · Analyzing the Attention Heads for Pronoun Disambiguation in Context-aware Machine Translation Models

Paweł Mąka, Yusuf Can Semerci, Jan Scholtes, Gerasimos Spanakis · COLING 2025

[原文](https://aclanthology.org/2025.coling-main.424/) · [外部 PDF](https://aclanthology.org/2025.coling-main.424.pdf) · [库内 PDF](../pdfs/02-localization-translation/P070-Analyzing-the-Attention-Heads-for-Pronoun-Disambiguation-in-Context-aware-Machine-Translation-Models.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

译代词时，模型会回看上句的原文还是译文？

**研究主题**　代词消歧与注意力头

**研究关联**　作者在英德和英法翻译中修改注意力分数。一个注意力头看向先行词，未必意味着它改变了代词的选择。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p071"></a>

## P071 · Translation Heads: Disentangling meaning from language in LLM-based machine translation

Théo Lasnier, Armel Randy Zebaze, Djamé Seddah, Rachel Bawden, Benoît Sagot · ICML 2026 · PMLR 306

[原文](https://proceedings.mlr.press/v306/lasnier26a.html) · [外部 PDF](https://arxiv.org/pdf/2602.04613) · [预印本来源](https://arxiv.org/abs/2602.04613v2) · [库内预印本](../pdfs/02-localization-translation/P071-Translation-Heads-Disentangling-meaning-from-language-in-LLM-based-machine-translation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

模型用对了语言，却译错了意思，这两件事能分开查吗？

**研究主题**　整句翻译中的语言选择与语义保持

**研究关联**　研究分别干预两类翻译功能。检查批量译文时，语言正确和意思准确也应分开记录。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p072"></a>

## P072 · Batch Prompting: Efficient Inference with Large Language Model APIs

Zhoujun Cheng, Jungo Kasai, Tao Yu · EMNLP Industry 2023

[原文](https://aclanthology.org/2023.emnlp-industry.74/) · [外部 PDF](https://aclanthology.org/2023.emnlp-industry.74.pdf) · [库内 PDF](../pdfs/02-localization-translation/P072-Batch-Prompting-Efficient-Inference-with-Large-Language-Model-APIs.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

为了少发几遍相同的提示词，把哪些任务放在一起更合适？

**研究主题**　批量提示与分组

**研究关联**　第 4.2 节比较相似、多样和随机分组。作者提出前面答案可能引起错误传播，实验没有单独验证这条解释。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p073"></a>

## P073 · Priming Neural Machine Translation

Minh Quang Pham, Jitao Xu, Josep M. Crego, François Yvon, Jean Senellart · WMT 2020

[原文](https://aclanthology.org/2020.wmt-1.63/) · [外部 PDF](https://aclanthology.org/2020.wmt-1.63.pdf) · [库内 PDF](../pdfs/02-localization-translation/P073-Priming-Neural-Machine-Translation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

翻译前先看相似译文，什么时候能帮上忙？

**研究主题**　相似译文的启动效应

**研究关联**　作者把相似译文作为提示加入神经机器翻译系统。特意检索的参考译文和碰巧排在前面的译文，作用可能不同。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p074"></a>

## P074 · Evaluating Discourse Phenomena in Neural Machine Translation

Rachel Bawden, Rico Sennrich, Alexandra Birch, Barry Haddow · NAACL 2018

[原文](https://aclanthology.org/N18-1118/) · [外部 PDF](https://aclanthology.org/N18-1118.pdf) · [库内 PDF](../pdfs/02-localization-translation/P074-Evaluating-Discourse-Phenomena-in-Neural-Machine-Translation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

同一句话放在不同的上下文里，正确译法会跟着变吗？

**研究主题**　篇章衔接与词义消歧

**研究关联**　图 2 和图 3 展示两种对照。需要上下文才能译对的例子，可以用来检查模型有没有错过有用线索。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p075"></a>

## P075 · Measuring and Increasing Context Usage in Context-Aware Machine Translation

Patrick Fernandes, Kayo Yin, Graham Neubig, André F. T. Martins · ACL-IJCNLP 2021

[原文](https://aclanthology.org/2021.acl-long.505/) · [外部 PDF](https://aclanthology.org/2021.acl-long.505.pdf) · [库内 PDF](../pdfs/02-localization-translation/P075-Measuring-and-Increasing-Context-Usage-in-Context-Aware-Machine-Translation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

前面几句原文和译文，模型各用了多少？

**研究主题**　上下文使用程度的测量

**研究关联**　图 2 比较分别使用源文和译文上下文的模型。用概率变化测影响时，还要另看最终译法是否变化。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p076"></a>

## P076 · Paying More Attention to Source Context: Mitigating Unfaithful Translations from Large Language Model

Hongbin Zhang, Kehai Chen (陈科海), Xuefeng Bai (白雪峰), Yang Xiang, Min Zhang · ACL Findings 2024

[原文](https://aclanthology.org/2024.findings-acl.821/) · [外部 PDF](https://aclanthology.org/2024.findings-acl.821.pdf) · [库内 PDF](../pdfs/02-localization-translation/P076-Paying-More-Attention-to-Source-Context-Mitigating-Unfaithful-Translations-from-Large-Language-Model.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

英文已经写到一半，模型还会回头看原文吗？

**研究主题**　已生成译文对忠实度的影响

**研究关联**　研究通过注意力调整和对比解码减轻对生成前缀的依赖。跨越两条独立译文的影响需要另外检验。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="p077"></a>

## P077 · Context-Aware or Context-Insensitive? Assessing LLMs’ Performance in Document-Level Translation

Wafaa Mohammed, Vlad Niculae · MT Summit 2025

[原文](https://aclanthology.org/2025.mtsummit-1.10/) · [外部 PDF](https://aclanthology.org/2025.mtsummit-1.10.pdf) · [库内 PDF](../pdfs/02-localization-translation/P077-Context-Aware-or-Context-Insensitive-Assessing-LLMs-Performance-in-Document-Level-Translation.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改）

把前文换成另一篇文章，译文还一样吗？

**研究主题**　上下文扰动与归因

**研究关联**　作者比较真实前文、其他文档的句子和随机词元，并分析代词翻译。测试批量翻译也可以保留目标句，只换同批的其他内容。

*收录依据 · 2026-12-17 · [S24](#s24)*

<a id="s27"></a>

# 模型看懂了画面，怎么还会漏掉一句别扭的文案？

“准备好了吗？”放在队友对话里很自然，放在显示准备人数的栏位上就奇怪了。只读这一句话，可能连它是说给谁听的都不知道。可把整段录屏交给模型，多少画面真正帮它做了判断？

[P086](#p086) 追查无关图像从哪里影响答案。[P087](#p087) 比较读图和答题分开做的得失。[P088](#p088) 回到游戏文本，说明即使只看文字，有些语气变化也很难被发现。

<a id="p086"></a>

## P086 · Back to the Question: Tracing Visual Distraction Through Text Tokens

Marie Amale Huynh, Regev Cohen, Serena Yeung-Levy, Sivan Doveh · arXiv:2611.15039v1 · 2026

[原文](https://arxiv.org/abs/2611.15039v1) · [外部 PDF](https://arxiv.org/pdf/2611.15039v1) · [网页全文](https://arxiv.org/html/2611.15039v1) · [研读笔记](../notes/02-localization-translation/P086-Back-to-the-Question.research-notes.md) · [arXiv 许可](https://arxiv.org/licenses/nonexclusive-distrib/1.0/)

已经告诉模型看哪张图，为什么其他图还会影响答案？

**研究主题**　无关图像怎样影响模型对问题的表征

**研究关联**　作者在 Qwen2.5-VL-7B 的中间层分别阻断几条信息通路。截断干扰图传给文本的信息，能救回一部分原本答对、加图后答错的题。换到录屏审校，我想固定文字和目标画面，只替换周围的画面，看哪些语言判断会跟着变。

*收录依据 · 2026-12-26 · [S27](#s27)*

<a id="p087"></a>

## P087 · Reading, Not Thinking: Understanding and Bridging the Modality Gap When Text Becomes Pixels in Multimodal LLMs

Kaiser Sun, Xiaochuang Yuan, Hongjun Liu, Chen Zhao, Cheng Zhang, Mark Dredze, Fan Bai · arXiv:2603.09095v4 · 2026

[原文](https://arxiv.org/abs/2603.09095v4) · [外部 PDF](https://arxiv.org/pdf/2603.09095v4) · [库内 PDF](../pdfs/02-localization-translation/P087-Reading-Not-Thinking.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改） · [表 1](https://arxiv.org/html/2603.09095v4#S4)

同样先把图里的字抄出来，换一个干净的上下文再答题，会更准吗？

**研究主题**　图中文字的识别与后续推理

**研究关联**　在渲染成图片的 GSM8K 数学题上，从一次完成转录和解题改为分两次完成，Qwen3-VL-8B 的成绩从 56.94 升至 94.77，GPT-5.2 却从 77.86 降至 68.16。要检验分开审校有没有用，应该先让各组拿到完全相同的转录，再比较它们找出了哪些问题。

*收录依据 · 2026-12-26 · [S27](#s27)*

<a id="p088"></a>

## P088 · Benchmarking Large Language Models for Game Localization Quality Assurance: A Cross-Model, Cross-Lingual Analysis

Mao Tian, Na Wu · AMTA 2026 · Research Track · pp. 186–201

[原文](https://aclanthology.org/2026.amta-research.12/) · [外部 PDF](https://aclanthology.org/2026.amta-research.12.pdf) · [库内 PDF](../pdfs/02-localization-translation/P088-Benchmarking-Large-Language-Models-for-Game-Localization-Quality-Assurance.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（原版，未修改） · [表 5 及下页分析](https://aclanthology.org/2026.amta-research.12.pdf#page=6) · [出版平台许可说明](https://aclanthology.org/faq/copyright/)

角色突然改用敬语，和一句话听起来稍微冷淡了些，模型同样容易发现吗？

**研究主题**　游戏本地化审校中不同风格问题的检出差异

**研究关联**　作者按规则植入错误，要求模型判断译文有没有问题。策略游戏子集里，跨模型汇总的语域不匹配召回率为 0.80，细微语气变化只有 0.45。做真实审校时，还要看它能否指出哪几个字改变了语气，并区分有意的角色表达和翻译失误。

*收录依据 · 2026-12-26 · [S27](#s27)*
