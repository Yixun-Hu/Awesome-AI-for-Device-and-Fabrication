[English index](README.md) · [中文目录](README.zh-CN.md)

# Contributing a study

We welcome papers, datasets, replications and corrections about device engineering. We give particular attention to bioelectronics fabrication, LLM benchmarks, experimental verification and recursive self-improvement.

## What belongs here

A study should clarify at least one engineering decision or how researchers evaluated an agent. A model that only classifies a wearable sensor’s output normally falls outside the scope. Include a signal-analysis study when it helps explain how a device claim is assessed.

## Adding an entry

1. Link to the primary paper or author-maintained report. Prefer a stable DOI, proceedings URL or arXiv abstract. Use one entry for a preprint and its published version.
2. Add the row to both language editions in the same section. Keep the order consistent with `references.bib`. Update the counts and the BibTeX entry.
3. State what changed and what was measured. Distinguish human fabrication, automated fabrication, existing hardware, simulated designs and replayed data.
4. If several models were compared, specify which step they all completed. For self-improvement, say what persisted and whether a new task tested transfer.
5. Link author-maintained resources where available. Flag restricted access and identify partial releases. Keep unpublished data, model responses and scoring code outside this repository.

For corrections, point to the figure, table, section or commit supporting the change. Please avoid copying abstracts, paper figures or datasets.

## 中文投稿说明

欢迎提交论文、公开数据集、复现研究和纠错。请在中英文目录中同步更新条目、计数和 BibTeX 引文，并给出论文或作者项目链接。摘要请用自己的话说明模型改了什么、谁完成制样、测了什么、结论能支持到哪一步。多模型工作请注明比较发生在哪个环节。涉及 RSI 时请说明下一轮继承了什么，以及是否验证了新任务上的迁移。
