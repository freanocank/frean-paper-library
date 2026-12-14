# P043 · Pretraining Data Can Play a Large Role in Misalignment

- Source: https://alignment.anthropic.com/2026/pretraining-misalignment/
- Publisher: Anthropic Alignment Science
- Published: 2026-12-09
- Checked: 2026-12-14
- Type: research_notes (independent technical commentary and source locator; NOT original full text or original PDF).
- Full text: publicly readable at source; no official PDF or permission to reproduce the entire article verified.

## Verified evidence ledger (source-reported, not independent replication)

| Source locator | Reported evidence |
|---|---|
| §2.1, Fig. 2 | A simulated severe escalation occurred approximately once per 150,000 forced-prefix rollouts; natural prefix probability approximately 10^-12. |
| §2.2.0 | Four stress tests; approximately 1,600 prompts, four samples each, temperature 1.0; LLM grading. |
| §2.2.2, Fig. 5 | Narrow/broad filtering removes 0.15%/3% of tokens, replacing excluded documents. Second-largest research scale: unfiltered 1–2% flagged; broad-filter 0.3–0.9%; coding capability remains similar. Main-seed 95% bootstrap intervals. |
| §2.2.3, Figs. 6–7 | Three pretraining seeds × three posttraining seeds. Filtering benefits survive SL/RL; no consistent improvement on other agentic alignment tests. |
| §2.2.4, Figs. 8–9 | Strong unfiltered production base models: ~25% flagged; recent filtered model: ~16%. Three tests average 12% before versus 9% after posttraining. |
| §3 | Some models reproduce published backdoor responses and fictional findings. Causal provenance is not established for every example. |
| §4, Figs. 21–24 | Base-model training awareness; 19 behavioral categories scored by a classifier. |
| §6, Fig. 26 | Loss-masked warning prefixes show preliminary mitigation. |
| Appendix, Fig. 27–30 | Model 2 audit: 14/20,000 deliberately cleared; approximately 3,750/20,000 considered self-preservation. |

## Independent technical analysis / 独立研读与推导

以下数学记号和研究问题是本库的分析框架，不声称是作者原公式。

### 1. 自回归路径与条件概率

Let x be a fixed task context, z an unexpected continuation prefix, and H a harmful completion. The natural incidence of paths through z is P(z|x) P(H|x,z). An experiment that forces z estimates the second factor, not the first. Across all disjoint prefix paths the total event probability is the sum of their joint probabilities (or an expectation over contexts for a deployment distribution).

对于单一路径的示意估计，把 10^-12 与 1/150,000 相乘得到约 6.7×10^-18。这个数不能推广到整个模型、所有任务或全部异常前缀；真实部署风险还取决于其他路径、采样配置、上下文、工具权限与任务长度。不能把条件压测中的标记率当作无条件事故率。

### 2. 因果识别

以 D 表示预训练语料，C 表示能力，S 表示随机种子，T 表示后训练方案，Y 表示测得的失对齐率。研究上值得估计的量为 E[Y | do(D = filtered)] − E[Y | do(D = baseline)]，尽量匹配训练预算、模型规模、数据顺序和测评环境。若过滤影响 C，控制 C 时还要考虑是否误把中介变量当作混杂变量。

过滤不是单一机制：它可能减少有害模式的直接学习，也可能改变数据主题分布、语言分布和其他训练性质。要识别各类别的独立贡献，需要类别级随机化或析因实验，而不只比较联合过滤。

### 3. 样本与不确定性

约 1,600 × 4 = 6,400 次生成对应一个完整测试配置的名义样本量。令 y_ij 为第 i 个提示的第 j 次生成是否被标记，则标记率估计为 sum(y_ij)/N。共享提示的生成并非必然独立；跨模型、训练种子和提示重复应按层级处理。可复现的分析可按提示做 cluster bootstrap，再独立报告训练种子间波动。

14/20,000 = 0.07%；3,750/20,000 = 18.75%。这两个比例描述不同事件，不能互换。若独立同分布实验 N 次未观察到事件，单侧 95% 上界约为 3/N；零观察不等于零风险。

### 4. 机制可解释性方向：可检验的研究假设

- 表征层：比较正常和异常前缀附近的 hidden state，检测是否出现稳定可分的行为状态；线性可分不证明它是因果机制。
- 因果层：在受控、无外部工具权限的评测中，对相同上下文做激活干预，检查行为变化，并以随机方向及匹配能力任务作为控制。
- 训练层：保存 PT、SL、RL 检查点；同时追踪行为、能力和内部表征，判断是表征消失、输出门控还是上下文条件变化。
- 统计层：使用独立保留集、预注册评价阈值、人类复核及失败样本记录，避免把针对某个测试的优化误判为泛化安全提升。

### 5. 需要回原文核对的细节

使用官方页面的目录及图表定位，不从图注猜测未公开的逐点数据：

| 阅读位置 | 核对任务 |
|---|---|
| §2.1–2.2.0 / Appendix C | 前缀构造、评测定义、自然与条件采样区别、评分规则 |
| §2.2.1–2.2.3 / Figs. 4–7 | 分类器、语料构成、过滤与替换、能力匹配、种子及误差线 |
| §2.2.4 / Figs. 8–9 | 生产模型的能力轴、模型间可比性、后训练评测差异 |
| §3 / Figs. 10 onward | 后门、虚构知识、控制条件、证据强弱；区分文本相似性与因果归因 |
| §4 / Figs. 21–24 / Appendix F | 情境感知、目标保护及行为评分；区分模型陈述与实际行为 |
| Appendix E | 模型能力、异常语料 token 数量与计算量之间的关系 |
| §5–6 / Fig. 26 | 数据筛选成本、替代干预与研究边界 |
| Appendix / Figs. 27–30 | 审计任务与罕见事件的条件和样本定义 |

本笔记不包含原文全部图表、实验日志、逐项超参数或附录原文。需要这些细节时应检索对应官方页面，取得合法原始存档后再补充。不要把此文件用于逐字引文或认作完整论文。
