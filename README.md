# Frean Paper Library

English | [简体中文](README_ZH.md)

I keep the papers I come across alongside the questions that led me to them. Take [Othello-GPT](pdfs/01-interpretability-nethack/P001-Emergent-World-Representations-Exploring-a-Sequence-Model-Trained-on-a-Synthetic-Task.pdf). If I can read the board position from a model’s hidden states, how do I tell whether it uses that information to choose its next move?

[Why do models miss awkward game text when reviewing video? Three papers (in Chinese)](papers/02-localization-translation.md#s27)

[Can a fine-tuned small model edit more like me than a frontier model with a writing Skill? Five papers and an experiment to try (in Chinese)](papers/03-personalization-memory.md#s23)

[Do game strings influence one another when translated together? 12 papers (in Chinese)](papers/02-localization-translation.md#s24)

## Find a paper

[Browse the PDFs by ID](pdf-archive.md) · [Open the PDF folders](pdfs/) · [Trace the 13 original leads](papers/06-pending.md)

The six reading lists are in Chinese. Each entry links to the original publication and, where available, the archived PDF. The questions explain why I included the work. For the authors’ findings, follow the source link.

| Reading list | Entries | Questions I’m exploring |
| --- | ---: | --- |
| [Interpretability and game agents](papers/01-interpretability-nethack.md) | 11 | How can I test whether an agent uses its internal map? |
| [Machine translation, localization and fine-tuning](papers/02-localization-translation.md) | 38 | How much time does a better translation save an editor? |
| [Personal style, dialogue and long-term memory](papers/03-personalization-memory.md) | 16 | Can a model that sounds like me tell how my reply would change depending on who asked? |
| [Agent learning, alignment and embodied AI](papers/04-agents-alignment.md) | 10 | Which parts of the training data affect how a model behaves? |
| [AI-assisted writing and experimental methods](papers/05-writing-optimization.md) | 6 | At what stage of writing does AI help? |
| [NeuroAI](papers/07-neuroai.md) | 7 | How can we tell whether a language model and the brain use similar computations? |

## Full text and notes

Of the 88 entries, 71 have archived PDFs. Twelve link to the original source and five include separate research notes.

- **P086 · Visual distraction** — [Original PDF](https://arxiv.org/pdf/2611.15039v1) · [Research notes in Chinese](notes/02-localization-translation/P086-Back-to-the-Question.research-notes.md)
- **P085 · Agent memory** — [Hatchery article](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [Official Markdown](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory.md) · [Archived full text](markdown/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.md) · [Research notes in Chinese](notes/03-personalization-memory/P085-The-bitter-lesson-for-agent-memory.research-notes.md)
- **P043 · Pretraining and misalignment** — [Full article on Anthropic’s site](https://alignment.anthropic.com/2026/pretraining-misalignment/) · [Research notes](notes/04-agents-alignment/P043-Pretraining-Data-Can-Play-a-Large-Role-in-Misalignment.research-notes.md)
- **P058 · High-difficulty English reading comprehension** — [Publisher article](https://www.nature.com/articles/s41598-026-66422-3) · [Research notes](notes/02-localization-translation/P058-AERC-High-Difficulty-English-Reading-Comprehension.research-notes.md). The publisher PDF is linked but not archived locally.
- **P046 · AI-assisted academic writing** — [Publisher’s page](https://doi.org/10.1016/j.jeap.2026.101726) · [Notes based on the abstract](notes/05-writing-optimization/P046-A-systematic-review-of-AI-assisted-academic-writing.source-notes.md). I don’t have the full text here.

## Trace a reference

The [catalog](papers.jsonl) records why each item was included. Some came up in conversation, others came from reading lists or related searches. For example, `P001` cites `S04` and `S14`. Look up those IDs in the [discussion index](discussion-sources.json) for dates and topics. Titles and first authors have been checked against source records. Conversation dates reflect the records located so far. Reading status remains unconfirmed for all 88 entries. Check the original publication before citing it.

The [PDF manifest](pdf-manifest.json) lists file paths and SHA-256 checksums for the archived copies.
