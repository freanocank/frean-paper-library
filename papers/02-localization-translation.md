# 机器翻译、本地化与微调

## P011 · Scaling Laws for Neural Machine Translation

Behrooz Ghorbani et al. · 2021 预印本

[原文](https://arxiv.org/abs/2109.07740) · [PDF](https://arxiv.org/pdf/2109.07740)

**技术内容：** 模型规模、交叉熵与翻译质量

**讨论证据：** 明确讨论或历史检索支持（S08）

**当时的讨论：** 用户查找翻译能力上限、商业饱和和边际收益证据。

**研究关联：** 区分经验 scaling law、实际人评和商业价值。

---

## P012 · A Paradigm Shift in Machine Translation: Boosting Translation Performance of Large Language Models

Haoran Xu et al. · 2023 预印本

[原文](https://arxiv.org/abs/2309.11674) · [PDF](https://arxiv.org/pdf/2309.11674)

**技术内容：** ALMA：单语与高质量平行数据分阶段微调

**讨论证据：** 明确讨论或历史检索支持（S06、S07）

**当时的讨论：** 用户做过 4B 翻译微调，关心小模型能否追上通用模型。

**研究关联：** 历史微调基线；该 arXiv ID 并非 Riva Translate。

---

## P013 · MT2: Towards a Multi-Task Machine Translation Model with Translation-Specific In-Context Learning

Chunyou Li et al. · EMNLP 2023

[原文](https://aclanthology.org/2023.emnlp-main.532/) · [PDF](https://aclanthology.org/2023.emnlp-main.532.pdf)

**技术内容：** 句级、文档级、TM、术语上下文任务统一

**讨论证据：** 明确讨论或历史检索支持（S05）

**当时的讨论：** 用户提出 TM/TB 和具身动作接口都可以看成 context。

**研究关联：** 对照 ICL、检索与 LoRA。

---

## P014 · How Much Data is Enough Data? Fine-Tuning Large Language Models for In-House Translation: Performance Evaluation Across Multiple Dataset Sizes

Inacio Vieira et al. · AMTA 2024

[原文](https://aclanthology.org/2024.amta-research.20/) · [PDF](https://aclanthology.org/2024.amta-research.20.pdf)

**技术内容：** 不同语料规模下的企业翻译微调

**讨论证据：** 明确讨论或历史检索支持（S06）

**当时的讨论：** 用户要求实际翻译微调的量化案例与前后比较。

**研究关联：** 设计语料规模、质量与成本曲线。

---

## P015 · Test-Time Scaling of Reasoning Models for Machine Translation

Zihao Li, Shaoxiong Ji, Jörg Tiedemann · EACL 2026

[原文](https://aclanthology.org/2026.eacl-long.133/) · [PDF](https://aclanthology.org/2026.eacl-long.133.pdf)

**技术内容：** 直接翻译、推理和后编辑的预算

**讨论证据：** 明确讨论或历史检索支持（S08）

**当时的讨论：** 通用模型能否靠推理预算提高翻译，减少专项微调价值？

**研究关联：** 比较质量、推理成本和多步修正。

---

## P016 · Findings of the WMT25 General Machine Translation Shared Task: Time to Stop Evaluating on Easy Test Sets

Tom Kocmi et al. · WMT 2025

[原文](https://aclanthology.org/2025.wmt-1.22/) · [PDF](https://aclanthology.org/2025.wmt-1.22.pdf)

**技术内容：** 测试难度、文档级翻译与人评

**讨论证据：** 明确讨论或历史检索支持（S07、S08）

**当时的讨论：** 用户比较专用与通用模型，关注真实质量而不只自动分数。

**研究关联：** 选取有区分度的盲评集。

---

## P017 · Findings of the WMT26 General Machine Translation Shared Task: Contrastive Dynamic Human Evaluation at Scale

Tom Kocmi et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.48/) · [PDF](https://aclanthology.org/2026.wmt-main.48.pdf)

**技术内容：** 通用翻译评测与动态人评

**讨论证据：** 明确讨论或历史检索支持（S01）

**当时的讨论：** 草稿以 Gemini 排名讨论通用模型竞争力。

**研究关联：** 核对原表和第一梯队统计定义；不推广到全部游戏任务。

---

## P018 · Findings of the WMT26 Terminology Translation Task: The Hard Part is Finding the Terms, Not Using Them

Adrian Charkiewicz et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.51/) · [PDF](https://aclanthology.org/2026.wmt-main.51.pdf)

**技术内容：** 显式术语和双语例句提取

**讨论证据：** 明确讨论或历史检索支持（S08、S09）

**当时的讨论：** 用户认为动态术语应由 TB/TM 与 context 提供。

**研究关联：** 区分检索召回、术语遵循和整体质量。

---

## P019 · RWS at WMT26 Terminology Translation Task

Jon Cambra Guinea, Andrea Alfieri · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.112/) · [PDF](https://aclanthology.org/2026.wmt-main.112.pdf)

**技术内容：** 提示中注入术语及双语例句

**讨论证据：** 明确讨论或历史检索支持（S08、S09）

**当时的讨论：** 用户关注上下文能否替代专项训练。

**研究关联：** 作为无微调的术语适配基线。

---

## P020 · Fine-Tuning LLMs for Translation: General Forgetting Mitigation Does Not Preserve MT-Specific Instruction Following

Niklas Scholz et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.36/) · [PDF](https://aclanthology.org/2026.wmt-main.36.pdf)

**技术内容：** 翻译微调和指令遵循退化

**讨论证据：** 明确讨论或历史检索支持（S05、S09）

**当时的讨论：** 微调与上下文增强需要按实际交付比较。

**研究关联：** 对照术语、格式、漏译和语体。

---

## P021 · TARL: A Terminology-Aware Agentic Repair Loop for Language-Agnostic Translation

Shivam Mhaskar et al. · WMT 2026

[原文](https://aclanthology.org/2026.wmt-main.119/) · [PDF](https://aclanthology.org/2026.wmt-main.119.pdf)

**技术内容：** 翻译、验证、术语锁定和修复循环

**讨论证据：** 阅读清单或研究材料（S09）

**当时的讨论：** 用户倾向 Agentic 本地化及自动检查；未恢复单篇评论。

**研究关联：** 比较错误定位、修复和人工介入。

---

## P022 · Hy-MT3: More Accurate, Robust and Practical Multilingual Translation Models in the Wild

Mao Zheng et al. · 2026 预印本

[原文](https://arxiv.org/abs/2611.27673) · [PDF](https://arxiv.org/pdf/2611.27673)

**技术内容：** 专用多语模型及游戏本地化评测

**讨论证据：** 明确讨论或历史检索支持（S05、S07）

**当时的讨论：** 曾考虑英德继续训练 Hy-MT3，后转向通用模型与 context。

**研究关联：** 比较质量、部署成本、更新速度。

---

## P023 · SHIFT: Selected Helpful Informative Frame for Video-guided Machine Translation

Boyu Guan et al. · EMNLP 2025

[原文](https://aclanthology.org/2025.emnlp-main.161/) · [PDF](https://aclanthology.org/2025.emnlp-main.161.pdf)

**技术内容：** 按需判断视觉信息并选择关键帧

**讨论证据：** 描述匹配待确认（S01）

**当时的讨论：** 草稿想给模型一句台词和整段视频，自动寻找关键画面。

**研究关联：** 候选基线；原稿未列标题，正式引用前确认。

---

## P024 · (Perhaps) Beyond Human Translation: Harnessing Multi-Agent Collaboration for Translating Ultra-Long Literary Texts

Minghao Wu et al. · TACL 2025

[原文](https://aclanthology.org/2025.tacl-1.42/) · [PDF](https://aclanthology.org/2025.tacl-1.42.pdf)

**技术内容：** TransAgents 多角色协作翻译长篇文本

**讨论证据：** 明确讨论或历史检索支持（S01、S08）

**当时的讨论：** 草稿希望 Agent 直接读取项目、查 TM/TB、翻译、审查、回写。

**研究关联：** 对照长文一致性及传统 CAT 界面是否必要。

---

## P025 · How Good Are LLMs for Literary Translation, Really? Literary Translation Evaluation with Humans and LLMs

Ran Zhang, Wei Zhao, Steffen Eger · NAACL 2025

[原文](https://aclanthology.org/2025.naacl-long.548/) · [PDF](https://aclanthology.org/2025.naacl-long.548.pdf)

**技术内容：** 文学翻译人评与自动评估

**讨论证据：** 明确讨论或历史检索支持（S08、S01）

**当时的讨论：** 用户关注读者偏好与自动评分不一致。

**研究关联：** 草稿所称 2026 研究不一定是本篇，不能混同。

---

## P026 · Has Machine Translation Evaluation Achieved Human Parity? The Human Reference and the Limits of Progress

Lorenzo Proietti, Stefano Perrella, Roberto Navigli · ACL 2025

[原文](https://aclanthology.org/2025.acl-short.63/) · [PDF](https://aclanthology.org/2025.acl-short.63.pdf)

**技术内容：** 自动翻译指标与人类评估基线

**讨论证据：** 主题关联未确认直接讨论（S08）

**当时的讨论：** 历史材料相关，未恢复本篇独立讨论。

**研究关联：** 核查人类基线和置信区间。

---

## P027 · Validating Quality Estimation in a Computer-Aided Translation Workflow: Speed, Cost and Quality Trade-off

Fernando Alva-Manchego et al. · MT Summit 2021

[原文](https://aclanthology.org/2021.mtsummit-up.22/) · [PDF](https://aclanthology.org/2021.mtsummit-up.22.pdf)

**技术内容：** APE-QUEST 的质量阈值和人工后编辑

**讨论证据：** 明确讨论或历史检索支持（S01）

**当时的讨论：** 草稿提出按用途设定阈值，只把低分译文交给译员。

**研究关联：** 比较全文复核与风险触发复核的成本、漏检。

---

## P028 · Neural Machine Translation Quality and Post-Editing Performance

Vilém Zouhar et al. · EMNLP 2021

[原文](https://aclanthology.org/2021.emnlp-main.801/) · [PDF](https://aclanthology.org/2021.emnlp-main.801.pdf)

**技术内容：** 机译质量、改动量及实际耗时

**讨论证据：** 明确讨论或历史检索支持（S01）

**当时的讨论：** 草稿指出强制人工确认即使完全正确仍有阅读成本。

**研究关联：** 比较人审工时、自动指标与成本。

---

## P029 · Translate Smart, not Hard: Cascaded Translation Systems with Quality-Aware Deferral

António Farinhas et al. · EMNLP 2025

[原文](https://aclanthology.org/2025.emnlp-main.1358/) · [PDF](https://aclanthology.org/2025.emnlp-main.1358.pdf)

**技术内容：** 小模型翻译、QE 路由到大模型重译

**讨论证据：** 明确讨论或历史检索支持（S01）

**当时的讨论：** 草稿担心小模型译反原意却很流畅，检查器误判高分。

**研究关联：** 比较漏检率、重译比例、训练与推理费。

---

## P030 · Understanding Pre-Editing for Black-Box Neural Machine Translation

Rei Miyata, Atsushi Fujita · EACL 2021

[原文](https://aclanthology.org/2021.eacl-main.132/) · [PDF](https://aclanthology.org/2021.eacl-main.132.pdf)

**技术内容：** 为改善机译而最小改写原文

**讨论证据：** 描述匹配待确认（S01）

**当时的讨论：** 草稿从源文 pre-editing 推到早期试译与跨语言反馈改变创作。

**研究关联：** 研究描述匹配，正式引用前确认；创作推演属个人假设。

