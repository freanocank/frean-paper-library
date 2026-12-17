# NeuroAI · 大语言模型与人脑的机制可解释性

[返回文献库](../README_ZH.md) · [PDF 清单](../pdf-archive.md) · [讨论来源 S25](../discussion-sources.json)

同一个词，换个人说，听起来为什么会轻重不同？我想从这个问题出发，看看模型和人脑各自怎样利用上下文，以及什么样的证据能说明二者用到了相似的计算。

| 想查的问题 | 对照阅读 |
| --- | --- |
| 对话中，哪些信息能在说话者和听者的脑活动中追踪到？ | [P081](#p081) · [P079](#p079) |
| 模型为什么能预测脑活动，哪部分计算贡献最大？ | [P080](#p080) · [P078](#p078) · [P082](#p082) |
| 怎样验证模型给出的解释？ | [P083 改变刺激](#p083) · [P084 消融单元](#p084) |

以下问题和实验设想是收录缘由。各篇的实证结论以原文为准。

---

<a id="p078"></a>

## P078 · Shared functional specialization in transformer-based language models and the human brain

Sreejan Kumar et al. · Nature Communications 2024

[原文](https://www.nature.com/articles/s41467-024-49173-5) · [库内 PDF](../pdfs/07-neuroai/P078-Shared-functional-specialization-in-transformer-based-language-models-and-the-human-brain.pdf) · [原版 PDF](https://www.nature.com/articles/s41467-024-49173-5.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**不同注意力头从上下文中提取的信息，能否分别预测不同脑区的活动？**

读这篇时，先看作者怎样从单个注意力头提取加权后的信息，再看它比整层隐藏状态多解释了什么。一个头能预测某个脑区的活动，离证明两者执行同一种运算还有多远？

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p079"></a>

## P079 · Shared computational principles for language processing in humans and deep language models

Ariel Goldstein et al. · Nature Neuroscience 2022

[原文](https://www.nature.com/articles/s41593-022-01026-4) · [库内 PDF](../pdfs/07-neuroai/P079-Shared-computational-principles-for-language-processing-in-humans-and-deep-language-models.pdf) · [原版 PDF](https://www.nature.com/articles/s41593-022-01026-4.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**人听到一个词之前，脑活动里已经能读出多少关于它的信息？**

研究用皮层脑电图追踪听播客时的活动。把词出现前的预期和出现后的意外程度分开看，才能判断模型与人脑的对应关系发生在哪一步。

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p080"></a>

## P080 · Brains and algorithms partially converge in natural language processing

Charlotte Caucheteux, Jean-Rémi King · Communications Biology 2022

[原文](https://www.nature.com/articles/s42003-022-03036-1) · [库内 PDF](../pdfs/07-neuroai/P080-Brains-and-algorithms-partially-converge-in-natural-language-processing.pdf) · [原版 PDF](https://www.nature.com/articles/s42003-022-03036-1.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**预测词语越准的模型，是否也越能预测人脑活动？**

作者比较模型架构、训练和预测表现与脑活动拟合度的关系。可以据此设计对照实验，选取预测表现接近、内部算法不同的两个模型，再看脑数据能否把它们区分开。

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p081"></a>

## P081 · A shared model-based linguistic space for transmitting our thoughts from brain to brain in natural conversations

Zaid Zada et al. · Neuron 2024

[原文](https://doi.org/10.1016/j.neuron.2024.06.025) · [库内 PDF](../pdfs/07-neuroai/P081-A-shared-model-based-linguistic-space-for-transmitting-our-thoughts-from-brain-to-brain-in-natural-conversations.pdf) · [原版 PDF](https://snastase.github.io/files/Zada_Neuron_2024.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**两个人听懂了同一句话，是否也把其中的情绪理解成了同样的强度？**

作者用上下文化词向量连接说话者和听者的脑电记录。沿着这个思路，可以固定句子，只改变说话者的惯常用词，再让听者评价语气强弱。这样才能单独检验听者是否学会了因人而异的理解。

库内副本第 5、7 页的图文转为 260 dpi 页面图像，保留可搜索文字层。查看细节请用原版 PDF。

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p082"></a>

## P082 · Interpreting Brain Responses to Language with Sparse Features from Language Models

Michael A. Lepori, Kendrick Kay, Greta Tuckute · arXiv 2026 · v3

[原文](https://arxiv.org/abs/2606.06857v3) · [库内 PDF](../pdfs/07-neuroai/P082-Interpreting-Brain-Responses-to-Language-with-Sparse-Features-from-Language-Models.pdf) · [原版 PDF](https://arxiv.org/pdf/2606.06857v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**把隐藏状态拆成稀疏特征后，能否看出一组脑成像体素对哪类内容敏感？**

这篇预印本把稀疏自编码器提取的特征和词的意外程度一起用于预测脑活动。重点看作者如何从一组体素提出与人物有关的解释，以及这个解释能否迁移到新句子。

库内副本压缩了内嵌图像。查看细节请用原版 PDF。

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p083"></a>

## P083 · Generative causal testing bridges data-driven models and scientific theories in language neuroscience

Richard J. Antonello et al. · Nature Neuroscience 2026

[原文](https://www.nature.com/articles/s41593-026-02526-3) · [库内 PDF](../pdfs/07-neuroai/P083-Generative-causal-testing-bridges-data-driven-models-and-scientific-theories-in-language-neuroscience.pdf) · [原版 PDF](https://www.nature.com/articles/s41593-026-02526-3.pdf) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**如果模型说某个脑区对一种语言特征敏感，能否提前写出让它反应增强或减弱的句子？**

作者从预测模型提炼出可检验的解释，再用新材料做后续实验。这里改变的是受试者接收的语言刺激。要进一步判断哪些神经回路对任务必不可少，还需要另一类干预证据。

*收录依据 · 当前讨论直接提及（S25）*

---

<a id="p084"></a>

## P084 · The LLM Language Network: A Neuroscientific Approach for Identifying Causally Task-Relevant Units

Badr AlKhamissi, Greta Tuckute, Antoine Bosselut, Martin Schrimpf · NAACL 2025

[原文](https://aclanthology.org/2025.naacl-long.544/) · [库内 PDF](../pdfs/07-neuroai/P084-The-LLM-Language-Network.pdf) · [原版 PDF](https://aclanthology.org/2025.naacl-long.544.pdf) · [讨论时的预印本](https://arxiv.org/abs/2411.02280) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**对语言刺激反应最强的模型单元，是否也是模型完成语言任务时最依赖的单元？**

作者把神经科学的功能定位方法用在模型上，再对比定向消融和随机消融。和 P083 对读时，注意两篇实验各自改变了什么，以及能对哪一套系统作出因果判断。

*收录依据 · 当前讨论直接提及（S25）*
