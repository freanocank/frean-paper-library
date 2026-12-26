# Frean Paper Library · 个人文献库

[English](README.md) | 简体中文

我把论文和当时想弄明白的问题放在一起。拿 [Othello-GPT](pdfs/01-interpretability-nethack/P001-Emergent-World-Representations-Exploring-a-Sequence-Model-Trained-on-a-Synthetic-Task.pdf) 来说，就算能从模型的隐藏状态里读出棋局，怎么证明它在落子时真的用到了这些信息？

[模型看懂了画面，怎么还会漏掉一句别扭的文案？三篇论文](papers/02-localization-translation.md#s27)

[微调小模型能比前沿模型加写作 Skill 改得更像我吗？五篇论文和一个待做的实验](papers/03-personalization-memory.md#s23)

[几条游戏文本一起翻译，会互相影响吗？12 篇论文](papers/02-localization-translation.md#s24)

## 找论文

[按编号查 PDF](pdf-archive.md) · [按主题浏览 PDF 文件夹](pdfs/) · [13 条线索的出处](papers/06-pending.md)

点开下方的主题，就能按篇查看原文、库内 PDF 和收录缘由。每篇都保留了文献编号。比如上面的黑白棋论文，在 PDF 清单里搜 `P001` 就能找到。

| 主题 | 条目数 | 我关心的问题 |
| --- | ---: | --- |
| [机制可解释性与游戏 Agent](papers/01-interpretability-nethack.md) | 11 | 怎么验证 Agent 选方向时用到了它记住的地图？ |
| [机器翻译、本地化与微调](papers/02-localization-translation.md) | 38 | 机翻质量提高了，译员改稿到底能省多少时间？ |
| [个人风格、对话与长期记忆](papers/03-personalization-memory.md) | 16 | 模型说话像我，换个人来问同一个问题，它还知道我会怎么回吗？ |
| [Agent 自我改进、对齐与具身智能](papers/04-agents-alignment.md) | 10 | 训练数据里的哪些内容会影响模型的行为？ |
| [AI 写作与实验方法](papers/05-writing-optimization.md) | 6 | 从起草到审稿，AI 在哪一步帮得上忙？ |
| [NeuroAI · 大语言模型与人脑的机制可解释性](papers/07-neuroai.md) | 7 | 怎样验证模型和人脑用了相似的计算？ |

## 原文和笔记

88 条记录中，71 条有库内 PDF，另有 12 条仅链接原文、5 条附独立研读笔记。

- **P086 · 视觉干扰怎样影响文本表征** — [原文 PDF](https://arxiv.org/pdf/2611.15039v1) · [研读笔记](notes/02-localization-translation/P086-Back-to-the-Question.research-notes.md)
- **P085 · Agent 怎样找回过去的记录** — [Hatchery 全文](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [官方 Markdown](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory.md) · [仓库全文](markdown/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.md) · [研读笔记](notes/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.research-notes.md)
- **P043 · 预训练数据与模型失对齐** — [Anthropic 官网全文](https://alignment.anthropic.com/2026/pretraining-misalignment/) · [研究笔记](notes/04-agents-alignment/P043-Pretraining-Data-Can-Play-a-Large-Role-in-Misalignment.research-notes.md)
- **P058 · 高难度英语阅读理解与 LoRA 跨难度迁移** — [Nature 正式论文](https://www.nature.com/articles/s41598-026-66422-3) · [独立研读笔记](notes/02-localization-translation/P058-AERC-High-Difficulty-English-Reading-Comprehension.research-notes.md)。出版方 PDF 已链接，尚未归档二进制文件。
- **P046 · AI 辅助学术写作综述** — [期刊页面](https://doi.org/10.1016/j.jeap.2026.101726) · [根据摘要整理的笔记](notes/05-writing-optimization/P046-A-systematic-review-of-AI-assisted-academic-writing.source-notes.md)。这篇还没有拿到全文。

## 回查出处

[文献索引](papers.jsonl)记录了每篇文章的来历。有些是当时聊过的，有些来自阅读清单，还有些是按研究主题找到的。比如 `P001` 标了 `S04` 和 `S14`，在[讨论索引](discussion-sources.json)里可以查到这两次讨论的日期和话题。已对照来源核对 88 条记录的题名和作者。索引中的日期表示目前找到的讨论时间，可能还有更早的记录。各篇的阅读状态都还没确认，正式引用前请核对原文。

要核对下载的文件，可以在 [PDF 文件清单](pdf-manifest.json)里查保存路径和 SHA-256 校验值。
