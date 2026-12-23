# P085 · The bitter lesson for agent memory

Arjun Kumar · Hatchery · 2026-12-02

[原文与交互图表](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [官方 Markdown 全文](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory.md) · [仓库全文](../../markdown/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.md) · [实验代码](https://github.com/clavia-labs/agent-memory-benchmarks) · [回到阅读清单](../../papers/03-personalization-memory.md#s26)

## 一个月后要重跑那条命令

假设一份摘要写着“启动时的内存泄漏已修复”。接手的人想知道修过什么，这句话够用。想把故障复现一遍，就得找当时的命令。想判断修复有没有生效，还要看运行结果和前后的内存变化。同一天的记录，换个问题，值得保留的细节就变了。

## 作者做了什么

Hatchery 让模型用 SQL 和全文搜索查原始事件日志。模型能先定位一个片段，读附近的原文，再根据新发现调整查询。作者还在一组连续数据库任务里测试了另一种做法，每次任务结束后额外整理一份 Wiki。部分模型从中受益，几个强模型的增益很小。这项对照的范围限于那组任务。

最值得回看的是[价格字段的例子](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#deferring-compression-until-query-time)。数据库迁移以后，旧字段还在。模型从过去的操作记录里找到了迁移后的字段名，才知道这次该读哪一列。例子里的两个模型不同，单看这一次成败，无法分清模型能力和笔记各起了多大作用。

文章结尾提出的[三层设计](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#a-bitter-lesson-friendly-memory-system)把常用信息放进缓存，用索引指回原始日志。作者没有报告整套三层架构的实验结果。

## 讨论留下的四个问题

1. Attention 能关联眼前的上下文，前馈网络能利用训练中学到的模式。昨天刚改的客户要求，要经过哪一步才能进入模型的视野？
2. 允许模型换词追查之后，向量检索还能多找回多少字面上毫不相似的证据？
3. 销售助手查跟进记录时，先限定客户和时间范围，再搜索原文，能解决多少原来交给向量检索的问题？
4. 翻译记忆库（TM）留着旧译 A，术语库（TB）发布了 B。让模型追查版本、适用范围和批准记录，能减少多少误用？主动搜索时又会漏掉多少必用术语？

## 一个待做的对照实验

同一批合成材料，固定模型、权限、数据版本和成本上限。每组都能回读原文。

| 查询策略 | 只用文本匹配 | 文本匹配加向量检索 |
| --- | --- | --- |
| 固定查询 | 用原问题查一次 | 用原问题查一次，合并两路结果 |
| 主动查询 | 读结果后可改词再查 | 读结果后可改词，也可换检索方法 |

先记下关键证据有没有找到，再看最后的判断对不对。把漏掉必用术语、引用错客户、把提议当成批复的情况分别计数，同时记下耗时和成本。这样才能看出，究竟是多查一次有用，还是换一种检索方法有用。
