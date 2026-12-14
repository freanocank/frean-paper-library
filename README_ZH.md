# Frean Paper Library · 个人文献库

[English](README.md) | 简体中文

我把论文和当时想弄明白的问题放在一起。拿 [Othello-GPT](pdfs/01-interpretability-nethack/P001-Emergent-World-Representations-Exploring-a-Sequence-Model-Trained-on-a-Synthetic-Task.pdf) 来说，就算能从模型的隐藏状态里读出棋局，怎么证明它在落子时真的用到了这些信息？

## 找论文

[按编号查 PDF](pdf-archive.md) · [按主题浏览 PDF 文件夹](pdfs/) · [待核实的文献线索](papers/06-pending.md)

点开下方的主题，就能按篇查看原文、库内 PDF 和收录缘由。每篇都保留了文献编号。比如上面的黑白棋论文，在 PDF 清单里搜 `P001` 就能找到。

| 主题 | 条目数 | 我关心的问题 |
| --- | ---: | --- |
| [机制可解释性与游戏 Agent](papers/01-interpretability-nethack.md) | 10 | 怎么验证 Agent 选方向时用到了它记住的地图？ |
| [机器翻译、本地化与微调](papers/02-localization-translation.md) | 20 | 机翻质量提高了，译员改稿到底能省多少时间？ |
| [个人风格、对话与长期记忆](papers/03-personalization-memory.md) | 8 | 模型说话像我，换个人来问同一个问题，它还知道我会怎么回吗？ |
| [Agent 自我改进、对齐与具身智能](papers/04-agents-alignment.md) | 6 | 训练数据里的哪些内容会影响模型的行为？ |
| [AI 写作与实验方法](papers/05-writing-optimization.md) | 3 | 从起草到审稿，AI 在哪一步帮得上忙？ |

## 原文和笔记

47 条文献记录里，45 条可以直接打开原文 PDF。剩下两条各有一份笔记。

- **P043 · 预训练数据与模型失对齐** — [Anthropic 官网全文](https://alignment.anthropic.com/2026/pretraining-misalignment/) · [研究笔记](notes/04-agents-alignment/P043-Pretraining-Data-Can-Play-a-Large-Role-in-Misalignment.research-notes.md)
- **P046 · AI 辅助学术写作综述** — [期刊页面](https://doi.org/10.1016/j.jeap.2026.101726) · [根据摘要整理的笔记](notes/05-writing-optimization/P046-A-systematic-review-of-AI-assisted-academic-writing.source-notes.md)。这篇还没有拿到全文。

## 回查出处

[文献索引](papers.jsonl)记录了每篇文章的来历。有些是当时聊过的，有些来自阅读清单，还有些是按研究主题找到的。比如 `P001` 标了 `S04` 和 `S14`，在[讨论索引](discussion-sources.json)里可以查到这两次讨论的日期和话题。47 条记录的阅读状态都还没确认，正式引用前请核对原文。

要核对下载的文件，可以在 [PDF 文件清单](pdf-manifest.json)里查保存路径和 SHA-256 校验值。
