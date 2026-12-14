# 13 条文献线索的来历

[个人文献库](../README_ZH.md) · [讨论索引](../discussion-sources.json) · [题录数据](../papers.jsonl)

10 条线索可以对应到具体论文。另 3 条最初谈的是研究方向，其中两条可以找到一组相关文献。表中日期是目前查到的最早记录，按北京时间和聊天界面显示的日期整理。这次新增的聊天标题、原话和消息链接只保存在本地索引中。

## 已定位的十篇论文

| 2026 年 | 当时在讨论什么 | 原文和对应记录 |
| --- | --- | --- |
| 07-24 · S19 | 单个输出词元的分布 | [P056](./05-writing-optimization.md#p056) · [One Token Is Enough: Fingerprinting and Verifying Large Language Models from Single-Token Output Distributions](https://arxiv.org/abs/2607.10252) |
| 07-24 · S19 | 模型生成随机数的偏好 | [P057](./05-writing-optimization.md#p057) · [Deterministic or probabilistic? The psychology of LLMs as random number generators](https://arxiv.org/abs/2502.19965) |
| 09-18 · S17 | 推理操作与隐藏表征 | [P054](./01-interpretability-nethack.md#p054) · [Beneath the Surface of Chains-of-Thought: A Mechanistic Interpretation of Reasoning Operations in LLMs](https://aclanthology.org/2026.emnlp-main.2644/) |
| 11-17 · S18 | 训练数据的混合比例与行为变化 | [P055](./04-agents-alignment.md#p055) · [Homeopathic Learning: Diluting poisoned fine-tuning data can strengthen its effect](https://arxiv.org/abs/2611.10110) |
| 12-12 · S16 | JAZ 的智能体框架 | [P051](./04-agents-alignment.md#p051) · [Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity](https://arxiv.org/abs/2609.26891) |
| 12-12 · S16 | AskR 的推理奖励 | [P052](./04-agents-alignment.md#p052) · [RLVR from Within: Learning to Ask to Elicit Intrinsic Rewards for Test-Time Reasoning](https://rl-bandits-lab.github.io/AskR/) |
| 12-12 · S16 | 自动研究中的重复探索 | [P053](./04-agents-alignment.md#p053) · [Search Pathology Diagnosis for Automated Discovery](https://arxiv.org/abs/2612.05687) |
| 12-13 · S15 | 小说译文的读者偏好 | [P049](./02-localization-translation.md#p049) · [AI translation of literary texts is ’fine’, but readers still prefer human translations](https://aclanthology.org/2026.findings-emnlp.2138/) |
| 12-13 · S20 | 软件本地化的错词标记 | [P048](./02-localization-translation.md#p048) · [Prompting Large Language Models with Human Error Markings for Self-Correcting Machine Translation](https://aclanthology.org/2024.eamt-1.54/) |
| 12-14 · S02 | 从反馈历史学习个人偏好 | [P050](./03-personalization-memory.md#p050) · [In-Context Personalized Alignment with Feedback History under Counterfactual Evaluation](https://openreview.net/forum?id=k7CXnlckfS) |

7 月的两个编号来自同一次关于数字偏好的问答。12 月比较智能体研究时，一条回答同时提到了 JAZ、AskR 和 Search Pathology。文献编号沿用入库顺序。

## 仍需区分的三个方向

### 朊病毒起源 · 12 月 12 日

最初的问题是异常蛋白如何出现。后续研究的参考文献表里可以核对下列来源。没有证据表明其中某一篇就是最初提问的依据。

- Byron Caughey 等 · [Prions and protein aggregates as pathogens, self-propagating structures, biomarkers, and therapeutic targets](https://doi.org/10.1128/mmbr.00007-25)
- Gregory Balaze · [Could a transient chromatin state initiate sporadic Creutzfeldt–Jakob disease? A testable model for De novo prion formation](https://doi.org/10.1080/19336896.2026.2768609)
- Hervé Cassard 等 · [Prions from Sporadic Creutzfeldt-Jakob Disease Patients Propagate as Strain Mixtures](https://doi.org/10.1128/mBio.00393-20)
- Tomás Barrio 等 · [Characterization of prion strains and peripheral prion infectivity patterns in E200K genetic CJD patients](https://doi.org/10.1007/s00401-025-02903-5)
- Jean-Yves Douet 等 · [Prion strains associated with iatrogenic CJD in French and UK human growth hormone recipients](https://doi.org/10.1186/s40478-021-01247-x)

### 胶质瘤光热治疗 · 12 月 12 日

原对话在找一篇记不清题名的论文。按 2022 年这一线索，当时优先考虑以下两篇，未确认最终目标。

- Rong Sun 等 · [Bacteria loaded with glucose polymer and photosensitive ICG silicon-nanoparticles for glioblastoma photothermal immunotherapy](https://doi.org/10.1038/s41467-022-32837-5)
- Rong Sun 等 · [Silicon-based nanoprobes cross the blood—brain barrier for photothermal therapy of glioblastoma](https://doi.org/10.1007/s12274-022-4367-6)

同一次检索还列出了另外两个候选。

- Yawen Yu 等 · [Efficacy of Temozolomide-Conjugated Gold Nanoparticle Photothermal Therapy of Drug-Resistant Glioblastoma and Its Mechanism Study](https://doi.org/10.1021/acs.molpharmaceut.2c00083)
- Yajing Ren 等 · [Homotypic Cancer Cell Membranes Camouflaged Nanoparticles for Targeting Drug Delivery and Enhanced Chemo-Photothermal Therapy of Glioma](https://doi.org/10.3390/ph15020157)

### Trading Transformer · 12 月 13 日

讨论的是专家交易记录可以支持哪些训练任务。对话同时提到行为克隆、Decision Transformer 和离线强化学习，没有给出可唯一定位的作者、题名或论文编号。保留为主题。

## 旧索引核对

- 12 月 13 日的第七稿保留了原始链接，确认了 [P023 · SHIFT](https://aclanthology.org/2025.emnlp-main.161/) 和 [P030 · 译前编辑](https://aclanthology.org/2021.eacl-main.132/) 两条原先按描述匹配的引文。
- [P012](https://arxiv.org/abs/2309.11674) 对应 ALMA。原先的 Riva Translate 标注有误。
- [P025](https://aclanthology.org/2025.naacl-long.548/) 由 Zhang 等人发表于 NAACL 2025。原稿比较读者偏好和自动评分时引的是 [P049](https://aclanthology.org/2026.findings-emnlp.2138/)。
- [P047](https://proceedings.neurips.cc/paper/2012/hash/05311655a15b75fab86956663e1819cd-Abstract.html) 的题录可以核实。找到过超参数与贝叶斯优化的讨论，尚未找到直接点名 Snoek 等人这篇论文的消息。
